# Additive evolution and minimum contract version

Published Clients (Android, TUI, PWA) keep running old versions for an indefinite time, so the API must serve the contract of every Client that is still supported. We decided that the contract evolves only in an additive way, that removing something requires a deprecation followed by a major, and that the major defines the minimum accepted version: with the contract at `X.y.z`, the API accepts Clients from `X.0.0` up.

## Considered options

- **Break with a major bump and the API serving several majors at the same time** (e.g. `/v1` and `/v2`): rejected, because keeping two surfaces is too expensive for a single-owner Journal.
- **Additive only, forever, with no minimum version**: rejected, because nothing could ever be removed.
- **Minimum version configured separately in the API**: rejected, because deriving it from the major gives the same result without a second source of truth.

## Consequences

- Every response carries `Contract-Version` with the version that the API implements. A Client sends the version of the contract that generated it.
- The API checks the request version before authentication, 404, 405, and 415. This order tells an old Client with a revoked token to update before it logs in.
- Three types of request can omit `Contract-Version`.
  - Browsers send CORS preflights (`OPTIONS` with `Origin` and `Access-Control-Request-Method`) without custom headers.
  - `GET /health` serves probes.
  - `GET /calendar/connection/callback` handles browser navigation back from Google. A single-use `state` and a transient cookie protect the callback.
- A Client below the minimum, or with the header missing or malformed, receives 400 with the `ContractVersionProblem` problem: fixed `type` `tag:journal,2026:contract-version-unsupported` and the `minimum_version` extension. All other problems stay `about:blank`. We do not use 426: RFC 9110 reserves that status for protocol switching and requires the `Upgrade` header.
- A Client newer than the API is accepted. For this reason the API deploys before the Clients.
- Clients must ignore unknown fields in responses (tolerant reader). Without this, adding a response field would be a breaking change.
- Enums that appear in responses are frozen: a new value is a breaking change and only goes into a major. The alternative, extensible enums with a required fallback in every Client, was rejected because of the cost of maintaining that fallback in all three Clients.
- Versioning: a patch changes only docs and examples, a minor only adds, a major drops old Clients.
- While the contract is at `0.x`, breaking changes are free, as long as they come with at least a minor bump, and the minimum does not apply. The first published Client marks `1.0.0`.
