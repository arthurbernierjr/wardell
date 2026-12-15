# The note didn’t save. Where did it stop?

A form clears. Your list stays the same. It’s tempting to open the database first. Start one step closer to the person using the app. Did the browser send a request?

Open the Network panel in your browser, submit one note and select the request to `/api/notes`. Look at the method, the response status and the response body. If there’s no request, start with the form handler. On a server-rendered Kofu page, the form can appear before its JavaScript is ready.

## Reproduce three outcomes

Use a fresh copy of the [notes project](../starter/README.md). The initial list contains one title. In a second terminal, set `origin` to the address printed by the running app. Keep the same server running for all three requests.

```sh
{ printf 'Paste the server address and press Enter: '
  read -r origin
  origin=${origin%/}; }
curl -i "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"  Learn Wardell  "}'
curl -i "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"Learn Wardell"}'
curl -i "$origin/api/notes" -H 'Content-Type: application/json' -d '{"title":"   "}'
```

Before you read the results, predict the final number of notes. Do the spaces make the first two titles different?

| Status | What happened | What to try |
|---|---|---|
| 201 Created | The reader trimmed the title. The new note has an ID. | Compare the response title with the submitted text. |
| 409 Conflict | The second title matches the first after trimming. | Change the title or show the existing note. |
| 400 Bad Request | Removing the spaces left an empty string. | Show a message next to the title field. |

Run `curl "$origin/api/notes"`. Expect **two notes**. Only the first request added one. If the second request returned 201, check whether you restarted an in-memory app or changed the uniqueness rule in the [model](../starter/models/Note.mamba).

## When none of those answers fit

**404 on a route you just added.** Run `npm run routes` in the same project. Compare both the HTTP method and the full path, including its group prefix. A mounted third-party handler can serve a route that Wardell’s table doesn’t list. Check the [router](routing.md) that owns it.

**401 after a successful sign-in.** The notes example has no sign-in step. In an [authenticated app](auth.md), check whether the token has expired and whether the account still exists. Keep tokens out of screenshots and logs.

**A successful save disappears on refresh.** Ask which store the server opened. Memory starts fresh with each process. With persistent storage, check the database name and the current viewer. [Todo](todo.md) shows how a fresh browser profile changes what a visitor sees.

## Make the fix stick

Open the [starter tests](../starter/tests/notes.spec.mamba). Add a test that submits a title with spaces, then the same title without spaces. Check both status codes and the final list length. A status alone cannot prove that a failed request left the data unchanged.
