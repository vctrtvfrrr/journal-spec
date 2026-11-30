# AGENTS.md

## Agent skills

### Issue tracker

Issues live in Gitea (`vctrtvfrrr/journal-spec` on `git.codelab.tec.br`), accessed via the REST API with `curl`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: canonical `GLOSSARY.md` and cross-repo ADRs in `docs/adr/`; service-only ADRs live in each service repo. See `docs/agents/domain.md`.
