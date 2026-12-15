# Goat Cafe acceptance

The [Wardell cafe](../spec/goat-cafe/app.mamba) uses one [route table](../spec/goat-cafe/routes/api.mamba), [controller set](../spec/goat-cafe/controllers), [model catalog](../spec/goat-cafe/models), [seed](../spec/goat-cafe/database/seed.mamba) and [cart service](../spec/goat-cafe/services/Cart.mamba) on all four stores. The original Express app is the comparison.

The harness copies [the complete Wardell backend](../spec/goat-cafe) into the fixture. HTTP tests call its factory. Browser tests launch the [Wardell CLI](cli.md) with `start --app domain/app.mamba`. The memory cafe seeds itself. The persistent fixture runs the explicit `wardell seed --app domain/app.mamba` command once, before the first request. Static Wardell journeys check that refreshing `/orders/new` returns the built homepage and that a missing script and an unknown API path return JSON 404s.

The Wardell journey submits an invalid signup and reuses the same email for a successful signup. It then rejects undeclared price, owner, total and paid fields on a populated cart and checks that the entire order, including its revision, is unchanged. The Kofu client sends only the account fields declared for signup or login.

The Wardell journey checks three 95-cent cupcakes at exactly $2.85. Eight simultaneous cart reads must produce one ID, four additions must retain four units and competing checkouts must produce one 200 and one 409. The tests inspect the same collections after HTTP requests, change a live price and read the paid quote again.

## Run the cafe tests without a browser

From a Wardell checkout, run `npm ci`, `npm run build`, then `npm run test:cafe-spec`. That script invokes `wardell test spec/goat-cafe/tests`. The [seven scenarios](../spec/goat-cafe/tests/cafe.spec.mamba) cover all ten endpoints. Each opens an application on a temporary loopback port through [the testing client](testing.md). No original Goat Cafe checkout is needed. The memory suite also runs in `npm test`.

Run `npm run test:mongo` with WARDELL_MONGOD set to repeat those scenarios on MongoDB. The launcher starts its own database process and allocates a different database name for every app. The original HTTP comparisons below still use an independent request helper.

## Test the package a consumer installs

The [full release run](release.md) installs Wardell from the candidate tarball in each disposable cafe. To repeat just the browser matrix or the benchmark this way, set WARDELL_ARCHIVE to the absolute archive path before running the command. The harness verifies which file the app resolves. With WARDELL_ARCHIVE unset, it links the development checkout for faster iteration. Both modes use the reference app’s existing toolchain and the Kofu workspace for the second browser client.

## Run from a clean checkout

Install Wardell with `npm ci`. Set `GOAT_CAFE_DIR` to the original mamba-goat-cafe checkout with its dependencies already installed. Install its Playwright Chromium version, using `PLAYWRIGHT_BROWSERS_PATH` if needed. Then run `npm run test:all`.

The default run builds a disposable copy, exercises the original model, API, client and security suites and runs all ten routes over HTTP. Chromium signs up, orders food, changes quantities, checks out, reads history, signs out and logs back in at desktop, tablet and phone widths. The reference Express app and the Wardell app must pass the same browser assertions. The Wardell app mounts its own router. It never mounts the reference Express app.

For the complete matrix also set these four variables before running the command.

- `KOFU_PACKAGES` points to the Kofu packages workspace with its built registry archive and installed core dependencies. The harness builds a second client from the Kofu cafe source and verifies the browser dependency version against the archive. This checks a workspace-built client, not an independent Kofu registry installation.
- `MAMBA_ARCHIVE` points to the MambaScript 2.0.4 tarball. With KOFU_PACKAGES, this adds a [native Kofu build](kofu.md) on each store. The fixture installs the two archives offline with lifecycle scripts disabled. Cache their transitive dependencies first, including esbuild for your platform. The harness uses the original styles and services, splits the cafe browser entry at store creation and supplies a public route tree for the server.
- `WARDELL_PG_BIN` points to the directory containing PostgreSQL 15+ initdb and pg_ctl. Run as an ordinary user. The test cluster uses its own private Unix socket with TCP disabled. SQLite always uses new temporary files.
- `WARDELL_MONGOD` points to a local mongod executable. The fixture requires the optional Mongoose dependency in Goat Cafe. The launcher starts its own loopback database with a new data directory and port. It ignores inherited MONGO_URI. No existing database is used.

| Client | Express memory | Wardell memory | Express MongoDB | Wardell MongoDB | Wardell SQLite | Wardell PostgreSQL |
| --- | --- | --- | --- | --- | --- | --- |
| Decision and React | Required | Required | Required | Required | Required | Required |
| Kofu | Required | Required | Required | Required | Required | Required |
| Kofu with Wardell page rendering | — | Required | — | Required | Required | Required |

Check the log for 16 HTTP journeys and 16 browser suites, each with two scenarios. The four integrated runs verify the rendered sign-in page and a session check on order URLs, then exercise the full client. The original four non-browser suites run once. The harness also replays the 15 original API tests over HTTP against Wardell on each enabled store. The disposable helper directs Supertest to a seeded Wardell listener in a separate Node process. Assertions are unchanged. The Wardell listener must expose ten routes with eight marked as authenticated. Browser setup replaces the fixture secret with a fresh value and selects the isolated Mongo server when requested. All browser assertions remain intact. Generated screenshots stay in the temporary test tree.

Run `npm run test:production` to exercise overload, timeout, migration and failure handling. With WARDELL_PG_BIN the suite stops its own PostgreSQL server mid-transaction and checks that the same authenticated cafe client can still read the original menu after recovery. See [operating limits](sql.md).

For SQL checks, `npm run test:sql` runs eight independent cafe instances per engine across seven native tests. Two additional connections race seeds, cart updates and checkout. Dropping an index on a disposable test model must prevent initialization. The restart test verifies a paid quote before and after a fresh seed.

For MongoDB checks also run `npm run test:mongo`. This uses a separate disposable data directory, counts menu and inverse queries, inspects field projections and physical indexes, races two application connections and restarts mongod before reading stored orders without reseeding. A final offline seed checks that the edited price resets while the paid receipt survives.

## Compare authenticated menu reads and cart edits

With the same Goat Cafe checkout, run `npm run bench:cafe` on an otherwise idle machine. The memory comparison runs first. With `WARDELL_MONGOD` set, the second comparison runs the original Mongoose store and the Wardell adapter on separate collections in the same disposable MongoDB instance. The harness creates separate accounts, checks menu parity, adds one hamburger to each cart and warms each listener. Six alternating rounds measure 600 menu reads per listener with six workers, then six alternating rounds measure 100 sequential edits per listener. Each edit alternates between one and two hamburgers. Every response is parsed and checked. The script reports median throughput and the median of each batch’s p95 latency. A final phase measures six alternating signup and login pairs after warmup. Token checks happen outside the timed interval. The original cafe and Wardell use different bcrypt costs. Client and server share one process. These local measurements do not predict production capacity.

When both Kofu build inputs are supplied, the API benchmarks run with Kofu mounted. A separate six-round test measures rendered sign-in pages, including hydration data. It excludes browser execution, asset downloads and the time to compile the app.

After the matched batches, [six independent customers](../tests/cafe/sustain.mamba) each request four menus and change one quantity in a loop. Set WARDELL_LOAD_SECONDS to 1–120 to change the default 30 seconds per store. Every HTTP response must have status 200 and the expected menu or totals. HTTP histograms include parsing the response. Database timings include the driver round trip after admission, including any SQLite worker wait or PostgreSQL connection checkout. They exclude Wardell model validation, queue admission and response encoding. The SQL channel exposes only elapsed milliseconds and a read flag.

The event-loop histogram samples at 10 ms. A result near 10 ms is the sampling interval. RSS is sampled every 250 ms plus the endpoints. It includes the HTTP client, server, SQLite worker where applicable and the Node runtime. PostgreSQL and MongoDB have separate processes. Heap measurements cover the main thread. These short samples cannot establish a memory leak or a safe production capacity.

The reference backend supports memory and MongoDB. For SQLite and PostgreSQL the benchmark reports Wardell alone under the same six-round workloads. It makes no comparison against a different store running Express.
