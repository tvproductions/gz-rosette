# gz-rosette

Rosette is a Python code-quality library in development. Its primary purpose is
to help developers direct coding agents before they write and examine their drafts
afterward. Its second purpose is to coach humans through their own code reviews.

Sandrine Banas’s *The Art of Code* governs the design. Rosette will turn close
readings into human-edited guidance with a source, a rationale, examples, and
limits. Project maintainers choose the applicable taste sets and judge the
tradeoffs. For Python, we favor Astral and Pydantic practices where they fit and
use `gz-mindload` for cognitive complexity evidence. Go follows the Python work.

See the [roadmap](ROADMAP.md) and [requirements](REQUIREMENTS.md).
See also the [further reading list](docs/design/further-reading.md) for books
we may consult as Rosette grows.

## Local verification

```bash
uv sync --locked
uv run --locked gzlite verify --project .
uv run --locked pre-commit run --all-files
```
