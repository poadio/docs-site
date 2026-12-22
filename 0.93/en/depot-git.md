# Git repository

> The code of your project in its own git repository: clone, branch, push; a push to a branch updates, all or nothing, the environments that follow it automatically; production waits for “Update”.

*The project code lives in its own git repository, backed up with it.*

- Your machine — git push
- CI — deploy token
- Project repository — /git

## Where it is

Every project has its git repository at `<project address>/git/<ref>.git`, for example `https://aij2t3mo17gq.poad.dev/git/aij2t3mo17gq.git` (engine 0.93.6; before, `/git`, still accepted). It is the real git server: clone, branches, fetch and push work as on any forge. The repository is stored with the project and goes into its backups.

In the console: **Delivery › Git** (full clone command, branches, last commits, deploy tokens). In a terminal: `poad cloud info`.

## Clone without copying anything

```bash
npm i -g poad && poad login        # once per machine
git clone https://aij2t3mo17gq.poad.dev/git/aij2t3mo17gq.git demo
cd demo
poad start                          # no question
```

- The CLI becomes the git credential helper for `*.poad.dev` and `*.poad.io`: git asks neither a name nor a password. It is set up by `poad login`, by `poad git setup`, and on its own by the first poad command after an update when a poad.io session exists.
- `poad start` in a clone picks the ports of your machine and keeps them in `poad/local.toml`, outside git (two developers, two machines); it starts on the engine version of the repository without a question and links the folder to its poad.io project (like `poad link`).
- In a project already linked, `poad link` adds the `poad` remote: `git push poad main`.

## Branch and push

```bash
git switch -c feature/map
# … changes in poad/ …
git commit -am "Map of the sites"
git push -u origin feature/map
```

Without poad (a CI): any user name (`poad`), password = a deploy token. When git is refused, it shows both ways.

## A push deploys, all or nothing

From engine 0.93.9, a push to a branch **linked** to an environment deploys it before being accepted: `main` is production; another branch is linked when an environment of the same name exists (`poad env create dev`). Other branches are stored and backed up, nothing starts. Each environment follows its **Updates** setting: automatic, it deploys this way; on demand (production, by default), the commit is stored and waits (see “Environment updates”).

```bash
poad deploy -m "Loans table"             # git add poad/, commit, git push poad, then the details
git push poad main                        # the same by hand, or from a CI
git push -o dry-run poad HEAD:main        # dry run: the plan, nothing stored nor deployed
git push -o allow-destructive poad main   # production: accept migrations that lose data
```

- Pending migrations run in **a single transaction**, then the code is switched on. At the slightest error everything is rolled back: the push is refused and the environment stays on its previous commit.
- If the new code does not start, the environment takes back the code of its previous commit; migrations already applied stay.
- What cannot run in a transaction (`CREATE INDEX CONCURRENTLY`…) runs apart, after the transaction, and is reported.
- An applied migration whose file changed is never replayed: the deploy is refused (`migration_changed`).
- An older migration that arrives late (through a merge) is applied, with a warning.
- Production: the [production checks](https://docs.poad.io/0.93/en/depot-git/#production-checks), and a backup of the database before the migrations.
- In production, the repository lives in the engine that restarts: the push is accepted once the migrations are done and the code stored (“✓ migrations appliquées, code rangé”), then the code goes live a few seconds later. If it does not start, the previous code comes back on its own; `poad deploy` and `poad status` give the final result.
- Project with production only: the production checks never block the push; the points to check show as warnings (`remote: poad: ⚠ …`).

The result arrives in the output of git (`remote: poad: …`): deployed, refused or failed, with the reason. `poad deploy` commits if you want (`-m`), shows the plan and asks for a confirmation for production, then pushes.

### Language and points to check

The `remote: poad: …` lines and the points of the production checks follow the project language: `lang` at the top level of `poad/config.toml` (`"fr"` or `"en"`; English by default).

```toml
# poad/config.toml
lang = "en"
```

When the **production checks** have something to say, each point is listed in the push output, with its label: “Blocks” (the push is refused) or “To check” (the push goes through). Only a poad.io administrator can lift a block, for the next production deploy (valid for 1 hour); it is logged, and the next push goes through.

### Status and going back

- `poad status` shows three states side by side: your workstation (uncommitted changes, ahead or behind), the branch on poad.io, and the environment (the commit that runs there, the last deploy).
- In **Delivery › Git**, each commit carries its status (deployed, failed, refused) and its environment; the assistant reads it too.
- **Back to the previous deploy** puts back the code of the commit deployed before. Code only: the database stays as it is. To put the database back too, use **Restore** (below).
- Pushing the same commit again deploys nothing (git has nothing to send). To redeploy the current commit of an environment, migrations included and still all or nothing: `poad deploy --again` (`--env dev` for an environment), or **Redeploy** on the commit in **Delivery › Git**.

> `poad deploy` no longer sends an archive: it goes through git. With an engine older than 0.93.9, update the project engine (console › Settings), then the CLI (`npm i -g poad`) and `poad link`.

### Restoring the backup taken before a deploy

Before applying the migrations of a production deploy, poad backs up its database, and keeps the last three backups. In **Delivery › Git**, **Restore** on a deploy puts the database back as it was just before it, then the code of the previous deploy.

- First of all, the current state is backed up: you can go back.
- Everything written since is lost (rows, accounts, settings stored in the database), and the migrations of this deploy and the following ones are undone.
- Storage files are not in the backup.
- For production, type the project name to confirm: the MCP assistant cannot do it for you.

Locally, `poad migrate` backs up the database before applying migrations (`--no-backup` to skip it), and `poad restore --before-migrate` puts it back.

```bash
poad restore --before-deploy latest --confirm biblio   # or the deploy id; biblio = the project name
poad migrate                      # locally: backs up the database, then applies
poad migrate --no-backup          # without a backup
poad restore --before-migrate     # the database from before the last poad migrate
poad logs backup                  # backups and restores
```

### After a restore

Restoring the database undoes the migrations applied since the backup, but their files stay in the code. poad no longer replays them: `poad migrate` and the deploy refuse them (`migration_restored_pending`) as long as they are there. Right after the restore, the console, `poad restore` and the MCP tool `git_restore_undo` offer to remove them in a separate commit. “Undo the merge” reverts the commit that brought them: everything it brought goes, not just the migrations. “Delete the files” removes only the migrations. To replay them anyway: `poad migrate --replay-restored` locally, `poad deploy --replay-restored` on poad.io. Every step is in `poad logs`.

- The types in `poad/types`, regenerated from the restored database, are committed apart (“Types régénérés après restauration…”); `--no-types-commit` leaves them uncommitted.
- Locally, `poad upgrade` backs up the database before each engine upgrade, as soon as there is anything to lose (accounts, variables, connections, files, tables, rows…). `poad restore --before-upgrade` puts it back. Three backups of each kind are kept.

```bash
poad restore --before-migrate                   # offers to remove the undone migrations
poad restore --before-migrate --undo remove     # Delete the files, in a separate commit
poad restore --before-migrate --undo revert     # Undo the merge: reverts the commit that brought them
poad restore --before-migrate --no-types-commit # without committing the regenerated types
poad migrate --replay-restored                  # replay them anyway, locally
poad deploy --replay-restored                   # replay them anyway, on poad.io
poad restore --before-upgrade                   # the database from before the last engine upgrade
```

## Environment updates

`main` is the trunk: branches are merged into it. Each environment follows a branch (production always follows `main` and never changes branch) and has an **Updates** setting, in **Delivery › Environments**:

- **Automatic**: it updates as soon as its branch moves (push or merge), if the production checks pass. This is the default for work environments (Staging, Demo…).
- **On demand**: a push or a merge stores the code, but the environment keeps its version. Its card shows “N pending changes” (for instance “main moved ahead by 2 merges: carte-gares, fix-legende”). This is the default for production.
- **Update** opens a dialog: what changes, object by object, the production checks (a “Blocks” item prevents it) and the approval of the environment, then **Update** or **Schedule** (date and time). Approval and scheduling, described below, apply to this gesture.
- **Served versions**: each version the environment served, with **Go back to this version**. Only the code goes back: no migration is undone.
- In **Git › Merge**, under the target, one line per environment: “Staging (automatic) updates”, “Production (on demand) does not change: N changes will wait for it”.
- Assistants (MCP) set the mode with `env_update_mode`, read what waits with `env_updates` and update with `env_update` (`at` to schedule, `sha` to go back to a version).

```bash
git push poad main          # production on demand: the commit is stored, “2 pending changes”
poad deploy --again         # update the environment to the latest commit of its branch, without a push
poad deploy --again --at 2026-12-15T22:00:00+01:00   # schedule the update
```

## Merging: schema conflicts

When two branches change the same column (default, type, required, drop, rename, or adding the same name), the merge (**Git › Merge**) stops on a conflict, shown like a page conflict. You choose:

| Choice | What happens |
| --- | --- |
| Your version | Your migration runs after, your value wins. |
| Target version | Your migration is set aside, and poad tells you what else it did. |
| Both | Your migration goes in, then the target’s statement is replayed. |

```bash
poad merge --keep <id>=mine     # your version; theirs = the target, both = both; one --keep per conflict
poad merge feature/albums --local               # merge in your folder’s repository, on your machine
poad merge feature/albums --local --outside     # files changed outside the console first go to “Avant la fusion”
```

- Two opposite `--keep` for the same conflict are refused before any call (`merge_choice_conflict`): nothing changes, keep one.
- `poad merge --local` merges in your folder’s repository, with the local engine, like **Git › Merge** in the local console; it is the default when the folder is not linked to a poad.io project. Your files are not touched and nothing is pushed. With `--outside`, files changed outside the console first go to an “Avant la fusion” commit.
- A merge into a protected branch requires the [Integrator](https://docs.poad.io/0.93/en/equipe/) role, including from the API or the MCP.
- The MCP acts with the rights of the person who created its token.
- Buckets and `poad/types` are committed with the change that alters them, and a `git checkout` is no longer blocked by a file rewritten by the engine.

## Pausing environments

An environment that gets no request goes to sleep: its engine stops, its data is kept, and it costs no compute. Every card of **Delivery › Environments**, production included, has a **Pause** setting: the delay without requests before it goes to sleep.

- Values: **Always on**, **10 min**, **30 min**, **1 h**, **12 h**, **7 days**. Defaults: 7 days for production, 30 min for work environments.
- **Automatic wake-up**: the first request wakes the environment up, production included. A browser sees a waiting page that reloads by itself as soon as everything answers (usually under a minute). An API client gets `503` with the header `Retry-After: 10` and the code `project_waking`: it retries after that delay.
- Gestures on each card: **Pause** and **Resume** (production included: your API and apps answer again after waking up), **Update**, **Delete** (never production). A paused environment shows **Resume** and, next to it, **Delete**, with its name to type to confirm.
- Start plan: going to sleep is mandatory there, **Always on** is not offered (the tooltip of the option says why). A work environment that used up the hours of your organization for the month stays asleep until next month: the first request does not wake it.
- Assistants (MCP): `env_pause`, `env_resume` and `env_autopause` (the delay: `never`, `10m`, `30m`, `1h`, `12h`, `7d`). CLI: `poad env pause [<env>]` and `poad env resume [<env>]` (no name: production).
- Every sleep (idle, manual or cap), every wake-up (with its duration) and every change of the setting has its line in the logs: `poad logs branching`.

```bash
poad env pause demo        # pause Demo: the first request wakes it up
poad env resume demo       # wake it up now
poad env pause             # production (asks first)
```

## Approval and scheduling

A push on a linked branch updates the environments that follow it automatically; an on-demand update goes through the same rules. With the **Approval** setting of an environment (engine 0.93.21+), the push **keeps the commit without deploying it**: it is **Pending**, and an authorized person deploys it or schedules it, for instance for a release window. Until organizations and roles exist, the owner of the project approves.

- Setting: **Delivery › Git**, the **Approval** switch of the environment, or `poad env approval prod on` (`off` to deploy on every push again; without an argument, the setting of each environment).
- On the commit, in **Delivery › Git** and in the graph: a **Pending** or **Scheduled** badge (the date in its tooltip), and three actions: **Deploy** (now, all or nothing like a push), **Schedule** (date and time), **Cancel** (the commit stays in the repository, the environment keeps what it serves).
- poad.io keeps the schedule: it runs at the set time even if nobody is connected, and survives a restart. One deploy at a time per environment; a new schedule of an environment replaces the previous one.
- A new push put on hold replaces the previous unscheduled wait of the same environment (it is cancelled, reason `superseded`).
- Always: a backup before the migrations of production, a status on the commit, going back to the previous deploy.

```bash
poad env approval main on                         # production waits for an approval
git push poad main                                # stored, "Pending"
poad deploy --queue                               # what waits
poad deploy --approve 3f2a9c1                     # deploy now
poad deploy --approve 3f2a9c1 --at 2026-12-12T22:00:00+01:00   # schedule
poad deploy --cancel 3f2a9c1                      # cancel
```

Assistants do the same with `git_deploy_queue`, `git_deploy_approve` (`at` to schedule, `upgrade` for a newer engine), `git_deploy_cancel` and `git_approval` (read or change the setting).

## Production checks

Before a project goes to production, poad checks it no longer uses anything it lends you for development (e-mail test inbox, Mailpit, development OAuth keys), and reads the code again (RLS of served tables, API surface, pending migrations). These checks have no screen of their own: they show where you decide to go live. Each item is “Blocks” or “To check”, with its explanation and a “Fix” button that opens the right screen.

### Where they show

- **Git › Merge** into production: under “Before sending”, the list of blocking items and items to check.
- **Pending deploy** (Git › History, “Pending” card): the items right above **Deploy** and **Schedule**. A “Blocks” item disables these buttons and says why, with the link to fix it.
- **Environments › Update** production: the same items; “Blocks” prevents **Update** and **Schedule**.
- **Everywhere else** (MCP `git_deploy_approve` and `git_env_update`, `poad deploy --approve`, with or without `--at`): approving, scheduling or updating production is refused while an item blocks, with the same items.
- Terminal: `poad deploy` and `poad push` to production read them on the commit before sending anything; a “Blocks” item refuses, nothing is pushed (`--dry-run` only shows them; `--json`: `release_checks`).
- Assistants: the MCP tool `release_checks` (`enforced`, `enforcement`, `strict` on each item).
- API: `GET /meta/v1/release-checks?lang=en` (`service_role` key); `POST` with `{ files }`: evaluated on the content of a commit.

Production items are read from the production console: from another environment’s console, its own settings would say nothing about production. The deploy runs them again anyway.

### Blocks or To check

- **Production only** (free plans): nothing ever blocks the deployment. Items stay visible as “To check”, in the console and in the deployment report.
- **At least one other environment** (staging, preview…): a “Blocks” item refuses the production deployment. You have a place to fix things first.
- To turn blocking off for a project, even with other environments: `[release_checks] block = false` in `poad/config.toml` (versioned with the project). Items stay “To check”.

```toml
# poad/config.toml
[release_checks]
block = false
```

### What is checked

| Item | Counts when… | Fix |
| --- | --- | --- |
| E-mail sender | the project really sends e-mails with no SMTP server of its own, or with a test server (Mailpit…). | Emails › Sending. |
| Development OAuth keys | a used OAuth connection (source, flow, function, setting, tokens) has the development keys provided by poad. | Create your app at the provider and fill in its keys in the connection. |
| OAuth authorization | never blocking: “To check” when the authorization of a used connection is dead or expires soon. | Authorize the connection again. |
| RLS of served tables | never blocking: a table served by the API without RLS. | RLS policies, or remove the table from the API. |
| Migrations | never blocking: structure changes not yet saved as a migration. | Migrations › To save. |
| API surface | never blocking: what the API serves changed since its snapshot. | Tests › API surface. |

### “The project sends e-mails”: only with proof

poad never says so because of one of its own defaults. It needs one of these:

- authentication already produced an e-mail (confirmation, invitation, password reset, address change);
- you chose to require address confirmation (sign-up open), or the e-mail code before a password change;
- a flow has an “email” step, or a function calls `poad.mail.send`.

With a `send_email` hook, you send them yourself: nothing is held against authentication.

### At deployment

The production deployment on poad.io reads this list right before writing anything. With another environment and a “Blocks” item, it stops with each item’s message and a link to its fix. Otherwise it goes through and lists the “To check” items. Branch environments are not concerned.

A block cannot be forced from the project: only a poad.io administrator can lift it, for the next production deploy (valid for 1 hour). It is logged, and the next push goes through.

```bash
poad logs meta event=release_blocked   # refused (another environment)
poad logs meta event=release_warned    # accepted, items to check
poad logs meta event=release_previewed  # read by poad deploy / poad push before sending
```

Old links to the “Before going to production” screen lead here, and its console address leads to the deploys (Delivery › Git).

## Engine version and git

The `engine = "x.y.z"` line at the top of `poad/config.toml` travels with the code. It is the only line of that file poad.io reads when deploying: the rest of `config.toml` is not deployed as is.

- **poad.io → local, automatic.** An engine update made on poad.io (console, Settings) writes an `engine x.y.z` commit on the branch of the environment, in your name. After `git pull poad main`, `poad start` follows it: a backup first, and a question for a new minor version.
- **Local → poad.io, never silently.** A push whose engine is newer than the one of the environment is kept but **not deployed**: **Pending: engine**. The terminal says it (`poad.io is on 0.93.18, this commit needs 0.93.21: not deployed.`) with the commands. Actions: **Update** (a backup, the engine update, then the deploy; nothing is deployed if the update fails), **Schedule**, **Cancel**.
- `poad deploy` sees it **before** pushing and asks: "Update, then deploy · Schedule · Cancel" (`--upgrade-engine` or `--at <date>` without the question).
- A push that **lowers** the `engine` line below the one of the environment is refused, with what to do: get the `engine x.y.z` commit of poad.io (`git pull poad main`). A line that is only behind and that the push does not change (a project from before that commit) is deployed with a warning (`engine_line_behind`): `git pull poad`, or `engine = "x.y.z"`, to align them. None of these checks apply while the engine of the environment is older than 0.93.21.

```bash
git push -o poad.engine=upgrade poad main                          # update the engine, then deploy
git push -o poad.engine=schedule=2026-12-12T22:00:00+01:00 poad main   # both, scheduled
poad deploy --approve 3f2a9c1 --upgrade             # from the wait: update, then deploy
```

> An engine version is never offered before it is published on poad.io: a commit that needs a version poad.io does not offer yet stays pending, with that message.

## Deploy tokens

- Created in **Delivery › Git** or with `poad deploy-token create <name>`, for a CI or a tool: shown once, revocable at any time (`poad deploy-token ls`, `revoke`).
- **Can push** off: clone and fetch only.
- **Branches**: limit pushes to some branches (`dev`, `feature/*`).
- Put the token in a CI secret, never in a file of the repository.

## Link GitHub, GitLab or Bitbucket

In **Delivery › Git**, the **Project code** card links the hosted project to a GitHub, GitLab or Bitbucket repository. The forge is the source of truth: you push to it, every push there deploys, and the poad.io repository becomes a read-only mirror. poad.io shows the deployment status on the commit. **Disconnect** brings the history back into the poad.io repository; the forge repository stays as it is. Linking and detaching: project Admin, from the production console.

- **Connect GitHub**: install the poad app on your account or organization, then pick a repository. **Add a repository** opens GitHub to grant more; the list updates when you come back.
- **Connect GitLab** (gitlab.com, open to everyone): you authorize poad on GitLab, then pick a repository where you are Maintainer. **New repository** creates one, private, in one of your namespaces (your account or a group).
- **Connect Bitbucket** (bitbucket.org, open to everyone): you authorize poad on Bitbucket, then pick a repository you are admin of (needed for the webhook). **New repository** creates one, private, in one of your workspaces; Bitbucket puts it in the workspace default project. Bitbucket Data Center (self-hosted) is not offered.
- The whole project history goes to the chosen repository, which must be empty or have the same history. poad.io sets the webhook on the repository itself: a push, a branch created or deleted are followed.

### Self-hosted GitLab (Team)

A **Team** organization can link its projects to its own GitLab, on top of gitlab.com. Elsewhere, it is refused. The organization Owner or an Admin declares it once, on poad.io: organization page, **GitLab** button.

1. On your GitLab: **Admin › Applications** (or the group applications), a **Confidential** application, redirect URI `https://api.poad.io/forge/v1/gitlab/callback`, scope `api` only.
2. On poad.io: the instance address (`https://gitlab.example.com`), the Application ID and the secret. The secret is stored encrypted and never shown again; leave the field empty to keep the current one.
3. **Test**: poad.io checks that the address answers like a GitLab and that the ID and secret are accepted.
4. Webhooks: nothing to create, poad.io sets them on every linked repository, to `https://api.poad.io/forge/v1/gitlab/webhook`. Your GitLab must be able to reach this address (allow it if outgoing requests are filtered).

In the console, **Connect GitLab** then offers gitlab.com or your instance.

### Reconnect

If access to GitLab or Bitbucket is withdrawn (authorization revoked, person gone, application deleted), the link turns to **Error** with the reason. **Reconnect** has you authorize poad again and the link resumes; otherwise, **Disconnect**. The link token renews by itself as long as access holds.

### Limits

- poad.io must reach your GitLab over HTTPS, at a public address. A private address, the loopback or an internal service is refused (“address refused”), when declaring it and on every call.
- One instance per organization. Changing its address or removing it first requires disconnecting the projects linked to it.
- Moving a project linked to the instance to another organization: disconnect it first. A gitlab.com link follows the project.
- An organization leaving the Team plan keeps its existing links, still synced; linking a new one, or reconnecting, is refused.
- Bitbucket: detaching removes the webhook; Bitbucket does not let poad revoke its access, remove it yourself if you wish (Bitbucket settings › App authorizations).

## Linked machines and “pushed by”

Each `poad link` (and `poad cloud create` when it links the folder) records the machine on poad.io: the `poad login` account, the machine name, its system, the CLI version and the date. A machine shows up once: linking it again updates it, `poad unlink` marks it unlinked. No folder path, no other personal data.

- **Settings › Linked machines** (console of the hosted project): who, which machine, since when, its last push. A machine linked before this tracking shows as **unknown** at its first push, then records itself.
- **Revoke** cuts this machine off from this project: no `git push`, no `poad push`, and its open git sessions are closed. The account keeps its other machines and its other projects. **Reauthorize** gives it back.
- Each push keeps the authenticated account that pushed, separate from the declared commit authors: **Changes** and **Delivery › Git** show “Pushed by Anne (portable-anne) · 3 commits by Anne, Paul”. For a repository linked to a forge, it is the forge account announced by its webhook, marked as such (“octocat on GitHub”).
- Assistants read the machines with `project_list_devices`; revoking stays in the console, like creating an MCP token.

## What a push refuses

- A file over 50 MB: the whole push is refused, with the file path. Big files belong in [Storage](https://docs.poad.io/0.93/en/stockage/).
- Deleting the `main` branch (production).
- A branch the token does not allow.
- Anything else than branches and tags.
- A deploy refused or failed on a linked branch: the whole push is refused, the environment does not move.
- Several linked branches in the same push (one at a time), or deleting a linked branch.

## The first commit

The repository of a project always has a first commit on `main`, written by poad.io (marked `Poad-Via: poad.io`, in your name) or by your first push. It describes what already runs: nothing is deployed.

- **Project created on poad.io** (console, or `poad cloud create` outside a poad folder): the **Projet créé** commit arrives right away, with the starting `poad/` folder. `git clone` then `poad start` give a clean folder.
- **`poad cloud create` from your poad folder**: poad.io writes nothing; the repository waits for your first `poad deploy` (or `git push poad main`), and your git history becomes the history of the project.
- **Project created in the console, then linked to a folder that already has its history**: `poad link` accepts it as long as the repository only has **Projet créé**; your first `poad deploy` replaces that single commit with your history. As soon as another commit exists, start again from a copy (`poad cloud clone`).
- **Older project, empty repository**: at its next engine update, poad.io writes **État déployé au …** with the content in service, then the `engine x.y.z` commit. You can also do it right away: **Create the first commit from the deployed content** in **Delivery › Git**, or push your `poad/` folder.

Never in this commit: `secrets.toml`, `local.toml`, `.env`, `data/`, `backups/`, files that are too large. A `poad/.gitignore` is added when missing.

## What you save in the console becomes a commit

On a hosted project, every change saved in the console, by the assistant or by an MCP agent (a page, a flow, a function, a migration, a source, a connection, a setting…) becomes a commit on the branch of the environment. The author is the person, or `agent MCP <token name>`; the message is written for you (“Page Loans: pageSize 20 → 50”, “Flow reminder: step added”, “Migration 20261211_index_titles”) and the commit carries `Poad-Via: console`, `mcp` or `assistant`. The console shows “Saved · `a1b2c3d`”; an MCP agent gets `git_commit` in the tool result.

To keep the history light, close changes by the same person on the same object make one commit: it grows while you keep going (at most 30 s of quiet between two changes, 2 min in all), never one commit per keystroke, and no commit when nothing changed. As soon as someone fetches the repository (`git fetch`), the next change starts a new commit.

These commits describe what already runs: they never redeploy. **Delivery › Git** marks the environment “deployed (console)” on that commit. If a developer pushed meanwhile a change to the same file that is not deployed yet (waiting for approval, for instance), your change overwrites nothing: it is kept aside on a `console/<you>-<date>` branch and the console tells you. A change to another file goes on top of the push as usual.

A waiting push (approval, schedule) leaves with the gestures saved while it waited: on approval, poad deploys your commit plus those gestures, never your commit alone, which would remove them. If a newer push is already there without approval, only your commit and the gestures leave. If a gesture touches a file your commit changes differently (a newer push deployed before it, for example), nothing is deployed: the deploy stays “pending: conflict” and you are told which files; push a commit that brings both together (`git pull`, then `git push`) or cancel.

Locally (`poad start`), nothing is committed for you: the `poad/` folder is yours, in your own git repository; the console writes the files and you commit when you want. Hosted branch environments (other than production) do not commit their changes yet: that comes with the relay through poad.io.

## Migrations: one rule

One single rule, on your machine as on poad.io.

- All pending migrations run in **a single transaction**: all or nothing.
- Statements that cannot run in a transaction (`CREATE INDEX CONCURRENTLY`…) run afterwards, on their own, and are named.
- A migration never manages its transaction: `BEGIN`, `COMMIT`, `ROLLBACK`, `END`, `START TRANSACTION` or `SAVEPOINT` at statement level are refused before anything is applied (`migration_transaction_control`, with the file and the line). Inside a `$$` body or a string, it is allowed.
- A file changed after it was applied is refused (`migration_changed`): write a new migration, or fix the journal on purpose with `poad migration accept <version>` (`--local` on your machine).
- A migration older than the last applied one goes through, with a warning (`migrations_late`).
- After a failure, poad reads the journal again and says exactly what is applied.
- A migration renumbered during a merge keeps its origin on its first line (`-- poad:renumbered-from <version>`): already applied under its old number, it is not replayed, and the journal takes the new one.

```sql
-- poad:renumbered-from 20261218_ajout_isbn
alter table livres add column isbn text;
```

### Migration journal

Each environment keeps the journal of applied migrations, with the fingerprint of each file. **Database › Migrations** and the assistant (MCP) tell whether an applied migration was modified since, or whether an older migration arrived late (through a merge). On deploy, an applied then modified migration is refused; a late migration is applied with a warning.

## Logs

```bash
poad logs git                         # the whole repository
poad logs git event=git_push          # accepted pushes
poad logs git event=git_push machine=portable-anne  # pushes from one machine (pushed_by, machine, authors)
poad logs git event=machine_sessions_revoked     # sessions closed by a revocation
poad logs git event=git_push_refused  # refusals, with the reason
poad logs git event=deploy_succeeded  # deploys (deploy_failed, deploy_refused, rollback_succeeded…)
poad logs git event=deploy_queued     # pending (approval, engine), with the reason
poad logs git event=git_deploy_conflict   # waiting push kept: conflict with console gestures
poad logs git event=deploy_approved   # approved (deploy_scheduled, deploy_cancelled)
poad logs git event=engine_upgrade_requested  # engine updates asked before a deploy
poad logs git event=engine_commit_written     # "engine x.y.z" commits written by poad.io
poad logs git event=git_console_commit  # commits of console and MCP changes (author, objects, via)
poad logs git event=git_console_conflict  # changes kept aside after a push
poad logs deploy                      # the details of a deploy (migrations, code)
poad logs git branch=dev              # one branch
```

Each line carries the branch, the commit, the environment, who pushed and the deploy id; never the token.

Assistants read the repository with `git_repository` and `git_history` (status of each commit), follow deploys with `git_deploys` and go back to the previous deploy with `git_rollback`; they approve, schedule or cancel a pending deploy with `git_deploy_approve` and `git_deploy_cancel` (see [Assistants](https://docs.poad.io/0.93/en/assistants/)).
