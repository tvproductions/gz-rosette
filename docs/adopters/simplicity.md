# Decide what to simplify

When a draft feels hard to follow, point to the difficulty. Banas distinguishes
following a method’s control flow from understanding what the whole operation
does and finding the part that will change next. Each difficulty calls for a
different check.
[Banas, §§3.1–3.2](https://livebook.manning.com/book/the-art-of-code/chapter-3)

## Locate the difficulty

| Where the reader gets stuck | What to inspect |
| --- | --- |
| Following branches inside a function | Cyclomatic complexity concerns independent execution paths. Cognitive complexity concerns interruptions, nesting, and changes in Boolean operators. Read the paths and check what they do. |
| Reconstructing the purpose of an operation | Ask a reader to explain the entry point and its endings. Inspect naming, the responsibilities the code combines, and how many functions the reader has to open. |
| Finding where a change belongs | Trace the files, callers, and contracts that a concrete extension would touch. Check whether an abstraction reduces that work. |
| Working out whether a rule can change | Inspect the source of the rule, history, tests, callers, and consequences of a wrong result. Keep required exceptions visible even when they contribute to the score. |

Banas’s reminder method scores 8 and still takes work to follow. The
registration method scores 10 while asking the reader to reconstruct
validation, storage, and failure handling. The report example drops from 3
to 1 even though adding a format still changes the dispatcher. Each case
changes the question you ask next.
[Banas, §§3.1.2, 3.2.3–3.2.4 and Appendix A.1](https://livebook.manning.com/book/the-art-of-code/chapter-3)

Sonar’s Python rule S3776 applies a configurable threshold to its cognitive
complexity measure. Its default is 15. Use the project’s configured rule for
an enforcement decision. When comparing drafts, name the tool, version,
and functions measured. Language analyzers may treat the same construct
differently, and a low score leaves room for a genuine readability problem.
[Sonar’s Python rule](https://github.com/SonarSource/sonar-python/blob/9ae0129e3f7b41be37b3b128e4b6447b467c278a/python-checks/src/main/resources/org/sonar/l10n/py/rules/python/S3776.html)
[Sonar’s default-threshold test](https://github.com/SonarSource/sonar-python/blob/9ae0129e3f7b41be37b3b128e4b6447b467c278a/python-checks/src/test/resources/checks/cognitiveComplexityFunctionDefault.py)

## Try a review

A booking service refuses a request if it is missing, if the slot is occupied,
or if the duration is over the limit. It reports the first applicable reason
in that order. Consider three ways to express the rule.

| Draft | What you can inspect |
| --- | --- |
| Three nested checks with the refusal after each corresponding block | Follow the three levels of indentation to find where the decision for each case is made. The three checks contribute 1, 2, and 3 points under the scorer’s nesting rules. |
| Three guard clauses and a final approval | Read the refusal reasons in order. The same checks contribute 1 point each. |
| A new entry point that forwards to the first draft | The forwarding call contributes zero. The original six points remain in the function that makes the decision. Read both functions to see whether the new name shows anything the caller needs. |

```python
def booking_nested(minutes: int | None, slot_free: bool, limit: int) -> str:
    if minutes is not None:
        if slot_free:
            if minutes <= limit:
                return "approved"
            return "over limit"
        return "slot occupied"
    return "request missing"


def booking_with_guards(minutes: int | None, slot_free: bool, limit: int) -> str:
    if minutes is None:
        return "request missing"
    if not slot_free:
        return "slot occupied"
    if minutes > limit:
        return "over limit"
    return "approved"


def booking_forwarded(minutes: int | None, slot_free: bool, limit: int) -> str:
    return booking_nested(minutes, slot_free, limit)
```

The three functions scored 6, 3, and 0 in a run with `gz-mindload` 0.1.1.
The forwarded version still calls the function that scores 6. Compare the
locations of the decisions and run the outcome cases on each draft.
[gz-mindload 0.1.1](https://pypi.org/project/gz-mindload/0.1.1/)

| Case to check | Expected outcome |
| --- | --- |
| Request missing | Refuse because there is no request. |
| Slot occupied and duration over the limit | Refuse because the slot is occupied. |
| Slot free and duration over the limit | Refuse because the duration exceeds the limit. |
| Slot free and duration exactly at the limit | Approve. |

The second case catches a change to refusal priority that could keep the
score the same. Ask a reader to trace that case in each draft. When reviewing
real code, also check resources and side effects. An early return must still
release any resource and report any outcome that the caller relies on.

> I’d use guard clauses for this decision. They put the refusal reasons
> in the same order as the rule, and the four cases check that the order
> survives the rewrite. I’d reconsider if the early exits made a shared
> cleanup step or an effect harder to see.

Table 3.1 gives other ways to reduce the burden of following code. Combining
conditions can help when they lead to the same observable outcome. Check
that they preserve the reason and any significant evaluation order. A named
predicate can make a domain decision visible, with another function for
the reader to open. A flat iteration can make a simple transformation
clearer. The loop may carry the story better when it shows ordered effects
or recovery. Compare the business rule and the resulting call path along
with the counts.
[Banas, Table 3.1 and §3.2.3](https://livebook.manning.com/book/the-art-of-code/chapter-3)
[Worked extraction comparison](narrative.md#compare-an-extraction)

## Choose a lever that fits

Banas gives maintainers six levers. Use the evidence you have to decide where
to look next. Prevent and Organize shape how a team prepares for work.
Reduce and Hide change how the code expresses it. Investigate and Endure
help a maintainer decide which complexity can be changed safely and which
must be contained.

| Lever | Ask |
| --- | --- |
| Prevent | Could an agreed contract, current documentation, or earlier review have kept this concern out of the draft? |
| Organize | Where would a maintainer look for this rule, and which part of the project owns it? |
| Reduce | Can you follow the same cases with fewer nested decisions or a well-named step? |
| Hide | Which real change would be easier if the implementation sat behind a boundary? Can callers still see what they need? |
| Investigate | Which existing callers, tests, or decisions explain a surprising rule? What could break if you change it? |
| Endure | Which cases must stay because of the domain? Where can you isolate the rule and document why it is required? |

[Banas, §§3.2.3–3.2.6](https://livebook.manning.com/book/the-art-of-code/chapter-3)

## Decide where format selection belongs

In Banas’s report example, the caller goes from supplying a format to
supplying a generator. Follow that choice in a Python report tool. If one
module owns a few built-in formats, direct dispatch keeps the supported names
and rejection path visible. If different callers already choose their own
renderers and the report workflow only needs to render, try passing a typed
callable. A function or a bound method can supply the operation. If callers
also need to query renderer capabilities, a `Protocol` can describe the
named operations they use.

Trace three cases in each draft. Where would you add HTML, where does an
unknown format name get rejected, and what happens if rendering fails? If the
user still supplies a format name, the application must still resolve it at
that boundary. Use the trace to explain which draft keeps the choice easiest
to find and where the project would need to change. [Banas, §3.2.4](https://livebook.manning.com/book/the-art-of-code/chapter-3) · [Python callable types](https://docs.python.org/3.14/library/typing.html#annotating-callable-objects) · [Python `Protocol`](https://docs.python.org/3.14/library/typing.html#typing.Protocol)

## Keep the domain rule easy to find

Banas describes a small project where interfaces and wiring made a business
rule hard to reach. The team expected little infrastructure change, so the
cost of navigating those layers had little payoff. In her chapter on durability,
she explains the benefit of keeping a domain decision independent of the
systems that deliver or store its result. [Banas, §3.2.4, pp. 55–56](https://livebook.manning.com/book/the-art-of-code/chapter-3) · [Banas, §9.1, pp. 170–171](https://livebook.manning.com/book/the-art-of-code/chapter-9)

If your project adopts GZ Lite’s hexagonal architecture policy, apply its
requirements to the report example. The rule that selects which records
belong in a report can run on supplied values. The handler can send the
result to the application’s rendering port. Follow a test with a hand-written
fake to see where the rule runs and where output is produced. Then trace the
path to the real implementation. Ask what an extra interface or forwarding
method would let you change, test, or understand more easily. Format selection
inside an adapter can still be a plain branch when it expresses that adapter’s
choice of rendering mechanism. [GZ Lite ADR-0006](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/docs/decisions/ADR-0006-001-require-strict-hexagonal-architecture.md)

## Guide an agent through a simplification

Give the agent the current contract and the tests that express it. For the
booking example, identify where the project establishes that a request for an
occupied slot is refused before its duration is considered. If the docs and
tests disagree on that priority, settle it before drafting.

Ask for a focused pass. In this case, ask the agent to flatten the nested
decisions while preserving refusal priority, then show which test covers two
refusals that could apply at once. Compare the branches it changed and trace
the overlapping case. A score can locate the nesting that went away. The test
and the trace show whether the draft kept the rule.

Banas illustrates focused passes with Claude Code’s `/simplify`, including
passes for memory efficiency and duplication. Where a harness offers a
simplification command, give it the same goal and constraints. The proposed
Rosette workflow would explain why a choice fits the project’s selected
practices and what evidence supports it. [Banas, §§3.2.1 and 3.2.3](https://livebook.manning.com/book/the-art-of-code/chapter-3)

## Why this guide uses these examples

The booking case lets you test whether a lower score preserves the behavior
and helps the reader. The report case asks a different question that a
per-function score has little to say about. Those two decisions are the
focus here. The chapter’s Java counting examples and the registration
exercise give the fuller account in §§3.1–3.2 and Appendix A.1. The guide
returns to the other techniques where they change the choice, such as
[extraction](narrative.md#compare-an-extraction) or
[structured branching](expressiveness.md).

[Next, make the data contract visible.](data-modeling.md)
