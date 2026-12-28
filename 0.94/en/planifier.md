# Planning

> Agile project management in the poad.io console: items, epics, sprints, stand-up and tracking, with a status that follows git.

*Starting an item creates its branch; git moves its status forward.*

- To do — the item waits
- In progress — branch feature/PA-42-…
- In review — merge request open
- Done — merged, definition checked

**Planning** organises the work of a project hosted on poad.io: **items** (story, bug, task) grouped into **epics**, planned in **sprints** or as a continuous flow. Each item has a short key (`PA-42`), an owner and, once started, its git branch. The status is never moved by hand: it follows git.

> Planning exists only on poad.io. The data lives with the organisation’s members, not in the project’s git repository; Export gives it back as JSON or CSV.

## Where to find it

| Screen | What it shows |
| --- | --- |
| Planning › Agile board | The sprint’s items by column (To do, In progress, In review, Done), their alerts, the Start button. |
| Planning › Epics | Epics, their progress and the sprints they span; a click unfolds their items. |
| Planning › Backlog | The current sprint, the next ones and the ordered backlog; the load compared with velocity. |
| Planning › Stand-up | The 15-minute daily meeting, prefilled from git, and the impediments. |
| Planning › Tracking | Burndown, velocity, average lead time, points of attention, sprint review and retro. |

## Starting an item

**Start** creates the branch `feature/<key>-<title>` from the main branch (`bugfix/` for a bug) and assigns the item to whoever starts it. A Developer starts an item that belongs to nobody or is assigned to them.

- The **Open an ephemeral environment** box creates an environment on the branch. It is billed: the box is only ticked by default if the Planning setting asks for it, and it takes the right to create environments (Maintainer).
- On your machine: `git fetch` then `git switch feature/PA-42-…`, and work as usual.

## The status follows git

| What happens in git | Item status |
| --- | --- |
| The branch is created | In progress |
| A merge request is opened (Delivery › Git, Propose) | In review |
| The branch is merged into main and the definition of done is checked | Done |
| Merged, but the definition is not checked | Stays In review, with a flag |

Only pausing and moving in or out of a sprint are manual. Subtasks are plain checkboxes: they have no branch.

## Alerts

- In progress with no commit for 3 days.
- In review for more than 24 h with nobody reviewing.
- Added during the sprint (the scope moved).
- Blocked: an impediment is reported, with its age.
- Work-in-progress limit exceeded on a column.

## Scrum or Kanban

The method is chosen per project, in the settings (the **…** menu at the top of Planning). In Scrum, a sprint has a goal, dates and a load; closing it carries over what is not done. In Kanban there is no sprint: you follow work-in-progress limits and the lead time from start to merge.

- **Estimate** in points (1, 2, 3, 5, 8), optional: without points, velocity counts items.
- **Work-in-progress limits** for In progress and In review.
- **Definitions** of ready and done, one line per condition.
- Key **prefix**, taken from the project name by default.

## Roles

| Who | What they do in Planning |
| --- | --- |
| Developer | Creates and starts items, checks subtasks, reports an impediment, gives their stand-up update. |
| Product Owner | Orders the backlog and prepares sprints. With no Product Owner named, Developers order it. |
| Scrum Master | Starts and closes sprints, follows and clears impediments. |
| Read | Sees everything, changes nothing. |

Product Owner and Scrum Master are hats given in the Members view (in Settings): they grant no technical right on the project.

## Pro and Team

|  | Pro | Team |
| --- | --- | --- |
| Board | 3 columns (To do, In progress, Done) | 4 columns, with In review |
| Grouping | Goals | Epics |
| Sprints, points, stand-up, tracking | No | Yes |
| Product Owner and Scrum Master roles | No | Yes |

## Assistants and logs

The project’s MCP server reads Planning (`planning_read`: board, item, stand-up, tracking), creates an item (`planning_item_create`) and starts it (`planning_item_start`). Each action leaves a `planning_*` line in the log sink, with the item key:

```bash
poad logs planning item=PA-42
```
