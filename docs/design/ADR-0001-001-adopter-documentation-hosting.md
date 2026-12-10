---
id: ADR-0001
title: Adopter documentation hosting
revision: 1
state:
decision_date:
revision_date: 2026-12-10
approved_by:
approved_revision:
approval_ref:
---

# Adopter documentation hosting proposal, edition 1

## Scope and context

Readers need a browser URL where they can review Rosette’s developing practices.
The guide uses Markdown in `docs/adopters/` as its source. MkDocs renders that
source as the browsable guide. The book reading and design discussions stay
in their repository locations. The licensed book remains a local reference.

GZKit builds Markdown using MkDocs for Read the Docs and GitHub Pages. It
publishes from releases because its documentation describes released software.
Rosette has an unpublished initial release and needs a review site while its
design is still taking shape. On December 10, GitHub reported Pages disabled
for Rosette, and a lookup for the Rosette project slug on Read the Docs
returned 404.
[GZKit Read the Docs build](https://github.com/tvproductions/gzkit/blob/d564f333470fed739a1d40c1bc593270fc0a5c64/.readthedocs.yaml)
[GZKit GitHub Pages workflow](https://github.com/tvproductions/gzkit/blob/d5db67090b763d3b4bf346c06fbeef2e129544a9/.github/workflows/docs.yml)

## Alternatives

| Approach | Consequence |
| --- | --- |
| Read the Docs tracks the project’s `main` branch | Readers get a stable review URL now. At release time the maintainer can decide when to expose versioned release guides. The maintainer owns the connected Read the Docs project and its integration settings. |
| GitHub Actions publishes to GitHub Pages | The build and hosted preview remain within GitHub. Rosette needs a deployed workflow and Pages settings. It would need an additional convention to give readers guides for different releases. |
| Local HTML and repository Markdown | Maintainers can use the preview immediately. Each reader needs a checkout or a copy of the generated HTML to review it. |

[Read the Docs build customization](https://docs.readthedocs.com/platform/stable/build-customization.html)
[GitHub Pages workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

## Proposed decision

Host the public adopter guide on Read the Docs. Use `latest` from `main`
while the project is in development. Continue using one Markdown source, the
MkDocs build with its built-in Read the Docs theme, and the existing isolated
output directory for local review. Build only `docs/adopters/` for the public
site.

Use a dedicated `docs` group and the repository’s uv lock for the hosted
build. The Read the Docs job runs the same strict MkDocs build and places the
generated files in its HTML output directory. The repository maintainer owns
the project association and the public version settings. Add a GitHub Pages
mirror only when it serves a separate distribution need.

## Consequences and confirmation

Updates to the guide on `main` can appear publicly before release, so the
guide identifies this version as a work in development. The maintainer can
revisit the default version when the first release has a corresponding guide.
Publication requires importing the repository and confirming its settings on
Read the Docs.

Verify a strict locked build. Check that it contains the pages in the guide
navigation, preserves their relative links, and contains no project handoffs, licensed
references, or unreviewed source material. Confirm the `latest` URL serves
the intended revision after the service builds it.

## Approval and history

Edition 001 records the proposal for maintainer review. The hosting and build
configuration depend on approval of this edition under the
[GZ Lite architectural decision policy](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/docs/engineering/architectural-decisions.md).
