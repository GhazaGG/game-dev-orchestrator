# Changelog

## 0.1.0 — 2026-11-29

First release, packaged as a Claude Code plugin with its own marketplace.

- Phase loop from idea to milestone gate: pre-production checklist, research validation matrix, issues (GitHub or local), dynamic model routing, cross review, layered testing, security and license checks, direct reports.
- Lessons from the first real milestone (Unity 6 Android project):
  - Environment preflight at the start of every milestone.
  - Small sequential tasks may be done inline; review still goes to another agent.
  - Unity: install modules only on Hub-managed editors, run Hub CLI and first IL2CPP builds in the background, Unity 6 `.gitignore` entries, CPU/GPU frame timing to see headroom under a frame cap.
  - Device fallbacks: wireless adb, manual install with an on-screen overlay, or a deferred device test recorded as an issue.
  - Windows: write JSON without a BOM and validate after each edit.
  - Milestone page committed to the project, partial items marked honestly, merge only after approval.
