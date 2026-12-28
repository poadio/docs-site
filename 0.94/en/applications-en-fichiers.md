# Applications as files

> Each application is a folder of poad/fronts, versioned by git: the console writes it, git checkout changes it, poad deploy and poad pull carry it.

Every application designed in the console is also a folder of the project, `poad/fronts/<folder>/`. That folder is the reference: it goes to git with the rest of `poad/`, is read in a code review, follows branches, and poad.io receives it through `poad deploy`. The console, the API and the MCP change the application as before; the local engine writes the folder on every save.

## The folder of an application

```text
poad/fronts/boutique/
├── front.json
├── app.json
├── pages/accueil.json
├── pages/contact.json
├── pages/contact/btnEnvoyer_click.ts
└── published/
```

| File | What it holds |
| --- | --- |
| `front.json` | id, access, published version |
| `app.json` | the draft: settings and list of pages |
| `pages/<page>.json` | a whole page |
| `pages/<page>/<function>.ts` | the code of an event function |
| `published/` | the published version, when it differs from the draft |

The folder name comes from the application name at its first write and never changes afterwards, even when the application is renamed. You can rename it yourself: the application is recognised by the id written in `front.json`, not by the folder name.

- JSON files have sorted keys and are indented: the same content always gives the same file, and a diff only shows what really changed.
- The code of event functions is a real TypeScript file, `pages/<page>/<function>.ts`, readable and commentable in a review.
- When the published version is exactly the draft, `front.json` says `"same_as_draft": true` and there is no `published/` folder.
- No update date, no port, no token or hash of the preview link: nothing volatile or secret in these files.

## Locally: the folder and the database stay in agreement

| What happens | What the engine does |
| --- | --- |
| You save in the console, through the API or the MCP | The folder is rewritten at once. `git diff` shows the change. |
| `git pull`, `git checkout` of a branch, an edit by hand | The engine sees the folder change (within seconds) and updates the application. |
| The folder disappears (a branch without this application) | The application is removed from the local project; it comes back with the folder. |
| A new folder arrives | The application is created, with its published version. |
| First start of a project that already had applications | They are written once to `poad/fronts/`. Only the commit is left to do. |

```bash
git add poad/fronts && git commit -m "Shop: contact page"
```

## Locally: each application’s port

Locally, each application answers on its own port, kept in `poad/local.toml` (outside git). `poad start` also keeps a reserve of free ports, for the applications you create in the console.

- An application created while the reserve was empty gets its port at the next start: `poad start` grows the reserve by one port per waiting application, then gives it one. It answers right away.
- Never a port already held by another application, nor a port in use on your machine.
- While an application waits, `poad info` says so on its line (“no port yet”): restart the project, `poad stop` then `poad start`.
- Each step goes to the log sink: `front_port_assigned`, `front_spare_reserved`, `front_port_pending`, `front_port_claim_failed`. This needs CLI 2.81.92 or later.

```bash
poad logs cli event=front_port_assigned
```

## When the folder and the draft both changed

Rare, but possible: you change the application in the console while a `git pull` changes its folder. The rule:

- **The folder is more recent** than the last save of the draft: the folder wins. The replaced draft is kept; the application Overview offers “Restore it”.
- **Otherwise**, nothing is overwritten, neither in the database nor in the folder. The application Overview shows a banner: “Keep the folder” or “Keep the draft”. The MCP sees `file.state: "conflict"`.

> Nothing is ever overwritten silently: every choice of the engine leaves a log line, and an editor open in the console that saves on a draft that already changed is refused (it reads again, then reapplies).

## On poad.io: poad deploy, poad push, poad pull

A hosted project keeps its applications in its database. The files go there and come back through the CLI, by the direct access to the database of the environment; the local engine must be running (`poad start`).

| Command | What it does with applications |
| --- | --- |
| `poad deploy` | Writes each application of `poad/fronts/` to the target environment: draft, access, published version. The draft replaced there is kept. An application that only exists on poad.io is never removed. |
| `poad push` | Goes through `poad deploy`: same thing. An application changed alone is enough to deploy again. |
| `poad pull` | Goes through git (`git pull --ff-only`): on poad.io each console gesture is a commit, applications changed there come with it. Nothing uncommitted is overwritten: `poad pull` refuses first. |

```bash
poad deploy --env staging     # applications leave with the code
poad pull --env staging       # and come back as files
```

An application published for the first time on poad.io gets its address when you publish it from the hosted console.

## Publish: open or private

Publishing means opening: the **first** publication of an application makes it **Open** (anyone can open its address), unless you tick **Keep private** in the Publish window, or its visibility is already set to Private (**Visibility**, `settings.access`, or `access` in `front.json`): the box is then already ticked. **Private**: only people with the preview link see it. An application already published keeps its visibility at each new publication, unless you ask explicitly (`access: "public"`); change it in **Visibility** (pages canvas). Either way, data stays protected by RLS.

| From | How |
| --- | --- |
| Console | **Publish ·N** button (N: changes of the whole application), **Keep private** box at the first publication |
| MCP | `front_save` with `publish: true` and `access: "private"` or `"public"`; the result gives `access`, `access_changed`, `first_publish` |
| CLI | `poad app publish <id\|name> [--private \| --public]`; `poad app ls` lists the applications and their visibility |

```bash
poad app publish boutique --private   # first publication, kept private
poad logs app event=front_published  # access, access_changed, first_publish
```

## In the logs

| Event | When |
| --- | --- |
| `front_file_written` | the engine wrote the folder (save, first export, application deleted) |
| `front_file_applied` | the folder updated the application (creation, change, removal) |
| `front_file_conflict` | folder and draft both changed: nothing is overwritten |
| `front_file_invalid` | the folder cannot be read (broken JSON, extra file): nothing is applied |
| `front_files_migrated` | first start: existing applications written to `poad/fronts/` |
| `fronts_deployed`, `fronts_pulled` | the CLI sent or brought back applications |

```bash
poad logs meta front=<id>
poad logs meta event=front_file_conflict
```

Each line carries the application (`front`) and the folder, never its content.
