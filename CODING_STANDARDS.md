# Code Standards

The **fuzzy** conventions the `agent:review` brake enforces — the ones a deterministic check can't express. Deterministic rules live in the brakes (`ruff`, `mypy`, `pytest`, `gitleaks`, `bandit`, `pip-audit`); this file is only for what a careful human reviewer would catch but a linter can't.

**This file starts empty on purpose.** Standards are *earned*, not guessed: each one should come from a real miss surfaced by `/retro`, not from speculation about code that doesn't exist yet. An invented rule is sediment before it is ever useful.

**How it grows**

- When a run gets something wrong that the brakes didn't catch, run `/retro`. For each finding, decide:
  - **Can it be a deterministic check?** (a lint rule, a test, a custom script) → build the check. It guards the repo every time, where the review agent is probabilistic and may miss it again. *Prefer this.*
  - **Is it genuinely fuzzy** — un-mechanizable judgment? → add a short rule below.
  - **Is it a process rule** (about workflow, not about the diff)? → it belongs in the spec or config, not here.
- Keep it lean. Prune no-ops (lines you can delete without changing the agent's output) and duplicates whenever the file grows.
- Don't duplicate the other steering files: vocabulary lives in [`GLOSSARY.md`](GLOSSARY.md), design intent in [`docs/factory/SPEC.md`](docs/factory/SPEC.md). The review run reads all three.
- The **review** run enforces these standards; the implementer only writes a first draft. No run edits this file — it is a guardrail, curated by a human or `/retro`.

## Standards

- **The test DSL speaks the domain** *(from the #5 retro)* — the `given`/`when`/`then` helpers in [`tests/dsl.py`](tests/dsl.py) read in [`GLOSSARY.md`](GLOSSARY.md) vocabulary, conjugated by role: **given** future, **when** present, **then** past; say the same concept the same way across the three. *(The mechanical rules — `test_when_` naming, given/when/then usage, assert-only-via-`then`, mocks via pytest-mock — are enforced by `scripts/check_test_conventions.py` and ruff, not here.)*
- **Ports & adapters** *(from the #6 retro)* — technology-specific code (an HTTP client, a cloud SDK, a CLI) lives in its own `src/<pkg>/adapters/<tech>.py` and speaks only that technology; adapters are **pure functions over primitives** (a client/token + plain values in, plain values out — no injected callables, no held state); cross-adapter logic lives in a **use-case** and the entry point owns the I/O wiring; the domain reaches a vendor only *through* an adapter, never a vendor SDK directly for behaviour. Prefer a maintained library over a CLI subprocess unless the adapter records why. *(Where adapters exist, enforce independence + inward imports with import-linter.)* A structural violation here is **blocking**, not a deferrable nicety.
- **Tests are domain scenarios** *(from the #6 retro)* — assert what the system *does*. Never test an internal helper in isolation, and put conditions that always co-occur under a single `given`.
- **Mock the dependency, not our own code** *(hard factory rule)* — mock only the **external dependencies** our code calls (the SDK, subprocess, HTTP client), **never our own adapter functions**. The adapters then run for real and are covered **indirectly** by the scenarios; there are **no dedicated adapter tests**. Mocking an adapter function hides its bugs and leaves it uncovered. Coverage omits only the composition root (`__main__`), never the adapters.
- **Domain modeling** *(from the #21 retro)* — code vocabulary matches [`GLOSSARY.md`](GLOSSARY.md): one name per concept, no synonyms (coin or rename a term in both places together). Model a real-world link that joins several systems as **one cohesive type** holding all its parts, not a dict keyed by one part with the rest scattered.
