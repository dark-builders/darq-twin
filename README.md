# darq-twin

[![check](https://github.com/dark-builders/darq-twin/actions/workflows/check.yml/badge.svg)](https://github.com/dark-builders/darq-twin/actions/workflows/check.yml)

**A digital twin of the software you planned. darq-twin tries everything that can happen in it, in every order, and shows what goes wrong, before you build.**

The twin is a world model of your software. You or your coding agent write it from your plan, before the software exists: what can be true (the facts), what can happen (the steps), and what must never be (the promises). Each part of it points to its sentence in the plan, with the line number.

darq-twin is for people and coding agents who plan software where things can happen in any order, and where some things must never happen.

![How it works: your plan becomes a twin. A capability is something that can happen, and it changes the world, which is what is true now. After each step the promises are checked: here, blue and pink are never both there. The tool tries every possible way. The shortest way to a broken promise goes back to your plan, and when the plan is better, you test your app with it](docs/assets/twin.svg)

In the picture, a capability is a step, and the world is all facts at one moment. The tool calls that a situation.

## A first look

A plan says what the software does (its criteria, AC) and what must never be (its promises, P). This one is for [an airlock](examples/airlock_without_interlock/), with an inner door and an outer door. Both start shut. A ready door may open, but it is not open yet. It is the airlock from [Blood's page](https://blood-lang.org/#verify), written here as a plan:

> - **AC1** A shut door gets ready. (P1)
>   - If the door is shut and the other door is not open, it becomes ready.
>   - If the door is shut and the other door is open, it stays shut.
> - **AC2** A ready door is opened.
>   - If the door is ready, it becomes open.
> - **AC3** An open door is shut.
>   - If the door is open, it becomes shut.
> - **P1** The two doors are never both open.

In the twin, P1 is a few lines of data:

```json
{
  "promise": "P1",
  "when": "Always",
  "never": { "inner": "Open", "outer": "Open" },
  "source": { "doc": "airlock.md", "number": "P1", "line": 19 }
}
```

darq-twin says:

![explore says BREAKS for the airlock: P1 is broken after four steps, and now the inner and the outer door are open](docs/assets/explore_airlock_without_interlock.svg)

<details><summary>The same as text, to select and copy</summary>

```text
✖ [BREAKS] airlock: a promise can be broken

  P1 ✖ broken  airlock.md:19
  never  inner: Open
  and    outer: Open

  trace: the shortest way, 4 steps
  1  SomebodyWorksInnerDoor  inner: Shut → Ready
  2  SomebodyWorksOuterDoor  outer: Shut → Ready
  3  SomebodyWorksInnerDoor  inner: Ready → Open
  4  SomebodyWorksOuterDoor  outer: Ready → Open
  ✖  now                     inner: Open
                             outer: Open

  9 situations
```

</details>

The same four steps, as a picture:

![An airlock in space, with somebody inside. Four steps: the inner door is ready, the outer door is ready, the inner door opens, and the outer door opens too. Both are open, and the air and the person are pulled out: broken after 4 steps](docs/assets/airlock_without_interlock.svg)

Both doors are ready before either one opens. The inner door opens first. Then the outer door opens, because nobody checks the other door again. Now both doors stand open, and P1 breaks.

So the plan gets an interlock. Only AC2 changes: a ready door checks the other door again before it opens.

> - **AC2** A ready door is opened. (P1)
>   - If the door is ready and the other door is not open, it becomes open.
>   - If the door is ready and the other door is open, it stays ready.

With the same four steps, the outer door now stays ready. [The airlock with its interlock](examples/airlock_with_interlock/) tries all 8 situations, and the word is HOLDS.

The last lines of the output count what was tried. [What HOLDS means](docs/what-holds-means.md#what-the-numbers-say) explains each number.

## Why before you build

Each sentence of a plan can sound right, and the plan can still be wrong, because the mistake can be in the order in which things happen. Nobody can think through every order. A test checks only the orders that somebody thought of, and only after the code exists. Here the repair was one rule. After the build, it is a change to code that is already written.

## What it can catch

Each part of the software is an **island**, such as the airlock. Parts that share no fact are separate islands, such as the door and the screen of [the parcel locker](examples/parcel_locker/). Each island gets one word:

| Word | What it says |
|---|---|
| BREAKS | A promise breaks in some order. You get the shortest way to it, and the line of the plan. |
| HOLE | Something can happen, and no sentence of the plan says what follows. |
| DISAGREE | Two sentences say different things about the same moment. |
| NEVER ENDS | The software's own work goes round in a circle. |
| UNSURE | Nothing wrong was found, but HOLDS would say too much. It names the reason, such as a sentence that nothing uses. |
| HOLDS | Every order was tried, and none of the five was found. |

"Not checked" never looks like HOLDS. The exit code is 0 only if every island holds, or if you asked for the schema. It is 1 if something is wrong or nobody knows, and 2 if nothing was checked, such as when the data doesn't fit the types. [How it works](docs/how-it-works.md#one-word-for-each-island) shows each word on the parcel locker.

## What it asks of you, and what it can't do

- **Somebody writes the twin.** Today that is you or your coding agent: a few types in the language Blood (22 lines for the airlock), and one data file for each island (11 entries for the airlock: its 2 steps, its 8 rules and its 1 promise). [The parcel locker](examples/parcel_locker/) is a fuller example: 38 lines of types, and 16 entries for its door. [The guide](docs/new-twin.md) goes through it.
- **It checks the twin, and nothing else.** It doesn't read your plan, and it doesn't look at the finished software. Only you can see if the twin and the plan say the same.
- **It can't see what nobody wrote down.** [What HOLDS means](docs/what-holds-means.md) shows plans that hold although something is missing.
- **It is narrow, so that it can try every order.** A fact is yes or no, or one value of a short list. There are no numbers and no time, only order: the door of the parcel locker counts to three with a list. It tries up to 200,000 situations.

## Start

You need [Blood](https://github.com/anomalyco/blood#get-started), the programming language that darq-twin is written in. You don't have to know it: a twin is a list of names, one data file, and a few lines that you copy from the guide.

```sh
blood new flower_pot && cd flower_pot
blood pkg add github:dark-builders/darq-twin --branch main --name darq_twin --caps Fs,Stdio
```

Now the folder has the tool, and no twin yet. These are the two commands that start [the guide](docs/new-twin.md#1-set-up). It gives you a twin to paste, a flower pot, and its first word is BREAKS. Then you do the same with your own plan.

## Read on

- [How it works](docs/how-it-works.md): from the plan to the twin, to every order, to one word, with the parcel locker.
- [Make a twin](docs/new-twin.md): the guide, from the first line to HOLDS.
- [What HOLDS means](docs/what-holds-means.md): what it proves, and what it doesn't.
- [The examples](examples/): an airlock in three versions, the parcel locker and a library book, each with its plan.
- For people who change the tool: [the architecture](docs/architecture.md), [how it uses Blood](docs/blood.md), [the spec](twin_tests/spec.md) and [AGENTS.md](AGENTS.md).

[MIT licence](LICENSE)
