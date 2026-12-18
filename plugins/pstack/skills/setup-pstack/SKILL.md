---
name: setup-pstack
description: Show which omp model role runs each pstack agent, move an agent to another role, and check the tools pstack's scripts need. Use for /skill:setup-pstack, "configure pstack models", "pstack budget", or changing which models pstack uses.
disable-model-invocation: true
---

# Setup pstack

pstack never picks a model. Each pstack job runs on an agent, each agent runs on one of the operator's omp model roles, and the role's model and fallback chain come from `modelRoles` and `retry.fallbackChains`. This skill shows that routing, moves an agent to another role on request, and checks the environment. It never edits `modelRoles`.

`<config>` is the active `config.yml`: `~/.omp/agent/config.yml`, or `~/.omp/profiles/<name>/agent/config.yml` under a named profile.

## Steps

### 1. Show the routing

`read cfg://modelRoles` and `cfg://task`, then show one table: each pstack job, the agent that runs it, the omp role that agent uses, and that role's model.

| Job | Agent | Role |
| --- | --- | --- |
| Code, prose, and judgment: feature, refactoring, bug-fix, perf-issue, hillclimb | `poteto-agent` | `task` |
| Trivial edits, swarm workers, verification | the default `task` agent | `task` |
| Read-only research | `pstack-readonly` | the session's model |
| Panel seats: arena runners and judges, interrogate reviewers | `pstack-seat-advisor`, `pstack-seat-plan`, `pstack-seat-slow` | `advisor`, `plan`, `slow` |

A `task.agentModelOverrides` entry for one of these agents replaces its role; show the replacement. Flag two panel seats whose models share a family, since a panel only helps when its seats disagree for different reasons.

### 2. Offer moves

Ask with `ask` whether to move any pstack agent to another role, the recommended answer preselected as "keep the routing". A move is a `task.agentModelOverrides` entry whose value is a role alias, such as `poteto-agent: "@plan"`, never a model id, so the role's fallback chain still applies. To change a model itself, the user edits their `modelRoles`.

### 3. Write

Keep every override already set and add the moves. Run `chezmoi source-path <config>` in `bash`.

- Exit 0, printing the source path: chezmoi manages the config. Write the merged map to `cfg://task/agentModelOverrides` for this session only, add the same entries to that source file keeping every `{{ … }}` directive, run `chezmoi diff <config>`, show it, and run `chezmoi apply <config>` once the user approves.
- A missing `chezmoi` or a non-zero exit: the config is unmanaged. Write the merged map to `cfg://task/agentModelOverrides/save`.

omp asks the user to approve each `cfg://` write. Under `omp -p`, or anywhere else without an interactive session, `cfg://` writes fail: print the entries and the commands for the user instead.

### 4. Check the environment

Last, even under `omp -p`, check what pstack's scripts need. Suggest each fix and name the skill that needs it. Never install or change anything.

`read cfg://shellPath`. Unset, omp runs its built-in shell, which has `rg`, `jq`, and coreutils in-process; Git Bash and other POSIX shells also work. Suggest unsetting a `shellPath` that names PowerShell or `cmd`, since the scripts are shell scripts.

Then in `bash`, run each tool below with `--version`, and suggest each one missing or too old:

- `poteto-mode` needs `git`, and `bun` for `watch-pr`.
- `statechart` needs Node 22.18 or later, or `bun`. Its TLC checks need `mise`, or Java 11 or later and `TLA2TOOLS` set to the path of `tla2tools.jar`.
- `pstack-skill-creator` needs Python 3.10 or later, and `uv`, which runs its validator with PyYAML without installing anything into Python. Suggest `uv` rather than a PyYAML install, and never `pip install --break-system-packages`.

### 5. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /skill:create-verification-skill." On yes, `read skill://create-verification-skill` and follow it. On no, move on without pushing.

### 6. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with /skill:create-formal-verification-skill." On yes, `read skill://create-formal-verification-skill` and follow it. On no, move on without pushing.
