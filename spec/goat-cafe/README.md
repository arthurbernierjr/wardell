# Goat Cafe on Wardell

Start with [the application factory](app.mamba). Follow one hamburger through [the routes](routes/api.mamba), [orders](controllers/orders.mamba), [the cart](services/Cart.mamba), [the order](models/Order.mamba) and [the receipt](views/receipt.mamba).

The [CLI](../../docs/cli.md) and the standalone [server](server.mamba) run this backend on memory, SQLite, PostgreSQL or MongoDB. See the [startup guide](../../docs/boot.md) for configuration and the [acceptance suite](../../docs/acceptance.md) to run both browser clients. The [seven cafe tests](tests/cafe.spec.mamba) use [Wardell’s HTTP test client](../../docs/testing.md). Run `npm run test:cafe-spec` on memory after building, or `npm run test:mongo` with WARDELL_MONGOD set for disposable MongoDB. Run `npm run test:sql` with WARDELL_PG_BIN pointing at the PostgreSQL bin directory to exercise [both SQL engines](../../docs/sql.md).

From a built Wardell checkout, run `NODE_ENV=test ./dist/wardell.js routes --app spec/goat-cafe/app.mamba`. The first two entries are public. The other eight require a signed-in customer.

## A receipt to work backward from

Two hamburgers at $5.95 and one taco at $1.95 produce two distinct lines, three units and a total of $13.85. If tomorrow’s burger costs $8, the customer’s receipt should still say $13.85. The first addition copies the price onto a line. Adding the same item again increases its quantity. Reduce the quantity to zero to remove that quote.

The current reference client calls all ten endpoints below. Every success is JSON with status 200. Only registration and login are public.

| Method and path | Required behavior |
| --- | --- |
| POST /api/users | Normalize email, create an account and return the token as a JSON string. Reject duplicate and invalid input. |
| POST /api/users/login | Verify credentials. Match the existing 400 failure behavior and token response. |
| GET /api/users/check-token | Return the ISO expiration of the verified token. Missing or invalid identity gets 401. |
| GET /api/items | Populate categories. Order by category rank, then dish name. |
| GET /api/items/:id | Return the category ID. A valid but absent ID returns null. |
| GET /api/orders/cart | Find or create this user’s unpaid order. Repeated reads keep its ID. |
| POST /api/orders/cart/items/:id | Add one server-priced item or increment that line. |
| PUT /api/orders/cart/qty | Set newQty for itemId. Zero removes the line. An absent line stays absent. |
| POST /api/orders/cart/checkout | Keep the same order ID, mark it paid and allow a fresh cart. No financial transaction occurs. |
| GET /api/orders/history | Return this customer’s paid receipts, latest first. |

## Framework interfaces

| Interface | What the consumer needs | Phase |
| --- | --- | --- |
| `router`, HTTP verbs, `authenticated` | Prefixes, groups and controllers are available. Protected routes use the [native bearer guard](../../docs/auth.md) or existing identity middleware. | 2, 8 |
| `Model`, `Embedded`, `Account` | Blueprints, typed fields, defaults, index metadata, timestamps and instance methods work. Account registration and authentication are available. | 3, 8 |
| `memory`, `mongo`, `sqlite`, `postgres` | Isolated adapter bindings, connection lifecycle, seeding, canonical string IDs and revisions | 4–5, 13 |
| `find`, `where`, `findOne`, `latest`, `ascending`, `upsert` | Consistent sorting, lookup and update semantics | 4–5 |
| `findOrCreate`, `revise` | Atomic open-cart creation and guarded changes to persisted data | 4–5 |
| `withRelation`, `select`, `belongsTo`, `hasMany`, `embedsMany`, `snapshot` | Hydrate instances with methods, preserve line IDs and historical prices, [load requested relations and select public fields](../../docs/relations.md) | 6 |
| `input`, `ctx.body`, `ctx.param` | [Body and parameter readers](../../docs/input.md) check fields at runtime and reject extra keys before controller writes. | 7 |
| `bearer`, `ctx.user`, `ctx.auth` | Load the verified account. Preserve the current 24-hour token with public user, iat and exp. | 8 |
| `env`, `app.seed`, `app.runSeed`, `app.frontend` | Explicit configuration and a non-API fallback for a built client | 9 |
| `client`, `bearer`, `expect`, `status`, `response`, `close` | Independent guest and customer views in the [application tests](tests/cafe.spec.mamba) | 10 |
| `wardell`, `app.kofu` | Build and serve the Kofu client alongside the same ten API endpoints | 11–12 |
| SQL transactions and recovery | [Interrupt a price change](../../tests/production.mamba) and check the unchanged menu after a database restart | 13–14 |
| Installed package | Test this entire app against the packed Wardell distribution | 15 |

## Model ownership and concurrency

The compiler copies enumerable parent statics onto each child. A mutable static array would be shared. Wardell stores declarations in a WeakMap keyed by the receiving blueprint and freezes them on first use. Each application has its own catalog. The [model tests](../../tests/models.mamba) check inheritance, private fields, index definitions and embedded records. All four adapters share record validation and serialization.

All four adapters enforce the partial unique index on unpaid orders. The loser of a concurrent create should read the winner. Compare the order ID, revision, owner and unpaid state in one conditional write. Retry only a pure edit against the same open order. Never apply a stale edit to the next cart. Reject conflicts after the retry budget. Checkout has no automatic retry.

## Differences requiring a deliberate migration

- All four Wardell stores use integer cents. Original Mongoose collections are separate. A persistent migration still needs separate conversion. Preserve IDs and verify receipt totals before switching.
- The Wardell cafe rejects empty checkout, negative or fractional quantities and quantities above 99. The original Express baseline retains its existing behavior.
- The Wardell cafe expects ordinary mailbox syntax and limits passwords to 72 UTF-8 bytes. Review existing credentials before switching. Signup accepts name, email and password. Login accepts only email and password. Kofu keeps confirmation in the browser.
- The receipt suffix is a display label. Lookups and ownership use the full ID.
- The existing checkout is a classroom simulation. A real purchase needs a submitted cart ID and revision, payment confirmation, independent payment states and idempotency. A delayed retry of the old endpoint cannot identify which cart the customer meant.
