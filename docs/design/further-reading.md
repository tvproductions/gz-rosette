# Further reading

Sandrine Banas’s *The Art of Code* governs Rosette’s design. The books below
are candidates for extending the library’s skills and tools as new cases arise.
When a book informs a proposed practice, cite the relevant passage and record
the rationale, scope, and limits. Maintainers decide which practices to adopt.
[The Art of Code reading notes](book-scope.md)

- *The Programmer’s Brain* — Felienne Hermans
- *Code That Fits in Your Head* — Mark Seemann
- *A Philosophy of Software Design* — John Ousterhout
- *Tidy First?* — Kent Beck
- *The Art of Readable Code* — Dustin Boswell and Trevor Foucher
- *The Essence of Software* — Daniel Jackson
- *Data-Oriented Programming* — Yehonathan Sharvit
- *Beautiful Code* — Andy Oram and Greg Wilson (eds.)
- *Clean Code* — Robert C. Martin
- *Software Craftsmanship: The New Imperative* — Pete McBreen

## Four pillars for authoring and review

The common concern is the amount of context someone must reconstruct to change
code safely. Rosette’s working hypothesis is that making rules, assumptions, and
effects easier to find helps both human readers and coding agents. Use the same
candidate checklist in the authoring brief and the independent review of a
bounded Python change.

- [ ] **Bounded cognitive load.** Can you explain the rule from the entry point
  and the code that owns it? Use precise domain names and keep temporary state
  close to its use. Extract a step when its name clarifies the rule enough to
  justify another place to look. Reading leads include *The Programmer’s Brain*
  and *Code That Fits in Your Head*.
  [Banas §§2.3.3–2.3.5 and the Narrative Code companion](book-scope.md#chapter-2-pp-1337)
- [ ] **Deep modules and clear concepts.** Can you show what the interface
  promises, where its invariants are enforced, and where effects happen? Keep
  effects at their owning boundary and use immutable snapshots when callers
  need stable values. Add a type or interface where it protects a concrete
  contract. Reading leads include *A Philosophy of Software Design*,
  *The Essence of Software*, and *Data-Oriented Programming*.
  [Banas §3.2.4 and the Architecture Review companion](book-scope.md#read-architecture-for-both-durability-and-simplicity) ·
  [Banas §4.3](book-scope.md#chapter-4-pp-5982-and-appendix-a2)
- [ ] **Separated, reversible moves.** Can a reviewer inspect and verify a
  tidying independently of the behavior change? Run the same relevant behavior
  checks before and after the tidying. Use distinct commits or reviews where
  practical. If the steps must land together, explain the dependency and mark
  the behavioral diff. *The Art of Readable Code* is a lead for the individual
  tidyings. [Beck, *Tidy First?*, Chapter 16](https://www.oreilly.com/library/view/tidy-first/9781098151232/ch16.html) ·
  [Chapter 20](https://www.oreilly.com/library/view/tidy-first/9781098151232/ch20.html)
- [ ] **Codebase as prompt.** Which nearby example should a future contributor
  copy, and what makes it worth repeating? Check the example against the
  contract, tests, and adopted practices. Use an idiom that expresses the rule
  clearly for the team and works on the supported Python version. *Clean Code*
  is a further reading lead.
  [Banas, Chapter 1 agentic coding sidebar](book-scope.md#chapter-1-pp-112) ·
  [Banas, Chapter 5 AI sidebar and Expressiveness companion](book-scope.md#chapter-5-pp-8394-and-appendix-a3)

In the reservation-fee exercise, ask the author and reviewer to independently
locate the zero-versus-missing rule, identify who supplies the fee, and point to
the tests that distinguish those outcomes. Compare where each had to guess.
Use the diff and test results as evidence and ask the maintainer to judge
whether either draft makes the rule easier to explain.
[Python reservation-fee exercise](../adopters/method.md#try-the-judgment-on-a-fee-rule)
