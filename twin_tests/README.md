# darq-twin's own spec, as a twin

darq-twin checks its own plan. `spec.md` says what the tool has to do, and the twin in this folder says the same as types and data.

| File | What |
|---|---|
| `spec.md` | The spec: three promises, 22 criteria, and the ten points that HOLDS needs |
| `twin.blood` | The types: what somebody can ask the tool, and what it answers |
| `plan.json` | The rules. Each of its 113 sources names a line of the spec |
| `twin_tests.blood` | Eight tests of this twin |

## Run it

From a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/twin_tests
blood run -- explore
```

If your Blood is newer than the version that this repository names, it asks once if it may download that one. Answer `y`.

```text
✓ [HOLDS] darq-twin: each promise is kept, in every order of the steps

  P1, P4, P5 ✓ kept

  360 situations, 0 where a type cut the walk, 31 cases
  wrong answers tried:
    206 that people would hear and no promise forbids
    16 more where the walk would find something else
```

## What it shows

- **The first promise of the spec is "No false pass".** One test changes each answer of the plan to HOLDS, one at a time, and each time this promise has to break: `twin_tests.blood::if explore said HOLDS in place of any other word, P1 would break`.
- **Every source is checked.** The tool never opens `spec.md`. So one test reads all 113 sources, and each one has to name the right line of the spec.
- **The spec comes first.** Who changes the tool changes the sentence in `spec.md`, then its part in `plan.json`, and then the code. [AGENTS.md](../AGENTS.md) has the steps.
