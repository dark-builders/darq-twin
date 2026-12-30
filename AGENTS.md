# For coding agents

darq-twin is a tool written only in Blood 0.0.27. It tries every order of the steps in a twin, which is a model of planned software as types and data, and says if its promises hold. People trust its HOLDS, so **a false pass is the worst mistake here**.

**To make a twin of your own software, read [docs/new-twin.md](docs/new-twin.md).** The rest of this file is for a change to the tool.

## Read first

- Before any change: [twin_tests/spec.md](twin_tests/spec.md). It says what the tool has to do. Its promises (P1) and criteria (AC1) have numbers.
- Before you change a file in `src/`: [docs/architecture.md](docs/architecture.md). It says what each file does and must never do, and where a new reason, refusal, key or command goes.
- Before you touch a `.blood` file: run `blood guide`. For one topic, `blood guide effects` or `blood guide testing`. They fit your version of Blood. [docs/blood.md](docs/blood.md) shows how this code uses Blood, and how it is tested.
- Before you write a twin or a data file: [docs/new-twin.md](docs/new-twin.md).

## Where things are

| Place | What |
|---|---|
| `src/` | The tool |
| `tests/` | Normal tests of the code, by topic. `kit_tests.blood` has what they share. The folders are small twins, each with one thing to show. |
| `twin_tests/` | The tool's own spec, `spec.md`, and the same as a twin: the types in `twin.blood`, the rules in `plan.json` |
| `examples/` | Five twins to learn from, each with its plan. Two of the three airlocks are wrong on purpose. A new example also goes into `examples/README.md`, `workspace.blood` and `tests/examples_tests.blood` |

## Change something

1. Change the sentence in `twin_tests/spec.md`, or add one. If `explore` may say HOLDS in a new case, change the ten points there first. Never take a sentence from the code.
2. Show it in `twin_tests/plan.json`, as an entry or a single case with the number and the line of the sentence. A new step also goes into `twin.blood`.
3. Write a test for the code in `tests/`, and see it fail.
4. Change the code.

```sh
blood toolchain install 0.0.27                         # once, if your Blood is another version. Your default stays as it is
blood pkg fetch                                        # once in a fresh clone, while you are online
blood test                                             # while you work. It runs the tests of every folder
blood check && blood lint                              # at the end, both without a finding
(cd twin_tests && blood run -- explore)                # has to say HOLDS
(cd examples/library_book && blood run -- explore)     # has to say HOLDS
(cd examples/parcel_locker && blood run -- explore)    # has to say HOLDS, twice
(cd examples/airlock_with_interlock && blood run -- explore)   # has to say HOLDS
```

- **Run a twin in its own folder,** because it reads its data from the folder where you are. From the root it ends with exit code 2.
- **The output of `explore` stands in the docs.** If it changes, take each block from a new run. In the README and in `examples/`, each block also has a picture with the same text, `docs/assets/explore_*.svg`. [The pictures](docs/pictures.md) says how to make one.
- **The lines of the spec are cited.** A new line in the middle moves all lines below it, and then the sources in `plan.json` are wrong. Put a new criterion at the end.
- **GitHub runs the same commands** for each push to `main` and each pull request: `.github/workflows/check.yml`.
- **A newer Blood asks by itself** if it may download the version in `workspace.blood`. Without a terminal it stops and names the command, unless `BLOOD_TOOLCHAIN_AUTO=1` is set.
- **A new version of Blood has five places:** `workspace.blood`, `package.lock` (with `blood pkg update`), the version and its checksum in `.github/workflows/check.yml`, the lines of this file that name it, and the first lines of `docs/blood.md`.
- **Two numbers in `twin_tests/twin_tests.blood` count wrong answers.** If they change, look at each new one with `explore --long` before you write the new number.

## Rules for the code

"Not checked" must never look like HOLDS. Blood's types take care of most of that, but only the tests see a wrong word in `layout.blood`. Keep both so.

- **No verdict is a failure.** `NoProof`, `Refused`, `Stopped`, `StoppedHearing` and `Differs` stand in `fails { ... }`. Never give back an empty text, `true` or a default when nobody knows. A new reason is a new variant, and then the compiler shows every place that has to deal with it.
- **`Refused` and `NoProof` end in `commands.blood`:** the first in `run_within`, with its line and exit code 2, and the second in `walked`, as the UNSURE of its island. Don't catch one earlier only to make the compiler quiet. `Stopped`, `StoppedHearing` and `Differs` end in `walk.blood` and `wrong.blood`. Who catches one has to turn it into a doubt, or keep the limit in the counts.
- **Only `holds.blood` makes a `Holds`.** Never add a second file with the namespace `darq_twin.holds`: it could make one, too, and the compiler doesn't mind.
- **The core is pure.** Only `commands.blood` has `needs`. A rule of a twin is data, and never a function.
- **Name the smallest service** that a function uses, such as `std.sys.Stdio`, and never `std.sys.Host`.
- **Take every service from the caller,** as `run` does with `needs`. Blood refuses a fetched package that switches one on by itself, such as `std.sys.SystemFs`. `blood check` and a dependency by path don't show that. To see it, use the package in a new project with `source: .Git { url: "file:///PATH", rev: "COMMIT" }`, and run `blood pkg lock` before the twin.
- **Tests change the layer, not the code:** `std.sys.MemFs`, `std.sys.Stdio.Capture`. Only a test that reads a file of this repository takes `std.sys.SystemFs`.
- **`Option` for "nothing there"**, and an enum for states that can't be true together. But no `Option` for a text or a list in `data.blood`: there it takes any value without a check, so use a default, such as `Vec<str> = []`.

## Rules for the work

- Test what a command says and its exit code, and not how it looks: no tests for colours or columns.
- No counts of tests, lines or calls in the docs. They go stale with each change, and help no reader.
- Use plain, short English, in texts and in what the tool prints. The README stays below 150 lines.
- Never make a promise, a criterion or a test weaker so that something passes.
- Ask before you add a dependency.
- Commit, push or publish only when the owner asks for it.
