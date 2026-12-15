# Who owns this cart?

Ann signs in on her phone. The browser has her account ID and the ID of an unpaid order. How does the server know it should show her that cart? And what happens if someone deletes her account while the browser still has a valid token?

Wardell answers two separate questions. At login it checks Ann’s password. On each protected request it verifies the signed token and reads the current customer by ID. The cart service uses that customer’s ID to find the unpaid order. An account deletion takes effect on the next protected request.

```text
POST /login                    GET /me
     │                              │
Read email and password        Read Authorization header
     │                              │
Compare the stored hash        Verify signature and time window
     │                              │
Issue a signed token ─────────► Read the current customer by ID
                                    │
                               ┌────┴──────────┐
                               │               │
                           Customer          Missing
                               │               │
                         ctx.user            HTTP 401
```

## Run a small shop

Save this as `shop.mamba` in a project with Wardell installed. Run `./node_modules/.bin/mamba --strict shop.mamba`. The app prints its loopback address and port. This example uses a disposable key and an empty in-memory store on each start.

```mamba
grab {application, Account, input, reply} from '@codecomeup/wardell'
grab {bearer} from '@codecomeup/wardell/auth'
grab {memory} from '@codecomeup/wardell/data'
grab {randomBytes} from 'node:crypto'

blueprint Customer inheritsFrom Account
  @email 'email', normalize: yes, unique: yes
  @password 'password'

signup = input.object
  email: input.email normalize: yes
  password: input.password min: 12, maxBytes: 72

login = input.object
  email: input.email normalize: yes
  password: input.password forLogin: yes, maxBytes: 72

openShop = (database, key) ->
  auth = bearer
    account: Customer
    key: key
    lifetime: '24h'
    subject: 'user._id'
    fields: ['_id', 'email']

  app = application
    database: database
    auth: auth
    models: [Customer]
    authThrottle: ['/join', '/login']

  app.post '/join', (ctx) ->
    attempt
      customer = waitForIt Customer.register ctx.body signup
      ctx.auth.issue user: customer
    onFail issue
      panic issue unless Customer.duplicate issue, 'email'
      reply 409, msg: 'Email already registered.'

  app.post '/login', (ctx) ->
    customer = waitForIt Customer.authenticate ctx.body login
    unless customer then reply 401, msg: 'Invalid credentials.'
    otherwise ctx.auth.issue user: customer

  app.authenticated ->
    app.get '/me', (ctx) ->
      email: ctx.user.email
      expires: ctx.auth.expiresAt.toISOString()
  app

app = openShop memory(), randomBytes(32).toString('hex')
present waitForIt app.start()
```

In your HTTP client, send a JSON POST to `/join` on the printed port. Use a made-up address and a new test password of at least 12 characters. The only fields are `email` and `password`. The response is a JSON string. Copy its contents without the surrounding quotes into the client’s bearer token field.

1. Request `GET /me`. Expect a normalized email and an ISO expiration time.
2. Remove the bearer token and repeat the request. Expect HTTP 401.
3. Send the original JSON to `POST /login`. Try the returned token on `GET /me`.
4. Restart this example and try the first token again. The temporary key and the in-memory customers are gone. A persistent deployment needs both a durable account store and the same private signing key across restarts.

## What gets signed?

`ctx.auth.issue user: customer` uses a successful registration or login in the same request. It signs only permitted fields requested by the controller. Their values come from the verified account snapshot. Handing it a customer ID from a form cannot establish a login. Calling `User.find` cannot establish one either.

Goat Cafe’s existing browser reads `user`, `iat` and `exp`. The last two values count seconds since the Unix epoch. The browser can display that snapshot, but the server resolves the live account before every protected action. The [orders controller](../spec/goat-cafe/controllers/orders.mamba) gets its owner from `ctx.user._id`. It still has to scope every query to that owner.

| Setting | Behavior |
| --- | --- |
| `account` | Register an Account subclass in the app’s models. Declare a unique email and a private password named `email` and `password`. |
| `key` | Supply an independent random secret for each application and environment. Wardell rejects strings shorter than 32 UTF-8 bytes after trimming. Length alone cannot prove randomness. Keep the exact key outside the repository. |
| `subject` | Defaults to `user._id`. To use `member._id`, issue with `ctx.auth.issue member: customer`. |
| `fields` | Include `_id`. The default includes name, email, timestamps and revision where available. Set a smaller list to limit both the signed profile and the protected route’s account projection. Passwords and associations cannot be selected. |
| `lifetime` | Defaults to `'24h'`. Use a positive integer in seconds or a string with s, m, h or d units. The verifier requires issued-at and expiration times and checks the configured maximum duration. |
| `unauthorized` | The public 401 message used when the credential or account is unavailable. Storage exceptions follow the server error path. |

## Registration and login

`Customer.register` and `Customer.authenticate` work in controllers and inside `app.run`. Use a [strict input reader](input.md) first to choose exactly which fields the visitor can supply. Register hashes the password and writes through the unique email index. On an email conflict, `Customer.duplicate issue, 'email'` lets the handler choose the client response. Authenticate returns a model on success or null for a wrong password or unknown account. Neither result contains the stored hash.

Call `ctx.auth.issue` in the same request after the transaction has committed and before the response ends. A pending or rolled-back transaction cannot prove an account for token issuance. Never save the issuer for a background job.

Wardell uses bcryptjs for compatibility with existing cafe hashes. New hashes use cost 10. The login reader accepts existing bcrypt hashes with costs 4 through 15. Both operations limit passwords to 72 UTF-8 bytes. A classroom signup minimum of three characters remains in Goat Cafe for compatibility. The example above sets a higher minimum. The [OWASP password storage guide](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) discusses bcrypt compatibility and alternatives.

The native stores check the hash format on writes to the configured bearer account. Treat low-level collection access as trusted storage code. The guard checks format only. It cannot turn arbitrary form fields into safe update instructions. An ordinary password declaration on a model without bearer configuration only controls visibility.

## Request limits and operating boundaries

The `authThrottle` array shares 30 POST requests per client address per minute across the listed paths. To customize it, pass `authThrottle: {paths: ['/join', '/login'], limit: 12, windowMs: 60000}`. Rejections carry HTTP 429 and a Retry-After header. The counters belong to one app process and reset on restart. The map holds up to 10,000 addresses. At capacity new addresses wait for an existing window to expire. Check the address Express sees behind your reverse proxy. Multiple instances need a shared limiter outside this implementation.

Only use bearer credentials over a protected connection outside a loopback exercise. Token verification accepts HS256 only, following the [JWT algorithm verification guidance](https://www.rfc-editor.org/rfc/rfc8725#section-3.1). Signing leaves the claims readable. Keep private information out of them. Client logout discards a token locally. Wardell has no per-token revocation list, refresh-token rotation, password resets or multifactor login in this phase. A protected request depends on a live account lookup. A valid token for an existing account stays usable until expiry unless the signing key changes.

[Goat Cafe account handlers](../spec/goat-cafe/controllers/accounts.mamba) · [HTTP authentication tests](../tests/auth.mamba) · [Routing](routing.md)
