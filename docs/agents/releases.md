# Releases, the Web Store and FEATURES.md

> Moved verbatim from `AGENTS.md` on 2026-12-13 (operator order: split the instruction file). Index: [`AGENTS.md`](../../AGENTS.md).

## GitHub is the source of truth; the Web Store follows

**The GitHub repository is primary. The Chrome Web Store is a downstream
distribution channel** — it publishes a release after its own review, which takes
about a week. The repository never waits for the store and never mirrors it.

- A release is a **stable GitHub release marked Latest** as soon as its package
  is ready — at the latest on the day it is submitted to the store. Do not leave
  it as a pre-release "until the store approves", and do not mark an older
  release Latest because the store listing still shows it.
- **The store package and the GitHub release asset are the same file.** Tag the
  exact commit the package was built from and attach that ZIP and its checksum.
  If a later package has to go out under the same version, move the tag and
  replace the asset, and say so in the release notes and CHANGELOG — two
  different builds under one version number is the defect this rule prevents.
- The store listing version is evidence only for store-facing statements (for
  example, closing an issue with "now available in the Web Store"). It is never
  the input for choosing Latest or for the CHANGELOG.
- Release notes state the store status as a fact with a date ("submitted for
  review on …"), not as a reason the release is incomplete.

## Web Store review is slow, so correctness is cheap by comparison

A review can take a week. A defect that ships is a week of users having a bad
experience plus another week to fix. Before submitting: full suite green,
`npm run check` clean, `FEATURES.md` walked against the live site, and the
version bumped exactly once.

## FEATURES.md is part of every feature

`FEATURES.md` is the pre-release checklist: one paragraph per user-visible
behaviour, walked by hand against chatgpt.com before a release.

- **A new feature adds its paragraph in the same change.** A test fails when a
  CHANGELOG version is added without touching `FEATURES.md`.
- A removed feature loses its paragraph.
- Write what the user gets, plus the failure it prevents where a past defect
  makes that worth stating. Add *(fixture-only)* when the item genuinely cannot be
  checked against the live site, so the gap stays visible.

Why by hand: everything in the Capture and Batch sections reads a live DOM. When
ChatGPT renames an attribute the feature breaks and every unit test stays green,
because the tests run against fixtures.
