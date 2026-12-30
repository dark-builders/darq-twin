# How darq-twin uses Blood

This page is for people who know Blood, or who look for a small project to learn from. darq-twin is written only in Blood 0.0.27: nine files in `src/`, with 1,975 lines. Here are six things that the tool takes from the language, each with its code and with what the compiler refuses there, and then how it is tested. Every refusal on this page was tried in a copy of the code, with this version. How the files work together stands in [The architecture of darq-twin](architecture.md).

## 1. Services are a border

Seven functions have `needs`, and all of them are in `src/commands.blood`. Only one of them reads a file, `text_in`, and only two write, `say` and `refuse`. The other eight files have no `needs`, so no function there can read a file or write a line. One in `walk.blood` that tries it gets this:

```text
[check] rejected service_wiring: this call needs `std.sys.Fs`, which the enclosing definition does not hold — write `needs { std.sys.Fs }` on it, or provide it at the root
```

The same border runs inside `commands.blood`. `shapes`, which `schema` uses, has no `std.sys.Fs`, so `schema` can't read a data file, as AC1 asks.

The tool switches no service on. `run` takes its two services from its caller, the `main` of a twin:

```blood
pub fn run(islands: Vec<Island>, args: Vec<str>) -> u8 needs { std.sys.Fs, std.sys.Stdio } { run_within(islands, args, LIMIT) }
```

It has to do so. With `provide { std.sys.SystemFs } { ... }` around the body of `run`, `blood check` in the package still passes. A twin that fetches the package from Git gets this:

```text
[access] rejected service_wiring: a fetched package uses the service its caller installed: only the project itself may wire `std.sys.SystemFs` (darq_twin:darq_twin.run)
```

So a test changes the layer, and not the code. `examples/parcel_locker/parcel_locker_tests.blood::explored` runs the whole tool inside `provide { std.sys.MemFs, std.sys.Stdio.Capture } { ... }`: its files are in memory, and its output is caught.

## 2. Failures, and a `catch` that names each one

"Nothing was checked" and "nobody knows" are failures, and never values. Every reason to check nothing ends in one `catch`, in `src/commands.blood::run_within`:

```blood
    try {
        ...
        code = highest(answers)
        say(answers)?
        code
    } catch {
        ...
        std.sys.IoError { kind: .BrokenPipe, .. } => code,
        Refused.NoCommand => refuse(["say what to do", USAGE]),
        Refused.NoSuchCommand { word } => refuse(["there is no command \"$word\"", USAGE]),
        Refused.NoIsland => refuse(["this twin has no island, so there is nothing to check"]),
        Refused.Unfit { islands: unfit } => refuse(misfits_of(unfit)),
        std.sys.IoError { kind, .. } => refuse(["can't write the result: ${kind.message()}"]),
    }
```

`code` starts at 2, and only a whole answer changes it. `refuse` writes its lines to stderr and gives back 2. With one more variant in `Refused`, and no other change, Blood says:

```text
[check] rejected non_exhaustive_match: this `catch` does not cover every case of `darq_twin.Refused` — handle the remaining cases, or add `_ => ?` to pass them on (darq_twin.run_within)
```

So a new reason to refuse doesn't compile until it has its line and its exit code. A call that handles no failure doesn't compile either: `m.search(limit).len()` in a function without `fails` is an `unhandled_failure`.

| Failure | It says | It ends in | As |
|---|---|---|---|
| `Refused` | Nothing was checked | `run_within` | Its lines on stderr, and exit code 2 |
| `NoProof` | Nobody knows if this island holds | `src/commands.blood::walked` | The UNSURE of its island |
| `Stopped` | A search came to its limit | `src/walk.blood::Machine.walk`, `Machine.doubted_criteria`, `src/wrong.blood::Machine.try_wrong_answers` | The limit in the counts, or a doubt |
| `StoppedHearing` | The search side by side came to its limit | `Machine.try_wrong_answers` | A doubt |
| `Differs` | A proof gave another result when it was played again | `src/walk.blood::Machine.explore`, `Machine.doubted_criteria`, `Machine.try_wrong_answers` | A doubt |

The compiler accepts a default that somebody writes on purpose: `??` behind a call, or a last arm `_ =>` in a `catch`. Never to write one for "nobody knows" is a rule for the people who change the code. It stands in [AGENTS.md](../AGENTS.md).

## 3. The package `verify`, used twice

`verify` is the only dependency, and only `src/search.blood` names it. The file has two models. In the first one a state is a situation, and an action is a step:

```blood
impl verify.Model<Now, u64> for EveryWay {
    fn init(w: Self, mut out: Vec<Now>) { out.push(Now { values: w.m.start() }) }
    /// Where a promise breaks, no step is tried.
    fn actions(w: Self, s: Now, mut out: Vec<u64>) {
        if !w.m.broken(s.values).is_empty() { return }
        for step in w.m.steps() { out.push(step) }
    }
    /// Behind a hole, behind something that disagrees and behind the last value of a type there is no next situation.
    fn step(w: Self, s: Now, step: u64) -> Option<Now> {
        match w.m.place(s.values, step) { .Goes { after, .. } => .Some(Now { values: after.clone() }), _ => .None }
    }
}
```

`init` gives one start: each fact and each note with the value that the twin gives it. `actions` gives every step that has no single case, and none where a line of a promise breaks. `step` asks `src/machine.blood::Machine.place`, which puts all entries that fit together. `EveryWay` has no `check`. The search only collects the situations, and `src/walk.blood::Machine.walk` looks at each of them itself, because it wants every finding and its counts, and not only the first one. This is the call, in `Machine.search`. A search that isn't whole is a failure:

```blood
    let found = verify.spec<EveryWay, Now, u64>(EveryWay { m: m.clone() }).try_explore(.{ name: "island", max_states: .Some(limit) })
    let whole = found.verdict is .Proved
    let reached = Reached { space: move found.space }
    if !whole { fail Stopped { until: reached } }
    reached
```

In the second model a state is the facts of the right product and of one with a wrong answer, or `Heard`:

```blood
impl verify.Model<Both, u64> for SideBySide {
    fn init(w: Self, mut out: Vec<Both>) { out.push(w.right.both_start()) }
    fn actions(w: Self, s: Both, mut out: Vec<u64>) { for step in w.right.steps() { out.push(step) } }
    fn step(w: Self, s: Both, step: u64) -> Option<Both> { w.right.both(w.wrong, s, step) }
    /// The search ends at the first difference, and no other one is nearer.
    fn check(w: Self, s: Both, mut broken: Vec<verify.FailureId>) { if s == .Heard { broken.push(verify.FailureId.invariant("people hear it", .Custom("heard"))) } }
}
```

Both products start with the same facts and do the same steps. `step` is `src/wrong.blood::Machine.both`: a step that can't happen in the right product leads nowhere, a wrong product that can't do the step stays silent, and two different responses lead to `Heard`. `check` says that `Heard` breaks the only rule of this model. Then `verify` stops and gives the way to that state. So the shortest way to hear a wrong answer is the finding of the checker. `Machine.search_both` only reads the verdict: `.Proved` says that nobody hears it, `.Violated` has the way, and every other one fails with `StoppedHearing`.

**From `verify`:** the trait, the walk over every state that a model reaches, the nearest first and each state once, its limit `max_states`, the shortest way to each state, and the stop at the first state that breaks a `check`. **From darq-twin:** what a situation and a step are, what is wrong in a situation, the single cases, the search for work that never ends (`src/walk.blood::Machine.circle`, over the situations that the first model reached), each way played again, the walks without a criterion and with a wrong answer, and the rule that every verdict but `.Proved` and `.Violated` is a failure.

## 4. The bounds of `island` are rules of the spec

A twin names each island with one call:

```blood
pub fn island<F: std.Json + std.JsonSchema, N: std.Json + std.JsonSchema, S: Copy + std.Variants + std.Json + std.JsonSchema, R: std.JsonSchema>(facts: F, notes: N, file: str) -> Island {
```

It takes types and no function, because every rule stands in the data. AC18 says that the steps are an enum without fields, and the bound `std.Variants` carries this rule: its derive takes only such an enum. With one field in a step of the parcel locker, `SomebodyTypesWrongCode { late: bool = false }`, Blood says:

```text
[expand] rejected derive_attr: SomebodyTypesWrongCode: Variants expects a fieldless enum; variant `SomebodyTypesWrongCode` has payload fields (Variants_for_DoorStep) (in examples/parcel_locker/parcel_locker.blood:17:1)
```

Without the derive, the bound refuses the call of `island`: ``no impl of `std.Variants` for `parcel_locker.DoorStep` ``. Both come before any data is read.

The bound is not the whole check. The body of `island` uses only the schema of `S`, so an `impl std.Variants` that somebody writes by hand compiles. Then `src/shape.blood::steps_of` refuses the island when the twin runs, with exit code 2: `the steps have to be an enum that keeps the shape of its JSON, so no step in the data was checked`.

The other rules of AC18 have no bound. A fact of the type `u64` compiles, and `src/shape.blood::Shape.of` refuses it in the same way.

## 5. Small enums for states that can't be true together

One step in one situation does one of four things, in `src/machine.blood`:

```blood
pub enum Place {
    /// No entry fits.
    Hole,
    Disagree(Vec<Clash>),
    /// An entry asks for the value after the last one of its type, and nothing disagrees. The step isn't possible here.
    Cut,
    /// The form of the response, the values of its parts, and the situation after the step.
    Goes { form: u64, parts: Vec<u64>, after: Vec<u64> },
}
```

Only `Goes` has a situation after the step, so no code can read one behind a hole. With a fifth variant, `Machine.walk`, `Machine.try_cases` and `Machine.other_case` don't compile until each has an arm for it.

Two more of this kind are `src/machine.blood::InFile`, with `Unread(str)` and `Places(Vec<str>)`, and `src/data.blood::When`, with `Always` and `InTheEnd`. Nobody can read a data file, or some of its places don't fit: never both. `When` is a type of the format, so `std.JsonSchema` lists its two words, and `check_keys` refuses every other one: `"when" can't be "Sometimes"`.

An `Option` is for "nothing there". The `status` of an entry is an `Option<std.json.Value>`, because the key can be missing. But `data.blood` has no `Option` for a text or a list. The schema of an `Option<str>` is `{"type":["string","null"]}`, and `src/data.blood::kind` reads only a `type` that is one text. So a key of this type takes any value: a key `mood: Option<str>`, added for a try, took `5`. With `str = ""` the same value is refused. So `answers` in `StepLine` is `Vec<str> = []`.

## 6. What it costs

- **Copies.** Blood has no hidden reference counts, and a view can't leave its loop or its function. So the code copies what goes on: `.clone()` stands 102 times in `src/`, and 47 times in `machine.blood`. `Machine.without` and `Machine.with` copy the whole machine for each criterion and each wrong answer, and `src/search.blood::Reached.at` copies each situation that the walk looks at. These lists are small: a situation is one number for each fact and each note.
- **Names are checked late.** Rules are data, so a wrong name of a fact is found when the twin runs, and not by `blood check`.
- **The seal of HOLDS is half compiler and half tests.** Blood refuses a `Holds { ... }` outside `darq_twin.holds`: `privacy_violation: priv struct literal is sealed to its own package and namespace`. But a second file with that namespace compiles, and it can build one. And the seal protects the value, not the printed word: with `Word.Holds` in a wrong row of `layout.blood`, `blood check` and `blood lint` find nothing, and only the tests notice it: dozens of them fail.
- **Files are no modules.** Eight files share one namespace, and nothing declares who may use whom. Five of them use each other, as [the picture](architecture.md#who-uses-whom) shows. Only a `priv fn` on a type, such as `Machine.walk`, is for its file alone: `wrong.blood` can't call it.
- **One limit.** Each walk and each search has 200,000 situations, `src/commands.blood::LIMIT`. Above that the answer is UNSURE, also for a plan that is right. Only what the walk of the data found before its limit stays.
- **One walk after the other.** The tool walks the island once for each criterion and once for each wrong answer, and it starts no task. A big island feels that first.

## Testing

The worst mistake of darq-twin is a false HOLDS. This section shows how its tests look for one. `blood test` runs the tests of every folder: most of them are in `tests/`, and the others in the five small twins there, in `twin_tests/` and in `examples/`.

### Tests change the layer, and most of them call `run`

The tool takes its two services, `std.sys.Fs` and `std.sys.Stdio`, from its caller. So a test gives it files in memory and an output that the test can read. One helper in `tests/kit_tests.blood` does that for most of the tests in `tests/`:

```blood
priv fn ran(islands: Vec<Sample>, files: Vec<(str, str)>, args: Vec<str>, limit: Option<u64>) -> Run ... {
    provide { std.sys.MemFs, std.sys.Stdio.Capture } {
        for (name, text) in files { std.sys.write_text(name, text)? }
        let code = seam_run(islands, args, limit)
        ...
        assert mismatch(code, words, out, err) == ""
        for t in told { ... }
        for (name, text) in files { assert std.sys.Fs.read_text(name)? == text }
        Run { code, out, err, told }
    }
}
```

Each run checks more than the test asks for. `mismatch`: the exit code and the words agree. 0 needs HOLDS for every island, 1 needs another word, and 2 needs a reason on stderr and no word. The words come from `seam_read`, the reader of the kit. It gives back nothing if the result has a line that it doesn't know, and then `mismatch` fails for the exit codes 0 and 1. So no line of a result stays unread. The loop over `told` asks that each name that the test reads stands in the text, and that the last line says what happened to the wrong answers. The last `for` asks that each file that the test wrote has the same text as before.

For an output that fails, the tests have four layers of their own: `FullOutput` in the kit, and `DeniedFile`, `FullErrors` and `GoneReader` in `tests/commands_tests.blood`. `FullOutput` wraps the captured output and changes only the writes to stdout. So `tests/commands_tests.blood::a verdict that can't be written counts as nothing checked, and the reason is on stderr` can still read stderr. Some tests take `std.sys.SystemFs`, and only to read a file of the repository. Where the tool runs, it gets this text in memory, so in no test does the tool read a real file.

`seam_run` calls `run`, the function that the `main` of each twin calls. A test with a lower limit calls `run_within`, the private function behind it. Most tests run a command through one of the two, and read its text and its exit code. The gain: code in the core can move or get a new name, and no test changes. In 15 of the 20 topic files in `tests/`, no function and no type of the tool is named. There are two costs. `seam_read` has to know the words of the result, so it changes when a sentence of the tool changes. And a failing test shows a wrong word, and not the function that made it. Some tests ask the core directly, where a command can't show the thing: what one step does in one situation, in `tests/machine_tests.blood`, or a proof that a second machine plays again with another result.

### A test name is a sentence that says what is right

- `tests/commands_tests.blood::a hole only in the second island is no pass, and the first one keeps its own word`
- `tests/walk_tests.blood::a limit of exactly all situations stops nothing, and one less does`
- `tests/promises_tests.blood::two lines that break in the same situation are both shown`

If such a test fails, its name is the sentence that isn't true any more. `tests/` has 20 files, one for each topic, and `kit_tests.blood` for what they share. Five follow a file of `src/`, such as `data_tests.blood`. The others follow a thing that the tool does, such as `circle_tests.blood` for work that never ends. The first line of each file says its topic, so `grep -m1 '^///' tests/*_tests.blood` shows where a new test goes.

### Nine of the ten points of HOLDS have a test

The spec has ten points, and `explore` may say HOLDS only if all of them are true. Start reading in `tests/points_tests.blood`. Its first test shows that the bell of the kit holds. Each of the other nine takes one point and makes it wrong in a copy of the bell, 32 times in all. This is one of them, from the test of point 9:

```blood
    let line = bell()
    line.promises.push(never("P4", CANT_BREAK, 33))
    assert not_word("a line", line, "UNSURE", [.NeverBreaks])? == ""
```

`not_word` asks for exit code 1, for the word, and with UNSURE for exactly these reasons. A test that asks only for UNSURE also passes with a wrong reason. Point 8, "No saved path is wrong", has no test, because the tool saves no path today.

### Plant a mistake, and see if a test fails

1. Change one line in `src/`.
2. Run `blood test`, and read which tests fail.
3. Put the line back, and run `blood test` again. All tests have to pass again.

One example. In `src/walk.blood::Machine.walk`, the list of the entries that nothing used yet starts with all of them: `unused: [e for e in 0..m.rules.len()]`. With `1..` in place of `0..`, the first entry of the file is never in that list. Then all tests but one still pass. The one that fails is `tests/first_place_tests.blood::the first entry of the file that nothing uses is a reason`, and it prints `"HOLDS" != "UNSURE"`. That is a false pass, and exactly one test finds it. The test of point 6 doesn't, because its unused entry is never the first one. A test that never fails proves nothing, and this method shows that a test can fail. But it only finds the mistakes that somebody thinks of.

### Two tests with kettles made by chance

```blood
verify.property(seed: seed, trials: 50) { mut t =>
    let m = try { a_machine(file_of(any_kettle(mut t)), .Logged)? } catch { Unfit { .. } => return false }
    let turned = m.clone()
    turned.walked.reverse()
    turned.own.reverse()
    in_short(m) == in_short(turned)
}
```

This is the body of `tests/order_tests.blood::the order in which the walk tries the steps changes no word and no number`. The test takes `(seed: u64)`, so Blood runs it with 8 seeds. It makes 400 kettles, 50 for each seed, and walks each one in two orders. It finds an exit code, a word or a number of the last line that depends on the order. With a planted mistake in the search for a circle, where each place tries only its first step, it failed at trial 6 of seed 0, and it printed the draws and a token to play them again. It can't find a mistake that is the same in both orders, and it doesn't compare the lines between the first and the last one. It also sees little of the wrong answers: only the 2 kettles that hold come that far. And a walk without a criterion builds its lists of steps again, so its order is never turned. With another planted mistake, where the walk looks at no step behind one that a type cuts, many other tests failed and this one passed. Its kettles also have an entry for every place, so none has a hole or entries that disagree: 224 never end, 116 are unsure, 58 break and 2 hold. A kettle that the tool refuses makes the test fail, so it can't pass with nothing checked.

The older one is `tests/walk_tests.blood::a second, simple walk finds the same situations at the same distance`. From each seed it makes a kettle with 18 places, where each step leads to a place by chance, or nothing happens. A second walk of 15 lines in the test itself goes through the same kettle, and the tool has to find the same situations, each one at the same distance. So the test finds a search that misses a situation, and a way that isn't the shortest. It sees nothing behind the search: no promise, no wrong answer and no word. `--seeds 100` behind `blood test` runs both tests with 100 seeds.

### Twins as tests

Five folders in `tests/` are small twins, each a package with its types, its data and a `main`, as a user writes it. Each shows one thing: `right_bell` HOLDS, `beeping_kettle` BREAKS, `two_islands` HOLE for its kettle and DISAGREE for its lamp, `restless_kettle` NEVER ENDS, and `forgotten_kettle` UNSURE. So each of the six words has a twin that a reader can run. A test there reads the real data file and calls `darq_twin.run(islands(), ["explore"])`, with the same `islands()` as `main`. It doesn't call `main` itself.

The tool's own spec is a twin too: `twin_tests/plan.json` is `twin_tests/spec.md` as data, and it holds. Its tests plant mistakes in a copy in memory. `twin_tests/twin_tests.blood::if explore said HOLDS in place of any other word, P1 would break` changes one answer of the plan to HOLDS at a time, for 8 entries and 13 cases, and each time P1, "No false pass", has to break. `twin_tests/twin_tests.blood::each source of the data names a line of the spec with its number, and each number of the spec has its part in the data` reads all 111 sources. The tool never opens the spec, so only this test sees a source with a wrong line. It also plants five mistakes and asks that its own check names each one. And two numbers count the wrong answers that break no promise: `NO_PROMISE_FORBIDS: u64 = 190` and `SOMETHING_ELSE: u64 = 16`. A test asks for exactly these. If one of them changes, a person looks at each new wrong answer with `explore --long`, and only then writes the new number.

### What the tests can't see

They can't see a sentence of the spec that somebody read in a wrong way: the code and its test come from the same reading, so both are wrong together, and every test passes. They can't see a reason for UNSURE that nobody added, because no compiler and no test asks for a doubt that isn't there. And they don't run `main` or read a real data file through the tool: only `blood run -- explore` in the folder of a twin does both.

### The commands

```sh
blood test                                 # all tests
blood test tests/points_tests.blood        # one file
blood test -k "point 6"                    # the tests with this text in their name
blood test --skip-tag slow                 # all but one: it walks 200,000 situations and takes most of the time
```
