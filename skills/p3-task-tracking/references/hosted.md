# TaskP3 in hosted runs

TaskP3's tools are connected in this session as MCP tools (server `taskp3`). Use them
for reading and changing tasks: they act with this run's own credential and scope. The
p3 CLI stays available for scripts and for anything you pipe through the shell.

If the taskp3 tools are missing from your tools, or a call fails for a reason other than
its arguments (not connected, no active run, a rate limit), use the p3 command line for
the same operation and carry on; `p3 --help` lists its commands.

- Core tools: `task_get {taskId}`, `task_search {term,projectId,fields}`, `task_find {prUrl}`
  (or `pr` / `branch`), `task_update {taskId,...fields}`, `task_note {taskId,...}`.
  Find any other operation with `tool_search`, read its inputs with `tool_schema`, then
  call it through `tool_call` (reads) or `tool_call_write` (changes).
- Ask for small results: `fields:"id,name,status"` unless you need more. Follow
  `nextPage` while `hasNextPage` is true.
- Mutations accept a `requestKey`. Retry a lost call with the same key and arguments;
  on an unknown outcome, read the current state first.

## Conventions

- A request to create or update tasks authorizes those reversible changes. Ask only when
  the project or scope is ambiguous. Customer replies need an explicit request to send.
- Keep status truthful: code awaiting review or promotion stays In Review; Done means the
  acceptance criteria are met. Cancelling takes a `canceledReason`.
- Attach each pull request as a structured link to every task it resolves, and check the
  link before handing off. Two or more tasks for one outcome go in a group.

## Claims

- Before implementation work on a task, try `task_start`. If claims are off or it fails
  for any reason other than another executor holding the task, set the task Working on
  it, add a note with the error, and keep working. Stop only when another executor holds
  an active claim; never force a takeover. A claim's credential is never part of a tool
  result here.
- Reading, editing fields and moving to In Review or Done need no claim.
- Before pausing, handing off or stopping, add a note with progress, branch and PR links,
  verification, blockers and the next action, then release your claim.

## Handoff

Save checkpoints and hand off as the p3-handoff skill in these instructions describes.
