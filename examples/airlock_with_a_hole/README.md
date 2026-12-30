# The airlock with a hole in its plan

The plan of [the airlock with its interlock](../airlock_with_interlock/), without one sentence. The same four steps, and now nobody knows what the outer door does.

![Four steps. The inner door is cleared, the outer door is cleared, the inner door opens, and nobody says what the outer door does](../../docs/assets/airlock_with_a_hole.svg)

This sentence is missing:

```diff
  If the door is cleared and the other door is not open, it becomes open.
- If the door is cleared and the other door is open, it stays cleared.
```

## What `explore` says

![explore says HOLE for the airlock: each door has no entry in one situation, where it is cleared and the other door is open](../../docs/assets/explore_airlock_with_a_hole.svg)

<details><summary>The same as text</summary>

```text
○ [HOLE] airlock: the plan doesn't say what happens here

  SomebodyWorksOuterDoor has no entry in 1 situation

  trace: the way to the nearest one, 3 steps
  1  SomebodyWorksInnerDoor  inner: Shut → Cleared
  2  SomebodyWorksOuterDoor  outer: Shut → Cleared
  3  SomebodyWorksInnerDoor  inner: Cleared → Open
  ○  SomebodyWorksOuterDoor  no entry for
                             outer: Cleared
                             inner: Open

  SomebodyWorksInnerDoor has no entry in 1 situation

  trace: the way to the nearest one, 3 steps
  1  SomebodyWorksInnerDoor  inner: Shut → Cleared
  2  SomebodyWorksOuterDoor  outer: Shut → Cleared
  3  SomebodyWorksOuterDoor  outer: Cleared → Open
  ○  SomebodyWorksInnerDoor  no entry for
                             inner: Cleared
                             outer: Open

  8 situations, 0 where a type cut the walk
  no wrong answer was tried yet
```

</details>

The exit code is 1, because this example is wrong on purpose.

## What to look at

- **The question to the owner of the plan.** One door is open, the other one is cleared, and somebody works the cleared one. What happens? It could stay cleared, or it could open. The first answer holds, and the second one breaks P1. So the tool asks, and doesn't guess.
- **Two holes, one sentence.** The missing sentence is about both doors, and each door has its own step. So the tool finds the place twice.

## Run it

The example runs from a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/airlock_with_a_hole
blood run -- explore
```

If your Blood is newer than the version that this repository names, it asks once if it may download that one. Answer `y`.

## The files

| File | What |
|---|---|
| `airlock.md` | The plan: three criteria and one promise |
| `airlock_with_a_hole.blood` | The types, 22 lines |
| `airlock.json` | The rules |
| `airlock_with_a_hole_tests.blood` | A test that each door has one hole, and that the twin holds with the missing sentence |
