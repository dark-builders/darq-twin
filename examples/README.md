# The examples

Each folder is a complete twin: a plan, its types, its data, a test, and a page that says what to look at. Start with the airlocks: one rule makes the difference between the first two.

| Example | What it shows | `explore` says |
|---|---|---|
| [The airlock without its interlock](airlock_without_interlock/) | Each sentence sounds right, and still a promise breaks in one order | ✖ BREAKS |
| [The airlock with its interlock](airlock_with_interlock/) | The same plan, repaired | ✓ HOLDS |
| [The airlock with a hole in its plan](airlock_with_a_hole/) | The repaired plan, with one sentence missing | ○ HOLE |
| [The parcel locker](parcel_locker/) | Two islands, answers that people hear, and a count with a short list | ✓ HOLDS, twice |
| [The library book](library_book/) | The software does a step by itself, and a promise is about the end | ✓ HOLDS |

## One airlock, three plans

![The fourth step in three plans. Before it, the inner door is open and the outer door is ready. Without the interlock the outer door opens, and the air and the person are pulled out: the promise is broken. With the interlock the outer door is blocked from opening, so it stays ready: the promise is kept. With a hole in the plan nobody says what the outer door does](../docs/assets/airlocks.svg)

Before the fourth step, the inner door is open and the outer door is ready. The interlock blocks the outer door from opening, so it stays ready.

The three airlocks have the same types, so compare their plans and their data. Two of them are wrong on purpose, so that you can see what the tool says then.

## Run one

Run each example in its own folder, because the tool reads the data from there:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/airlock_without_interlock
blood run -- explore
```

It says BREAKS, and shows the four steps. The exit code is 1, because this plan is wrong on purpose.

To make a twin of your own plan, read [the guide](../docs/new-twin.md).
