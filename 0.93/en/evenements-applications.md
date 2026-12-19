# Application events

> What happens when a record is loaded, created, changed, saved or deleted in an application: the order of events, how to cancel an operation and how to command a component, the events common to every component, the page and the application.

*Saving a record: a cancelled Before event stops everything, no After event follows.*

- validate — each changed field
- beforeSave — may cancel
- Send — to the server, under your rights
- saved or saveError — the answer
- dirtyChange, stateChange — the record state

Designer applications follow the Delphi model: the **store** holds the data, and its events say what is about to happen (**Before**) then what happened (**After**). They apply whatever the path: a button, a form, the record navigator, the code of a function.

## Order of events

| Operation | Order |
| --- | --- |
| Save | validate of each changed field → beforeSave → send → saved or saveError → dirtyChange → stateChange |
| Delete | beforeDelete → send → deleted or deleteError |
| Create | beforeInsert → newRecord → stateChange |
| Edit | beforeEdit (first change of a clean record) → field change → dirtyChange → stateChange |
| Cancel | beforeCancel → canceled → dirtyChange → stateChange |
| Load | beforeLoad → load or error |

The actions of a Before event may wait for a confirmation or a function: the operation waits with them.

## Store events

| Group | Events |
| --- | --- |
| Before (cancellable) | beforeLoad, beforeInsert, beforeEdit, beforeSave, beforeDelete, beforeCancel |
| After | load, newRecord, saved, deleted, canceled |
| Record | current, selection, stateChange, dirtyChange: the current record, the selection, the mode, the unsaved changes |
| Errors | error, saveError, deleteError |
| Realtime | remoteInsert, remoteUpdate, remoteDelete: a record changed by someone else |
| Room (Room store) | playerJoin, playerLeave, message, message:<type>, refused, connectionLost, connectionRestored |

In the Events tab, they are grouped, always in the same order: Before, After, Record, Errors, Realtime, and Room for a Room store. The small **i** of the Before group recalls the order.

## Field events

**Before validation** (`validate`) and **Value changed** (`change`) are set on the store field, not on the component: they apply to every component bound to that field. `validate` may refuse the value: its message shows under the field and the save does not go.

| Event | What event holds |
| --- | --- |
| beforeLoad | query (where, search, order, params): change it, the read goes with it |
| beforeSave | row, changes, inserted |
| beforeDelete, beforeCancel, deleted | row |
| beforeInsert | values: change it, the new record starts with it (prefill) |
| beforeEdit | row, field |
| newRecord, saved | row (saved: also ids, inserted) |
| stateChange | state (browse, edit, insert), previous |
| dirtyChange | dirty |
| saveError, deleteError | error (code, message), row |
| validate, change | value, old, field, row |

## Cancel an operation

In a Before event (or in `validate`), the **Cancel the operation** action stops everything. A refused confirmation or a failed action cancel too. Elsewhere the action is greyed out and refused on save.

```json
{ "store": "customers", "events": {
    "beforeDelete": [
      { "if": "{{ event.row.open_invoices > 0 }}",
        "then": [{ "ui": "cancelOperation", "message": "This customer has open invoices" }] }
    ] },
  "fieldEvents": {
    "email": { "validate": [
      { "if": "{{ not event.value }}", "then": [{ "ui": "cancelOperation", "message": "The address is required" }] }
    ] } } }
```

In code, `return false` in a Before event cancels.

```typescript
export async function clients_beforeDelete({ event, ui }: PoadEvent) {
  if (event.row.factures_ouvertes > 0) {
    ui.toast('This customer has open invoices', { severity: 'warning' });
    return false; // cancels the delete
  }
}

export async function bouton1_click({ ui }: PoadEvent) {
  await ui.video1.seek(30);
  await ui.video1.play();
  await ui.carte.flyTo(45.76, 4.84, 12);
  ui.timer1.start();
}
```

`ui.toast(text, { severity, detail, toast })` shows a notification. `severity`: `'info'` (default), `'success'`, `'warning'` (or `'warn'`), `'danger'` (or `'error'`), `'secondary'`, `'contrast'`. `detail`: a secondary text; `toast`: the name of a notification from the tray (its position, its duration).

> **A rule that must always hold**
> These events run in the browser. For a rule that must hold whatever happens, declare a business rule (a trigger): its refusal comes back as `saveError` or `deleteError`.

## Events common to every component

Every visual component has, besides its own, common events. In the Events tab they sit in three groups: **Display**, **Mouse and keyboard** and **Error**. Nothing is listened to until a handler is set.

| Event | When | What event holds |
| --- | --- | --- |
| load | the component appears in the page for the first time |  |
| unload | the page is left |  |
| show, hide | the Visible rule, a policy or a pane shows or hides it | reason (visible, policy, pane) |
| inView, outOfView | it scrolls into or out of view | ratio |
| dblClick, contextMenu | double click, right click (the browser menu does not open) | x, y |
| mouseEnter, mouseLeave | the mouse enters or leaves |  |
| focus, blur | the focus enters or leaves the component |  |
| keyDown | a key pressed in the component | key, ctrl, shift, alt, meta |
| resize | its size changes | width, height |
| error | Error: an error in the component or in what it holds (save, read, rendering) | error (message) |

**Key** is set with the keys to listen to: `Ctrl+S`, `Enter`, `Escape`, `Shift+Alt+F2`… (empty: all). With Ctrl or Cmd, the browser shortcut is held back: Ctrl+S saves the record instead of saving the web page. **Scroll: in** can fire **only once**.

```json
{ "name": "customerForm", "eventOptions": { "keyDown": { "keys": ["Ctrl+S"] } },
  "events": { "keyDown": [ { "store": "customers", "method": "save" } ] } }
```

## Command a component

The **Command a component** action calls a method of a component of the page. Each type declares its methods, the designer only offers those.

| Component | Methods |
| --- | --- |
| Video, audio | play, pause, stop, seek(seconds), mute, unmute |
| Input fields | focus, clear, reset |
| Map | flyTo(lat, lng, zoom), fitToData |
| Table | scrollToRow(index) |
| Tabs, stepper, accordion | select(n), next, previous |
| Timer | start, stop, reset |
| Dialog, side panel | open, close |
| Every visible component | scrollIntoView |

In code, everything in the Layers is under `ui.`: `ui.video1.play()`, `ui.timer1.start()`, `ui.customers` (the same object as `stores.customers`). Completion offers the methods, an unknown method is underlined.

When the component is not shown (hidden, other page), the action fails with `component_not_found`. When the browser refuses to start a video without a user gesture, the code is `autoplay_blocked`. These errors arrive in “on failure”.

An unknown name in code is reported when you save, before a visitor clicks: `ui.mapCommunez` missing from the page (`code_unknown_component`), a method the component does not have (`code_unknown_method`), `stores.events` that is neither a page store nor an app store (`code_unknown_store`). The warning gives the function and the line; the save is accepted. Comments and string text are ignored.

When you inspect a page (`front_inspect_page` with `run`), every interface call is listed in `ui`, in order: notification, navigation, dialog, timer, and each component command with its component, method, arguments and result.

## Leaving a page: beforeLeave

The **Before leave** event (`beforeLeave`, in the page events) fires before another page opens: menu, link, **Go to a page**, browser back button. `event.to` says where the visitor goes (`page`, `path`). As any Before event, **Cancel the operation**, a refused confirmation, a failed action or `return false` keep the visitor on the page; one `page_leave_canceled` line goes to the logs.

```json
{ "beforeLeave": [
  { "ui": "cancelOperation", "message": "Save or cancel the record before leaving",
    "when": "{{ = customers.dirty }}" } ] }
```

## Application events

**Events** screen of the application. They run in the page on screen: its stores, the application stores, notifications, **Go to a page**. They are lists of actions; for code, call a function from a page event.

| Event | When | What event holds |
| --- | --- | --- |
| start | the application starts (once, on the first page) | page |
| authChange | sign-in or sign-out | signedIn, reason |
| online, offline | the browser is back online or goes offline |  |
| error | an uncaught error in the page | message, source (script, promise) |

## Event names

Everywhere in the designer (Properties › Events, actions panel, All events screen, rooms), an event reads the same way: on the left its **label** in the language of the interface, on the right its **technical key** in grey, the one written in the JSON or the code. The key is hidden when it says nothing more than the label (“Click” and `click`). On hover, a tooltip gives the full help. Search finds an event by its label or its key: “dbl” finds Double-click.

When the user acts, the label is a noun (Click, Double-click, Key, Hover: enter); when something happens, a participle (Shown, Value changed, Before delete, Error). The MCP gives the same labels: `front_get_catalog` returns for each component `event_info` (`key`, `label`, `help`, `group`) in the language asked for (`lang: "en"`).

### Store

| Group | Label | Key | What happens |
| --- | --- | --- | --- |
| Before | Before load | `beforeLoad` | Before each read of the rows (page open, Reload, Find, sorting, next page). The filter, sorting or search can be changed here. |
| Before | Before create | `beforeInsert` | Before a new record is created. “Cancel the operation” prevents it. |
| Before | Before edit | `beforeEdit` | On the first change of a record that had none. “Cancel the operation” prevents it. |
| Before | Before save | `beforeSave` | Before the record is sent to the server. “Cancel the operation” prevents it, for instance after a check. |
| Before | Before delete | `beforeDelete` | Before the record is deleted. “Cancel the operation” prevents it, for instance after a refused confirmation. |
| Before | Before discard | `beforeCancel` | Before the pending changes of the record are discarded. “Cancel the operation” keeps them. |
| After | After load | `load` | The rows have just been read; their count is given. |
| After | After create | `newRecord` | A new record was just created and becomes the current record: the time to prefill it. Nothing is written to the database yet. |
| After | After save | `saved` | The record is saved, whether new or changed. |
| After | After delete | `deleted` | The record is deleted. |
| After | After discard | `canceled` | The pending changes of the record are discarded: it is back as before. |
| Record | Current record changed | `current` | Another record becomes the current record, by a click on a row or a navigation. |
| Record | Selection changed | `selection` | The ticked rows change. |
| Record | Mode changed | `stateChange` | The store moves from one mode to another: browse, edit or create. |
| Record | Unsaved changes | `dirtyChange` | The record goes from “nothing to save” to “changes to save”, or back. |
| Errors | Load error | `error` | Reading the rows failed (network, rights, refused query). |
| Errors | Save error | `saveError` | The server refuses the save: rights, database constraint or business rule. The reason is given. |
| Errors | Delete error | `deleteError` | The server refuses the delete; the reason is given. |
| Realtime | Added elsewhere | `remoteInsert` | A row was just created by someone else or in another tab. |
| Realtime | Changed elsewhere | `remoteUpdate` | A row was just changed elsewhere; the former version is given. |
| Realtime | Deleted elsewhere | `remoteDelete` | A row was just deleted elsewhere. |
| Room | Player joined | `playerJoin` | A player joins the room, me included. The list of players present is given. |
| Room | Player left | `playerLeave` | A player leaves the room. The list of those left is given. |
| Room | Message received | `message` | The room sends a message (the room’s “Send” action); its type and data are given. |
| Room | Message refused | `refused` | The room refuses my message or my save; the reason written by the room’s author is given. |
| Room | Connection lost | `connectionLost` | The connection to the room dropped; it comes back by itself. |
| Room | Connection restored | `connectionRestored` | The connection to the room is back; the shared state is read again in full. |
| Room | Message received · <type> | `message:<type>` | The room sends a message of this type only; its data is given. |

### Store field

| Label | Key | What happens |
| --- | --- | --- |
| Before validation | `validate` | Before the value is accepted, on input then on save. “Cancel the operation” refuses it and shows its message under the field. |
| Value changed | `change` | The value of the field changed, whichever bound component changed it. |

### Common to every visual component

| Group | Label | Key | What happens |
| --- | --- | --- | --- |
| Display | Appeared | `load` | The component arrives in the page, once, when the page opens or when it is added. |
| Display | Removed | `unload` | The component leaves the page: the page is left, or the block holding it is removed. |
| Display | Shown | `show` | The component becomes visible: its Visible rule, a policy or the tab holding it shows it. |
| Display | Hidden | `hide` | The component is hidden by its Visible rule, a policy or a closed tab. |
| Display | Scroll: in | `inView` | While scrolling, the component comes onto the screen. It can fire only once and the visible share can be set. |
| Display | Scroll: out | `outOfView` | While scrolling, the component goes off the screen. |
| Display | Resized | `resize` | The component changes size, when the window changes or a panel opens; its width and height are given. |
| Mouse and keyboard | Double-click | `dblClick` | The user clicks twice in a row on the component. |
| Mouse and keyboard | Right-click | `contextMenu` | The user right-clicks the component; the browser menu does not open. |
| Mouse and keyboard | Hover: enter | `mouseEnter` | The mouse moves onto the component. |
| Mouse and keyboard | Hover: leave | `mouseLeave` | The mouse moves off the component. |
| Mouse and keyboard | Focus gained | `focus` | The component becomes the one receiving the keyboard, by a click or the Tab key. |
| Mouse and keyboard | Focus lost | `blur` | The component no longer receives the keyboard: the user moved elsewhere. |
| Mouse and keyboard | Key | `keyDown` | The user presses a key in the component. The settings can keep only some keys (Enter, Ctrl+S…). |
| Error | Error | `error` | Something went wrong (save refused, read failed, session expired, rendering failed). Handled here, it stops here; the “Let it bubble up” action passes it to the level above. |

### Own to a component

| Components | Label | Key | What happens |
| --- | --- | --- | --- |
| button, split-button, filter-chip, chip, icon, image… | Click | `click` | The user clicks the component. |
| field, textarea, number, password, mask, color… | Value changed | `change` | The typed or chosen value changed. |
| signature, upload, microphone | File uploaded | `upload` | The file has reached Storage; its path is given. |
| upload | Files chosen | `select` | Files are chosen, not sent yet. |
| table, dataview | Row click | `rowClick` | The user clicks a row; it becomes the current record of the store. |
| table | Selection changed | `select` | The ticked rows of the table change. |
| tree | Node chosen | `select` | A node of the tree is chosen. |
| flow | Step click | `stepClick` | The user clicks a step; it becomes the current record of the store. |
| flow | Add requested | `insert` | The user clicks “+” between two steps; the wanted place is given, nothing is written yet. |
| flow | Step moved | `move` | A step is dragged elsewhere; its new place is already written. |
| flow | Step removed | `remove` | A step is removed from the flow. |
| node-canvas, diagram | Node click | `nodeClick` | The user clicks a node; its row becomes the current record of the store. |
| node-canvas, diagram | Node moved | `move` | A node is moved; its position is written when the x and y fields are bound. |
| node-canvas | Nodes linked | `connect` | The user draws a link between two nodes. |
| node-canvas | Node deleted | `nodeDelete` | A node is deleted from the canvas. |
| form, json-form | Submit | `submit` | The form is submitted, by its button or the Enter key. |
| timer | Timer elapsed | `tick` | The timer reaches the end of its interval; it starts again when it repeats. |
| video, audio | Playback started | `play` | Playback starts or resumes. |
| video, audio | Paused | `pause` | Playback is paused. |
| video, audio | Playback ended | `ended` | Playback reaches the end of the file. |
| media | Open | `open` | The user clicks “Open”; the address of the file is given. |
| media-gallery | Image chosen | `select` | A thumbnail is chosen; its row becomes the current record. |
| media-gallery | Viewer opened | `open` | The full-screen viewer opens. |
| media-gallery | Viewer closed | `close` | The full-screen viewer closes. |
| pdf-viewer | Document opened | `load` | The PDF is open; its number of pages is given. |
| pdf-viewer | Page changed | `pageChange` | Another page of the document is shown; its number is given. |
| map | Click | `click` | The user clicks the map or an object; the row of a clicked object becomes the current record. |
| scene3d | Click | `click` | The user clicks in the scene, on an object or beside it. |
| scene3d | Object chosen | `select` | The user clicks an object of the scene; its row becomes the current record. |
| scene3d | Object hovered | `entityEnter` | The mouse moves onto an object of the scene. |
| scene3d | Object left | `entityLeave` | The mouse moves off an object of the scene. |
| html | Link click | `linkClick` | The user clicks a link of the HTML content; its address is given. |
| iframe | Content loaded | `frameLoad` | The embedded page has finished loading. |
| iframe | Content message | `frameMessage` | The embedded page sends a message, from an origin accepted in the settings. |
| whiteboard | Element added | `elementAdd` | An element is added to the whiteboard, by me or by someone else. |
| whiteboard | Element changed | `elementChange` | An element of the whiteboard is changed, by me or by someone else. |
| whiteboard | Element removed | `elementRemove` | An element of the whiteboard is removed, by me or by someone else. |
| whiteboard | Selection changed | `selectionChange` | The selected elements of the whiteboard change. |
| context-menu | Item chosen | `select` | The user picks an entry of the menu; the targeted row becomes the current record. |
| scanner | Code scanned | `scan` | A barcode or a QR code is read; its value is given. |
| scanner | Camera on | `start` | The camera opens to read a code. |
| scanner | Camera off | `stop` | The camera closes. |
| json-form | Submit refused | `invalid` | The submit is blocked: some fields break the form rules. |
| microphone | Mic on | `start` | The microphone starts listening. |
| microphone | Sound captured | `recorded` | Recording is over; the file, its length and size are given. |
| microphone | Text recognized | `transcript` | The sound is transcribed into text. |
| chart | Click | `click` | The user clicks an item of the chart (bar, point, slice); its value and series are given. |
| otp | Code complete | `complete` | Every box of the code is filled. |
| countdown | Ended | `ended` | The countdown reaches zero. |
| record-nav | Current record changed | `recordChange` | The navigator moves to another record, which becomes the current record of the store. |
| ai-chat | Message sent | `send` | The user sends a message to the AI. |
| ai-chat | Reply received | `reply` | The AI reply has fully arrived. |
| ai-chat | Feedback given | `feedback` | The user rates a reply, thumbs up or down. |
| comments | Comment posted | `submit` | A comment is posted. |
| auth | Signed in | `signedIn` | The user has signed in. |
| auth | Account created | `signedUp` | An account was just created; it may wait for its email to be confirmed. |
| auth | Provider chosen | `provider` | The user clicks a sign-in provider (Google, GitHub…). |
| filter-bar | Filters changed | `change` | The filters or the search of the bar change. |
| drawer | Opened | `open` | The panel opens. |
| drawer | Closed | `close` | The panel closes. |
| help-popover | Opened | `open` | The help bubble opens. |
| help-popover | Closed | `close` | The help bubble closes. |

### Page

| Label | Key | What happens |
| --- | --- | --- |
| Page opened | `load` | The page opens; its address parameters are given. |
| Page left | `unload` | The page is left. |
| Parameters changed | `paramsChange` | The address parameters (?id=…, :id) change without changing page. |
| Before leave | `beforeLeave` | Before leaving the page for another one (menu, link, back button). “Cancel the operation” keeps the user on the page. |
| Error | `error` | An error of the page that no component handled. Handled here, it stops here; “Let it bubble up” passes it to the application. |
| Broadcast received | `message` | A message sent by the “Broadcast” action arrives on the chosen channel. The event settings say which channel to listen to. |

### Application

| Label | Key | What happens |
| --- | --- | --- |
| App started | `start` | The application starts, once, on the first page opened. |
| Sign-in / sign-out | `authChange` | The user signs in or signs out. |
| Network back | `online` | The browser is back on the network. |
| Network lost | `offline` | The browser lost the network; what goes to the server may fail. |
| Error | `error` | An error that neither the component, its containers nor the page handled, or an unexpected code error. With nothing set, poad shows the sentence as a notification. |
| Broadcast received | `message` | A message sent by the “Broadcast” action arrives on the chosen channel, whichever page is open. |

### Room (room.toml, server side)

| Label | Key | What happens |
| --- | --- | --- |
| Game started | `start` | The game opens, on the first arrival or by “Start”. |
| Player joined | `join` | A player joins. “Refuse” keeps them out. |
| Player left | `leave` | A player leaves. |
| Message received | `message` | A player sends a message of this type. “Refuse” ignores it. |
| Timer elapsed | `timer` | The named timer reaches the end of its delay. |
| Game stopped | `stop` | The game closes: nobody left, delay over or “Stop the room”. |

## In the logs

- `store_op_canceled`: an operation cancelled by a Before event (store, operation, event, reason).
- `app_component_command`: each component command (component, method, result, error code).
- `page_leave_canceled`: leaving a page held back by `beforeLeave` (`page`, `to`, `reason`).

No field value is ever written there. To see them: `poad logs front event=store_op_canceled`.

## Store parameters that follow the page

A store filter parameter (`:statut`) may cite an input of the page: `{{ filtreStatut.value }}`. The store reloads each time the input changes, with no “Reload with parameters” action. A bound input gives the value of its store field; an unbound input keeps its value in the page.

- **Ignore if empty** (checkbox under the parameter, `ignoreEmpty` in the store JSON): when the parameter is empty, its condition is removed from the filter and the store reads all rows. Without it, an empty parameter reads nothing.
- **Reload with parameters**: one field per parameter of the store filter, accepting `{{ event.value }}` or a formula; no JSON to write.
- A filter condition whose value is not written yet stays in the editor (“Not applied yet”) and is not sent to the server.

## Actions, code and formulas

- The **Code** view of an action list holds every step, **Switch on a value** included (a `switch`): no step becomes a comment. A step with no code of its own goes through `actions.run({ … })`, which runs the step as the designer describes it and returns `false` when the operation is cancelled.
- Every component property accepts a formula `= …` (text, number, color, length, date, icon, choice): **Write a formula** button next to the field. A wrong formula is shown under its property, in red, without preventing the page from being saved; in the app, the property keeps its default value.
- Inside `{{ }}`, `=` is optional: anything that is not a plain path is a formula, with the same grammar and functions as Formula mode — `{{ qty * price }}`, `{{ upper(name) }}`, `{{ status = 'open' }}`. `{{ = … }}` still works; a path stays a path. This holds everywhere: texts, labels, messages (toast, confirmation), action params, conditions, store param defaults. For a whole value (Visible, color, number…), keep writing `= …`.
- In a `{{ }}` field, completion offers paths and functions together; Tab or Enter inserts the choice at the caret. Under the field, **Preview** shows the value computed with the rows of the store previews.
- The message, title and buttons of a **Confirmation** accept `{{ … }}` and formulas, like a message.

## The AI assistant in the designer

The designer is full screen: its **Assistant** button is at the end of its bar, after “Publish”. `⌘ J` (Mac) or `Ctrl+J` opens and closes it. The panel takes the place of the inspector, which comes back when you close it; the page is never hidden.

The **Page · <title>** chip tells what it is about: it receives the open page (components, stores, events, selected component, app stores) and reads the project through MCP, read-only (tables, policies, functions, flows, logs).

- A change comes as a **proposal**, component by component: “Apply” puts it in the page draft (“Undo” or ⌘ Z removes it), “Show” selects the component.
- The assistant never publishes: “Publish” stays your move.
- Starting suggestions: filter a store on an address parameter (`{{ route.params.id }}`, see [Address and parameters](https://docs.poad.io/0.93/en/adresse-et-parametres/)), explain the page events, add a button.

Panel openings and closings in the log sink: `event=assistant_panel_opened`, `screen=page`, the page title as `subject`, never the text you typed.
