# The parcel locker

A locker that opens with a code. It is the example of [the README](../../README.md) and of [How it works](../../docs/how-it-works.md).

It has two islands, because the door and the screen share no fact. The door only answers what people do, and the screen greets.

| File | What |
|---|---|
| `locker.md` | The plan: five criteria and four promises |
| `parcel_locker.blood` | The types of both islands, 38 lines |
| `door.json`, `screen.json` | The rules, one file for each island |
| `parcel_locker_tests.blood` | A test that the twin holds, and that a locked door that counts a code breaks P2 |

## Run it

The example runs from a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/parcel_locker
blood run -- explore
```

If your Blood is newer than the version that this repository names, it asks once if it may download that one. Answer `y`.

```text
✔ HOLDS       door
╰ 5 situations, 0 where a type cut the walk, wrong answers tried: 12 that people would hear and no promise forbids, 0 more where the walk would find something else
✔ HOLDS       screen
╰ 1 situation, 0 where a type cut the walk, 1 case, wrong answers tried: 0 that people would hear and no promise forbids, 0 more where the walk would find something else
```

[What HOLDS means](../../docs/what-holds-means.md) explains these two blocks, number by number.

## See it break

Open `door.json` and find `"criterion": "AC5"`. In its entry, add this line directly before `"source"`:

```json
"next": {"wrong": {"after": "wrong"}},
```

It says that a wrong code also counts while the door is open. Run `explore` again. For the door it says:

```text
✖ BREAKS      door
│ promises, line 3, P4 (locker.md:23) breaks
│   the shortest way is SomebodyTypesRightCode · SomebodyTypesWrongCode · SomebodyTypesWrongCode · SomebodyTypesWrongCode
╰ 8 situations, 0 where a type cut the walk, no wrong answer was tried
```

Somebody opens the door with the right code, and then types three wrong ones. Now the door is locked, and it stands open. Take the line out again, and the door holds.
