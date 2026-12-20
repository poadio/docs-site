# HTTP request

> Calls an HTTP or HTTPS address and returns the status code, headers and body of the response.

*The flow hands the parameters and the credential to the container; the step returns its result to the following ones.*

- Flow step — http-request@1.2.0
- Credential — HTTP header
- Container — curlimages/curl:8.11.1
- Result — status, headers, body…

## In a flow

In the flow editor, the “HTTP request” step is in the “Internet” group: drag it onto the graph, then configure it in its panel. In the flow file, it is a step of type `connector`, which names the connector and its version: `http-request@1.2.0`.

```json
{
  "id": "http-request",
  "name": "http-request",
  "type": "connector",
  "connector": "http-request@1.2.0",
  "params": {
    "url": "https://api.exemple.fr/v1/ressources",
    "method": "GET",
    "follow_redirects": false,
    "public_only": false,
    "fail_on_error": true
  }
}
```

The values shown are the defaults, plus an example for each required parameter. `id` and `name` are free, unique within the flow: the following steps read the result by its name.

## Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `url` | text | yes | — | Address. Full address, starting with http:// or https://. With a connection (the step’s connection:), a path: /v1/ressources. |
| `method` | choice: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | no | `"GET"` | Method. |
| `headers` | key / value pairs | no | — | Headers. Headers added to the request. The authentication header is better set with a credential. |
| `body` | code (json) | no | — | Body. Sent as is. Without a Content-Type header, it is declared as application/json. Only used if `method` is `POST`, `PUT` or `PATCH`. |
| `follow_redirects` | boolean | no | `false` | Follow redirects. Five redirects at most, each one going back through the engine’s guarded egress. The added headers are sent again to the redirect address, except Authorization when the host changes. No effect with a connection. |
| `public_only` | boolean | no | `false` | Public addresses only. Requires the engine’s guarded egress (poad-egress), which always refuses an internal address, including after a redirect. Kept for existing flows. |
| `fail_on_error` | boolean | no | `true` | Fail on an error code. If checked, a code of 400 or more makes the step fail. Otherwise the response is returned as is. |
| `save_as` | text | no | — | Save the response as. File name. If set, the body is written to a file, in full, instead of being returned in the result. |

Parameters go in `params`. A value can contain an expression, replaced at run time: `{{ input.dossier }}`, `{{ vars.API_URL }}`. A missing optional parameter takes its default value, if it has one.

## Credential

This step can use a credential of type `http_header` (HTTP header), optional. Create it in the External services screen (a connection of this type), then give its name to the step: `"credential": "mon-http-header"`.

Authentication header added to an HTTP request.

| Field | Type | Required | Role |
| --- | --- | --- | --- |
| `name` | text | yes | Header name. |
| `value` | secret | yes | Value. For example “Bearer …”. |

> **The secret does not leave the engine**
> The flow file contains only the name of the credential. Its values are handed to the container at run time; they appear neither in an expression nor in the logs.

## What the step returns

| Key | Type | Description |
| --- | --- | --- |
| `status` | number | HTTP status code of the response. |
| `headers` | object | Response headers, names in lowercase. |
| `body` | text | Response body as text, truncated at 256 KiB. null if the body is binary or written to a file. |
| `body_json` | object | Decoded body, present only if the response is valid JSON and was not truncated. |
| `body_size` | number | Size of the body received, in bytes. |
| `body_truncated` | boolean | True if the body exceeded 256 KiB. |
| `body_binary` | boolean | Present and true if the body is binary and was not returned. |
| `file` | text | Name of the file written, if “Save the response as” is set. |

A step placed after it reads a key by the step’s name: `{{ steps.http-request.status }}`.

It can also write files. You can view and download them in the Flows screen, on the step of a run.

## Run

| Setting | Value |
| --- | --- |
| Reference | `http-request@1.2.0` |
| Image | `curlimages/curl:8.11.1` |
| Resources | 0.5 core, 256Mi of memory |
| Maximum duration | 300 seconds, unless `timeoutSeconds` is set on the step |
| Keywords | api, http, rest, webhook, download |

The step runs alone, in a fresh container. What the container writes to its output reaches the project logs, with the name of the flow, of the run and of the step.

## In the console

- Automation › Flows
- Automation › External services
- Delivery › Logs
