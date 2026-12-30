---
name: darq-twin
description: 'Makes a digital twin of software that is still a plan, and tries every order of its steps. Use when somebody asks for a twin of a plan, a spec, a story or a PRD, or wants such a twin updated after the document changed. Not for a review of code.'
---
# A digital twin of your software

You turn a person's plan for software into a twin: types and data, each part with its sentence. Then darq-twin tries every order of the steps and says if the promises hold. People build on its HOLDS, and a rule that you made up or skipped makes it a false one.

**The guide** has the format and the words of the tool. Save it outside the project, and read it now, 100 lines at a time, to the end of part 8:

```sh
curl -fsSL https://raw.githubusercontent.com/dark-builders/darq-twin/main/docs/new-twin.md -o "${TMPDIR:-/tmp}/new-twin.md"
```

**Your turn ends only with a question that the person has to answer, or with a finished twin.** Before you write "next I would", do it.

**More than one twin?** Each gets its own folder and list, and a row of the other one is `LeftOut` there. Do all steps for one, then for the next.

## 1. List the rules

Read the whole document. A rule says what the software does when something happens, or what it always or never does. A goal, a date, a wish such as "it is fast", a look, the work of its team, or how to write the code is no rule, also with "always" or "never" in it.

**If you find no rule,** say so. Name the sentences that come closest, and why they are none. Write no file.

Otherwise make the folder that the person named, or one beside the document, such as `plan_twin` for `plan.md`. Write only the list into it, `plan.rules.json`:

```json
[
  {"number": "AC1", "line": 12, "text": "The start button begins the wash", "place": "Twin"},
  {"number": "Goals", "line": 4, "text": "cheaper than today", "place": "LeftOut", "why": "A goal, and no rule."}
]
```

- **One row for each line** that says a rule, or that something can happen, also in a note or a table. `number` is the same as in a `source`, and `text` a piece of the line, word for word.
- **`Twin`** is the place of every rule.
- **`LeftOut`** has only three reasons, and `why` says which one: it is no rule, another row in the twin says the same, or the person said so.
- **`Open`** is only for a question that the person didn't answer. It never means "not done yet".

Then read the document again, line by line. No test finds a forgotten sentence without a number, or one such as `### 3. Members`, `- FR3: ...` or FR4 in `FR3, FR4`.

**More than 40 `Twin` rows?** Before step 2, show the parts of the document with their number of rows, and ask which one comes first. The other parts are then `LeftOut`: the person said so.

## 2. Ask for the promises and the first answers

**The promises** say what must never happen to people, or what is always so in the end. Look at every row with "never", "shall not", "always", "only", "still" or "in the end". Show each one in plain words, with one short story that it allows and one that it forbids, and ask for a yes. If there is none, ask what must never happen.

**The first questions,** eight at most, are only about what `explore` can't show you later:

1. Does a step take time? If the document doesn't say, ask this first, together with what can happen before it is done.
2. Does the software do something again? Ask how often, and what stops it.

All other gaps wait for step 5. Each question has two or more sentences that could stand in the document:

> **1.** Line 12: the start button begins the wash. Does the wash take time, and what if somebody opens the lid before it ends?
> - "The wash is over at once."
> - "If the lid opens before the end, the wash stops."
> - "The lid stays locked until the end."
> - Something else, or leave it open?

Recommend none. Put all this into one message, and end your turn. Write no data before the answer. A promise needs its yes: after a no, its row is a rule like the others.

**With each answer,** here and in step 5:

- **They took a sentence:** write it into the document, at the end of the line that it belongs to.
- **They used their own words:** use them in the data. Show the exact sentence in your next message, and write it into the document after their yes.
- **The document may not change:** write the answers into `answers.md` beside the data, as `- **A1** ...`, with its own list and pair in `plans()`.
- **No answer,** also to a promise: the row becomes `Open`. Don't fill the gap yourself.

## 3. Set up

1. Run `blood new .` in the folder of the twin, which keeps your list, and then `blood pkg add` as in part 1 of the guide. If `blood` is missing, ask before you install it.
2. Copy `rules_tests.blood.txt`, which stands beside this file, to `rules_tests.blood` there. Change only what its first lines name.
3. Write `{}` into each data file, and run `blood test`. It names every row that isn't in the twin yet: your work list.

## 4. Write the twin

Write **the types** as in part 3 of the guide. Use only the forms that stand there, and no sentence of the document. If a rule finds no place in them, add a fact, a value or a note.

**What is open has to show as a HOLE.** The types and steps lead into each of these situations:

- a question that nobody answered
- somebody does a thing at another moment than the document says
- something fails while the software ends something

If no sentence says what follows there, write no entry, not even "nothing happens", and none in `others`.

Write **the data** as in part 4: first the steps and the promises, then one number of the list after the other.

Run `blood test` after each number, until it names only rows that need an answer from the person.

If a sentence says "later" or "once", a fact has to remember it. Use `"as"` only between facts of the same type.

## 5. Run it

Run `blood run -- explore`, and look up its word in part 6 of the guide. Each message from here on goes through steps 6 and 7.

- **UNSURE** is your own work: part 6 has the repairs. Ask only if it needs a rule that the document doesn't have.
- **HOLE, BREAKS, DISAGREE or NEVER ENDS:** read again the sentences of the steps that it names.
  - They say more than the data, or something else: correct the data.
  - The data is right: this is your next question, unless the person has left it open before. Tell the way as a short story, and ask as in step 2. One message has everything that this run and `blood test` still show, eight questions at most.
- **HOLDS:** if a question about what happens is open, the twin doesn't reach it yet: go back to step 4. Else run `explore --long`, and go through part 7 of the guide. Tell the person each wrong answer on the list in plain words, and ask which ones would hurt somebody: those need a promise.

## 6. Let a second reader check it

If the data is new or has changed, start a fresh agent. Give it the document, `answers.md`, the list, the data, every message of the person, and only this task:

> Read each entry, note, case and promise of the data next to the line that it names. Does it say more than the line, less, or the opposite? "Nothing happens" (no `next`, no `response`) needs a line, too: if a wash begins while the pump still runs, what becomes of the pump? Then check the list: is all of each `Twin` row in the data, and is each `why` true? Before you report a find, look for another line or a word of the person that supports the entry. "No finds" is a good answer. Change nothing.

If you can't, read it like this yourself. About half of all finds are wrong, so decide each one at its line. Correct the data only if a line says so, and ask only if none does. Never add a rule or weaken a promise for a find.

## 7. Say how it stands

Your message begins with one of these lines for each twin, before any word of `explore`. Count with `grep -c`:

> **The twin is finished.** 46 rows: 40 in the twin, 6 left out.

> **The twin is not finished.** 46 rows: 37 in the twin, 6 left out, 3 open.

It is finished only if `explore` says HOLDS for each island, `blood check` and `blood test` end with 0, no sentence waits for a yes, and the person has seen the list of `--long`. Then say where it is, what you left out, and that HOLDS is about the plan, not the code. If not, name each question that is still open.

## When the document has changed

Read it again, and bring the list up to date. Then do steps 2 to 7 for what is new, as in part 8 of the guide.
