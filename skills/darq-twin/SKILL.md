---
name: darq-twin
description: 'Makes a digital twin of planned software, and tries every order of its steps. Use when somebody asks for a twin of a plan, a spec, a story or a PRD, or wants one updated after the document changed. Not for a review of code.'
---
# A digital twin of your software

You turn a plan into types and data, and darq-twin tries every order of the steps. People build on its HOLDS: a rule that you made up or skipped makes it false.

**The guide** has eight parts. Read all of it now, 100 lines at a time:

```sh
curl -fsSL https://raw.githubusercontent.com/dark-builders/darq-twin/main/docs/new-twin.md | sed -n '1,100p'
```

**Your turn ends only with a question that the person has to answer, or with a finished twin.** Before you write "next I would", do it.

**More than one twin?** Each gets its own folder and list, where a row of the other one is `LeftOut`. Finish one, then the next.

## 1. List the rules

Read the whole document. A rule says what the software does when something happens, or what it always or never does. A goal, a date, a wish such as "it is fast", a look, the work of its team, or how to write the code is no rule, also with "always" or "never".

**If you find no rule,** say so, with the closest sentences and why they are none. Write no file.

Else make the folder that the person named, or one such as `plan_twin` beside the document. Write only the list `plan.rules.json` into it:

```json
[
  {"number": "AC1", "line": 12, "text": "The start button begins the wash", "place": "Twin"},
  {"number": "Goals", "line": 4, "text": "cheaper than today", "place": "LeftOut", "why": "A goal."}
]
```

- **One row for each rule,** also if two share a line, and for each thing that can happen, also in a note or a table. `number` is the same as in a `source`, and `text` the rule's own words in that line.
- **`Twin`** is the place of every rule.
- **`LeftOut`** has only three reasons, and `why` says which: it is no rule, another row in the twin says the same, or the person said so.
- **`Open`** is only for a question without an answer.

Then read the document again, line by line, for lines that don't fit together and for forgotten rules: the test only names a forgotten number such as `**AC3**`.

**More than 40 `Twin` rows?** Before step 2, show the parts of the document with their number of rows, and ask which one comes first. The other parts are then `LeftOut`: the person said so.

## 2. Ask the first questions

**The promises** say what must never happen to people, or what is always so in the end. Look for "never", "shall not", "always", "only", "still" and "in the end". Show each in plain words, with a short story that it allows and one that it forbids, and ask for a yes. If there is none, ask what must never happen.

**A step that can't be taken back** (it pays, sends, deletes or opens something) needs a promise: at most once for the same thing, and never together with its opposite. If no sentence says so, ask for one.

**The first questions,** eight at most and in this order, are about what `explore` can't show you later:

1. Do two lines say different things about one step, such as only one with a limit, or two orders? Name both with their numbers, and ask which one counts.
2. Does a step take time, and what can happen before it is done?
3. "While" or "as long as": what follows if the same thing comes when it is *not* so?
4. How often does the software do something again, and what stops it?

All other gaps wait for step 5. Each question offers sentences that could stand in the document:

> **1.** Line 12: the start button begins the wash. What if the lid opens before it ends?
> - "If the lid opens, the wash stops."
> - "The lid stays locked until the end."
> - Something else, or leave it open?

Recommend none. Put all this into one message, and end your turn. A promise needs one yes, and a new one only if its words change. After a no, its row is a rule like the others.

**With each answer:**

- **They took a sentence:** write it at the end of its line in the document.
- **They used their own words:** use them in the data. Show the exact sentence in your next message, and write it down after their yes.
- **The document may not change:** write the answers into `answers.md` beside the data, as `- **A1** ...`, with its own list and pair in `plans()`.
- **No answer,** also to a promise: the row becomes `Open`. A promise that you proposed gets an extra `Open` row on the line of its step, with other words of that line as `text`, such as `**AC3**`, and the promise in `why`.

## 3. Set up

1. Run `blood new .` in the folder of the twin, then `blood pkg add` as in part 1. If `blood` is missing, ask before you install it.
2. Copy `rules_tests.blood.txt` from beside this file to `rules_tests.blood`, and change only what its first lines name.
3. Write `{}` into each data file, and run `blood test`: it names every row that the twin lacks.

## 4. Write the twin

Write **the types** as in part 3. Use only its forms, and no sentence of the document. If a rule finds no place in them, add a fact, a value or a note.

**What is open has to show as a HOLE.** The types and steps lead to each question that nobody answered, each thing that somebody does at another moment than the document says, and each failure while the software ends something. If no sentence says what follows there, write no entry, not even "nothing happens", and none in `others`.

Write **the data** as in part 4: first the steps and the promises, then one number of the list after the other. Run `blood test` after each, until only rows that need an answer are left.

If a sentence says "later" or "once", a fact has to remember it. For a step that can't be taken back, a note counts what people got, up to `Twice`.

## 5. Run it

Run `blood run -- explore`, and look up its word in part 6. Each message from here on goes through steps 6 and 7.

- **UNSURE** is your own work: part 6 has the repairs. Ask only if the document lacks a rule for it.
- **HOLE, BREAKS, DISAGREE or NEVER ENDS:** read the sentences of its steps again. If they say more or something else, correct the data. If not, it is your next question, unless the person left it open. Tell the way as a short story, as in step 2: all that this run and `blood test` show in one message, eight questions at most.
- **HOLDS:** if a question about what happens is open, the twin doesn't reach it: go back to step 4. Else run `explore --long`, and go through part 7. Tell the person each wrong answer on the list in plain words, and ask which would hurt somebody: those need a promise.
- **Then plant the worst mistakes,** each in a copy of the folder: a step that can't be taken back happens twice, or together with its opposite. If `explore` doesn't say BREAKS, repair the promise.

## 6. Ask a second reader

After each change of the data, start a fresh agent. Give it the document, `answers.md`, the list, the data, every message of the person, and only this task:

> Read each entry, note, case and promise of the data next to the line that it names. Does it say more than the line, less, or the opposite? "Nothing happens" (no `next`, no `response`) needs a line, too: if a wash begins while the pump still runs, what becomes of the pump? Then check the list: is all of each `Twin` row in the data, and is each `why` true? Before you report a find, look for another line or a word of the person that supports the entry. "No finds" is a good answer. Change nothing.

If you can't, do this yourself. About half of all finds are wrong, so check each at its line. Correct the data if a line says so, and ask if none does. Never add a rule or weaken a promise for a find.

## 7. Say how it stands

Your message begins with one of these lines for each twin, before any word of `explore`. Count with `grep -c`:

> **The twin is finished.** 46 rows: 40 in the twin, 6 left out.

> **The twin is not finished.** 46 rows: 37 in the twin, 6 left out, 3 open.

It is finished only if `explore` says HOLDS for each island, `blood check` and `blood test` end with 0, each planted mistake broke a promise, no sentence waits for a yes, and the person has seen the list of `--long`. Then say where it is, what you left out, that no way through two islands was tried, and that HOLDS is about the plan, not the code. If not, name each open question.

## When the document has changed

Read it again, bring the list up to date, and do steps 2 to 7 for what is new, as in part 8.
