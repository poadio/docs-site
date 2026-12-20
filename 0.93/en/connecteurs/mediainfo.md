# Media information

> Reads the duration, codec and dimensions of an audio or video file. Temporary: mediainfo is installed at startup (apk) for lack of a dedicated pinned image.

*The flow hands the parameters to the container; the step returns its result to the following ones.*

- Flow step — mediainfo@0.1.0
- Container — alpine:3.20.3
- Result — format, duration, codec…

## In a flow

In the flow editor, the “Media information” step is in the “Video” group: drag it onto the graph, then configure it in its panel. In the flow file, it’s a step of type `connector`, which names the connector and its version: `mediainfo@0.1.0`.

```json
{
  "id": "mediainfo",
  "name": "mediainfo",
  "type": "connector",
  "connector": "mediainfo@0.1.0",
  "params": {
    "url": "https://exemple.fr/videos/film.mp4"
  }
}
```

The values shown are the defaults, plus an example for each required parameter. `id` and `name` are free, unique within the flow: the following steps read the result by its name.

## Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `url` | text | yes | — | File address. http:// or https:// address of the file to analyze. A file produced by a previous step is designated by its address. |

Parameters go in `params`. A value can contain an expression, replaced at run time: `{{ input.dossier }}`, `{{ vars.API_URL }}`. A missing optional parameter takes its default value, if it has one.

## What the step returns

| Key | Type | Description |
| --- | --- | --- |
| `format` | text | Container format (MPEG-4, Matroska...). |
| `duration` | number | Duration in seconds; null if unknown. |
| `codec` | text | Codec of the first video track (AVC, HEVC...); null without a video track. |
| `width` | number | Width in pixels; null without a video track. |
| `height` | number | Height in pixels; null without a video track. |
| `frame_rate` | number | Frames per second; null if unknown. |
| `audio_codec` | text | Codec of the first audio track; null without an audio track. |

A step placed after it reads a key by the step’s name: `{{ steps.mediainfo.format }}`.

## Run

| Setting | Value |
| --- | --- |
| Reference | `mediainfo@0.1.0` |
| Image | `alpine:3.20.3` |
| Resources | 0.5 core, 256Mi of memory |
| Timeout | 600 seconds, unless `timeoutSeconds` is set on the step |
| Keywords | video, audio, metadata, duration, codec |

The step runs on its own, in a fresh container. What the container writes to its output ends up in the project’s logs, with the name of the flow, the run and the step.

## In the console

- Automation › Flows
- Delivery › Logs
