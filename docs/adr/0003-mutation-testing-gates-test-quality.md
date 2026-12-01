# Test quality is gated by mutation testing on the diff, not by a coverage threshold

The required check runs `cargo mutants --in-diff` on every pull request: it changes the lines the PR touched and fails when no test notices. Coverage is reported and held to a low floor that only catches a collapse, as in Hub.

The code is written by agents, and an agent optimises the number it is given. A coverage threshold is met most cheaply by tests that execute lines without asserting anything. A surviving mutant shows exactly that kind of test, so this gate is the Formbricks rule "a test is done when it goes red", run by a machine.

## Consequences

- An equivalent mutant (a change that cannot alter behaviour) would block a PR. It may be excluded in a checked-in file, with a written reason.
- A PR that only touches tests runs no mutants, so this gate does not replace a full mutation run on a schedule.
- It is slower than a coverage check and runs as its own CI job.
