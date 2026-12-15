# From an empty folder to a running API

A small API is easier to learn when you can follow one request from the URL to the database. The Wardell starter has three routes and one model. You can read the whole thing before adding a fourth route.

## Create a notes project

In a directory where you can create a new folder, run the following commands with Node 22.15 or newer. If you already have a folder called `my-notes`, choose another name. Wardell leaves existing folders alone.

```sh
npx --yes @codecomeup/wardell@2.0.4 new my-notes
cd my-notes
npm install
npm run check
npm test
npm run routes
npm run dev
```

`npx` runs the Wardell generator once. Inside the new folder, `npm install` gives the application its own copy of Wardell and the MambaScript compiler. Commit the generated lockfile so teammates can reproduce that installation with `npm ci`.

`new` accepts a lowercase name like `my-notes`. Use letters, digits and single hyphens, starting with a letter. It creates a new child directory. Existing directories, files and symlinks are refused. It never installs packages or writes credentials.

## Read the route table

```text
GET     /           no auth group
GET     /api/notes  no auth group
POST    /api/notes  no auth group
```

“No auth group” means the route was declared outside Wardell’s authenticated group. A custom guard can still require a token. Check the middleware before assuming access.

The root tells you where the list lives. Open the printed address and visit `/api/notes`. With database settings unset, the server creates a memory store and inserts one note, “Write my first Wardell route”. Copy the address into a second terminal. In this example, `origin` holds that address without a trailing slash.

```sh
{ printf 'Paste the server address and press Enter: '
read -r origin
origin=${origin%/}; }
curl -i -X POST "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"Learn Wardell"}'
curl "$origin/api/notes"
```

The first request returns HTTP 201 and the note's ID and title. The second lists both notes in alphabetical order. Send the same title again for a 409. Follow the code in this order.

1. [The router](../starter/routes/api.mamba) matches the verb and path.
2. [The controller](../starter/controllers/notes.mamba) trims the title and rejects blank input.
3. [The model](../starter/models/Note.mamba) declares a unique title. Two requests cannot create two notes with the same title.
4. [The tests](../starter/tests/notes.spec.mamba) check what was saved by reading the list again.

Try changing the seed title and saving the file during `npm run dev`. The development process restarts when a loaded module changes. Visit the newly printed address. A new memory store contains the edited title but loses the note you just posted. Restore the seed title before running `npm test`. To keep a different title, change both the expected list and the duplicate request in `tests/notes.spec.mamba`. Keep the expected list in alphabetical order.

## Choose a command

Use `./node_modules/.bin/wardell` in an installed project or `./dist/wardell.js` in a built Wardell checkout. The generated npm scripts find the local executable for you.

| Command | What happens |
| --- | --- |
| `wardell new my-notes` | Write the [starter](../starter) and a private package manifest. |
| `wardell new my-notes --kofu` | Include Kofu pages, the JSON API and [a shared development server](kofu.md). |
| `wardell build` | Bundle a Kofu project's server and browser entries into .wardell. |
| `wardell dev` | Set NODE_ENV to development in a watched child process. Other settings, including database settings, are inherited. |
| `wardell start` | Load the factory once, await startup and print the bound address. Ctrl+C or SIGTERM asks the app to drain requests and close its store. |
| `wardell routes --json` | Print method, path and authenticated for each declared route. Omit --json for a readable list. The factory runs, so keep setup work inside registered callbacks. |
| `wardell seed` | Run the registered routine in the app's model scope and close the store without starting HTTP. |
| `wardell check [path]` | Strictly compile each MambaScript file without running it or writing a build. Defaults to the current folder. This checks individual files and does not resolve the whole import graph. |
| `wardell test [path]` | Run .spec.mamba and .test.mamba files with Node's test runner. Defaults to tests/. Failed tests and missing suites produce a nonzero status. |
| `wardell --help` or `wardell --version` | Print usage or the installed framework version without loading an app. |

The two file commands ignore directory symlinks and skip hidden entries, node_modules, dist and coverage while walking directories. Tests receive NODE_ENV=test with PORT, SECRET, MONGO_URI, POSTGRES_URI and SQLITE_FILE removed. Choose explicit test settings in application code. The test process gets a loopback KOFU_ORIGIN and a fresh KOFU_SESSION_KEY. Other environment values remain available.

## Use an existing app

The default entry is `app.mamba`. Export a factory with `share createApp`. It receives the environment and returns a Wardell application. Reserve starting the listener for the command. For a different entry pass `--app` to dev, start, routes or seed. The working directory stays the same, which matters when the client build is in `public` beside a nested backend folder.

From the Wardell checkout with no inherited database settings or SECRET, try the full example.

```sh
./dist/wardell.js check spec/goat-cafe
NODE_ENV=test ./dist/wardell.js routes --app spec/goat-cafe/app.mamba
./dist/wardell.js test spec/goat-cafe/tests
```

Expect 17 checked files, ten explicit routes and seven passing scenarios. Registration and login are public. The eight other routes require a customer. The table describes Wardell's declared authentication groups. It omits framework health checks and third-party middleware, which can impose additional rules.

## Keep your data

The starter binds to loopback and leaves the notes public. Add access rules before sharing it. To persist local notes, set SQLITE_FILE to a local file, POSTGRES_URI to a PostgreSQL database or MONGO_URI to a MongoDB database. Read the [SQL setup guide](sql.md) before using a shared database. Run `npm run seed` once and then `npm start`. The notes seed adds a missing title. Goat Cafe's seed updates existing menu prices. Check which application and database you selected before running a seed. Seeding an in-memory store from a separate command leaves no data for the next process.

[Configuration and seeding](boot.md) · [HTTP testing](testing.md) · [Goat Cafe acceptance](acceptance.md)
