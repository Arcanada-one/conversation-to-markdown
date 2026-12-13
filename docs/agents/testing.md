# Testing discipline

> Moved verbatim from `AGENTS.md` on 2026-12-13 (operator order: split the instruction file). Index: [`AGENTS.md`](../../AGENTS.md).

## Tests must be able to fail

The recurring defect class in this repository is a green suite over broken
behaviour. Both halves have happened repeatedly:

- **The fixture cannot express the failure.** The turn-scan fixture derived its
  mounted page from `scrollTop / clientHeight`, so a scroll step could never skip
  a page — 166 tests stayed green with a defect that lost every second turn, and
  green again after the fix. Before trusting a passing test, ask whether its
  fixture can produce the failure at all.
- **The helper is tested, its use is not.** A batch feature had tests for every
  helper and none driving `runBatchExport`; five mutants deleting the whole
  feature survived. Drive the real entry point.

So: **mutate the code and confirm the test goes red.** Read the exit code from
the command itself (`npm test`, not a pipeline whose last stage always exits 0),
and restore from a backup copy rather than by re-editing. A guard that no mutant
can kill is either dead or unfalsifiable — say which, in a comment, rather than
leaving it to look verified.

Add a **positive control** whenever a test asserts an absence: prove the fixture
reaches the condition, or the assertion is vacuous.

## Stage before you test

Some gates read `git ls-files`, so an untracked new file is invisible to them.
Running the suite before `git add` is the one window in which the allowlist check
cannot see the file it exists to check — CI then fails on something that was
green locally a minute earlier.

For any change that ADDS a file: stage first, then run the suite.

## Test in the language the product fails in

The defect that cost a user a 600-turn export was invisible to every test in the
suite, because every fixture was English. `encodeURIComponent` leaves ASCII alone
and expands Cyrillic 4.99x, so a Russian conversation crossed Chrome's URL ceiling
near 300 turns while an English one of the same length saved fine past 1,500.

The users of this extension export Russian conversations. A fixture that cannot
reach the failing size is the "fixture cannot express the failure" trap wearing a
different hat — and it stayed green for the whole life of the defect.

## `var` inside a handler shadows the module scope

`var status = ...` inside the click handler hoisted over the module-level
`status` ELEMENT and made the handler throw on its own first line. Prefer a
distinct name for locals in long handlers; the elements are module-level `const`
and share the obvious nouns (`status`, `button`).
