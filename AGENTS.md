# AGENTS.md — open-short-drama-studio

## Project Invariants
- **Zero Runtime Dependencies**: Keep `drama_kit` pure Python stdlib (`requires-python >= 3.10`, `dependencies = []` in `pyproject.toml`). Never introduce third-party runtime dependencies.
- **Deterministic Gates First**: All quality gates in `drama_kit/gates.py` must be pure, deterministic functions returning typed `@dataclass` reports with explicit `passed`/`ready` flags, machine-readable `violations`/`issues`, and structured `metrics`/`checks`.
- **Consistent Public Surface**: Any new gate or CLI capability added in `drama_kit/gates.py` must be explicitly exported in `drama_kit/__init__.py` and covered in `tests/test_drama_kit.py`.

## Shift Left (Error Prevention)
Whenever a user corrects a mistake, requests rework, or you discover a bug, regression, or check failure:
1. Fix the issue and identify the root cause.
2. Push prevention as far left as proportional (avoid over-engineering):
   - **First**: Tighten dataclass schemas, input validation, or invariants so invalid states cannot pass silently.
   - **Second**: Add a deterministic gate check or targeted regression test in `tests/test_drama_kit.py` covering the failure class.
   - **Third**: Only update `AGENTS.md` if the pitfall cannot be enforced by code or tests.
3. Verify the fix and new guardrail using the commands below before reporting back (if a `shift-left` skill is available, follow its checklist).

## Verification Commands
```bash
python3 -m unittest discover -s tests -v
python3 -m drama_kit demo
```
