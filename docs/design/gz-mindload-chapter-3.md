# Chapter 3 notes for gz-mindload

Rosette needs a located, versioned measure of Python control flow for
comparisons such as a nested decision, guard clauses, and a forwarding
function. The project consuming the score decides how to apply a ceiling.
The reading and the maintainer’s judgment explain whether a proposed
change makes the code easier to follow.
[Chapter 3 reading](book-scope.md#chapter-3-pp-3858-and-appendix-a1)
[Rosette’s working design](../adopters/design.md)

## Reproduced finding for the scorer

`gz-mindload` 0.1.1 gives a recursion point to a function that calls its
same-named parameter. The call resolves to the parameter. In the reproduced
case, the supplied callable is a separate function.

```python
def apply_callback(callback):
    return callback()


def dispatch(dispatch):
    return dispatch()


def count_down(n):
    if n:
        return count_down(n - 1)
    return 0
```

Save the example as `callbacks.py` and run
`uvx --from gz-mindload==0.1.1 --python 3.14.11 gz-mindload --json callbacks.py`.
The observed results were 0 for `apply_callback`, 1 for `dispatch`, and
2 for `count_down`. Both callback functions returned the same result when
called with the same input. The expectation for `dispatch` is 0 under the
engine’s rule that an ordinary call costs nothing. The countdown is the
positive control with one branch and one direct recursive call.

The released scorer matches the call to the function’s name. When a
parameter has that same name, Python resolves the bare call to the parameter.
The `gz-mindload` 0.1.2 patch applies this parameter rule to the recursion
check. Its regression covers all five parameter forms and preserves the
point for a direct `self` call even when a parameter has the same name.
[Python name binding](https://docs.python.org/3.14/reference/executionmodel.html#binding-of-names)
[gz-mindload 0.1.1](https://pypi.org/project/gz-mindload/0.1.1/)
[Scorer source at the publishing revision](https://github.com/tvproductions/gz-mindload/blob/911889b7d4be8e098dc2c159bcf3968782656b71/src/gz_mindload/cognitive.py)
[Patch commit](https://github.com/tvproductions/gz-mindload/commit/5cd6d79070c4ac62c8a469248c58afe702c88015)

The patch passed the scorer’s 32 tests and its repository verification. The
local wheel passed all 42 cognitive fixtures from Rosette’s adopted GZ Lite
revision on Python 3.14.11. Its CLI scored `dispatch` at 0 and the recursive
countdown at 2. This is evidence for the unpublished wheel. A released scorer
and measurement against Rosette’s own sources remain open.
[Pinned fixture set](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/tools/engineering/fixtures/cognitive-v1.json)

## Describe the relationship to Sonar precisely

Banas explains the Sonar method with Java examples. Sonar’s Python S3776
rule uses a configurable threshold and tests the default boundary at 15 and
16. The published `gz-mindload` release implements its own Python AST
rules. It measured 1 for the filter in
`return [value for value in values if value > 0]`. GZ Lite’s prepared fixture
contract explicitly counts comprehension filters. The inspected SonarPython
visitor has no corresponding increment for a simple comprehension filter.
That comparison comes from source inspection. We have no SonarQube execution
for that fixture.

Document the supported Python counting rules and any deliberate differences.
If an adopter needs to compare results across tools, use the same sources
and record both tool versions. Keep Sonar rule findings, raw `gz-mindload`
scores, and GZ Lite’s qualification status traceable to their own sources.
Publishing a scorer gives us a candidate for qualification under the starter
policy.
[Sonar Python rule and examples](https://github.com/SonarSource/sonar-python/blob/9ae0129e3f7b41be37b3b128e4b6447b467c278a/python-checks/src/main/resources/org/sonar/l10n/py/rules/python/S3776.html)
[SonarPython scoring visitor](https://github.com/SonarSource/sonar-python/blob/9ae0129e3f7b41be37b3b128e4b6447b467c278a/python-frontend/src/main/java/org/sonar/python/metrics/CognitiveComplexityVisitor.java)
[GZ Lite cognitive integration policy](https://github.com/tvproductions/gzlite/blob/f96c1af578ea826b1eb9cb60d5d136af9e44d00f/docs/engineering/cognitive-integration.md)
