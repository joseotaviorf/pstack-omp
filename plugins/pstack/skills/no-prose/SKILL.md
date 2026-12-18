---
name: no-prose
description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and prune remaining text by blinded ablation. Use for /no-prose."
disable-model-invocation: true
---

# No prose

This session runs in omp, not Cursor. Map the Cursor names in this skill with these rows. `skill://pstack-omp-adapter` has the full map. If a Cursor field has no row in either, drop it and say so. Never pass a field or value the tool schema rejects. Write the omp name, never the Cursor one, in replies, briefs, and questions to the user. Where the operator's own `RULES.md` or `AGENTS.md` sets a limit this text loosens, the operator's rule wins.

pstack names a model for each role. In omp the operator's model roles decide instead: each role's model comes from `modelRoles`, and `retry.fallbackChains` takes over when it fails. So pick the agent bound to the role, and never set `model` on a task item. Raise or lower a role's level with the item's `effort` (`lo`, `med`, or `hi`) when the `task` schema offers it (`task.enableEffort`); otherwise drop the level.

| Cursor | omp |
| --- | --- |
| Run another pstack skill (`/name` or "the **name** skill") | `read skill://<name>` and follow it. When you tell the user to type it, write `/skill:<name>`. |
| `claude-opus-5-5-xhigh-fast` or another `claude-` slug for code, prose, or judgment: the feature, refactoring, bug-fix, perf-issue, hillclimb, and judgment and prose roles | `agent: "poteto-agent"`. It runs on the `task` role, as omp's `task` agent does. |
| `claude-opus-5-5-high-fast` for trivial mechanical edits, swarm workers, or verification | Omit `agent`. The bundled `task` agent runs on the `task` role. |
| A panel seat: `claude-fable-5-2-high`, `claude-opus-5-5-high-fast`, and `gemini-4-neon-xhigh`, or any `gemini-`, `grok-`, or `gpt-` slug | One seat each with `agent: "pstack-seat-advisor"`, `"pstack-seat-plan"`, and `"pstack-seat-slow"`, which run on the `advisor`, `plan`, and `slow` roles. Each result names its model; when two seats share a model family, say so. Fable 5.2 outside a panel is `pstack-seat-advisor`, under the skill's same conditions. |
| The `pstack-models.mdc` rule, `~/.cursor/rules/pstack-models.mdc`, and its role lines | omp has no pstack model rule: the operator's `modelRoles` play its part, and a `task.agentModelOverrides` entry moves a pstack agent to another role. Skip every step that reads or checks the rule, such as the `# defaults: 3` notice. |
| Pick each subagent's reasoning level for the job | Write `solutionSpace` honestly, because omp sets each spawn's thinking from it: "one fix, names given" for mechanical work, "cause open, no repro" for a hunt. Pass `effort` only when the `task` schema shows it (`task.enableEffort`). |
| `.cursor/rules/*.mdc`, always-applied rules | `AGENTS.md`, or a `.omp/rules/<name>.md` rule with `alwaysApply: true`. User-wide rules go in `~/.omp/agent/rules/`. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | omp has no `agent-transcripts/` folder. Start from `echo "$PI_SESSION_FILE"` in `bash`: omp sets it to the absolute path of this conversation's transcript, under any session folder or profile. In a subagent it is the subagent's own transcript, and the main conversation's is the `.jsonl` named like the folder that holds it. Earlier sessions of this workspace are the other `.jsonl` files in the main transcript's folder; list that one folder with `glob`. Never list, glob, or `find` any other session folder: they hold other workspaces' private chats. `read session://<id>?detail=brief&budget=4000` renders a session (`&turns=-5` for its last turns), `history://<id>` renders a subagent's transcript, and in `eval`, `archive.search("<topic>", since="7d")` and `archive.prompts(since="28d")` search past sessions. Those read only omp's default session store for this cwd, so an empty list or an unknown id does not mean the session is missing: read its `.jsonl` from the folder instead. Never pass `project: "*"`. In a `.jsonl`, line 1 is a `title` record and line 2 the `session` header with `id` and `cwd`; turns are `{"type":"message","message":{"role":…,"content":[…]}}` lines, and the folder beside each `.jsonl` holds its artifacts, including subagent transcripts as `<id>.jsonl`. |

Audit unstructured agent-facing text in scope, replace enforceable rules with executable code, types, lints, or tests, and keep only prose that proves its value under blinded ablation.

Scope defaults to the repository root, or to the directories and files the caller names.

## 1. Inventory and classify

List every unstructured agent-facing file in scope, including `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/**`, `.omp/skills/**`, and architecture or spec docs. For multi-file audits, record each file's byte size and total bytes before and after edits. Classify each individual claim, not just whole files, into restates code or types, mechanically enforceable, or irreducible judgment call.

## 2. Enforce first and delete dead prose

Apply the **principle-encode-lessons-in-structure** skill before ablating any prose.

1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.
2. Convert remaining mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.
3. Never delete an operational, runtime, or security rule based on a speculative sketch for code you did not inspect or edit. Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.
4. Shrink always-on root files such as `AGENTS.md` and `CLAUDE.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or path-scoped rules instead of moving them into always-on root files.

If zero prose survives Step 2, or if you are reviewing a single short file whose only survivors are concise unencodable operational or policy guardrails, stop here and reply concisely without adding an ablation section or byte-count ceremony. When the caller only asked for an audit and pruned files across multiple docs, close with a brief next-step pointer to Step 3 for the surviving prose instead of padding the reply with an unrun plan.

## 3. Run a blinded ablation eval on surviving prose

Follow the [Eval playbook](../poteto-mode/playbooks/eval.md) of the **poteto-mode** skill for blinding and grading hygiene whenever surviving prose remains to justify.

1. Pick 1 or 2 representative real tasks from the repository, each with an objective rubric and automated stress or probe tests.
2. Pre-register the prune rule before running any arm. For example, drop the larger text set unless its median beats the smaller set by at least 2 points with no probe regressions.
3. Run 3 fresh isolated replicates per condition on clean commits that differ only in the text under test:
   - Condition A has the full current instructions and skills.
   - Condition B has domain-only instructions.
   - Condition C has minimal root instructions only, with zero skills and zero extra docs.
4. Audit every run's raw transcript for actual file opens and leaks. Distinguish files the agent actually opened from files merely sitting in the system prompt, and flag any cross-condition read of git history, sibling branches, or other runs.
5. Grade blinded diffs and built artifacts only. Strip branch names, commit SHAs, and agent notes before grading. Score with automated probe tests plus a separate judge model from another vendor, counterbalancing order for pairwise comparisons.

## 4. Report, prune by the rule, and encode failures

1. Report the scorecard across Conditions A, B, and C with medians, replicate spreads, probe pass rates, and byte sizes before and after.
2. List every doc and skill that was never opened, every leak or blinding defect found in transcripts or artifacts, and every case where extra text helped or hurt.
3. Delete every doc, rule, or skill that fails the pre-registered prune rule. Never rationalize keeping prose that missed the bar.
4. Convert every recurring failure mode seen across replicates into a test, type, or lint instead of adding new prose.
