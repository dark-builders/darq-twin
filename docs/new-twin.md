# Make a twin of your product

This guide goes from a plan in words to a twin that you can check. The product is a flower pot that waters its plant and asks a person to fill its tank. Its plan sounds right, but it forgets two things, and darq-twin finds both. Paste each block as it stands. Then do the same with your own plan.

You don't have to know Blood: a twin is a list of names, one data file, and a few lines that you copy. In the data, the software that you plan is called the product.

If a coding agent writes the twin for you, give it this:

```
Read https://github.com/dark-builders/darq-twin/blob/main/docs/new-twin.md and follow it.
Make a twin of the plan in PLAN.md, in a new folder. Give every entry its line in the plan.
If the plan says nothing about something, ask me, and don't make up a rule.
Show me each change to the plan before you write it.
```

If your agent can use skills, there is also [a skill](../skills/darq-twin/SKILL.md) that goes through this guide with you. It lists the rules of your plan, asks you for the promises and for what the plan leaves open, writes the types and the data, and runs `explore`. Then a second agent compares each entry with its sentence, if yours can start one. [The README](../README.md#start) has the command to get it. Then say: "Make a darq-twin of PLAN.md." The skill can be wrong, and HOLDS is about the plan, so read the twin next to your plan.

## 1. Set up

You need [Blood](https://github.com/anomalyco/blood#get-started), the programming language that darq-twin is written in. These two lines make a folder for your twin and add the tool to it:

```sh
blood new flower_pot && cd flower_pot
blood pkg add github:dark-builders/darq-twin --branch main --name darq_twin --caps Fs,Stdio
```

The second line needs the network. It writes the tool into `package.blood`, and gives it the files and the output, and nothing else. The tool only reads your data file. `blood new` also made a `main.blood`, and you replace it in part 3. Stay in this folder for every command below, because the tool reads the data file from there.

## 2. From the plan to the parts

This is the plan. Save it as `pot.md` in your folder. Yours can look different, but number its criteria and promises, because the data names the line of each sentence.

```md
# The flower pot
## Use
- The soil gets dry.
- The tank runs out of water.
- A person fills the tank.
- The pot waters the plant.
- The pot asks the person for water.

## Criteria
- **AC1** If the soil is dry and the tank has water, the pot waters, and the soil is wet. If the soil is wet, it does nothing.
- **AC2** If the tank is empty, the pot asks the person for water, once. If the tank is full, or if it asked already, it does nothing.

## Promises
- **P1** In the end, the soil is never dry while the tank has water.
- **P2** In the end, the person always knows about an empty tank.
```

Go through your plan with these questions:

| Ask the plan | It is a | In the flower pot |
|---|---|---|
| What can be different a moment later, and changes what happens next? | **fact** | the soil, the tank, if the pot asked |
| What happens, and who starts it? | **step** | `PotWaters` and `PotAsks` by the product, the other three by others |
| What do people hear or see from the product? | **response**, with its parts | it asks, for water |
| "If this is so, the product does that" | **entry**, in a **flow** of its **criterion** | AC1, AC2 |
| "Never", "always", "in the end" | **promise** | P1, P2 |
| What does a promise have to remember that is no fact of the product? | **note** | if the person knows about the empty tank |

- **A step is `Product` only if the product does it by itself.** What a person, the weather or another system starts is `Others`, also if the product answers it. A timer inside the product is `Product`, such as "after a while the door closes by itself". A day that passes is `Others`.
- **Write a promise about what people get, and not about what the product believes.** `asked` is what the pot believes, and `knows` is what the person heard. If P2 looks at `asked`, the tool doesn't find the first mistake below.
- **An answer where no order matters is a single case.** It is tried once, alone, at the start. The greeting in [the parcel locker](../examples/parcel_locker/) is one. If something can change the answer later, it belongs in a flow.

## 3. The types

The types are the list of names. Put this in the place of `main.blood`:

```blood
namespace flower_pot

@derive(Copy, std.Json, std.JsonSchema)
pub enum Soil { Wet, Dry }
@derive(Copy, std.Json, std.JsonSchema)
pub enum Tank { Full, Empty }

// The facts. Behind each "=" stands the value at the start.
@derive(Copy, std.Json, std.JsonSchema)
pub struct Pot { pub soil: Soil = .Wet, pub tank: Tank = .Full, pub asked: bool = false }

// The notes, and their start.
@derive(Copy, std.Json, std.JsonSchema)
pub struct PotNotes { pub knows: bool = false }

// Every step, of the product and of others.
@derive(Copy, std.Variants, std.Json, std.JsonSchema)
pub enum PotStep { SoilDries, TankRunsOut, PersonFillsTank, PotWaters, PotAsks }

// Every form of the response. The first one is silence.
@derive(Copy, std.Json, std.JsonSchema)
pub enum PotSays { Nothing, Asks { for_water: bool } }

// The facts, the notes, the steps, the response, the two starts, and the data file.
pub fn main() -> u8 needs { std.sys.Env, std.sys.Fs, std.sys.Stdio } {
    darq_twin.run([darq_twin.island<Pot, PotNotes, PotStep, PotSays>(Pot {}, PotNotes {}, "pot.json")], std.os.args())
}
```

An `enum` is a list of values, and a `struct` is a list of names, each with its type. For your product, change the names and keep the rest.

- **A fact, a note and a part of a response is a `bool` or an `enum` like `Soil`.** It is never a number, a text or a list. So take only the values that make a difference, such as `Full` and `Empty`, and not litres.
- **To count, write a short list.** If the plan allows two tries, write `enum Tries { None, One, Two, Three }`: one more than it allows, so that you see what happens then.
- **The first value of a part means "nothing".** A part that an entry forgets gets it. `false` is right for `for_water`. In an enum, put a value such as `Unsaid` first, or a forgotten part looks like a real answer.
- **A step is one moment. If something takes time, give the time in between a value of its own.** With `enum Door { Closed, Open }` a garage door closes at once. Nobody asks what happens if a car comes while it closes, and the twin can say HOLDS. With `enum Door { Closed, Open, Closing }` one step begins to close the door, another one ends it, and the tool tries a car between the two.
- **Keep it small.** Each new fact multiplies the situations. Two parts of a product that share no fact are two islands, each with its own types and data file, as in [the parcel locker](../examples/parcel_locker/parcel_locker.blood).

## 4. The data

Run `blood run -- schema` now. It needs no data file. It prints every key of the data file with one sentence, every way to write a value, and at its end your own names with their values. Keep it open while you write the data. All rules stand in this file, `pot.json`:

```json
{
  "island": "flower pot",
  "steps": [
    {"name": "SoilDries", "by": "Others", "source": {"doc": "pot.md", "number": "Use", "line": 3}},
    {"name": "TankRunsOut", "by": "Others", "source": {"doc": "pot.md", "number": "Use", "line": 4}},
    {"name": "PersonFillsTank", "by": "Others", "source": {"doc": "pot.md", "number": "Use", "line": 5}},
    {"name": "PotWaters", "by": "Product", "source": {"doc": "pot.md", "number": "Use", "line": 6}},
    {"name": "PotAsks", "by": "Product", "answers": ["Asks"], "source": {"doc": "pot.md", "number": "Use", "line": 7}}
  ],
  "others": [
    {"n": 1, "step": "SoilDries", "status": {"soil": "Wet"}, "next": {"soil": "Dry"}, "source": {"doc": "pot.md", "number": "Use", "line": 3}},
    {"n": 2, "step": "SoilDries", "status": {"soil": "Dry"}, "source": {"doc": "pot.md", "number": "Use", "line": 3}},
    {"n": 3, "step": "TankRunsOut", "status": {"tank": "Full"}, "next": {"tank": "Empty"}, "source": {"doc": "pot.md", "number": "Use", "line": 4}},
    {"n": 4, "step": "TankRunsOut", "status": {"tank": "Empty"}, "source": {"doc": "pot.md", "number": "Use", "line": 4}},
    {"n": 5, "step": "PersonFillsTank", "status": {"tank": "Empty"}, "next": {"tank": "Full"}, "source": {"doc": "pot.md", "number": "Use", "line": 5}},
    {"n": 6, "step": "PersonFillsTank", "status": {"tank": "Full"}, "source": {"doc": "pot.md", "number": "Use", "line": 5}}
  ],
  "flows": [
    {"criterion": "AC1", "promises": ["P1"], "entries": [
      {"n": 1, "step": "PotWaters", "status": {"soil": "Dry", "tank": "Full"}, "next": {"soil": "Wet"}, "source": {"doc": "pot.md", "number": "AC1", "line": 10}},
      {"n": 2, "step": "PotWaters", "status": {"soil": "Wet"}, "source": {"doc": "pot.md", "number": "AC1", "line": 10}}
    ]},
    {"criterion": "AC2", "promises": ["P2"], "entries": [
      {"n": 1, "step": "PotAsks", "status": {"tank": "Empty", "asked": false}, "response": {"Asks": {"for_water": true}}, "next": {"asked": true}, "source": {"doc": "pot.md", "number": "AC2", "line": 11}},
      {"n": 2, "step": "PotAsks", "status": {"tank": "Full"}, "source": {"doc": "pot.md", "number": "AC2", "line": 11}},
      {"n": 3, "step": "PotAsks", "status": {"tank": "Empty", "asked": true}, "source": {"doc": "pot.md", "number": "AC2", "line": 11}}
    ]}
  ],
  "notes": [
    {"steps": ["PotAsks"], "response": {"Asks": {"for_water": true}}, "next": {"knows": true}, "source": {"doc": "pot.md", "number": "P2", "line": 15}},
    {"steps": ["TankRunsOut"], "status": {"tank": "Full"}, "next": {"knows": false}, "source": {"doc": "pot.md", "number": "P2", "line": 15}}
  ],
  "promises": [
    {"promise": "P1", "when": "InTheEnd", "never": {"soil": "Dry", "tank": "Full"}, "source": {"doc": "pot.md", "number": "P1", "line": 14}},
    {"promise": "P2", "when": "InTheEnd", "never": {"tank": "Empty", "knows": false}, "source": {"doc": "pot.md", "number": "P2", "line": 15}}
  ]
}
```

- **`status`** says when an entry fits, and **`next`** which facts change. What an entry doesn't name stays as it is.
- **Every step needs an entry for each situation**, also if nothing happens. Then it has no `response` and no `next`, such as entry 2 of `others`. Never write "nothing happens" as a change to the same value. It is something else if the product answers and the plan says what stays as it is: see the garage door in part 6.
- **`others`** says what the steps of others change by themselves. What your product does or answers stands in **`flows`**, under its criterion. `promises` there names the promises that this criterion serves: the ones that would break if this criterion were wrong or missing.
- **`notes`** write down what a promise needs, each time a step fits. A line of the notes can look at facts and at other notes in its `status`, and at what the product says in its `response`. **`never`** is what a promise forbids: all of it at the same time.
- **`Always`** counts in every situation. **`InTheEnd`** counts only where the product has no work left.
- **`source`** is the sentence that says so: its document, its `number`, and its line. The `number` is the name of the criterion or the promise, or the heading of its part, such as `Use`. A note and a line of a promise name the sentence of their promise. If you find none, don't make up a rule: ask the owner of the plan.
- **A value can be written in more ways**, and `schema` lists all of them. In a `status`, `["Wet", "Dry"]` fits each of these values, and `{"not": "Wet"}` fits every other one. In a `next`, `{"after": "tries"}` is the value after the one that `tries` has now, and `{"as": "soil"}` is the value of another fact. A response without a part is only its name, such as `"response": "Rings"`.
- **`answers`** in a step names every form of the response that this step can give.

[The library book](../examples/library_book/) is a second complete example, with its plan, its types and its data. [The review agent](../examples/review_agent/) is a third one, and it also has a list of its rules and a test that compares the list with the plan and the data. All three have more than a twin needs, such as `Eq`, `Hash`, `deny_unknown_fields`, `pub fn islands()` for their tests, and more lines in the package file. The short form of this guide is enough, and `blood run -- explore` works there, too.

## 5. Run it, and repair the plan

```sh
blood run -- explore
```
```text
✖ BREAKS      flower pot
│ promises, line 2, P2 (pot.md:15) breaks
│   the shortest way is TankRunsOut · PotAsks · PersonFillsTank · TankRunsOut
╰ 12 situations, 0 where a type cut the walk, no wrong answer was tried
```

Read the way as a story. The tank runs out, the pot asks, and the person fills the tank. Then the tank runs out again, and the pot stays silent, because it asked already. No single sentence of the plan is wrong. Only the order shows the mistake.

Repair the plan first. Add this to the end of line 11, AC2: `When the person fills the tank, it may ask again.` A sentence at the end of its line moves no other line, so every source stays right. Then the data: put these two lines in the place of entry 3 of AC2.

```json
      {"n": 3, "step": "PotAsks", "status": {"tank": "Empty", "asked": true}, "source": {"doc": "pot.md", "number": "AC2", "line": 11}},
      {"n": 4, "step": "PersonFillsTank", "status": {"tank": "Empty"}, "next": {"asked": false}, "source": {"doc": "pot.md", "number": "AC2", "line": 11}}
```

Now two entries fit `PersonFillsTank`, and together they fill the tank and let the pot ask again. Run `explore` again:

```text
✖ HOLE        flower pot
│ PotWaters has no entry in 2 situations
│   the nearest one is after SoilDries · TankRunsOut
╰ 8 situations, 0 where a type cut the walk, no wrong answer was tried
```

The soil is dry and the tank is empty, and the plan doesn't say what the pot does. Add to the end of line 10, AC1: `If the soil is dry and the tank is empty, it waits.` Put these two lines in the place of entry 2 of AC1:

```json
      {"n": 2, "step": "PotWaters", "status": {"soil": "Wet"}, "source": {"doc": "pot.md", "number": "AC1", "line": 10}},
      {"n": 3, "step": "PotWaters", "status": {"soil": "Dry", "tank": "Empty"}, "source": {"doc": "pot.md", "number": "AC1", "line": 10}}
```

```text
✔ HOLDS       flower pot
╰ 8 situations, 0 where a type cut the walk, wrong answers tried: 0 that people would hear and no promise forbids, 0 more where the walk would find something else
```

## 6. What each word asks of you

An island gets one word, the first one of this list that fits. So a repair can show the next one: run `explore` again after each. **Repair the plan first, and then the data. Never change the data only to see HOLDS.**

| Word | It means | What you do |
|---|---|---|
| BREAKS | Here is a way to a broken promise. | Play the way step by step. Find the sentence that is wrong or missing. Sometimes the promise itself says too much. You see only the shortest way, and the tool doesn't look behind it. So the same promise can break again in another way after the repair. |
| HOLE | A step can happen here, and no entry says what follows. | Ask the plan. If it says nothing, that is a question for its owner. If nothing should happen, write that. The number counts all these situations, and the way leads to the nearest one. One entry often covers several, and the next run shows the nearest one of the rest. |
| DISAGREE | Two entries say different things about the same place. | Look at both sources. Either one sentence is wrong, or the `status` of one entry fits too much. |
| NEVER ENDS | Steps of the product go round in a circle. | Find what should stop the product, such as "once". |
| UNSURE | The tool found nothing wrong, but HOLDS would say too much. | Read its reasons, and see below. |
| HOLDS | No order breaks a promise, and nothing is open. | Ask the questions of part 7. |

The usual reasons of an UNSURE:

- **`breaks for no wrong answer`**: the tool puts mistakes into your answers, and this promise notices none. If it is about facts, see the garage door below. If it says "here the product stays silent", see the pot that asks again.
- **`AC1 names P2, and this promise breaks for no wrong answer of AC1`**: either the criterion has nothing to do with this promise, or it serves it only by staying silent. An entry that says "nothing happens" gives no value that could be wrong. Take the name away in both cases: the promise still counts in every situation. Give it to the criterion whose answer or `next` leads there, if there is one. If the plan says that the product answers there, write the entry or the value that is missing.
- **`nobody would notice that AC3 is gone`**: no promise needs this criterion. Find the promise that it serves, or see if another criterion says the same.
- **`nothing uses AC1, flow 1, entry 4`**: its `status` never comes true. Look for a wrong value, or for a step that nobody wrote down.
- **`asks for the value after the last one`**: a count came to the end of its list. The reason says what to add. If the plan names no limit, ask its owner how far it counts.
- **`no way changes a note with notes, line 2`**: this line of the notes never writes. Nothing fits its steps, its status and its response, or it writes the value that the note has already.
- **`stopped at its limit`**: there are too many situations. Take out a value that changes nothing, or make two islands.

**A promise that is right, and still UNSURE.** A garage door promises: "The door never closes on a car." The data forbids `{"door": "Closed", "car": true}`, and no wrong answer breaks it. This is the entry for somebody who presses the button while a car stands in the doorway, without its `n`, `step` and `source`:

```text
before  "status": {"door": "Open", "car": true}, "response": {"Beeps": {"sound": "Long"}}
after   "status": {"door": "Open", "car": true}, "response": {"Beeps": {"sound": "Long"}}, "next": {"door": "Open"}
```

A wrong answer changes a value that an entry gives in its `response` or its `next`. It never changes a `status`, and it never adds a value. Before, no entry says anything about the door while a car is there. But the plan does: "It stays open and beeps." After, the entry says so, too. The tool tries `Closed` in its place, and the promise breaks. Repair the entry like this, and leave the promise as it is. If you write it about what the door says, it doesn't see a door that closes on a car without a beep.

**A promise that the product stays silent, such as "never X after Y".** An app sends messages later. Its plan says: "If the member has left, the app doesn't send the message, and deletes it." P1 says: "The app never writes in the name of somebody who has left." The plan is right, and P1 is UNSURE. The entry for a member who has left gives no answer, so the tool finds nothing there that it could make wrong. One of these helps:

- **Let the product say what it did.** Give the response a part, such as `Handles { posted: bool }`. Now the entry says `"response": {"Handles": {"posted": false}}`, and the note looks for `{"Handles": {"posted": true}}` after the member has left. The tool tries `true`, and the promise breaks. The locked door of [the parcel locker](../examples/parcel_locker/) does the same with `counted`.
- **Let a fact change earlier, if the plan says so.** "When a member leaves, the app deletes the message" is an entry with `"next": {"message": "None"}`. The tool keeps the message there, the app sends it, and the promise breaks. Name the promise at this criterion, and not at the one that sends.
- **Let the note remember what people heard.** Try it with the flower pot. Put this one in the place of P2: "The pot never asks again while the person knows." First add `pub asked_again: bool = false` to `PotNotes`. The promise is `{"promise": "P2", "when": "Always", "never": {"asked_again": true}}`, and its note is `{"steps": ["PotAsks"], "status": {"knows": true}, "response": {"Asks": {}}, "next": {"asked_again": true}}`. Both also need their source, `"source": {"doc": "pot.md", "number": "P2", "line": 15}`. The pot sets `asked` itself, so the tool tries a copy with `false` there. In this copy the pot asks again, and the promise breaks. But the note has to look at `knows`. If it looks at `asked`, the promise stays UNSURE.

If none of them fits your plan, leave the sentence to a criterion: its entry "nothing happens" disagrees with every entry that speaks there.

The exit code is 0 for HOLDS, 1 for every other word, and 2 if nothing was checked. Then you read why, such as a place in the data that doesn't fit.

## 7. What you have to ask yourself

A plan that forgets something can still hold. Go through these after each HOLDS:

- Run `blood run -- explore --long`. It lists each wrong answer that people would hear and no promise forbids, with the shortest way to it. The flower pot has none, and the parcel locker has 12. For each line, ask if that answer would hurt somebody. If it would, write a promise against it: a promise about what people get, with a note that remembers it, as P2 of the flower pot does.
- For each step that takes time: what can happen before it is done? If something can, add a value for the time in between, and make the end a step of its own.
- For each step of others: what do people hear from the product, in each situation?
- For each promise: which step can lead to what it forbids? Does it look at every answer where people can see it go wrong?
- For each name in `answers`: which entry gives this answer?
- For each single case: can its answer change later?
- For each part of an answer: does its first value mean "nothing"?
- For each flow: does it have an entry? And for each "nothing happens": does its entry have no `next` and no `response`?

[What HOLDS means](what-holds-means.md) has an example for each one, and explains the numbers in the last line.

## 8. When the plan changes

1. Change the plan, and then each entry whose sentence changed. If lines moved, change the `line` in the sources, too: the tool never opens your document. [This test](../examples/review_agent/rules_tests.blood) checks the sources, and you can copy it.
2. If there is a new value, step or answer, add it to the types first, and then to the data. When a step leads to a new value, `explore` shows a HOLE for each step that has no entry for it yet.
3. If a criterion goes, delete its flows and its cases. If a promise goes, delete its lines, its notes and its name in the flows and the cases.
4. Run `explore` again. Keep the twin next to the plan, and let your build run it: every exit code but 0 stops it.

If a run takes longer than a second, use `blood run --release -- explore`. It prints the same, several times faster.
