# Domain docs

How agents read this repository's domain documentation before they explore or change the code.

## Before exploring, read these

- **`GLOSSARY.md`** at the repository root.
- **The ADRs that bind the work**: list `docs/adr/` and `docs/adr/standard/`, and read each ADR whose file name touches the area you are about to work in and whose frontmatter reads `status: stable`. An ADR with `status: draft` or `status: deprecated` binds nothing.

When a file or folder is absent or empty, **proceed silently**: the domain-modeling skill writes terms and decisions the moment they are resolved.

## File structure

This repository is single-context: one `GLOSSARY.md` and one ADR folder, `docs/adr/`, for the whole repository.

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── standard/                      ← standard ADR copies
│   │   └── 0001-<slug>.md
│   └── 0001-<slug>.md                 ← project ADRs
└── src/
```

Each ADR carries its own state in its `DecisionRecord` frontmatter, which `kb validate <path>` checks: `status: stable` when accepted, `draft` while it awaits the user, or `deprecated` with `isReplacedBy` the path of the ADR that replaced it. No file lists the ADRs. When a second bounded context appears, the domain-modeling skill promotes the repository to multi-context.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as `GLOSSARY.md` defines it, rather than a synonym it lists under _Avoid_.

A concept the glossary lacks is a signal: either you are inventing language the project does not use (reconsider), or there is a real gap (note it for the domain-modeling skill).

## Flag ADR conflicts

When your output contradicts an accepted ADR, say so explicitly:

> _Contradicts docs/adr/0007-event-sourced-orders.md, but worth reopening because…_

A deviation from an accepted ADR, a standard ADR included, is recorded by the domain-modeling skill as a project ADR that supersedes it: the old ADR then reads `status: deprecated`, with `isReplacedBy` the new ADR's path.
