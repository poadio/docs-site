# Logs

> Everything that runs for your project writes to the same place: the engine’s services, your functions, your flow steps. One screen and one command to understand what happened.

*Each line keeps what you need to find it again: the request, the function, the flow, the run, the step.*

- Services — auth, data, files
- Your code — console.log from a function
- Flow steps — container output
- Logs — one place

## The Logs screen

- At the top, the number of lines per time bucket, colored by level. Drag across the chart to zoom in on a period.
- The chips hide a level or keep only one service.
- A line opens to show its attributes. “filter” next to a value keeps only the lines that share it: a whole request, a whole run.
- “Live” streams new lines as they arrive.

## From the command line

```bash
poad logs flows since=15m                 # one service
poad logs level=warn since=1h             # what went wrong
poad logs function=hello -f               # one function, live
poad logs flow=traiter-dossier            # all the runs of a flow
poad logs run=dafb44e1                    # one run, by the start of its ID
poad logs request=99110867                # one request, across services
poad logs auth event=auth_mail_sent      # auth e-mails sent (hosted)
poad logs app event=app_map_load_error   # refused map layers
poad logs variable=TVDB_KEY             # one variable: saved, removed (never its value)
poad logs grep=timeout                   # in the message, the event and the value of each attribute
```

Each line written during a request carries its `request_id`: `poad logs request=…` follows it from one service to another. `grep=` (and `/logs/v1/entries?grep=`) searches the message, the event and the value of each attribute.

## Finding refusals

Every refused vault read has its line, the same everywhere: `event=secret_read_refused`, with `surface` (sql_editor, data_editor, migration, import, flow, test, api) and `object`, never the SQL nor a value. All merge refusals, the repository’s and those `poad merge` decides itself (`decided_by: cli`), carry `event=git_merge_refused`; `via` says who merged (cli, console, mcp, assistant). Flow step messages are in English.

```
poad logs event=secret_read_refused since=1d   # every vault refusal
poad logs event=git_merge_refused             # merge refusals locally
poad logs event=git_merge_refused --env main  # on poad.io
```

## Levels

| Level | What it signals |
| --- | --- |
| debug | Detail that helps you understand a behavior. |
| info | Normal operation: a request served, a step finished. |
| warning | A refusal or a minor anomaly: a rejected request, a container’s error output. |
| error | A failure: a request in error, a step that doesn’t finish. |
| fatal | A service that cannot start. |

## Write to the logs

Nothing to install. In a function, `console.log` is enough. In a flow step, whatever the container writes to its output becomes lines, with the name of the flow, the run and the step. Applications send theirs from the browser (`poad logs app`): an attribute can be a list of simple values, such as the fields in error of `app_store_write_error`, kept up to 20 items, each text cut at 120 characters, secrets masked.

> **Never a secret in a line**
> A log is read, searched and shared. Never write a password, a token or a key in it.

A line attribute named `code` (an error code) stays visible. An OAuth callback `?code=` stays a secret in parameters, headers and bodies (sources, flows, external APIs). Secret codes are named explicitly (`auth_code`, `verification_code`, `otp`, `passcode`) and stay masked everywhere.

Lines are kept for a few days, then removed automatically.

## In the console

- Delivery › Logs
