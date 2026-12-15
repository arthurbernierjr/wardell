# Build a query for one customer

Ada and Ben both ordered lunch. Each wants a list of dishes still waiting at the counter. The kitchen tracks a pickup number for each dish. A customer only needs the names.

A query answers three separate questions. **Which rows** may this customer see? **Which fields** belong on the screen? **What order** should the screen use? Keeping the choices separate lets the kitchen sort by a number it never sends to the customer.

## Predict the pickup list

Save this as `tests/pickup.spec.mamba` in a [generated API project](../README.md#create-an-api) and run `npm test`. Before you run it, cover the assertions. Which dish should be first?

```mamba
grab {test} from 'node:test'
grab assert from 'node:assert/strict'
grab {application, Model} from '@codecomeup/wardell'
grab {memory} from '@codecomeup/wardell/data'

blueprint Dish inheritsFrom Model
  @text 'owner'
  @text 'name'
  @integer 'pickup', min: 1
  @boolean 'ready', default: no

test 'Ada sees her remaining dishes in pickup order', ->
  app = application database: memory(), models: [Dish]
  dishes = app.collection Dish
  tea = waitForIt dishes.create owner: 'ada', name: 'Tea', pickup: 3
  soup = waitForIt dishes.create owner: 'ada', name: 'Soup', pickup: 2
  rice = waitForIt dishes.create owner: 'ben', name: 'Rice', pickup: 1

  mine = dishes.where owner: 'ada'
  waiting = mine.where ready: no
  names = waiting.select 'name'

  first = waitForIt names.ascending 'pickup', '_id'
  assert.deepEqual first, [{name: 'Soup'}, {name: 'Tea'}]
  assert.equal (waitForIt mine.find rice._id), nothing

  waitForIt dishes.update soup._id, ready: yes
  second = waitForIt names.ascending 'pickup', '_id'
  assert.deepEqual second, [{name: 'Tea'}]
  assert.equal (waitForIt mine.all()).length, 2
  assert.equal (waitForIt names.find tea._id).name, 'Tea'
```

Look for **Ada sees her remaining dishes in pickup order**. Rice has the lowest pickup number but belongs to Ben. Soup was inserted after tea but comes first at pickup. The second read drops soup because its status changed.

## Separate the question from the answer

| Expression | Effect | Reads the store? |
| --- | --- | --- |
| `dishes.where owner: 'ada'` | Describe Ada’s rows. | No |
| `mine.where ready: no` | Add a condition. The original `mine` still includes ready dishes. | No |
| `waiting.select 'name'` | Choose the fields to return. | No |
| `names.ascending 'pickup', '_id'` | Return a sorted list. Resolve ties by ID. | Yes |
| `mine.find rice._id` | Match the ID **and** the owner. | Yes |

Wardell keeps a query’s instructions. Each final read uses the data available at that time. Put `waitForIt` on that read. The same spelling works with synchronous [memory](memory.md) reads and asynchronous [SQL](sql.md) or [MongoDB](mongo.md) reads. The earlier `first` array stays as it was.

In a controller, build the owner condition from a [verified account](auth.md), for example `Dish.where owner: ctx.user._id`. Here the two short names stand in for those IDs. An ID from the URL identifies the requested record. It says nothing about who may see it. The assertion about rice checks that even a known ID stays inside the owner’s query.

## Pick a final read

| Need | Call on a query | No match |
| --- | --- | --- |
| A specific stored ID | `mine.find id` | `nothing` |
| One record matching additional fields | `mine.findOne ready: yes` | `nothing` |
| Every match, with no sort requested | `mine.all()` | `[]` |
| Lowest pickup number first | `mine.ascending 'pickup', '_id'` | `[]` |
| Highest pickup number first | `mine.latest 'pickup', '_id'` | `[]` |

`latest` sorts every supplied key in descending order. For chronological results, declare `@timestamps()` and use `latest 'createdAt', '_id'`. Use a unique final key for a predictable tie-break. If several records could match `findOne` and the winner matters, use an ordered list or declare a unique key.

Filters compare declared scalar values for equality. Combine conditions by chaining `where` or giving it several fields. Supplying a conflicting value for an existing condition raises an error. For example, `mine.where owner: 'ben'` cannot replace the Ada filter. Pass a boolean such as `no` for `ready`. A string from a query parameter requires an explicit conversion after checking the allowed values.

## Decide what leaves the kitchen

`waiting` returns detached Dish instances. `names` returns plain objects containing only `name`. The sorting fields stay out of the result. To make each row clickable, ask for `select '_id', 'name'`. For data from another record, use [withRelation before selecting its fields](relations.md#choose-the-shape).

The distinction matters for edits. Calling `select` creates a view for display. Even if that view includes `_id` and `__v`, it cannot stand in for the full record that [revise](writes.md) expects.

## Exercise the empty list

Append these lines inside the test. Before running it, predict the difference between a dish that has left the waiting list and a dish that has been deleted.

```mamba
  waitForIt dishes.update tea._id, ready: yes
  assert.deepEqual (waitForIt names.all()), []
  assert.equal (waitForIt waiting.find tea._id), nothing
  assert.equal (waitForIt mine.find tea._id).ready, yes
  assert.deepEqual first, [{name: 'Soup'}, {name: 'Tea'}]
```

Both dishes still belong to Ada. Reading through `waiting` hides the ready tea. Reading through `mine` finds it, and the first array still describes the original pickup list. Replace the update with `waitForIt dishes.delete tea._id`. The third assertion now tries to read `ready` on an absent record.

## Coming from Mongoose

A [Mongoose query](https://mongoosejs.com/docs/queries.html) can execute when awaited. In Wardell, choose a final read such as `all()` or `find id` and await its result. Reuse `names` for a fresh read. To load a referenced record like a dish’s category, compare [Mongoose populate](https://mongoosejs.com/docs/populate.html) with [Wardell’s batched category lookup](relations.md#follow-the-two-database-reads).
