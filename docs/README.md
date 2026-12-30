# The docs of darq-twin

New here? Start with [the README](../README.md). It says what the tool is, and shows a first break.

| Page | Read it when |
|---|---|
| [How it works](how-it-works.md) | You want to understand the tool: from a plan to the twin, to every order, to one word. |
| [Make a twin](new-twin.md) | You want a twin of your own plan. The guide goes from a plan in words to a twin that you can check. |
| [What HOLDS means](what-holds-means.md) | The tool said HOLDS, and you want to know what that proves, and what it doesn't. |

For people and coding agents who change the tool:

| Page | Read it when |
|---|---|
| [The architecture](architecture.md) | You want to know which file does what, what it must never do, and where a change goes. |
| [How darq-twin uses Blood](blood.md) | You know Blood, or you look for a project to learn from: services, failures, the package `verify`, and the tests. |
| [The spec](../twin_tests/spec.md) | You want the exact list of what the tool has to do. |
| [The pictures](pictures.md) | The output of `explore` changed, and its pictures have to be made again. |

## Twins to learn from

- [The examples](../examples/): the airlock in three versions, two of them wrong on purpose, the parcel locker, and the library book. Each one has its plan and a page that says what to look at.
- [darq-twin's own spec as a twin](../twin_tests/): the plan is [spec.md](../twin_tests/spec.md), with the promises, the criteria, and when the tool may say HOLDS.
