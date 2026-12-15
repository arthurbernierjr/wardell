# Wardell public reference

Use this guide alongside the [notes API](../starter/app.mamba). Start with a factory that builds an application. Export the factory with `share createApp`. The CLI calls it with the environment and owns the listener. A script that starts a listener or opens a database itself should call `waitForIt app.stop()` in a `regardless` block.

## Write and test one endpoint

Save the following in the generated project as `tests/prices.spec.mamba` and run `npm test`. Decide what the cafe should charge for two burgers before you run it. Then change the price in the controller and watch the receipt assertion fail.

```mamba
grab {test} from 'node:test'
grab assert from 'node:assert/strict'
grab {application, input, reply} from '@codecomeup/wardell'
grab {client} from '@codecomeup/wardell/testing'

test 'only the kitchen sets the price', (t) ->
  app = application()
  ticket = input.object qty: input.integer min: 1, max: 99
  app.post '/tickets', (ctx) ->
    {qty} = ctx.body ticket
    reply 201, totalCents: qty * 595

  http = waitForIt client app
  t.after -> http.close()
  waitForIt http.post('/tickets', {qty: 2, price: 1}).expect 400
  bill = waitForIt http.post('/tickets', {qty: 2}).expect 201
  assert.equal bill.totalCents, 1190
```

## Application and routing

Import `application`, `env`, `router`, `reply`, `problem`, `input`, `Model`, `Embedded` and `Account` from `@codecomeup/wardell`.

| Call | Contract |
| --- | --- |
| `application options` | Returns an independent app. The default listener uses loopback and a free port. Override with `host` and `port`. |
| `env settings` | Snapshot text settings. Use `get`, `required`, `port` and `secretOrTemporary`. Temporary secrets require explicit development or test mode. The CLI does not load a .env file. |
| `router '/api'` | Declare a prefix and add get, post, put, patch, delete, head or options handlers. Use literal segments and named parameters like `/orders/:id`. Declare a specific HEAD before GET on the same path. |
| `app.mount api` | Copy a router’s current declarations. A mounted Express app keeps its own middleware behavior. `app.use` registers Express middleware in order. |
| `api.group path, define` | Nest routes synchronously. Middleware between the path and callback runs before the controller. `api.authenticated define` guards a group. |
| `api.resources path, actions` | Register supplied index, create, show, update and destroy actions. Update serves PUT and PATCH. |
| `app.routes()` | Return explicit routes with method, path and a flag for Wardell authenticated groups. Custom guards can require a token even when the flag is false. Express middleware, page routes and health probes are separate. |
| `app.handler` | Access the Express handler. Readiness follows Wardell’s own listener. |

Controllers receive `ctx`. Read route data through `ctx.param 'id'`, `ctx.params`, `ctx.query` and `ctx.headers`. Request-local values live in `ctx.state`. Use `ctx.request` and `ctx.response` for Express integration. The last expression becomes JSON. An absent result sends 204. An explicit `reply 404` keeps status 404 with an empty body. Use `reply 201, data` for a custom status or `panic problem 409, 'Cart changed'` for an intentional public error. Unexpected exceptions normally return 500 with a generic message.

### Validate before saving

Define readers once. Pass a reader to `ctx.body` or as the second argument to `ctx.param`. JSON parsing precedes application routes and accepts up to 100 KiB. A schema error returns 400 with `msg` and `errors`. To use 422 for schema errors, set `validationStatus: 422`. Malformed JSON still returns 400.

When Wardell hosts a whole app with its own body parser, create the host with `application json: no`, then call `host.mount child`. This delegates parsing for the entire host. The child must enforce its own content type and size limits. For example, Kofu can verify a session before parsing a server action. Leave the default enabled for ordinary Wardell JSON routes.

| Input reader | What it accepts |
| --- | --- |
| `input.object shape` | Exactly the declared fields, including in nested objects. All declared fields are required. |
| `input.empty()` | No parsed body or an empty object. |
| `input.text trim: yes, min: 1, max: 120` | Text measured after trimming. |
| `input.integer min: 0`, `input.boolean()` | Whole numbers or booleans of the actual JSON type. |
| `input.email normalize: yes` | A mailbox address, trimmed and lowercased with this option. |
| `input.password min: 12, maxBytes: 72` | A password within the length and byte limits. Use `forLogin: yes` when checking an existing credential. |
| `input.objectId()` | A 24-digit hexadecimal ID, returned in lowercase. Check ownership separately. |

## Models and data

Declare a `blueprint` that inherits from `Model`. Use `@text`, `@email`, `@integer`, `@boolean` or `@password` for scalar fields. `@timestamps()` manages the creation and update times. `@unique ['title']` declares a unique key. Use `@index` for lookup order. Inspect declared fields through `Note.schema()` or `app.models()`.

Use `@belongsTo` to hold a related ID, `@hasMany` for the inverse lookup and `@embedsMany` with an `Embedded` blueprint for owned rows. A receipt can keep a price in an `@snapshot` even when the live menu changes. Wardell does not automatically cascade deletes.

Import `memory`, `mongo`, `sqlite`, `postgres` or `configured` from `@codecomeup/wardell/data`. Pass an adapter and the root models when creating the app. The [starter factory](../starter/app.mamba) shows how to select a store. `configured env(settings)` selects one explicit database or returns nothing. The starter requires persistent storage in production.

| Adapter | Lifetime and dependency |
| --- | --- |
| `memory()` | In-process records belong to the app. A new app gets a fresh store. |
| `sqlite filename` | Built-in Node SQLite runs on a worker. A file survives restarts. A direct `:memory:` connection loses its data on close. |
| `postgres uri` | PostgreSQL 15 or newer, a named database and the optional pg driver. |
| `mongo uri` | A named MongoDB database and the optional mongodb driver. |

Call `waitForIt app.connect()` in offline scripts. In a controller or an `app.run` callback, call model methods directly. Outside that scope use `app.collection Note`. Await persistent operations. Memory operations also work with `waitForIt`.

| Operation | Result |
| --- | --- |
| `create values`, `update id, values`, `delete id` | Insert a validated record, patch an existing one or return a deletion flag. An update on an absent ID returns nothing. |
| `find id`, `findOne filter` | One match or nothing. `where filter` builds a scalar equality query. |
| `withRelation 'category'`, `select 'name', 'category.name'` | Request related rows, then project public fields. A projection returns plain objects. Request the ID explicitly if needed. |
| `all()`, `ascending 'title'`, `latest 'updatedAt'` | Execute a list query. Add a unique tie-breaker when order matters. |
| `findOrCreate key, values`, `upsert key, values` | Keep an existing match or update it respectively. Both create a missing record. Back the selector with a unique index. |
| `revise record, edit, options` | Compare identity, revision and optional guard. Return the edited draft synchronously. Set retries only for a pure edit that is safe to replay. |

### SQL changes

Use `app.transaction work` on a connected SQL application to commit several writes together. Await all operations. A failed statement or uncaught error rolls back the group. A model read inside a rolled-back transaction cannot be revised. Reload it outside that transaction. Nesting is unsupported. A callback deadline cannot undo external actions. Check the outcome of a disconnected write before retrying.

The adapter’s second argument accepts `maxQueue` (128), `queueMs` (1000) and `transactionMs` (10000). PostgreSQL takes `poolSize` (10) and `statementLimit` (0). Wardell reads PostgreSQL results by column position and decodes them using each query’s field names. Named statements are opt-in. With `statementLimit: 64`, each connection prepares a named statement on first use. Subsequent calls still send fresh parameters and read live data. Once the pool reaches the limit, new query shapes run unnamed. Use `statementLimit: 0` for connection proxies that cannot preserve prepared statements. SQLite takes `busyTimeoutMs` (1500) for lock contention after admission. A saturated queue returns 503. SQLite keeps a single worker, so simultaneous orders may wait behind writes.

Startup checks the stored schema. To append nullable scalar columns without defaults or add indexes, compare two same-named model versions with `store.preview Previous, Current`. Back up the database, rehearse on a copy, stop writers and run `waitForIt store.migrate Previous, Current` offline. The migration runs inside a transaction. Backfill existing rows **before** introducing a default on a nullable column. Otherwise a hydrated model can show the default while a filter or projection still sees an absent value. Plan destructive changes separately.

Text readers and model fields reject NUL and unpaired UTF-16 surrogates. A complete emoji is valid. Sorting follows each store’s comparison rules. For example, memory compares UTF-16 code units while SQLite’s binary order compares encoded bytes. Use a numeric rank and a stable tie-breaker when different stores must display the same sequence.

## Authentication

Import `bearer` from `@codecomeup/wardell/auth`. Declare an `Account` with a unique email and private password. Supply `account`, `key` and optionally `lifetime`, `subject`, `fields` and `unauthorized` to `bearer`. Pass the result as `auth` on the app. Use a separate randomly generated secret of at least 32 bytes. Defaults include a 24-hour lifetime and a `user._id` subject.

Use `User.register` for a new password or `User.authenticate` for login. Only a verified account in that same request can receive a token through `ctx.auth.issue user: user`. When registering inside a transaction, wait for commit before issuing the token. The issuer expires when the request ends. Use `User.duplicate issue, 'email'` to recognize an email conflict. An authenticated route loads the current account as `ctx.user` and sets `ctx.auth.expiresAt`. Filter records by owner in your own controller. Without a bearer configuration, authenticated groups rely on earlier trusted middleware to set `req.user`.

Set `authThrottle` to the list of account POST paths to share a per-address budget of 30 requests a minute in that process. Account endpoints still need deployment-specific abuse controls. Never include passwords or private records in page data.

## Operations and CLI

- `wardell new my-notes` creates an API. Append `--kofu` for a page, server entry and browser entry. The generator refuses an existing path.
- `wardell check [path]` compiles without execution. `wardell test [path]` runs test files with the Wardell database settings removed. Tests that explicitly open a database must select a disposable one.
- `wardell routes --json` inspects explicit paths. `wardell seed` runs the registered routine without listening. Use `app.seed work` and `app.runSeed()` for manual setup, or opt into `onBoot: yes`.
- `wardell dev` watches development files. `wardell start` uses the current environment. Both accept `--app file.mamba`, as do routes and seed.
- `wardell build` prepares Kofu pages. Use `app.kofu` for that build or `app.frontend` for a trusted static directory. Register one before startup. Set KOFU_ORIGIN and a separate KOFU_SESSION_KEY for Kofu outside development. Wardell routes own writes.
- `app.start()` resolves to the listener address. `app.status()` reports idle, seeding, starting, listening or stopping. Await `app.stop()` before restarting. The HTTP drain deadline is `shutdownMs` (5000 by default). Database cleanup can take additional time.
- `/_wardell/live` checks the listener. `/_wardell/ready` also checks the adapter and optional `ready` callback. The callback receives an AbortSignal. Only true passes. Probes share a deadline of `readyTimeoutMs` (1000 by default). Probes bypass the `maxRequests` limit of 512 open responses.

## Testing

Import `client` from `@codecomeup/wardell/testing`. Pass an idle application. The client opens a free loopback port, even when the app names another host. Set `timeoutMs` to change the default five-second request deadline. Call `http.bearer token` to make a signed-in view of the same session. Requests start on the first `status()`, `expect code` or `response()` and execute only once. Close any view to release the shared listener.
