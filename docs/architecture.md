# The architecture of darq-twin

This page is for people and coding agents who change the tool, or who want to know why they can trust it. To use the tool, start with [the README](../README.md), [How it works](how-it-works.md) and [the guide](new-twin.md). What the tool has to do stands in [the spec](../twin_tests/spec.md), and what it takes from its language in [How darq-twin uses Blood](blood.md).

The tool is nine files in `src/`. One of them talks to the world, one makes the text, and seven calculate.

## Who uses whom

```mermaid
flowchart TD
  commands["commands.blood<br>reads the data, writes the result"] --> layout["layout.blood<br>makes the text"]
  commands --> core
  layout -. "reads what was found" .-> core
  subgraph core["five files that use each other"]
    walk["walk.blood"] <==> holds["holds.blood"]
    walk <==> wrong["wrong.blood"]
    wrong <==> search["search.blood"]
    wrong <==> machine["machine.blood"]
  end
  search --> verify(["package verify"])
  core --> data["data.blood<br>the format of the data file"]
  data --> shape["shape.blood<br>the types of an island"]
```

An arrow from A to B says: something in A names a function, a type or a value of B. A thick arrow goes both ways. The picture shows the shape, and it leaves out some arrows. This table has every use:

| File | It uses |
|---|---|
| `commands.blood` | `layout`, `walk`, `machine`, `shape` |
| `layout.blood` | `walk`, `holds`, `wrong`, `machine`, `data`, `shape` |
| `walk.blood` | `holds`, `wrong`, `search`, `machine`, `data` |
| `holds.blood` | `walk`, `wrong` |
| `wrong.blood` | `walk`, `search`, `machine`, `data`, `shape` |
| `search.blood` | `wrong`, `machine`, and the package `verify` |
| `machine.blood` | `wrong`, `data`, `shape` |
| `data.blood` | `shape` |
| `shape.blood` | no other file |

`blood show NAME --callers --kind all`, asked for every name of every file, gives 26 of these 28 uses between the files. The other two were found by reading: `walk.blood` and `wrong.blood` write `.Always` and `.InTheEnd`, the values of `src/data.blood::When`.

- **The world is at the top only.** Nothing uses `commands.blood`, and only `commands.blood` uses `layout.blood`. No other file has `needs`, so nothing below reads a file or writes a line.
- **The way in has one direction.** `shape.blood` uses no other file, and `data.blood` uses only `shape.blood`.
- **Five files are one group, without layers.** All files but `holds.blood` share the namespace `darq_twin`, and Blood has no imports, so a file can name everything in its namespace, but for a `priv fn` on a type. `Machine` has methods in five files, each one in the file of its topic: 37 in `machine.blood`, 13 in `walk.blood` and 10 in `wrong.blood`. Four pairs use each other:
  - `walk.blood` and `wrong.blood`: `Machine.explore` ends with `Machine.try_wrong_answers`. That one walks each wrong answer with `Machine.other_walk`, and it names its doubts with `Doubt`.
  - `wrong.blood` and `search.blood`: `Machine.way_to_hear` asks `Machine.search_both`. The model there, `SideBySide`, asks `Machine.both` what two products do in one step. So only `search.blood` names `verify`.
  - `wrong.blood` and `machine.blood`: `Machine.with` puts a `Wrong` into a copy of the machine. It stands next to `Machine.without`, which also makes a changed copy.
  - `walk.blood` and `holds.blood`: `explore` calls `without_doubt`, and `without_doubt` takes the list of `Doubt` and fails with `NoProof`. `holds.blood` is a file of its own only because the seal needs a namespace of its own.

## One run, from the data to the exit code

```mermaid
flowchart TD
  main(["main of a twin"]) -->|"island, run"| cmd["command_of"]
  cmd -->|"schema"| shapes["shapes<br>types only, no file"]
  cmd -->|"explore"| machines["machines<br>read and check all islands"]
  cmd -->|"no such command"| refuse
  machines -->|"a misfit in any island"| refuse["refuse<br>stderr, exit code 2"]
  machines -->|"all fit"| walk["Machine.walk<br>every order, each case"]
  walk --> finds["Machine.finds<br>each proof again"]
  finds -->|"a proof"| found["BREAKS, HOLE,<br>DISAGREE, NEVER ENDS"]
  finds -->|"nothing"| criteria["Machine.doubted_criteria<br>without each criterion"]
  finds -->|"a proof differs"| seal
  criteria -->|"no doubt so far"| wrong["Machine.try_wrong_answers<br>with each wrong answer"]
  criteria -->|"a doubt"| seal
  wrong --> seal["holds.without_doubt"]
  seal -->|"no doubt"| holds["HOLDS"]
  seal -->|"fails NoProof"| unsure["UNSURE"]
  found & holds & unsure --> block["block<br>word and exit code"]
  shapes -->|"schema_answer"| say
  block --> say["highest, say<br>all at once, exit code 0 or 1"]
```

- **Before the run.** The `main` of a twin calls `src/shape.blood::island` once for each island, with its four types, and then `src/commands.blood::run`, with its own services.
- **Read and check.** `src/commands.blood::machines` takes every island before the first walk. `text_in` reads the data file, and `src/machine.blood::Machine.read` checks the types (`Shape.of`), the format (`src/data.blood::check_keys`), and each name and value (`Machine.of`). One misfit in one island refuses the whole twin, and the refusal lists every misfit. After `Machine.of` every name is a number, and a situation is one number for each fact, and then for each note.
- **Walk.** `src/walk.blood::Machine.explore` judges one island, and no island sees another one. `Machine.walk` gets every situation from `src/search.blood::Machine.search`, and then looks at each of them and at each single case. `Machine.finds` gives the first word that fits, in the order of the spec.
- **Doubt.** If the walk found nothing, `explore` collects each reason why this proves nothing. The walks without a criterion and with a wrong answer are in `Machine.doubted_criteria` and `src/wrong.blood::Machine.try_wrong_answers`.
- **Say.** `src/commands.blood::walked` turns each verdict and each `NoProof` into an `Answer`. Both go through `src/layout.blood::block`, where each word has its exit code. The exit code of the run is the highest one of its islands.

## The decisions that everything stands on

1. **Rules are data, and only the types are code.** `island` takes four types, two start values and the name of a data file, and it takes no function. So the tool can take a criterion out of the rules, or change one answer, in memory (`Machine.without`, `Machine.with`). That is how it tests the promises. Code can hide a rule, and data can't. The price: a wrong name in the data is found when the twin runs, and not by the compiler.
2. **The core is pure.** Only `commands.blood` has `needs`: it reads the data files and writes the result. Blood refuses a function without `needs` that reads a file. So a verdict depends only on the types and the data, and the tests run the whole tool in memory. The tool asks for `std.sys.Fs` and `std.sys.Stdio`, and for nothing else: no clock, no network, no random number.
3. **"Nobody knows" is a failure, and never a value.** A walk that stopped, a proof that differs and a twin that doesn't fit are types in `fails { ... }`. No function gives back `true`, an empty text or a default for one of them. A value can get lost on its way, and Blood doesn't compile a failure that nobody handles.
4. **Only `holds.blood` makes a HOLDS.** `explore` collects each reason against HOLDS in one list of `Doubt`. `src/holds.blood::without_doubt` is the only function that gives back a `Holds`, and `src/layout.blood::Verdict.shown` says HOLDS only for that value. So there is one place to look at, and not one in each check.
5. **One limit.** `src/commands.blood::LIMIT` is 200,000 situations, and each walk and each search has all of it. A run has to end, and one number is easy to explain. Behind the limit nobody knows.
6. **A proof is played again.** Before anybody sees a way, a case or a circle, `Machine.finds` plays it again: a way step by step with `Machine.place`, and a single case with `Machine.tried`. If something else comes out, that is a doubt. So no proof rests only on the way that the search gave. In a run the second machine is the same one, and the tests pass another one.
7. **The tool tests its own check.** A check that never fails proves nothing. So a criterion that nobody would miss is a doubt, and so is a line of a promise that breaks for no wrong answer.

## What keeps "not checked" from looking like HOLDS

The worst mistake of this tool is a false HOLDS. In these places the compiler stands against it:

- **A failure can't be ignored.** `Refused`, `NoProof`, `Stopped`, `StoppedHearing` and `Differs` stand in `fails { ... }`. Blood refuses a call that doesn't handle one (`unhandled_failure`), and a `catch` that leaves out a case (`non_exhaustive_match`).
- **Each failure has its place to end.** `src/commands.blood::run_within` gives each `Refused` its lines and exit code 2. `walked` turns a `NoProof` into the UNSURE of its island. The other three end earlier, in `walk.blood` and `wrong.blood`, as doubts.
- **`Holds` is sealed.** Its fields are private to the namespace `darq_twin.holds`, so Blood refuses a `Holds { ... }` in every other namespace (`privacy_violation`). `without_doubt` fails if there is a single doubt.
- **A walk that stopped can't pass for a whole one.** `Machine.walk` and `Machine.finds` are private to `walk.blood`, so no other file can call them. What the other files can call fails if it stopped without an answer: `Machine.explore`, `Machine.search`, `Machine.other_walk` and `Machine.search_both`.
- **The exit code starts at 2,** and only a finished answer changes it. The word of an island and its exit code stand in one row, in `block`.
- **The result is written at once,** when all of it is there. If that fails, the exit code is 2. Only a reader who stops early, such as `| head`, changes nothing.

A limit is kept in three ways. The walk of the data keeps what it found before its limit, because a broken promise stays broken. The limit goes into its counts, and without a finding it is a doubt. A walk without a criterion or with a wrong answer is a doubt if it stopped, whatever it found (`Machine.other_walk`). The search side by side is a doubt only if it stopped without a difference. If it came to one before, that is its answer, and `src/wrong.blood::Machine.hears` plays the way again.

The compiler doesn't see the next ones. Only tests do:

- **A doubt that nobody adds.** `without_doubt` knows only the doubts that `explore` gives it. The spec has [ten points](../twin_tests/spec.md#when-may-explore-say-good) for HOLDS, and `tests/points_tests.blood` breaks them one at a time and asks for the right word and exit code. Point 8 is about saved paths. The tool saves none today, so there is nothing to check for it.
- **The printed word.** The seal protects the value `Holds`, and not the word. With `Word.Holds` in a wrong row of `src/layout.blood::Finding.shown`, `blood check` and `blood lint` find nothing, and a door with a broken promise prints HOLDS with exit code 0. Then 74 of the 450 tests fail.
- **A second file with the namespace `darq_twin.holds`.** It compiles, and it can build a `Holds`. So there must be none.
- **The order of the situations.** The first way to a problem is the shortest one only because `verify` gives the situations in the order of their distance. `tests/walk_tests.blood::a second, simple walk finds the same situations at the same distance` checks that with a walk of its own.
- **The words of `schema`.** `src/layout.blood::WRITTEN` says how a condition and a new value are written, and `cond_of` and `put_of` in `machine.blood` read them. Nothing compares the two.

## The source files

| File in `src/` | What it does | What it must never do |
|---|---|---|
| `shape.blood` | Turns the types of an island into lists of names and values. `island` is the only function with type parameters. | Let a type through that the walk can't take |
| `data.blood` | The format of the data file, as types. It finds each key that is wrong, missing or there twice. `schema` prints these types and their comments. | Judge a name of the twin: only the shape knows these |
| `machine.blood` | Checks every name and value, and turns them into numbers. `Machine.place` says what one step does in one situation. | Leave out a part that doesn't fit, without a line about it |
| `search.blood` | The search through all situations, with Blood's package `verify`. Also the search with the right and a wrong product side by side. | Pass off a search that stopped as a whole one |
| `walk.blood` | Looks at each situation and each case, plays each proof again, and takes each criterion away. `Machine.explore` brings all of it to one verdict. | Show a proof that wasn't played again |
| `wrong.blood` | Makes the wrong answers. Says which promise notices them, and if people would hear them. | Touch the data file |
| `holds.blood` | Makes the only `Holds` | Get a second file with its namespace: that one could build a `Holds`, too |
| `layout.blood` | The words with their exit codes, the lines, the colours, and the text of `schema` | Judge an island: it only says what the walk found |
| `commands.blood` | The commands, the exit code of the run, and each reason why nothing was checked. The only file with `needs`. | Write a line before the whole answer is there |

Around it: `tests/` has the normal tests of the code. `twin_tests/` is the spec itself as a twin.

## Where to change what

The sentence in `twin_tests/spec.md` comes first, then its part in `twin_tests/plan.json`, then a failing test. [AGENTS.md](../AGENTS.md) has the way. Then:

| You want | Go to | What helps you, and what doesn't |
|---|---|---|
| A new reason for UNSURE | A variant of `src/walk.blood::Doubt`. Add it to the doubts in `Machine.explore`, before `without_doubt`. | It doesn't compile until `NoProof.shown` in `src/layout.blood` has a sentence for it. **Nothing** tells you that you forgot to add it, so write the test in `tests/points_tests.blood` first. |
| A new reason to check nothing | A variant of `src/commands.blood::Refused` | It doesn't compile until the `catch` in `run_within` has its line and its exit code |
| One more thing that doesn't fit | One more line for `wrong`: in `src/shape.blood` for the types, in `src/data.blood::check_keys` for the format, and in `src/machine.blood` for names and values | Every line in these lists ends in exit code 2 |
| A new key in the data file | A field in `src/data.blood`, and its meaning in `src/machine.blood` | `schema` shows it at once. But until the machine reads it, the tool takes the key and ignores it. An `Option` takes any value, so use a plain type with a default, such as `Vec<str> = []`. |
| A new kind of condition or new value | `cond_of` or `put_of` in `src/machine.blood` | Change the text `src/layout.blood::WRITTEN`, too. Nothing compares the two. |
| A new thing to find in a situation | `src/walk.blood::Machine.walk`, a variant of `Found`, and its place in `Machine.finds`: the order there is the order of the words | It doesn't compile until `Finding.shown` has its lines. **Nothing** checks the word that you give it there, so test the word and the exit code. A new word is a variant of `Word`, and `block` then asks for its text and exit code. Play the proof again in `finds`. |
| A new command | `Command`, `command_of` and `USAGE` in `src/commands.blood` | It doesn't compile until `run_within` answers it |

## The limits of today

| Limit | Why |
|---|---|
| 200,000 situations, for each walk and each search | A run has to end. Above that the word is UNSURE, unless the walk of the data found something wrong before its limit. The number is `src/commands.blood::LIMIT`. |
| A fact, a note and a part of a response is a bool or an enum without fields: no numbers, no texts, no lists | Then every value stands in the types, the walk can try all of them, and a person can see what was tried. Another type compiles, and the twin is refused when it runs. |
| The only calculation is "the value after this one" | It is enough to count to a small number. Behind the last value nobody knows what happens. So it is a doubt if an entry of a flow or a line of the notes asks for it. If an entry of `others` asks for it in the same place, too, it is none: then others stop by themselves. |
| No time, only an order | "Within 10 seconds" can't be said. "Before the reminder" can. |
| A wrong answer changes one value. It never changes the form of the response, and never turns silence into an answer. | One mistake at a time says exactly which promise notices it. The price: a promise that says "here the product stays silent" can break only if a wrong or a missing `next` makes the product speak again, and no other promise breaks before that. Else it is UNSURE. [The guide](new-twin.md#6-what-each-word-asks-of-you) has an example. |
| A single case is tried only at the start | It is for answers where no order matters |
| One walk for each criterion and each wrong answer, one after the other | It is simple, and small islands are fast. A big island feels it first. |

What a plan can forget without any warning stands in [What HOLDS means](what-holds-means.md).
