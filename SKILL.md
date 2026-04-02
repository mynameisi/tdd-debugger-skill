---
name: tdd-debugger
description: Fix a recurring or hard-to-reproduce bug using a TDD (Red→Green→Refactor) workflow. Use when: a cron job or script keeps timing out or silently failing; a bug needs a reproducible test before fixing; someone says "fix this properly", "don't just patch it", "write a test first", or "use TDD". Produces: a pytest test file (RED), code fix (GREEN), and a passing test suite — all committed.
---

# TDD Debugger

Fix bugs with tests, not guesswork. Red → Green → Commit.

## Workflow

### 1. Diagnose — understand the failure first

Before writing any test, answer:
- What is the **observed symptom**? (timeout? wrong output? crash?)
- What is the **root cause**? (slow network? missing guard? wrong default?)
- What **measurable property** would a fixed system have?

Use logs, source code, and timing data. Do not skip this step — tests written without understanding the cause will pass for the wrong reasons.

### 2. RED — write failing tests

Create `tests/test_<module>.py` next to the script under test. Tests must:
- **FAIL before the fix** — run them first to confirm
- Cover the root cause directly (not just symptoms)
- Be fast (mock network I/O, file I/O, subprocesses)
- Use `unittest` + `unittest.mock` (no extra deps unless already in the project)

See `references/test-patterns.md` for reusable patterns (timeout budget, subprocess mock, file I/O mock).

```bash
python3 -m pytest path/to/tests/ -v   # confirm RED
```

### 3. GREEN — implement the fix

Change only what the tests require. Common fixes:
- Add a `GlobalBudget` / timeout guard class
- Reduce default timeouts
- Add early-exit guards in loops
- Pass budget/timeout through the call chain

Iterate until all tests pass:
```bash
python3 -m pytest path/to/tests/ -v   # confirm GREEN (all pass)
```

### 4. Commit

```bash
git add <changed files>
git commit -m "fix(<module>): <one-line summary>

TDD approach:
- RED: <N> tests covering <what>
- GREEN: <what changed>

<optional: timing/budget numbers>"
```

---

## Practical Guidelines

**Mock at the boundary.** Mock `http_get`, `subprocess.run`, `open`, `load_json` — not the logic under test.

**Test the contract, not the implementation.** Assert on public API signatures and return values, not internal variable names.

**One test = one property.** Short test methods are easier to debug when they fail.

**Budget/timeout bugs follow a pattern** — see `references/timeout-budget-pattern.md` for the `GlobalBudget` template ready to drop into any Python script.

**Confirm RED before GREEN.** If a test passes before the fix, it's not testing the right thing.
