# How one follow becomes two lists

Ann taps **Follow** on Bob’s profile. Bob should see Ann under Followers, and Ann should see Bob under Following. Writing an array on each account gives you two places to make a mistake. What happens if only one write succeeds?

Cookout stores a single record in a Wardell model called `Edge`. The kind tells you what happened. The source identifies the person who acted. The target identifies the person on the other end.

## Read the same record twice

| Question | Filter | Read this field |
| --- | --- | --- |
| Who does Ann follow? | kind is follow and source is Ann | target |
| Who follows Bob? | kind is follow and target is Bob | source |

The database key includes all three fields. A second tap on Follow can reuse the first record. A follow from Bob to Ann is a different record. An accepted friendship works differently. Cookout orders the two IDs before storing them so either direction identifies the same friendship.

## Predict the result

Ann follows Bob twice. Bob blocks Ann, then lifts the block. How many times does Ann appear in his followers after each step? Draw two columns on paper for Ann’s Following and Bob’s Followers. You can work through this without accounts, credentials or a running server. The notes starter has no social routes.

## Trace the request

In native Cookout, the guard on `POST /users/follow/bob` identifies Ann from her authenticated account. A username in the body cannot change the sender. The controller looks up Bob by the username in the path. Has Ann blocked Bob? Has Bob blocked Ann? Either block stops the follow. Otherwise `Edge.findOrCreate` looks for that exact directed follow and creates it if absent.

Compare your columns with the two views of `GET /me`.

| Action | Ann’s Following (`follows`) | Bob’s Followers (`followers`) |
| --- | --- | --- |
| Ann follows Bob | Bob’s ID | Ann’s ID |
| Ann follows Bob again | Bob’s ID once | Ann’s ID once |
| Bob blocks Ann | Empty | Empty |
| Bob lifts the block | Empty | Empty |
| Ann follows Bob anew | Bob’s ID | Ann’s ID |

Blocking removes the record both views were reading. Lifting the block only makes a new follow possible.

## Where the guarantee ends

This example uses a separate in-memory database per application. Each change to the graph finishes synchronously before the next request can touch it. Restart the server and the graph disappears. Switching to a database driver also changes the concurrency problem. If a block can arrive between the permission check and a new follow, those writes need a shared consistency rule.

## Check the model in code

Open [tests/cookout/native.mamba](../tests/cookout/native.mamba) and find “Wardell owns the social graph and route table”. The assertion after the follow looks for `{kind: 'follow', source: ann.id, target: bob.id}`. Compare the IDs with your first row. Reversing them would say Bob followed Ann. This assertion checks direction only. The block and unblock rows are separate predictions.

## Optional fixture check

If you have the integration fixture, follow [Prepare the inputs](release.md#prepare-the-inputs). From the Wardell repository root with dependencies installed, export three absolute paths in the same shell. Use `COOKOUT_DIR` for the Mamba Cookout checkout with its test dependencies installed, `WARDELL_ARCHIVE` for the Wardell 2.0.4 tarball and `MAMBA_ARCHIVE` for the matching MambaScript 2.0.4 tarball. The isolated install runs offline, so cache the dependencies first. Run the [native Cookout check](release.md#native-cookout) there.

```sh
npm run test:cookout
```

The native Cookout test runs the original specifications with a new setup fixture. The application uses Wardell controllers and models, Cookout’s MambaView pages and an in-memory mailer. The separate [host compatibility check](release.md#repeat-the-application-checks) exercises the older Express application.
