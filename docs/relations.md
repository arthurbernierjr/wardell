# Load a category once for the whole menu

A cashier looking up a burger by ID needs its price. A menu designer needs to know which heading to put it under. Both screens use the same item. The difference is how they read it.

Goat Cafe stores one category ID on each dish. Rename the category today and the new name appears on the next menu. The price on a receipt follows a different rule. The customer paid the amount quoted at checkout, so that number comes from a [snapshot](models.md).

## Try it in memory

Save this as `menu.mamba` in an application with Wardell installed and run `./node_modules/.bin/mamba --strict menu.mamba`.

```mamba
grab {application, Model} from '@codecomeup/wardell'
grab {memory} from '@codecomeup/wardell/data'

blueprint Category inheritsFrom Model
  @text 'name'
  @hasMany 'items'

blueprint Item inheritsFrom Model
  @text 'name'
  @integer 'priceCents'
  @belongsTo 'category'

app = application database: memory(), models: [Category, Item]

app.run ->
  group = Category.create name: 'Sandwiches'
  burger = Item.create name: 'Hamburger', priceCents: 595, category: group._id
  present Item.find(burger._id).category
  menu = Item.withRelation('category').select 'name', 'category.name'
  present JSON.stringify menu.ascending 'name'
  shelves = Category.withRelation('items').select 'name', 'items.priceCents'
  present JSON.stringify shelves.find group._id
```

The first line is the generated category ID. The next two lines show the same link from opposite directions.

```json
[{"name":"Hamburger","category":{"name":"Sandwiches"}}]
```

```json
{"name":"Sandwiches","items":[{"priceCents":595}]}
```

Add a second item in the same category. Predict which array will get longer in each answer. Then rename the category with `Category.update group._id, name: 'Lunch'` and run the existing queries again. The queries remember the fields and filters. They read fresh records each time.

## Follow the two database reads

```text
Item.withRelation('category').ascending 'name'
  │
  ├─ 1   Read 22 dishes ordered by name.
  │      Hamburger  ─┐
  │      Hot Dog    ─┴─ same category ID
  │      Taco       ─── another category ID
  │      …              7 distinct IDs in all
  │
  └─ 2   Fetch the 7 matching categories together.
         Attach a separate category object to each dish.
         Keep the original order of the dishes.
```

The [menu controller](../spec/goat-cafe/controllers/menu.mamba) then sorts by category rank. Because this sort is stable, the dishes within each heading stay alphabetical. Detail requests still return a category ID. Changing the category object in a list result leaves the database and other dishes alone.

| Question | Read |
| --- | --- |
| Which category ID did we save? | `Item.find id` |
| What is the name of the burger’s category? | `Item.withRelation('category').select('category.name').find id` |
| Which dishes are in this category? | `Category.withRelation('items').find id` |
| What did this customer actually pay for? | `Order.where(user: userId, isPaid: yes).select('lineItems.qty', 'lineItems.item.priceCents').latest 'updatedAt', '_id'` |

Use `waitForIt` on the final read with MongoDB, SQLite or PostgreSQL. The same syntax works in memory. Inside controllers, Wardell binds the blueprints to the current application. Outside requests, use `app.run` or start from `app.collection Item`.

## Choose the shape

- Without `select`, loaded records keep their blueprint methods. An order can still call `totalCents()`. An absent root returns `null`, a missing requested parent becomes `null`, and a requested collection with no matches becomes `[]`.
- With `select`, name individual public fields. The result contains plain objects. Ask for `_id` explicitly if a client needs it. Wardell strips temporary join keys and omits absent optional fields. MongoDB receives the projection. Sorting can use a field that the result omits.
- Load relations before selecting through them. `select 'category'` on an ordinary dish gives the stored ID. With the category loaded, select `'category.name'` or `'category._id'`. Embedded arrays and snapshots already belong to the document and need no loading.
- Combine paths in one call or chain calls. `Category.withRelation('items.category')` requests two levels. A shared path runs once. Empty roots and branches excluded by a projection cost no additional lookup. The maximum is four relationship hops per path. An explicit inverse path can still produce a large result.
- A projection cannot select a password. Related records have password values cleared. Direct, unprojected account reads retain the private field for login. Use server-defined paths and restrict the root query to authorized records. A user’s `orders` includes open carts as well as paid orders. Keep the paid filter in the history query.
- Related objects are detached. Write changes through the owning collection. Loading a graph neither saves edits to its children nor guarantees one atomic view across multiple reads. The order of an inverse collection is unspecified. Query the child model directly for a particular sort order.

## When the names differ

`category` resolves to `Category`. For a collection, Wardell removes a final s or changes ies to y. It expects the child to declare a matching reference back to the parent. Give the exact model name and foreign key when those conventions do not fit.

```mamba
blueprint Writer inheritsFrom Model
  @hasMany 'work', model: 'Story', foreignKey: 'author'

blueprint Story inheritsFrom Model
  @belongsTo 'author', model: 'Writer'
  @belongsTo 'editor', model: 'Writer'
```

`Writer.withRelation('work')` now looks up stories by author, even when the writer also edits other stories. Register both blueprints in the application. An unknown model, an invalid inverse or an invalid projection fails when building the query, even if the collection is empty.

[Memory tests](../tests/relations.mamba) · [MongoDB command counts](../tests/mongo.mamba) · [Goat Cafe checks](acceptance.md)
