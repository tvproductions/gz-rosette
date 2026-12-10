# Work

## Current design review

Resume `O-ENCYCLOPEDIA` in the [backlog](BACKLOG.md). Chapter 1’s extended pass
is ready for maintainer review. The book treats a base price as required, and
the companion record accepts a missing base price. Walk through that difference,
then use the Python fee example to check a valid zero, a standard fee, and an
unavailable quote. Agree on what Rosette should explain when a draft relies on
an invariant. Then revisit Chapter 2 section by section.
[Chapter 1 reading](docs/design/book-scope.md#chapter-1-pp-112) · [Python fee exercise](docs/adopters/method.md#try-the-judgment-on-a-fee-rule)

Review all ten chapters one at a time. Before combining sections, compare
each section and subsection with its source and companion material. Use
each pass to test the [working design](docs/adopters/design.md) in both
authoring and independent review. Explain the Python translation of
polymorphism by tracing what callers rely on. Explain what hexagonal
boundaries protect and where extra indirection makes a rule harder to find.
Bring each tradeoff back to the maintainer before settling the design.
[Reading method and sources](docs/design/book-scope.md)

On December 10, 2026, at 17:07 CST, local and remote `main` both pointed to
`6d99cd6`, the adopter guide checkpoint. Its macOS and Linux checks passed.
The Chapter 3 scorer patch is in `gz-mindload` at `5cd6d79`. It remains an
unreleased candidate, and Rosette’s scorer qualification is still deferred.
The Read the Docs proposal awaits a hosting decision. Rosette’s Python
workflows remain in design review.
[Rosette CI](https://github.com/tvproductions/gz-rosette/actions/runs/48594419334) · [Scorer finding](docs/design/gz-mindload-chapter-3.md) · [Hosting proposal](docs/design/ADR-0001-001-adopter-documentation-hosting.md)

<!-- gzlite:records:v1 work sha256=8a598027f6519670420cf47e1a0644ea5bfd23c4d8b86a12a81b23214f221bb2 -->
No records yet.
<!-- /gzlite:records:v1 work -->
