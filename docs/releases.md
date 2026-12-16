# Wardell 2.0.4

Wardell 2.0.4 pairs with MambaScript 2.0.4 and Kofu 2.0.4. Follow the [npm setup](../README.md#create-an-api) with Node 22.15 or later.

## What you can build

**A JSON API.** Start with the [notes app](../starter/README.md). Read a title, validate it, write it once and answer a duplicate with 409. The controller returns the fields a reader needs while the model keeps the storage details.

**A full-stack Kofu app.** Use [the full-stack starter](../starter/kofu/README.md) for an HTML first response and an interactive form. Try the same submission twice. The list should keep one copy, and the form should explain why the second request failed.

**A host for an existing application.** [Todo](todo.md) keeps Kofu’s session and action handling. [Mamba Cookout](cookout.md) shows how to move from mounting an existing application to taking ownership of its data. The [application guide](applications.md) explains the difference between those checks and the 99 numbered projects.

## Which combinations do the package checks cover?

[The installed-package checks](../tests/installed.mamba) use `WARDELL_ARCHIVE` and `MAMBA_ARCHIVE` to install the notes API offline and test it with SQLite, omitting optional database drivers. Your settings determine which additional checks run.

- Set `WARDELL_MONGOD` to include the notes API with MongoDB.
- Set `WARDELL_PG_BIN` and supply `KOFU_ARCHIVE` to include the full-stack Kofu starter with PostgreSQL.

The separate [café matrix](acceptance.md) compares the café applications across clients and stores.

## Coming from the 0.1.0 preview

Create a fresh project in a **new directory** and compare its package manifest, app factory and tests with yours. Keep your own models, database settings and session keys. A version number cannot tell you whether existing data matches a new schema.

1. Check the local CLI with `npx --no-install wardell --version`. Expect `2.0.4`.
2. Run `npm run check` and `npm test`. In a full-stack project, run `npm run build` before starting a production process.
3. Run against disposable data first. Write a record, restart the server and read it back. An in-memory app should start fresh. A persistent app should return the saved record.
4. Check a rejected request as well as a successful one. Use [the troubleshooting guide](diagnostics.md) to trace the result.

The npm package contains the framework, CLI, two starter variants and the API reference. The handbook, test applications and development databases stay separate.
