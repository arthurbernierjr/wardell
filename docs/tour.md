# Follow a request through Wardell

Start with the [API starter](../README.md#create-an-api) or the [Kofu starter](../README.md#add-a-kofu-page). Follow a request into a controller, then a model, then a database. For a complete order, read the [Goat Cafe walkthrough](../spec/goat-cafe/README.md).

## Learn in a generated project

Keep a **starter terminal** in the generated [notes API](../README.md#create-an-api). The supplied test is `my-notes/tests/notes.spec.mamba`. Each question below is optional. As you try one, create the file in the Test column inside `my-notes/tests` and copy the example from its linked page. Run `npm test` from `my-notes`. Predict what will happen when you change one condition, then run the tests again.

| Question | Test | What to watch |
| --- | --- | --- |
| [Which check answered the request?](middleware.md) | `counters.spec.mamba` | The same JSON gets different responses at two counters. |
| [Which dishes belong on the pickup list?](queries.md) | `pickup.spec.mamba` | A saved query reads fresh data after an update. |
| [Can two open tabs lose an addition?](writes.md) | `cart.spec.mamba` | Retrying an edit works only while the same cart stays open. |

Stop any starter server with Ctrl+C. Leave this terminal in `my-notes` for the SQLite exercise.

## Try the server

Use Git, Node 22.15 or later and npm. Open a **checkout terminal** in the parent directory of `my-notes`. Clone Wardell beside it. If you already have the source, enter the Wardell repository root and start at `npm ci`. The `npm start` command builds the package before starting the welcome server.

```sh
git clone --branch release https://github.com/arthurbernierjr/wardell.git
cd wardell
npm ci
npm start
```

Open the loopback address printed by Wardell. The first request should answer with `{"message":"Welcome to Goat Cafe"}`. Visit `/_wardell/live` and `/_wardell/ready` on the same server, then press Ctrl+C. Set `PORT` to request a specific port.

[The welcome example](../examples/welcome.mamba) uses this public API.

```mamba
grab {application} from '@codecomeup/wardell'

app = application()
app.get '/', -> message: 'Welcome to Goat Cafe'

address = waitForIt app.start()
present address
```

## Routing

A controller is a function that receives one request context. Its last expression becomes the response. For instance, a request to `/api/menu/42?size=small` on this app returns `{"id":"42","size":"small"}`.

```mamba
grab {application, router} from '@codecomeup/wardell'

menu = router '/api'
menu.get '/menu/:id', (ctx) ->
  id: ctx.param 'id'
  size: ctx.query.size

app = application()
app.mount menu
present app.routes()
present waitForIt app.start()
```

See [Routing and controllers](routing.md) for groups, middleware, request data and resources.

## Validate a cart edit

Build the reader once. Pass it to `ctx.body` before calling the cart service. A quantity of zero removes a line. An extra field such as `priceCents` stops the request with HTTP 400.

```mamba
grab {input} from '@codecomeup/wardell'

quantity = input.object
  itemId: input.objectId()
  newQty: input.integer min: 0, max: 99

change = (ctx) ->
  edit = ctx.body quantity
  Cart.change ctx.user._id, edit.itemId, edit.newQty
```

This excerpt assumes the cafe's authenticated route and cart service. The [input guide](input.md) includes a standalone example and shows how to use field errors in a form.

## Authenticate a customer

Call `User.register` to create a customer or `User.authenticate` to check a login. The [Goat Cafe handlers](../spec/goat-cafe/controllers/accounts.mamba) issue a 24-hour token after either succeeds. A protected route gets the current account through `ctx.user`.

```mamba
login = (ctx) ->
  user = waitForIt User.authenticate ctx.body credentials
  if user then ctx.auth.issue user: user
  otherwise reply 400, 'Bad Credentials'
```

This excerpt assumes the cafe's credentials reader and bearer configuration. [Run a complete example](auth.md) with a disposable key, two account endpoints and a private profile.

## Boot a cafe

The [Goat Cafe factory](../spec/goat-cafe/app.mamba) registers one menu seed and serves a browser build after its API routes. Stay in the **checkout terminal** at the Wardell root. If you skipped the welcome server, install with `npm ci` and run `npm run build` first. Try the API in memory.

```sh
unset SQLITE_FILE POSTGRES_URI MONGO_URI
NODE_ENV=development ./node_modules/.bin/mamba spec/goat-cafe/server.mamba
```

Open `/_wardell/ready` at the printed address, then stop the cafe with Ctrl+C. The browser UI requires a client build in `public`. See [configuration, persistent setup and browser routing](boot.md) for the difference between restarting the cafe and refreshing its menu.

## Application API

Each call to `application()` owns a separate Express 5 app and HTTP listener. Importing Wardell has no network or signal side effects.

| API | Behavior |
| --- | --- |
| `app.get path, handler` | A function receiving the request context. Return a value or a promise. Scalars and null become JSON. An absent result becomes 204. |
| `reply 202, payload` | Return an explicit HTTP response. A plain object with a status field is still data. |
| `panic problem 409, 'Cart changed'` | Return a deliberate public error with a JSON `msg`. Keep sensitive data out of this message. Unexpected failures default to a generic 500. |
| `app.use middleware` | Register a standard Express middleware in declaration order. |
| `app.mount router` | Install a snapshot of a Wardell router, including its middleware. |
| `app.routes()` | Inspect explicit Wardell methods, paths and authentication requirements. |
| `app.mount existingApp` | Run an existing Express app at the root. Its routes retain their own response and error policies. |
| `app.handler` | Access the Express request handler for integration tests. Readiness tracks the Wardell listener. |
| `env(settings)` | Capture text settings for one app. Read values with get, required, port or secretOrTemporary. |
| `app.seed work, onBoot: yes` | Run setup in the app's model scope before listening. Omit onBoot for manual setup. |
| `app.runSeed()` | Await an explicit seed with no listener. Call app.stop() when the script finishes. |
| `app.kofu context: -> {list: notes.index}` | Hand page requests to the built Kofu router. Use either this or app.frontend. |
| `app.frontend 'public', fallback: 'index.html'` | Serve a trusted build after routes. Keep /api and /_wardell out of the default fallback. |
| `app.start()` | Resolve the listener address. By default the OS selects a free loopback port. Repeated starts share the current bind. |
| `app.stop()` | Stop accepting connections, drain existing requests and enforce the shutdown deadline. Await completion before restarting. |
| `app.status()` | Read idle, seeding, starting, listening or stopping. |

Options include `host`, `port`, `ready`, `readyTimeoutMs` (default 1000) and `shutdownMs` (default 5000). A readiness callback receives an AbortSignal. Only a resolved true is healthy. A failed or timed-out probe returns 503. Concurrent calls share a single probe. If a dependency ignores cancellation and never settles, readiness stays unavailable while liveness continues. A connected adapter supplies its own readiness check before the optional callback. Without either check, readiness follows listener state.

Use `validationStatus: 422` to send schema failures as 422. The default is 400. Malformed JSON still returns 400. JSON parsing runs before the application router and has a 100 KiB limit. Mounted apps must accept a pre-parsed JSON body. Raw-body consumers require a separate integration. Unknown routes fall through to a JSON 404 unless a mounted app or the configured frontend has already responded.

## Models

In the **checkout terminal**, save this block as `item.mamba` in the built Wardell root.

```mamba
grab {Model} from '@codecomeup/wardell'

blueprint Item inheritsFrom Model
  @text 'name', trim: yes
  @integer 'priceCents', min: 0
  @timestamps()

  price: -> @priceCents / 100

burger = make Item name: 'Hamburger', priceCents: 595
burger.validate()
present burger.price()
```

The example prints `5.95`. Use `Item.schema()` to inspect the fields, or pass `models: [Item]` to `application` and inspect `app.models().Item`. See [Models and snapshots](models.md) for an example of a price that stays fixed after checkout.

## Store a record

Add these lines to the Item example to save and retrieve the burger.

```mamba
grab {application} from '@codecomeup/wardell'
grab {memory} from '@codecomeup/wardell/data'

app = application database: memory(), models: [Item]
items = app.collection Item
saved = items.create name: burger.name, priceCents: burger.priceCents
present items.find(saved._id).price()
```

Run `./node_modules/.bin/mamba --strict item.mamba` with both blocks in the file. Look for `5.95` twice, once on the original burger and once on the stored copy. Each app has its own store. Data lasts for the life of that app in this process. See [Working with memory](memory.md) for filtering, unique indexes and guarded edits.

## Read a menu

Goat Cafe stores a category ID on each item. Its [menu controller](../spec/goat-cafe/controllers/menu.mamba) loads all the categories for the page in one additional query. Within that controller you can also request just the two names a menu needs.

```mamba
menu = Item.withRelation('category').select 'name', 'category.name'
rows = waitForIt menu.ascending 'name'
```

[Load relationships and select fields](relations.md) shows the complete example, including the inverse lookup from a category to its items.

## Choose persistent storage

Return to the **starter terminal** in `my-notes`. With any memory server stopped, follow [Keep a note in SQLite](../starter/README.md#keep-a-note-in-sqlite) in Notes API. Use that shell as terminal one and a separate shell for curl. After the restart, compare the saved note’s ID. Stop dev and run `unset SQLITE_FILE` in the starter terminal before leaving it.

To try PostgreSQL 15+ separately, set only `POSTGRES_URI` to a connection URL that names a dedicated database. Seed the new store separately. Wardell does not copy data between databases.

The same model code works with `sqlite(filename)`, `postgres(uri)` and `mongo(uri)` from `@codecomeup/wardell/data`. The starters and Goat Cafe call `configured(env(settings))` to select one. Keep the optional pg driver installed for PostgreSQL. SQLite runs its built-in driver on a worker thread. See [SQL setup, transactions and additive migrations](sql.md).

By default each application admits 512 open requests, excluding health probes. Set `maxRequests` on `application` to tune this limit. The SQL adapters also bound pending work. A 503 with Retry-After means the service is temporarily unavailable. Check the result of a write before resubmitting it. A connection can drop after a commit.

Use `mongo(process.env.MONGO_URI)` in place of `memory()` and await collection operations with `waitForIt`. The [MongoDB guide](mongo.md) walks through a script that saves a dish and reads it back on a later run. The HTTP listener connects and prepares declared indexes before accepting requests.

## Test a route

Switch back to the **checkout terminal** in the built Wardell root with database settings unset. Save this standalone test there as `ticket.spec.mamba` and run `./node_modules/.bin/mamba --strict ticket.spec.mamba`. `@codecomeup/wardell/testing` starts an idle app on a free loopback port.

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

The test expects **400** for 1.5 burgers and **201** for two burgers at **1190 cents** total. One request can be inspected several times without repeating a write. Use `.status()` for competing checkouts and `.response()` for headers and body. The [testing guide](testing.md) follows two signed-in customers through the [Goat Cafe tests](../spec/goat-cafe/tests/cafe.spec.mamba).

## Verify

These optional framework checks run in the **checkout terminal** at the built Wardell root. The starter’s `npm test` runs its own tests in `my-notes`. Before any command that needs a fixture, follow [Package checks](release.md#prepare-the-inputs) to prepare its inputs.

- `npm test` builds the package, compares both MambaScript parsers, and runs the framework tests and native Goat Cafe scenarios in memory. These cover startup, frontend routing, authentication, request validation, models, relationships, projections, storage and the HTTP lifecycle.
- `npm run test:cli` checks scaffolding, startup, route inspection, strict checks, test isolation, seeding and development reloads. Run it after building.
- `npm run test:kofu` installs the three local archives offline and checks the generated project in Chromium. Set WARDELL_ARCHIVE, KOFU_ARCHIVE and MAMBA_ARCHIVE to absolute archive paths and `GOAT_CAFE_DIR` for its installed Playwright browser tools.
- `npm run test:testing` runs the client checks. `npm run test:cafe-spec` runs just the native Goat Cafe scenarios. Both use the current build.
- `npm run test:all` also runs [Goat Cafe acceptance](acceptance.md). That requires a separate fixture checkout.
- `npm run test:sql` runs SQLite and, with `WARDELL_PG_BIN` pointing to PostgreSQL's bin directory, a disposable PostgreSQL cluster. It tests the actual cafe, independent connections, revision guards, partial indexes and restart behavior.
- `npm run test:production` checks overload, write contention, transaction isolation and migration rollback. Set `WARDELL_PG_BIN` to include recovery of a live cafe after a database outage.
- `npm run test:mongo` runs the same cafe scenarios on disposable databases and checks query counts, database field selection, index enforcement, concurrent edits and persistence across a database restart. Set `WARDELL_MONGOD` to a local mongod executable.
- `npm run bench:cafe` compares authenticated menu reads and cart edits on Express and Wardell. Each app seeds its own store. Set `WARDELL_MONGOD` to include MongoDB. Standalone tests use the same workload on SQLite and, with `WARDELL_PG_BIN`, PostgreSQL. Each store then handles six customers for 30 seconds with request, event-loop and memory measurements.

[Goat Cafe application](../spec/goat-cafe/README.md) · [Acceptance and roadmap](acceptance.md)

The package contains the framework and CLI source, compiled output, both notes starters, the readme, public reference and package metadata. The cafe app and fixture harness stay in the repository. See [the release checklist](release.md) for the complete verification run.
