# Team

> Working together: organization roles, project roles, invitations, removal, transfer, teams, protected branches, Integrators and Release managers.

A **Team** organization brings several people together. Rights have **two levels**: each person has a role in the organization and, as a Member, a role on each project opened to them. They see nothing else, not even the names of other projects.

> The Pro plan is for one person. Invitations only exist in a Team organization. Your personal space is never shared.

## Organization roles

| Role | What it allows |
| --- | --- |
| Owner | Everything, including billing and other Owners. There is always at least one. The one who receives the invoices wears the “Holder” badge. |
| Admin | Every project (Admin of each), members and invitations. |
| Billing | Invoices and usage; no project. |
| Member | Only the projects opened to them, with a role per project. Their badge says “Member · N projects”. |

## Project roles

Least privilege: give the lowest role that is enough. The same rule applies everywhere: console, assistant and MCP, git repository, CLI (`poad link`, `poad push`), poad.io API.

| Action | Production | Other environments |
| --- | --- | --- |
| See the project, its environments, deploys, logs and members; open the console (read-only if nothing else is allowed); `git clone` and `git fetch` | Read only | Read only |
| Work on the environment: deploy, `git push`, load a branch, seeds, applications, merge into it, console in write mode | Maintainer | Developer |
| Secrets: keys, database password, storage token, export, deploy tokens | Maintainer | Developer |
| Environments: create, delete, pause, resume, rename, re-clone, update the engine | Maintainer | Maintainer |
| Release: approve, schedule, cancel, roll back, redeploy (by default, see below) | Maintainer | Maintainer |
| Project settings: name, options, pause, infrastructure, version | Maintainer | Maintainer |
| Delete or move the project, link a forge (GitHub, GitLab, Bitbucket), revoke a device, project members | Admin | Admin |

Each cell gives the minimum role: a higher role has the same right. What the matrix does not name is reserved to the project Admin.

- **Read only**: the console opens read-only (“Read-only” badge); the SQL editor reads without changing anything.
- **Developer**: works on environments; production opens read-only and its branch is closed to their pushes.
- **Maintainer**: releases to production, manages secrets and environments.
- **Project Admin**: everything, including deleting it. Organization Owners and Admins are Admin of every project.

## Invite

1. Organizations › Members › Invite: the address, the role and, for a Member, their projects with a role each.
2. The person receives a link valid for 7 days, usable once. Until they accept, you can Resend or Cancel.
3. Without an account, they create it from the link: it is active right away, no waiting list. With an account, they sign in with the invited address and accept.

Choose a person’s projects right in the invitation (optional; without a project, they see nothing), “Projects” on their row changes them later; the ⋯ menu of a project › Members shows who has access, with which role and where it comes from, and an Admin changes a role there. The project console has the same view (Members, in Settings); from the AI: project_members_list, project_member_role_set (confirmation required). The banner at the top of poad.io shows a pending invitation; once closed, the bell keeps it.

## Remove someone

Members › Remove cuts everything at once: project access, CLI linked devices, git sessions, MCP tokens they created, open consoles. Their history stays signed with their name. Removing a project from a Member (Access › No access) cuts the same way, for that project only.

## Owners and transfer

There is always at least one Owner: the last one can neither leave nor change role. The **Holder** (“Holder” badge) receives the invoices; it changes through Members › Transfer: the chosen person accepts or declines.

## Teams

A **team** is a named group of members (for example "Front" or "Data") that carries a role on one or more projects. A person gets the strongest of their direct role and the roles of their teams: removing someone from a team only takes away what they held through it.

- Organizations › **Teams**: create, rename, delete (Owner and Admin).
- For each team: its members, and its projects with one role each (Admin, Maintainer, Developer, Read).
- A Member sees the teams they belong to; nothing shows outside the Team plan.

## Protected branches

On a protected branch, **no direct push**: push your branch, then **propose** the merge; an Integrator approves it. By default, in a Team organization, the production branch and the branches of long-lived environments are protected.

```bash
git push poad HEAD:main
# remote: branch main is protected: no direct push.
#         Push your branch (git push poad HEAD:<branch>), then "Propose"
git push poad HEAD:feature/albums   # accepted, then console › Git › Merge › Propose
```

- Console › Git › Repository › **Protected branches**: add an exact name (`main`) or a prefix (`release/*`), remove one, go back to the default. Project Admin only.
- The console of a protected production refuses gestures that would change a declaration (tables, roles, functions, apps…): make them on an environment, then propose. Data, files and users can still be edited.
- A merge done by poad.io (an Integrator's Send button, `poad merge`, MCP) goes through: it deploys like a push. From the API or the MCP too, completing a merge into a protected branch requires the Integrator role; the MCP acts with the rights of the person who created its token.
- On a protected production, the SQL editor only reads and says so: switch to a branch, then merge. An Admin can remove the protection (Git › Repository › **Protect production**) after a confirmation; a red notice then reminds everyone on Home and in the SQL editor.

## Integrators and Release managers

Two rights per project, given to people or to teams. By default, Maintainers and Admins hold them; as soon as someone is named, only the named holders (and project Admins, always) keep them. An **exception per environment** replaces the project holders for that environment.

| Right | What it allows |
| --- | --- |
| Integrator | Approve a merge into a protected branch: accept a "Propose" request, or send directly. |
| Release manager | Approve, schedule, cancel a pending deployment, roll back, redeploy. Production stays a manual go. |

- Console › Git › Repository › **Rights**: choose the holders, add an exception for an environment; everyone sees their own rights, environment by environment.
- A refusal says so clearly ("Integrator required: propose the merge"); every change and every refusal is in the poad.io log sink.
- The MCP server reads all this (`team_rights`, `git_merge_requests`) and can propose a merge (`git_merge_request_open`); it changes neither protection nor rights.

## Hats: Product Owner and Scrum Master

A hat adds to a person’s role on a project; it gives **no technical right**. A project Admin assigns them in Git › Repository › Hats (Team organizations).

- **Product Owner**: prioritizes and accepts. Their **OK** can be required before a release: the “OK required” setting for the whole project, with an exception per environment (Required, Not required, Same as project).
- Required and not given yet: the GO (Deploy, Schedule) is refused (`po_ok_required`). The Product Owner clicks **Accept** on the queued deployment (Git › Deployments); then the Release manager gives the GO.
- **Scrum Master**: runs the sprints, no technical right.

> poad has no task or sprint module yet: hats are shown and the Product Owner’s OK can be required, nothing more for now.

Everything goes to the [log](https://docs.poad.io/0.93/en/journaux/): `project_hats_changed`, `project_po_gate_changed`, `deploy_po_ok`, `deploy_po_ok_missing`. The MCP tool `team_rights` reads them; the OK is never given through MCP.

## Several accounts on one machine

```bash
poad login            # adds an account
poad link --account marc@example.com
poad whoami           # the account of this folder
poad logout marc@example.com
```

One address = one account, however you sign in (password, Google, GitHub). A provider that does not certify the address cannot join an existing account.

To let people sign in with their company account, see [Enterprise SSO](https://docs.poad.io/0.93/en/equipe/sso-entreprise/).
