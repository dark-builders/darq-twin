---
name: darq-twin
description: 'Makes a digital twin of software that is still a plan: lists the rules of its document, asks what is open, and lets darq-twin try every order of the steps. Use when somebody asks for a twin of a plan, a spec, a story or a PRD, or wants such a twin updated after the document changed. Not for a review of code.'
---
# A digital twin of your software

A person has a plan for software. You turn its document into a twin: types and data, each part with the sentence that it comes from. The tool darq-twin then tries every order of the steps and says if the promises hold. People build on its HOLDS. A rule that you made up gives a false one, so ask wherever the document is silent.

**The guide** has the format of the types and the data, and what each word of the tool means. Read all of it first, and not a summary:

```sh
curl -fsSL https://raw.githubusercontent.com/dark-builders/darq-twin/main/docs/new-twin.md
```

Do the steps in this order. Where a step says **wait**, end your turn, and go on only with the person's answer.

## 1. List the rules

Read the whole document. A rule is about the software: what it does when something happens, or what it always or never does. A goal, a date, a wish such as "it is fast", a look, the work of its team, or how the code is written is no rule, also with "always" or "never" in it.

**If you find no rule,** say so. Name the sentences that come closest, and why they are none. Write no file, and stop.

Otherwise make a folder beside the document, and write only the list into it. For `plan.md`, that is `plan_twin/plan.rules.json`:

```json
[
  {"number": "AC1", "line": 12, "text": "The start button begins the wash", "place": "Open"},
  {"number": "Goals", "line": 4, "text": "cheaper than today", "place": "LeftOut", "why": "A goal, and no rule."}
]
```

- **One row for each line** that says a rule, or that something can happen: sentences, notes, each row of a table, and each point below a numbered rule.
- **`number`** is what the rule begins with: in bold (`**AC1**`), in a heading (`### AC1 — Start`), or in the first cell of a table. It has letters and digits, and no space. A line without one takes what stands nearest above it, a number or the whole text of a heading, and else `no heading`.
- **Some numbers don't count as one:** `### 3. Members`, `### Requirement 3: ...`, `### Story 1.2: ...`, `- FR3: ...` without bold, and a number in the second column of a table. The test of step 4 stays green if you forget one of these, so look for them yourself.
- **`text`** is a piece of this line, word for word, that no other line of the same number has.
- **`place`** is `Open` for each rule now. It becomes `Twin` in step 4. `LeftOut` needs its reason in `why`. Each number needs a row, also if it is no rule.

Done when you have read the document a second time, line by line, and no rule is without a row.

## 2. Ask what the document leaves open

For everything that can happen, whoever starts it, look if the document answers this:

1. **Does it take time?** If the document doesn't say, this is your first question about it, together with what can happen before it is done.
2. **What follows in each situation?** Too early, too late, twice, at the same time as something else, after the end.
3. **What ends it?** If the software does something again, how often, and what stops it?
4. **Do two sentences disagree?**

Each gap is a question with two or more sentences that could stand in the document:

> **1.** Line 12: the start button begins the wash. Does the wash take time, and what if somebody opens the lid before it ends?
> - "The wash is over at once."
> - "The wash takes a while. If the lid opens, it stops."
> - "The wash takes a while, and the lid stays locked until the end."
> - Something else, or leave it open?

Don't say which one is better or usual: that is the person's decision. Put all questions into one message, with a single one for things that are alike, and say what you left out. **Wait.**

Then, for each question:

- **They took a sentence:** write it into the document, at the end of the line that it belongs to, so that no other line moves.
- **They said it in their own words:** show the exact sentence, together with step 3, and write it after their yes.
- **No answer:** the row stays `Open`, with the question in `why`. Go on, and don't fill the gap yourself.

Change nothing else in the document: it belongs to the person.

## 3. Agree on the promises

A promise says what must never happen to people, or what is always so in the end. Show each one in plain words, with one short story that it allows and one that it forbids. If the document has none, ask for them as in step 2. **Wait** for a yes to each promise. One without a yes stays `Open`.

## 4. Write the twin

1. **Set up** as in part 1 of the guide, with `blood new` and `blood pkg add`. Run `blood new plan_twin` beside the document: it keeps your list. You need no clone and no workspace file. If `blood` is missing, ask before you install it.
2. **The types,** as in part 3. Use only the forms that stand there, and write no sentence of the document into a Blood file.
3. **The data,** as in part 4, row by row of the list. In a `source`, `doc` is the way from the folder of the twin, such as `../plan.md`, and each line that you name has a row. When the data says all of a row, its place is `Twin`. For something open, write no entry.
4. **The test:** copy `rules_tests.blood.txt`, which stands beside this file, into the folder as `rules_tests.blood`. Change only the namespace, `plans()`, `data()` and `FOLDER`, which stays `""`.

The tool can't see two mistakes: `{"as": ...}` between two facts of different types, and a message that goes out again and again, because no fact remembers that it was sent.

Done when `blood check` ends with 0, and `blood test` complains only about rows that are open.

## 5. Run it

Run `blood run -- explore`, and look up its word in part 6 of the guide.

- **Another word than HOLDS:** compare each entry on the way, or in the reason, with its sentence.
  - An entry says less than its sentence, or something else: correct the entry.
  - All entries are right: the document has a gap or a mistake. Tell the way as a short story, and ask as in step 2. **Wait.** Never add a rule or change a promise only to see HOLDS.
  - The person has left this question open already: go to step 6.
- **HOLDS:** run `blood run -- explore --long`, and go through part 7 of the guide. Tell the person every wrong answer on the list in plain words, with those that are alike together, and ask which ones would hurt somebody. Those need a promise, as in step 3. **Wait.** If the list is empty, say so and go on.

## 6. Finish

The twin is finished when `explore` says HOLDS for each island, `blood check` and `blood test` end with 0, no row is `Open`, and the person has seen the list of `--long`. Then say where it is, what you left out and why, and that HOLDS is about the plan and not about the code.

If one of these is missing, say first that the twin is **not finished**, and name each open rule. Do so also if `explore` says HOLDS: the tool doesn't know your questions.

## When the document has changed

Read it again as in step 1, and bring the list up to date. `blood test` names each row and source whose line has moved, and each new number, but no new rule without a number. Then do steps 2 to 6 for what is new, with part 8 of the guide. An entry whose sentence is the same gets only its new line.
