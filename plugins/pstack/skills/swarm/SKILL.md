---
name: swarm
description: "Fan out N parallel workers, drain them, and return one report. Use for /skill:swarm, 'swarm this', or parallel coverage, races, gauntlets, and exploration."
disable-model-invocation: true
---

# Swarm

## Start

Open the todo list (`todo` with `op: "init"`), one entry per phase below, before launching anything.

1. Frame
2. Fan out
3. Aggregate
4. Report

## Phase A: Frame

1. State the done predicate and the artifact or report the swarm must return.
2. Choose the shape. Partition into slices, race N workers on identical briefs, or mix both. For a race or mixed shape, declare `first pass`, `rank all`, or `best-of` before spawning.
3. Pick each worker's agent by lane: omit `agent` for the default `task` agent on mechanical slices, verification, and measurement; `poteto-agent` for lanes needing code, prose, or judgment; one `pstack-seat-*` agent per arm for a distinct-model race (`pstack-seat-advisor`, `pstack-seat-plan`, or `pstack-seat-slow`, each bound to its role). For a race, name each arm's agent up front. If a named agent is unavailable, run that lane without `agent` and say so. Write `solutionSpace` honestly for each worker (omp sets thinking from it), per the Subagents section of the **poteto-mode** skill.
4. Give each worker its own writable output when it writes. When workers verify or measure commits, each brief names the exact SHAs. A measurement brief also names the method (sample count, what one sample is, order). The worker records both in its result.

## Phase B: Fan out

Spawn all N workers in one `task` call with `wake: "all"`, each item naming its step 3 agent. Use `isolated: true` when the `task` schema offers it for a worker that writes, else the worker's own worktree or output path from step 4. A worker that needs access to something on the user's computer runs here without isolation.

When a worker must start from a non-default pushed branch, tell it to check out that branch first.

Every brief stands alone. Include the goal, scope, exact slice or race arm, how to verify, and what to report. Reports use `PASS`, `ISSUES`, or `BLOCKED` with evidence. A worker that can prove a defect reports `ISSUES` and lists every issue it can prove, not only the first.

If a worker drops out, proceed with N-1 and note it.

## Phase C: Aggregate

Read the terminal results. Drop a result that does not record the SHAs and method its brief names, and respawn that worker once. After a second miss, record a gap. A gap does not count as a pass. For coverage, every required slice needs a result. For a race, apply the selection rule declared up front. Use first pass, rank all, or best-of. Do not paste raw worker dumps.

## Phase D: Report

Return one consolidated in-chat report with a result table, issue one-liners, gaps or dropouts, and the race rule when used.
