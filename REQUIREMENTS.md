# Requirements

<!-- gzlite:records:v1 requirements sha256=7813a4bb4f242180faa0656def9d6de0290bb8e9a3d7c51ad80cc36b1a72859f -->
- R-PRACTICE — Human\-edited code\-quality guidance
  - Title: Human\-edited code\-quality guidance
  - Statement: Derive guidance from close reading of Sandrine Banas’s The Art of Code and the companion material\.
  - Authority: locator: README\.md, revision: sha256:ef390bf04c56bcc6e2cba7f57af251841e3657aee94ad5baa3681fa459e6b515, availability: available
  - Constraints: Human maintainers select taste sets and approve changes to them\.; Keep each source’s scope, tradeoffs, and limits visible\.
  - Criteria: id: C\-TRACE, statement: Each adopted entry cites its source and provides a rationale, scope, example, and case for restraint\.
- R-PYTHON — Python first
  - Title: Python first
  - Statement: Demonstrate both workflows in Python before adding Go support\.
  - Authority: locator: README\.md, revision: sha256:ef390bf04c56bcc6e2cba7f57af251841e3657aee94ad5baa3681fa459e6b515, availability: available
  - Constraints: Prefer Astral and Pydantic practices where they fit\.; Use gz\-mindload for Python cognitive complexity evidence when applicable\.
  - Criteria: id: C\-PYTHON, statement: Demonstrate both workflows on a bounded Python change before selecting any Go work\.
- R-WORKFLOWS — Developer ownership across authoring and review
  - Title: Developer ownership across authoring and review
  - Statement: Help developers direct an agentic coding session and coach humans who review changes themselves\.
  - Authority: locator: README\.md, revision: sha256:ef390bf04c56bcc6e2cba7f57af251841e3657aee94ad5baa3681fa459e6b515, availability: available
  - Constraints: Agent\-guided authoring is the primary workflow\.; Keep decisions that require judgment with the human\.
  - Criteria: id: C\-AUTHOR, statement: Carry a developer’s chosen guidance from the first draft through revision and show evidence against it\.; id: C\-REVIEW, statement: Give a human reviewer questions, code locations, and evidence they can independently inspect\.
<!-- /gzlite:records:v1 requirements -->
