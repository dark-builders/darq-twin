# The review agent

An AI agent that reviews pull requests. While it reads, the author pushes, somebody merges, reading fails, or an answer of GitHub gets lost.

This example also has what every twin of a real plan should have: a list of the rules of its plan, and a test that compares the plan, the list and the data.

| File | What |
|---|---|
| `review.md` | The plan: eight criteria and five promises |
| `review_agent.blood` | The types |
| `review.json` | The rules |
| `review.rules.json` | The list: for each rule of the plan its number, its line, some of its words, and its place |
| `rules_tests.blood` | The test that compares them. Copy it for your own twin, and change the names at its top. |
| `review_agent_tests.blood` | Tests that the twin holds, that it doesn't hold without AC1 to AC7, and that the test above sees each mistake |

## Run it

The example runs from a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/review_agent
blood run -- explore
```

```text
✔ HOLDS       review agent
╰ 39 situations, 0 where a type cut the walk, wrong answers tried: 1 that people would hear and no promise forbids, 0 more where the walk would find something else
```

## What to look at

- **A push after a merge.** It is easy to forget. The first line below `Use` says that nothing happens then, and entry 2 of `others` says the same. Take this entry out, and lower the `n` of the ones behind it by one: `explore` says HOLE after `SomebodyMerges`.
- **Time in between.** The fact `posted` is the time between a review and GitHub's answer. If the answer gets lost, the reviewer tries again, and AC5 says what happens then.
- **The wrong answer that is left.** `blood run -- explore --long` shows it: an issue about a commit without a bug. The plan makes no promise about that. Would it hurt somebody? Then it needs one.

## The list and its test

In `review.rules.json`, each rule has a place: `Twin`, `LeftOut` with a reason, or `Open` with its question. A rule has a number in bold (`**AC1**`), in a heading (`### AC1`), or in the first cell of a table. A line without one goes by the number above it, up to the next heading, and else by its heading. A number in a heading goes on below a deeper heading, such as `#### Acceptance criteria`.

`blood test` compares the list with the plan and the data. It fails and names the rule or the source if a line has moved, if a numbered rule or a point below it is not on the list, if a rule is open, if a reason or a question is missing, or if the data has no source for a rule that should be in the twin. For a rule with a number, that has to be the source of an entry, a case or a promise. A source at a step or a note isn't enough. Each line needs its own, and only a number in a heading is also covered by a line below it.

It can't see everything, so look yourself:

- A rule without a number that is on no list, if it isn't a point below a number. For the test, `- AC1: The bell answers` has no number, because it isn't bold, `**AC 1**` has none, because of the space, and `### 3. Members` has none, because it has no letter.
- The second number in one place, such as FR4 in `| FR3, FR4 | ... |`. The line goes by FR3.
- A sentence that changes behind the words that the list has.
- A source that names a wrong line of the same number or heading, if this line is on the list, too.
- Two rules in one line, if only one of them has a source.
- A promise that only an entry names, and nothing in `promises`.
- A table without `|` at its edges, a code block with four marks, and a heading with spaces before it.
- A file with the same name in another folder, if the twin's own is missing.
