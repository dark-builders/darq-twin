# The parcel locker

A locker that opens with a code. It is the example of [the README](../../README.md) and of [How it works](../../docs/how-it-works.md).

It has two islands, because the door and the screen share no fact. The door only answers what people do, and the screen greets.

> - **AC3** Three wrong codes lock the door, and it stays locked.
> - **P4** A locked door is never open.

## What `explore` says

![explore says HOLDS for the door, with P1, P2 and P4 kept, and HOLDS for the screen, with P3 kept](../../docs/assets/explore_parcel_locker.svg)

<details><summary>The same as text</summary>

```text
✓ [HOLDS] door: each promise is kept, in every order of the steps

  P1, P2, P4 ✓ kept

  5 situations, 0 where a type cut the walk
  wrong answers tried:
    12 that people would hear and no promise forbids
    0 more where the walk would find something else

✓ [HOLDS] screen: each promise is kept, in every order of the steps

  P3 ✓ kept

  1 situation, 0 where a type cut the walk, 1 case
  wrong answers tried:
    0 that people would hear and no promise forbids
    0 more where the walk would find something else
```

</details>

[What HOLDS means](../../docs/what-holds-means.md) explains these two blocks, number by number.

## See it break

Open `door.json` and find `"criterion": "AC5"`. In its entry, add this line directly before `"source"`:

```json
"next": {"wrong": {"after": "wrong"}},
```

It says that a wrong code also counts while the door is open. Run `explore` again. For the door it says:

![explore says BREAKS for the door: P4 is broken after four steps, one right code and three wrong ones, and now the door is locked and open](../../docs/assets/explore_parcel_locker_breaks.svg)

<details><summary>The same as text</summary>

```text
✖ [BREAKS] door: a promise can be broken

  P4 ✖ broken  promises, line 3 (locker.md:23)
  never  wrong: Three
  and    open: true

  trace: the shortest way, 4 steps
  1  SomebodyTypesRightCode  answers Opens {"for_right_code":true}
                             open: false → true
  2  SomebodyTypesWrongCode  wrong: None → One
  3  SomebodyTypesWrongCode  wrong: One → Two
  4  SomebodyTypesWrongCode  wrong: Two → Three
  ✖  now                     wrong: Three
                             open: true

  8 situations, 0 where a type cut the walk
  no wrong answer was tried yet
```

</details>

Somebody opens the door with the right code, and then types three wrong ones. Now the door is locked, and it stands open. Take the line out again, and the door holds.

## Run it

The example runs from a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/parcel_locker
blood run -- explore
```

If your Blood is newer than the version that this repository names, it asks once if it may download that one. Answer `y`.

## The files

| File | What |
|---|---|
| `locker.md` | The plan: five criteria and four promises |
| `parcel_locker.blood` | The types of both islands, 38 lines |
| `door.json`, `screen.json` | The rules, one file for each island |
| `parcel_locker_tests.blood` | A test that the twin holds, and that a locked door that counts a code breaks P2 |
