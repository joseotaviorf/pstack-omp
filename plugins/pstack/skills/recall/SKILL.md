---
name: recall
description: "Reconstruct your recent working context from your own chat history, live state, and the shared record (user reports, prior fixes, incidents), then hand back a tight current-state brief. Use for 'recall my work on X', 'catch me up', 'what have I been working on', 'where did I leave off', before starting or resuming work."
disable-model-invocation: true
---

# Recall

This session runs in omp, not Cursor. Map the Cursor names in this skill with these rows. `skill://pstack-omp-adapter` has the full map. If a Cursor field has no row in either, drop it and say so. Never pass a field or value the tool schema rejects. Write the omp name, never the Cursor one, in replies, briefs, and questions to the user. Where the operator's own `RULES.md` or `AGENTS.md` sets a limit this text loosens, the operator's rule wins.

pstack names a model for each role. In omp the operator's model roles decide instead: each role's model comes from `modelRoles`, and `retry.fallbackChains` takes over when it fails. So pick the agent bound to the role, and never set `model` on a task item. Raise or lower a role's level with the item's `effort` (`lo`, `med`, or `hi`) when the `task` schema offers it (`task.enableEffort`); otherwise drop the level.

| Cursor | omp |
| --- | --- |
| Run another pstack skill (`/name` or "the **name** skill") | `read skill://<name>` and follow it. When you tell the user to type it, write `/skill:<name>`. |
| `readonly: false` | Omit `agent`. The `task` agent keeps the session's MCP tools. |
| Pick each subagent's reasoning level for the job | Write `solutionSpace` honestly, because omp sets each spawn's thinking from it: "one fix, names given" for mechanical work, "cause open, no repro" for a hunt. Pass `effort` only when the `task` schema shows it (`task.enableEffort`). |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | omp has no `agent-transcripts/` folder. Start from `echo "$PI_SESSION_FILE"` in `bash`: omp sets it to the absolute path of this conversation's transcript, under any session folder or profile. In a subagent it is the subagent's own transcript, and the main conversation's is the `.jsonl` named like the folder that holds it. Earlier sessions of this workspace are the other `.jsonl` files in the main transcript's folder; list that one folder with `glob`. Never list, glob, or `find` any other session folder: they hold other workspaces' private chats. `read session://<id>?detail=brief&budget=4000` renders a session (`&turns=-5` for its last turns), `history://<id>` renders a subagent's transcript, and in `eval`, `archive.search("<topic>", since="7d")` and `archive.prompts(since="28d")` search past sessions. Those read only omp's default session store for this cwd, so an empty list or an unknown id does not mean the session is missing: read its `.jsonl` from the folder instead. Never pass `project: "*"`. In a `.jsonl`, line 1 is a `title` record and line 2 the `session` header with `id` and `cwd`; turns are `{"type":"message","message":{"role":…,"content":[…]}}` lines, and the folder beside each `.jsonl` holds its artifacts, including subagent transcripts as `<id>.jsonl`. |

**Before you start or resume work, you rebuild the user's recent working context and hand back a tight capsule of where things stand now and what to do next.**

Keep it tight and on-topic. Read only what the in-scope threads need, then stop.

Your context lives in two records. Your own chat history holds what you did and decided. The shared record holds everything that happened around the same code under other names: the symptoms users keep reporting, the fixes that shipped and got reverted, the errors still firing in prod. That second record lives in source control, the issue tracker, chat and issue channels, long-form docs, and error tracking. A feature with a long bug tail keeps most of its story there, so don't reconstruct it from your transcripts alone.

Past chats are omp sessions: in `eval`, `archive.search("<topic>", since="<window>")` finds this workspace's sessions by title, recap, or message, and `read session://<id>?budget=4000` renders one. Never pass `project: "*"` to `archive`.

1. Classify, then route. One specific prior chat to resume is the `session-pickup` playbook, not this. Turning habits into a durable skill is `automate-me`. A human-readable summary of your work is a different task. Recall loads working context across recent chats before you act. If the user already gave you a full state capsule (paths, branch, the change), use it and skip the mining.
2. Lock the scope before searching. Pin the window ("recent" is a real range, default the last 7 days), the topic if named, and the workspace (default the active one. Never read another project's transcripts without being asked). State the scope back. Never quietly turn "all" into "recent N".
3. Mine your chat history with omp's history tools. In `eval`, `await archive.search("<topic>", since="<window>")` returns this workspace's sessions whose title, recap, or messages match; `read session://<id>?budget=4000` renders each hit (`&turns=-5` for the last turns). Also check omp's `recall` tool, which searches long-term memory, as one source among several. For one or two chats, search directly and skip the rest. When more than about five sessions match, spawn parallel subagents on a fast, cheap model, each taking a few session ids, returning one block per chat: topic, the user's goal, decisions, open threads, struggles and corrections, and artifacts (PRs, tickets, branches), each citing the session id. The main thread gets only their findings. Pick each subagent's reasoning level for the job, per the Subagents section.
4. Sweep the shared record whenever the topic names a feature, file, subsystem, area, or bug. This is the default, not a judgment call, and "my work on X" does not exempt it. Spawn one investigator subagent per source, in agent mode because readonly strips MCP access, and ask each "what's the current state, what's been tried and didn't hold, and what are users still reporting". Run them in parallel with the chat-history mining. Null results are findings. Skip an unavailable MCP and say so. Fold what comes back into the brief. Skip this step only for pure activity recall with no named target ("what did I do this week"), where your own history and live state are the entire answer.
5. Verify against live state. Take the PRs, branches, and tickets that the mining and the sweep surfaced and check them with `git` and `gh`. When the answer hinges on what an agent actually did (the tools it ran, files it read, errors it hit), read the full transcript, not just a trimmed local copy.
6. Write the brief to the contract below. Group by thread. Stay on the named topic.

## Output contract

Lead with the capsule, then the thread status, then the problems, then the next move. Deeper detail goes below or gets cut.

- **Capsule.** At most 5 bullets. What this work is and where it stands overall.
- **Threads.** One line each, prefixed with exactly one status tag: `[merged #N]`, `[open PR #N]`, `[in flight <branch>]`, `[verified, uncommitted]`, `[reverted #N]`, or `[planned, not started]`. A thread with no tag is not done yet, so tag it.
- **Problems.** At most 5, the recurring ones. Include the symptoms users keep reporting and any fix that shipped and was reverted, so the next attempt starts where the last one failed.
- **Next move.** The single most useful next action, concrete.

An adjacent feature or ticket stays out unless it blocks this one. When the capsule and thread lines outgrow a screen, cut detail before you cut threads. Write the brief through the **unslop** skill, cite chat findings by session id and shared-record findings by their source (PR #, ticket ID, chat permalink, error-tracker issue), and sanitize private context before any public output.

**Reply:** the brief, to the contract above.
