# The pictures

The README and the pages in `examples/` show the output of `explore` as a picture, because GitHub shows no colours in a text block of a page. This page says how to make such a picture again. All pictures are SVG files in `docs/assets/`, written with a small script or by hand.

## When

If the output of `explore` changes, make each `explore_*.svg` again from a new run. Then take the text block below the picture from the same run, so that both say the same. If the picture says something else now, change the text in its `![...]`, too.

## Get the output with its colours

`explore` writes colours only to a terminal. On Linux, `script` gives it one:

```sh
cd examples/airlock_with_interlock
script -qec "blood run -- explore" /dev/null > airlock_with_interlock.txt
```

Each line of this file ends with `\r\n`. Take the `\r` away, and don't commit the file.

| Picture | Comes from |
|---|---|
| `explore_airlock_*.svg`, `explore_library_book.svg`, `explore_parcel_locker.svg` | A run in the folder with the same name |
| `explore_parcel_locker_breaks.svg` | The parcel locker with the mistake that [its page](../examples/parcel_locker/) describes, only the part of the door |

## Draw it

- **Size:** 760 wide. The height is 20 for each line, and 48 more. The ground is `#07090b`.
- **Letters:** 14px, in `ui-monospace, SFMono-Regular, Menlo, Consolas, "DejaVu Sans Mono", monospace`. The first letter of a line stands at x = 24, and each letter is 8.43 wide. The first line stands at y = 38.5, and each next one 20 lower.
- **Pieces:** each coloured piece is a `<text>` of its own, with its x and a `textLength` of 8.43 for each letter. So the columns stay straight in every font.
- **The tag,** such as `[HOLDS]`, is a `<rect>` in its colour, 20 high, with bold letters in the colour of the ground.
- **For people who can't see it:** `<title>` has the first line of the output, and `<desc>` has the whole output as text.

| In the output | In the picture |
|---|---|
| no colour | `#f2f5f2` |
| `1` | bold |
| `38;5;246`, grey | `#8c958a` |
| `31`, or `48;5;203` behind a tag: red, a broken promise | `#f04d4d` |
| `32`, or `48;5;148` behind a tag: green, a kept promise | `#a0ce29` |
| `33`, or `48;5;214` behind a tag: amber, a question to the plan | `#ffb000` |
| `36`, cyan, a step | `#4cc9f0` |

## The airlock pictures

`airlocks.svg` and the three `airlock_*.svg` show the doors at the start and after each of the four steps. They have the same width, ground and letters. They only change if the plan of an airlock changes.

- A door is a bar in the wall: grey `#8c958a` if it is shut, cyan `#4cc9f0` if it is cleared. An open door is magenta `#d946ef`, with a gap in the middle. A door that the plan says nothing about is a dashed amber line.
- The wall is `#2e3644`. At the last step it has the colour of the result: red, green or amber.

## Look at it

Open each new picture in a browser, and look at the page on GitHub. No line may be cut off, and the text has to be the same as in the block below it.
