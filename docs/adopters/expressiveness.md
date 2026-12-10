# Choose syntax that shows the rule

Banas compares several ways to select a promotional message by book format.
The traditional and enhanced Java switches have the same cognitive complexity
score in her example. The enhanced switch makes each result visible at its
case and removes the fall-through that gives one book format the wrong
message. To judge the change, read the cases and check the outcomes as well
as the score.
[Banas, Chapter 5, especially §§5.1.1–5.1.2](https://livebook.manning.com/book/the-art-of-code/chapter-5)

## Compare two Python drafts

An import report displays one of three outcomes. A successful import gives
the number of rows, a rejected import gives a reason, and a pending import
has neither. The data model stays the same across the two drafts.

```python
from dataclasses import dataclass
from typing import assert_never


@dataclass(frozen=True)
class Imported:
    rows: int


@dataclass(frozen=True)
class Rejected:
    reason: str


@dataclass(frozen=True)
class Pending:
    pass


type ImportOutcome = Imported | Rejected | Pending


def describe_with_conditions(outcome: ImportOutcome) -> str:
    if isinstance(outcome, Imported):
        return f"Rows imported: {outcome.rows}"
    elif isinstance(outcome, Rejected):
        return f"Import rejected: {outcome.reason}"
    elif isinstance(outcome, Pending):
        return "Import pending"
    assert_never(outcome)


def describe_with_patterns(outcome: ImportOutcome) -> str:
    match outcome:
        case Imported(rows=rows):
            return f"Rows imported: {rows}"
        case Rejected(reason=reason):
            return f"Import rejected: {reason}"
        case Pending():
            return "Import pending"
        case _ as unexpected:
            assert_never(unexpected)
```

## Follow Rosette’s recommendation

> I’d use the class patterns here if the team is comfortable reading them.
> Every branch is about one `ImportOutcome`, and each pattern shows which
> field the branch uses. The conditional draft does the same job with a
> familiar structure and direct attribute access. I’d choose it if the team
> would have to look up the pattern syntax to maintain this code.
>
> If the rule checked one import against a series of ordered thresholds, I’d
> start with direct conditions. The priority of the predicates would be the
> part I wanted the reader to see. Here, the set of outcome types is the
> important distinction.

Run both drafts on a pending import, a rejection with a reason, and a
successful import with zero rows. Zero rows is still a completed import. If
you add `Cancelled` to the declared union and run a type checker, both
versions can report the unhandled case through `assert_never`. The
`match` statement itself selects a matching case at runtime. The declared
union, the explicit assertion, and the checker supply the coverage check in
this example. An unexpected value that reaches the assertion at runtime
raises an error. Validate untrusted inputs separately before calling either
function.
[Python 3.14 match statement](https://docs.python.org/3.14/reference/compound_stmts.html#the-match-statement)
[Python 3.14 `assert_never`](https://docs.python.org/3.14/library/typing.html#typing.assert_never)

## Try the judgment on another change

Pick one branch in a draft. Identify what the reader needs to see first,
such as the kind of value, the order of tests, or an effect that must happen
before the method returns. Compare two ways to express it. Check them against
the project’s supported Python version and the code’s actual behavior. Ask
another reader to trace the case before you explain what you intended.

If a shorter branch still makes that reader reconstruct the work, try naming
the step or keeping the important operations visible. Banas’s §5.2 example
keeps the choice of book format at the entry point and moves the details
of formatting the digital message into a named function. When trying a
similar extraction, look for behavior such as logging that the caller may
rely on.
[Banas, §5.2](https://livebook.manning.com/book/the-art-of-code/chapter-5)
