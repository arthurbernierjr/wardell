# Check the Wardell 2.0.2 package

Run this from a clean Wardell checkout on a development machine. Use Node 22.15 or newer and npm. This workflow builds a local archive. It never changes a registry tag, uploads a package or deploys a server.

## Prepare the inputs

1. Run `npm ci` and `npm audit`. Inspect any new dependency or lockfile change. Run `npm run build` if you want to try the [guided tour](tour.md) before the full verification.
2. Follow the [Goat Cafe setup](acceptance.md) for GOAT_CAFE_DIR, KOFU_PACKAGES, MAMBA_ARCHIVE, WARDELL_PG_BIN, WARDELL_MONGOD and the Playwright Chromium browser. Use an ordinary user for PostgreSQL. Set KOFU_ARCHIVE to the Kofu 2.0.2 tarball in that workspace. MAMBA_ARCHIVE must contain MambaScript 2.0.2.
3. Set `COOKOUT_DIR` to the Mamba Cookout checkout with its test dependencies installed. Confirm that Kofu’s full Todo fixture and the create-kofu-app 2.0.2 archive are present.
4. Cache the dependencies of both starters, including the esbuild platform binary and the optional database drivers. The consumer tests install offline with lifecycle scripts disabled. If npm reports ENOTCACHED, fill the cache using a disposable project and the [archive installation instructions](../README.md), then repeat the check.

## Measure runtime coverage

With WARDELL_MONGOD and WARDELL_PG_BIN configured, run `npm run coverage` on Node 24.13.0 from a clean install with development dependencies. The command checks lines, statements, functions and branches at 100% per file across all compiled Wardell modules under `dist`. Open `coverage/index.html` to see missed paths. V8 measures emitted code, so run it with the locked compiler and runtime when comparing reports. The tests include simulated failures alongside disposable database runs. Scaffolding templates, the external Kofu application, tests and build tools are outside the runtime denominator.

## Verify and measure

Run `npm run verify:release`. The full command requires all four stores and the Kofu client. It runs the framework and documentation suites, storage and failure tests, builds an archive, inspects npm’s selected files and checks its integrity. It then installs the CLI outside the repository, creates fresh projects, exercises the Kofu browser, and runs the full Todo app, Goat Cafe, both Cookout integrations and all 99 numbered Kofu projects against the packed Wardell version. The suite stops at the first failure.

A successful run prints the archive location under `artifacts` and its SHA-512 integrity. The receipt also records the Kofu and MambaScript archive digests. A mismatched Kofu workspace version stops the run. Keep that exact artifact when reviewing the candidate. Set WARDELL_ARCHIVE to its absolute path and run `npm run bench:cafe` separately on an idle machine. Keep the reference app, database versions, authentication settings and client concurrency consistent when comparing runs.

## Repeat the application checks

After verification, set `WARDELL_ARCHIVE` to the verified tarball. Set `COOKOUT_DIR` to the Mamba Cookout checkout with its test dependencies installed. Keep the Kofu and compiler inputs from the previous step, including the matching create-kofu-app archive under Kofu’s `dist/registry` and Playwright in its server package. Run `npm run test:compat`.

This check mounts the original Cookout Express app inside Wardell and runs its Jest suite. It then builds a fresh copy of each Kofu example, replaces its listener with a Wardell host and runs the project’s Chromium assertions. The examples keep their own loaders, server actions and storage. Passing these checks establishes HTTP compatibility. It does not establish that their business logic has been ported to Wardell models or that `app.kofu` handles Kofu server actions.

## Native Cookout

With the same archive variables and Cookout checkout, run `npm run test:cookout`. This creates another isolated installation. It uses the Wardell edition of Cookout instead of mounting the original app. Both runners check the resolved Wardell entry point before starting Jest. A checkout dependency that shadows the archive fails the check.

The native fixture redirects direct model reads and seeds to Wardell, and grants the boss fixture its role outside registration. The original test bodies stay unchanged. Standalone store tests still cover the legacy store. Separate tests check that Wardell owns the graph, deleted accounts cannot reuse tokens, signup cannot grant roles, private profile fields stay private and a reset link works only once.
