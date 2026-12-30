# darq-twin

[![check](https://github.com/dark-builders/darq-twin/actions/workflows/check.yml/badge.svg)](https://github.com/dark-builders/darq-twin/actions/workflows/check.yml)

**A digital twin of the software you planned. darq-twin tries everything that can happen in it, in every order, and shows what goes wrong, before you build.**

The twin is a world model of your software. You or your coding agent write it from your plan, before the software exists: what can be true (the facts), what can happen (the steps), and what must never be (the promises). Each part of it points to its sentence in the plan, with the line number.

darq-twin is for people and coding agents who plan software where things can happen in any order, and where some things must never happen.

![How it works: your plan becomes a twin. A capability is something that can happen, and it changes the world, which is what is true now. After each step the promises are checked: here, blue and pink are never both there. The tool tries every possible way. The shortest way to a broken promise goes back to your plan, and when the plan is better, you test your app with it](docs/assets/twin.svg)

In the picture, a capability is a step, and the world is all facts at one moment. The tool calls that a situation.

## A first look

A plan says what the software does (its criteria, AC) and what must never be (its promises, P). This one is for [a parcel locker](examples/parcel_locker/) that opens with a code:

> - **AC3** Three wrong codes lock the door, and it stays locked.
> - **P4** A locked door is never open.

In the twin, P4 is one line of data:

```json
{"promise": "P4", "when": "Always", "never": {"wrong": "Three", "open": true},
 "source": {"doc": "locker.md", "number": "P4", "line": 23}}
```

The door is locked when the count of wrong codes is three. Now somebody adds a sentence to the plan, and its entry to the twin: "A wrong code also counts while the door is open." darq-twin says:

```text
✖ BREAKS      door
│ promises, line 3, P4 (locker.md:23) breaks
│   the shortest way is SomebodyTypesRightCode · SomebodyTypesWrongCode · SomebodyTypesWrongCode · SomebodyTypesWrongCode
╰ 8 situations, 0 where a type cut the walk, no wrong answer was tried
```

Somebody opens the door with the right code, and then types three wrong ones. Now the door is locked, and it stands open.

So the plan gets the opposite sentence: "If somebody types a wrong code while the door is open, and not locked, nothing happens." Now the word is HOLDS.

The last line of the block counts what was tried. [What HOLDS means](docs/what-holds-means.md#what-the-numbers-say) explains each number.

## Why before you build

Each sentence of a plan can sound right, and the plan can still be wrong, because the mistake can be in the order in which things happen. Nobody can think through every order. A test checks only the orders that somebody thought of, and only after the code exists. Here the repair was one sentence. After the build, it is a change to code that is already written.

## What it can catch

Each part of the software is an **island**, such as the door and the screen of the locker. Each island gets one word:

| Word | What it says |
|---|---|
| BREAKS | A promise breaks in some order. You get the shortest way to it, and the line of the plan. |
| HOLE | Something can happen, and no sentence of the plan says what follows. |
| DISAGREE | Two sentences say different things about the same moment. |
| NEVER ENDS | The software's own work goes round in a circle. |
| UNSURE | Nothing wrong was found, but HOLDS would say too much. It names the reason, such as a sentence that nothing uses. |
| HOLDS | Every order was tried, and none of the five was found. |

"Not checked" never looks like HOLDS. The exit code is 0 only if every island holds, or if you asked for the schema. It is 1 if something is wrong or nobody knows, and 2 if nothing was checked, such as when the data doesn't fit the types. [How it works](docs/how-it-works.md) shows each word on the locker.

## What it asks of you, and what it can't do

- **Somebody writes the twin.** Today that is you or your coding agent: a few types in the language Blood (38 lines for the locker), and one data file for each island (16 entries for the door: its steps, its rules and its promises). [The guide](docs/new-twin.md) goes through it. For coding agents there is also [a skill](skills/darq-twin/SKILL.md). It lists the rules of your plan, asks you for the promises and for what the plan leaves open, writes the types and the data, and runs `explore`. Then a second agent compares each entry with its sentence, if yours can start one.
- **It checks the twin, and nothing else.** It doesn't read your plan, and it doesn't look at the finished software. Only you can see if the twin and the plan say the same.
- **It can't see what nobody wrote down.** [What HOLDS means](docs/what-holds-means.md) shows plans that hold although something is missing.
- **It is narrow, so that it can try every order.** A fact is yes or no, or one value of a short list. There are no numbers and no time, only order: the locker counts to three with a list. It tries up to 200,000 situations.

## Start

You need [Blood](https://github.com/anomalyco/blood#get-started), the programming language that darq-twin is written in. You don't have to know it: a twin is a list of names, one data file, and a few lines that you copy from the guide.

**With a coding agent,** get the skill. This command is for Claude Code. For another agent, write the folder of its skills in place of `~/.claude/skills`, both times:

```sh
mkdir -p ~/.claude/skills && curl -fsSL https://github.com/dark-builders/darq-twin/archive/refs/heads/main.tar.gz | tar -xz -C ~/.claude/skills --strip-components=2 darq-twin-main/skills/darq-twin
```

Then open a new session in the folder of your plan, and say: "Make a darq-twin of PLAN.md." When the plan has changed, say: "PLAN.md has changed. Bring its twin up to date." The skill asks you questions, and it writes only your answers into the plan. If your agent has no skills, give it the short text at the top of [the guide](docs/new-twin.md).

Take a strong model, because a weaker one leaves out some of the skill's steps. Before you trust a HOLDS, ask your agent which planted mistakes broke which promise. A planted mistake is a wrong sentence that somebody puts into a copy of the data on purpose, to see if a promise notices it. A promise that no mistake can break protects nobody. And read the twin next to your plan, because the skill can still be wrong.

**By hand,** begin with these two lines:

```sh
blood new flower_pot && cd flower_pot
blood pkg add github:dark-builders/darq-twin --branch main --name darq_twin --caps Fs,Stdio
```

Now the folder has the tool, and no twin yet. The lines are the first two of [the guide](docs/new-twin.md). It gives you a twin to paste, a flower pot, and its first word is BREAKS. Then you do the same with your own plan.

## Read on

- [How it works](docs/how-it-works.md): from the plan to the twin, to every order, to one word.
- [Make a twin](docs/new-twin.md): the guide, from the first line to HOLDS.
- [What HOLDS means](docs/what-holds-means.md): what it proves, and what it doesn't.
- [The examples](examples/): the parcel locker, a library book, and an agent that reviews pull requests, each with its plan.
- For people who change the tool: [the architecture](docs/architecture.md), [how it uses Blood](docs/blood.md), [the spec](twin_tests/spec.md) and [AGENTS.md](AGENTS.md).

[MIT licence](LICENSE)
