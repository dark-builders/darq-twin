# The airlock with its interlock

The repaired plan of [the airlock without its interlock](../airlock_without_interlock/). The same four steps, and now the outer door stays ready, because the inner one is open. The picture calls that blocked.

![An airlock in space, with somebody inside. Four steps: the inner door is ready, the outer door is ready, the inner door opens, and the outer door checks again and is blocked. The person and the air stay inside in this scene. Whatever the order of the steps, the two doors are never both open](../../docs/assets/airlock_with_interlock.svg)

Only the rule for a ready door, AC2, is different. That is the interlock:

```diff
- If the door is ready, it becomes open.
+ If the door is ready and the other door is not open, it becomes open.
+ If the door is ready and the other door is open, it stays ready.
```

## What `explore` says

![explore says HOLDS for the airlock: P1 is kept, in every order of the steps](../../docs/assets/explore_airlock_with_interlock.svg)

<details><summary>The same as text, to select and copy</summary>

```text
✓ [HOLDS] airlock: each promise is kept, in every order of the steps

  P1 ✓ kept

  8 situations
```

</details>

## What to look at

- **One situation less.** Without the interlock there are 9 situations, and in one of them both doors are open. Now no order leads there.
- **"It stays shut" and "it stays ready".** The plan says that the door stays as it is, so the entry says it too, such as `"next": {"inner": "Ready"}`. Without these four values the word is UNSURE: no wrong answer breaks P1, so P1 proves nothing. [The guide](../../docs/new-twin.md#6-what-each-word-asks-of-you) has the same with a garage door.
- **A product that says nothing.** `AirlockSays` has only `Nothing`. The doors move, and nobody hears an answer.

## Run it

The example runs from a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/airlock_with_interlock
blood run -- explore
```

If your Blood is newer than the version that this repository names, it asks once if it may download that one. Answer `y`.

## The files

| File | What |
|---|---|
| `airlock.md` | The plan: three criteria and one promise |
| `airlock_with_interlock.blood` | The types |
| `airlock.json` | The rules |
| `airlock_with_interlock_tests.blood` | A test that the twin holds, and that a ready door that opens beside an open one breaks P1 |
