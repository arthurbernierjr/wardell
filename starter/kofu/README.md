# Field notes

Run `npm install` and `npm test` from the project folder. Start the server with `npm run dev` and open the address it prints. Save a title, reload and try saving the same title again. Wardell rejects duplicates. In memory, notes reset when the server restarts. For persistence, set exactly one of `SQLITE_FILE` (a local path such as notes.sqlite), `POSTGRES_URI` (PostgreSQL 15+) or `MONGO_URI` (MongoDB). Keep optional dependencies installed for the database servers. Use `npm run seed` to add the example note.

Wardell loads the list in controllers/notes.mamba. Kofu renders it in app/Home.mamba and client.mamba attaches the form handlers. Every visitor can read and write this shared list. Add authorization before storing personal information.

Run `npm run check` and `npm test`. For production run `npm run build`, keep .wardell with your server, and set NODE_ENV=production, PORT, your database setting, KOFU_ORIGIN (the exact public origin) and KOFU_SESSION_KEY (a separate random secret of at least 32 bytes). Run `npm start`. Never serve .wardell as a static directory.
