# Pre-production: from idea to approved spec

The spec must settle every item below before execution starts. Ask the user one question at a time, multiple choice with your recommendation first. Many answers already exist in the project folder or memory; check before asking.

## 1. Context
- Read existing projects and memory: which engine and version does the user already know, which test device do they own, which conventions do they follow. Reusing a known engine version saves a reinstall and a learning curve.
- Check for an existing folder or prior spec for this idea.

## 2. IP check
Inspiration from an existing game, anime or film is fine: genre, mechanics, tone, play style. Characters, names, art, music, levels and recognizable look must be original. Say this once, early, and design around it.

## 3. Scope split
If the idea contains several independent systems (match engine, management layer, career mode, story, multiplayer), split it into sub-projects and order them. Spec only the first one in depth; the rest get one line in the roadmap and their own spec later.

## 4. Pillars
Find the 2–4 things that make this game this game, ranked. The top pillar often comes out of the user's follow-up questions rather than the first prompt; listen for "the more important thing is…". Every later trade-off is judged against the pillars.

## 5. Constraints to lock
| Constraint | How to settle it |
|---|---|
| Platform | Which first; others explicitly out of scope |
| Engine | Prefer one the user already knows. Choose by the project's biggest risk (e.g. animation tooling), not by general popularity |
| Performance floor | The user's real test device. Look up its chip and GPU core count; classify it honestly (a "4 GB phone" with a single-core GPU is a low-end GPU) |
| Budget | Free vs paid. If free, every tool and asset choice must respect it |
| Definitions | Pin down vague words like "realistic", "smooth", "deep" with a concrete example from the user |
| Control scheme / camera | Decide early; they shape architecture |

## 6. Biggest risk first
Name the single riskiest thing (often animation, netcode, performance or content volume). Choose an approach that fits the constraints, and schedule a test of it in the earliest milestone that can test it.

## 7. Architecture defaults
These defaults have worked; deviate only with a reason:
- **Simulation separate from presentation.** Game logic in plain code with no engine dependency (Unity: an assembly with `noEngineReferences: true`; Godot: plain GDScript/C# classes without scene dependencies). It emits events; the view plays them.
- **Deterministic with a seed**, so any bug can be replayed exactly.
- **Headless mode** for fast simulation and balance testing (thousands of runs compared against real-world statistics).
- **Data in plain files** (JSON) that the simulation reads.
- **Analytic motion over physics engines** where the outcome is decided by rules (ball flights, projectiles): cheaper and exactly controllable.

## 8. Performance budget
Derive a table from the floor device: frame time target, draw calls, on-screen triangles, texture memory, total RAM. Add a "low" graphics mode that is planned, not improvised. Require a device build from the very first milestone and a thermal test (one full play session) before any milestone touching rendering is accepted.

## 9. Roadmap
Milestones in order of risk, each with a concrete "done when" a third person could verify. Typical shape: M0 setup and device build, M1 core simulation headless, M2 vertical slice on device, then features, then meta layers with their own specs.

## 10. Spec document
Write to `docs/superpowers/specs/<YYYY-MM-DD>-<topic>-design.md`. Sections: summary and pillars, decisions table, rules/mechanics, architecture, core systems, presentation, performance budget, roadmap, out of scope, risks with mitigations. Then self-review it for placeholders, contradictions and ambiguity, and ask the user to read it. Mark any number that still needs research explicitly as such rather than inventing it.
