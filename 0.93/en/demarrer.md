# Getting started

> poad is your application’s backend: a Postgres database, user accounts, files, functions and automations, in a single container you run on your machine, or hosted on poad.io.

*Your application only knows one address and one key. Everything else sits behind them.*

- Your application — browser, mobile, server
- client-js — createClient(url, key)
- Gateway — a single address
- Services — auth, data, files, functions, flows
- Postgres — your tables, your rules

## Install first

Once per machine. You need **Docker**, started (Docker Desktop on Mac and Windows, Docker Engine is enough on Linux), **Node.js** 20 or later and **git**. Then the CLI, from npm:

```bash
npm i -g poad
poad doctor        # is this machine ready?
```

`poad doctor` checks everything, one line per point (Docker installed and started, disk room, memory, git, network) and says what to do for each problem. Mac and Linux first; Windows in beta, with Docker Desktop and WSL2.

## A project in three commands

A poad project is a folder. It contains a `poad/` subfolder with everything that describes your backend: the database structure, the functions, the flows. This folder goes into git along with your application.

**1. Create the project**  
In your application’s folder. The command asks no question: it creates `poad/`, stores the configuration in it, prepares git, and answers in one line. When it creates the git repository, it also makes the first commit, “Projet poad créé”, with only the files it wrote (never `secrets.toml`, `local.toml` or `data/`). Your git identity must be set for that (`git config --global user.name` and `user.email`); otherwise nothing is committed and one line says what to do. Inside an existing repository, nothing is committed: the first commit stays yours. `--no-commit` creates the repository without a commit.

```bash
poad init
# ✔ poad/ created (git ready, first commit 1a2b3c4) · next: poad start
```

> **Default settings**
> Emails caught by Mailpit, migrations applied at start, Keycloak off: it starts by itself as soon as you enable the local Keycloak provider (see [Authentication](https://docs.poad.io/0.93/en/authentification/)). `poad setup` changes all of this later; `poad init --interactive` asks right away, `poad init --with keycloak` (or `kc=on mail=smtp smtp.host=…`) sets it without a question, for a script.

**2. Start it**  
The engine container starts, the migrations are applied, then the project status is shown: its address, its keys, its services. At the first start, the engine writes the starting declarations of the project (`auth/`, `storage/`, `types/`): they join the first commit, and `git status` stays clean.

```bash
poad start
```

**3. Open the console**  
The project’s admin console opens in the browser, with no password, on this machine only.

```bash
poad console
```

First time? [My first application](https://docs.poad.io/0.93/en/ma-premiere-application/) takes you in ten minutes from an empty table to a live application.

> **Finding the address and keys again**
> **Home** in the console shows them, each with a **Copy** button. In a terminal: `poad info`.

### The console menu

On the left, **Home** then nine groups: **Applications**, **Database**, **Users**, **API**, **Storage**, **Data**, **Automation**, **Delivery**, **Settings**. Each group folds, and the open screen opens its own. Rarely used screens sit behind **More (n)**, at the end of the group.

- **Filter** finds a screen ignoring accents, and by its former names (“Connections” finds External services). **Enter** opens the first result, **Esc** clears the filter.
- **API** gathers everything about APIs: the API published to third parties (**Routes**, **Consumers**, **Usage**, **Access**), **GraphQL** (moved from Database), the **External APIs** the project calls (moved from Automation) and the **MCP** server (moved from Settings). **Storage** gathers **Files** (the buckets, moved from Data) and **Location** (where file contents are kept: the engine’s disk, S3…, moved from Settings).
- **All**, **Favorites**, **Recent** tabs. The star of an entry pins it: a screen (Tables, SQL editor) in all your projects, an object (a table, an application) in this project only. **Recent** keeps the last 10 screens of this project.
- New names: **External services** (formerly Connections), an application’s **Sign-in screen**, an application’s **Overview** (formerly Home), **Users › Accounts** (formerly Authentication › Users), **Users › Security** (formerly Authentication › Settings), **API › Access** (formerly API settings), **API › Routes** (formerly Published API), **Storage › Location** (formerly Storage settings). Screen addresses do not change.

## Or on poad.io, nothing to install

poad.io hosts the same project: nothing to install, the console opens in the browser. Accounts open through a waiting list: once your address is confirmed, an administrator activates the account.

1. **Create the project**  
On poad.io, **My space › Your projects › New project**: a name, a region, then **Create project**. It is ready in less than a minute, at its own `<id>.poad.dev` address.
2. **Open the console**  
**Open console** on the project: the console opens with your account, no key to type.
3. **Find the address and keys**  
**Home** in the console gives the API address, the `anon` key, the engine version and the state of each service.

The project has its own git repository. To work on it on your machine, clone it then start it; a poad folder you already have is linked with `poad link`. Details: [Git repository](https://docs.poad.io/0.93/en/depot-git/).

```bash
npm i -g poad && poad login        # once per machine
git clone https://<identifiant>.poad.dev/git/<identifiant>.git mon-projet
cd mon-projet
poad start
```

> **Running projects**
> Your plan sets a number of running projects. A paused project does not count and keeps its data; a project with no request for 7 days is paused automatically.

## What the poad/ folder contains

| Folder or file | What it contains |
| --- | --- |
| `config.toml` | The project settings: engine version, ports. |
| `secrets.toml` | The project keys. This file does not go into git. |
| `migrations/` | The database structure, one SQL file per change. |
| `queries/` | Named SQL queries, called by `poad.query()`. |
| `functions/` | The project functions, one per folder. |
| `flows/` | The flows, one JSON file per flow. |
| `fronts/` | The applications designed in the console, one folder per application ([Applications as files](https://docs.poad.io/0.93/en/applications-en-fichiers/)). |
| `variables/`, `connections/` and `credentials/` | The variables, the connections (and their project-specific types) and the list of credentials, without any secret. |
| `types/` | The TypeScript types generated from the database. |
| `reference/` | The content of the reference tables, one file per table. |
| `auth/` | The authentication settings, its providers and its email templates, without any secret. |
| `storage/` | The list of buckets. |
| `keycloak.json` | The test accounts of the local Keycloak. |

The console and the CLI write to these folders. You can also edit the files by hand: the engine reads them again.

## Picking up a project from git

On a machine where nothing is installed, you need Docker and the CLI. Then a single command is enough, in the application’s folder.

```bash
git clone <adresse du dépôt> && cd <dossier>
bun start
```

`bun start` installs the dependencies if they are missing, then starts the poad project if it is not running. On the first start, `poad start` creates this machine’s keys and a fresh database, applies the migrations, fills the reference tables, then runs `poad/seed.sql`. The authentication settings and the buckets come back with the repository.

| What does not come back | Why, and what to do |
| --- | --- |
| Data and accounts | They live in `poad/data/`, specific to each machine. The seed and the reference tables fill the fresh database. |
| Secrets | Project keys, secrets of connections and of login providers, values of secret variables: enter them again. The console flags the missing ones. |
| Ports | A port in `poad/config.toml` already taken on this machine is replaced by a free port, and the file is updated. |

## Connecting your application

A single library, `@poadio/client-js`, gives access to all the services. It takes the project address and its `anon` key, which is public: copy them from **Home** in the console (**Copy** button). A project hosted on poad.io answers at `https://<identifier>.poad.dev`.

```typescript
import { createClient } from '@poadio/client-js';

// Address and anon key: Home in the console, Copy button
const poad = createClient('https://<identifier>.poad.dev', ANON_KEY);   // locally: http://localhost:8000

await poad.auth.signInWithPassword({ email, password });
const { data: notes, error } = await poad.from('notes').find({ limit: 20 });
```

Every call returns `{ data, error }`. A service or network error never throws an exception: you check `error`.

> **Starting from a ready-made application**
> `poad client init` creates an Angular application already connected to the project, with sign-in.

## Two keys, two uses

| Key | Where it goes | What it allows |
| --- | --- | --- |
| `anon` | In the application, visible to everyone | What your security policies allow, nothing more. |
| `service_role` | Server side only | Everything. It bypasses the security policies. |

> **The service_role key never leaves the server**
> Do not put it in an application, in a git repository or in a project variable. A project function that needs it requests it in its `function.json`.

## Updating the engine

`poad upgrade` moves the project to the latest engine version, after backing up the `poad/` folder. The database changes brought by the new version are applied at startup.

```bash
poad upgrade              # latest version
poad upgrade --list       # available versions
poad upgrade --rollback   # go back to the previous version
```

## In the console

- Home
- Database › Tables
