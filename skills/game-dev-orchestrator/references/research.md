# Research and validation

Research exists to stop the project from being built on guesses. Do it when a spec decision or a tuning number depends on a fact you don't know with certainty: real-world statistics, device specs, engine capabilities, license terms, technique references.

## Running research
- Split into independent questions and run them as parallel subagents (Haiku or Sonnet, see routing). Each brief states the exact question, what a good answer contains, and that every claim needs a source URL.
- Prefer primary sources: official docs, vendor spec sheets, federation statistics, license pages, peer-reviewed or league data. Forums and blogs only as leads, never as the only source.
- Use the installed web tools (firecrawl skills, WebSearch) as available. For library or engine behavior, check docs and issue trackers rather than memory.

## Validation matrix
Every finding that affects a decision goes into a table:

| Claim | Source | Verdict | Effect on spec |
|---|---|---|---|
| Pro men's side-out rate is ~X% | link | matches / contradicts / unproven | tuning target for balance test |

Verdicts:
- **matches**: the spec stands.
- **contradicts**: the approach or number in the spec is wrong. This is a blocker report to the user with options; don't silently change an approved spec.
- **unproven**: no good source found. Say so, choose a conservative default, and mark it in the spec as a tuning value.

Store the matrix in the spec's appendix or `docs/research/<topic>.md` and link it from the spec.

## Validating an approach
Before committing to a technical approach (e.g. "analytic ball flight plus motion warping"), check: has this been done in shipped games or documented talks, does the engine support the pieces natively, what are the known pitfalls. One paragraph with sources is enough; the aim is to catch a dead end before the code exists.
