# Give a change a clear story

Banas asks whether a reader can explain the point of a change before they
inspect how each step works. Start at the entry point and describe the work
in terms a person who uses the system would recognize. In Chapter 2’s
registration example, the reader needs to see which details the application
validates, when it creates an account, and what it does when registration
fails.
[Banas, §§2.1, 2.3 and 2.5](https://livebook.manning.com/book/the-art-of-code/chapter-2)

## Prepare a brief

Consider a change that deletes expired trial exports from shared storage.
Before drafting, make three decisions visible to the agent.

| Decision | Example from the export cleanup |
| --- | --- |
| What job does the change do? | Remove trial exports that have passed the retention period. |
| What determines eligibility? | Use the project’s retention policy, including its cutoff and any holds. |
| What should the caller learn at the end? | Report what was removed and what needs a retry if storage fails partway through. |

Banas calls the primary plot here **Cleaning**. If the user needs to retrieve
the exports later, preserving them becomes a separate requirement and may make
**Archiving** the primary plot. The method name and ending need to reflect the
job the user actually asked for. A cleanup policy can apply to records you
archive as well as records you delete.
[Banas, §§2.1.2 and 2.1.4](https://livebook.manning.com/book/the-art-of-code/chapter-2)

## Review a draft

Read the entry point aloud in plain language. Find the eligibility decision
and the point where the program modifies storage. Then inspect the result
when nothing qualifies and when the first deletion succeeds but the second
fails. Check that the next operator can tell which work remains.

An extraction is worth considering when the name of a step helps the reader
recognize its job, or when it lets the reader follow the main job without
learning storage details. Keep a simple decision in the entry point if it is
already clear there. Ask another reader to explain what happens on partial
failure. Their explanation can reveal ambiguity that a line count or a linter
would leave alone.
[Banas, §§2.3.4–2.3.5 and exercise in §2.5](https://livebook.manning.com/book/the-art-of-code/chapter-2)

## Compare an extraction

Focus on the eligibility decision from the export cleanup. An export qualifies
if it belongs to a trial, has no hold, and expires at or before the cutoff.
The timestamps and cutoff use the same unit. All three drafts below keep
selection separate from deletion.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Export:
    trial: bool
    held: bool
    expires_at: int


def select_nested(exports: list[Export], cutoff: int) -> list[Export]:
    selected = []
    for export in exports:
        if export.trial:
            if not export.held and export.expires_at <= cutoff:
                selected.append(export)
    return selected


def select_inline(exports: list[Export], cutoff: int) -> list[Export]:
    selected = []
    for export in exports:
        if export.trial and not export.held and export.expires_at <= cutoff:
            selected.append(export)
    return selected


def select_named(exports: list[Export], cutoff: int) -> list[Export]:
    selected = []
    for export in exports:
        if eligible_for_trial_cleanup(export, cutoff):
            selected.append(export)
    return selected


def eligible_for_trial_cleanup(export: Export, cutoff: int) -> bool:
    return export.trial and not export.held and export.expires_at <= cutoff
```

| Draft | Ruff C901 score | gz-mindload score | GZKit authoring hint |
| --- | ---: | ---: | --- |
| Nested caller | 4 | 7 | Lizard `lizard_ccn` 5, advise |
| Flat caller | 3 | 4 | Lizard `lizard_ccn` 5, advise |
| Caller with named predicate | 3 | 3 | None for this caller |
| Extracted predicate | 1 | 1 | None for this function |

These are observations from one run using Ruff 0.17.6, the GZKit checkout’s
`gz-mindload` 0.1.0, and its Lizard-based guide. The Ruff probe exposed the
function scores. The GZKit hints came from its configured advise band. The
drafts agreed on held and non-trial exports, expiry at the cutoff, and empty
input. A score or hint applies to the named function and its tool’s rules.
[GZKit authoring guide](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/docs/user/manpages/complexity-guide.md)

> I’d use the flat condition here. It fixes the unnecessary nesting and
> lets a reader see the entire eligibility rule where it is used. Extracting
> it reduces the caller’s cognitive score by one more point and puts that
> point in the helper. The call now has a name for the decision, with a
> second place to look up how the decision is made.
>
> If the same eligibility rule must govern both a preview and the cleanup,
> I’d consider naming it once and using it at both call sites. Then the
> name expresses a shared policy, and a change to that policy has an
> obvious place to go.

Use the project’s active checks on affected code. If a proposed extraction
changes imports, ownership of an effect, or a caller’s result on partial
failure, inspect those consequences before approving it. Ask the next
reader to explain the rule and locate where they would change it. That
tests the benefit the extraction claims.

[Next, decide what to simplify.](simplicity.md)
