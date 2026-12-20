# My first application

> Create a table, place a table that binds to the store by itself, double-click a button, preview, publish: a live application in ten minutes.

Ten minutes, one table, one page, one button: at the end, a live application that reads your data. Each step has its screenshot, taken on the console of a brand-new project.

> **Before you start**
> A running project: [Get started](https://docs.poad.io/0.93/en/demarrer/) (Docker, `npm i -g poad`, `poad init`, `poad start`), then `poad console` to open the console. On poad.io, open your project’s console: the screens are the same.

## 1. Create a table

**Database › Tables**, **New table** button. Give it a name, `tasks`, and keep the suggested settings: a UUID key, RLS enabled, the table served by the API. **Create table**.

![New table: a name, the rest is already set.](https://docs.poad.io/img/docs/ma-premiere-application/en/01-table.webp)
*New table: a name, the rest is already set.*

Add two fields with **+** at the end of the columns: `title` of type **Text**, then `done` of type **Checkbox**. The SQL to apply shows under the form; it goes to “To be saved”, the migration git will keep.

![New field: a type, a name.](https://docs.poad.io/img/docs/ma-premiere-application/en/02-champ.webp)
*New field: a type, a name.*

With **New row**, enter three or four tasks.

![The table and its rows.](https://docs.poad.io/img/docs/ma-premiere-application/en/03-lignes.webp)
*The table and its rows.*

## 2. Say who can read

RLS is enabled and there is no policy yet: nobody reads the table, not even your application. **Database › RLS policies**, pick `tasks`; in the **Visitor** row, **Read** column, choose **All**, then **Save**.

![Rights by role: visitors read every row.](https://docs.poad.io/img/docs/ma-premiere-application/en/04-droits.webp)
*Rights by role: visitors read every row.*

> **For a real application**
> Open reading to signed-in users only, or to their own rows: [Rights without SQL](https://docs.poad.io/0.93/en/base-de-donnees/droits-sans-sql/).

## 3. Create the application

**Applications › Applications**, **Create the first application** (or **New application**). A name, `My tasks`, then **Create**. It starts with an “Under construction” page and only goes live after **Publish**.

![New application: a name is enough.](https://docs.poad.io/img/docs/ma-premiere-application/en/05-application.webp)
*New application: a name is enough.*

The application **Overview** opens: on the left what your visitors see, on the right your draft. **Designer** button.

![Application overview: never published, a draft to publish.](https://docs.poad.io/img/docs/ma-premiere-application/en/00-accueil-application.webp)
*Application overview: never published, a draft to publish.*

## 4. A store, then a table

The store is the application’s data source. At the bottom of the designer, **Non-visual components**, **Application** row: **+ Store**. In the **Properties** panel, source **Table**, then the `tasks` table: the store reads its rows, under RLS.

![The store: Table source, tasks table, every column.](https://docs.poad.io/img/docs/ma-premiere-application/en/06-store.webp)
*The store: Table source, tasks table, every column.*

In the left palette, **Data** category, click **Table**. It binds to the store by itself: the **Data** section shows `store1`, and the rows already show in the page.

![The table placed: bound to the store, filled.](https://docs.poad.io/img/docs/ma-premiere-application/en/07-tableau.webp)
*The table placed: bound to the store, filled.*

## 5. A button and its click

**Forms** category, click **Button**. Double-click it in the page: the designer creates `button1_click`, its click function, and opens it. Write one line:

```typescript
export async function button1_click({ stores, ui, user, page }: PoadEvent) {
  ui.toast('Hello from poad!');
}
```

![Double-click on the button: button1_click, ready to write.](https://docs.poad.io/img/docs/ma-premiere-application/en/08-clic.webp)
*Double-click on the button: button1_click, ready to write.*

The code saves by itself. It runs in the browser; a `console.log` goes to **Delivery › Logs**. Without code, the **Actions** tab does the same in steps.

## 6. Preview

**Preview**, top right: the page runs for real, with the table’s data. Click the button, the message shows. **Design** brings you back to the designer.

![Preview: the table, the button, its message.](https://docs.poad.io/img/docs/ma-premiere-application/en/09-apercu.webp)
*Preview: the table, the button, its message.*

## 7. Publish

**Publish** lists the draft’s changes. A version note if you like, untick **Keep private** to open it to everyone (an application is born Private), then **Publish version 1**: your visitors see it on their next load.

![Publish 2 changes: the page and the sign-in screen.](https://docs.poad.io/img/docs/ma-premiere-application/en/10-publier.webp)
*Publish 2 changes: the page and the sign-in screen.*

![Application overview: live, version 1, nothing to publish.](https://docs.poad.io/img/docs/ma-premiere-application/en/11-accueil-publiee.webp)
*Application overview: live, version 1, nothing to publish.*

**Open the site**: your application, at its address.

![The live application.](https://docs.poad.io/img/docs/ma-premiere-application/en/12-en-ligne.webp)
*The live application.*

## What next

- Choose the table’s columns and their labels: [Applications](https://docs.poad.io/0.93/en/applications/), the Properties panel.
- A form to create and edit tasks: [Forms](https://docs.poad.io/0.93/en/formulaires/).
- What else the button can do: [Application events](https://docs.poad.io/0.93/en/evenements-applications/).
- Each user sees their own tasks: [Rights without SQL](https://docs.poad.io/0.93/en/base-de-donnees/droits-sans-sql/).

> **Everything is in git**
> The table is a migration, the application a folder of the project: [Applications as files](https://docs.poad.io/0.93/en/applications-en-fichiers/).
