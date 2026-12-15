# Open Goat Cafe for the day

Imagine you change the price of a hamburger from $5.95 to $8. Then you restart the server to ship a fix. What should the next customer pay?

A persistent cafe should still charge $8. A customer who already bought a $5.95 burger should still see $5.95 on the receipt. To keep those promises, the [application factory](../spec/goat-cafe/app.mamba) makes three separate choices. It selects a store, decides when to load the sample menu, and tells Wardell where to look for the browser build.

## Start a disposable cafe

From the Wardell checkout, install the dependencies and build the framework. In a shell with no MONGO_URI, SQLITE_FILE, POSTGRES_URI or SECRET, use the [CLI](cli.md) to start the [application factory](../spec/goat-cafe/app.mamba).

```sh
npm ci
npm run build
NODE_ENV=development ./dist/wardell.js start --app spec/goat-cafe/app.mamba
```

You should see `Goat Cafe menu ready.` and a loopback URL. Visit `/_wardell/ready` on that host. You should see `{"ready":true}`. The cafe has 22 menu items. The API works without a frontend build. The root page will return a JSON 404 until there is a `public/index.html` to serve.

To see the complete ordering experience with both client builds, follow the [browser acceptance instructions](acceptance.md). The fixture puts the built client and this backend in a temporary cafe directory.

## Choose where the data lives

| Settings | Store | Signing key | Menu |
| --- | --- | --- | --- |
| NODE_ENV is development or test, no database configured | Memory | Supplied SECRET or a fresh temporary key | On first start |
| Any mode with a MongoDB URI | MongoDB | Required SECRET | Explicit seed |
| Any mode with POSTGRES_URI | PostgreSQL | Required SECRET | Explicit seed |
| Any mode with SQLITE_FILE | SQLite | Required SECRET | Explicit seed |
| Any other mode without a database | Startup fails | No temporary key | No writes |

The cafe binds to loopback. PORT is optional and defaults to 0, which asks the operating system to select a free port. Set PORT to a decimal string from 0 through 65535 for a particular binding. The app reads its settings from the calling process. It does not load a .env file.

```mamba
grab {env} from '@codecomeup/wardell'

config = env NODE_ENV: 'development', PORT: '3000'
present config.get 'NODE_ENV'
present config.port()
```

This prints `development` and `3000`. A snapshot reads its own text settings even if the caller later changes the original object. Use `config.required 'MONGO_URI'` to reject a missing or blank value. In a local demo, `config.secretOrTemporary 'SECRET'` generates one key per name per snapshot when no key is supplied. Rebuilding the demo app loses both its temporary key and its in-memory records.

For a persistent cafe, choose a dedicated store and a stable random SECRET of at least 32 bytes through your environment. Set a named MONGO_URI, a named POSTGRES_URI or a SQLite file path in SQLITE_FILE. Blank or conflicting settings stop startup. Keep the matching optional driver for MongoDB or PostgreSQL. See [SQL setup](sql.md). Use a separate practice database for the commands below. The Wardell collections have their own schema. Switching the URI alone will not convert the old Mongoose records.

## Decide when to load the menu

The factory registers the [menu routine](../spec/goat-cafe/database/seed.mamba) with `app.seed seed, onBoot: temporary`. Wardell connects first and runs the routine in the same model scope as a controller. A boot seed must finish before the listener opens. An error rejects startup and leaves the app idle for a retry. Stopping and starting the same app after success does not repeat the seed.

For a persistent cafe, run the first command once to initialize the menu, then use the second for ordinary starts.

```sh
./dist/wardell.js seed --app spec/goat-cafe/app.mamba
./dist/wardell.js start --app spec/goat-cafe/app.mamba
```

The first command calls `app.runSeed()`, closes the pool with `app.stop()` and exits without listening. The standalone [server script](../spec/goat-cafe/server.mamba) also supports an explicit seed via `mamba spec/goat-cafe/server.mamba -- --seed`. A manual seed updates listed dishes by category and name, so running it again deliberately restores the $5.95 price. It leaves paid receipts alone. The writes are individual upserts. If the operation stops partway through, fix the error and rerun it.

Register one routine before startup. Overlapping manual calls on the same app share one promise. A later call runs the routine again. Stop a live listener before calling `runSeed` on that app. A different process has its own lifecycle, so coordinate persistent setup across workers yourself.

## Refresh a browser route

```mamba
app.frontend 'public', fallback: 'index.html', except: '/api'
```

Use a dedicated, trusted build folder. Relative paths resolve against the working directory when registered. Pass a second argument to `createCafe settings, directory` to select a different build. The frontend handles GET and HEAD after application routes. Omit fallback to serve files only. The default exclusion is /api. A custom exclusion can be a prefix or a list of prefixes. Wardell always reserves /_wardell.

| Request | Result with the client built |
| --- | --- |
| GET /orders/new accepting HTML | The browser receives index.html so its router can draw the new order page. |
| GET /orders/new accepting only JSON | JSON 404. The browser shell cannot satisfy this request. |
| GET /api/unknown | JSON 404, even if a matching file exists. |
| GET /missing.js | JSON 404. A missing script never receives HTML. |
| GET /_wardell/live | The framework's liveness response. |

Wardell checks a file before falling back. A missing extensionless path can use the HTML shell when the request accepts HTML, including a wildcard. Keep API prefixes in the exclusion list. Hidden path segments and links resolving outside the build are excluded from file serving.

[Startup tests](../tests/boot.mamba) · [Database restart test](../tests/mongo.mamba) · [Goat Cafe walkthrough](../spec/goat-cafe/README.md)
