# Agent instructions for this repository

Router for the rules of the Conversation to Markdown extension; each topic file below keeps its rules verbatim, with the reason each exists. This file is a router: the rules are in the files it links.

`AGENTS.md` is the single instruction file for every agent runtime working in
this repository. Do not add a runtime-specific copy of these rules.

Read this before changing anything here. These are not style preferences — each
one exists because ignoring it shipped a defect or would have.

Use the `Arcanada` account for commits, pushes, and repository administration.
Do not use a personal account to approve changes authored by the agent.

Galaxy canon: [Arcanada galaxy canon](https://github.com/Arcanada-one/collective-mailbox/blob/main/docs/knowledge-collective/galaxy/CANON.md) — rules for every Arcanada repository; read it before work. The canon is in a private repository; outside contributors follow this file and CONTRIBUTING.md.

## Versioning: one bump per release, never per change

**The published version is what users see. A gap in it is a bug they can read.**

- Bump the version **once**, when the release is actually prepared — not as work
  lands. In this repository's history seven bumps happened inside one unreleased
  branch, taking `1.1.8` (the published version) to `1.8.0`. Users would have seen
  six minor versions appear with no releases behind them. The branch shipped as
  `1.2.0`.
- Before bumping, check the highest version already **uploaded** to the Chrome Web
  Store (listing and pending dashboard submissions). The store rejects a package
  whose version is not greater than the previous upload — that is the only thing
  the store decides about versioning.
- `manifest.json`, `package.json` and the top `CHANGELOG.md` entry move together.
  Tests enforce the coupling; that is a backstop, not permission to bump freely.

## Practical notes

- No shipped runtime dependencies. Bun bundles the modules, Biome checks the
  source, and tests are `node:test` with hand-rolled DOM/chrome shims.
- `mise run setup` installs the pinned development tools and activates the
  pre-commit test hook. `npm test` runs everything; `npm run check` verifies the
  bundles, source checks, and shipped script syntax.
- `content.js` runs inside the ChatGPT page. It must not persist anything —
  `chrome.storage` is banned there by test, on purpose.
- Never commit a real conversation URL: a repository test scans for
  `chatgpt.com/c/<id>` and treats it as a privacy leak. Split the literal if a
  fixture needs to look like one.

## Post-merge cleanup
After a merge to `main` and its deploy, delete the merged branch, local worktrees and clones, build outputs, and unused CI artifacts.
Never delete unmerged work; finish it into `main`.
See [the laboratory mandate](https://github.com/Arcanada-one/arcanada-workspace/blob/main/documentation/mandates/post-merge-cleanup-mandate.md).

## Topics

| Topic | File |
|---|---|
| Releases, the Web Store and FEATURES.md | [docs/agents/releases.md](docs/agents/releases.md) |
| Testing discipline | [docs/agents/testing.md](docs/agents/testing.md) |
| Design and failure principles | [docs/agents/design.md](docs/agents/design.md) |
