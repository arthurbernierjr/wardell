# A task that survives a restart

You check off “Read” on your laptop. The browser draws a checkmark. Now close the server, start it again and refresh the page. Is the checkmark still there?

A checked box tells you what the browser believes. To find out what the application saved, follow a single task through the full Kofu Todo app.

## Three jobs behind one checkbox

**Wardell** accepts the request and passes it to the mounted application. **Kofu** matches the route, identifies the viewer and calls the action. **MongoDB** keeps the task after both processes stop. The browser never receives a database connection.

For an existing Kofu app that already handles JSON and sessions, keep its request handling intact. This is the listener adapter used in the test. Here `app` is the existing Express application with Kofu already mounted. The host runs on an available loopback port when you omit `port`.

```mamba
grab {application} from '@codecomeup/wardell'

startHost = (app) ->
  host = application json: no
  host.mount app
  waitForIt host.start()
  host
```

`json: no` leaves the body stream for Kofu. A stream is a sequence of bytes you read in order. If another middleware consumes it first, the action may receive an empty request. Use this setting only when the mounted app handles the body. For new Wardell routes using `ctx.body`, keep Wardell’s parser enabled. See [Kofu pages](kofu.md) for the integrated starter.

## Follow one task

A revision is a number that changes after a successful edit. Count the changes you expect to see before opening the table.

| Your action | What you should see | What the store records |
|---|---|---|
| Add **Read** | 0 of 1 done | A new task at revision 1 |
| Check the box | 1 of 1 done | The same ID, now done at revision 2 |
| Choose **Active** | No tasks in this view. | The task still exists |
| Choose **Done**, then rename it **Read a chapter** | The new title | Revision 3 |
| Restart the server and reload | Read a chapter, still checked | The same saved task |
| Remove the task | 0 of 0 done | No task remains in this fresh database |

Filtering changes which rows you see. It does not write a new revision. That distinction matters if you’re debugging a task that seems to have disappeared.

## Try a second browser

Before deleting the task, open the app in a fresh browser profile. The new viewer should see an empty list. A second tab in the same profile can share cookies, so it won’t prove the lists are independent.

If the original viewer also sees an empty list after restart, check three things in order. Did you keep the same database? Did the session key change? Did you keep the original browser profile? A new viewer and a lost write look alike on a blank screen.

## Reproduce the check

The full Todo fixture belongs to Kofu. The Wardell integration test builds an isolated copy and starts its own MongoDB process. Follow the [package checks](release.md) to prepare the archives and test tools, then run `npm run test:todo` in the Wardell checkout.

The test checks the saved revision directly and looks for the renamed task in the HTML returned after restart. That last check catches a server-rendering failure a browser could otherwise hide by fetching the task later. The connection closes when the host stops. The test removes its temporary database on exit.
