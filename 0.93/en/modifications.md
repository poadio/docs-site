# Changes

> Everything that changed in the project, in plain words; go back to a moment or to an object's version; what your branch changes, before you merge.

Every action in the console (a page, a table, a flow, a function…) is already recorded in git. The **Delivery › Changes** screen reads that history back in plain words, without git vocabulary, locally and on poad.io.

## Whole project

- Changes are grouped by day, then by session: the same person, actions less than 20 minutes apart.
- Filters: object type (pages, tables, flows, functions, sources), person, period, branch.
- A change made outside the console (a manual commit, a `git push`) shows up too, with its message.
- On the right, the detail: what was added (+), changed (~) or removed (−) in the object, SQL or code in colour.
- Messages say what changed, one verb per object: only the changed page, “Table prets : temps réel activé”, a flow’s links in sentences (messages are in French).
- A table created with its fields reads the same in the commit message and in the feed: “Table prets : créée (5 champs)”. Turning on realtime for a table gives “Table materiels : temps réel activé”, then the pages changed in the same action. Regenerated types are only named when they change alone.
- A constraint message set with `poad.set_message` reads “Contrainte fin_apres_debut : message modifié” (“Politique … : message modifié” for an RLS rule). A field rule reads as a sentence: “Champ qte : obligatoire, au moins 1”.
- **Open** goes to the object; **Versions** opens its sheet (see below).

## Go back to a moment

A kind of Time Machine: **Go back to…**, above the feed, puts the project back as it was **right after** a chosen change.

- Hover or click a change: it is marked **Go back here**, and everything above it is struck through, **will be undone**.
- The bottom bar sums it up: the moment, how many changes are undone, how many objects are touched, and a reminder that the database keeps its data and migrations. **See preview** shows what changes, object by object, in plain words (− removed, + added, ~ changed), no JSON.
- Going back creates a new “Back to …” change: nothing is erased from history, you can go back again, or undo the going back.
- With a type filter (Pages, Flows…), only that group goes back; the rest of the project does not move. The person filter only hides rows: other people's changes above the moment are undone too.
- Locally, every service reads the restored files before going back finishes: nothing to restart. On poad.io, going back is deployed like a push on the branch, with approval if the environment requires it.
- **Quit** or Escape leaves the mode.

## An object's sheet

- **Versions**, in a change's detail, opens the object's sheet: all its versions, newest first, with **Deleted** when it was deleted.
- Publishing an application no longer adds false **Deleted** or **Created** entries to its pages’ history: the online version belongs to the application, not to its pages.
- Click a version: the difference with today shows, then **Go back to this version** restores this object only; the rest of the project stays as it is.
- A deleted object can also be found through **Deleted objects**, above the feed: each row opens its sheet, to bring it back as it was.
- A deleted page is listed there as soon as it is deleted from the draft, even if the published version still contains it: open its versions to bring it back.
- Going back to a version of a page, or bringing back a deleted page, puts it back in the draft only. The online version does not change: it follows at the next publication.
- An application’s stores and shared settings come back through the application’s versions.
- **Open** goes to the object (unless it was deleted). A table does not go back this way: its structure lives in migrations; its sheet lists its migrations and offers **Write the inverse migration**.

## Migrations are never undone

A migration has already touched the database: it is not removed. **Write the inverse migration** opens the SQL editor prefilled with the inverse when it is safe (table created → dropped, column added → removed, index, view, policy, trigger, RLS). Inserted or deleted data does not come back by itself: the screen explains it instead of guessing. The only exception: **Restore** on a production deploy puts back the whole database from before it, data included (see [Git repository](https://docs.poad.io/0.93/en/depot-git/)).

## This branch

- What the branch changes compared with `main`, object by object, with the number of changes.
- **Migrations**: replayed one by one on an empty database to check they go through (**Check** button).
- **Tests**: runs the project tests.
- **Expected conflicts**: the merge is computed as a dry run, nothing is written. For each object: automatic merge (both sides changed different things), migration order recomputed, or a simple choice between the branch value and the `main` value.
- **Merge into main** is only possible once every choice is made. **Refresh from main** does the opposite: the branch receives what is new on `main`.

## Home

The **Latest changes** card on the home screen shows the last five, with a link to the screen.

## Assistants and API

- Saving through the API or the MCP is an action like in the console: it becomes a commit, even when the page is published right after.
- MCP tools: `project_changes` (the feed, same filters), `branch_changeset` (what the branch changes, expected conflicts), `git_object_history` (an object's versions; `compare` with `sha`: what changes from today to that moment; `deleted`: deleted objects), `git_revert_preview` then `git_revert` (go back to a moment: `sha` = the change, no `object` for the whole project, an object, or `group:flows`).
- API (`service_role` key): `GET /meta/v1/git/changes` and `GET /meta/v1/git/changeset?from=dev&into=main`, `GET /meta/v1/git/history/compare?sha=…`, `GET /meta/v1/git/history/deleted`, `GET` then `POST /meta/v1/git/revert`.

```bash
curl "$POAD_URL/meta/v1/git/changes?kinds=pages&since=2026-12-01T00:00:00Z&limit=20" \
  -H "Authorization: Bearer $SERVICE_ROLE_KEY"
```

## Logs

Every read leaves a line in the log sink: `changes_listed` and `changeset_computed` (duration, number of changes, conflicts), `migrations_replayed` for the migration check. `poad logs meta` shows them. Every going back leaves a `git_revert` line (`poad logs git event=git_revert`): the moment, what goes back (object, group or `project`), the number of undone changes, the request; then `git_revert_reloaded` once the services have read the files.
