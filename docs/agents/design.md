# Design and failure principles

> Moved verbatim from `AGENTS.md` on 2026-12-13 (operator order: split the instruction file). Index: [`AGENTS.md`](../../AGENTS.md).

## Measure before designing

Several plausible designs in this repository were wrong, and only measurement
showed it:

- "Remember the last exported turn and scroll straight to it" — a turn id does
  survive a reload, but walking up to it failed after 200 steps and 146 seconds.
- "The archive uses about 3x the payload" — read off the code; measured at
  **40.9x**, and the cost was in the base64 encoder, not the archive.
- Thresholds: separate the two populations by measuring both, then put the
  threshold in the empty space between them. Do not tune a constant until output
  looks right.

State the measured numbers in the commit message and in a comment where the
constant lives.

## Failure directions are not symmetric

A **wrong skip** loses a conversation permanently and re-running cannot repair
it. A **needless export** costs bandwidth. Every uncertain answer therefore
resolves towards exporting: unreadable metadata, a missing index, an absent
permission.

Likewise, never report success you cannot support. Reaching the bottom of a
document is not proof of having read it; a filename match is not proof a file
exists; download-history rows survive the file being deleted.

And a **false warning is a real cost too** — a "partial export" notice on a
complete file tells the user their good data is untrustworthy. Both directions
need a test.

## Silent failure is the enemy

- `chrome.downloads.download` reports **acceptance, not completion**.
- `chrome.storage` quota failures arrive through `runtime.lastError`; an
  unchecked write is indistinguishable from success.
- Without the `storage` permission `chrome.storage` is **undefined** — absence,
  not a throwing call. Guard every access.
- An out-of-memory kill takes the popup's document with it: no `catch` runs, no
  status is written. Bound memory rather than relying on error handling.
- A partial export is never banked as done, or the one action that could repair
  it — re-running — is the action that gets skipped.

## Privacy is a promise, and promises get out of date

`PRIVACY.md` and `README.md` make factual claims about behaviour. When behaviour
changes, **retract the claim in the same commit**. The document said the
extension "deliberately stores no state of its own" while a change was adding
the `storage` permission, and README claimed Chrome preserves the old file on
re-export while the code passes `conflictAction: 'overwrite'`.

The permission set is locked by an exact-set test. Adding a permission means
editing that lock deliberately and explaining the cost in the comment — a
permission nobody reviewed is an over-broad-permission finding in Web Store
review.
