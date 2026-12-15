# Keep an order after the server restarts

A customer checks out at lunch and opens their receipt after dinner. The server has restarted, and the menu price has changed. They should still see the amount they paid. MongoDB keeps the order on disk. Wardell's embedded price snapshot keeps the receipt independent of tomorrow's menu.

## Save a dish twice

Use a development MongoDB database. Install the optional driver with `npm ci --include=optional` from the Wardell checkout and run `npm run build`. Set the environment variable `MONGO_URI` to a connection string that names a database. Keep credentials out of source files. This example writes to the collection `wardell_Dish`.

```mamba
grab {application, Model} from '@codecomeup/wardell'
grab {mongo} from '@codecomeup/wardell/data'

blueprint Dish inheritsFrom Model
  @text 'name', unique: yes
  @integer 'priceCents', min: 0
  @timestamps()

app = application database: mongo(process.env.MONGO_URI), models: [Dish]

run = ->
  attempt
    waitForIt app.connect()
    dishes = app.collection Dish
    saved = waitForIt dishes.findOrCreate {name: 'Hamburger'}, {priceCents: 595}
    present saved._id, saved.priceCents
  regardless
    waitForIt app.stop()

run()
```

Save this as `dish.mamba` in the checkout and run `npx --no-install mamba --strict dish.mamba` twice. On a fresh database you should see a 24-character ID followed by 595. The second run should print the same ID. Change the proposed price and run again. The existing price stays put because `findOrCreate` only uses the second argument on insert. Switch to `upsert` to change the saved price.

## Choose the adapter once

The [cafe app](../spec/goat-cafe/app.mamba) uses `configured` to select MongoDB, SQLite or PostgreSQL. It falls back to memory only in development and test. [The same cart service](../spec/goat-cafe/services/Cart.mamba) runs on all four stores. Use `waitForIt` for collection reads and writes. The [collection operations](memory.md#read-and-write-a-collection) have the same names and return shapes across those adapters.

Use `app.collection Dish` for explicit access or `app.run` to use static model methods in a script. Controllers already run inside the application scope. Each application owns one pool, even if you reuse the descriptor. Apps pointing at the same database share the same persisted records.

## Start and stop safely

- `app.connect()` prepares the pool and indexes for scripts and pre-listener setup.
- `app.start()` connects automatically and waits for index creation before binding the HTTP port. An incompatible index prevents startup. Wardell never drops an index to force a match.
- `/_wardell/ready` checks the database and any application probe. `/_wardell/live` stays independent of database availability.
- `app.stop()` drains the listener and closes the pool. Use it in a `regardless` block even for scripts without a listener.

The MongoDB driver is optional for memory-only applications. The adapter requires acknowledged writes. Connections configured with `w=0` fail during setup.

## Two requests, one cart

Goat Cafe declares a unique index on the user ID for orders where `isPaid` is false. When two requests create a cart, the database accepts only one matching unpaid order. On a duplicate key, Wardell reads the winning row with the original selector. An unrelated collision still raises error 11000. Choose a matching unique index when concurrent callers must create only one record.

For an edit, Wardell matches the original ID, revision and guard in one conditional replacement. If another request wins, a pure edit can retry with a fresh copy of that same order. Checkout uses zero retries. A second checkout returns 409. This protects a single order document. Operations touching multiple collections have no shared transaction.

## Storage format and compatibility

Wardell stores each root blueprint in `wardell_<BlueprintName>`. Renaming a blueprint changes its collection name. IDs are strings, revisions are integers, and timestamps are ISO strings. Goat Cafe stores prices as integer cents. The original Mongoose cafe stores different shapes in separate collections. Selecting this adapter does not migrate old orders, accounts or menu items. Plan and verify that conversion separately before switching a live application.

To test the database without your own data, set `WARDELL_MONGOD` to a local mongod executable and run `npm run test:mongo`. The suite creates a private data directory, races two pools, restarts the database process and reads a receipt without reseeding. See [full application acceptance](acceptance.md) for browser and benchmark commands.
