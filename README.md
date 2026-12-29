# darq-twin

**A small twin of your product. Ask it what can go wrong, before you build.**

**Docs:** [How it is built, and why](docs/architecture.md) · [Make a twin of your product](docs/new-twin.md) · [What HOLDS means](docs/what-holds-means.md) · [The spec](twin_tests/spec.md) · [All pages](docs/README.md)

![How it works: your plan becomes a twin. A capability is something that can happen, and it changes the world, which is what is true now. After each step the promises are checked: here, blue and pink are never both there. The tool tries every possible way. The shortest way to a broken promise goes back to your plan, and when the plan is better, you test your app with it](docs/assets/twin.svg)

In the tool, the "world" of this picture is the **facts**, and the "capabilities" are the **steps**. The tool checks your plan. The test of your app is up to you.

You describe your product as a few types and one data file, both taken from your plan. Then the tool tries **every possible order of the steps**, before any app exists. It shows you the shortest way to a broken promise, or a place where the plan says nothing.

It is for people and coding agents with a plan where things can happen in any order, and where some rules must never break. A normal test checks one way, the one that you thought of.

## A first look

[The parcel locker](examples/parcel_locker/) has a door that opens with a code. [Its plan](examples/parcel_locker/locker.md) says, among other things:

> - **AC3** Three wrong codes lock the door, and it stays locked.
> - **P4** A locked door is never open.

Now somebody adds: "A wrong code also counts while the door is open." That sounds fine. The tool answers:

```text
✖ BREAKS      door
│ promises, line 3, P4 (locker.md:23) breaks
│   the shortest way is SomebodyTypesRightCode · SomebodyTypesWrongCode · SomebodyTypesWrongCode · SomebodyTypesWrongCode
╰ 8 situations, 0 where a type cut the walk, no wrong answer was tried
```

Somebody opens the door with the right code, and then types three wrong ones. Now the door is locked, and it stands open. So the plan says the opposite: "**AC5** If somebody types a wrong code while the door is open, and not locked, nothing happens." With this sentence it holds:

```text
✔ HOLDS       door
╰ 5 situations, 0 where a type cut the walk, wrong answers tried: 12 that people would hear and no promise forbids, 0 more where the walk would find something else
```

## Try it

You need Git and [Blood](https://github.com/anomalyco/blood#get-started). The second line gets the version that darq-twin runs with, 0.0.25, and your default version stays as it is.

```sh
git clone https://github.com/dark-builders/darq-twin && cd darq-twin
blood toolchain install 0.0.25 && blood pkg fetch
cd examples/parcel_locker && blood run -- explore
```

The door and the screen of the locker both hold. To see the door break, open `door.json` and find `"criterion": "AC5"`. In its entry, add this line directly before `"source"`:

```json
"next": {"wrong": {"after": "wrong"}},
```

It says that a wrong code also counts while the door is open. Run it again, and you see the break from above.

darq-twin also has a twin of its own spec. From the same folder:

```sh
cd ../../twin_tests && blood run -- explore
```

Always run a twin in its own folder, because the tool reads the data file from the folder where you are.

## What you can ask, and what you hear

| Command | What it does |
|---|---|
| `explore` | Tries every possible order of the steps, and says what it found |
| `explore --long` | Also shows each wrong answer that people would hear and no promise forbids |
| `schema` | Shows how to write the data file, and the names in your types |

A twin has one or more **islands**: parts of the product that are checked alone, such as the door and the screen. Each island gets one word:

| Word | What it says |
|---|---|
| HOLDS | Every order was tried, no promise breaks, and nothing is open |
| BREAKS | A promise breaks, and here is the shortest way to it |
| HOLE | A step can happen here, and the plan doesn't say what follows |
| DISAGREE | Two places in the plan say different things about the same moment |
| NEVER ENDS | The product's own work goes round in a circle |
| UNSURE | Nobody knows, and here is the reason |

The exit code is **0** if every island holds, or if you asked for the schema. It is **1** if something is wrong or nobody knows, and **2** if nothing was checked.

## Make a twin of your product

![What a twin is made of: each sentence of your plan becomes an entry, with its line. The types are the names, in Blood: the facts, the steps, the answers and the notes. The data is one JSON file with the rules: the flows, the promises, the notes and the cases. darq-twin explore tries every order of the steps, and says one word for each island. The shortest way to a problem leads back to your plan](docs/assets/concept.svg)

Write down what can be true (the facts), what can happen (the steps), and what must never be (the promises). Then each sentence of your plan becomes an entry in the data file, with its document and its line. Run `explore`, and repair the plan until every island holds.

[The guide](docs/new-twin.md) does this with a small product from the first line to the last, for people and for coding agents. You don't need to know Blood.

## What it doesn't do

- **It doesn't look at your app.** A way that broke the plan is a good test for the app, but you write that test yourself.
- **It doesn't read your documents.** It shows which line an entry comes from, and only you can see if the two say the same.
- **HOLDS says nothing about what the plan forgot.** [What HOLDS means](docs/what-holds-means.md) shows nine kinds of plans that can hold, although something is missing.

[MIT licence](LICENSE)
