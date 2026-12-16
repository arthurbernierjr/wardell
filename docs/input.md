# Validate a request before changing a cart

A customer taps the minus button on their last hamburger. Goat Cafe sends a quantity of zero. Zero means “remove this line.” A missing quantity means the server has no instruction. Treat those two requests alike and a broken form can delete somebody’s lunch.

A reader is a function that checks one piece of input. Define it once, then call it whenever a request arrives. A successful read gives you the values to use. An invalid read interrupts the controller before the next line runs.

## Try the quantity reader

In an app with Wardell installed, save this as `edit.mamba` and run `./node_modules/.bin/mamba --strict edit.mamba`.

```mamba
grab {input} from '@codecomeup/wardell'

quantity = input.object
  itemId: input.objectId()
  newQty: input.integer min: 0, max: 99

edit = quantity itemId: 'ABCDEF0123456789ABCDEF01', newQty: 0
present JSON.stringify edit
```

You should see one line. The letters in the ID are now lowercase and the zero survived.

```json
{"itemId":"abcdef0123456789abcdef01","newQty":0}
```

Keep that call as written. Append this handler to `edit.mamba` and run the file again. Make further changes inside `attempt`, one at a time.

```mamba
attempt
  quantity itemId: 'oops', newQty: '0'
onFail issue
  present issue.errors
```

Both fields need attention. The direct call reports `input.itemId` and `input.newQty`. Inside a controller the paths start with `body` or `params` so a client can locate the bad values.

For a separate check, replace only the indented call inside `attempt` with `quantity itemId: 'ABCDEF0123456789ABCDEF01', newQty: 0, priceCents: 1`. The ID and quantity now pass. What does the reader report about the extra key?

## Put the read ahead of the write

The [orders controller](../spec/goat-cafe/controllers/orders.mamba) uses the same reader. The customer chooses an item and a quantity. The authenticated request supplies the customer’s ID. The cart service owns the prices.

```mamba
change = (ctx) ->
  {itemId: id, newQty} = ctx.body quantity
  receipt waitForIt Cart.change ctx.user._id, id, newQty
```

```text
PUT /api/orders/cart/qty
          │
          ├── No verified customer          → 401
          │
          ├── Unknown key or invalid field  → 400  Cart stays unchanged
          │
          └── Valid ID and quantity
                        │
                        ├── 0       Remove the line
                        └── 1…99    Set the quantity of an existing line
```

For a URL like `/api/items/:id`, use `id = ctx.param 'id', input.objectId()`. A valid ID can still point to a dish that no longer exists. Finding that dish and deciding who can edit it are application decisions.

## Help the caller fix the request

When the JSON body contains a valid item ID and `newQty: 100`, Wardell returns HTTP 400.

```json
{
  "msg": "body.newQty: Use a number no greater than 99.",
  "errors": [
    {"field": "body.newQty", "code": "max", "msg": "Use a number no greater than 99."}
  ]
}
```

Display `msg` once or use each error’s `field` and `code` to highlight the form. Unexpected keys produce one `unknown` issue at the containing object. The response lists allowed field names and leaves out untrusted names and submitted values. Malformed JSON and oversized bodies fail earlier in the HTTP parser and carry only `msg`.

## Pick a reader

| Reader | What it accepts |
| --- | --- |
| `input.object shape` | A plain JSON object with exactly the declared fields. Nest another object reader for a grouped form. Every declared field is required. |
| `input.text trim: yes, min: 1, max: 100` | A string. Optional trimming happens before inclusive length checks. Length uses JavaScript string units. |
| `input.integer min: 0, max: 99` | A safe whole number, including zero. Numeric strings, flags and fractions fail. Either bound can be omitted. |
| `input.boolean()` | A JSON boolean. Use `false` without quotes. |
| `input.objectId()` | Exactly 24 hexadecimal characters, returned in lowercase. |
| `input.email normalize: yes` | An ordinary ASCII mailbox with a dotted domain. Normalization trims and lowercases. This check cannot verify ownership and does not support every mail address format. |
| `input.password min: 3, maxBytes: 72` | A string with a minimum length after ignoring surrounding whitespace. The returned string keeps all whitespace. The minimum defaults to three for the classroom example. A UTF-8 byte limit is optional. |
| `input.password forLogin: yes` | A nonempty string. Login skips the registration minimum. An explicit byte limit still applies. |
| `input.empty()` | An absent body or an empty JSON object. Use this for actions such as checkout where the customer sends no fields. |

The [account controller](../spec/goat-cafe/controllers/accounts.mamba) limits both password reads to 72 UTF-8 bytes to match [Wardell’s account methods](auth.md). The cafe’s three-character signup rule preserves the classroom exercise. Choose an enrollment policy for your own application. Review existing accounts before adopting the cafe’s address and byte limits. A login form should send just email and password. Confirmation belongs in the browser.

Set `Content-Type: application/json` when submitting JSON. Wardell answers 415 if an input reader receives a payload Express left unparsed because of its content type. Custom reader callbacks and `ctx.body()` remain available. Use a Wardell reader for each field inside `input.object`. Misspelled options, invalid bounds and unsupported field declarations fail when the reader is built.

[Reader tests](../tests/input.mamba) · [Complete cafe journey](../tests/cafe/contract.mamba) · [Routing](routing.md)
