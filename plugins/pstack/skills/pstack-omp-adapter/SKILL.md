---
name: pstack-omp-adapter
description: Maps a Cursor name to omp when one reaches the session from outside pstack's own text, such as a user's Cursor habit, a pasted upstream pstack file, or a github.com/cursor/plugins link.
---

# Cursor names in omp

pstack for omp already speaks omp: its skills, agents, and guide name omp tools, agents, and paths. Use this map only when a Cursor name reaches the session from outside that text, such as a user's habit, a pasted upstream pstack file, or a link to `github.com/cursor/plugins`. Answer in the omp form; never echo the Cursor one.

The operator's own `RULES.md` and `AGENTS.md` win over pstack where they are stricter, such as on commits, merges, production writes, pull request format, or model choice.

## Tools and commands

| Cursor | omp |
| --- | --- |
| `Task`, a subagent | `task`, batch shape `{ context, tasks: [{ agent, name, task, solutionSpace }] }`. Spawns run in the background on their own; `wait` only when blocked. Resume or steer one with `write agent://<id>`. |
| `AskQuestion` | `ask`, one HTML form. Absent in subagents and `omp -p`: ask in plain text. |
| A todolist | `todo`, `op: "init"`. |
| `/name` for a pstack skill | `/skill:<name>`; as the model, `read skill://<name>`. |
| `/create-skill`, the built-in create-skill skill | `skill://pstack-skill-creator`. |
| Plan Mode | omp's plan mode: `/plan` or Alt+Shift+P. |
| `/visualize` | A Markdown table, or a `mermaid` or `svg` block. |
| `/loop` | omp's `/loop [count\|duration] [--while\|--until '<command>'] [prompt]`, typed by the user in an interactive session. `/goal <objective>` sets a goal. |
| A Custom Mode, such as keeping poteto mode on | `/poteto-mode on`, until `/poteto-mode off`. |
| The sidebar's pinned or active chats | `read session://`; the user pins with `/pin`. |
| `cursor-team-kit` skills: `deslop`, `control-cli`, `control-ui`, `verify-this` | Shipped by pstack for omp: `read skill://<name>`. |

## Subagent fields

| Cursor | omp |
| --- | --- |
| `subagent_type: generalPurpose`, `auto`, `inherit-parent` | Omit `agent`: the default `task` agent runs on the `task` role. |
| `subagent_type: "poteto-agent"` or `"comment-sicko"` | `agent: "poteto-agent"` or `agent: "comment-sicko"`. |
| `readonly: true` | `agent: "pstack-readonly"`. |
| `environment: "cloud"`, a cloud agent, a Project worker, `cloud_base_branch` | `isolated: true` when the `task` schema offers it, else `git worktree add` and the path in the brief; name the branch to check out. |
| `run_in_background`, `file_attachments` | Drop the flag; list paths in the brief, long material in `local://<name>.md`. |
| A model slug, `pstack-models.mdc` | Never name a model. Pick the agent bound to the role: `poteto-agent` (`task`), the default `task` agent (`task`), and the panel seats `pstack-seat-advisor`, `pstack-seat-plan`, `pstack-seat-slow` (`advisor`, `plan`, `slow`). `/skill:setup-pstack` shows and moves the routing. |

## Paths and features

| Cursor | omp |
| --- | --- |
| `~/.cursor/skills/`, `.cursor/skills/` | `~/.omp/agent/skills/`, `.omp/skills/`. |
| `.cursor/rules/*.mdc` | `AGENTS.md`, or `.omp/rules/<name>.md` with `alwaysApply: true`; user-wide in `~/.omp/agent/rules/`. |
| `~/.cursor/plugins/`, `/add-plugin`, `/plugin install` | `omp plugin marketplace add joseotaviorf/pstack-omp`, `omp plugin install pstack@pstack-omp`; update with `omp plugin marketplace update pstack-omp` and `omp plugin upgrade pstack@pstack-omp`. `read skill://<name>` prints a skill's real path. |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | The local copy: `read skill://<name>/<path>`, or the plugin's `README.md` and `docs/guide/`. |
| `agent-transcripts/`, the transcript path in the system prompt | `$PI_SESSION_FILE`; `read session://` and `session://<id>`; `history://<id>` for a subagent; `eval`'s `archive` across projects. |
| The root agent's store | `local://<name>.md`, shared by every subagent. |
| Cursor Automations, routines, webhooks | A cron or CI job running `omp -p`. |
| Bugbot | Bugbot is a GitHub review bot and works the same here: triage its threads with `read pr://<n>` and the `github` tool's `pr_comment_reply` and `pr_thread_resolve`. |
