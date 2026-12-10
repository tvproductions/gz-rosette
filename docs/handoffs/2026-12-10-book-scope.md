# Rosette design handoff — December 10, 2026

## Resume here

Resume `O-ENCYCLOPEDIA` in the [backlog](../../BACKLOG.md). Chapters 1 and 2 have
a first section-by-section reading in the [book scope notes](../design/book-scope.md).
Open Chapter 3, *The complex art of simplicity*, at printed p. 38. Work through
the chapter’s sections, examples, table of complexity-reduction techniques, six
simplicity levers, and appendix exercise. Record what Banas actually asks the
developer to notice or do, when the approach helps, and where she advises restraint.
Then use those observations to confirm or revise the working map of the book.

A good next result is a Chapter 3 entry that shows where a cognitive complexity
measurement helps and where a developer must choose among the other simplicity
levers. Revisit Chapters 1 and 2 where that distinction changes an earlier
interpretation. Continue the same treatment through Chapters 4–10 before turning
the provisional scope into a specification. Bring consequential choices about
scope, public interfaces, or authority back to the developer for a decision.

## Direction from the developer

- Banas’s *The Art of Code* governs the design. Read the book section by section
  and use those observations to justify or revise the top-down scope. Use outside
  sources to refine concrete Python practices where the book leaves a translation
  to us. Preserve the rationale and limits alongside each practice.
- The primary use is directing an agent before it writes code and across revisions.
  The close second is coaching a human through their own code review. Human
  maintainers select taste sets, choose examples, and judge the resulting code.
- Python comes first. Favor Astral and Pydantic where they fit and use
  `gz-mindload` for Python cognitive complexity evidence. Go follows the Python
  work. An interface, analyzer design, and initial taste set are open decisions.

The [roadmap](../../ROADMAP.md) and [requirements](../../REQUIREMENTS.md) hold the
planning records. The [book’s companion repository](https://github.com/Cosjava/theArtOfCode)
is a source to study alongside the text. The root `The_Art_of_Code.pdf` is a local
licensed reference excluded by [`.gitignore`](../../.gitignore). A new checkout
needs lawful access to a copy of the book before continuing the close reading.
The developer chose to make the upstream public after confirming that the PDF
was excluded from Git. Keep the book local and use original examples and
source references in the tracked notes.

## Checkpoint and verification

At 13:46 UTC on December 10, local `main` was at bootstrap commit `218f43e` before
the reading and handoff checkpoint. The checkout had no remote, and GitHub’s
authenticated lookup for `tvproductions/gz-rosette` returned 404. Recheck the
current remote and tracking state when resuming.

The project uses GZ Lite 0.20.0 in Lite mode and managed CPython 3.14.11.
The [bootstrap and hook commands](../../README.md#local-verification) apply to this
pre-implementation tree. The bootstrap verifier reports product tests as
inapplicable, and the Ruff hooks skip when the tree has no Python files. Verify
the GZ Lite records with `uv run --locked gzlite records check --project .
--require-tracked` after creating or fetching the checkpoint.

Codex CLI reported the project config layer requires a local trust decision.
Hosted verification is defined for macOS and Linux in
[the GitHub workflow](../../.github/workflows/verify-python.yml). Check results
against the exact pushed commit once the repository is available.
