# kings-swift

Swift and iOS. The rules live in two guides found by named path — `SWIFT_STYLE_GUIDE` and `SWIFT_UNIT_TESTS` — in the named-path order: the machine's override is the standard, the project's conventions complement it, the default fills what's left.

Source: [`plugins/kings-swift`](https://github.com/Kings-Platform/KingsAI/tree/main/plugins/kings-swift).

#### Index

- [Components](#components)
- [Flow](#flow)

## Components

| Component | Type | What it does |
|---|---|---|
| `unit-tests` | ![Skill](https://img.shields.io/badge/skill-blue) | The order of a unit test task: context, approved scenario map, writing handed to the agent, double check, when to run |
| `unit-tests-write` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Writes the doubles and the suite of one unit from the approved map — never touches production code, never runs |
| `unit-tests-run` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Runs an assembled test command and reports per test — only when the user asked for a run |
| `swift-code-style` | ![Skill](https://img.shields.io/badge/skill-blue) | Applies the code style and screen structure while writing Swift |

## Flow

> [!NOTE]
> A unit test task.

```mermaid
flowchart TD
    A[Unit under test] --> B[unit-tests skill: read the standard, the reference suite, the production code]
    B --> C[Scenario map]
    C -->|user approves| D[unit-tests-write agent]
    D --> E[Mocks, spies, stubs, suite]
    E --> F[Double check in the session]
    F --> P[pre-review cycle, when the project has one: kings-core]
    P -->|user asks to run| G[unit-tests-run agent]
    G --> H[Per-test result]
```

The style review step is `kings-core`'s (`pre-review` → `style-review`): install it next to this plugin. It runs before any test run, since fixing its findings after a run means running twice; reviewing a whole diff is its job, while `swift-code-style` is for writing.

Why three pieces: the writer copies a reviewed reference suite and never decides a scenario; the runner never fixes a failure. The AI can't make a test pass by changing the test.
