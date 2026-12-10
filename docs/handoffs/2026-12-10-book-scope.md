# Rosette design handoff — December 10, 2026

This file preserves the December 10 checkpoint for reference. Use the
[current design review in WORK.md](../../WORK.md#current-design-review) to
resume Rosette’s work.

## Resume here

Resume `O-ENCYCLOPEDIA` in the [backlog](../../BACKLOG.md). The
[book scope notes](../design/book-scope.md) now cover Chapters 1–5. The
[Chapter 5 reading](../design/book-scope.md#chapter-5-pp-8394-and-appendix-a3)
asks what each expression of a rule makes visible and how its guarantees can
be checked. The [import outcome example](../adopters/expressiveness.md)
holds the Python data contract and runtime results steady while comparing
direct type tests and class patterns.

Apply the extended review to all ten chapters, one chapter at a time. Revisit
Chapters 1–5 before treating their current grouping as settled, and give
Chapters 6–10 the same treatment on their first pass. For each chapter, compare
the contents with the notes. Cover every section and subsection, including
examples, figures, limits, exercises, and companion material. From that evidence,
propose what Rosette should teach or do, trace it through a Python example,
and bring the tradeoffs and remaining choices to the developer. Then review
which sections can be combined in the guide and why they serve the same design
decision.

Chapter 1 has an extended pass ready for review. The notes distinguish the
book’s price invariant from what the companion record enforces. The Python
exercise shows how to carry a valid zero through authoring and review. After
reviewing that pass with the developer, take up Chapter 2.
[Chapter 1 notes](../design/book-scope.md#chapter-1-pp-112) · [Python fee exercise](../adopters/method.md#try-the-judgment-on-a-fee-rule)

Across the ten reviews, translate polymorphism by the caller’s contract and
track where the book recommends domain isolation or warns about the cost of
abstraction. Explain how both observations apply under the project’s adopted
rules. Return to Chapter 3’s small-project caution when reviewing Chapter 9’s
case for durability. [Architecture reading and project policy](../design/book-scope.md#read-architecture-for-both-durability-and-simplicity)

The developer asked to carry forward this commitment:

> Starting with Chapter 6, I’ll review and record every section and subsection in order. Once that pass is complete, I’ll propose combining sections that support the same design decision and preserve the evidence and limits from each.

Chapter 6, *Embracing purity with functional programming*, begins at printed
p. 95 and includes Appendix A.4. Compare which effects, ordering constraints,
or data changes are visible in each version of a transformation. Return to
the Chapter 3 and Chapter 5 cases for restraint when a pipeline hides a
decision or a side effect. Work one chapter at a time and bring the developer
the reasoning behind the revised approach.

Use the [working design](../adopters/design.md) to capture what the reading
changes about Rosette’s behavior. Bring each change back to the worked
authoring and review example. Record open choices and the evidence needed to
resolve them.

Use the [companion skills comparison](../design/companion-skills-fit.md)
when reading each chapter’s skill. Record what improves the developer’s
judgment, where an existing GZ tool or workflow already supplies the evidence,
and how the adopted project rules affect the choice. The first worked example
revisits Chapter 2’s extraction advice.

## Chapter 3 follow-through

- The [harness guidance](../adopters/simplicity.md#guide-an-agent-through-a-simplification)
  shows how current project docs and a focused simplification brief can steer
  an agent. In the booking example, the project’s test covers refusal priority.
  Rosette would explain why the revision fits the chosen practices and which
  evidence to inspect. Banas’s `/simplify` example illustrates the focused pass.
- GZ Lite’s current handoff records Rosette as a future onboarding option for
  projects whose maintainers choose it. Its role would be to explain the benefit
  and verify project-scoped discovery in the selected harness. Rosette supplies
  the coaching for authoring and review. Demonstrate both installed Python
  workflows before designing the onboarding mechanism.
  [GZ Lite onboarding handoff](https://github.com/tvproductions/gzlite/blob/main/docs/handoffs/2026-12-10-gzlite-0.20.2-release-handoff.md#optional-rosette-onboarding)
- The `gz-mindload` repository carries the `0.1.2` scorer correction.
  Keep the fix and its regression in that project. The wheel passed 42 pinned
  GZ Lite fixture cases. Use the scorer project’s release workflow and qualify
  the selected release for Rosette before depending on it.
  [Finding and verification](../design/gz-mindload-chapter-3.md)

## Adopter guide

The [adopter guide](../adopters/index.md) teaches from the completed reading
passes. Edit the Markdown in `docs/adopters/` to update both forms. The local
HTML build uses the MkDocs configuration at the repository root.

```bash
uvx --from mkdocs==1.6.1 mkdocs build --strict
```

Open `dist/docs/index.html` for the generated guide. It has its own navigation
and links between pages. The local preview uses the same source directory
proposed for public hosting. See
[ADR-0001, edition 001](../design/ADR-0001-001-adopter-documentation-hosting.md)
for the Read the Docs proposal.

## Direction from the developer

- Banas’s *The Art of Code* governs the design. Read the book section by section
  and use those observations to justify or revise the top-down scope. Use outside
  sources to refine concrete Python practices where the book leaves a translation
  to us. Preserve the rationale and limits alongside each practice.
- The primary use is directing an agent before it writes code and across revisions.
  The close second is coaching a human through their own code review. Human
  maintainers select taste sets, choose examples, and judge the resulting code.
- Rosette should coach developers through the decisions it makes. Show the
  evidence behind a recommendation, why it fits the case, and when another
  choice would fit better. The developer should be able to follow the decision,
  challenge it, and use the same reasoning to build or refine their own taste.
- Python comes first. Favor Astral and Pydantic where they fit and use
  `gz-mindload` for Python cognitive complexity evidence. Go follows the Python
  work. An interface, analyzer design, and initial taste set are open decisions.
- Thoroughness and fidelity to the book govern the pace. Completion requires a
  design the developer and agent agree on. The reading passes are checkpoints
  toward that agreement.

The [roadmap](../../ROADMAP.md) and [requirements](../../REQUIREMENTS.md) hold the
planning records. The [book’s companion repository](https://github.com/Cosjava/theArtOfCode)
is a source to study alongside the text. The root `The_Art_of_Code.pdf` is a local
licensed reference excluded by [`.gitignore`](../../.gitignore). A new checkout
needs lawful access to a copy of the book before continuing the close reading.
The developer chose to make the upstream public after confirming that the PDF
was excluded from Git. Keep the book local and use original examples and
source references in the tracked notes.

## Checkpoint and verification

The December 10 handoff checkpoint contains the Markdown adopter guide, its
MkDocs build settings, the Chapter 1 extended review, the first readings of
Chapters 2–5, and the companion-skills comparison. The local strict build
passed, including a check of local links and anchors in nine rendered pages.
Verify the synced revision and its hosted gate before resuming work:

```bash
git fetch origin main
git status --short --branch
git rev-list --left-right --count HEAD...origin/main
rosette_checkpoint=$(git rev-parse origin/main)
gh run list --branch main --event push --commit "$rosette_checkpoint"
```

The selected unpublished initial minor remains `0.1.0` in project metadata,
the lock, and the [release scope](../../RELEASES.md). Product acceptance still
requires both Python workflows and human evaluation. Hosted HTML is an open
decision under the [hosting proposal](../design/ADR-0001-001-adopter-documentation-hosting.md).

The project uses GZ Lite 0.20.0 in Lite mode and managed CPython 3.14.11.
Local uv 0.13.9 meets the supported floor of 0.13.5. The workflow selects
uv 0.13.13. The published `gz-mindload` version is `0.1.1`. The Git checkpoint
for `0.1.2` is a patch candidate and has its own release workflow. Rosette’s
scorer qualification remains **DEFERRED / measurement UNKNOWN**.
[Starter cognitive qualification policy](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/docs/engineering/cognitive-integration.md#starter-wide-qualification-deferral)

The [bootstrap and hook commands](../../README.md#local-verification) apply to this
pre-implementation tree. The bootstrap verifier reports product tests as
inapplicable, and the Ruff hooks skip when the tree has no Python files. Verify
the GZ Lite records with `uv run --locked gzlite records check --project .
--require-tracked` after creating or fetching the checkpoint.

At bootstrap, Codex CLI reported that the project config layer required a local
trust decision. Hosted verification is defined for macOS and Linux in
[the GitHub workflow](../../.github/workflows/verify-python.yml).
