# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root.
- **`docs/adr/`**: read ADRs that touch the area you're about to work in.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## Where changes go

This repo is the canonical home of the domain glossary, the API contract and the cross-repo decisions. `journal-api` and `journal-web` consume it as a `spec/` submodule.

- **Glossary terms**: `GLOSSARY.md` here is the only glossary. The services don't keep their own.
- **Cross-repo decisions** (the contract, auth, versioning, anything both services must follow): record them as ADRs in `docs/adr/` here.
- **Decisions that only affect one service** (persistence, UI, build, runtime): record them as ADRs in that service's `docs/adr/` (`journal-api` or `journal-web`), not here.

## File structure

```
/
├── GLOSSARY.md            ← canonical glossary
├── openapi.yaml           ← API contract
└── docs/adr/              ← cross-repo decisions
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_