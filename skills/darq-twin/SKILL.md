---
name: darq-twin
description: 'Makes a digital twin of software that is still a plan: lists the rules of its document, asks what is open, and lets darq-twin try every order of the steps. Use when somebody asks for a twin of a plan, a spec, a story or a PRD, or wants such a twin updated after the document changed. Not for a review of code.'
---
# A digital twin of your software

A person has a plan for software. You turn its document into a twin: types and data, each part with its sentence. The tool darq-twin then tries every order of the steps and says if the promises hold. People build on its HOLDS. A rule that you made up, or one that you skipped, makes it a false one.

**The guide** has the format of the types and the data, and what each word of the tool means. Save it outside of the project, and read it before step 1, 100 lines at a time, to the end of its part 8, "When the plan changes":

```sh
curl -fsSL https://raw.githubusercontent.com/dark-builders/darq-twin/main/docs/new-twin.md -o "${TMPDIR:-/tmp}/new-twin.md"
```

Do the steps in this order. Where a step says **wait**, end your turn, and go on only with the person's answer.

## 1. List the rules

Read the whole document. A rule says what the software does when something happens, or what it always or never does. A goal, a date, a wish such as "it is fast", a look, the work of its team, or how the code is written is no rule, also with "always" or "never" in it.

**If you find no rule,** say so. Name the sentences that come closest, and why they are none. Write no file, and stop.

Otherwise make the folder that the person named, or else one beside the document, such as `plan_twin` for `plan.md`. Write only the list into it, `plan.rules.json`:

```json
[
  {"number": "AC1", "line": 12, "text": "The start button begins the wash", "place": "Twin"},
  {"number": "Goals", "line": 4, "text": "cheaper than today", "place": "LeftOut", "why": "A goal, and no rule."}
]
```

- **One row for each line** that says a rule, or that something can happen, also in a note or a table. Each number and each point below it needs a row, also if it is no rule.
- **`number`** is what the line begins with: in bold (`**AC1**`), in a heading (`### AC1 — Start`), or in the first cell of a table. It has letters and digits, and no space. A line without one takes what stands nearest above it, a number or the whole text of a heading, and else `no heading`.
- **`text`** is a piece of this line, word for word, that no other line of the same number has.
- **`place`** is where the line belongs:
  - `Twin`: every rule. The test of step 4 names it until the data has it.
  - `LeftOut`: no rule, or the same as another row. `why` says what it is. "Not modelled" is no reason.
  - `Open`: only if the person didn't answer your question about it. `why` has the question. A row that you haven't done yet is never `Open`.

Then read the document again, line by line. The test finds only forgotten numbers of these forms, and points below them. It doesn't find other sentences, or numbers such as `### 3. Members`, `### Story 1.2: ...`, `- FR3: ...` without bold, or one in the second column of a table.

## 2. Ask what the document leaves open

For everything that can happen, whoever starts it, look if the document answers this:

1. **Does it take time?** If the document doesn't say, ask this first, together with what can happen before it is done.
2. **What follows in each situation?** Too early, too late, twice, at the same time as something else, after the end.
3. **What ends it?** If the software does something again, how often, and what stops it?
4. **Do two sentences disagree?**

Each gap is a question with two or more sentences that could stand in the document:

> **1.** Line 12: the start button begins the wash. Does the wash take time, and what if somebody opens the lid before it ends?
> - "The wash is over at once."
> - "The wash takes a while. If the lid opens, it stops."
> - "The wash takes a while, and the lid stays locked until the end."
> - Something else, or leave it open?

Don't say which one is better or usual. Put all questions into one message, one for things that are alike, and show what you left out and why. **Wait.**

- **They took a sentence:** write it into the document, at the end of the line that it belongs to, so that no other line moves.
- **They said it in their own words:** show the exact sentence, together with step 3, and write it after their yes.
- **No answer:** the row becomes `Open`. Don't fill the gap yourself.

Change nothing else in the document.

## 3. Agree on the promises

A promise says what must never happen to people, or what is always so in the end. It can stand anywhere: look at every row with "never", "shall not", "always", "only", "still" or "in the end". Show each one in plain words, with one short story that it allows and one that it forbids. If there is none, ask for them as in step 2. **Wait** for a yes to each. After a no, the row is a rule like the others.

## 4. Write the twin

1. **Set up:** run `blood new .` in the folder of the twin, which keeps your list, and then `blood pkg add` as in part 1 of the guide. If `blood` is missing, ask before you install it.
2. **The test:** copy `rules_tests.blood.txt`, which stands beside this file, into the folder as `rules_tests.blood`. Change only the namespace, `plans()`, `data()` and `FOLDER`, which stays `""`.
3. **The types,** as in part 3. Use only the forms that stand there, and write no sentence of the document into a Blood file.
4. **The data,** as in part 4: first the steps and the promises, then **one number of the list after the other**. In a `source`, `doc` is the way from the folder of the twin, such as `../plan.md`. For something open, write no entry.

After each number, run `blood test`: it names every row that is still missing. Go on until it names only rows that are `Open`, also if that takes long. A row becomes `LeftOut` now only with the person's yes.

The tool can't see two mistakes: `{"as": ...}` between facts of different types, and a message that goes out for ever, because no fact remembers it.

## 5. Run it

Run `blood run -- explore`, and look up its word in part 6 of the guide. From here on, every message begins with a line of step 6, also one with a question.

- **Another word than HOLDS:** compare each entry on the way, or in the reason, with its sentence.
  - An entry says less than its sentence, or something else: correct the entry.
  - All entries are right: the document has a gap or a mistake. Tell the way as a short story, and ask as in step 2. **Wait.** Never add a rule or change a promise only to see HOLDS.
  - The person has left this question open already: go to step 6.
- **HOLDS:** run `blood run -- explore --long`, and go through part 7 of the guide. Tell the person each wrong answer on the list in plain words, and ask which ones would hurt somebody. Those need a promise, as in step 3. **Wait.** If the list is empty, say so and go on.

## 6. Say how it stands

Count the rows of each place with `grep -c`. Your message begins with one of these lines, before any word of `explore`:

> **The twin is finished.** 46 rows: 40 in the twin, 6 left out.

> **The twin is not finished.** 46 rows: 37 in the twin, 6 left out, 3 open.

It is finished only if `explore` says HOLDS for each island, `blood check` and `blood test` end with 0, and the person has seen the list of `--long`. Then say where it is, and that HOLDS is about the plan and not about the code. If not, name each open question and what else is missing, also after a HOLDS: the tool doesn't know your questions.

## When the document has changed

Read it again as in step 1, and bring the list up to date. `blood test` names each line that has moved, each new number and each new point below one, but no other new rule. Then do steps 2 to 6 for what is new, with part 8 of the guide. An entry whose sentence is the same gets only its new line.
