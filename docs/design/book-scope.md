# Reading Banas to establish Rosette’s scope

Working notes on Sandrine Banas’s *The Art of Code*. Page numbers refer to the
printed pages. The notes cover Chapters 1–5 so far. Revisit those five and give
Chapters 6–10 the same extended review. Work through one chapter at a time.
Use later examples as cross-checks as the reading advances. The inventory and
product scope are still open.

The [working design](../adopters/design.md) records what these readings and
developer decisions imply for authoring and review. Revisit that design as a
chapter exposes a case it handles poorly or a decision it leaves implicit.

## Read from the examples up

Complete the first pass in chapter order. Give every section and subsection
a place in the notes, with printed page references. Keep its examples,
counterexamples, exceptions, figures, exercises, and companion instructions
with the claim they support. Describe what Banas changes and what she preserves.
Use external sources where a particular Python translation or practice needs
support, and make their contribution explicit.

Decide what can be combined only after the section-by-section review is
complete. Where sections support the same decision, the guide can teach
them together and cite each section. Keep distinctions that change the
recommendation, the evidence needed to apply it, or the case for restraint.
Preserve the individual observations in the reading notes.

For each chapter, use the examples to revise the provisional approach. Then read
back from that approach to find passages and cases it fails to explain. Bring
those gaps and the resulting proposal to the developer. Convergence requires an
approach that accounts for the evidence and a design the developer and agent
agree on.

## Read architecture for both durability and simplicity

In Chapter 3 (§3.2.4, pp. 55–56), Banas explains how hexagonal architecture
keeps business logic separate from infrastructure. In her small-project
example, infrastructure changes were unlikely and never came. Interfaces and
wiring made the business logic harder to find once developers needed to change
it. She credits the isolation with improving maintainability and durability
when it addresses a real need. Chapter 9 (§9.1, pp. 170–171) puts this isolation
in the context of designing for change. The summary (p. 187) cautions that
overdesigning for flexibility can add complexity. Use these passages together
when reviewing the durability chapter. The companion Architecture Review skill
examines cohesion, coupling, and design patterns for that chapter.
[Chapter 3](https://livebook.manning.com/book/the-art-of-code/chapter-3) · [Chapter 9](https://livebook.manning.com/book/the-art-of-code/chapter-9) · [Companion architecture guidance](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/.agents/skills/architecture-review/references/design-principles-patterns-review.md)

GZKit specifies strict hexagonal architecture across the system. Rosette’s
adopted GZ Lite revision requires the same architecture for every adopter
under ADR-0006. Application-owned `Protocol` ports, a pure domain, outer
wiring, and checks of dependency direction are part of that policy. The
starter’s departure procedure requires maintainer approval for a specific
exception. Give the book’s caution practical force by examining whether each
additional interface or forwarding step isolates an effect, carries a
contract, or helps a maintainer make a real change. A chapter exercise that
compares a callable, a class, and direct dispatch within a component leaves
the policy for application ports in force.
[GZKit architecture specification](https://github.com/tvproductions/gzkit/blob/4aa6553f93796977febb4e4afa97db0ec4f13f9f/docs/governance/hexagonal-architecture.md) · [Rosette’s pinned GZ Lite ADR-0006](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/docs/decisions/ADR-0006-001-require-strict-hexagonal-architecture.md)

In each chapter, record any claim that changes where a decision, effect, or
dependency should live. Use the case to trace the route from entry point to
domain decision and back, including failure where it matters. Ask what the
boundary protects and what the reader must now follow. Some sections will
contribute evidence about the behavior inside an existing boundary, such as
the meaning of a value or the visibility of an effect. Preserve that evidence
without inferring a new boundary from it.

### Chapter 1, pp. 1–12

| Section | Observation and question for Rosette |
| --- | --- |
| Opening, pp. 1–2 | Code passes through many hands under changing constraints. The value of craft is what those maintainers can understand, trust, and change. Test Rosette’s advice with a reviewer who did not write the draft. |
| §1.1, pp. 2–4 | Both city examples recover a city or use a fallback. The pipeline makes the lookup visible once the reader understands the idiom. The Hardy analogy and figure 1.1 put the emphasis on how qualities work together, with creativity in the center and durability supporting the others. Purity taken too far can cost simplicity. Ask which qualities support the decision and where they pull against one another. |
| §1.1.1, storytelling, p. 4 | The author wants the logic to be memorable and engaging as well as legible. Ask what a reader can explain after reading the entry point. |
| §1.1.2, simplicity, p. 4 | The developer manages complexity as software grows. Ask which part of a difficult rule comes from the problem and which part comes from its expression. |
| §1.1.3, clarity of intent, p. 4 | Make the data and its meaning explicit so behavior can organize around it. Ask whether a reader can tell what a value means at its point of use. |
| §1.1.4, expressiveness, p. 4 | Language features serve clear and concise expression. Ask what the chosen construct makes easier to see. |
| §1.1.5, purity, p. 5 | Predictable transformations help people test, understand, and reuse behavior. Trace which inputs a computation depends on and where any effect belongs. |
| §1.1.6, sustainability, p. 5 | The work consumes computation, memory, storage, bandwidth, and hardware. Ask which resource a proposed improvement affects and how we know. |
| §1.1.7, durability, p. 5 | The design should be able to evolve under uncertainty. Ask what change a maintainer can make without losing the behavior people rely on. |
| §1.1.8, creativity, p. 5 | The developer finds a workable design under real constraints. Ask which constraint changed the choice and what other option the developer considered. |
| §1.2, pp. 5–7 | Figure 1.2 distinguishes missing product, missing details, and absent discount. Base price is required when details exist. The Kotlin example makes nullability part of the type. Listing 1.1 shows repeated defensive checks in Java and returns a nullable price. Which facts are part of the domain, and where are they enforced? |
| §1.2.1, pp. 7–10 | The Null Object has to supply meaningful default behavior. The sidebar on the origin of `null` explains the cost of leaving absence implicit. Listing 1.2 declares an optional result while retaining branches. Listing 1.3 and figure 1.3 show how the pipeline skips work after a missing intermediate value. The exception variant changes the caller’s contract when missing price is abnormal. Banas cautions against gratuitous wrappers or long chains when a direct check carries the rule. |
| §1.2.2, p. 10 | The final price revision combines several dimensions to reveal the pricing rule. Ask the reader to recover the rule and show how an absent value travels through the draft. |
| Agentic coding sidebar, pp. 10–11 | An agent can repeat nearby flaws or layer patches over a misunderstood design. Even passing tests leave comprehension debt when a maintainer cannot explain the approach. Bring a mistaken premise back to the developer and show how correcting it changes the draft. |
| Summary, pp. 11–12 | The chapter returns to balancing the dimensions for the problem, language, and maintainers. The developer retains responsibility for judgment and for understanding the final design. |

#### Check the model in the companion

The companion `PricingDetails` record accepts both fields without a constructor
check. Listing 1.1 checks for a missing base price. Listing 1.3 assumes the
base price is available when the discount is absent. Its example invocation
uses a valid discount and base price. The comparison is sound on the book’s
stated domain contract. When applying the advice to an existing system, find
where that contract is established before dropping the defensive check.
[Companion pricing model](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter1/domain/PricingDetails.java) · [Companion listings](https://github.com/Cosjava/theArtOfCode/tree/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter1)

#### From the cases to the approach and back

Have Rosette state the invariant it relies on and show where a reviewer
could verify it. The reservation-fee exercise keeps the distinction between
zero and missing data visible with a direct check. If a caller needs to
distinguish an unconfigured fee from a temporary lookup failure, the result
can name those cases. For a GZ project that loads fees from a store, the handler
can obtain the quote through an output port and pass it to the pure fee rule.
The rule needs the quote and its meaning. The architectural boundary protects
it from how the quote was fetched.
[Python fee exercise](../adopters/method.md#try-the-judgment-on-a-fee-rule)

Use the same claim during authoring and independent review. The author can
point to the waived-fee case before drafting. The reviewer can reproduce it
from the contract and a test even without the original conversation. Revisit
that claim when a draft changes which outcome a caller sees. This supports
keeping the design rationale with the decision, with the form of that record
still open for developer review.

### Chapter 2, pp. 13–37

| Section | Observation and question for Rosette |
| --- | --- |
| Opening and §2.1 | The plots name kinds of work a reader can recognize. The book also names Learning and Automation as other possibilities. Can the author explain the main plot and any supporting plots in domain language? |
| §2.1.1, Delivering | Information crosses the system boundary. The response can be a modest acknowledgment or useful returned data. What does the caller actually learn when delivery succeeds? |
| §2.1.2, Cleaning | Runtime accumulation and the lifetime of resources give the operation its purpose. Which policy makes something eligible to remove or move? |
| §2.1.3, Defense | The system protects access and the integrity of what enters. Which boundary is this decision protecting? |
| §2.1.4, Archiving | Storage, retrieval, modification, and removal can all belong to the same plot. What must someone be able to retrieve or change later? |
| §2.1.5, Transformation | Filtering, enrichment, and aggregation can make raw data useful. What does the output let its reader or caller understand or do? |
| §2.2, typography | In the typographic example, naming and layout make the same expression easier to read. The next section then changes how the code tells the story. Local conventions include more than whitespace, and automated checks can establish the rules they actually cover. |
| §§2.3.1–2.3.3, chunking and simplification | The registration example and figure 2.1 show the effort of reconstructing purpose from implementation details. Listing 2.2 gives the reader named steps and exposes a missing first-name check. Banas leaves its status open because the domain determines whether it is a defect. Rosette should make that distinction easy to see in review. |
| §§2.3.4–2.3.5, levels and extraction | Figure 2.2 gives four levels. Examples allow a chapter to call an action directly and reserve the table of contents for a large story. Table 2.1 combines length, responsibility, and simplicity. Is the extraction worth the indirection at this level? |
| §2.4, characters | Introduce the central value early and secondary values near first use. Consider the type, the consistency of names, and the role each variable plays. The promotional-email rewrite removes duplicate work and short-lived variables and uses an early return. Which change lets the reader see the case distinction sooner? |
| §2.5, ending and exercise | Decide success, failure, partial failure, recovery, and resource release. The exercise suggests asking a colleague to read the revised result. That gives direct evidence of whether someone who did not write the code can follow the story. |
| Narrative Code skill discussion, pp. 35–37 | The book defines chunks and extraction boundaries concretely for agents, gives examples of narrative levels, and asks the agent to audit and show the call structure. The author still assigns the final narrative judgment to the human. Compare the prose’s typical counts with the companion skill’s looser budgets when deriving guidance. |

The [comparison with GZ code-quality workflows](companion-skills-fit.md)
tests the companion skill’s extraction advice against existing analyzers,
project policy, and an original Python example. Bring the same comparison
to the companion skills in subsequent chapter readings.

### Chapter 3, pp. 38–58 and Appendix A.1

| Section | Observation and question for Rosette |
| --- | --- |
| Opening and §§3.1–3.1.1, pp. 38–40 | Complexity accumulates through rushed changes, speculative design, inconsistent decisions, and aging dependencies. A hotspot can be a dense method, or it can be a boundary whose responsibilities overlap. Ask where the maintainer got stuck and which evidence can explain it. |
| §3.1.2, pp. 40–46 | Cyclomatic complexity concerns independent execution paths. Cognitive complexity estimates the effort of following a method by counting breaks in linear control flow and penalizing nesting. Figures 3.1 and 3.2 connect the score to a method and the constructs that contribute to it. Banas counts 8 for the reminder method in listing 3.1, including 2 from the mix of Boolean operators and 3 from the nested catch. The chapter’s threshold of 15 would leave that method unflagged. |
| Exercise 3.1 and Appendix A.1, pp. 44–45, 209–210 | The registration method from Chapter 2 scores 10. Four validation decisions and their Boolean sequences account for 7 points, the duplicate check for 2, and the catch for 1. The resource-management blocks and database work add reading effort outside that count. The p. 210 margin labels the duplicate check’s conjunction as a disjunction. The listing and the solution’s prose show a conjunction, which still contributes 1 point. |
| §3.2 and figure 3.3, p. 46 | Prevent and Organize address team practice and project structure. Reduce and Hide act directly on the code. Investigate and Endure help maintainers decide what to change or contain. More than one can apply to the same change. |
| §3.2.1, Prevent, pp. 46–49 | Agree on review criteria and who decides, preserve intent in commits and current docs, and review consequential design choices early. An agent can use repository-local tests, contracts, and decisions as context. Stale documentation or copied conventions can steer an otherwise careful draft in the wrong direction. Which sources should govern this draft, and who can resolve a conflict? |
| §3.2.2, Organize, p. 49 | Both technical and domain-based layouts can become difficult to navigate. Banas looks for misplaced responsibilities, disproportionate modules, and repeated searches for where a change belongs. Try locating a current change and explaining its owner before proposing a move. A folder name or function score cannot settle that ownership. |
| §3.2.3, Reduce, pp. 49–53 | Listings 3.1–3.3 take the reminder method from 8 to 3 to 0. The first pass names eligibility and delivery and brings the handler out of two levels of nesting. The second expresses the iteration using a stream. The eligibility and send methods still score 2 and 1, respectively. Moving the activity test improves the narrative even though that test contributes no points. Banas leaves room for a plain loop and warns against making readers navigate tiny methods to reconstruct the story. |
| §3.2.4, Hide, pp. 53–56 | Listings 3.4–3.5 reduce the dispatch method from 3 to 1. Adding HTML still changes that method. Figure 3.4 and listing 3.6 put each format behind a common operation and let the caller supply the generator. Banas questions the value of the forwarding method once it delegates everything. Her small-project example shows the cost of having to navigate ports, adapters, and wiring to change ordinary behavior. Which real change would an abstraction make easier, and does the caller need any detail it conceals? |
| §3.2.5, Investigate, pp. 56–57 | One legacy algorithm remained hard to explain after its branches had been flattened. Banas checked history and asked teammates, then weighed test coverage, release timing, callers, detectability, consequences, and time before changing it. Unclear history alone gives little reason to rewrite a widely used rule. What behavior can we characterize before taking that risk? |
| §3.2.6 and summary, pp. 57–58 | Separate complexity caused by the implementation from complexity required by the domain. When applicable rules and exceptions still resist simplification, isolate the difficult part and document the constraint that requires it. A high local score can be a reason to inspect a rule whose cases must remain explicit. |

#### Table 3.1 and the cases for restraint

| Move in §3.2.3, p. 52 | What to check in a Python change |
| --- | --- |
| Extract nested work | A name should reveal a recognizable operation at the call site. Inspect the callee and the route a maintainer takes to reach it. |
| Return early | Keep outcome priority and cleanup intact. Refuse an invalid booking before doing the work. Preserve any cleanup that must run for every outcome. |
| Use declarative iteration | For a small transformation, consider a comprehension. When a loop makes ordered effects, recovery, or cancellation visible, keep those steps visible in the comparison. |
| Combine conditions with a shared outcome | Check that the conditions really have the same outcome, including the reason returned or recorded and significant evaluation order. |
| Use structured dispatch | A fixed set of literal cases can stay together. Compare an extension seam only when a known change would justify moving selection or more wiring. |
| Simplify mixed Boolean expressions | Preserve short-circuit behavior and make the rules visible. A compact expression that obscures which exception applies is hard to review. |
| Name a dense predicate | Choose a name that conveys the rule and check the callee separately. Keep a simple test in view when it says all the reader needs. |
| Avoid labeled jumps | The Java scoring advice has no direct Python equivalent. Keep any Python guidance tied to an actual control-flow problem. |

#### Harness tips

Under Prevent, Banas advises keeping repository documentation accurate so it
can guide the agent (§3.2.1, p. 48). Use the current contract, tests, and
approved decisions to frame the work. If they disagree about a behavior the
change depends on, resolve that difference before the agent relies on it.

Under Reduce, Banas illustrates Claude Code’s `/simplify` on existing code
and shows how to narrow its goal to memory efficiency or removing duplication
(§3.2.3, p. 51). The transferable practice is to specify what a pass should
improve and check the result against the behavior the project needs. Command
availability depends on the harness. Rosette would carry the maintainer’s
chosen practices into the brief and explain how to judge the resulting edit.
[Banas, Chapter 3](https://livebook.manning.com/book/the-art-of-code/chapter-3)
[Worked harness guidance](../adopters/simplicity.md#guide-an-agent-through-a-simplification)

#### Companion checks

The companion Narrative Code skill asks the agent to review whether each
extraction earns its place. Its chunk budgets and call-level rules are concrete
prompt instructions. Chapter 3’s
reminder and report examples give us cases to check those instructions against,
particularly a named zero-point predicate and a forwarding method with no policy
of its own.
[Pinned companion skill](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/.agents/skills/narrative-code/SKILL.md)

The companion reminder listings retain the opt-in or gold-customer exception
and use a mock sender. The demonstrated sends establish little about behavior
when delivery raises. The companion entry point for listing 3.5 calls the
listing 3.4 service. The changed switch is evidence of the intended structure.
The sample invocation exercises the earlier implementation. These two cases
give a reviewer concrete places to check the claimed behavior.
[Reminder listings](https://github.com/Cosjava/theArtOfCode/tree/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter3)
[Listing 3.5 entry point](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter3/listing35/ReportService.java#L49)

#### Translate the report strategy to Python

In §3.2.4, listing 3.5 accepts a format and rejects unsupported values at the
report service. Listing 3.6 accepts an implementation of one generation
operation, and its sample caller constructs the PDF generator. That moves
selection to the caller. A Python application that still accepts format names
from users needs an owner for selection and rejection at that input boundary.
[Companion switch and rejection](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter3/listing35/ReportService.java#L25-L31)
[Companion caller and forwarding method](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter3/listing36/ReportService.java#L42-L50)

Keep direct dispatch in the comparison when one module owns a small set of
formats. If callers already supply a renderer and the report code needs one
operation, compare a typed callable with the class-based version. A function
or a bound method can fill that role. If callers rely on named operations
such as checking renderer capabilities as well as rendering, compare a
structural `Protocol`. A class can own renderer state or resources while
exposing a single callable to a consumer. Trace adding HTML, where an unknown
format is refused, and how a render failure reaches its caller before
recommending a form. Apply the same review to later polymorphism examples.
[Python callable types and protocols](https://docs.python.org/3.14/library/typing.html#annotating-callable-objects)
[Python `Protocol`](https://docs.python.org/3.14/library/typing.html#typing.Protocol)

#### From the cases to the approach and back

The initial map associated simplicity with separating essential complexity from
its expression. The reminder example identifies a local cost in following
branches. Registration identifies a cost in recovering a story. The report
example identifies the work a known extension requires. A per-function score
can point to the first, while reading the entry point and tracing the proposed
extension expose the other two. History, constraints, or runtime evidence can
also be necessary before acting.

Give the author a way to state which behavior and outcomes must survive and
where a proposed change should make the code easier to work with. When the
draft changes, give the reviewer a location, the basis for a claim, and a
question they can check. In an independent review, use the available contract
and tests and identify which claims still need confirmation. A lower score at a
caller calls for looking at the callee and whether the extraction exposes a
useful concept. Revisit Chapter 1’s pricing case to check that a lower score
still preserves the difference between an absent discount and a valid zero
price. Revisit Chapter 2’s registration case to check that the reader can see
the purpose and endings even below the threshold. Those checks require reading
the data contract and the entry point. Prevent and Investigate also require
looking outside the code at current team decisions, history, and risk.

In an original Python example, a booking decision checks for a request, then an
available slot, then whether the duration is within the limit. It returns the
first applicable refusal or approves the booking. Compare three nested `if`
statements with a return for each refusal after its corresponding block,
and three guard clauses that keep the same priority. By inspection of the
published scorer, the nested decisions contribute 1, 2, and 3 points. The flat
decisions contribute 1 each. A single forwarding call to the original function
has a caller score of 0 and leaves the original 6 in the callee. The
[adopter exercise](../adopters/simplicity.md#try-a-review) runs these drafts
with `gz-mindload` 0.1.1. For a behavior check, use no request,
an occupied slot with an over-limit duration, a free slot with an over-limit
duration, and a free slot at the limit. For a readability check, ask a reader to
locate and explain the priority when two refusals could apply.
[Python 3.14 conditional semantics](https://docs.python.org/3.14/reference/compound_stmts.html#the-if-statement)
[Published gz-mindload 0.1.1](https://pypi.org/project/gz-mindload/0.1.1/)
[Scorer source at the publishing revision](https://github.com/tvproductions/gz-mindload/blob/911889b7d4be8e098dc2c159bcf3968782656b71/src/gz_mindload/cognitive.py)

In a small import utility with two stable file formats, direct dispatch keeps
recognition and the unsupported-format outcome visible. If independent
integrations need to add parsers, compare which files and callers a third parser
would change under direct dispatch and an extensible design. Check the
unsupported-format outcome in each.
A low dispatch score establishes little about the cost of adding a parser,
and a registry adds a place for the maintainer to search. This is a case
for the developer to decide using actual extension requirements.

The working proposal is to organize guidance around decisions developers face
in a change. The evidence can include a local measurement, the story a reader
can reconstruct, or the cost and risk of a concrete change. Ask whether
Chapter 4’s data-modeling cases fit that approach or require a different
distinction. The six levers remain chapter evidence for that discussion.

The [scorer handoff](gz-mindload-chapter-3.md) records the reproduced
recursion finding and the limits of the comparison with SonarPython.

### Chapter 4, pp. 59–82 and Appendix A.2

| Section | Observation and question for Rosette |
| --- | --- |
| Opening, pp. 59–61 | The five plots from Chapter 2 describe work on data. The `PhysicalProfile` example makes the role of the object and the units visible. Distinct height and weight types also let the Java compiler catch swapped arguments. Those are separate benefits. Clear parameter names might give the reader enough information when the values are used locally. |
| §4.1.1, pp. 61–63 | Counting products by country mutates a shared list through a second reference, so the next count has lost data. Banas compares copying, a read-only traversal, and starting with an immutable collection. A fixed reference can still reach mutable data. Test repeated calls on the same input and check what the caller can still see. Keep deliberate state changes where the domain or framework needs them. |
| §4.1.2, pp. 63–67 | Listing 4.1 contrasts public fields with a Java carrier whose accessors, constructors, equality, representation and builder obscure two names. The line-count estimate illustrates the cost of that design. A builder makes a long positional call readable, but adds a construction path. Ask which operation protects consistency and which exists to serve the language or framework. Named arguments are a simpler option in Python when only the call site needs clarification. |
| §4.2, pp. 67–68 | Banas brings data to the foreground and lets behavior follow its shape. She uses that approach within object-oriented code and keeps useful behavior where it belongs. Inspect which operations use only a value’s own data and which coordinate effects or other objects. |
| §4.2.1, pp. 68–71 | The record diagram and listing 4.2 make components visible and show what the compiler supplies. The compact constructor example transforms inputs before storing them, so its normalization is a behavior choice. Many record components can still make a positional constructor difficult to read. Group fields that belong together, or use a construction mechanism that makes the call clear. Python frozen dataclasses cover some of the same ground. |
| Exercise 4.1 and Appendix A.2, pp. 70–71, 211 | The Employee rewrite reduces boilerplate and asks the reader to inspect representation, equality, and hashing. It also adds rejection of negative age and salary and an age-based predicate. Record accessors also differ from the original getters. Those changes are visible to callers. Compare equal values, acceptance at zero, rejection below zero, and both sides of the predicate’s stated boundary. The example’s predicate belongs to the exercise. |
| §4.2.2, pp. 71–73 | Small carriers can represent values, settings, transfers, grouped arguments, composite keys, or a method’s result. Listing 4.3 gives the profile explicit units and checks ranges at construction. The category enum expresses a closed set. Ask who owns the vocabulary and what can happen when new input arrives. |
| §4.2.2, pp. 73–75 | The routing example moves from matching the whole profile to binding the components the branch needs. The book leaves one classification procedure outside the teaching example. In Python, compare an ordinary branch with a class pattern and guard. Choose the expression that shows the real distinction with the least interpretation at the call site. |
| §4.2.2, pp. 75–78 | Listing 4.4’s generic result and nested map obscure positional meaning and the grouping dimensions. Listing 4.5 names the result fields, names the two dimensions of the key, and flattens the aggregation. Listing 4.6 names the major steps so the entry point can tell the story. Inspect the data changes and the narrative extraction separately. A useful hierarchy can still be the right shape for callers who navigate it. |
| §4.3 and summary, pp. 78–82 | Identify the data first. Name its meaning and units, enforce meaningful invariants near construction, constrain closed sets, and prefer immutable snapshots when mutation has no role. Let the clearer model remove interpretation work from the surrounding behavior. Keep an existing representation when an added type provides little protection or readability. |
| Clarity of Intent skill, pp. 80–81 | The prompt separates diagnosis, revision, audit, and reporting. It asks about origin, lifespan, state, unit, and public boundaries before changing a model. It recommends running the audit because a later revision can weaken an earlier decision. The reviewer needs actual input and output evidence when public records, generated types, or persisted data are involved. |

#### Companion checks

The companion snippets demonstrate the repeated country-count failure and the
read-only traversal. In listings 4.4–4.6, the toy classification uses a random
stand-in for one branch. Compare the representation and aggregation on fixed
category inputs. The chapter introduces a percentage by group, while the
listings divide each count by the entire population and rank groups by raw
count. That count gives the same ordering as dividing every count by the same
population total. A reader who expects the rate within each group could get a
different ordering. Naming a result `Percentage` leaves the denominator
unresolved. The published companion’s `Percentage` carrier also has no
range check. The result’s list comes from the stream in the demonstrated path,
while the record constructor itself can receive another list.
[Pinned companion examples](https://github.com/Cosjava/theArtOfCode/tree/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter4)
[Listing 4.6](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter4/listing46/BmiService.java)

The companion skill starts with naming and proceeds to stronger changes. It
asks the agent to preserve public contracts, explain departures, and remove
indirection that adds little value. Its audit asks whether broad categories of
signals have been addressed. Apply the book’s case for restraint when reading
those questions. A genuine hierarchy and a clear, local primitive are both
legitimate outcomes. Removing a repeated guard requires knowing that all the
relevant construction paths already establish the invariant.
[Pinned Clarity of Intent skill](https://github.com/Cosjava/theArtOfCode/blob/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/.agents/skills/clarity-of-intent/SKILL.md)

#### From the cases to the approach and back

The Chapter 3 proposal starts with a decision a developer faces and the evidence
that would inform it. Chapter 4 sharpens what the author needs to specify before
the first draft. Write down the parts of the data contract that affect the
decision, including what a value represents, units and denominators, permitted
states, who may modify it, and which callers or stored records depend on its
shape.

The purpose of showing a recommendation is to help the developer improve their
own judgment. Rosette should make its choice and reasoning inspectable. Show
the case that supports the recommendation, a plausible alternative, and the
condition under which it would make a different choice. If the developer
corrects a premise, explain how that changes the recommendation. Look for
evidence that the developer can apply or revise the same reasoning in another
case.

The [queue exercise](../adopters/data-modeling.md) tests that distinction. A
queue with eight failures out of forty jobs has the larger failure count. A
queue with three failures out of five has the higher failure rate. A named
result can convey the chosen measure. Unequal group sizes expose whether the
calculation implements it. Include a queue with no jobs and a queue with jobs
and no failures to revisit Chapter 1’s treatment of absence and zero. Revisit
Chapter 2 by checking what the result tells the caller before they open the
implementation. Revisit Chapter 3 by comparing a precise name, a carrier with
an enforced invariant, and a changed aggregation. Each addresses a different
source of difficulty.

In this case Rosette can recommend ranking by rate when the report compares
reliability and by count when it assigns investigation work. It can recommend
keeping the count-based order during a behavior-preserving rewrite. Showing
how the report’s purpose changes the recommendation gives the developer a
way to reason through the next case.

This chapter also gives a case for restraint. An internal call with one
duration can use an explicit keyword such as `timeout_seconds`. A configuration
boundary that accepts a timeout and a retry delay from outside may need to
validate types and units independently. A `NewType` can distinguish values in
typed Python code. The runtime still needs a validation path when inputs can
violate the contract. A frozen dataclass can protect attributes from
reassignment. An input list needs separate treatment if a snapshot must stay
stable. Pydantic can validate external input, with coercion and rejection chosen
according to the existing contract. These are candidate practices for specific
cases.
[Python 3.14 typing](https://docs.python.org/3.14/library/typing.html#typing.NewType)
[Python 3.14 dataclasses](https://docs.python.org/3.14/library/dataclasses.html#frozen-instances)
[Pydantic strict mode](https://docs.pydantic.dev/latest/concepts/strict_mode/)

Carry the distinction into Chapter 5. First ask what the model must guarantee
and how a caller will see it. Then ask whether the syntax expresses the
distinction clearly and whether it requires a reader to infer new rules.

### Chapter 5, pp. 83–94 and Appendix A.3

| Section | Observation and question for Rosette |
| --- | --- |
| Opening and §5.1, pp. 83–85 | The opening type-dispatch comparison removes manual casts and puts recognition beside use. Banas compares cognitive effort, concision, readability, closeness to the problem, and safety. These are signals to inspect together. The promotional policy belongs in the campaign context because it can vary independently of the book model. |
| §5.1.1, pp. 85–86 | The traditional Java switch scores 1 but needs a mutable temporary, repeated assignments, and explicit breaks. The pocket case falls through and its message is overwritten. Before recommending a rewrite, show the specific wrong outcome and establish whether fixing it is part of the change. |
| §5.1.2, pp. 86–87 | The enhanced switch also scores 1. It returns the selected result, binds the subtype’s value without a cast, and removes accidental fall-through. The sealed hierarchy lets the compiler check coverage of its permitted types. An exhaustive set of type cases still leaves input preconditions, such as how the caller handles null. |
| §5.1.3, pp. 87–88 | Kotlin’s familiar conditional chain scores 4 in the book. It remains readable because the tests are direct, the conditional returns a value, and smart casts give the branch access to the subtype. The explicit fallback gives an outcome for an unsupported type, while the chain can still compile after a subtype is added. |
| §5.1.4, pp. 88–89 | Kotlin’s sealed hierarchy and `when` expression put each recognized type next to its result and let the compiler check coverage. Preserve both facts when translating the lesson. A match-like syntax by itself does little to constrain the set of variants. |
| §5.1.5, pp. 89–90 | Haskell’s algebraic data type puts the set of variants in the declaration. The function’s equations follow that shape and bind only the fields they use. Banas’s example scores 0. A missing equation is detectable through GHC’s incomplete-pattern warning when enabled. Treating that warning as an error is a separate build choice. |
| §5.2, pp. 90–92 | A method reference leaves the callback parameters implicit. A lambda makes the arguments visible. A loop shows the binding, types, and effect on separate lines. Later, Kotlin scope functions compress truncation, link normalization, logging, and formatting into a branch. The extracted version lets the reader scan the format cases. Verify the original effects in the helpers when the goal is a refactor. |
| AI sidebar and summary, pp. 92–94 | Banas offers three ways to guide an agent according to team fluency, conventions, and the project’s minimum language version. An idiom can earn its place by improving clarity, safety, or closeness to the problem. Ask the agent to show which benefit it found in this case and when it would choose another form. |
| Exercise 5.1 and Appendix A.3, pp. 93, 211–212 | The two number converters retain the null sentinel, convert the three supported number types, and reject other types. The enhanced switch may express the type-to-result mapping more directly. The fallback remains necessary because the input type is open. For review, exercise null, an integer, fractional values, and an unsupported numeric type. |

#### Companion checks

The companion’s traditional switch keeps the deliberate fall-through and uses
different sample messages from the printed comparison. The enhanced version
matches the book subclasses and uses the digital subtype’s link. Those sources
illustrate the control-flow change. They cannot serve as identical-output
fixtures without aligning the inputs and expected messages. The companion
exercise includes an unsupported number in both sample runs, making the fallback
easy to inspect.
[Pinned Java examples](https://github.com/Cosjava/theArtOfCode/tree/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/src/main/java/chapter5)

The companion skill selects a preference for familiar, balanced, or more
expressive idioms and then applies the matching prompt. That is a way for a
team to steer a draft. For Rosette’s coaching goal, the selected preference
needs to be visible alongside a reason tied to the case. Comparing two drafts
helps a developer decide whether their current preference serves the change.
[Pinned Expressiveness skill](https://github.com/Cosjava/theArtOfCode/tree/5d0df906f1f34a38209fec7c6bd0090a43f3cf61/.agents/skills/expressiveness)
[GHC incomplete-pattern diagnostics](https://downloads.haskell.org/ghc/9.14.2/docs/users_guide/using-warnings.html#ghc-flag--Wincomplete-patterns)

#### From the cases to the approach and back

Use earlier chapters to hold the comparison steady. Chapter 4 supplies the
data variants and their meaning. Chapter 2 supplies the story the reader
should be able to recover. Chapter 3 supplies one local measure. Then ask
what each expression exposes, which mistakes it prevents, and what the reader
must already know to make sense of it. Java’s equal-scoring switches show why
these questions still matter when the metric stays the same.

The [import outcome exercise](../adopters/expressiveness.md) compares explicit
type tests with class patterns over the same three Python variants. The
patterns group a variant with the field its branch needs. Both drafts can ask
a checker to catch an added variant using `assert_never`; the observed
guarantee depends on the declared union and running the check. For an ordered
set of thresholds, direct conditions can expose the order more readily.
Discuss which forms work for the actual readers. Preserve error behavior when
changing syntax and call out any deliberate behavior correction.
[Python 3.14 match semantics](https://docs.python.org/3.14/reference/compound_stmts.html#the-match-statement)
[Python 3.14 exhaustiveness helper](https://docs.python.org/3.14/library/typing.html#typing.assert_never)

In the local exercise run, Python 3.14.11 produced the same output from both
drafts for each declared case and reached the assertion for an unexpected
value. The locked ty 1.3.0 accepted both drafts with the original union.
Adding `Cancelled` to the union without adding a branch produced one
`type-assertion-failure` per draft at its `assert_never` call.

Rosette’s recommendation should name what the developer can see or check in
one draft, show what it would choose under a different constraint, and leave
the developer with a way to make that comparison on the next change. Carry
this into Chapter 6 where concise pipelines meet state and effects.

### Cross-checks from later sections

### Absence and representation

In §1.2, pp. 5–10, the price example distinguishes an unavailable price from an
available base price and a present discount. Banas shows how expressing absence
directly can give the pricing rule a clearer shape. She also reserves a place for
a straightforward null check when a chain of operations would obscure the rule.
In §4.3, pp. 78–82, she similarly asks what an additional type protects or makes
legible. In a Python example, compare a direct branch and an explicit domain
representation with the same behavior. Include a valid zero-valued discount to
make the distinction between absence and falsiness observable. The need is to
show why the representation fits this case.

### Cleaning and the ending

In §2.1.2, pp. 15–16, moving old activity logs out of a live table illustrates
Cleaning because the operation controls accumulation. If the user’s purpose is
preservation and retrieval, §2.1.4 gives us the Archiving plot. In §2.5, pp. 33–35,
Banas asks the developer to define both endings early and give partial failure a
clear outcome. The lean storage discussion in §8.4.3, pp. 151–152, puts cleanup
in the context of the project’s retention policy. An exercise can compare
a batch with nothing eligible and a batch that removes some objects before it
fails. The policy and the caller’s understanding of the result need to be visible
to the reviewer.

### Brevity, expressions, and pipelines

The promotional-message example in §5.2, pp. 90–92, already uses idiomatic Kotlin.
It becomes easier to follow when the type selection stays visible and the work of
formatting the digital-book case moves behind a meaningful name. In §6.3.3,
pp. 112–113, Banas offers two ways to simplify a long pipeline. The developer can
group operations by purpose or split the pipeline into stages with a named
intermediate value. Compare those moves with keeping a small expression inline.
A reduction in the caller’s complexity score can prompt review. The reader still
has to decide whether the extracted code made the overall job easier to follow.

### An export that fails under concurrent load

In §10.3.4, pp. 206–207, Banas describes spreadsheet exports that worked locally
and exhausted the heap under simultaneous production use. She uses evidence from
production to choose between competing explanations. The change moves from
retaining a workbook in memory to batching rows and writing to temporary storage,
while preserving the export feature. This connects memory efficiency, resilience,
and creative investigation. A reviewer needs workload and resource evidence here.
A code location alone cannot establish that the export will fail or that streaming
will preserve its contract.

## Reconcile the passes

Use the section readings to validate the working map in both directions. The
composition in figure 1.1 makes creativity central and durability the foundation.
The pricing example supports that interpretation by showing how the same choice
affects several qualities. It also distinguishes an improved representation from
an improvement in the story. That gives us two different things to look for when
reviewing any proposed Python translation.

The export case tests the reach of that map. Guidance may need to ask for a
production measurement or a competing hypothesis. The Cleaning case shows that
the same operation can express different plots. The pipeline case shows that two
revisions can both be faithful to the book. Those differences should shape what
Rosette asks of authors and reviewers. Then use the map to go back to the sections
and find what the examples may have missed, such as the conditions that make
intervention worthwhile or the scope of the effects being considered.

Keep a chapter inventory as the readings accumulate. For each possible product
behavior, name the passage, the reader’s decision, the evidence they can obtain,
and a case that would make the proposed guidance wrong. For each principle in
the inventory, identify where it appears in an authoring or review example and
where more reading is needed. Use several contrasting Python cases to work out the
first scope before designing a common interface.
