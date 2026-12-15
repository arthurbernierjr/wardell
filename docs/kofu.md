# From an empty tab to a working form

Open the [full-stack starter](../starter/kofu) and use View Page Source before touching the form. Search for “Write my first Wardell route”. You should find the note twice. The first copy is a list item the browser can display immediately. The second is data Kofu uses to attach behavior to that same list. That handoff is called hydration.

## Try it locally

Follow the [full-stack installation steps](../README.md#add-a-kofu-page) for `wardell new field-notes --kofu`. Run commands from the generated folder. The full-stack starter combines these files with the same controller, model, seed, routes and API tests as the API starter.

```text
field-notes/
  app.mamba                 Wardell factory and database selection
  controllers/notes.mamba   Read public fields, validate and save a title
  models/Note.mamba         Note blueprint and unique index
  routes/api.mamba          GET and POST /api/notes
  database/seed.mamba       First note
  main.mamba                Server page factory
  client.mamba              Browser hydration
  app/
    routes.mamba            Shared Kofu route and loader
    Home.mamba              List, form and submission state
    style.css               Page styles
  tests/
    notes.spec.mamba        API behavior
    pages.spec.mamba        HTML, data transfer and asset boundaries
```

## Follow the first request

```text
GET /  ───▶  Wardell  ───▶  Kofu route  ───▶  loader calls notes.index()
                │                                   │
                │                         Note model reads this app’s store
                │                                   │
                │           Home ◀──────── public titles and IDs
                │             │
Browser  ◀──────┴──── HTML + page data
  │
  ├── GET /client.css
  └── GET /client.js ──▶ hydrate ──▶ type a title and press Add note
                                                │
                                POST /api/notes ▼
                           Wardell checks the title and writes it
                                                │
                                 GET /api/notes ▼
                                   Kofu updates the list
```

In [app.mamba](../starter/kofu/app.mamba), the factory gives the page one way to read the notes.

```mamba
app.mount api
app.kofu context: -> {list: notes.index}
```

Kofu calls the context function for each page request. It can take the incoming request as its argument. Here the loader can call `context.list()` in the active Wardell model scope, avoiding a second HTTP call from the server to itself. In the browser the same [loader](../starter/kofu/app/routes.mamba) uses a relative URL when it needs a fresh list. The [controller](../starter/controllers/notes.mamba) chooses exactly which fields to return.

Keep model imports, secrets and database connections in Wardell. Data returned to a page loader can appear in HTML, including data for a parent route or a dehydrated query. Only pass data the current viewer may read. Calling a controller directly skips any HTTP route guards. The starter list is public. For private data, check the viewer before reading or use a protected API request from the browser.

## Make a change

Run `npm run dev`. Edit “Field notes” in `app/Home.mamba`, save and refresh after the listening message. Edit the first note in `database/seed.mamba` and try again with all database settings unset. A successful rebuild restarts the server, so an in-memory store starts over. Restore the original seed before running the tests. Two checks depend on that exact title. One looks for it in the list and the other tries to add it again. A syntax error in the Kofu page leaves the previous worker available. A startup error after compilation can still leave the app offline until corrected.

Wardell detects the two entries `main.mamba` and `client.mamba` together. It watches root source files and existing app, shared, routes, models, controllers and database directories. Restart development after adding a new top-level directory. The watcher does a full rebuild and restart. It supplies a local origin and temporary session key if omitted. For a persistent store use one of [SQLITE_FILE or POSTGRES_URI](sql.md) or a dedicated MONGO_URI and run `npm run seed` explicitly.

## Build and start

Run `npm run check` for strict compilation and `npm test` for the API and page tests. The pretest script builds the page bundles. Run `npm run build` after your last edit. The app’s installed Kofu compiler bundles the two entries into a new directory. Wardell checks the manifest and required files before replacing `.wardell/current.json`. Keep the pointer and its selected directory together with the backend and installed dependencies. Old manual builds can be removed after all workers using them have stopped. Keep the entire build directory outside public static hosting.

For `npm start`, set KOFU_ORIGIN to your canonical HTTPS origin or an HTTP loopback origin, without a trailing slash. Set KOFU_SESSION_KEY to a separate random secret of at least 32 bytes. Kofu reads these from the process environment. For production set NODE_ENV=production, PORT and a persistent database setting as well. The starter listens on loopback. Startup reads the selected build once. Restart the listener to pick up another build.

Register one frontend per app. Wardell runs declared routes first. Kofu receives HTML GET and HEAD requests and Wardell serves the two browser assets. The /api, /_wardell and /_kofu namespaces stay outside page routing. The route table lists the explicit API handlers. Server actions in api/*.server.mamba are unsupported here. Use a Wardell route for writes.

## Why the cafe renders less than the notes app

Goat Cafe keeps its bearer token in browser storage. A request for /orders/new arrives before the server can see that token. The [server entry](../tests/cafe/kofu/main.mamba) can render the public login form or a short session check. The [browser entry](../tests/cafe/kofu/client.mamba) adopts the public form for guests. For order pages and returning customers it runs the original Kofu navigation guards and loads orders through authenticated Wardell endpoints. The [full acceptance suite](acceptance.md) checks both the reference clients and this path on memory and MongoDB.
