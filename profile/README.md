> [!IMPORTANT]
> **Development has moved.** As of 2026-11-27 every previous repository in this
> organization is archived and read-only. All MyOTA development continues in
> [`myota-platform/myota-new`](https://github.com/myota-platform/myota-new).
> Open new issues and pull requests there.

# MyOTA

MyOTA is open infrastructure for geographic amateur-radio activation
programmes. It helps programmes manage places, activations, QSOs, awards, and
community review. Each programme defines its own charter, eligibility, rules,
awards, jurisdictions, and content. MyOTA does not copy rules from POTA, MPOTA,
or another programme.

The project is motivated by an accessibility gap: many operators live near
legitimate local places that existing activation programmes do not recognize.
MyOTA aims to make those places usable for short, urban, QRP, VHF/UHF, satellite,
and spontaneous activations while remaining complementary to other programmes.

## Current state

As of 2026-11-27 the repository migration is complete. The previous repositories
in this organization are archived and read-only, and the `myota-test` stack on
the local K3s cluster — workloads, Fleet registrations, PostgreSQL, JetStream
and SeaweedFS data, and storage — has been stopped and decommissioned.

All development continues in
[`myota-new`](https://github.com/myota-platform/myota-new), which carries the
platform's engineering rules in
[`AGENTS.md`](https://github.com/myota-platform/myota-new/blob/main/AGENTS.md):
API-first contracts with served Swagger documentation and playground,
microservices that own their data, pub/sub integration between services,
externally persisted job state, a monorepo, GitOps deployment to the `myota`
namespace on the local K3s cluster, and test-driven development.

The archived repositories stay readable as historical and evidence sources, but
they are no longer deployment sources. Architecture, decisions, and operational
evidence for the system as it was before retirement are recorded in the archived
`myota-docs` repository.

## Project principles

- Programme policies and governance are programme-owned and versioned.
- PostgreSQL is the source of truth for domain state, job state, and recovery.
- Services own their data and expose versioned APIs and event contracts.
- NATS JetStream is bounded delivery and replay infrastructure, not an archive.
- Admin capabilities remain separate from participant workflows.
- Accessibility, auditability, idempotency, and privacy are core requirements.

## Repositories

- [myota-new](https://github.com/myota-platform/myota-new) — the active
  monorepo for all MyOTA services, contracts, web applications, and deployment
  definitions.
- [myota-docs](https://github.com/myota-platform/myota-docs) — archived;
  architecture, decisions, operations, evidence, and work tracking.
- [.github](https://github.com/myota-platform/.github) — organization
  governance, contribution policy, and shared automation.
- All other repositories — `myota`, `myota-next`, `myota-platform`,
  `myota-deploy`, `myota-contracts`, `myota-admin-web`, `myota-web`, the four
  service repositories, and `myota-operations-service` — are archived and
  read-only.

Read the [project charter](https://github.com/myota-platform/myota-docs/blob/main/docs/governance/project-charter.md)
and [charter gap analysis](https://github.com/myota-platform/myota-docs/blob/main/docs/governance/charter-gap-analysis.md)
for the product purpose and longer-term delivery gaps.
