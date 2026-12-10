# How Rosette would guide a change

This is the working design for review. It describes what a developer should
experience when using Rosette to direct a draft or review one. We use the
[chapter exercises](index.md#read-and-try) to test those choices as the design
develops.

## Decisions that guide the design

| Direction | What it means for the developer |
| --- | --- |
| Banas’s *The Art of Code* governs the guidance. | You can trace a practice to the source, understand the problem it addresses, and see a case where you would choose differently. |
| The primary workflow is guiding an agent before and during a change. A human can also use the guidance for an independent review. | You can carry the same chosen practice through revisions, or start a review from the available contract, code, and tests. |
| Rosette explains its choices to build and refine taste. | When Rosette recommends a draft or an edit, you can follow the reasoning, challenge its premise, and apply the judgment to another case. |
| Maintainers select their taste sets and decide departures. | Rosette can recommend a choice. You decide whether the behavior, project constraints, and tradeoffs justify it. |
| Python comes first. The project’s existing tools supply their own findings and verdicts. | Rosette can explain what a test, type check, or complexity score contributes to the decision. Your project supplies the checks and the rules they enforce. |
| Translate polymorphism by what the caller needs. | For each relevant passage, identify what varies, who selects the behavior, and what callers rely on. Compare Python forms against the same contract and trace a concrete change before recommending one. [Report-format example](simplicity.md#decide-where-format-selection-belongs) |
| Respect the project’s architecture and explain what each boundary protects. | Trace the rule from the entry point to the domain decision. Show which external mechanism the port keeps out of the domain, and what each additional interface or indirection costs the maintainer. [Architecture example](simplicity.md#keep-the-domain-rule-easy-to-find) |

[Rosette requirements](https://github.com/tvproductions/gz-rosette/blob/main/REQUIREMENTS.md)
[How we derive guidance](method.md)

## Proposed workflow

### Before the first draft

Start with the change and the behavior the developer expects to preserve.
Identify the part of the design the developer needs to judge. Bring forward
the relevant project rules and chosen practices, with their sources. If the
outcome depends on an unresolved domain premise, make it visible before the
agent relies on it. An ambiguity about the unit of a value or which failure
the caller should see can change the right draft.

### As the draft changes

Explain one consequential choice at a time. Point to the code it affects
and say what the chosen form lets the reader see or verify. Compare a
plausible alternative and name the condition that would change the
recommendation. Use the applicable evidence already produced by the
project, or identify the specific check that would settle the question.

Carry the original intent through revisions. If the developer corrects a
premise, show how the correction changes the recommendation and check the
new draft. A choice that fits one change can stay local to that change.
Changing the team’s taste set remains a separate maintainer decision.

### During an independent review

Begin with the claimed change and the available contract, tests, and code.
Give the reviewer enough detail to repeat the reasoning, including the
location to read, an input or outcome to trace, and the source of any tool
finding. If the available evidence is ambiguous, name the question that
remains. This should work when the reviewer never saw the authoring brief.

## One change through both workflows

An export cleanup currently selects expired trial exports and excludes
exports under a hold. The author wants to make the eligibility rule easier
to read without changing which exports get selected.

| Point in the change | What Rosette would say or show |
| --- | --- |
| Authoring brief | Keep the expiry cutoff inclusive, preserve holds, and keep selection separate from deletion. Compare a flat condition and a named predicate at the selection loop. |
| Recommendation | Keep the flat condition for this single caller. It puts the three eligibility checks together. The measured cognitive score is 4 inline and 3 in the extracted caller, with 1 in the helper. The flat draft makes the conditions visible where they matter and fits the project’s restraint on single-use abstractions. |
| Revision | Suppose the first draft drops the hold check. Show the held, expired trial export that the revision would now select. Carry the original hold rule forward and recheck that case after restoring the check. |
| Independent review | Find the eligibility condition and trace an export at the cutoff and a held export. Use the test and change description to establish the expected result. Review which function owns the decision and whether the draft leaves it easy to find. |
| Change of premise | If an upcoming preview must use the same eligibility rule as cleanup, consider a shared predicate. Explain what both callers gain and check that moving the rule preserves the existing behavior and project boundaries. |

The worked exercise verifies the three original selections and their tool
observations. The revision and independent review describe how Rosette
would use that evidence in a development session.
[Chapter 2 extraction exercise](narrative.md#compare-an-extraction)

## How we test and revise the design

The first demonstration should let an author catch a draft that drifts from
the brief and let a second person review a change using the same guidance.
The reviewer should be able to reproduce the important evidence and explain
when an alternative would fit. That gives us a way to assess whether the
guidance helped someone learn a judgment they can reuse.

Review each section of a chapter before combining material in the guide.
Keep a design choice here when that review changes what Rosette would do.
Capture its consequence in the workflow, the example that changed it, and
the condition that could reverse it. If a chapter adds a reason for a choice
already represented here, cite the new evidence. Review unresolved choices
with the maintainer as the design converges.

## Open design questions

| Question | What would help answer it |
| --- | --- |
| Which practices belong in the first Python taste set? | Contrasting cases across the chapters, including cases where the simplest choice is to keep the existing code. |
| What should carry the change’s intent and decisions between drafts? | A walkthrough with revisions and a second, independent reviewer. Compare what can be reconstructed from existing project material with what a durable brief would need to add. |
| How should the library receive tool evidence? | Use actual project output in both workflows and see which details carry across tools. Exercise a missing measurement and a policy conflict before choosing a public interface. |
| How should Rosette represent preferences from the companion skills? | Compare a team’s stated preference with a case where the companion guidance points in another direction. Show the consequences before selecting a default or adopting an exception. |
| How should GZ Lite onboard a project that chooses Rosette? | Once both Python workflows work from an installed version, show what the project gains in a [focused agent pass](simplicity.md#guide-an-agent-through-a-simplification) and in an independent review. Verify discovery and use in the selected harness. The maintainer’s opt-in controls whether GZ Lite offers Rosette’s guidance in that project. |
