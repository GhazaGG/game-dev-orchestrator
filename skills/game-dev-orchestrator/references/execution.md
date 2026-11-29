# Planning and execution

## Environment preflight (start of every milestone)
Check the toolchain before the first task, so a missing piece surfaces as one early blocker instead of a stall halfway through. Run these in parallel; each is a quick command:
- Engine: the spec's exact editor version is installed and can open the project in batchmode.
- Platform support: the target's build module is installed for that editor (Unity: `Editor/Data/PlaybackEngines/AndroidPlayer` with `SDK`, `NDK`, `OpenJDK`; Godot: export templates and Android SDK path).
- Device: `adb devices -l` lists the floor device, if the milestone has a device "done when".
- Test runner: one empty or existing test run passes headless.
- Repo: `git status` clean, `gh auth status` ok when a GitHub remote exists.
Collect everything missing into a single blocker report with the fix for each item. Items that need the user's hands (a phone, an install approval) go first so they can run in the background while you work on what is unblocked.

## Where issues live
Check `git remote get-url origin`.
- **GitHub remote exists**: use GitHub Issues (prefer `gh-axi`, fall back to `gh`). One issue per task, a label per milestone (`M1`), and a status label (`todo`, `doing`, `review`, `done`, `blocked`). Creating issues is planning inside the user's own repo and needs no extra confirmation; creating the repo or pushing does.
- **No remote, or not a git repo**: use `docs/tasks.md` in the project, one table per milestone. Only the orchestrator edits this file; subagents report back and you update it.

```markdown
## M1 — Simulasi rally
| ID | Task | Model | Status | Done when |
|---|---|---|---|---|
| M1-01 | Rally state machine | sonnet | done | rally ends correctly for all 6 end conditions, tests pass |
```

## Issue template
Each task carries: goal in one sentence, files or area it touches, "done when" (verifiable), dependencies, suggested model. Size tasks so one subagent can finish one in a single run; if a task needs more than one sitting, split it.

## Model routing
Pick the cheapest model that will reliably get the task right. The Agent tool's `model` parameter selects it.

| Task type | Model |
|---|---|
| Locate code, read docs, list files, mechanical edits, simple data entry, web lookups | haiku |
| Ordinary implementation, tests, refactors with clear scope, standard research synthesis | sonnet |
| Architecture, core simulation math, tricky concurrency or determinism, security review, review of core systems, anything that failed twice on sonnet | opus |

Dynamic rules:
- **Escalate** when a task fails its "done when" twice on the same model: haiku → sonnet → opus.
- **Blocker** when it still fails twice on opus: stop and send a blocker report.
- **De-escalate** when a task turns out mechanical (the brief shrank to a few obvious edits): drop a level for it and similar tasks.
- Note the model used in the task row so the pattern is visible in the milestone report.

## Doing it yourself
Small tasks that depend on each other in sequence (project setup, a config change followed by the build that verifies it) are cheaper to implement directly than to brief a subagent for each. Do them inline and write `inline` in the Model column. Two rules still hold: review always goes to a different agent, and anything the routing table marks opus (security, core math) still goes to opus.

## Parallelism
At most 3–5 subagents at once. Run in parallel only what is independent: research questions, review angles, separate test suites, tasks touching disjoint files. Agents that write code into overlapping files run one at a time; if two writers must run together, give them `isolation: "worktree"`.

## Subagent brief
The brief is all the subagent knows. Include:
1. The goal and the "done when" criteria, verbatim from the issue.
2. Paths to the spec section and files it should read (point, don't paste).
3. Constraints: engine and version, simulation must not reference the engine, free-only, performance budget if relevant.
4. What to return: a short summary, files changed, test results, anything it could not do. Ask it not to claim success without running the tests.

## Token ledger
When a subagent finishes, its notification includes `total_tokens`. Append a row to `docs/reports/ledger.md`:

```markdown
| Date | Milestone | Phase | Task | Model | Tokens |
```

Phases: research, plan, implement, review, test, security, report. The main conversation's own tokens are not in these notifications; say so in reports rather than guessing.

## Execute loop per task
1. Mark the task `doing`.
2. Spawn the implementer with the brief.
3. Check the returned result against "done when" yourself (run the tests, read the diff). A subagent's report is a claim, not proof.
4. Send to cross review (`quality.md`). Fix findings, again by a subagent if non-trivial.
5. Mark `done`, send a task report (`reporting.md`), next task.
