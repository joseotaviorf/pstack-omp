# Set up pstack

In this page you install the plugin, see which omp model role runs each pstack agent, and run your first task. Setup is two commands plus a short conversation.

## Install the plugin

In a terminal, run:

```bash
omp plugin marketplace add joseotaviorf/pstack-omp
omp plugin install pstack@pstack-omp
```

To update later, run `omp plugin marketplace update pstack-omp`, then `omp plugin upgrade pstack@pstack-omp`. Then start a new session, or run `/reload keep` in an open one.

pstack for omp ships `deslop`, `control-cli`, `control-ui`, and `verify-this` itself, so there is nothing else to install.

## See which role runs each agent

Run:

```text
/skill:setup-pstack
```

[`/skill:setup-pstack`](../../skills/setup-pstack/SKILL.md) shows one routing table: each pstack role, the agent that runs it, the omp model role that agent uses, and that role's model. Code, prose, and judgment run on `poteto-agent` (the `task` role). Trivial mechanical edits, swarm workers, and verification run on omp's default `task` agent (also the `task` role). The review-panel seats run on `pstack-seat-advisor`, `pstack-seat-plan`, and `pstack-seat-slow` (the `advisor`, `plan`, and `slow` roles), and each seat's result names its model. When two seats share a model family, setup says so.

Setup writes no rule file and picks no models. Models come from your omp `modelRoles`, with their fallback chains. If you want an agent on a different role, setup offers the move and writes a `task.agentModelOverrides` entry naming the role alias, such as `poteto-agent: "@plan"`, never a model id, so the role's fallback chain still applies. To change a model itself, edit your `modelRoles` yourself; setup never touches them.

A rerun shows the current routing and keeps every override already set. Only move what you care about: an agent with no override keeps running on its own role's model.

## Accept the verification offers, or don't

At the end of setup, `/skill:setup-pstack` looks for a way to prove app behavior in your project, either a `verify-*` skill or an existing harness. If it finds neither, it offers once to generate one with [`/skill:create-verification-skill`](../../skills/create-verification-skill/SKILL.md).

Say yes and it writes `.omp/skills/verify-<app>/`, a project-local skill that teaches agents to drive your app the way a user does. It proves the skill works once before handing it over. Say no and setup moves on. You can run `/skill:create-verification-skill` yourself any time. [Verify and ship](./06-verify-and-ship.md#create-a-project-verification-skill) covers it in depth.

If you're new to pstack, say yes. An agent that can check its own work keeps going until the check passes. An agent that can't hands every result back to you to check by hand. Of everything in this guide, the verification skill pays off the most.

Then setup offers once to generate a formal verification skill with [`/skill:create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md), unless the project already has one. Tests check the cases someone thought to write. A formal verification skill checks one key property of your code, such as "a job never runs twice at once", in every case within a stated scope. Say yes when your code has concurrency, retries, a state machine, or a parser, where a bug is costly and tests rarely reach the case that breaks. Otherwise say no, and run it later if that changes. [Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) covers it.

After setup, overrides written to your config apply to new sessions.

## Keep the cost in check

pstack spends extra tokens on subagents and review panels. That's the price of the rigor. To spend fewer:

- Rerun `/skill:setup-pstack` and move a role to a cheaper omp role, or put a cheaper, faster model behind a role in your `modelRoles` yourself. A strong model in the main session with cheaper models behind the code roles is a good split.
- Ask a panel or arena for fewer attempts when the decision is cheap to reverse. Each attempt is one more worker.
- Save `/skill:poteto-mode` for work that needs rigor. A small, obvious edit doesn't.

## Run your first task

Pick something real but small, and describe it the way you'd describe it to a colleague:

```text
/skill:poteto-mode add a --json flag to this command. text output stays byte-identical. verify both.
```

Watch the todo list. Its first items are the matched playbook's steps copied in, the Feature playbook for this prompt.

From here you can type normal follow-ups. To keep poteto mode on for the whole session, type `/poteto-mode on` at the start: it stays active on every turn of the main session until you type `/poteto-mode off`. Sessions start with it off, and a plain `/skill:poteto-mode` applies to one message, then fades as the session moves on.

Next: [Route work through `/skill:poteto-mode`](./02-poteto-mode.md).
