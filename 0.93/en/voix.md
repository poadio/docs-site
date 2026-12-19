# Microphone and transcription

> Record the voice in an application, store it, transcribe it with the project AI and answer: a voice assistant.

*The sound is recorded in the page, stored in Storage, then transcribed on the server.*

- Microphone — MediaRecorder, level, silence
- Storage — bucket/path, visitor session
- Callable function — ctx.ai.transcribe
- Text — then ctx.ai.ask…

The **Microphone** component records the voice in an application: a Record / Stop button (or “Hold to talk”), the live sound level, the time over a maximum length, an automatic stop on silence. The file goes to the project [Storage](https://docs.poad.io/0.93/en/stockage/); a [callable function](https://docs.poad.io/0.93/en/fonctions/) transcribes it with `ai.transcribe`, then can answer with `ai.ask`: the basis of a voice assistant.

## Add a microphone

- Palette › Forms › **Microphone**. Bound to a text field, it writes the take value there.
- **Storage bucket** and **Path**: the file is uploaded there under the visitor session (bucket policies apply); the value becomes `bucket/object`. Without a bucket, the sound is kept as `data:audio` in the field: for short messages only.
- **Mode**: Toggle (one press starts, another stops) or Hold to talk (mouse, finger, space bar).
- **Max. length** (60 s by default, 600 at most), **Stop on silence** (length and threshold), **Microphone choice**, **Sound level** (bars, wave), **Play back**.
- **Format**: the browser one (Chrome: WebM, Firefox: Ogg, Safari: MP4) or WAV 16 kHz, converted in the page.

| Event | When | Variables |
| --- | --- | --- |
| Recording started (`start`) | the microphone is open | `event.deviceId` |
| Recording finished (`recorded`) | on stop | `event.duration`, `event.type`, `event.size`, `event.file` |
| File uploaded (`upload`) | with a bucket | `event.path` (bucket/object), `event.bucket` |
| Change (`change`) | the value changes | `event.value` |
| Text recognised (`transcript`) | transcription or dictation | `event.text`, `event.source` (server, browser) |
| Error (`error`) | refusal, absence, failure | `event.code` |

In texts and actions: `{{ micro.value }}`, `{{ micro.transcript }}`, `{{ micro.duration }}`, `{{ micro.recording }}`. A button elsewhere in the page can drive it: “Command a component” › micro › Start, Stop or Clear.

## Permissions and refusals

The browser asks for microphone access on the first recording. Each refusal is stated clearly under the button, and goes to the Error event:

| Code | Cause |
| --- | --- |
| `insecure` | http page: the microphone requires https (or localhost) |
| `denied` | permission denied (site settings in the browser) |
| `no_device` | no microphone plugged in |
| `in_use` | microphone busy in another application |
| `unsupported` | browser without MediaRecorder |
| `empty` | take too short |
| `upload`, `transcribe` | upload or transcription failed (“Retry” runs it again without recording again) |

## Transcribe

Transcription happens on the server: the project AI spends its credit, so it is never called from the browser. A **callable function** (`serviceRole: true`) receives the sound path and calls `ctx.ai.transcribe`; it reads the file with the visitor rights. Providers: OpenAI (`gpt-4o-mini-transcribe`), Mistral (`voxtral-mini-latest`), Gemini; the key is the project one (AI screen).

```
// poad/functions/_callable/assistant.ts — two callable functions
import { callable, t } from '@poadio/functions';

// The microphone sound (in Storage) → the text
export const transcrire = callable({
  args: t.object({ bucket: t.string(), path: t.string(), language: t.string().optional() }),
  serviceRole: true,                       // AI spends the project credit: never from the browser
  rate: '20/min',
  async handler({ bucket, path, language }, { ai }) {
    const r = await ai.transcribe({ bucket, path }, { language });   // read with the caller rights
    return { text: r.text };
  },
});

// The question → the answer
export const repondre = callable({
  args: t.object({ question: t.string() }),
  serviceRole: true,
  rate: '20/min',
  async handler({ question }, { ai }) {
    const r = await ai.ask(question, { system: 'Answer in two sentences.' });
    return r.text;
  },
});
```

Two ways to plug it: the microphone **Transcribe with** property (the text shows under the button, Text recognised event), or the designer action **Transcribe an audio file** (What to do? › Server), which keeps the text wherever you want.

## Example: voice assistant

A Local store `assistant` (fields `question` and `reponse`), a microphone, two bound texts. On “File uploaded”, two steps:

```
// Microphone “micro”: bucket “voix”, path “assistant/{{ user.id }}/”, Hold to talk mode
// “File uploaded” event (upload):
[
  { "ui": "transcribe", "audio": "{{ event.path }}", "callable": "assistant.transcrire",
    "language": "fr", "result": "assistant.question" },
  { "call": "assistant.repondre", "args": { "question": "{{ assistant.question }}" },
    "result": "assistant.reponse" }
]
```

The same example is ready in the designer catalog (Microphone › examples) and in the MCP components tool.

## Browser dictation

> **Browser dependent.** The **Browser dictation** option shows the text live while speaking, through the browser speech recognition: Chrome, Edge and Safari offer it, Firefox does not. The audio then goes to the browser vendor, not to your AI provider. The text is marked “Browser dictation”. Without it, the microphone works everywhere; only this option is missing.

## In your code

The component exists in the four libraries (`@poadio/ui-vue`, `ui-react`, `ui-angular`, `ui-elements`), with no dependency: the browser MediaRecorder and Web Audio. `upload` and `transcribe` are functions you give:

```
<script setup lang="ts">
import { ref } from 'vue';
import { PoadMicrophone } from '@poadio/ui-vue';
import { poad } from './poad';

const son = ref<string | null>(null);
const texte = ref('');
// Upload to the project Storage: the value becomes the path
const envoyer = async (file: Blob) => {
  const path = `notes/${crypto.randomUUID()}.webm`;
  await poad.storage.from('voix').upload(path, file);
  return `voix/${path}`;
};
// Transcription: a callable function of the project, never AI from the browser
const transcrire = async ({ value }: { value: string | null }) => {
  const [bucket, ...rest] = (value ?? '').split('/');
  return poad.call('assistant.transcrire', { bucket, path: rest.join('/'), language: 'fr' });
};
</script>

<template>
  <PoadMicrophone v-model="son" mode="hold" silence-stop :max-duration="30"
    :upload="envoyer" :transcribe="transcrire" @transcript="(t) => (texte = t.text)" />
</template>
```

## Logs

Everything lands in the project log sink, never the sound, the text nor the path: `poad logs ai event=ai_transcribe` (provider, model, duration, number of characters), `poad logs app` for `app_microphone_upload`, `app_microphone_transcribe`, `app_microphone_error` and `app_transcribe`.
