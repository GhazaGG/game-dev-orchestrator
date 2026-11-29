# game-dev-orchestrator

A [Claude Code](https://claude.com/claude-code) skill that runs a solo game project like a small studio lead: from raw idea to research-validated spec, issue planning, subagent execution, cross review, real-device testing, security and asset-license checks, and short progress reports with milestone gates.

Works with **Unity** and **Godot**. Mobile-first, but nothing stops you using it for desktop.

## What it does

```
Discover → Research & validate → Spec → Plan (issues) → Execute
   → Cross review → Test → Security → Report → Milestone gate
```

- **Pre-production checklist**: IP check, scope split, ranked design pillars, locked constraints (engine, performance floor device, budget), biggest risk first, performance budget, roadmap with verifiable "done when" criteria.
- **Research with a validation matrix**: every claim that drives a decision gets a source and a verdict (matches / contradicts / unproven). Contradictions with the spec become blockers, not silent changes.
- **Issues**: GitHub Issues when the project has a GitHub remote, a local `docs/tasks.md` otherwise.
- **Dynamic model routing** for subagents: haiku for lookups and mechanical edits, sonnet for ordinary implementation, opus for architecture, core math, security and hard reviews. Escalates after two failures, de-escalates when a task turns out trivial.
- **Balanced parallelism**: 3–5 subagents at once, only for independent work.
- **Cross review**: the implementer never reviews its own work; reviewers get the diff and criteria, not the implementer's summary.
- **Layered testing**: unit → headless simulation → device build → performance budget → thermal session.
- **Security and compliance**: secrets and keystores, Android permissions, an asset license register.
- **Direct reports**: status first, decisions next, at most five bullets, numbers over adjectives. Milestone reports as a short inline summary plus a web page with evidence and token usage per phase.
- **Autonomy inside a milestone**: it stops only for uncovered design decisions, blockers and milestone gates, and always asks before outward-facing actions (push, repo creation, installs).

## Install

This repo is a Claude Code plugin and its own marketplace. In Claude Code 2.1.275 or later:

```
/plugin install game-dev-orchestrator --marketplace GhazaGG/game-dev-orchestrator
```

On older versions, add the marketplace first:

```
/plugin marketplace add GhazaGG/game-dev-orchestrator
/plugin install game-dev-orchestrator@ghazagg-plugins
```

It works best alongside the [superpowers](https://github.com/obra/superpowers) skills (`brainstorming`, `writing-plans`), which it calls for the conversational design and planning steps. Without them it still works from its own checklists.

## Use

Just talk about your game project: "let's plan a new game", "continue M1", "what's the progress?". The skill triggers on game planning, execution and progress requests.

## Files

| File | Purpose |
|---|---|
All skill files live in `skills/game-dev-orchestrator/`.

| File | Purpose |
|---|---|
| `SKILL.md` | Entry point: phase loop, autonomy rules, which reference to read when |
| `references/preproduction.md` | Idea → approved spec checklist |
| `references/research.md` | Research and validation matrix |
| `references/execution.md` | Environment preflight, issues, model routing, subagent briefs, token ledger |
| `references/quality.md` | Review, testing (Unity/Godot), device fallbacks, security, milestone gate |
| `references/reporting.md` | Report rules and templates |

Report examples are in Indonesian because that is the author's language; the skill writes reports in whatever language you use.

## Status

v0.1.0. Revised after its first real milestone on an Android game (see `CHANGELOG.md`); expect more revisions. Issues and PRs welcome.

## License

MIT
