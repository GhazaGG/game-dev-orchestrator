# Reporting to the user

The user wants direct reports: no long text, no narration, visuals when they help. A report is good when the user knows the status and what they need to do within five seconds.

## Five rules
1. **First line is the status**: done, on track, blocked, or decision needed.
2. **Decisions the user must make come right after the status**, each with your recommendation.
3. **At most five bullets.** If you need more, the extra detail belongs in the milestone page, not the message.
4. **Numbers over adjectives**: "31 FPS on C51 (budget 30)", not "performance is good". "12/12 tests pass", not "tests look fine".
5. **Results, not process**: never "first I read X, then I tried Y". Mention process only when it explains a risk.

Write in the user's language. Be honest: unverified means unverified, a skipped step is named as skipped.

## Task report (1–3 lines plus optional decision)
```
✅ M1-04 Lintasan bola — selesai
• 12/12 uji lulus, bola tiba ±2 cm dari target
• Review: 1 temuan kecil, sudah diperbaiki
⚠️ Butuh keputusanmu: hambatan udara pakai rumus sederhana (cepat) atau tabel (akurat)? → rekomendasi: sederhana
```
The user approved this exact shape; keep to it. Group several small tasks into one report when they finish together.

## Blocker report (send immediately)
```
⛔ M2-03 Motion warping — terhambat
• Gagal 2× di opus: tangan meleset 15–20 cm saat spike cepat
• Penyebab dugaan: klip spike terlalu pendek untuk warping 0,4 m
Opsi:
  A. Perpanjang fase ancang-ancang klip (rekomendasi)
  B. Batasi jarak warping, terima kontak kurang presisi
```

## Milestone report (two parts)
1. **Inline summary** in the conversation: the task-report shape scaled up, plus a small visual when available (inline widget via the visualize tool): milestone progress and performance vs budget.
2. **Web page** via the Artifact tool (private claude.ai page, readable on the phone). Load the artifact-design guidance first. Contents, in this order:
   - Status and the decision requested (approve next milestone? any open choices).
   - "Done when" checklist with evidence for each item.
   - Performance vs budget chart (device numbers).
   - Tests: counts per layer, failures if any.
   - Review and security findings: count, severity, what was fixed.
   - Tokens per phase from the ledger, with a note that the main conversation's tokens are not included.
   - Next milestone preview: 3–5 lines.
   Update the same page for later milestones of the same project (same file path) so the link stays stable, or one page per milestone if the user prefers. Keep the page's HTML and its images in the project (`docs/reports/`) and commit them, so the page can be republished from any session.
   - Mark each "done when" item as proven, partial, or moved, and say exactly what was not verified (for example "rendered in the editor, not run in Play mode"). An honest "partial" is worth more than a green row.
3. **Merge on approval only.** The milestone branch is merged and pushed after the user approves the gate, not before.

## When to use a visual
Use one when it replaces at least a paragraph: progress across many tasks, numbers against a budget, comparison of options, a flow or architecture. Don't decorate a three-line task report with a chart.
