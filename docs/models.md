# Models and snapshots

A hamburger costs $5.95 when a customer puts it in the cart. The owner changes tomorrow’s price to $8. How much should the customer see on today’s receipt?

A reference to the current menu could give a different answer tomorrow. A snapshot copies the fields that belong to the sale. In Goat Cafe, each line keeps its own price in cents. Its subtotal comes from that copy.

## Try a price change

In a [generated API project](../README.md#create-an-api), save this as `quote.mamba` and run `./node_modules/.bin/mamba --strict quote.mamba`. Predict the subtotal before you run it. Which price does the line know about?

```mamba
grab {application, Model, Embedded} from '@codecomeup/wardell'

blueprint Line inheritsFrom Embedded
  @integer 'qty', default: 1, min: 1, max: 99
  @snapshot 'item', fields: ['name', 'priceCents']

  subtotal: -> @qty * @item.priceCents

blueprint Cart inheritsFrom Model
  @belongsTo 'user'
  @boolean 'isPaid', default: no
  @embedsMany 'lines', Line
  @unique ['user'], where: {isPaid: no}
  @index user: 1, updatedAt: -1
  @timestamps()

app = application models: [Cart]
burger = name: 'Hamburger', priceCents: 595
cart = make Cart user: 'ada', lines: [{item: burger}]
cart.validate()
burger.priceCents = 800
present cart.lines[0].subtotal()
present app.models().Cart.indexes[0]
```

The first line prints **595**. Try setting `cart.lines[0].qty = 2` before the call to `subtotal()`. The result becomes 1190. Set it to zero before `cart.validate()` and the range check fails. To remove a line, remove it from the array.

The second line shows the rule for one open cart per user. Its keys are `{user: 1}`, its filter is `{isPaid: false}` and it is unique. [Memory](memory.md), [MongoDB](mongo.md), [SQLite and PostgreSQL](sql.md) enforce this rule on writes. Constructing a model alone makes no changes to a collection.

## Choose a blueprint

- **Model** represents a record with an independent identity, like a menu item.
- **Embedded** represents part of a parent record. Here the cart owns its lines. Pass plain rows to the constructor to build independent child instances. If you supply an existing child instance, Wardell reuses it in a new array.
- **Account** identifies a model that represents a user. [Account authentication](auth.md) provides registration, password verification and duplicate-email detection.

The first call to `Cart.schema()`, construction of a cart, or registration in an app seals the definition and its ancestors. Finish declarations before that point. An inherited blueprint gets the parent fields and indexes plus its own declarations. Put a custom parent in its own module and import it into the child’s file. In strict mode the compiler can misreport inherited declarations as missing members when both are in the same file.

## Declare fields

| Declaration | Behavior |
| --- | --- |
| `@text 'name', trim: yes, min: 1` | Trim surrounding whitespace. Text bounds use string length. |
| `@integer 'qty', default: 1, min: 1` | Accept safe integers. An explicit zero stays zero. |
| `@boolean 'isPaid', default: no` | Accept a boolean. Strings like `'false'` fail. |
| `@email 'email', normalize: yes, unique: yes` | Trim and lowercase the string. Record a unique index. Address verification is separate. |
| `@password 'password'` | Keep the field non-enumerable. JSON and object spreads omit it. Code with the record can still read it. |
| `@belongsTo 'user'` | Store the user ID. Load the account with `Order.withRelation('user').find id`. |
| `@hasMany 'orders'` | Load the inverse with `User.withRelation('orders').find id`. Assigning an array to this virtual field during construction fails. |
| `@embedsMany 'lines', Line` | Construct a fresh array and restore methods on plain child rows. |
| `@snapshot 'item', fields: ['name', 'priceCents']` | Freeze a copy of the selected enumerable scalar fields. Convert dates to ISO strings. Nested objects must be reduced to scalar values first. |
| `@timestamps()` | Initialize createdAt and updatedAt as UTC strings. Preserve supplied dates. Call `cart.touch()` to advance updatedAt. |

Constructors reject undeclared keys, accept storage metadata `_id` and `__v`, and check supplied scalar types. Only missing values take defaults. `validate()` checks bounds and current field types recursively, allowing older data to be read before a write policy is applied. Omitted fields may remain absent. Neither step authenticates a caller, checks reference existence, or decides which inputs the caller may change. Build records from selected, trusted values.

[Query a collection](queries.md) to filter, sort and select its fields. For related records, see [how to choose fields and override relation names](relations.md).

## Inspect the catalog

`app.models()` returns a frozen lookup for that application. Register the collection roots. Wardell includes the embedded schemas they reference. `Cart.schema().fields.lines.model` points to Line, `columns` lists field definitions in declaration order and `indexes` holds ordered keys, uniqueness and equality predicates. Wardell checks field references after declarations finish, so an index can mention updatedAt before the timestamps declaration.

The full cafe uses [Order](../spec/goat-cafe/models/Order.mamba), [LineItem](../spec/goat-cafe/models/LineItem.mamba) and a [receipt view](../spec/goat-cafe/views/receipt.mamba). The [cart service](../spec/goat-cafe/services/Cart.mamba) captures prices in cents on all four stores and each receipt uses its own historical quote.
