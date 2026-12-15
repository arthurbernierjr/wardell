# Keep an order after the server stops

A customer buys a burger for $5.95. You change its price to $8, restart the cafe and open yesterday’s receipt. Which price belongs there?

The dish in the menu should cost $8. The customer paid $5.95. Wardell stores the current price in the Item table and copies the agreed price into a line on the Order row. Both SQL adapters preserve that distinction, including when two servers edit the same cart.

## Choose a store

| Store | Starter and cafe setting | Good first use |
| --- | --- | --- |
| SQLite | SQLITE_FILE, a writable file path | A local app with one process and modest write traffic |
| PostgreSQL 15+ | POSTGRES_URI, a URL naming a database | An app shared by several server processes |
| MongoDB | MONGO_URI, a URL naming a database | An existing Wardell document store |
| Memory | Leave all three unset in development | A disposable example |

Choose exactly one setting for persistent data. Blank values and multiple destinations fail before a seed runs. The cafe also needs a stable SECRET for persistent stores. The CLI reads the environment you supply. It does not load a .env file.

## Run a SQLite cafe

Use a new practice directory. From the Wardell checkout, with dependencies installed and no other database settings in your shell, run the following.

```sh
npm run build
export SQLITE_FILE="$(mktemp -d)/cafe.sqlite"
export SECRET="$(openssl rand -hex 32)"
export NODE_ENV=development
./dist/wardell.js seed --app spec/goat-cafe/app.mamba
./dist/wardell.js start --app spec/goat-cafe/app.mamba
```

Open `/_wardell/ready` on the printed address. Expect a JSON response with `ready` set to true. The menu endpoint requires a signed-in customer. Stop and restart in the same shell with just the last command. The file and key stay the same. Running the seed again restores the sample menu prices. Paid receipts keep the previous quotes. For the complete browser experience see [the cafe harness](acceptance.md).

SQLite comes from Node’s built-in `node:sqlite` module. The tested Node 24 runtime emits an experimental warning. Each application owns one worker thread with a synchronous connection and a cache of up to 128 prepared statements. A busy writer holds up other work on that connection. HTTP traffic and timers continue on the main thread. Keep the database, journal and sidecar files outside public directories. Use a stable absolute filename if the working directory can change. For a connection-local test use `sqlite(':memory:')` directly. Closing it discards its data.

## Switch to PostgreSQL

Stop the server, unset SQLITE_FILE and set POSTGRES_URI through your environment to a dedicated PostgreSQL database. The URL must include the host and database name. Keep the optional `pg` driver installed. The first connection creates tables in the public schema and needs permission to do so. Wardell uses the database you named and never creates a production database for you. Run the seed and start commands above. The new database begins with its own records. Changing settings does not migrate data.

Each application has its own pool. Startup takes a transaction-scoped lock while initializing the schema. Every write uses the database's constraints, including writes issued by other app instances. A lost idle connection produces a warning. The readiness probe asks the database to answer a query.

## Use a blueprint directly

Save this as `reading.mamba` inside an installed project. Run `./node_modules/.bin/mamba --strict reading.mamba` twice with a local MambaScript executable. The second run should show the same ID and title.

```mamba
grab {application, Model} from '@codecomeup/wardell'
grab {sqlite} from '@codecomeup/wardell/data'

blueprint Book inheritsFrom Model
  @text 'title', trim: yes, unique: yes

app = application models: [Book], database: sqlite('reading.sqlite')
attempt
  waitForIt app.connect()
  books = app.collection Book
  book = waitForIt books.findOrCreate title: 'Computer Power and Human Reason'
  present book._id, book.title
regardless
  waitForIt app.stop()
```

For PostgreSQL import `postgres` from the same module and use `postgres(process.env.POSTGRES_URI)`. To follow the starters, import `env` from Wardell and `configured` from the data module. `configured(env(process.env))` returns the selected adapter or `nothing` when no setting exists. The application decides whether memory is appropriate.

## What gets stored

- One table per top-level model. For example, the cafe creates `wardell_Order`. Identifiers use ASCII letters, digits and underscores and have a 63-character limit including the table prefix. Names must differ beyond case.
- IDs, relationship keys and ISO timestamps use text. Integer fields use SQLite INTEGER or PostgreSQL BIGINT with Wardell's safe-integer checks. Booleans use SQLite integers or PostgreSQL booleans. An absent optional field maps to SQL NULL.
- Embedded lines and snapshots use JSON text in SQLite and JSONB in PostgreSQL. A projected read fetches the needed top-level columns. Wardell trims nested JSON to the requested leaves before returning a public projection.
- `belongsTo` stores an ID. `hasMany` is a lookup. The relation planner batches up to 900 distinct IDs per query. There are no automatic foreign-key constraints or cascading deletes.
- A partial unique index on user where isPaid is false allows one open cart per customer. A paid cart releases that slot. Optional unique keys distinguish absent values from empty strings and zero.

## Why two checkouts cannot both succeed

```text
                         order A, revision 4, unpaid
                              /                \
                     server one              server two
                     update A                update A
                     if revision = 4         if revision = 4
                     and unpaid              and unpaid
                               \              /
                       one guarded update wins
                          /                 \
                 revision 5, paid        zero rows changed
                 receipt saved           HTTP 409
```

Wardell writes the row only if its ID, revision and caller's guard still match. A retry re-reads that same ID. It cannot charge a newly opened cart. The cafe exercise simulates checkout and never processes a payment. A guarded edit protects one row. Several independent writes are separate operations unless you group them.

## Change two prices together

Suppose the cafe promises a new price on two dishes starting at noon. If the second dish is missing, the first price must stay where it was. On a connected SQL application, put both changes inside one callback. Both static model methods and `app.collection(Item)` use the same transaction.

```coffee
grab Item from './models/Item.mamba'

changePrices = (app, firstId, secondId) ->
  app.transaction ->
    first = waitForIt Item.update firstId, priceCents: 625
    panic make Error 'First dish missing' unless first
    second = waitForIt Item.update secondId, priceCents: 395
    panic make Error 'Second dish missing' unless second
    [first, second]
```

Wait for the returned promise before announcing the new prices. A successful callback commits and returns its result. A thrown error, rejected promise or failed database statement rolls back the transaction. Let validation errors propagate. Await every operation and keep the callback short. A timeout prevents later SQL work in that callback but cannot cancel an email, HTTP call or arbitrary user code. Run those actions separately. Never blindly repeat a write after losing contact during commit.

Transactions are scoped to one app. Models read or saved inside the callback may be revised there or after a successful commit. If the transaction rolls back, reload the record. Passing a retry count cannot revive a discarded revision. Nested transactions are rejected. PostgreSQL leases one client and uses the database's default isolation. SQLite starts with BEGIN IMMEDIATE and reserves its worker until the transaction ends. Other callers wait for capacity. The memory and MongoDB adapters do not implement this API.

## What happens under pressure

A request waiting for a connection should not consume memory forever. Configure the adapter directly if the defaults need adjustment.

```coffee
grab {postgres} from '@codecomeup/wardell/data'

database = postgres process.env.POSTGRES_URI,
  poolSize: 6
  maxQueue: 32
  queueMs: 500
  transactionMs: 3000
```

| Control | Default | Meaning |
| --- | ---: | --- |
| `application` option `maxRequests` | 512 | Open HTTP responses per app. Liveness and readiness bypass the limit. |
| `statementLimit` | 0 | Maximum distinct parameterized statements named per PostgreSQL pool, from 0 to 512. Leave it at 0 for proxies without prepared statement support. Try 64 for a stable workload and compare the results on your own queries. |
| `poolSize` | 10 | PostgreSQL connections per app, from 1 to 100. Keep room for other processes. |
| `maxQueue` | 128 | Waiting SQL operations per app. Zero rejects immediately when full. |
| `queueMs` | 1,000 | Maximum time to wait for admission. An expired operation never starts. |
| `busyTimeoutMs` | 1,500 | SQLite only. Wait for a database lock after admission, from 1 to 60,000 ms. |
| `transactionMs` | 10,000 | Time allowed for callback work after BEGIN. Rollback and driver cleanup may take longer. |

SQLite runs one synchronous handle on a dedicated worker. Up to eight ordinary messages can be in flight. The worker executes them in order. A file-backed store requests WAL mode with FULL synchronization and waits up to 1,500 ms for a lock during normal traffic. Node may print an experimental SQLite warning. PostgreSQL defaults to a five-second connection timeout, a 1.5-second runtime lock timeout, a ten-second statement timeout and a 15-second client query timeout.

At capacity, Wardell returns 503 with a one-second Retry-After header. An unavailable SQL store can produce the same response. Check `/_wardell/live` for the HTTP process and `/_wardell/ready` for its ability to serve requests. If PostgreSQL restarts, leave the app running and recheck readiness. A failed SQLite worker requires a stop and restart of that application.

## Add a column without dropping data

Keep the previous and next versions of a model in separate modules with the same blueprint name. For example, save the starter’s original Note in a second file before appending `@integer 'rank'` to the current Note. Previewing a change compares the two definitions without connecting.

```coffee
grab {sqlite} from '@codecomeup/wardell/data'
grab Previous from './models/PreviousNote.mamba'
grab Current from './models/Note.mamba'

store = sqlite 'notes.sqlite'
present store.preview Previous, Current
```

Read the proposed statements, back up the database and rehearse on a copy. Stop writers and run `waitForIt store.migrate Previous, Current` from an offline script. Restart with Current. Existing rows have no rank until you assign one.

The migrator checks the previous signature and physical schema under a lock, then applies trailing nullable scalar columns without defaults and new indexes in one transaction. A duplicate that prevents a unique index also rolls back the preceding column changes. Repeating the same migration on an already verified target is safe. Removed or reordered columns, changed storage kinds and removed indexes are refused. Schema signatures cover storage, so review validation and default changes separately. Before adding a default to an existing nullable field, backfill any missing values explicitly. Otherwise a hydrated model can show a value that a filter or projection cannot find.

## Schema changes and testing

The first connection records the table layout and physical index definitions in `_wardell_schema`. Subsequent connections check those definitions. A mismatch stops startup. Wardell does not automatically rewrite existing tables, rebuild missing indexes or backfill data. The explicit adapter migration above is separate from startup.

Run `npm run test:sql` for SQLite. To include PostgreSQL set WARDELL_PG_BIN to the directory containing initdb and pg_ctl, then run the same command as an ordinary user. The test cluster uses a private Unix socket. The suite ignores application database settings and checks simultaneous seeds, revision conflicts, schema drift, projections, receipt history, restarts and the full set of [native cafe tests](../spec/goat-cafe/tests/cafe.spec.mamba).
