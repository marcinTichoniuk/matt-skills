---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, or mentions "red-green-refactor".
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: the anti-patterns and the rules of the loop.

Call the Skill tool with "writing-test" before the first test of the session, and follow it. It owns the plan and each test inside the loop.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## Anti-patterns

- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write one failing test, then only enough code to pass it.
- **One slice at a time.** Each cycle takes the next behaviour from the `writing-test` plan: one test at its seam, one minimal implementation. When a cycle shows a new behaviour, add it to the plan. The loop is done when each behaviour of the plan is green.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `code-review` skill), not the red → green implementation cycle.
