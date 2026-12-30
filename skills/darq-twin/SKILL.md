---
name: darq-twin
description: 'Makes a digital twin of planned software, and tries every order of its steps. Use when somebody asks for a twin of a plan, a spec, a story or a PRD, or for its update. Not for a review of code.'
---
# darq-twin

People build on its HOLDS: a rule you made up or skipped makes it false.

Read all of **the guide** now, 100 lines at a time: `curl -fsSL https://raw.githubusercontent.com/dark-builders/darq-twin/main/docs/new-twin.md | sed -n '1,100p'`

**Your turn ends only with a question the person has to answer, or a finished twin.** Before you write "next I would", do it.

**More than one twin?** Each gets its own folder and list. Finish one, then the next.

## 1. List the rules

Read the whole document. A rule says what the software does when something happens, or what it always or never does. A goal, a date, a wish like "it is fast", a look, the work of its team, or how to write the code is no rule, also with "always" or "never".

**If you find no rule,** say so, with the closest sentences and why they are none. Write no file.

Else make the folder the person named, or one like `plan_twin` beside the document. Write only `plan.rules.json` into it:

```json
[
  {"number": "AC1", "line": 12, "text": "The start button begins the wash", "place": "Twin"},
  {"number": "Goals", "line": 4, "text": "cheaper than today", "place": "LeftOut", "why": "A goal."}
]
```

- **One row for each rule,** also if two share a line, and for each thing that can happen, also in a note or a table. `number` is the same as in a `source`, and `text` the rule's own words in that line.
- **`Twin`** is the place of every rule. **`Open`** is only for a question without an answer, and for a rule newer than the data, until the data has it. `why` says what is missing.
- **`LeftOut`** has only four reasons, named in `why`: it is no rule, another `Twin` row says the same, the person said so, or "Later" with the name of its part or twin.

Then read it all again, line by line, for lines that don't fit together and forgotten rules.

**More than 40 `Twin` rows?** Before step 2, show the document's parts with their row counts, and ask which comes first. The others are `LeftOut`: "Later".

## 2. Ask the first questions

**The promises** say what must never happen to people, or is always so in the end. Look for "never", "shall not", "always", "only", "still" and "in the end". Show each in plain words, with a short story it allows and one it forbids, and ask for a yes. If there is none, ask what must never happen.

**A step that can't be taken back** (it pays, sends, deletes or opens something) needs a promise: at most once for the same thing, and never together with its opposite. If no sentence says so, ask for one.

**The first questions,** eight at most, in this order:

1. Do two lines say different things about one step, like only one with a limit, or two orders? Name both with their numbers, and ask which counts.
2. Does a step take time, and what can happen before it is done?
3. "While" or "as long as": what follows if the same thing comes when it is not so?
4. How often does the software do something again, and what stops it?

All other gaps wait for step 5. Each question offers sentences that could stand in the document:

> **1.** Line 12: the start button begins the wash. What if the lid opens before it ends?
> - "If the lid opens, the wash stops."
> - "The lid stays locked until the end."
> - Something else, or leave it open?

Recommend none. Put it all into one message, and end your turn. A promise needs one yes, and a new one only if its words change. After a no, its row is a rule like the others.

**With each answer:**

- **They took a sentence:** write it behind the one it belongs to, in a table in the same cell, and never on a new line: that moves the sources. Give it its own row.
- **They used their own words:** use them in the data. Show the exact sentence next time. After their yes, write it down like that, with its row.
- **The document may not change:** write the answers into `answers.md` beside the data, as `- **A1** ...`, with its own list and pair in `plans()`.
- **No answer,** also to a promise: the row becomes `Open`. A promise you proposed gets an extra `Open` row on the line of its step, with other words of that line as `text`, like `**AC3**`, and the promise in `why`.

## 3. Set up

1. Run `blood new .` in the folder of the twin, then `blood pkg add` as in part 1. If `blood` is missing, ask before you install it.
2. Copy `rules_tests.blood.txt` from beside this file to `rules_tests.blood`, and change only what its first lines name.
3. Write `{}` into each new data file, and run `blood test`: it names every line the twin lacks.

## 4. Write the twin

Write **the types** as in part 3. Use only its forms, and no sentence of the document. If a rule finds no place in them, add a fact, a value or a note.

**What is open has to show as a HOLE.** The types and steps lead to each question nobody answered, each thing somebody does at another moment than the document says, and each failure while the software ends something. If no sentence says what follows there, write no entry, not even "nothing happens" in `others`.

Write **the data** as in part 4: first the steps and the promises, then the list, number by number. Run `blood test` after each, until only rows that need an answer are left.

A fact has to remember each "later" and "once". For a step that can't be taken back, a note counts what people got, up to `Twice`.

## 5. Run it

Run `blood run -- explore`, and look up its word in part 6. Before each message, do steps 6 and 7.

- **UNSURE** is your own work. Ask only if the document lacks a rule.
- **HOLE, BREAKS, DISAGREE or NEVER ENDS:** read the sentences of its steps again. If they say more or something else, correct the data. Else it is your next question, unless the person left it open. Tell the way as a short story, as in step 2: all that this run and `blood test` show in one message, eight questions at most.
- **HOLDS:** if a question about what happens is open, the twin doesn't reach it: back to step 4. Else run `explore --long`, and go through part 7. Tell the person each wrong answer in plain words, and ask which would hurt somebody: those need a promise.
- **Then plant a mistake for each promise,** the one it is there for, like paying twice, or together with the opposite. Each gets a copy of the folder, where `explore` has to say BREAKS and name this promise. If it names another one, take that one out of the copy, also from its flows and cases. If none breaks, repair the promise.

## 6. Ask a second reader

After each change of the document or the data, give a fresh agent both, `answers.md`, the list, the types, every message of the person, and only this task:

> Read the document line by line: does each thing the software does or never does have its own row on the list, also the last in a line? Is all of each `Twin` row in the data, and each `why` true? Then read each entry, note, case and promise of the data next to the line it names. Does it say more than the line, less, or the opposite? "Nothing happens" (no `next`, no `response`) needs a line, too. Does a sentence say so for each start value in the types? Before you report a find, look for support in another line or word of the person. "No finds" is a good answer. Change nothing.

If you can't, do this yourself. Check each find at its line: about half are wrong. Correct the data if a line says so, and ask if none does. Never add a rule or weaken a promise for a find.

## 7. Say how it stands

Your message begins with one of these lines for each twin, before any word of `explore`. Count with `grep -c`:

> **The twin is finished.** 46 rows: 40 in the twin, 6 left out.

> **The twin of the checkout is finished.** 90 rows: 38 in the twin, 52 left out. Payment has no twin yet.

> **The twin is not finished.** 46 rows: 37 in the twin, 6 left out, 3 open.

It is finished only if `explore` says HOLDS for each island, `blood check` and `blood test` end with 0, each promise broke in its own copy, no sentence waits for a yes, and the person has seen the list of `--long`. Then say where it is, what you left out, that no way through two islands was tried, and that HOLDS is about the plan, not the code. If not, name each open row.

## The document has changed

Read it again, bring the list up to date, and do steps 2 to 7 for what is new, as in part 8. Never empty a data file.
