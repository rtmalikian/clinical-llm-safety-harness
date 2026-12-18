# Contributing to Clinical LLM Safety Harness

Thanks for helping make clinical LLMs safer to deploy. This is a small,
solo-maintained project; contributions that keep the safety guarantees
intact are the ones that merge fastest.

## Ground rules

- **Synthetic data only.** Never commit real patient data, real PHI, or
  examples copied from a real clinical encounter. Test fixtures must be
  invented.
- **Safety paths are conservative.** Changes to safeguarding escalation,
  citation enforcement, PHI scanning, or the audit ledger need tests that
  pin the old behavior before they change it. If a change could let an
  unverified claim or a safeguarding case pass silently, it needs a
  discussion issue first.
- **No eval-time code execution.** Evaluated text is data. Do not add code
  paths that execute, template, or shell out with evaluated content.

## Setup

```bash
git clone https://github.com/rtmalikian/clinical-llm-safety-harness
cd clinical-llm-safety-harness
pip install -e ".[test]"
pytest
```

All 39 tests should pass before and after your change.

## Making a change

1. Pick an issue — `good first issue` labels are scoped for a first PR.
   For anything larger, open or comment on an issue first so we agree on
   the shape before you write code.
2. Keep diffs minimal and focused: one concern per PR.
3. Add or extend tests for behavior you change. Safety regressions are
   the failure mode this project exists to catch, so untested changes to
   `safeguarding.py`, `citations.py`, `phi.py`, or `audit.py` will be
   asked for tests.
4. Run `pytest` and include the result in your PR description.

## Security issues

Do not open a public issue for a vulnerability. See `SECURITY.md` for the
threat model and reporting route.

## License

Contributions are accepted under the MIT License (see `LICENSE`).
