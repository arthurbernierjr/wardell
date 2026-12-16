# A notes API built with Wardell

**Terminal one** runs the server. If you need a project, follow [Create an API](https://wardell.codecomeup.com/index.html#create-an-api) through `cd my-notes` and pause there. In `my-notes`, the folder containing `app.mamba`, start with a fresh in-memory store.

```sh
unset SQLITE_FILE POSTGRES_URI MONGO_URI
npm install
npm test
npm run dev
```

Already running that server? Keep it running and skip the other guide’s POST. If you already saved a note, press Ctrl+C and run `npm run dev` again with those settings unset. A fresh memory server starts with just “Write my first Wardell route”.

## Add a note

**Terminal two** sends the requests. Run this block by itself in a POSIX shell. At the prompt paste the base address from terminal one, with or without the trailing slash. Repeat this block after every restart in the walkthrough.

```sh
{ printf 'Paste the server address and press Enter: '
read -r origin
origin=${origin%/}; }
```

Send a title, then read the list from the same server.

```sh
curl -i -sS -w '\n' "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"Learn Wardell"}'
curl -sS -w '\n' "$origin/api/notes"
```

Look for **201** and copy the returned `id`. Does it match the first record in the GET response? The list sorts by title, so “Learn Wardell” comes first, followed by “Write my first Wardell route”.

Try the same title again, then a title containing only a space. Will either one make the list longer?

```sh
curl -i -sS -w '\n' "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"Learn Wardell"}'
curl -i -sS -w '\n' "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":" "}'
curl -sS -w '\n' "$origin/api/notes"
```

Expect **409** for the duplicate, **400** for the blank and the same two records. Follow [the route](routes/api.mamba) into [the controller](controllers/notes.mamba). It trims the title before checking its length. The [Note model](models/Note.mamba) enforces uniqueness. Compare your results with [the notes test](tests/notes.spec.mamba).

## Change the app

The development server restarts when a loaded file changes. In-memory notes disappear on restart. After the SQLite exercise, you can run `npm run routes` to list endpoints and `npm run check` to check your MambaScript. Use `npm start` to run without watching.

## Keep a note in SQLite

In **terminal one**, stop dev with Ctrl+C if it’s running. From `my-notes`, choose a fresh filename. If `notes.sqlite` already exists, use a different unused name in the export. Keep this shell open so each start uses the same file.

```sh
unset POSTGRES_URI MONGO_URI
export SQLITE_FILE="$PWD/notes.sqlite"
npm run seed
npm run dev
```

In **terminal two**, repeat the address prompt under **Add a note** using the new address. Read the list first. Only “Write my first Wardell route” should appear. The seed created it in SQLite. “Learn Wardell” stayed in memory and disappeared when that process stopped.

```sh
curl -sS -w '\n' "$origin/api/notes"
curl -i -sS -w '\n' "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"Keep this note"}'
```

Save the `id` from the **201** response. In **terminal one**, press Ctrl+C and run `npm run dev` again with the same `SQLITE_FILE`. In **terminal two**, repeat the address prompt with the latest address, then read the list again.

```sh
curl -sS -w '\n' "$origin/api/notes"
```

Find “Keep this note” with the same `id`. That record survived a restart. When you finish, stop dev in terminal one and run `unset SQLITE_FILE` there.

## Other database choices

For a server set `POSTGRES_URI` to a PostgreSQL 15+ connection URL or `MONGO_URI` to a MongoDB URL, each naming a dedicated database. Keep optional dependencies installed for these servers. Run `npm run seed` once to add the example note. The command does nothing to an existing note with that title. An offline seed in memory disappears when the process exits. Production mode requires a database.

This starter binds to loopback and has no account system. Add authentication and access rules before sharing it with other users.
