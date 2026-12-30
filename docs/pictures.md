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
- **For people who can't see it:** `<title>` has "What explore says: " and the first line of the output, and `<desc>` has the whole output as text.

| In the output | In the picture |
|---|---|
| no colour | `#f2f5f2` |
| `1` | bold |
| `90`, grey | `#8c958a` |
| `31`, or `48;5;203` behind a tag: red, a broken promise | `#f04d4d` |
| `32`, or `48;5;148` behind a tag: green, a kept promise | `#a0ce29` |
| `33`, or `48;5;214` behind a tag: amber, a question to the plan | `#ffb000` |
| `36`, cyan, a step | `#4cc9f0` |

## The airlock pictures

The three `airlock_*.svg` show an airlock in space, and each one plays its four steps once. `airlocks.svg` shows the fourth step of the three plans, and doesn't move. They only change if the plan of an airlock changes.

- **Size:** 1600 wide, so that the words are large on a small screen, too. The three are 900 high, and `airlocks.svg` is 860 high. The ground is `#07090b`, and the letters are the ones of the other pictures.
- **The station** is a thin grey outline with two walls. A door is a bar in its doorway: grey `#8c958a` if it is shut, white `#f2f5f2` if it is ready. An open door has swung aside. A door that the plan says nothing about is a dashed amber line.
- **Inside** are small squares for the air, and a person of cyan squares, `#4cc9f0`. Outside, in the three that move, are stars and a large moon. The person and the air pass in front of the moon only in the example without the interlock. None of this is in the plan: it shows why the promise is there.
- **The words:** the first line says what the picture is about, and the rule in it is underlined. It has a `textLength`, so that the underline fits in every font. Each door has its name above it, and the name never changes: the door itself shows its state. Each step gets one short line below the station, such as "1 inner door ready", and these lines stay. To the right of them stands the result with its sign, in red, green or amber. It is the last thing that appears. In `airlocks.svg` the name of the plan, its fourth step and its result stand to the right of each station.
- **The lowest part stays empty.** So nothing is hidden when the picture is shown as a video, and a player lays its controls over it.
- **"blocked"** is a word of the picture only. In the twin, the outer door stays `Ready` and doesn't open. In the picture it tries, and goes back.
- **It plays once and rests.** Only one thing changes at a time: a line appears, and then the picture moves. Nothing jumps: a line fades in, a door swings, and the air and the person speed up and slow down. What the file draws without its animations is the last moment, with every line. So a reader who asked for less motion sees the whole story, and `prefers-reduced-motion` only has to switch the animations off.

## Look at it

Open each new picture in a browser, and look at the page on GitHub. No line may be cut off, and the text has to be the same as in the block below it.
