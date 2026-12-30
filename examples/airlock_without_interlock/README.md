# The airlock without its interlock

An airlock has two doors, and they must never both be open. Each sentence of this plan sounds right, and still both doors can open.

![Four steps. The inner door is cleared, the outer door is cleared, the inner door opens, and the outer door opens too: both are open](../../docs/assets/airlock_without_interlock.svg)

> - **AC1** A shut door is cleared.
>   - If the door is shut and the other door is not open, it becomes cleared.
> - **AC2** A cleared door is opened.
>   - If the door is cleared, it becomes open.
> - **P1** The two doors are never both open.

The airlock is the one from [Blood's page](https://blood-lang.org/#verify), written here as a plan. The repaired plan is in [the airlock with its interlock](../airlock_with_interlock/).

## What `explore` says

![explore says BREAKS for the airlock: P1 is broken after four steps, and now the inner and the outer door are open](../../docs/assets/explore_airlock_without_interlock.svg)

<details><summary>The same as text</summary>

```text
✖ [BREAKS] airlock: a promise can be broken

  P1 ✖ broken  promises, line 1 (airlock.md:19)
  never  inner: Open
  and    outer: Open

  trace: the shortest way, 4 steps
  1  SomebodyWorksInnerDoor  inner: Shut → Cleared
  2  SomebodyWorksOuterDoor  outer: Shut → Cleared
  3  SomebodyWorksInnerDoor  inner: Cleared → Open
  4  SomebodyWorksOuterDoor  outer: Cleared → Open
  ✖  now                     inner: Open
                             outer: Open

  9 situations, 0 where a type cut the walk
  no wrong answer was tried yet
```

</details>

The exit code is 1, because this example is wrong on purpose.

## What to look at

- **The order.** Both doors are cleared before one of them opens. Each check was right at its moment, and nobody checks again when a door opens. No single sentence is wrong. Only the order shows the mistake.
- **The line of the promise.** `airlock.md:19` is the sentence that breaks.

## Run it

The example runs from a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/airlock_without_interlock
blood run -- explore
```

If your Blood is newer than the version that this repository names, it asks once if it may download that one. Answer `y`.

## The files

| File | What |
|---|---|
| `airlock.md` | The plan: three criteria and one promise |
| `airlock_without_interlock.blood` | The types, 22 lines |
| `airlock.json` | The rules |
| `airlock_without_interlock_tests.blood` | A test that P1 breaks after four steps |
