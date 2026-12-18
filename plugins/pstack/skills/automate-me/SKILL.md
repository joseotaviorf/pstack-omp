---
name: automate-me
description: "Use for \"automate me\", \"create/update/refresh my -mode skill\", \"turn/capture my preferences or working style into a skill\", or wanting agents to follow how the user works. Mines past omp sessions for repeated work, then drafts or revises a personal -mode skill via pstack-skill-creator + unslop, optionally pulling fresh evidence from recent sessions."
disable-model-invocation: true
---

# Automate me

A guided flow for turning the user's working conventions into a skill agents will follow. The output is one `-mode` skill tailored to them (e.g. `jay-mode`, `priya-mode`).

This skill orchestrates three others: an inline mining pass (see step 1), the **pstack-skill-creator** skill, read with `read skill://pstack-skill-creator` (authoring), and the **unslop** skill (prose discipline). It sequences them. It doesn't replace them.

## Flow

### 0. Check for an existing skill

Look recursively for `.omp/skills/**/*-mode/SKILL.md` and `~/.omp/agent/skills/**/*-mode/SKILL.md` matching the user's handle. Mode skills can live in a personal category directory (`.omp/skills/<handle>/`), not only at the top level. If one exists, confirm intent with the `ask` tool (one HTML form; plain text under `omp -p` or in a subagent, where `ask` is absent), unless they already said "update my skill" or similar:

- Update the existing skill (default for repeat runs)
- Start fresh (rare, ask why before doing it)

Update mode changes the rest of the flow:
- Step 1 mines only history since the skill was last edited (`git log -1 --format=%cI <path>`).
- Step 2 asks what's changed or missing, not what to capture from zero.
- Step 4 edits the existing file in place. Preserve sections the user hasn't contradicted. Revise ones with new evidence. Add new sections only for genuinely new rules.

### 1. Mine their history

Locate past sessions before fanning out. `$PI_SESSION_FILE` is this conversation's transcript path. `read session://` lists this project's sessions, and `session://<id>` reads one (`?detail=brief`, `?budget=N`, `?turns=-5` for its last turns); in `eval`, the `archive` namespace searches past sessions, prompts, and tool calls. Stay in this project's scope: don't read other projects' sessions, and never search with `project: "*"`. If `session://` lists nothing or an id is unknown, that does not mean the session is missing (it reads only omp's default session store for this cwd): read its `.jsonl` from the folder beside `$PI_SESSION_FILE` instead, and never list any other session folder.

Survey recent sessions within that scope for recurring patterns, and for repeated work that could become automation. Run multiple parallel subagents across slices of history (e.g. last 2-4 weeks, split into 3 slices so each has enough material) in one `task` batch call, with shared background in `context` and each slice self-contained in its `task`. Pick each subagent's agent and `solutionSpace` for the job, per the Subagents section of the **poteto-mode** skill; never name a model. Each slice mining subagent reads the sessions the parent provides, looks for the signals below, and returns a short structured list of patterns it saw with evidence pointers. Default signals worth hunting:

- Response preferences (length, tone, format, "dumb it down" corrections)
- Delegation habits (subagents and which agent for which job, specialized workflows, parallelism, `solutionSpace`)
- Verification posture (what "done" means, unit tests vs live repro, reviewers)
- Code and prose discipline (style, principles cited, lint/format tools)
- Process conventions (worktrees, commits, PRs, review/merge tooling)
- Meta preferences (fixing skills mid-task, proposing new ones)

Cross-check across slices before elevating a signal. Patterns seen in 2+ slices are high-confidence. Lone signals are weak and usually get dropped.

### 2. Ask the user directly

Mining misses intent that hasn't come up yet. Use the `ask` tool (one HTML form: radio inputs for one-of, checkboxes for many-of, the recommended option preselected) rather than asking the user to type from scratch. Under `omp -p` or in a subagent `ask` is absent, so ask in plain text or put the question in your final answer.

Shape: one or two questions with 4-6 options each, checkboxes for category questions. Start broad ("Which areas matter most?"), then follow up on selected areas with specific options. After the structured rounds, one free-form question catches anything the options missed.

Don't dump 20 questions.

### 3. Cluster findings

Group the combined signals into sections. Common ones (use only what applies):

- **Response style**: length, tone, format.
- **Autonomy**: how much to do without asking, MCP tool use.
- **Understand first**: which skills to reach for when scoping or investigating a change.
- **Subagents**: default, parallelism, agent-to-task, specialized workflows.
- **Prose / code discipline**: principles, lint tools, style guides.
- **Review and verify**: repro posture, verification skills, live-testing tools.
- **Process**: git worktrees, commits, PRs, review/merge tooling.
- **Skills**: skill-authoring habits, fix-the-skill-first, proposing new skills.

The **poteto-mode** skill shows the shape. Read it for granularity. Don't copy its content. The user's rules are not the same as poteto-mode's.

For each cluster, also decide what form the automation takes, and say so in the draft:

- A **skill** when an agent must apply judgment or a workflow inside a session: a project skill in `.omp/skills/`, or a user skill in `~/.omp/agent/skills/`, opened with `read skill://<name>`.
- A **rule** when a short constraint applies on every turn: `AGENTS.md`, or `.omp/rules/<name>.md` with `alwaysApply: true` (user-wide in `~/.omp/agent/rules/`).
- A **script** when the repeated work is deterministic commands an agent or the user reruns.
- A **scheduled run** when it must happen unattended on a timer or event: a cron entry or a CI job that runs `omp -p "<prompt>"`, where the prompt states the goal and a check that can pass or fail. Never ask the user for a secret to wire one up; use the credentials the job already has, and stop and say what is missing if it has none.

### 4. Draft the skill

Use the **pstack-skill-creator** skill (`read skill://pstack-skill-creator`) to author the skill, for the clusters step 3 marked as skills; draft the rule, script, or scheduled run directly for the others. Placement:

- Path: preserve an existing mode skill's category. For a new mode, use `.omp/skills/<handle>/<handle>-mode/SKILL.md` when the repo has an established personal category for that handle. Otherwise default to `.omp/skills/<handle>-mode/SKILL.md` in the project (or `~/.omp/agent/skills/<handle>-mode/` if the user prefers a personal skill).
- Handle: the user's first name or chosen identifier.
- Frontmatter `description`: trigger on their name + `/<handle>-mode` + "work in their style", not on generic keywords like "write code" or "review PR".
- Frontmatter formatting: follow the **pstack-skill-creator** skill's YAML rules. Keep `description` as one YAML scalar. Quote it or use `description: >-` with indented continuation lines when punctuation or wrapping requires it.
- Frontmatter `disable-model-invocation: true` by default. Opt out only if the user explicitly wants their mode to apply on every turn.

### 5. Iterate on prose

Apply the **unslop** skill and the **pstack-skill-creator** skill's writing guidelines to every line.

Show the draft to the user and take feedback. Expect multiple iterations. Cut ruthlessly. A mode skill is not a manual.

### 6. Land it

For a project skill, rule, or scheduled-run definition: work in a worktree off main, commit only the lines you wrote (in `eval`, `d = await commit.draft()` then `await d.commit("subject", ["- body"])`, with `await d.only("glob")` to limit paths), and open a PR. Don't push to main directly. A user skill in `~/.omp/agent/skills/` needs no branch or PR; say where it landed.

## Guardrails

- **Don't overfit to one conversation.** A preference stated once and contradicted another time is noise. Require multiple instances before codifying it.
- **Don't be clever.** Restating other skills' contents, inventing metaphors, or writing "poetic" prose for an agent reader is cost without benefit. Keep it operational.
- **Reference, don't inline.** Other skills the user relies on should appear as `skill://<name>` references, not pasted excerpts. Same for any principle docs they maintain elsewhere.
- **Keep sections minimal.** Only add a section if the user has a specific, non-default rule there. "Communicate clearly" is not a section. "Short paragraphs. Tables when comparing options. Bullets only when items are genuinely parallel." is.
- **Name conventions generic.** Use "the user" or "the human" in imperatives, not the author's first name.
- **Don't force symmetry.** If a user has no process rules worth writing down, skip the Process section entirely.

## Evaluation

A `-mode` skill is subjective output. A **pstack-skill-creator**-style test/iterate benchmark loop isn't useful here. Vibe-check with the user: does it read like them? Did it miss anything? Then ship.

Run a description-optimization loop only if the skill's trigger accuracy turns out to be a problem in practice.

## When not to use

- User wants a task-specific skill (not working conventions): the **pstack-skill-creator** skill alone, no mining required.
- User wants to capture one narrow workflow (e.g. "how I write commit messages"). That's a regular skill, not a mode skill.

