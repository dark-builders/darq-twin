# The airlock without its interlock

An airlock has two doors, and they must never both be open. A ready door may open, but it is not open yet. Each sentence of this plan sounds right, and still both doors can open.

![An airlock in space, with somebody inside. Four steps: the inner door is ready, the outer door is ready, the inner door opens, and the outer door opens too. Both are open, and the air and the person are pulled out: broken after 4 steps](../../docs/assets/airlock_without_interlock.svg)

> - **AC1** A shut door gets ready. (P1)
>   - If the door is shut and the other door is not open, it becomes ready.
>   - If the door is shut and the other door is open, it stays shut.
> - **AC2** A ready door is opened.
>   - If the door is ready, it becomes open.
> - **AC3** An open door is shut.
>   - If the door is open, it becomes shut.
> - **P1** The two doors are never both open.

The airlock is the one from [Blood's page](https://blood-lang.org/#verify), written here as a plan. The repaired plan is in [the airlock with its interlock](../airlock_with_interlock/).

## What `explore` says

![explore says BREAKS for the airlock: P1 is broken after four steps, and now the inner and the outer door are open](../../docs/assets/explore_airlock_without_interlock.svg)

<details><summary>The same as text, to select and copy</summary>

```text
✖ [BREAKS] airlock: a promise can be broken

  P1 ✖ broken  airlock.md:19
  never  inner: Open
  and    outer: Open

  trace: the shortest way, 4 steps
  1  SomebodyWorksInnerDoor  inner: Shut → Ready
  2  SomebodyWorksOuterDoor  outer: Shut → Ready
  3  SomebodyWorksInnerDoor  inner: Ready → Open
  4  SomebodyWorksOuterDoor  outer: Ready → Open
  ✖  now                     inner: Open
                             outer: Open

  9 situations
```

</details>

The exit code is 1, because this example is wrong on purpose.

## What to look at

- **The order.** Both doors are ready before one of them opens. Each check was right at its moment, and nobody checks again when a door opens. No single sentence is wrong. Only the order shows the mistake.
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
| `airlock_without_interlock.blood` | The types |
| `airlock.json` | The rules |
| `airlock_without_interlock_tests.blood` | A test that P1 breaks after four steps |
