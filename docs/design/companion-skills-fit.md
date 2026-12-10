# Fit of the companion skills with GZ code-quality workflows

Rosette’s guidance comes from Sandrine Banas’s *The Art of Code*. A project’s
adopted rules and tools establish what a change must satisfy. Rosette can
coach a developer through a decision using both. The developer should be
able to explain what they would do in the next case and why.

## Where the existing tools already help

| Surface | What it already supplies | What Rosette can add |
| --- | --- | --- |
| GZKit `gz complexity guide` | Authoring hints from Lizard’s per-function cyclomatic scores in the advise band. | Show whether a proposed change makes a domain step visible to a reader and what navigation it adds. |
| GZKit `gz complexity advise` | Threshold-crossing diagnoses, code locations, and suggested moves tied to project doctrine. | Work through a proposed move on a concrete caller and explain when retaining or inlining the code serves the reader better. |
| GZKit `gz validate --complexity-ceiling` | A configured cyclomatic ceiling using Lizard and an optional cognitive ceiling using `gz-mindload`. The cyclomatic ceiling is shared with Ruff C901’s configuration, while the tools can count different things. The advisor also has its own threshold table. | Cite the specific result, scope, and authority. A passing ceiling and an advisor hint can coexist. Preserve the meaning of each. |
| GZ Lite Python verification | Routine Ruff, ty, and unittest. Deeper analysis at adoption, release, and on demand includes Ruff C901, Lizard, class cohesion, and project-defined import contracts. Cognitive acceptance depends on qualification of the actual scorer and consumer. | Use an applicable result as evidence. Treat unavailable measurements as unknown and read the caller, extracted function, and affected boundaries. |
| gz-skills review and idiomatic-pattern workflows | Evidence-backed change review and scoped pattern diagnosis or application under project policy. | Coach the author or reviewer on the tradeoff with a contrasting example they can use to refine their judgment. |

The GZKit comparison uses commit `4aa6553f93796977febb4e4afa97db0ec4f13f9f`.
The GZ Lite comparison uses Rosette’s adopted 0.20.0 revision. The table
describes those observed surfaces. For a particular change, read the
project’s active configuration and use its own commands and verdicts.
[GZKit authoring guide](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/docs/user/manpages/complexity-guide.md)
[GZKit complexity advisor](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/docs/user/manpages/complexity-advise.md)
[GZKit ceiling implementation](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/src/gzkit/governance/trust_audits/complexity_ceiling.py)
[Pinned GZ Lite Python policy](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/docs/engineering/python.md)
[Pinned gz-skills workflow mapping](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/docs/gz-skills-python.md)

Check what a tool actually reports before interpreting a field name. GZKit’s
corpus documentation records a case where a field named `cohesion_lcom4`
holds a cohesion percentage whose higher values mean more cohesion. GZ Lite
asks maintainers to read class cohesion in the context of actual
responsibilities. Either way, a class score alone says little about moving
an eligibility check into a function.
[GZKit cohesion measurement note](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/docs/governance/complexity/distilled-characteristics-2026-10-22.md#metric-cohesion_lcom4)

## Chapter 2 and extraction

Keep Banas’s plot, meaningful steps, levels of detail, and audit of the
reader’s route through the code. The companion skill’s chunk budgets, call
hierarchy, ordering, and wrapper rules are prompt instructions that can
make an agent’s choices discussable. The book also gives examples where an
orchestrator can call a simple action directly. The skill itself urges the
agent to avoid unnecessary indirection and keep a clear caller intact. Use
the budgets and levels to ask where a reader loses the story.
[Chapter 2](https://livebook.manning.com/book/the-art-of-code/chapter-2)
[Pinned Narrative Code skill](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/.agents/skills/narrative-code/SKILL.md)

GZKit’s simplicity rule counsels against abstraction for single-use code.
Its architecture rules also keep dependencies and effects at the boundaries
that own them. Where those rules apply, compare flattening or clarifying
the caller before suggesting a new abstraction. Where the project permits
a named helper, show the reader what decision its name exposes and which
callers, effects, or imports it would change. A smaller caller score can
support the explanation. The score gives no evidence that a new layer or
dependency belongs there.
[GZKit project guidance](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/AGENTS.md)
[GZKit architecture rule](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/.gzkit/rules/hexagonal-architecture.md)

In the [trial-export example](../adopters/narrative.md#compare-an-extraction),
all three forms agreed on eligible and ineligible exports, expiry at the
cutoff, and empty input. The GZKit guide and advisor reported the same Lizard
score for the nested and flattened callers. The cognitive score dropped
after flattening, then dropped by one more at the caller after extraction.
That final point appeared in the helper. The numbers give the developer
something specific to inspect in the code. The choice turns on whether
readers understand eligibility better from the visible condition or from a
domain-specific name.

When two pieces of advice disagree, first identify whether each is a project
rule, a tool finding, or a judgment about the draft. Show the conflict at the
affected code and follow the governing rule. If changing the rule is worth
considering, bring the tradeoff and evidence to the maintainer. This carries
GZ Lite’s practice of naming the boundary, consequence, and alternative into
Rosette’s coaching.
[GZ Lite guidance on departures](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/docs/engineering/application-foundations.md#warnings-and-informed-departures)

## Companion skills to carry forward

| Companion skill | Fit to examine as the reading progresses |
| --- | --- |
| Narrative Code | Use plot, named responsibilities, and a readable call path. Compare extraction with project scope, simplicity, architecture, and the active quality checks. |
| Clarity of Intent | Use explicit data contracts and meaningful invariants. Compare naming, an ordinary value carrier, and boundary validation before proposing new types. GZKit’s decision to keep Ruff’s positional-argument rule while exempting its total-argument rule is a concrete reason to test whether a new parameter object earns its place. |
| Expressiveness | Use project fluency and the supported runtime to guide alternatives. Use ty or actual behavior to verify the claimed benefit wherever applicable. |
| Functional Programming | Read with Chapter 6. Compare purity and effect isolation with Python idiom and the adopted boundaries before recommending a pipeline. |
| Failure Handling | Read with Chapter 7. Check the project’s expected failure model and where its rules permit translation, recovery, and logging. |
| Sustainability | Read with Chapter 8. Identify which observations belong to the guide and which existing tools or workload measurements can substantiate a claim. |
| Architecture Review | Read with Chapter 9. Compare the companion’s cohesion, coupling, contract, and durability questions with GZ architecture guidance and existing assessment workflows. |

[Pinned companion skills](https://github.com/Cosjava/theArtOfCode/tree/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/.agents/skills)
[GZKit Ruff configuration](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/pyproject.toml)

For each skill, keep the source revision, the idea we take from it, the
Python case that tests it, and the limit or conflicting rule visible.
The book chapter remains the source for how the advice fits in the rosette.
Manning’s eBook terms permit attributed reuse of supplementary code files.
The book’s “About the code” section points to the companion repository, and
the checked revision carries no explicit license for the Markdown prompts.
Confirm the terms for those prompt files if we want to distribute their text.
For the guide, cite the sources and write original explanations and examples.
[Manning source-code terms](https://www.manning.com/source-code)
[Manning eBook license, §4](https://www.manning.com/ebook-license)
