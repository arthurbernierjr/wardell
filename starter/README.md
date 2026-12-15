# A notes API built with Wardell

Run `npm install`, then `npm test` and `npm run dev`. Open the printed address and follow the path at `/api/notes`. You should see one note titled “Write my first Wardell route”.

## Add a note

Send a POST request to `/api/notes` with Content-Type set to application/json.

```json
{"title":"Learn Wardell"}
```

A successful request returns 201 and the new note. Repeat the request for a 409. Try a blank title for a 400. To see why, follow the route in `routes/api.mamba` into `controllers/notes.mamba`. The reader trims the title and the Note blueprint gives it a unique index.

## Change the app

Run `npm run routes` to list endpoints and `npm run check` to check your MambaScript. The development server restarts when a loaded file changes. In-memory notes disappear on restart. Use `npm start` to run without watching.

Choose one database to keep notes between starts. For a local file set `SQLITE_FILE=notes.sqlite`. For a server set `POSTGRES_URI` to a PostgreSQL 15+ connection URL or `MONGO_URI` to a MongoDB URL, each naming a dedicated database. Keep optional dependencies installed for these servers. Run `npm run seed` once to add the example note. The command does nothing to an existing note with that title. An offline seed in memory disappears when the process exits. Production mode requires a database.

This starter binds to loopback and has no account system. Add authentication and access rules before sharing it with other users.
