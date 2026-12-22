# poad push and poad pull

> Code through git, data never: references always, the data set on demand.

A poad project **is** a git repository. `poad push` and `poad pull` move the **code** through git, and only through git; **data** never goes to git: reference tables always come along, the data set only when you ask for it.

## What goes

| Part | How | When |
| --- | --- | --- |
| Code (`poad/`) | git: `poad deploy` (push), `git pull --ff-only` (pull) | always |
| Reference tables | the reference store | always |
| Data set | one transaction through the direct database access | `--dataset default` |
| Secrets | vault to vault (connections and secret variables), never git | `--with-secrets` |

## poad push

```bash
poad push -m "Loans table"         # commit poad/, git push, wait for the deploy, references
poad push --dataset default         # also the default data set
poad push --dry-run                 # the plan: commits, migrations, tables; nothing changes
poad push --env staging --json      # another environment, stable output for a script
```

- The code goes through `poad deploy`: git push of the current commit to the `poad` remote (set by `poad link`, credentials of `poad login`), on the branch of the environment. The environment deploys all or nothing and `poad push` waits for the result.
- Refused before anything is sent: a folder that is not a git repository (`git init`), without a `poad` remote (`poad link`), or with uncommitted changes in `poad/`: commit first, or `poad push -m "message"` commits them for you.
- Project linked to GitHub, GitLab or Bitbucket: the forge holds the code, the poad.io repository is only its mirror and refuses a push, saying where to push. Point the `poad` remote at the forge: `poad push` pushes there, then waits for poad.io to deploy that commit.
- Production: strong confirmation (type the project id; outside a terminal `--yes --confirm <id>`), backup of its database before the data set is written.

## poad pull

```bash
poad pull                   # git fetch + fast-forward of the environment branch, references
poad pull --dataset default  # also the data (local backup first)
```

What the poad.io console, the assistant or an MCP agent changed arrives as commits (each gesture is one). Uncommitted changes: commit or `git stash` first. A branch that moved on both sides does not move forward: `git pull --rebase poad <branch>` or a merge, then `poad push`. Migrations that arrive are applied to the local engine when it runs.

## The data set

Without a named set, the **default data set** is made of the tables of the project that are not references. The preview gives, table by table, rows added, replaced, deleted and identical (by fingerprints, never a value); the copy is one transaction, nothing changes on an error. `--tables a,b` keeps a few of them. Named sets (`poad dataset`) come next.

> Retired: `poad push` / `poad pull` no longer copy accounts nor storage files, and no full copy of the base any more. `--only base|auth|s3` says what to do instead: `--dataset default`, `poad auth import`, `poad storage sync --env <name>`.

## Logs

```bash
poad logs cli event=project_push
poad logs cli event=project_pull
poad logs git event=git_push
```

One line per part and per table (rows, bytes, duration, outcome), here and in the logs of the environment; never a value, never a secret. See also [Git repository](https://docs.poad.io/0.93/en/depot-git/). Secret variables follow `--with-secrets` since CLI 2.81.93, to an engine that knows them (0.93.160 or later); the fingerprint compares digests, never a value.
