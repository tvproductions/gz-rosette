# How we derive guidance

Rosette starts with Sandrine Banas’s *The Art of Code*. Each proposed practice
should identify the passage or companion example behind it, the problem it
helps with, and a situation where applying it could make the change harder
to read or maintain. Python tools and language references help when we need
to translate a specific example.
[Book and companion resources](https://www.manning.com/books/the-art-of-code)

## Read the example in both directions

1. Identify what the author changes and the behavior she preserves. In the
   pricing example in §1.2, the rule chooses a discounted price when present
   and otherwise uses the base price.
2. Ask what the change makes easier to see. The revised code makes the
   meaning of an absent value visible and keeps the final price selection
   distinct from the steps used to reach it.
3. Try the proposed practice on an original Python case. Consider a
   reservation fee that can be waived. Compare a direct `None` check with a
   more explicit representation. Include a waived fee of zero, a booking
   charged its standard fee, and a case where the fee data is unavailable.
4. Take the result back to the book. Banas allows a direct check when an
   abstraction would obscure the rule. In Python, a direct check can show
   the difference between zero and absence without introducing another
   type. An explicit representation earns its place if it clarifies a
   distinction callers actually use.
[Banas, §1.2](https://livebook.manning.com/book/the-art-of-code/chapter-1)
[Python 3.14 truth value testing](https://docs.python.org/3.14/library/stdtypes.html#truth-value-testing)

## Try the judgment on a fee rule

A reservation fee quote always includes the standard fee in cents. A waiver
sets the override to zero. If the quote is unavailable, the caller must wait
for a quote before collecting a fee.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class FeeQuote:
    standard_cents: int
    override_cents: int | None = None


def fee_to_collect(quote: FeeQuote | None) -> int | None:
    if quote is None:
        return None
    if quote.override_cents is None:
        return quote.standard_cents
    return quote.override_cents


assert fee_to_collect(FeeQuote(1200, override_cents=0)) == 0
assert fee_to_collect(FeeQuote(1200)) == 1200
assert fee_to_collect(None) is None
```

In an authoring brief, show the agent the zero-fee case before it drafts the
fallback. In review, trace `quote.override_cents or quote.standard_cents`
with that same quote. It collects 1200 because Python treats zero as false.
Keep the direct `None` check while absence has one meaning. If a caller must
respond differently to an unconfigured fee and a failed lookup, give those
outcomes distinct representations. In a project using ports and adapters,
the handler can fetch the quote through the application’s port. The fee rule
works with the supplied value and can be tested independently of the store.
[Python truth value testing](https://docs.python.org/3.14/library/stdtypes.html#truth-value-testing)

## Learn from a recommendation

Rosette should make a concrete recommendation when the available evidence
supports one. It should show what it noticed, why it chose that approach for
this case, and which plausible alternative it considered. A small comparison
can show what would make the alternative the better choice. The developer can
then accept the reasoning, correct an assumption, or try the same judgment on
another change.

Before drafting, write down the outcome you want, the cases a draft must
preserve, and the guidance you are choosing to try. State what you expect the
guidance to make clearer. When reviewing, point to a code location and the
contract, test, measurement, or example that supports your assessment. For a
review without an authoring brief, begin with the available contract and mark
which assumptions still need an answer.

A Rosette taste set is a collection of practices a maintainer chooses for a
project. When a nearby example conflicts with a chosen practice, inspect what
the existing callers rely on and what each approach makes easier. Ask the
maintainer to decide whether the departure serves this case. A short draft can
still obscure the behavior, and a longer one can make an important distinction
visible. When a developer corrects a project assumption, explain how the
correction changes the next draft. That gives the developer a reason they can
carry forward when they select or revise a practice.

We are testing design decisions as the organizing unit for guidance. The
[simplicity exercise](simplicity.md) asks which part of the draft deserves
attention. The [data-modeling exercise](data-modeling.md) shows why a
recommendation about the same code can change when the report serves a
different purpose. We use each chapter’s cases to revise the approach and
bring the interpretation back to the maintainer.
[Follow a change through the working design](design.md#one-change-through-both-workflows)

## What belongs in a guide page

Apply the same review to all ten chapters. Review every section and
subsection in order before deciding how to teach it. The first-pass notes
keep each section’s claim, examples, limits, and page references. Compare
the relevant companion material, then trace how the evidence changes a
Python authoring or review decision. Show a plausible alternative and the
case where it fits. Once the review is complete, combine sections in the
guide when they support the same developer decision and cite each one.

Choose an example that lets the developer make and check that decision.
Keep distinctions that change the intervention, the evidence, or the
conclusion. Include a case that would change the recommendation.
For example, the simplicity guide needs both a local branching case and an
extension case because the evidence for the two decisions differs.
[Scope of the simplicity guide](simplicity.md#why-this-guide-uses-these-examples)
