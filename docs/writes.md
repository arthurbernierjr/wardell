# Save a change from two open tabs

A customer has one burger in a cart. They open a second tab and add another burger. Back in the first tab, the screen still says one. If that screen saves the number two, the customer loses one of their two additions.

The intent of the button matters. **Set the quantity to two** is an absolute change. **Add one** depends on the quantity in storage. A revision is a number Wardell advances on each successful edit. Use it to detect whether a record changed after a tab read it.

## Reproduce a stale edit

In a [generated API project](../README.md#create-an-api), save this as `tests/cart.spec.mamba` and run `npm test`. Reading twice before either write gives you two views of one revision. You can reproduce the conflict every time without a timer.

```mamba
grab {test} from 'node:test'
grab assert from 'node:assert/strict'
grab {application, Model} from '@codecomeup/wardell'
grab {memory} from '@codecomeup/wardell/data'

blueprint Cart inheritsFrom Model
  @text 'owner'
  @integer 'qty', min: 1, max: 99, default: 1
  @boolean 'paid', default: no
  @unique ['owner'], where: {paid: no}

# Return the same draft. Wardell validates it before committing.
addOne = (draft) ->
  draft.qty += 1
  draft

test 'two additions survive and a closed cart stays closed', ->
  app = application database: memory(), models: [Cart]
  carts = app.collection Cart
  open = owner: 'ada', paid: no
  left = carts.findOrCreate open
  right = carts.findOne open

  twice = carts.revise right, addOne, guard: open
  assert.equal twice.qty, 2
  assert.equal left.qty, 1

  stale = -> carts.revise left, addOne, guard: open
  assert.throws stale, {status: 409}
  assert.equal carts.find(left._id).__v, 1

  retry = -> carts.revise left, addOne, guard: open, retries: 1
  third = retry()
  assert.equal third.qty, 3
  assert.equal third.__v, 2

  carts.update third._id, paid: yes
  fresh = carts.findOrCreate open
  assert.notEqual fresh._id, left._id
  assert.throws retry, {status: 409}
  assert.equal carts.find(fresh._id).qty, 1
  assert.equal carts.find(left._id).qty, 3
```

The passing test checks both records. An old tab can neither change the paid cart nor redirect its addition into the customer’s next cart. The test uses the [synchronous memory adapter](memory.md). For a persistent adapter, await each store operation with `waitForIt` and check rejected promises with `assert.rejects`.

## Trace the revision

| Step | Quantity in the original cart | `__v` | Why |
| --- | --- | --- | --- |
| Both tabs read | 1 | 0 | Both copies describe the first insert. |
| Right tab adds one | 2 | 1 | The record, revision and guard match. |
| Left tab submits the old version | 2 | 1 | No retry was requested. The conflict left storage alone. |
| Left tab retries | 3 | 2 | One retry allows the edit to use the current quantity of two. |
| Test marks the cart paid | 3 | 3 | The original cart leaves the set of unpaid carts. |
| Old tab tries again | 3 | 3 | The guard requires an unpaid cart. A new open cart has a different ID. |

`guard` describes what must still be true when the write happens. Include the owner and the current business state. The owner here is a fixture. In a controller, use the [authenticated customer](auth.md). The partial unique index reserves an owner’s slot only while `paid` is false.

The `update` that marks the cart paid simulates a state change in a single test. For checkout itself, use a guarded revision with no retry, as in the [cafe cart service](../spec/goat-cafe/services/Cart.mamba). A stale checkout should let the customer review the changed order before paying.

## Choose a write

| Intent | Method | Existing match |
| --- | --- | --- |
| Make a new cart | `create values` | A duplicate unique key raises code 11000. |
| Reuse the open cart | `findOrCreate open, qty: 1` | Keep the current quantity. |
| Set a value whether or not there is a record | `upsert open, qty: 1` | Replace the quantity with one. |
| Change fields by ID | `update id, qty: 2` | Patch the row. This call receives no prior copy from the tab. |
| Add one to a known cart | `revise cart, addOne, guard: open` | Check identity, revision and guard. |
| Remove a known record | `delete id` | Return `yes` on deletion or `no` if absent. |

Back `findOrCreate` and `upsert` with a unique key. Keep the selector nonempty and separate from the values to change. A call like `upsert open, paid: yes` tries to overwrite a selector field and fails.

`revise` needs a full record issued by this collection. A copied object or a [projection](queries.md) lacks that history. The edit must run synchronously and return the same draft. Send mail, charge a card or trigger other external work outside the edit. Decide separately how those actions handle repeat requests. For several writes that must succeed together, see [SQL transactions](sql.md#change-two-prices-together).

## Exercise the unique rule

Append these lines inside the test. A third cart for Ada can have valid field values. Which line can detect that she already has an open cart?

```mamba
  candidate = make Cart open
  candidate.validate()
  duplicate = -> carts.create open
  assert.throws duplicate, {code: 11000}
  assert.equal carts.findOne(open)._id, fresh._id
```

`validate()` checks one candidate. The store checks the unique index on the attempted insert. That distinction also appears in [Mongoose validation](https://mongoosejs.com/docs/validation.html). In Wardell the [notes controller](../starter/controllers/notes.mamba) explicitly translates a duplicate into HTTP 409. A guarded revision conflict already carries status 409. Check the cause before choosing the recovery message.

Try changing the final `findOrCreate` in the main test to `carts.upsert open, qty: 5`. With the previous cart paid, both methods insert a new cart. The assertion that expected one now sees five. Change the expected quantity to five. Then call `carts.findOrCreate open, qty: 2` and `carts.upsert open, qty: 2` in that order. The first preserves five. The second writes two.
