# Who answers the ticket request?

The downtown cafe takes orders. The park counter has closed for the day. A customer at the park asks for one and a half burgers. Should the response say the counter is closed or the quantity is invalid?

The order of the checks decides. Put the counter check in **middleware**, a function that can end a request or pass it along. Put the quantity check in the **controller** that prices the ticket. Both counters can then use the same controller.

## Run three requests

In a [generated API project](../README.md#create-an-api), save this as `tests/counters.spec.mamba` and run `npm test`. The [test client](testing.md) sends real HTTP requests. The example has no database and saves no orders.

```mamba
grab {test} from 'node:test'
grab assert from 'node:assert/strict'
grab {application, input, problem, reply, router} from '@codecomeup/wardell'
grab {client} from '@codecomeup/wardell/testing'

# The group path supplies shop before this middleware runs.
counter = (req, res, next) ->
  if req.params.shop is 'park'
    return res.status(409).json msg: 'Counter closed'
  panic problem 404, 'Unknown counter' unless req.params.shop is 'main'
  res.locals.counter = 'Downtown'
  next()

ticket = input.object qty: input.integer min: 1, max: 99

# Wardell exposes the same request's res.locals as ctx.state.
price = (ctx) ->
  {qty} = ctx.body ticket
  reply 201, counter: ctx.state.counter, totalCents: qty * 595

test 'check the counter before pricing the ticket', (t) ->
  app = application()
  api = router '/api'
  api.group '/shops/:shop', counter, (shops) ->
    shops.post '/tickets', price
  app.mount api

  http = waitForIt client app
  t.after -> http.close()
  park = '/api/shops/park/tickets'
  main = '/api/shops/main/tickets'

  closed = waitForIt http.post(park, {qty: 1.5}).expect 409
  assert.deepEqual closed, {msg: 'Counter closed'}
  invalid = waitForIt http.post(main, {qty: 1.5}).expect 400
  assert.equal invalid.errors[0].field, 'body.qty'
  bill = waitForIt http.post(main, {qty: 2}).expect 201
  assert.deepEqual bill, {counter: 'Downtown', totalCents: 1190}
```

Look for the passing test named **check the counter before pricing the ticket**. The first two requests carry exactly the same JSON.

| Request | Last step reached | What the caller learns |
| --- | --- | --- |
| Park, 1.5 burgers | `res.status(409).json` | The counter is closed. The controller never reads the quantity. |
| Main, 1.5 burgers | `ctx.body ticket` | The counter is open. The [integer reader](input.md) rejects a fraction. |
| Main, 2 burgers | `reply 201` | The kitchen quoted 1190 cents for the downtown counter. |

A fraction is valid JSON. Broken JSON would fail earlier, in the default parser, before either counter runs. That distinction matters when two errors both produce HTTP 400.

## Follow control from one function to the next

1. **At setup**, `group` runs its callback once. It combines the router prefix, the group path and the verb’s path. `app.mount api` copies the resulting declarations. Inspect `app.routes()` to find `POST /api/shops/:shop/tickets`.
2. **On a match**, Express decodes the path parameters. The middleware reads `req.params.shop`. The `return` on the closed branch exits the function as soon as it sends the response. Calling `next()` there would also send the request into the controller.
3. **On an open counter**, `next()` passes control to the next step. The controller can read the display name from `ctx.state`. Storing it on `res.locals` keeps concurrent requests separate. A module-level variable would be shared by both customers.
4. **On success**, Wardell waits for the controller’s result and sends it. A middleware function that simply returns an object leaves the caller waiting. Use the Express response or call `next()` in middleware.

Put a check on one endpoint with `shops.post '/tickets', counter, price` instead of passing it to `group`. Use group middleware when every route in the group needs that check. A router’s `use` applies to declarations that follow it. See [routing and controllers](routing.md) for the complete route table.

## Choose the response

These expressions belong at the end of a controller. Try replacing its final line and predicting which assertion will fail.

| Expression | HTTP status | Response body |
| --- | --- | --- |
| `{status: 201}` | 200 | `{"status":201}` |
| `reply 201, {qty}` | 201 | `{"qty":2}` for two burgers |
| `nothing` | 200 | JSON `null` |
| `missing` | 204 | Empty |
| `reply 404` | 404 | Empty |
| `panic problem 404, 'Unknown counter'` | 404 | `{"msg":"Unknown counter"}` |

`reply` constructs a value that Wardell recognizes when the controller returns it. `panic problem` interrupts the current function. An ordinary thrown error reaches Wardell’s fallback with a generic 500 message if the response has yet to start. Use public problems only for messages you intend the caller to see.

For asynchronous work, use `waitForIt` inside the handler or return the promise so Express can observe a rejection. For an error delivered later to an Express callback, pass it to `next(issue)`. An Express error handler takes four arguments `(issue, req, res, next)`. Register it with `app.use` after the routes it handles. Forward an error with `next(issue)` when headers have already been sent.

## Check two different 404s

Before the end of the test, add these lines at the same indentation as the other assertions. Both requests should return 404. Which one reached `counter`?

```mamba
  unknown = waitForIt http.post('/api/shops/pier/tickets', {qty: 2}).expect 404
  typo = waitForIt http.post('/api/shops/main/ticket', {qty: 2}).expect 404
  assert.equal unknown.msg, 'Unknown counter'
  assert.equal typo.msg, 'Not found'
```

The pier request matched the route. The middleware raised the public problem. The singular `ticket` path missed the route altogether and reached Wardell’s default 404. A status assertion alone would have missed that difference.

For the underlying Express behavior, see [route matching](https://expressjs.com/en/guide/routing/), [using middleware](https://expressjs.com/en/guide/using-middleware/) and [error handling](https://expressjs.com/en/guide/error-handling/). Wardell adds the [controller context](../src/context.mamba) and [response conversion](../src/responses.mamba).
