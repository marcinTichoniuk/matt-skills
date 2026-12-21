---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, or mentions "red-green-refactor".
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: the anti-patterns and the rules of the loop.

Call the Skill tool with "writing-test" before the first test of the session, and follow it.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## Anti-patterns

- **Horizontal slicing**: writing all tests first, then all implementation, or all implementation first, then all tests. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One behaviour, one test, one minimal implementation per cycle. The loop is done when each behaviour of the `writing-test` plan is green.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `code-review` skill), not the red → green implementation cycle.
