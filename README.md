# Wardell 2.0.4

Build a JSON API in MambaScript, then serve a Kofu page from the same application if you need a browser UI. Wardell combines Express 5 routing, model blueprints, input validation and a test client. It’s maintained by Code Come Up by Big Poppa Code.

**Node 22.15 or newer and npm** are enough to get started. The examples use a POSIX shell. Each project installs its own compiler.

## Create an API

Start in the directory where you keep your projects. Leave database settings unset for the first run so you can experiment in memory.

```sh
npx --yes @codecomeup/wardell@2.0.4 new my-notes
cd my-notes
npm install
npm run check
npm test
npm run dev
```

Open the printed address and visit `/api/notes`. Expect a list with one note titled **Write my first Wardell route**. In a second terminal, run this block in a POSIX shell. Paste the printed address at the prompt. The last line removes a trailing slash. Repeat this step with the new address after every server restart.

```sh
{ printf 'Paste the server address and press Enter: '
read -r origin
origin=${origin%/}; }
```

When the shell prompt returns, send these three requests in order.

```sh
curl -i "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"Learn Wardell"}'
curl -i "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"Learn Wardell"}'
curl -i "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"  "}'
```

The first request returns **201** and a note. The second returns **409**. Follow the request from the [route](starter/routes/api.mamba) through the [controller](starter/controllers/notes.mamba) to the [unique title rule](starter/models/Note.mamba). The third request sends a blank title. The input reader rejects it with **400** before anything reaches storage.

### Write a route

Add this route inside `createApp` in the generated `app.mamba`, just above `app.mount api`. Keep the indentation of the neighboring routes.

```mamba
app.get '/api/count', ->
  notes = waitForIt Note.all()
  count: notes.length
```

After the development server restarts, visit `/api/count` on the new address. Expect `{"count":1}`. Where did the second note go? By default, a fresh process creates a fresh memory store.

### Keep data after restart

Stop the server. Set exactly one of `SQLITE_FILE`, `POSTGRES_URI` or `MONGO_URI`. A local SQLite file needs no database service.

```sh
export SQLITE_FILE="$PWD/notes.sqlite"
npm run seed
npm run dev
```

Add a note and restart in the same shell. Both titles should still be there. Keep database files outside public directories. The notes starters let every visitor read and write. Add authentication and ownership checks before sharing private data.

## Add a Kofu page

Stop the API and return to the parent directory. Create a second project with a Kofu form and a server-rendered list.

```sh
unset SQLITE_FILE POSTGRES_URI MONGO_URI
npx --yes @codecomeup/wardell@2.0.4 new field-notes --kofu
cd field-notes
npm install
npm run check
npm test
npm run dev
```

Open the printed address and view the page source. The initial HTML already includes the first note. Once Kofu attaches the form handlers, save a second title and try it again. The page should report the conflict. See the [Kofu starter](starter/kofu/README.md) for the production build and required settings.

## Where to go next

- [Public API and operating limits](docs/reference.md) covers routes, models, authentication, transactions, deployment and testing.
- [API starter](starter/README.md) explains how to change the app. [Its tests](starter/tests/notes.spec.mamba) show how to exercise real HTTP requests.
- In the source checkout, open `docs/tour.md` for the annotated examples, `spec/goat-cafe/README.md` for the complete backend and `docs/release.md` for the verification checklist.

## License

MIT. See [LICENSE](https://github.com/arthurbernierjr/wardell/blob/main/LICENSE).
