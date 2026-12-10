# Reading Banas to establish Rosette’s scope

Working notes on Sandrine Banas’s *The Art of Code*. Page numbers refer to the
printed pages of the book. Chapters 1 and 2 have a first section-by-section
reading. The later examples are cross-checks for those readings. The inventory and
product scope are still open.

## Read from the examples up

Read each section in context and keep its examples, counterexamples, exceptions,
figures, exercises, and companion instructions with the claim they support.
Describe what Banas changes and what she preserves before drawing a conclusion
for Rosette. Use external sources where a particular Python translation or
practice needs support. Keep the resulting decision traceable to the book and
make the contribution of the external source explicit.

### Chapter 1, pp. 1–12

| Section | Observation and question for Rosette |
| --- | --- |
| Opening and §1.1, pp. 1–4 | The city example changes how a reader encounters the business purpose. The Hardy analogy and figure 1.1 explain why Banas looks at how ideas fit together. Purity taken too far can damage simplicity and readability. Ask what combination serves the case. |
| §1.1.1, storytelling | The author wants the logic to be memorable and engaging as well as legible. Ask what a reader can explain after reading the entry point. |
| §1.1.2, simplicity | The developer manages complexity as software grows. Ask which part of a difficult rule comes from the problem and which part comes from its expression. |
| §1.1.3, clarity of intent | Make the data and its meaning explicit so behavior can organize around it. Ask whether a reader can tell what a value means at its point of use. |
| §1.1.4, expressiveness | Language features serve clear and concise expression. Ask what the chosen construct makes easier to see. |
| §1.1.5, purity | Predictable transformations help people test, understand, and reuse behavior. Ask which effects matter to the reader and where they are visible. |
| §1.1.6, sustainability | The work consumes computation, memory, storage, bandwidth, and hardware. Ask which resource a proposed improvement affects and how we know. |
| §1.1.7, durability | The design should be able to evolve under uncertainty. Ask what change a maintainer can make without losing the behavior people rely on. |
| §1.1.8, creativity | The developer finds a workable design under real constraints. Ask which constraint changed the choice and what other option the developer considered. |
| §1.2 and §1.2.1, pp. 5–10 | Figure 1.2 establishes that pricing details imply a base price. Listing 1.1 defensively checks it again. Listing 1.2 makes the caller contract explicit while the branches still dominate the method. Listing 1.3 and figure 1.3 show a path through the data that preserves absence. The exception variant changes the contract when a missing price is abnormal. The historical sidebar and the caveats about wrappers give reasons to examine how absence is expressed in the language at hand. |
| §1.2.2, pp. 10–12 | Banas traces the pricing revision across simplicity, purity, intent, expressiveness, narrative, creativity, and durability. The agentic sidebar ties comprehension debt to decisions the maintainer cannot reconstruct. The design must give the developer a way to see and steer changes in meaning across drafts. |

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
| §2.5, ending and exercise | Decide success, failure, partial failure, recovery, and resource release. The exercise asks a colleague to read the revised result. That is direct evidence of whether the story can be followed by someone who did not write it. |
| Narrative Code skill discussion, pp. 35–37 | The book defines chunks and extraction boundaries concretely for agents, gives examples of narrative levels, and asks the agent to audit and show the call structure. The author still assigns the final narrative judgment to the human. Compare the prose’s typical counts with the companion skill’s looser budgets when deriving guidance. |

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
