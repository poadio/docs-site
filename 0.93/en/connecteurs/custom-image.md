# Docker image

> Runs any Docker image as a flow step.

*The flow hands the parameters to the container; the step returns its result to the following ones.*

- Flow step — custom-image@1.0.0
- Container — the image you choose
- Result — what the container returns

## In a flow

In the flow editor, the “Docker image” step is in the “Code” group: drag it onto the graph, then configure it in its panel. In the flow file, it’s a step of type `connector`, which names the connector and its version: `custom-image@1.0.0`.

```json
{
  "id": "custom-image",
  "name": "custom-image",
  "type": "connector",
  "connector": "custom-image@1.0.0",
  "params": {
    "image": "ghcr.io/organisation/outil:1.4.2"
  }
}
```

The values shown are the defaults, plus an example for each required parameter. `id` and `name` are free, unique within the flow: the following steps read the result by its name.

## Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `image` | text | yes | — | Image. Full reference of the image. Prefer a precise version or a digest to “latest”. |
| `command` | text | no | — | Command. Empty: the image’s default command. The engine splits it into arguments, never passing it to a shell. |
| `env` | key / value pairs | no | — | Environment variables. Variables passed to the container. Reserved names (POAD_*, PATH...) are refused by the engine. |

Parameters go in `params`. A value can contain an expression, replaced at run time: `{{ input.dossier }}`, `{{ vars.API_URL }}`. A missing optional parameter takes its default value, if it has one.

## What the step returns

This connector’s definition declares no key: the result is what the container returns to poad. A step placed after it reads it by the step’s name, `{{ steps.custom-image }}`.

It can also drop files. You can see and download them in the Flows screen, on the step of a run.

## Run

| Setting | Value |
| --- | --- |
| Reference | `custom-image@1.0.0` |
| Image | The one in the `image` parameter |
| Resources | 1 core, 512Mi of memory |
| Timeout | 900 seconds, unless `timeoutSeconds` is set on the step |
| Keywords | docker, container, image, custom |

The step runs on its own, in a fresh container. What the container writes to its output ends up in the project’s logs, with the name of the flow, the run and the step.

## In the console

- Automation › Flows
- Delivery › Logs
