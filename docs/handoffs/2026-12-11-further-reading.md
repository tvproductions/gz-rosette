# Rosette design handoff — December 11, 2026

Resume `O-ENCYCLOPEDIA` with the maintainer’s review of Chapter 1. The extended
pass is ready. Compare the book’s required base price with what the companion
record actually permits. Use the Python fee exercise to trace a waived fee of
zero, a standard fee, and an unavailable quote. Agree on what Rosette should
show when a draft relies on an invariant, then revisit Chapter 2 in section
order.
[Current design review](../../WORK.md#current-design-review) ·
[Chapter 1 notes](../design/book-scope.md#chapter-1-pp-112) ·
[Python fee exercise](../adopters/method.md#try-the-judgment-on-a-fee-rule)

## Decisions from this session

- The README points to ten books for further reading. Sandrine Banas’s
  *The Art of Code* governs the design. Use the additional books to investigate
  specific cases and record the passage, rationale, scope, and limits of any
  proposed practice. Maintainers decide what to adopt.
  [Further reading](../design/further-reading.md)
- Four candidate practices connect authoring and independent review. Keep the
  rule easy to trace, make contracts and effects visible at their boundaries,
  keep tidyings independently reviewable, and check local examples before
  repeating them. Ask the author and reviewer of the fee exercise to point to
  the rule, who supplies the quote, and the tests they relied on. Compare where
  each had to guess. This trial is pending. Skills can ask the questions and
  explain the tradeoffs. Tools can supply locations, diffs, measurements, and
  test results for the maintainer to assess.
  [Four-pillar checklist](../design/further-reading.md#four-pillars-for-authoring-and-review)

Continue through the ten chapters one at a time, covering sections,
subsections, examples, limits, exercises, and companion material. Use each
pass to test the working design in both Python workflows before grouping
sections that support the same decision. The December 10 handoff preserves the
longer reading plan, including the first pass through Chapters 6–10.
[Reading plan](2026-12-10-book-scope.md#resume-here) ·
[Working design](../adopters/design.md)

## Open decisions and verification

- The initial `0.1.0` release is unpublished. Acceptance requires both workflows
  through an installed Python artifact and maintainer review. The Read the Docs
  hosting proposal awaits a decision.
  [Release scope](../../RELEASES.md) ·
  [Hosting proposal](../design/ADR-0001-001-adopter-documentation-hosting.md)
- On December 11, Rosette’s GZ Lite pin was `0.20.0` and upstream had released
  `0.21.0`. Evaluate an update in a maintenance pass. The published
  `gz-mindload` release was `0.1.1`. Rosette’s scorer qualification remains
  **DEFERRED / measurement UNKNOWN** pending qualification of the selected
  release and evidence from the actual consumer.
  [GZ Lite 0.21.0](https://github.com/tvproductions/gzlite/releases/tag/v0.21.0) ·
  [Scorer release](https://github.com/tvproductions/gz-mindload/releases/tag/v0.1.1) ·
  [Scorer findings](../design/gz-mindload-chapter-3.md)

Run the [local verification commands](../../README.md#local-verification).
For a clean checkout of the checkpoint, also verify the tracked GZ Lite
records and look up the macOS and Linux run for the exact commit.

```bash
uv run --locked gzlite records check --project . --require-tracked
git fetch origin main
git rev-list --left-right --count HEAD...origin/main
gh run list --branch main --event push --commit "$(git rev-parse HEAD)"
```
