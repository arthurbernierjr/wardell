# How one follow becomes two lists

Ann taps **Follow** on Bob’s profile. Bob should see Ann under Followers, and Ann should see Bob under Following. Writing an array on each account gives you two places to make a mistake. What happens if only one write succeeds?

Cookout stores a single record in a Wardell model called `Edge`. The kind tells you what happened. The source identifies the person who acted. The target identifies the person on the other end.

## Read the same record twice

| Question | Filter | Read this field |
| --- | --- | --- |
| Who does Ann follow? | kind is follow and source is Ann | target |
| Who follows Bob? | kind is follow and target is Bob | source |

The database key includes all three fields. A second tap on Follow can reuse the first record. A follow from Bob to Ann is a different record. An accepted friendship works differently. Cookout orders the two IDs before storing them so either direction identifies the same friendship.

## Trace the request

1. Register two accounts. Use Ann’s bearer token on `POST /users/follow/bob`. The guard loads Ann’s current account. A username in the request body cannot choose a different sender.
2. The controller resolves Bob and checks whether either person has blocked the other. If contact is allowed, it calls `Edge.findOrCreate` with the three fields.
3. Open `GET /me` as Ann and look for Bob’s ID in `follows`. Switch tokens and look for Ann’s ID in Bob’s `followers`.
4. Block Ann as Bob. The old follow disappears. Unblock Ann and check again. The old relationship stays gone until someone chooses to follow again.

## Where the guarantee ends

This example uses a separate in-memory database per application. Each change to the graph finishes synchronously before the next request can touch it. Restart the server and the graph disappears. Switching to a database driver also changes the concurrency problem. If a block can arrive between the permission check and a new follow, those writes need a shared consistency rule.

The native Cookout test runs the original specifications with a new setup fixture. The application uses Wardell controllers and models, Cookout’s MambaView pages and an in-memory mailer. The older [host compatibility check](release.md) still exercises the original Express application for comparison.
