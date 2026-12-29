# The docs of darq-twin

New here? Start with [the README](../README.md). It shows what the tool is, and a first run.

The main page is [How darq-twin is built, and why](architecture.md). It follows one run from the data to the exit code, and it explains the ideas that everything stands on.

| Page | Read it when |
|---|---|
| [How darq-twin is built, and why](architecture.md) | You want to understand the tool, to change it, or to know why you can trust it. |
| [Make a twin of your product](new-twin.md) | You want a twin of your own plan. The guide goes from a plan in words to a twin that you can check. |
| [What HOLDS means](what-holds-means.md) | The tool said HOLDS, and you want to know what that proves, and what it doesn't. |

## Twins to learn from

- [The parcel locker](../examples/parcel_locker/) and [the library book](../examples/library_book/): two small examples, each with its plan.
- [darq-twin's own spec as a twin](../twin_tests/): the plan is [spec.md](../twin_tests/spec.md), with the promises, the criteria, and when the tool may say HOLDS. The types are in `twin.blood`, and the rules in `plan.json`.
