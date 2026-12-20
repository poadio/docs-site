# AI chat

> A conversation with AI in an application: the project AI service with no key in the browser, a function or a store, history, events.

The **AI chat** component puts a conversation in a page: answers stream in, in Markdown, with coloured code blocks and their Copy button. It is in the designer palette, Data group.

- Streamed answer, **Stop** button.
- Starter **suggestions**, shown while the thread is empty; a click sends the question.
- Under each answer: **Copy**, **Regenerate**, thumbs up or down (**Feedback given** event).
- **Enter** sends, **Shift + Enter** adds a new line.
- Empty, loading and error states; an error tells the customer what happens, politely, with its reference.
- Accessible: the thread is announced to screen readers as it grows.

## Where answers come from

| Answers | What answers | Settings |
| --- | --- | --- |
| AI service | the project AI service (Claude, GPT, Mistral, Gemini), with the key stored in the project connections | Provider, Model, Instructions, Temperature, Max length, Access |
| Callable | a [callable function](https://docs.poad.io/0.93/en/fonctions/): it receives `{ messages }` and returns the text | Callable (`namespace.name`) |
| Function | a [project function](https://docs.poad.io/0.93/en/fonctions/) called by POST `{ messages }`; it returns a stream (SSE or text) or JSON `{ content }` | Function (its name) |
| Store | the bound store: the question is added to it, the answer arrives when an “assistant” row appears there (written by a flow, a trigger or a function) | Added fields |

Callable and Function are called with the user session: the database RLS rules apply as for any call of the application.

```ts
// poad/functions/support-answer/index.ts : “Function” source
export default async (req: Request) => {
  const { messages } = await req.json();
  const last = messages.at(-1)?.content ?? '';
  // … find the answer (database, vector search, ai service…)
  return Response.json({ content: `You asked : ${last}` });
};
```

## AI service: the key stays on the server

With **AI service**, the browser only sends the conversation. The application server reads the component again in the published version and takes the instructions, provider, model, temperature and max length from there, never from the request: a visitor can neither change the instructions nor pick a more expensive model. Empty provider and model: the project ones (Settings › AI).

In the instructions, `{{ front.name }}` and `{{ page.title }}` are replaced by the server.

```text
event: text_delta
data: {"text":"Hello, "}

event: text_delta
data: {"text":"your order shipped yesterday."}

event: done
data: {}
```

| Access | Who can ask |
| --- | --- |
| Members (default) | signed-in users only: the project AI credit is protected |
| Everyone | anonymous visitors too |

- **Rate**: 20 questions per minute and per user (per address for an anonymous visitor); beyond that, the component asks to wait.
- **Size**: 40 messages sent at most (**History sent** setting), 8,000 characters per message.
- **Budget**: the monthly ceiling of the AI service applies; once reached, the component says the assistant is unavailable.
- In the designer and the draft Preview, the draft answers, even with Members access.

> Without a provider key in the project, the component shows “The assistant is unavailable for now”: add the key in Automation › External services, or pick another provider.

## History in a store

Bound to a store (a `messages` table), the component writes each question and each complete answer there, and reads the thread back when it opens. Binding roles: **Description** for the text, **Group** for `user` / `assistant`, **Start** for the date, **Key** for the id. **Added fields** completes each written row (`conversation={{ query.c }}`).

## Attachments and voice input

- **Attachments**: an Attach button sends files to the project [Storage](https://docs.poad.io/0.93/en/stockage/) (Bucket and Folder, `chat/{{ user.id }}/` by default), under the user session; the message lists them.
- **Voice input**: a microphone in the input fills the question by dictation (Microphone component of @poadio/ui, when installed).

## Events

| Event | When | Variables |
| --- | --- | --- |
| Message sent | a question leaves | `event.message` (`id`, `role`, `content`, `attachments`) |
| Answer received | an answer is complete | `event.message`, `event.regenerate`, `event.durationMs` |
| Feedback given | thumbs up or down | `event.value` (`up`, `down` or empty), `event.message` |
| Error | the answer or an attachment fails | `event.kind`, `event.code`, `event.message`, `event.requestId` |

In code: `ui.assistant.send("Where is my order?")`, `stop()`, `regenerate()`, `clear()`. See [Application events](https://docs.poad.io/0.93/en/evenements-applications/).

## Example: support assistant

An assistant that answers signed-in customers, offers three starter questions and keeps each conversation in the `messages` table. It is also in the designer catalogue (AI chat examples).

1. The table, and its rule: each user only sees and writes their own messages.

```sql
-- poad/migrations/<horodatage>_messages.sql
create table public.messages (
  id uuid primary key default gen_random_uuid(),
  conversation uuid not null default gen_random_uuid(),
  role text not null check (role in ('user', 'assistant')),
  content text not null,
  created_at timestamptz not null default now(),
  user_id uuid not null default auth.uid() references auth.users (id) on delete cascade
);
create index messages_user_conversation on public.messages (user_id, conversation, created_at);

alter table public.messages enable row level security;

-- Each user only sees and writes their own messages
create policy messages_select_own on public.messages
  for select to authenticated using (user_id = auth.uid());
create policy messages_insert_own on public.messages
  for insert to authenticated with check (user_id = auth.uid());
create policy messages_delete_own on public.messages
  for delete to authenticated using (user_id = auth.uid());
```

2. A `messages` store on this table in the page, then the component:

```json
{
  "type": "ai-chat",
  "name": "assistant",
  "props": {
    "title": "Support assistant",
    "assistantName": "Support",
    "source": "ai",
    "access": "members",
    "system": "You are the support assistant of {{ front.name }}. Be polite with the customer, answer in a few clear sentences, in Markdown. If you do not know, offer to talk to a human.",
    "suggestions": ["Track my order", "Change my address", "Talk to a human"],
    "emptyTitle": "Hello, how can I help you?",
    "clearable": true
  },
  "data": {
    "store": "messages",
    "fields": [
      { "field": "content", "roles": ["description"] },
      { "field": "role", "roles": ["group"] },
      { "field": "created_at", "roles": ["start"] },
      { "field": "id", "roles": ["key"] }
    ]
  },
  "events": {
    "feedback": [{ "ui": "toast", "severity": "info", "summary": "Thank you for your feedback" }]
  }
}
```

3. Publish the application: the first question of a signed-in customer goes to the AI service with the instructions of the published version.

## Logs

Each question leaves an `app_ai_chat` line in the [log sink](https://docs.poad.io/0.93/en/journaux/): application, page, component, role, user, provider, model, number of messages, status, duration. Never the text of a message, the instructions, a key or a token.

```sh
poad logs app event=app_ai_chat
poad logs app event=app_ai_chat outcome=error
poad logs ai source=front
```
