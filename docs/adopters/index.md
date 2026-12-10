# Rosette

Rosette is a Python code-quality library in development. It will help you
direct a coding agent before it writes and through each revision. It will also
help you review a change yourself, using questions you can answer from the
code, tests, and project decisions.

Rosette will explain the choices behind its drafts and recommendations so you
can learn to recognize the same tradeoffs, challenge the reasoning, and refine
your judgment on future changes.

You can use this guide while the library takes shape. Try one of its exercises
on a bounded Python change, then see whether you can explain the draft to
another maintainer and reproduce the evidence behind your judgment.

## Read and try

- [How Rosette would guide a change](design.md) shows the decisions behind
  the working design and follows one change through authoring and review.
- [How we derive guidance](method.md) follows a claim from the book into a
  Python example and back again. Use it to understand how practices get
  proposed and what your team decides when it adopts them.
- [Give a change a clear story](narrative.md) asks what a reader should be
  able to explain from the code. Use it to prepare a brief or review the
  change’s entry point.
- [Decide what to simplify](simplicity.md) walks through a booking decision.
  It shows what a cognitive complexity score can tell you and what you
  still need to check.
- [Make the data contract visible](data-modeling.md) compares failure counts
  with failure rates. Use it to check what a model promises and whether its
  calculation delivers that promise.
- [Choose syntax that shows the rule](expressiveness.md) compares conditional
  code and class patterns. Use it to see what the syntax reveals and where
  any guarantee about missing cases comes from.

## Where the project stands

This guide draws on the first five chapters of Sandrine Banas’s *The Art of
Code*. The readings and examples will inform the library’s design. The Python
library and its two workflows are planned, and the examples here are
exercises you can use with your current tools.
[The Art of Code](https://www.manning.com/books/the-art-of-code)
[Rosette roadmap](https://github.com/tvproductions/gz-rosette/blob/main/ROADMAP.md)
