# A notes API built with Wardell

Start in the folder that contains `app.mamba`. If you need a project, [create the notes API](https://wardell.codecomeup.com/index.html#create-an-api) and enter `my-notes`. For a fresh in-memory baseline, leave database settings unset. Run `npm install`, then `npm test` and `npm run dev`. Open the printed address and follow the path at `/api/notes`. You should see one note titled “Write my first Wardell route”.

## Add a note

Keep the server running. In a second terminal, paste the address when prompted. Each command talks to the same server, so the list will remember the first write.

```sh
{ printf 'Paste the server address and press Enter: '
read -r origin
origin=${origin%/}; }
curl -i "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"Learn Wardell"}'
curl "$origin/api/notes"
```

Look for **201** on the first response and an array on the second. Each note has an ID. Read the titles in order. “Learn Wardell” comes first, followed by “Write my first Wardell route”. Run the first curl again. **409** means that title is already taken. Replace the title with a single space and expect **400**. To see why, follow the route in `routes/api.mamba` into `controllers/notes.mamba`. The reader trims the title and the Note blueprint gives it a unique index.

## Change the app

Run `npm run routes` to list endpoints and `npm run check` to check your MambaScript. The development server restarts when a loaded file changes. In-memory notes disappear on restart. Use `npm start` to run without watching.

Choose one database to keep notes between starts. For a local file, stop the server and run these commands from the project folder in the same terminal.

```sh
export SQLITE_FILE="$PWD/notes.sqlite"
npm run seed
npm run dev
```

Add a note, stop the server and run `npm run dev` again. Check the list at the new address. The file keeps notes you added after switching to SQLite.

For a server set `POSTGRES_URI` to a PostgreSQL 15+ connection URL or `MONGO_URI` to a MongoDB URL, each naming a dedicated database. Keep optional dependencies installed for these servers. Run `npm run seed` once to add the example note. The command does nothing to an existing note with that title. An offline seed in memory disappears when the process exits. Production mode requires a database.

This starter binds to loopback and has no account system. Add authentication and access rules before sharing it with other users.
