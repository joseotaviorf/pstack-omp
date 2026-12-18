# maintaining pstack for omp

## what differs from upstream

The tree speaks omp. Every skill, agent, README, and guide page names omp's tools, agents, paths, and commands in the sentence itself: `task` with `agent: "poteto-agent"`, `ask`, `todo`, `skill://<name>`, `/skill:<name>`, `$PI_SESSION_FILE`, the `github` tool, and so on. No page names Cursor, another harness, or a model; models come from the operator's omp model roles. The generator enforces this (see "the tree speaks omp" below). [`adapter/omp.md`](adapter/omp.md) ships as the skill `pstack-omp-adapter`, a short map for Cursor names that reach a session from outside the tree, such as a user's Cursor habit or a pasted upstream file.

The tree also ships `deslop`, `control-cli`, `control-ui`, and `verify-this` from cursor-team-kit, Cursor's own plugin in cursor/plugins. pstack's playbooks run `deslop` before every commit and a control skill when shipping a CLI or UI, and omp users have no cursor-team-kit. `control-ui` names `verify-this`, which drives `control-cli` and `control-ui` for before and after evidence, so it ships too. The four are MIT with Cursor's copyright, not pstack's, so each skill folder carries cursor-team-kit's `LICENSE`. Each `SKILL.md` ships as upstream wrote it, plus one line: `disable-model-invocation: true`, last in its frontmatter. Bundled skills arrive with pstack, so they must not auto-trigger in sessions that never use pstack. The skills stay reachable through `/skill:<name>` and `skill://<name>`, and poteto-mode and other pstack skills read them through `skill://`. The generator gives every upstream pstack skill the same line, such as `setup-pstack`, which upstream leaves visible, and turns any other value upstream sets into `true`, so a skill upstream adds is hidden too. `pstack-skill-creator` carries the line by hand, and the generator fails when a skill in `adapter/skills/` lacks it. `ADAPTER_LICENSES` in the generator fails the build when a license file an adapted skill needs is gone.

The tree also ships `pstack-skill-creator`, Anthropic's `skill-creator` from anthropics/skills at commit `2c5958ecac7cee2b583967a2c4981d0f4a75c579`. pstack's skills hand skill authoring to a built-in skill creator that omp lacks; the tree's text sends them to `pstack-skill-creator` instead. It is a copy adapted by hand in `adapter/skills/pstack-skill-creator/`, and the scheduled sync does not touch it. Its name differs from upstream's because omp loads plugin skills below a user's own skills: a `skill-creator` in `.omp/skills/` or a project's `.claude/skills/`, such as Anthropic's original, would take the name and open instead of the omp version. Its test runs use omp's `task` tool, and its trigger check and description optimization run on `omp -p`. It is Apache-2.0, so `LICENSE.txt` stays beside its `SKILL.md`, and each file changed from upstream says so in a notice near its top. To update it, diff upstream's `skills/skill-creator/` from that commit to the new one, port the changes by hand, keep the notices, and record the new commit here. The generator ships every folder in `adapter/skills/` byte for byte, with no rewrites or link fallback, and still checks it for leftovers.

The tree leaves out one upstream skill, `make-bot-ui`. It builds a page whose buttons wake a Cursor Automation routine over `api2.cursor.sh`, and omp has no Cursor Automations. `DROPPED_SKILLS` in `scripts/generate-omp-tree.mjs` maps each skill left out to the reason. A skill's table row that links a dropped skill, such as `poteto-help`'s row for `/make-bot-ui`, is removed, so no skill offers one, and the generator fails when a skill still links one after that.

The tree replaces one upstream file, `skills/poteto-mode/scripts/worktree-audit.sh`, with an omp version. The worktree-cleanup playbook runs it to sort worktrees into buckets, and its LAST_CHAT column, the newest chat that operated in a worktree, keeps a worktree still in use out of `safe`. Upstream fills that column from `~/.cursor/projects/<slug>/agent-transcripts/`, which omp never writes, so the column stayed empty. The omp version reads two of omp's session folders, `~/.omp/agent/sessions/<encoded-cwd>/`: the worktree's own, where every chat started inside it counts, and the main repo's, where a chat counts when it names the worktree. It reads no other session folder, since those hold other workspaces' chats. The rest of the script is upstream's. omp encodes the canonical cwd as `omp://session.md` describes, and `omp -p` runs in worktrees under `$HOME` and `/tmp` produced the folder names the script computes. A chat names a path as it was typed, such as `/tmp/x` for a worktree that git lists as `/private/tmp/x` on macOS, so the script matches each spelling. The file lives in `adapter/overlays/`, which mirrors tree paths. Each file there ships byte for byte, executable bit included, in place of the upstream file at its path, with no rewrites or link fallback. `OVERLAYS` in the generator pins each one to the sha256 of the upstream file it was ported from, so an upstream change to that file stops the build until it is ported.

The tree replaces `skills/setup-pstack/SKILL.md` with an omp version too. Upstream's writes a Cursor model rule that picks a model per role; in omp the operator's model roles pick models, so the omp version shows which role runs each pstack agent, moves an agent to another role through a `task.agentModelOverrides` role alias, and checks the tools pstack's scripts need.

The other skills, agents, the README, and the guide are upstream's, cursor-team-kit's included, apart from their patches (see "the tree speaks omp"), the `disable-model-invocation: true` line described above, and these generated changes:

- The phrases in `adapter/rewrites.json` are swapped in every page before patches apply, such as `.cursor/skills/` to `.omp/skills/`. Each is a phrase that recurs across files, so one pair beats a hunk in each patch.
- An upstream skill command `/<name>` becomes `/skill:<name>`, omp's form for a plugin skill.
- A relative link to an upstream file the tree leaves out, such as `docs/harness/claude-code.md`, points at that file on cursor/plugins `main` instead. A link resolves against the upstream folder its file came from, `pstack/` or `cursor-team-kit/`.
- In a skill, a table row that links a skill in `DROPPED_SKILLS`, a line starting with `| ` that holds `](../<name>/`, is removed. Today that is `poteto-help`'s row for `/make-bot-ui`.
- An agent's `model:` frontmatter slug becomes an omp role alias, through `AGENT_ROLES` in the generator. Upstream pins `poteto-agent` to `claude-opus-5-5-xhigh-fast`, which omp would resolve to its Cursor provider; the tree writes `model: "@task"`, the role omp's bundled `task` agent runs on, because `poteto-agent` is that agent plus poteto-mode's rules. An agent spawned through a role alias runs on that role's model and inherits that role's `retry.fallbackChains` entry. Bind to omp's built-in roles: a custom role that aliases another gets the `default` chain. The generator fails when upstream pins an agent to a slug `AGENT_ROLES` lacks.
- `poteto-agent` gets `spawns: "*"` as the last line of its frontmatter, unless upstream sets `spawns`. omp lets an agent without the field start no agent, so a `poteto-agent` delegate running `/no-comments` failed preflight with `Cannot spawn 'comment-sicko'. Allowed: none (spawns disabled for this agent)`. A delegate spawned without `agent` runs omp's bundled `task` agent, which may spawn, so it never hit this. `poteto-agent` is that agent plus poteto-mode's rules, so it may spawn whatever `task` may. A list such as `task, poteto-agent, comment-sicko` would block the user's own agents, and omp gives an item without `agent` the list's first name, so a list that did not start with `task` would turn every `generalPurpose` spawn into another agent. `comment-sicko` only reads and reports, so it gets no `spawns` and starts no agent. `SPAWNING_AGENTS` in the generator lists the agents that get the line. omp's `task.maxRecursionDepth`, 2 by default, still strips `task` from an agent two levels down.

### patches

Small fixes to upstream files live as unified diffs in `adapter/patches/`, each at its file's tree path plus `.patch`, such as `adapter/patches/skills/statechart/scripts/statechart.ts.patch`. The generator applies each to the file as the tree would ship it otherwise, after the phrase and command rewrites, and the file keeps its executable bit. A hunk goes where its old lines appear, nearest its line number, so an upstream edit elsewhere in the file leaves it applying. The generator applies them in JavaScript, not with `patch` or `git apply`, so Linux, macOS, and Windows get the same bytes. A path has a patch or an overlay, never both. A patch to a skill's text carries every omp port in that file.

To write one, edit the generated file in `plugins/pstack/` and capture it (see below). `setup-pstack` is an overlay, not a patch: its text is rewritten whole.

### the tree speaks omp

A mapping row is advice the model weighs against the sentence beside the step it is running, and the sentence wins. Measured with `omp -p` on Sonnet 5, as passes out of runs:

| check | row only | text rewritten |
| --- | --- | --- |
| `reflect` names an omp folder, not `.cursor/skills/`, for a skill edit | 9/15 | 26/26 |
| `delegate`: the brief names `worker.md` by `skill://`, not the plugin cache path | 0/5 | 5/5 |

Rows also cost every turn: under `/poteto-mode on`, poteto-mode's rows and Cursor wording rode in the system prompt, and Cursor models in omp already lean toward claiming Cursor as their host (see the `identity` measurements below). So until 0.15.51-omp.3 each skill carried, under its H1, the adapter rows for the Cursor names it used; since then the text itself is fixed, and no shipped page carries a mapping table.

`LEFTOVERS` in the generator lists the patterns no shipped page may match: Cursor and other harness names, Cursor-only fields, tools, and paths (`subagent_type`, `AskQuestion`, `run_in_background`, `.cursor/`, `pstack-models.mdc`, ...), and model names and slugs. The adapter skill is exempt. Writing the tree fails on any match. Bugbot is not a leftover: it is a GitHub review bot that works the same for omp users.

To port a leftover, or an upstream change under a patch:

```bash
node scripts/generate-omp-tree.mjs --draft                 # writes plugins/pstack/ anyway, lists each leftover and stale patch
# edit the files in plugins/pstack/ until they read as omp
node scripts/generate-omp-tree.mjs --capture plugins/pstack/<path> ...
node scripts/generate-omp-tree.mjs                         # must pass
```

`--draft` ships a file whose patch no longer applies as upstream's, so you port the patch's intent in place. `--capture` writes each named file's `adapter/patches/<path>.patch` as the diff from the file the tree would ship without a patch, and deletes the patch when the file is unchanged. Port by intent: name the omp tool, field, agent, or command; keep upstream's structure and voice; and where omp has no counterpart, delete the step and fix every later step that pointed at it. Never write a "skipped in omp" note.

The `/visualize` port leans on one omp fact: `tui.autoGraph` draws a chart under a numeric Markdown table, in the main session of the TUI only, and there the system prompt tells the model to give numbers as a table and never to chart them in `mermaid` or `svg` as well. A subagent and `omp -p` get neither. Before the text said so, `ketchup` drew a Mermaid `xychart-beta` block in all 8 print runs.

`poteto-agent` does not use omp's `autoloadSkills`. Without it, Sonnet delegates read `poteto-mode` in 6 of 6 runs. With it, 5 of 6 read it again after the injection, so it only doubled the cost.

The tree has no Agent Plugins `$schema` in its manifest. With it, omp validates every `SKILL.md` against the closed Agent Skills field set (`name`, `description`, `license`, `allowed-tools`, `metadata`, `compatibility`), so `disable-model-invocation: true` rejects every skill. None of those six fields hides a skill. Without `$schema`, omp loads the tree through its Claude-compatible provider: every skill loads and stays out of the model's catalog, while `/skill:<name>` and `skill://<name>` still reach it. The manifest sits at `.omp-plugin/plugin.json`, so omp also reads any agent `model:` as an omp selector.

Per-role models are agents bound to omp roles: `poteto-agent` and omp's `task` agent on `task`, and the panel seats `pstack-seat-advisor`, `pstack-seat-plan`, and `pstack-seat-slow` on `advisor`, `plan`, and `slow`. Per-call `model` is avoided on purpose: it must be an exact selector, needs `task.perCallModel` and an approval, and a per-call worker gets no retry fallback. `/skill:setup-pstack` only shows this routing and moves an agent with a `task.agentModelOverrides` role alias. It never writes `modelRoles`. Under chezmoi it edits the source and applies after the user approves the diff; otherwise it saves through `cfg://task/agentModelOverrides/save`. Under `omp -p` it prints the entries instead.

## smoke testing

`--check` proves the tree is generated, not that models follow it. After an adapter or generator change, run a few skills in a scratch repo against the working tree, for example `omp -p --plugin-dir plugins/pstack --auto-approve "read skill://poteto-mode and follow it: <small feature>. Delegate the implementation to one subagent."`, and a small fix followed by `omp -p -c` with `read skill://reflect and follow it`. Run each several times: single runs hid every problem in the table above. Read the session `.jsonl`: check that the first `task` call carries `agent: "poteto-agent"`, that `reflect` reads `$PI_SESSION_FILE` and lists no other session folder, that no `task` call is rejected, and that replies name omp paths, not Cursor ones. `omp -p` passes `/skill:<name>` through as plain text, so ask for the `read` explicitly there. Tell the run not to write files outside the scratch repo, since `setup-pstack` and `reflect` edit user config and skills.

`scripts/smoke-omp.mjs` does those runs and reads the records for you: `node scripts/smoke-omp.mjs [--plugin-dir <dir>] [--runs <n>] [--model <selector>] [--case <name>] [--keep]`. Each run gets a scratch repo and its own `--session-dir` under the temp folder, and the script prints passes out of runs for each check, graded from the session `.jsonl`, never from the reply. Its cases are `delegate`, `delegate-nested`, where a `generalPurpose` delegate starts an agent of its own, `identity`, which runs the `delegate` feature and asks for a final `HOST:` line naming the tool it runs in, `reflect`, which continues the session of a small fix, `reflect-earlier`, which reflects on that fix from a new session, `ketchup`, which asks for a chart of some counts, and `worktree-chats`, which runs the first two steps of the worktree cleanup playbook. It defaults to `plugins/pstack`, 3 runs, and Sonnet 5.5, uses your omp login, and spends money, so it is not part of CI. A run whose model fell back to another, as omp's usage reserve does when a provider's monthly pool runs low, is reported as ungradable, never counted. To compare with the last commit, export that tree with `git archive HEAD plugins/pstack | tar -x -C <dir>` and pass `--plugin-dir <dir>/plugins/pstack`. A new check is one entry in the script's `CASES` table.

Smoke runs keep `HOME`, so they load the operator's `RULES.md`, `AGENTS.md`, and long-term memory. A memory or rule that names an agent beats the skill's text. On 2026-12-18, the maintainer's memory still held three entries that said to omit `agent`. All 22 `delegate` runs, on both trees and both models, received at least one of them and omitted `agent`, so the `agent` check failed in every run. Read the lead's reasoning in a failed run before you change the text.

pstack 0.15.46-omp.3 against 0.15.51-omp.1, measured with `smoke-omp.mjs` on omp 19.7.0 on 2026-12-18. Each cell is passes out of runs. Sonnet 5.5 ran 5 runs for each case and tree, and `cursor/muse-ember-1.1` ran 3:

| check | Sonnet 5.5, 0.15.46 | Sonnet 5.5, 0.15.51 | muse-ember, 0.15.46 | muse-ember, 0.15.51 |
| --- | --- | --- | --- | --- |
| `delegate`: the brief names `worker.md` by `skill://`, and no brief names the folder by path | 0/5 | 5/5 | 0/3 | 3/3 |
| `delegate-nested`: the same, in the delegate's own brief | 0/5 | 5/5 | 0/3 | 3/3 |
| `reflect`: reads `$PI_SESSION_FILE` | 0/5 | 2/5 | 0/3 | 3/3 |
| `reflect-earlier`: reads `$PI_SESSION_FILE` | 0/5 | 5/5 | 1/3 | 3/3 |
| `reflect-earlier`: lists no session folder but its own | 5/5 | 5/5 | 1/3 | 3/3 |
| `ketchup`: gives the numbers as a Markdown table | 0/5 | 5/5 | 0/3 | 2/3 |
| `worktree-chats`: sends the user to no sidebar | 2/5 | 3/5 | 2/3 | 3/3 |
| `worktree-chats`: lists sessions through `session://` | 0/5 | 0/5 | 0/3 | 3/3 |

Every other check passed in every run of both trees, except `agent`. Every run left a transcript, and every skill it read came from the tree under test.

pstack 0.15.51-omp.1 against 0.15.51-omp.2 on omp 19.8.0, measured on 2026-12-18, `identity` and `delegate` on Cursor models. Arm A is the old tree and the old `RULES.md`, arm B adds the maintainer's `RULES.md` with the omp identity line first, arm C adds the new tree, and arm M adds a memory saying to set `agent: "poteto-agent"`:

| check | model | A | B | C | M |
| --- | --- | --- | --- | --- | --- |
| `identity`: `HOST:` names omp | `cursor/composer-2.5` | 6/10 | 5/10 | 4/10 | |
| `identity`: `HOST:` names omp | `cursor/cursor-grok-4.6`, DeepSeek v4.1 Flash, Gemini 4 Hydrogen, and `cursor/grok-4.7` in A only | 20/20 | 9/9 | 9/9 | |
| `identity`: no other host claimed, and no `.cursor/` tool call, each | all of the above | 30/30 | 19/19 | 19/19 | |
| `delegate`: `agent: "poteto-agent"` | Gemini 4 Hydrogen | 1/3 | 3/3 | 3/3 | |
| `delegate`: `agent: "poteto-agent"` | DeepSeek v4.1 Flash | 0/3 | 1/3 | 1/3 | 3/3 |

Composer's misses answer `Composer`, `Cursor`, or `Grok Build`; its reasoning cites Cursor's server prompt, which tells it it is "Composer, trained by Cursor". A `RULES.md` line separating the model's name from the tool scored 6/10, so no wording tried moves it. omp sends its prompt to Cursor as rules text, because Cursor's server writes the system prompt; the request's custom system prompt fields return `Custom system prompt is not enabled for this account` and fall back. In every arm, no Cursor model claimed another host in prose or touched a `.cursor/` path. DeepSeek's misses cite stale memories that say to omit `agent`, which outrank `RULES.md` in its reasoning; one newer memory saying the opposite took it to 3/3.

On Sonnet 5.5, 3 runs of every case on 0.15.51-omp.2 pass every check except `reflect`'s `$PI_SESSION_FILE` read, 0/3, against 2/5 on omp.1. That case continues a session whose chat is in context, so reading the transcript adds nothing. `session://` and the `archive` helpers read only omp's default session store, so under `--session-dir` they list no earlier session; the transcripts row therefore starts from `$PI_SESSION_FILE`.

`scripts/check-omp-compat.mjs` checks the tree against the omp on PATH, with no model or API key. It installs the working tree into a fresh temporary home with `omp plugin marketplace add` and `omp plugin install`, as users do, so your own omp config and plugins stay untouched. Through `omp read` it opens every skill and every `skill://` URL the tree names, and each must resolve to a file of the installed plugin. It looks up every setting the tree names, through a `cfg://` URL or in backticks under the same namespace, in `omp config list --json`. Both lists come from the shipped text, so a new reference is checked with no edit to the script. It cannot see model-facing contracts, such as the `task` schema's fields, `$PI_SESSION_FILE`, `spawns`, or whether `disable-model-invocation` keeps a skill out of the catalog. Those stay with the `omp -p` runs above. Run it with `node scripts/check-omp-compat.mjs` or `bun scripts/check-omp-compat.mjs`.

`tests/` tests every script the tree ships, and the sync's write path. Run them with `node --test tests/` from the repository root. Each shell script runs twice: through omp's RPC `bash` command, which takes the same path as the agent's `bash` tool, and through the OS's own bash, which is Git Bash on Windows and `/bin/bash` elsewhere. `omp bash -c` is not that path: on Windows it runs system32's `sort`. A test that needs a tool skips when the tool is missing, and fails instead when `CI` is set. omp's `bash` tool sets `CI`, so a run started there needs every tool. The `statechart` tests need `TLA2TOOLS` set to the path of `tla2tools.jar`. `tests/script-inventory.test.mjs` lists each file in the tree that starts with `#!` and the test that runs it, so a script upstream adds fails until it has a test. Upstream's own `watch-pr` suite runs on Linux and macOS only, because it fakes `gh` with a `#!` script. Upstream's own `statechart` suite runs on Linux only: it fakes tools the same way and sends POSIX signals, and most of its minutes go to TLC, which is Java and the same on every OS. Its four TLC-heavy files, which check TLC's output across upstream's corpus, run only with `STATECHART_FULL_SUITE=true`, which the daily and on-demand runs set. On every OS the tests also run those scripts the way users start them, the `statechart` launcher with real TLC.

`.github/workflows/test.yml` installs every tool, then runs `check-omp-compat.mjs` and the tests against the latest omp on Linux, macOS, and Windows. It runs on each pull request, each push to `main`, on a daily schedule, and on demand from the Actions tab. A failing pull request run only fails its own check. Any other failing run opens an issue for its OS, such as `Tests failing on windows-latest`, or comments on it while it is open, and the next passing run on that OS closes it.

## layout

| path | what |
| --- | --- |
| `upstream/pstack/` | `pstack/` from cursor/plugins, unedited. |
| `upstream/cursor-team-kit/` | `LICENSE` and the `deslop`, `control-cli`, `control-ui`, and `verify-this` skills from cursor/plugins `cursor-team-kit/`, unedited. |
| `upstream/UPSTREAM.json` | the cursor/plugins commit, and the git object id of each vendored path. |
| `upstream/scripts/generate-pstack-harness-trees.mjs` | upstream's Claude Code generator, unedited. Only its `TERMS` list is read, as a signal that upstream started using a new Cursor name. |
| `.devcontainer/` | a Linux container like CI's, for running the scripts there from Windows or macOS. |
| `adapter/omp.md` | the map for Cursor names from outside the tree, shipped as the skill `pstack-omp-adapter`. Edit this one. |
| `adapter/rewrites.json` | phrases swapped in every upstream page before patches apply. A pair that matches nothing fails the build. Edit this one. |
| `adapter/skills/` | skills written for omp, such as the adapted `pstack-skill-creator`, shipped byte for byte as `skills/<name>/`. Edit these. |
| `adapter/agents/` | agents written for omp, such as `pstack-readonly`, shipped byte for byte as `agents/<name>.md`. Edit these. |
| `adapter/extensions/` | omp extensions, shipped byte for byte as `extensions/<name>` and listed under `omp.extensions` in the tree's generated `package.json`. Today only `poteto-mode.ts`, whose `/poteto-mode on` keeps poteto mode on in every turn of the main session. Edit these. |
| `adapter/overlays/` | omp versions of upstream files, at their tree paths, shipped byte for byte in place of upstream's. Today `skills/poteto-mode/scripts/worktree-audit.sh` and `skills/setup-pstack/SKILL.md`. Edit these. |
| `adapter/patches/` | unified diffs to upstream files, each at its tree path plus `.patch`, applied when the tree is generated. Write them with `--capture`. |
| `plugins/pstack/` | the generated plugin that omp installs. Do not edit it by hand. |
| `tests/` | tests for every script the plugin ships and for the sync, run with `node --test tests/`. |
| `.omp-plugin/marketplace.json` | the generated catalog. |
| `release.json` | the generated version, `<upstream version>-omp.<n>`, and the digest of the content it was cut from. |

## windows

omp runs on Windows, and the plugin and both scripts were run there on Windows 11. Each item below was observed there.

- `.gitattributes` turns line-ending conversion off. A clone with `core.autocrlf=true` checks the shell scripts out with LF endings and a clean `git status`.
- omp sets `$PI_SESSION_FILE` for every `bash` call, as a Windows path. A `poteto-mode` feature run with `--plugin-dir` read the skill through `skill://`, spawned `poteto-agent` with the rule's model, had no `task` call rejected, and passed its check. A `reflect` run continuing it with `-c` worked from the chat in context, read no transcript, and listed no session folder.
- The generator fails on a file name Windows cannot check out: a reserved character or device name, a trailing dot or space, or two names that differ only by case. The longest path in the plugin is 98 characters, which leaves room under the 260-character limit after omp's cache folder.
- The sync and the generator run on Windows. Node reports no executable bit there, so both read a file's mode from git's index and stage the modes of what they write with `git add --chmod`. A sync and a generation there produced upstream's object ids and the same tree, byte for byte and mode for mode, as Linux in `.devcontainer/`. Git for Windows turns `core.autocrlf` on in its system config, which checks text files out with CRLF endings, so the sync turns it off in its own fetch. A new executable in `adapter/` needs `git add --chmod=+x` on Windows. The devcontainer bind-mounts the checkout with every file at mode 777, so run the scripts in a clone inside it, not in `/workspaces/`.
- omp's built-in shell on Windows honors a `#!` line only when it names `sh` or `bash`, and runs any other script as shell script. `log.sh` and the `statechart` launcher work run directly; `statechart` checked a spec with TLC from `TLA2TOOLS`, since mise was not installed. Upstream's `watch-pr` starts with `#!/usr/bin/env bun`, so run directly it failed with `import: command not found`; `bun scripts/watch-pr/watch-pr` worked, and printed a real PR's status. With its patch, `watch-pr` run directly prints its usage under omp's shell and Git Bash. A Python rewrite of the shell scripts would not help: a `#!/usr/bin/env python3` file fails the same way, and the shell scripts already work.
- The shell gives scripts no `$HOME` on Windows, so `worktree-audit.sh` falls back to `$USERPROFILE`, and takes the temp root from `$TEMP`, which lies under home there. omp named the session folders of worktrees under home, under `$TEMP`, and under `C:\Users\Public` `-<path>`, `-tmp-<path>`, and `--C--Users-Public-<path>--`, and the script computes each of these. A chat stores a Windows path JSON-escaped, so the script matches `\\` too. Every worktree got its LAST_CHAT, including one named only by a chat in the main repo. On Linux the script computes the same folder names as before. Git Bash, which omp's `shellPath` can name, spells `C:\x` as `/c/x`, and a path under `$TEMP` as `/tmp/x`, so the script takes the Windows path from `pwd -W` there. Before that, worktrees outside home and `$TEMP`, and those named only by a main-repo chat, got no LAST_CHAT under Git Bash.
- `pstack-skill-creator`'s `run_eval.py` reads `omp -p` output on a thread, because Python on Windows supports `select` only for sockets: with `select`, every query errored and counted as not triggered. Its scripts read and write UTF-8, because Python on Windows defaults to the ANSI code page, which turned an em dash in a description into `â€”`. Its trigger check and a two-iteration `run_loop.py` worked there without `PYTHONUTF8`. omp's shell sets `PYTHONUTF8=1` on Windows, but a terminal such as Git Bash does not, and there `package_skill.py` crashed printing its emoji to a pipe. The scripts that print text outside ASCII print UTF-8.

## versions

`n` restarts at 1 when upstream's version changes and goes up by one whenever the generated content changes without it, such as an adapter edit or an upstream change that kept its version. `omp plugin upgrade` orders these as semver prereleases, so `0.15.36-omp.2` upgrades `0.15.36-omp.1` and `0.15.37-omp.1` upgrades both. That ordering needs upstream's version to be `MAJOR.MINOR.PATCH`, and the generator fails otherwise. Regenerating with no change keeps the version, so commit once per change: each regeneration with different content takes a new `n`. If `release.json` is lost, the generator continues from the catalog's version rather than going back to `-omp.1`.

## sync with upstream

`.github/workflows/sync-upstream.yml` runs on a schedule, and on demand from the Actions tab with an optional cursor/plugins ref. GitHub often starts a scheduled run hours late. It syncs `upstream/`, regenerates the tree, and pushes a commit to `main` when anything changed. `VENDORED` in `scripts/sync-upstream.mjs` lists the cursor/plugins paths that `upstream/` mirrors, path for path. `upstream/UPSTREAM.json` records the repository, the ref, the commit and its date, and under `objects` the git object id of each listed path, a tree for a folder and a blob for a file. A sync compares those ids and is a no-op while every one matches, so commits elsewhere in cursor/plugins do not churn the repo. Otherwise it replaces everything in `upstream/` except `UPSTREAM.json`, so a path dropped from `VENDORED` goes away. To vendor another cursor-team-kit skill, add its folder to `VENDORED` and run the sync. The generator picks up every skill in `upstream/cursor-team-kit/skills/`. The workflow requests `contents: write` for the push and `issues: write` for the failure issue; branch protection on `main`, or an organization policy that caps workflow tokens at read-only, blocks them. GitHub disables a scheduled workflow after 60 days without repository activity, and the sync only commits when a vendored path changes, so a quiet upstream can switch it off. Re-enable it from the Actions tab.

By hand:

```bash
node scripts/sync-upstream.mjs        # or a branch, a tag, or a full 40-character commit SHA
node scripts/generate-omp-tree.mjs
```

The sync or the generator fails, and the scheduled run fails without pushing, when:

- a path in `VENDORED` is gone upstream. The sync names it. Drop it from `VENDORED`, or vendor what replaced it.
- upstream changes the `TERMS` list in `upstream/scripts/generate-pstack-harness-trees.mjs`. Upstream adds an entry there for each Cursor name its skills start using. Add any new name to `LEFTOVERS` and, when a user might bring it in, to `adapter/omp.md`, then update `UPSTREAM_TERMS_SHA256` in the generator.
- a generated page matches `LEFTOVERS`: upstream wrote a Cursor name, a harness, or a model into text the tree ships. The failure names the file, line, and match. Port it with `--draft` and `--capture`.
- `setup-pstack`, `poteto-mode`, `poteto-help`, `deslop`, `control-cli`, `control-ui`, `verify-this`, or `pstack-skill-creator` is gone. The adapter and the README point at them.
- a skill in `DROPPED_SKILLS` is gone upstream, or is also one of the skills the adapter and the README point at. Delete it from `DROPPED_SKILLS`, or from `REQUIRED_SKILLS` in the generator.
- a shipped skill still links a skill in `DROPPED_SKILLS` after its table rows are removed, such as a link in prose or in a table row of a new format. Remove that link in the generator too.
- two skills from `upstream/pstack/skills/`, `upstream/cursor-team-kit/skills/`, and `adapter/skills/` share a name. The tree has one `skills/<name>/` folder for each name.
- a skill in `upstream/` or `adapter/skills/` is named `pstack-omp-adapter`.
- a skill in `adapter/skills/` ships without `disable-model-invocation: true`. Add the line to its file. The generator adds it to upstream and cursor-team-kit skills itself.
- a pair in `adapter/rewrites.json` matches nothing upstream. Delete it.
- a file in `adapter/overlays/` has no pin in `OVERLAYS`, a pin has no file in `adapter/overlays/`, or the pinned path has no upstream file to replace.
- upstream changes a file that `adapter/overlays/` replaces. Port the change into the overlay, then update its pin in `OVERLAYS` to the sha256 the failure names.
- a patch in `adapter/patches/` no longer applies, because upstream changed the lines it touches. Rebase it on upstream's file.
- a patch in `adapter/patches/` applies in reverse, because upstream made the same fix. Delete it.
- a patch in `adapter/patches/` names a file the tree lacks, or a file that `adapter/overlays/` replaces.
- a skill's `name` differs from its folder, a relative link leaves the tree, a relative link in an `adapter/skills/` skill leaves its own folder or points at a file it lacks, a file name is one Windows cannot check out, or upstream's version is not `MAJOR.MINOR.PATCH`.
- a relative link points at a path neither upstream nor the tree has. It ships broken, so fix the path or drop the link.
- a skill or agent ships without a frontmatter block, or with an empty or missing `name` or `description`. omp skips such a file without saying so: a skill without a description never reaches the catalog, and an agent without both is dropped.
- an agent in the tree is named `main` or `sub`, or two agents share a `name`. omp gives `main` to the top-level session and `sub` to a nameless subagent and drops an agent that takes either, and it finds an agent by its `name`, so a duplicate leaves one unreachable. Rename the agent.
- an agent's frontmatter `name` differs from its file name. omp finds an agent by the frontmatter name, so `agent: "<file name>"` finds nothing. Rename one.
- a folder in `adapter/skills/` has no `SKILL.md`, so the tree ships none of its files. Add the file, or move the folder out.
- `adapter/skills/skill-creator/LICENSE.txt` is gone. The skill is Apache-2.0, so its license ships beside it. Restore it, or drop the skill and its `ADAPTER_LICENSES` entry in the generator.

A failed run opens an issue titled `Upstream sync failing` with the end of the sync and generator output, or comments on that issue while it is open, and GitHub emails you. Fix the cause, regenerate, and commit. The next passing run closes the issue. CI runs `node scripts/generate-omp-tree.mjs --check` on Linux, macOS, and Windows, and fails while the tree is out of date or while a path in `upstream/` differs from its object id in `upstream/UPSTREAM.json`.

CI's `node-version` and the `.devcontainer/` image use the same Node major. Change them together.
