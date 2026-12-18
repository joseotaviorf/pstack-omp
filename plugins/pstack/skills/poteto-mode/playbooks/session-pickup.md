### Session pickup

**You own the resume point. Read the prior trail, don't redo it.**

1. Locate the prior trail. In `eval`, `await archive.search("<topic>")` finds this workspace's past sessions by title, recap, or message (never pass `project: "*"`); `read session://` lists them newest first. Read one with `read session://<id>?detail=brief&budget=4000` (`&turns=-5` for its last messages), then scan back for the decision points. A subagent's transcript is `history://<id>`. A link to a prior spawn's `agent://<id>` or its `history://<id>`, or a pushed branch or PR (`read pr://<n>`), also locates a trail. If the id is unknown, `echo "$PI_SESSION_FILE"` in `bash` names this conversation's transcript; the sibling `.jsonl` files in its folder are this workspace's earlier sessions — read only that folder, never another workspace's. The rendered view compacts the transcript in the read itself, so no subagent needs to parse it.
2. Reconstruct operational state. The branch and worktree, what already landed (`git log`, `git diff` against the base), the open `todo` items, the decisions made. The prior trail is authoritative input. Resist the bias to re-derive it.
3. Diff done vs pending. Compare what shipped against what was planned, name the resume point, do not re-run the prior repro or redo completed work. A "let me verify from scratch" pass means you're treating the trail as untrustworthy when it's authoritative.
4. Route the remaining work to the matching playbook and pick the verdict: continue the execution, ship a finished recommendation, ratify or override a prior conclusion, or postmortem a failed run. The pickup playbook ends here. The routed playbook owns the rest.
5. Verify the inherited claims against the original goal on the real artifact (the **principle-prove-it-works** skill). A passing prior self-report is not the proof.

**Reply:** where the prior agent stopped, what you inherited vs redid (ideally nothing redone), the resume point, and the outcome.
