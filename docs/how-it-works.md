# How darq-twin works

This page goes from a plan to one word, with the door of [the parcel locker](../examples/parcel_locker/). Every output block on this page is what the tool printed.

## In four lines

1. **The plan** says in sentences what the software does, and what must never happen.
2. **The twin** says the same as types and data. You or your coding agent write it, before the software exists.
3. **`explore`** tries everything that can happen in the twin, in every order.
4. **One word** comes back for each part of the software. If something is wrong, it says where: the way to it, or the line of the plan.

## The plan

A plan is a document that says what the software does. This is a part of [the locker's plan](../examples/parcel_locker/locker.md), with each criterion on one line:

> - **AC2** A wrong code is counted. If the door is closed and not locked, it refuses and says that this try counted. There is one more wrong code now.
> - **AC3** Three wrong codes lock the door, and it stays locked.
> - **AC5** If somebody types a wrong code while the door is open, and not locked, nothing happens.
> - **P4** A locked door is never open.

The criteria (AC) say what the software does. The promises (P) say what must never be. Both have numbers, because the twin points to them.

## The twin

The twin is a world model of the door, written from the plan. It has three parts.

**What can be true: the facts.** They are types in the language Blood. This is the door, shortened:

```blood
pub enum Tries { None, One, Two, Three }
pub struct Door { pub wrong: Tries = .None, pub open: bool = false }
```

The door has two facts: how many wrong codes somebody typed, and if it is open. Behind each `=` is the value at the start. A fact is yes or no, or one value of a short list. Locked is no fact of its own: the door is locked when the count is three. All facts at one moment are the **world** at that moment. The tool calls it a **situation**.

**What can happen: the steps.** The door has three, and people start all of them. The software can also do a step by itself: the screen, further down, gets two.

```blood
pub enum DoorStep { SomebodyTypesRightCode, SomebodyTypesWrongCode, SomebodyClosesDoor }
pub enum DoorSays { Nothing, Opens { for_right_code: bool = false }, Refuses { counted: bool = false } }
```

The second line is what people can hear from the door. Its first value is silence.

**What follows, and what must never be: the rules.** They are in one data file, and each sentence of the plan becomes an **entry**. This is the entry for AC2, on three lines. In the file, each value has its own line.

```json
{"n": 1, "step": "SomebodyTypesWrongCode", "status": {"wrong": ["None", "One", "Two"], "open": false},
 "response": {"Refuses": {"counted": true}}, "next": {"wrong": {"after": "wrong"}},
 "source": {"doc": "locker.md", "number": "AC2", "line": 13}}
```

Read it beside AC2. "Closed and not locked" is `status`: the door is not open, and the count is below three. "Refuses and says that this try counted" is `response`. "One more wrong code" is `next`: the count goes to the value after it. `source` is the line of the sentence.

A promise is shorter:

```json
{"promise": "P4", "when": "Always", "never": {"wrong": "Three", "open": true},
 "source": {"doc": "locker.md", "number": "P4", "line": 23}}
```

## Every order

From the start, the tool tries every step. In each new situation it tries every step again, until no new situation comes. After each step it checks every promise. There is no clock: only the order of the steps matters.

The door comes to five situations:

```mermaid
flowchart LR
    S0(["closed<br>no wrong code"]) -- wrong code --> S1(["closed<br>one"])
    S1 -- wrong code --> S2(["closed<br>two"])
    S2 -- wrong code --> S3(["locked<br>three"])
    S0 -- right code --> O(["open"])
    S1 -- right code --> O
    S2 -- right code --> O
    O -- somebody closes it --> S0
```

The picture leaves out the steps that change nothing, such as a code at the locked door. The tool tries them, too.

## One word for each island

The door and the screen of the locker share no fact. So they are two **islands**, and each one gets its own word.

Here is each word, with one change to the plan and the same change in the data file. BREAKS goes on from HOLE. The others start from the plan as it is in the example.

### HOLE: the plan says nothing

Take AC5 away. Now somebody can type a wrong code while the door is open, and no sentence says what follows.

```text
○ [HOLE] door: the plan doesn't say what happens here

  SomebodyTypesWrongCode has no entry in 1 situation

  trace: the way to the nearest one, 1 step
  1  SomebodyTypesRightCode  answers Opens {"for_right_code":true}
                             open: false → true
  ○  SomebodyTypesWrongCode  no entry for
                             wrong: None
                             open: true

  5 situations, 0 where a type cut the walk
  no wrong answer was tried yet
```

Next to each word stands what it means. The **trace** is the way there: each step, what people hear, and what it changes. The last lines count what was tried. HOLDS, below, explains them.

### BREAKS: a promise breaks in some order

Fill the hole with a sentence that sounds fine: "A wrong code also counts while the door is open."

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

Somebody opens the door with the right code, and then types three wrong ones. Now the door is locked, and it stands open. No single sentence is wrong. Only the order shows the mistake.

### DISAGREE: two sentences say different things

Go back to the plan as it is in the example, and let AC2 lose its condition: "A wrong code is refused and counted." Now AC2 and AC5 both fit a wrong code at the open door.

```text
≠ [DISAGREE] door: two parts of the plan say different things

  SomebodyTypesWrongCode: one entry says that nothing happens, and the other one doesn't
  ≠ AC2, flow 1, entry 1 (locker.md:13)
  ≠ AC5, flow 1, entry 1 (locker.md:18)

  5 situations, 0 where a type cut the walk
  no wrong answer was tried yet
```

### NEVER ENDS: the software's own work goes round

Give the screen two steps of its own, each from a sentence that sounds fine alone: "The screen turns off after a while, to save power" and "A dark screen turns on, to greet." Together the screen never comes to rest: on, off, on, off.

```text
↺ [NEVER ENDS] screen: the product's own work goes round in a circle

  trace: the circle begins at the start
  ↺  ScreenTurnsOn   lit: false → true
  ↺  ScreenTurnsOff  lit: true → false

  2 situations, 0 where a type cut the walk, 1 case
  no wrong answer was tried yet
```

The tool calls your software the product.

### UNSURE: nothing is wrong, but HOLDS would say too much

Add a sentence under AC3, about something that can never be: "If somebody closes a locked door that stands open, it closes." No order comes to a locked door that stands open, so nobody knows if this sentence is right.

```text
? [UNSURE] door: nobody can say that it holds, and this is why

  ? nothing uses AC3, flow 1, entry 3 (locker.md:17): no way comes to it, or
    its step never happens where it fits

  5 situations, 0 where a type cut the walk
  no wrong answer was tried yet
```

UNSURE has other reasons, too: a promise that can't break, a criterion that nothing needs, or a search that stopped at its limit. Each time it names the reason.

### HOLDS

The plan as it is in the example:

```text
✓ [HOLDS] door: each promise is kept, in every order of the steps

  P1, P2, P4 ✓ kept

  5 situations, 0 where a type cut the walk
  wrong answers tried:
    12 that people would hear and no promise forbids
    0 more where the walk would find something else
```

The last lines count what was tried. The tool made up 12 wrong answers that people would hear, such as a door that locks after the first wrong code, and no promise forbids them. The number alone is not good or bad. For each one, ask if it would hurt somebody. If it would, write a promise against it.

## Why you can trust HOLDS

The tool says HOLDS only if all of this is true:

- **Every order was tried.** If a search stops at its limit, the word is never HOLDS.
- **The plan has no hole, and nothing disagrees.**
- **No promise breaks.**
- **Every criterion is needed.** The tool takes each one away, and then it has to find something.
- **Everything is used.** For each entry, some order comes to the place where it fits.
- **Every promise can break.** The tool plants **wrong answers** itself: it changes one value that the software says or does, one at a time and only in memory. Each promise has to break at least once: for a wrong answer, or when one criterion is gone. A promise that can't break proves nothing.
- **The software's own work ends.**

So "not checked" never looks like HOLDS. [What HOLDS means](what-holds-means.md) explains each number of the last lines, and [the tool's own spec](../twin_tests/spec.md) has the exact list.

## What it can't see

- **Your plan.** The tool reads the twin, and never the document. Each entry points to its line, and only you can see if the two say the same.
- **Your finished software.** A way that broke the plan is a good test for it, and you write that test yourself.
- **What nobody wrote down.** [What HOLDS means](what-holds-means.md) shows nine kinds of plans that hold although something is missing.
- **Numbers and time.** A fact is yes or no, or one value of a short list. The door counts to three with a list. "Before the reminder" can be said, and "within ten seconds" can't.
- **Very big plans.** It tries up to 200,000 situations. Above that the word is never HOLDS.

## The words

- **Plan.** The document that says what the software does.
- **Twin.** Your planned software as a few types and one data file for each island, written from the plan.
- **Fact.** One thing that can be true, such as "the door is open".
- **World, or situation.** All facts at one moment.
- **Step.** One thing that can happen, started by a person, by another system, or by the software itself.
- **Trace.** The way to a problem: its steps in their order, with what people hear and what changes.
- **Entry.** One sentence of the plan in the data: when it fits, what people hear, what changes.
- **Promise.** A sentence that says what must never be, such as "A locked door is never open".
- **Island.** A part of the software that is tried alone and gets its own word.
- **Wrong answer.** A mistake that the tool plants into your rules itself, to see that a promise notices it.
- **Product.** The tool's word for the software that you plan.

## Next

[Make a twin](new-twin.md) builds one from the first line to HOLDS, with a flower pot.
