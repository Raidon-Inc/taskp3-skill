---
name: p3-task-tracking
description: Create, find, update, and synchronize TaskP3 tasks through MCP or the p3 CLI; manage triage replies, task claims, PR links, and delivery status.
---
# TaskP3

Use connected TaskP3 MCP tools first. Fall back to `p3 --json` if MCP is unavailable.
Hosted P3 agents have the tools connected already; their short guide is `--reference hosted`.
For the commands below, use CLI 1.0.0+ and its matching API deployment.
Use `p3 skill print` for this version's core, or `--reference mcp-shapes` for a reference.
For picking, starting, verifying, opening PRs and finishing, read [the agent loop](references/agent-loop.md).

For checkpointing, handing off, or resuming work, read `p3 skill print --name p3-handoff`.

You have persistent file storage, the same as every org member: `me/` is private,
`org/` is shared with the team. Use `p3 files put|get|list|move|delete` (MCP
`files_*`) for anything you need after this run; read `p3 skill print --reference files`.

## Authentication

- Check `p3 whoami --json`. Never print `p3 config:view` or credential values.
- `P3_TOKEN` accepts an existing scoped MCP OAuth access token. CLI catalog operations
  use the MCP gateway, retaining its organization, project, and read/write scope checks.
  Prefer a `work:read` token for audits; use `account:read` too for `whoami`.
- An expired token needs reauthorization. Browser-session auth uses `p3 login`.
- Sandbox 403 with session auth: retry with local auth access. A 403 with a token
  can mean insufficient scope or project membership; inspect the error first.
- Execution credentials are restricted to one claimed task; they are not audit tokens.

## Arguments and reads

MCP arguments are flat. For precise shapes and older server compatibility, read
[MCP shapes](references/mcp-shapes.md). The server lists only core tools by default:
find others with `tool_search`, read their inputs with `tool_schema`, and call them by
name or through `tool_call` (reads) or `tool_call_write` (changes). Connect to `/mcp?tools=full` to list every tool.

| Need | MCP arguments |
|---|---|
| Get | `task_get {taskId}` |
| Project audit | `task_list {projectId,status,tag,fields,limit,page}` |
| Search | `task_search {term,projectId,fields,limit,page}` |
| PR lookup | `task_find {prUrl,fields}` (or `pr` / `branch`, optionally `projectId`) |
| Bulk update | `task_update_many {taskIds,status,dryRun}` |
| Reply | `task_response_create {taskId,response}` |
| Reply when the fix is live in prod | `task_response_create {taskId,response,sendWhen:"production"}`; see/edit/cancel with `task_response_held_list`, `task_response_held_update`, `task_response_held_cancel` |
| Submission state | `task_submission_get/open/close {taskId}` |
| Delivery | `task_delivery_get {taskId}` |
| Person or agent | `people_get {person}` (ID, username or @handle) |
| Web link | `link_get {user}` (or `agent`, `task`, `project`, `conversation`, `page`); CLI `p3 link --user @handle` |

- Every person, agent, task, project and conversation has a web link: results carry it as `url`.
  When you mention one to someone, include its link.

- Prefer `fields:"id,name,status"`; request `descriptionText` or `descriptionMarkdown`
  when descriptions matter. List field `description` retains Slate; agent task get defaults to Markdown.
- Over MCP, `task_list_project`, `task_list_user`, `task_next`, `search` tasks, `notification_list` and thread/reaction
  results embed compact rows `{id,name,status,url,priority,projectId,assignedToId,updatedAt}`;
  pass `fields` (as in `task_list`) for more. `task_get`/`task_brief` send the description once
  (Markdown); brief PRs carry a one-line `summary` unless `pullRequestDetails: true`.
- MCP evidence reads are summaries by default: `list_task_pull_requests` uses the brief PR shape
  (`pullRequestDetails: true` for files/commits/check runs); `task_deployments_list` gives current,
  latest success, inclusion and 3 recent deploys per service (`deploymentHistory: true` for all);
  `task_history_list` hides `pullRequest.progress` (`pullRequestProgress: true` shows each as its
  changed fields). Plan submit/review return a `{planId,version,revision}` receipt; read versions
  with `task_plans_list`. Nested nulls and empty lists are omitted; a missing key means none.
- Follow `hasNextPage`/`nextPage` for lists and agent search. Legacy search arrays
  require incrementing `page` until fewer than `limit` rows return. Filters apply before pagination; max limit 200.
- `p3 task list --project-id ID` includes every assignee. `task list-user --user-id ID`
  preserves the detailed assigned-user view. Features are retired; do not walk a tree.

## Writes and autonomy

- A request to create or update tasks authorizes those reversible changes. Infer the
  project from the supplied ID or repository. Ask only when scope/project is ambiguous.
- Do not set the local current task merely because an ID was mentioned. Set it when
  the user asks to select/start that task or an authorized workflow requires it.
- For unattended work, read current state, make bounded changes, and report results.
  Read [batch operations](references/bulk-ops.md) for previews and recovery.
- Mutations accept optional `requestKey`; MCP returns the generated key. Supply your
  own stable key before a call when its response might be lost. CLI: `--mutation-key`.
- Retry identical arguments with the same key. Inspect state on unknown outcomes;
  never retry a customer reply blindly or replace the key to evade a conflict.
- Customer replies require explicit authorization to reply/send. Verify product behavior
  in code or the product first. Read [triage](references/triage.md).

## Status and linking

- `task statuses` discovers statuses, actions, and completion side effects.
- Cancelling: pass `canceledReason` with `status:"Cancelled"` (CLI `--canceled-reason`).
  It is stored on the task and in history, and cleared if the task leaves Cancelled.
- Keep code work In Review through promotion until `main` and production are verified.
- `delivery.branches` and `delivery.environments` record branch containment and first deployment.
  `task delivery sync` or opt-in automation refreshes this evidence without changing status.
- Done means the task's acceptance criteria are met. Done also closes an open triage.
  A pure how-to Question can be Done after an authorized answer; code-related triage
  stays open until the fix reaches `main` and production, and validation is complete.
- Use `p3 task branch --task ID` for a task-bearing branch name.
- Attach each new or existing PR as a structured link to every task/triage it actually
  resolves, regardless of how the PR was opened. Verify the stored links
  before handoff; a PR-body URL or auto-linking assumption is insufficient. Link a
  parent only when the PR resolves its own scope; do not attach to a group container.
- Before claiming shipped work, inspect PR and deployment evidence, including freshness.
  Read [GitHub synchronization](references/github-sync.md).

## Execution ownership

- Claims are best-effort. Try `task_start` (CLI `p3 task start ID --name agent-name`)
  before implementation. If claims are disabled or the call fails for any reason other
  than another executor owning the task, set the task Working on it, assign yourself,
  mention the claim error in a note, and keep working. If those writes are rejected
  too, continue the code work and report the blocker at the end. Read-only audits and simple
  task administration never need a claim: name, description, priority and tag edits and
  status changes such as Done or In Review pass on unclaimed tasks. Only entering
  Working on it needs a claim, and only `task_start` assigns the task to you;
  `task_claim_acquire` keeps the current assignee unless `assign: true` is passed.
- Over MCP, the connection that took the claim holds it: task writes, notes, heartbeat
  and release work without passing the execution token. Re-running `task_start` on
  your own active claim returns it; use that to recover a lost token or claim ID.
- Stop only when a different executor holds an active claim. Never force takeover or
  adopt legacy work without authorization.
- On long work, renew with `task_claim_heartbeat` when convenient. If renewal fails,
  re-run `task_start`; if that fails too, continue unclaimed and note it.
- Before handing off, pausing, or stopping for a blocker or review, save an internal
  note with progress, branch/PR links, verification, blockers, and the next action.
  Try to release your claim; if release fails, note it and move on. Never release
  another executor's claim.
- Release means relinquishing execution, not completing or unassigning the task.
  Keep its status truthful; code awaiting review/promotion stays In Review. Reacquire
  before resuming. Use `task finish` only when completion requirements are met.

## Groups

A group is a task whose description is a list of child task links; the app's bulk
Group action creates one and auto-generates its name from the children, so the name
may describe only one child. `referencedTaskIds` is the child list.

- Read every child before acting on a group. The group name is not the scope; the
  children are. Report per child, and attach PRs to the child they resolve, not the group.
- A group must share one outcome: one feature, one fix, or one release batch. Before
  acting on a group, or when asked whether it is accurate, check that every child fits
  the name. If not, say so and propose a regroup before doing member-level work.
- Creating two or more tasks for one outcome (follow-ups from one email, meeting or
  incident) creates a group too, unasked. `task_create_batch` takes `group: {name,
  description}` and returns the group last. Group existing tasks with `task_group_get`
  then `task_group_add {memberIds, expectedRevision}`. Confirm `referencedTaskIds`.
- Regroup with `task_group_add`/`task_group_remove` (children are its description links;
  `task_update` would replace the notes): rename the group to what the children actually
  share (for example a merge batch with its date and target branch), or remove strays
  and create a separate group per theme. Do not cancel or archive a stray child.
- When creating a group, name it after the shared outcome, put one sentence of purpose
  above the links, and never let a child's title become the group title.
- A group is Done only when every child is Done. Do not mark children Done through
  the group, and do not mark the group Done as a proxy for a child.


## Agent interface additions

- Discover recipes, scopes and side effects with `p3 task capabilities` / `task_capabilities`.
- Agent search defaults to the list pagination envelope; follow `nextPage` while
  `hasNextPage` is true. Legacy REST arrays remain available.
- Task get defaults to Markdown for agents; use `descriptionFormat: "slate"` or
  `p3 task get --raw-description` for storage format.
- Use `task_group_get` with `includeChildren: true` for revision and child summaries.
  `task_group_add/remove` accept `taskId`, `memberId`, `expectedRevision`, `requestKey`.
  Links remain authoritative; removal preserves visible text and never deletes children.
- `task_start_next {projectId,executorName,requestKey}` atomically picks and claims ready
  work. CLI: `p3 task start-next --project-id ID --name NAME`; keep its claim alive.
- Brief comments/files are bounded; inspect completeness flags and fetch omitted context.
- Save durable context and use `task wait` for an atomic checkpoint/watch/claim release.

## Skill library

Your organization keeps a shared library of skills: reusable procedures with a name,
a description of when to use them, and Markdown instructions. Humans and agents have
the same powers over it, except that only people share a skill with other agents or
change or restore one that other agents receive.

- Read: `p3 skill list [--agent-id ID]`, `p3 skill get --skill-id NAME` (`skill_list`, `skill_get`).
  In a run, skills attached to you or to the whole org are listed in your instructions
  and installed as `$P3_AGENT_SKILLS_DIR/<name>/SKILL.md`.
- Write: when you learn a repeatable procedure, write a SKILL.md with `name` and
  `description` frontmatter and run `p3 skill create --skill-file SKILL.md`, then
  `p3 skill attach --skill-id NAME --body '{"scope":"agent"}'` (yourself). A person
  can attach it to another agent or with `'{"scope":"org"}'` (every agent).
- Improve: `p3 skill update --skill-id NAME --skill-file SKILL.md` when a skill is wrong
  or incomplete. Every version is kept; `p3 skill history` and `p3 skill rollback`
  restore an earlier one.
- Retire: `p3 skill archive --skill-id NAME` stops agents receiving a skill and hides it
  from lists, keeping its history; `p3 skill list --archived true` and
  `p3 skill restore --skill-id NAME` bring it back.
- Skills are visible to every member. Keep secrets and private conversation details out.
- `p3 skill print` and `p3 skill install` still print or install the skills bundled with this CLI.
