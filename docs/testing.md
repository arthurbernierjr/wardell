# Test a Wardell application

What should happen when two checkout requests arrive together? If both succeed, a customer could end up with two receipts. Testing one request at a time never puts that rule under pressure.

The [Goat Cafe tests](../spec/goat-cafe/tests/cafe.spec.mamba) let two requests compete. The winner gets HTTP 200. The other gets 409 because the cart has already closed. We can check that rule without opening a browser or guessing which request finishes first.

## Start with one request

In a [generated API project](../README.md#create-an-api), save this as `tests/ticket.spec.mamba` and run `npm test`. To run this test alone, use `./node_modules/.bin/mamba --strict tests/ticket.spec.mamba`.

```mamba
grab {test} from 'node:test'
grab assert from 'node:assert/strict'
grab {application, input, reply} from '@codecomeup/wardell'
grab {client} from '@codecomeup/wardell/testing'

test 'a kitchen ticket needs a whole number of burgers', (t) ->
  app = application()
  order = input.object qty: input.integer min: 1, max: 99
  app.post '/tickets', (ctx) ->
    {qty} = ctx.body order
    reply 201, totalCents: qty * 595

  http = waitForIt client app
  t.after -> http.close()
  waitForIt http.post('/tickets', {qty: 1.5}).expect 400
  ticket = waitForIt http.post('/tickets', {qty: 2}).expect 201
  assert.equal ticket.totalCents, 1190
```

Look for a passing test named **a kitchen ticket needs a whole number of burgers**. Change the expected total to 595 and run it again. The status check still passes because the kitchen accepted the ticket. The final assertion fails because the ticket contains two burgers. Restore 1190, then try changing the expected HTTP status to 200. This time the failure identifies `POST /tickets` and shows the expected and received statuses. Restore `expect 201` and run the suite once more before moving on.

The client starts a real HTTP listener on a free loopback port, even if the application normally binds elsewhere. The request goes through JSON parsing, middleware, validation, controller code and response serialization. A startup failure rejects `client app` before any request runs.

## Give each customer a separate view

Goat Cafe returns the signed token as a JSON string. In the cafe suite, `join` generates credentials and signs up one customer. Only the returned view sends that customer's authorization header.

```mamba
join = (http, name) ->
  credentials =
    name: name
    email: "#{name}@example.com"
    password: randomUUID()
  token = waitForIt http.post('/api/users', credentials).expect 200
  http.bearer token
```

The following excerpt assumes the cafe has opened and Ann has checked out once. The guest, Ann and Bob use the same application. Each sees a different result.

```mamba
history = '/api/orders/history'
waitForIt http.get(history).expect 401
mine = waitForIt ann.get(history).expect 200
theirs = waitForIt bob.get(history).expect 200
assert.equal mine.length, 1
assert.deepEqual theirs, []
```

A bearer view keeps its own credentials. It shares the listener and database with the guest. To test *two different cafes*, construct two applications and pass each to `client`. Choose different databases for persistent applications. Opening or closing a client never erases records.

## Distinguish one request from two

```mamba
checkout = ann.post '/api/orders/cart/checkout'
code = waitForIt checkout.status()
paid = waitForIt checkout.expect 200
```

These two reads observe **one checkout**. Constructing the request snapshots its JSON body. The first call to `status()`, `expect(code)` or `response()` submits it. Later reads reuse that result, including a failure.

To test two clicks, start with a populated cart and create a new request on each call.

```mamba
pay = -> ann.post('/api/orders/cart/checkout').status()
statuses = waitForIt Promise.all [pay(), pay()]
assert.deepEqual statuses.sort(), [200, 409]
```

Both calls start before the test waits for either response. Sorting avoids baking the scheduler's choice of winner into the test. The separate [HTTP comparison](../tests/cafe/contract.mamba) also reads the customer's history to count the receipts.

## Request and response reference

| Operation | Behavior |
| --- | --- |
| `client app` | Start an idle Wardell application. A second client cannot take over an active app. |
| `client app, timeoutMs: 2000` | Allow two seconds per request, including body reads. Default 5000 ms. Range 1–60000 ms. Startup uses the application's own lifecycle. |
| `http.bearer token` | Create a customer view. Supply the token alone. Keep the original client for anonymous requests. |
| `http.get path`, `http.head path` | Use a path starting with one slash. Query strings are allowed. Absolute URLs, fragments and bodies on GET or HEAD are rejected. |
| `http.post path, data` | Send a JSON body when supplied. PUT, PATCH, DELETE and OPTIONS use the same lowercase method convention. |
| `request.expect 201` | Assert an exact numeric status and return the decoded body. Diagnostics identify the method and pathname. Keep private data out of paths. |
| `request.status()` | Return the numeric status without decoding JSON. A 4xx or 5xx response is a valid observation. |
| `request.response()` | Return status, a Headers object and the decoded body. Inspect a redirect's location without following it. |
| `http.close()` | Reject new work on all views, wait for submitted requests and stop the owned app. Repeated calls share teardown. |

Bodies are buffered. JSON and +json responses become values, text types become strings and other content becomes a Buffer. An empty body yields `missing`. JSON null yields `nothing`. For large downloads, streaming or a browser's cookie behavior, use a suitable transport or the browser suite.

## Run the entire cafe contract

Switch to the Wardell checkout root. Follow [the acceptance setup](acceptance.md#run-the-cafe-tests-without-a-browser) to install dependencies and build Wardell.

- `npm run test:cafe-spec` runs seven scenarios against fresh memory cafes. They include the $13.85 receipt, customer isolation, sign-in, menu lookup, validation, quantity removal and concurrent writes.
- `npm run test:sql` runs the same seven scenarios on fresh SQLite files and on disposable PostgreSQL databases when WARDELL_PG_BIN is set. [SQL setup](sql.md) explains the test inputs.
- `npm run test:mongo` runs the same scenarios on disposable MongoDB databases before the storage and restart checks. Set WARDELL_MONGOD to a local mongod executable. The harness supplies the temporary port and explicitly seeds each cafe. It ignores inherited MONGO_URI.
- [Full acceptance instructions](acceptance.md) cover the original Express comparison, the existing API tests and both built browser clients.

[Client source](../src/testing.mamba) · [Client tests](../tests/testing.mamba) · [Startup guide](boot.md)
