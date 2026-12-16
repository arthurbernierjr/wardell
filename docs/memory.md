# Working with memory

A customer opens the cafe on a laptop and a phone. Both tabs ask for a cart. They should see one open order, and checking out from both tabs should produce just one receipt.

This example uses a partial unique index to limit each customer to one unpaid cart. It also protects a quantity edit with the cart’s identity, revision and current state. In a [generated API project](../README.md#create-an-api), save it as `cart.mamba` and run `./node_modules/.bin/mamba --strict cart.mamba`.

```mamba
grab {application, Model} from '@codecomeup/wardell'
grab {memory} from '@codecomeup/wardell/data'

blueprint Cart inheritsFrom Model
  @text 'user'
  @boolean 'paid', default: no
  @integer 'qty', min: 0, default: 0
  @unique ['user'], where: {paid: no}
  @timestamps()

database = memory()
app = application {database, models: [Cart]}
other = application {database, models: [Cart]}

app.run ->
  open = user: 'ada', paid: no
  first = Cart.findOrCreate open
  addOne = (cart) ->
    cart.qty += 1
    cart
  updated = Cart.revise first, addOne, guard: open, retries: 1
  present updated.qty
  present Cart.findOne(open)._id is first._id

present app.collection(Cart).all().length, other.collection(Cart).all().length
```

The first two lines print `1` and `true`. The quantity changed and the cart kept its ID. The last line prints `1 0`. Both applications use the same memory descriptor and model, but only `app` has a cart. Change the guard to `{user: 'someone else', paid: no}` and the edit fails with a 409 conflict. Try closing the first cart and calling `Cart.findOrCreate open` again. The new cart has a different ID.

## Where the data lives

Pass `database: memory()` and your collection roots to `application`. Every application gets independent collections, even if two apps receive the same adapter descriptor. Embedded records live inside their parent.

Controllers and middleware can call `Cart.find id` directly. Wardell carries the current application through asynchronous calls. For setup and background work, wrap the operation in `app.run` as above, or use the explicit collection returned by `app.collection Cart`. Unregistered models fail immediately.

Memory operations execute synchronously. You can use `waitForIt` on their results in code that will later use a persistent adapter. Stopping and restarting the listener on the same app retains its data. A new app starts empty. Processes and workers have separate stores. Use memory for tests, lessons and local development.

## Read and write a collection

| Operation | What happens |
| --- | --- |
| `Cart.create user: 'ada'` | Apply defaults, validate, check unique keys and return the saved record with a 24-character hex ID and revision zero. |
| `Cart.find id` | Fetch by ID. A miss returns null. |
| `Cart.findOne user: 'ada', paid: no` | Return the first equality match or null. |
| `Cart.all()` | Read all records in insertion order. |
| `Cart.where(user: 'ada').all()` | Read a matching subset. Filters combine fields with AND. |
| `Cart.where(paid: yes).latest 'updatedAt', '_id'` | Sort by descending timestamp, breaking ties by descending ID. Use `ascending` for ascending order. |
| `Cart.update id, qty: 2` | Patch the current row, validate and advance its revision. A miss returns null. |
| `Cart.delete id` | Return true if the row was deleted and release its unique keys. |
| `Cart.findOrCreate open, qty: 1` | Return the matching row untouched. Use the second argument only when creating a record. |
| `Cart.upsert open, qty: 1` | Apply the second argument to an existing match or insert a new record. |
| `Cart.revise first, addOne, guard: open` | Apply a synchronous edit to a fresh copy if the identity, revision and guard still match. |

The selector for upsert or findOrCreate must be nonempty. Keep the key fields in the selector and the changes in the second argument. An exact ID or a complete unique key can identify a candidate directly. A partial index only applies when the query includes its predicate. Other queries scan the collection. Ordering happens in memory. Nonunique index declarations are metadata for later adapters.

Try [building a customer’s pickup list](queries.md) to see when a query reads the store. Then [edit a cart from two tabs](writes.md) to see which updates advance its revision.

## What a write guarantees

A read returns a detached model with its methods. Changing the result locally leaves storage untouched. Wardell checks every unique index before applying any change. Duplicate keys raise an error with code 11000. A rejected write leaves the row, revision and old unique keys intact.

Use `revise` for edits based on a previously read version. Return the draft from the edit function. Keep it synchronous and free of external effects. A positive retry budget lets Wardell apply the edit to a newer version of the same record while the guard still matches. A missing row, changed owner or closed order ends the edit. A stale cart cannot redirect an edit to a new order. Checkout uses zero retries.

The guarantee covers one record in one application process. There are no cross-record transactions or durable writes. A password declaration keeps the value out of ordinary JSON. Use [Account.register](auth.md) to hash a submitted password and choose editable fields with a strict input reader.

## Follow a real order

Read the [menu seed](../spec/goat-cafe/database/seed.mamba), then the [cart service](../spec/goat-cafe/services/Cart.mamba). The first addition saves a price snapshot. A repeat addition increments the existing line. The [receipt](../spec/goat-cafe/views/receipt.mamba) adds integer cents from those lines before converting to dollars. From the Wardell checkout root, run `npm run build` and `npm run test:memory` to see those rules tested without a database server.
