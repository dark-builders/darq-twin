# How darq-twin is built, and why

This is for people and coding agents who want to change the tool, or to know why they can trust it. To use it, start with [the README](../README.md) and [the guide](new-twin.md). What the tool has to do stands in [the spec](../twin_tests/spec.md).

## One run, from the data to the exit code

The door of [the parcel locker](../examples/parcel_locker/) opens with a code. Three wrong codes lock it, and promise P2 says: "A locked door never counts a code."

**The types** are Blood code. They say what can be true, what can happen, and what the door can answer. Shortened:

```blood
pub enum Tries { None, One, Two, Three }
pub struct Door { pub wrong: Tries = .None, pub open: bool = false }           // the facts
pub struct DoorNotes { pub answered_when_locked: bool = false }                // the notes
pub enum DoorStep { SomebodyTypesRightCode, SomebodyTypesWrongCode, SomebodyClosesDoor }
pub enum DoorSays { Nothing, Opens { for_right_code: bool = false }, Refuses { counted: bool = false } }
```

**The data file**, `door.json`, has all the rules. This is what AC3 says about a wrong code at a locked door. A line of the notes remembers if such a door counted one, and P2 forbids that note. Each part also names its source, left out here:

```text
flow AC3    {"n": 1, "step": "SomebodyTypesWrongCode", "status": {"wrong": "Three"}, "response": {"Refuses": {"counted": false}}}
notes       {"steps": ["SomebodyTypesRightCode", "SomebodyTypesWrongCode"], "status": {"wrong": "Three"},
             "response": {"Refuses": {"counted": true}}, "next": {"answered_when_locked": true}}
promises    {"promise": "P2", "when": "Always", "never": {"answered_when_locked": true}}
```

`blood run -- explore` now goes this way:

```mermaid
flowchart TD
  types["types of an island<br>(Blood)"] --> shape["shape<br>names and values as lists"]
  shape --> machine["machine<br>the data, checked. Every name is a number"]
  file["data file<br>(JSON)"] --> data["data<br>the format of the file"] --> machine
  machine -->|"something doesn't fit"| refused["nothing was checked<br>exit code 2"]
  machine --> walk["walk, with search<br>every order, each single case"]
  walk -->|"a proof, played again"| finds["BREAKS, HOLE, DISAGREE, NEVER ENDS<br>exit code 1"]
  walk -->|"nothing found"| wrong["walk and wrong<br>without each criterion, with each wrong answer"]
  walk -->|"a doubt"| unsure["UNSURE<br>exit code 1"]
  wrong -->|"a doubt"| unsure
  wrong -->|"no doubt at all"| holds["holds<br>HOLDS, exit code 0"]
```

1. **Read.** The tool reads the types and the data of every island, before the first walk. If one name in one file is wrong, it lists everything that doesn't fit, and walks nothing.
2. **Count.** From here on there are only numbers. A situation is one number for each fact and each note. The closed door that nobody touched is `0, 0, 0, 0`, because the real door has one more note.
3. **Walk.** From the start, the tool tries each step in each situation that it reaches. A wrong code leads to `1, 0, 0, 0`. The door has 5 situations, and then nothing new comes.
4. **Look.** In each situation it asks: does a promise break? Does each step have an entry? Do two entries disagree? Then it tries each single case, and looks for work that goes round in a circle.
5. **Doubt.** The door has none of that. Now the tool asks if this proves anything: it takes away each criterion in turn, and then puts in one wrong answer at a time.
6. **Say.** No doubt is left, so the word is HOLDS. The exit code of the run is the highest one of its islands.

Now change `"counted": false` in the entry above to `true`. Step 4 finds the note `answered_when_locked`, and the door ends there. The screen still holds, but the exit code of the run is now 1. This is what you read about the door:

```text
✖ BREAKS      door
│ promises, line 2, P2 (locker.md:21) breaks
│   the shortest way is SomebodyTypesWrongCode · SomebodyTypesWrongCode · SomebodyTypesWrongCode · SomebodyTypesWrongCode
╰ 6 situations, 0 where a type cut the walk, no wrong answer was tried
```

## The ideas that everything stands on

- **Rules are data, and only the types are code.** Code can hide a rule, and data can't. The tool can also take one answer out of the data or change it, and that is how it tests the promises. The price: a wrong name is found when the twin runs, and not by the compiler.
- **The tool knows only the types and the data.** It opens no plan and starts no app. A source, such as `locker.md:13`, is for the reader. It uses no language model, no network and no clock, and it remembers nothing between two runs, so the same twin always gets the same answer.
- **Islands are checked alone.** Each has its own types and its own data file, and nothing goes from one to the other. Situations multiply with every fact, so two small islands are much cheaper than one big one. What shares a fact or a promise belongs on one island.
- **All flows become one state machine.** The order inside a flow is only for the reader. In a situation, all entries that fit count together, because several criteria often speak about the same answer. If they contradict each other, that is DISAGREE.
- **Silence has to be written down.** Where no entry fits, the plan has a hole. "Nothing happens" is an entry like any other, with a source. Else "this can't happen here" would be the easiest way to hide a problem.
- **Every order, the nearest first.** So the first way to a problem is also the shortest one that the walk finds. The tool tries no step behind a broken promise.
- **A promise doesn't trust the product.** The notes belong to the promises, and an entry can't name one. The facts say what the product believes, and the notes say what really happened.
- **A proof is played again.** Before you see a way, a case or a circle, the tool goes through it once more, step by step. If something else comes out, the word is UNSURE. A DISAGREE needs no way: it shows the two parts of the data.
- **A check that never fails proves nothing.** So the tool makes wrong answers from your data, one at a time and only in memory. If a promise breaks for none of them, and for no missing criterion, the word is UNSURE.

## What keeps "not checked" from looking like HOLDS

The worst mistake of this tool is a false HOLDS. These things stand against it:

- **"Nobody knows" is a failure and not a value.** `NoProof`, `Refused`, `Stopped` and `Differs` stand in `fails { ... }`, and Blood doesn't compile a call that ignores one.
- **Each one has its place to end.** In `src/commands.blood::run_within` each `Refused` gets its lines and exit code 2, and in `src/commands.blood::walked` a `NoProof` becomes the UNSURE of its island. `Stopped` and `Differs` end earlier, in `walk.blood` and `wrong.blood`: there they become doubts. The exit code starts at 2, and only a finished answer changes it.
- **`Holds` is sealed.** Only `src/holds.blood::without_doubt` makes one, and it fails if there is a single doubt. Its fields are private to a small namespace of its own, so nobody else can build it.
- **A limit is remembered.** If the walk of the data stops, it keeps what it found, because a broken promise stays broken. The limit goes into its counts, and without a finding it becomes a doubt. Every other walk or search that stops is a doubt, whatever it found.
- **The word and the exit code stand in one row,** in `src/layout.blood::block`. So they can't say different things.
- **The result is written at once,** when all of it is there. If that fails, the exit code is 2. Only a reader who stops early, such as `| head`, changes nothing.

The seal has two borders. It can't see a doubt that somebody forgot to add. And it protects the value `Holds`, but not the printed word: with `Word.Holds` in a wrong place of `layout.blood`, everything compiles, and a broken twin prints HOLDS with exit code 0. Only the tests notice that. The spec has [ten points](../twin_tests/spec.md#when-may-explore-say-good) for HOLDS, and `tests/points_tests.blood` breaks them one at a time and asks for the right word and exit code. Point 8 is about saved paths. The tool saves none today, so there is nothing to check for it.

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
| `commands.blood` | The commands, the exit codes, and each reason why nothing was checked | Write a line before the whole answer is there |

Only `commands.blood` touches the world outside: it reads the data files, and it writes the result. The twin passes it these two services, `std.sys.Fs` and `std.sys.Stdio`. Everything else is a pure calculation, and Blood refuses a pure function that reads a file.

Around it: `tests/` has the normal tests of the code. `twin_tests/` is the spec itself as a twin. `checks/` counts how many wrong copies of that twin still hold.

## The limits of today

| Limit | Why |
|---|---|
| 200,000 situations, for each walk and each search | A run has to end. Above that the word is UNSURE, unless the walk of the data found something wrong before its limit. The number is `src/commands.blood::LIMIT`. |
| A fact, a note and a part of a response is a bool or an enum without fields: no numbers, no texts, no lists | Then every value stands in the types, the walk can try all of them, and a person can see what was tried |
| The only calculation is "the value after this one" | It is enough to count to a small number. Behind the last value nobody knows what happens. So it is a doubt if an entry of a flow or a line of the notes asks for it. If an entry of `others` asks for it in the same place, too, it is none: then others stop by themselves. |
| No time, only an order | "Within 10 seconds" can't be said. "Before the reminder" can. |
| A wrong answer changes one value. It never changes the form of the response, and never turns silence into an answer. | One mistake at a time says exactly which promise notices it. The price: a promise that says "here the product stays silent" can break only if a wrong or a missing `next` makes the product speak again, and no other promise breaks before that. Else it is UNSURE. [The guide](new-twin.md#6-what-each-word-asks-of-you) has an example. |
| A single case is tried only at the start | It is for answers where no order matters |
| One walk for each criterion and each wrong answer, one after the other | It is simple, and small islands are fast. A big island feels it first. |

What a plan can forget without any warning stands in [What HOLDS means](what-holds-means.md).

## Where to change what

The sentence in `twin_tests/spec.md` comes first, then its part in `twin_tests/plan.json`, then a failing test. [AGENTS.md](../AGENTS.md) has the way. Then:

| You want | Go to | What helps you, and what doesn't |
|---|---|---|
| A new reason for UNSURE | A variant of `src/walk.blood::Doubt`. Add it to the doubts in `Machine.explore`, before `without_doubt`. | It doesn't compile until `NoProof.shown` in `src/layout.blood` has a sentence for it. **Nothing** tells you that you forgot to add it, so write the test in `tests/points_tests.blood` first. |
| A new reason to check nothing | A variant of `src/commands.blood::Refused` | It doesn't compile until `run_within` has its line and its exit code |
| One more thing that doesn't fit in the data | One more line for `wrong`: in `src/data.blood::check_keys` for the format, and in `src/machine.blood` for names and values | Every line in that list ends in exit code 2 |
| A new key in the data file | A field in `src/data.blood`, and its meaning in `src/machine.blood` | `schema` shows it at once. But until the machine reads it, the tool takes the key and ignores it. An `Option` takes any value, so use a plain type with a default, such as `Vec<str> = []`. |
| A new kind of condition or new value | `cond_of` or `put_of` in `src/machine.blood` | Change the text `src/layout.blood::WRITTEN`, too. Nothing compares the two. |
| A new thing to find in a situation | `src/walk.blood::Machine.walk`, a variant of `Found`, and its place in `Machine.finds`: the order there is the order of the words | It doesn't compile until `Finding.shown` has its lines. **Nothing** checks the word that you give it there, so test the word and the exit code. A new word is a variant of `Word`, and `block` then asks for its text and exit code. Play the proof again in `finds`. |
| A new command | `Command`, `command_of` and `USAGE` in `src/commands.blood` | It doesn't compile until `run_within` answers it |
