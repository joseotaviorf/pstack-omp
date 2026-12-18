### Opening a PR

Invoked at the end of every other playbook.

Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits. Run the `deslop` skill (`read skill://deslop` and follow it; pstack ships it, so there is nothing to install) over the diff before commit.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`.

Stack follow-ups by base branch. Open PRs ready: on GitHub use the `github` tool's `pr_create` with `draft: false` (and `pr_update` with `draft: false` to mark an existing PR ready); without the tool, use `gh pr create` without `--draft`. Opening a PR does not start a babysit.
