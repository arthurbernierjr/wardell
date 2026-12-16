# Routing and controllers

A customer asks for an item by ID. The router decides which code runs. Middleware checks who is asking. The controller reads the ID, gets the item and returns it. Wardell serializes the result to JSON.

## Follow a request

Save this as `menu.mamba` in a [generated API project](../README.md#create-an-api). Run `./node_modules/.bin/mamba --strict menu.mamba` and use the printed address for the requests below. Press Ctrl+C when you finish.

```mamba
grab {application, router, problem} from '@codecomeup/wardell'

app = application()
api = router '/api'

show = (ctx) ->
  panic problem 404, 'Item not found' unless ctx.param('id') is '42'
  name: 'Hamburger'
  shop: ctx.params.shop
  extras: ctx.query.extra

api.group '/shops/:shop', (shop) ->
  shop.get '/items/:id', show

app.mount api
present app.routes()
present waitForIt app.start()
```

Read `address` and `port` from the printed object. The example below uses `127.0.0.1` and port `3456`. Replace `3456` with your port and run this in another terminal. Keep the quotes so the shell sends both values.

```sh
curl 'http://127.0.0.1:3456/api/shops/main/items/42?extra=pickle&extra=onion'
```

The response is `{"name":"Hamburger","shop":"main","extras":["pickle","onion"]}`. Change 42 to 43 and you get HTTP 404 with `{"msg":"Item not found"}`. The fixed ID illustrates dispatch. The [Goat Cafe menu controller](../spec/goat-cafe/controllers/menu.mamba) looks up real records.

## Define the table before starting

Use `get`, `post`, `put`, `patch`, `delete`, `head` and `options` on an application or a router. Each verb takes a path, optional Express middleware and one final controller. Register literal paths like `/orders/cart` before a more general path like `/orders/:id`. Express matches in declaration order. Declare an explicit HEAD route before GET if you need a separate response.

Use literal path segments or named parameters. Each parameter name must be unique across the entire path. A group callback runs synchronously at setup. Controllers can await data. Duplicate method and path combinations fail even if only the parameter names differ. Wardell reserves GET and HEAD for its two health URLs.

`app.mount api` takes a snapshot. Later additions to the router do not change the app. If a declaration in a group, resource or router mount fails validation, Wardell discards that batch. `app.routes()` returns detached records with `method`, `path` and `authenticated` in registration order. This table covers explicit Wardell routes. It excludes health checks, implicit HEAD and OPTIONS handling and third-party Express middleware.

## Choose what runs before a controller

- `app.use verify` adds middleware in Express order. Register it before mounting the router it protects. A legacy Express app may also be mounted at the root.
- `api.use trace` on a router adds a step to subsequent declarations in that scope.
- `api.group '/shops', verify, (shops) ->` applies verification to the group. Use this form for group middleware on an application.
- `api.get '/cart', checkStock, show` runs a step for one endpoint.

Middleware receives `(req, res, next)`. Call `next()` to continue, or send a response to stop. A controller receives one context and returns the response. [Run a counter check](middleware.md) to see how an early response, a validation failure and a successful ticket travel through the same route.

`api.authenticated ->` uses [Wardell’s bearer guard](auth.md) when configured. It verifies the token and loads the current account before calling the controller. Without bearer configuration, earlier trusted middleware must set `req.user`. Both paths return HTTP 401 for an absent identity. Set `unauthorized` on the bearer descriptor or on a middleware-only application to customize the message.

## Read the request

| Context | Meaning |
| --- | --- |
| `ctx.params`, `ctx.param 'id'` | Decoded URL parameters. The helper raises a 400 if that name is absent. |
| `ctx.query`, `ctx.headers` | Parsed query values and request headers. A repeated query key can produce an array. |
| `ctx.body()` | Parsed JSON, possibly absent. |
| `ctx.state` | Request-local data from Express `res.locals`. |
| `ctx.user`, `ctx.auth.expiresAt` | Current account and expiration date from bearer authentication or existing middleware. |
| `ctx.request`, `ctx.response` | The original Express objects, for example to stream a file. |

Use [Wardell input readers](input.md) to check a JSON body or URL parameter before invoking a service. For a custom rule, pass a function to `ctx.param 'id', readId` or `ctx.body readOrder` to transform input. The reader decides what to accept and can raise a public problem. Passing `Number` alone can yield NaN. See [cart edits](../spec/goat-cafe/controllers/orders.mamba) for a reader that checks the ID before accessing storage.

## Expose only the actions you mean to support

This separate excerpt needs a `menu` controller with `index` and `show` handlers.

```mamba
api.resources '/items', {index: menu.index, show: menu.show}
```

That declaration only registers two reads. Add actions individually to expose writes.

| Action | Method | Path |
| --- | --- | --- |
| index | GET | /items |
| create | POST | /items |
| show | GET | /items/:id |
| update | PUT and PATCH | /items/:id |
| destroy | DELETE | /items/:id |

Use explicit verbs when PUT and PATCH need different behavior. See the [executable routing tests](../tests/routes.mamba) for middleware order, status codes and failure cases.

## Reading the route table

The `authenticated` flag in `app.routes()` records membership in a Wardell `authenticated` group. A route with custom bearer middleware can still show `false`. For example, Cookout checks the current user before serving `/me` through its own guard. Read the middleware chain and test a request without credentials before calling a route public.
