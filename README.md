# AI Code Review Casebook

Cases where an AI coding agent produced a change that looked correct, passed review at a glance or even went green in CI, and was still wrong.

I use coding agents (mainly Claude Code) every day and review every diff before it merges. These agents are very good at producing code that *looks* right. This repo collects the failure patterns I see most, what gave each one away, and what the correct fix was.

## How to read a case

Each case has the same shape:

1. **The ask:** what the agent was asked to do
2. **The agent's change:** the diff it produced
3. **Why it's wrong:** what the diff actually does, and the risk
4. **How I caught it:** the signal that gave it away
5. **The correct fix**
6. **Review checklist:** what to look for next time

The code is simplified and rewritten from real reviews. No employer or client code is included, and names and domains are changed.

## Cases

| # | Case | Pattern |
| --- | --- | --- |
| 1 | [The flaky test "fix"](cases/01-flaky-test-fix.md) | Making the test pass instead of fixing the bug |
| 2 | [The API from the wrong version](cases/02-wrong-library-version.md) | Idiomatic code for a library version the project doesn't use |
| 3 | [The swallowed failure](cases/03-swallowed-failure.md) | Hiding an error behind a broad `except` and a default value |

## Patterns I check for in every AI-written diff

- **Did the change touch the code that was actually broken?** If a bug fix only edits tests, config or retries, be suspicious.
- **Were assertions, timeouts or thresholds loosened?** A weaker test is not a fix.
- **Does every library call match the installed version?** Check the lockfile, not the agent's memory.
- **Are errors handled or just hidden?** Broad `except`/`catch` blocks that return a default are a red flag.
- **Would this change be caught if it were wrong?** If no test fails when the behaviour breaks, the change isn't verified.
