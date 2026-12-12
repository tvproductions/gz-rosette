# Requirements

<!-- gzlite:records:v1 requirements sha256=190be900a12c3a5b6c5f3481322815f1fd6dea62ada17366b6c04d8f9c8fd9cc -->
- R-PRACTICE — Human\-edited code\-quality guidance
  - Title: Human\-edited code\-quality guidance
  - Statement: Derive guidance from close reading of Sandrine Banas’s The Art of Code and the companion material\.
  - Authority: locator: README\.md, revision: sha256:c07eb89dbf6524957609b067ff76cfda9d76a5da7be4cb0417e016a83decd220, availability: available
  - Constraints: Human maintainers select taste sets and approve changes to them\.; Keep each source’s scope, tradeoffs, and limits visible\.
  - Criteria: id: C\-TRACE, statement: Each adopted entry cites its source and provides a rationale, scope, example, and case for restraint\.
- R-PYTHON — Python first
  - Title: Python first
  - Statement: Demonstrate both workflows in Python before adding Go support\.
  - Authority: locator: README\.md, revision: sha256:c07eb89dbf6524957609b067ff76cfda9d76a5da7be4cb0417e016a83decd220, availability: available
  - Constraints: Prefer Astral and Pydantic practices where they fit\.; Use gz\-mindload for Python cognitive complexity evidence when applicable\.
  - Criteria: id: C\-PYTHON, statement: Demonstrate both workflows on a bounded Python change before selecting any Go work\.
- R-WORKFLOWS — Developer ownership across authoring and review
  - Title: Developer ownership across authoring and review
  - Statement: Help developers direct an agentic coding session and coach humans who review changes themselves\.
  - Authority: locator: README\.md, revision: sha256:c07eb89dbf6524957609b067ff76cfda9d76a5da7be4cb0417e016a83decd220, availability: available
  - Constraints: Agent\-guided authoring is the primary workflow\.; Keep decisions that require judgment with the human\.
  - Criteria: id: C\-AUTHOR, statement: Carry a developer’s chosen guidance from the first draft through revision and show evidence against it\.; id: C\-REVIEW, statement: Give a human reviewer questions, code locations, and evidence they can independently inspect\.
<!-- /gzlite:records:v1 requirements -->
