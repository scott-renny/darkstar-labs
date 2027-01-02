# Resident automation labs

**Status:** planned; no hardware acquisition, deployment, migration or live execution claimed.

A dedicated automation platform is planned for workflow orchestration. Kestra Core OSS is selected; the Linux base has been selected, but hardware has not been acquired and the runtime is not deployed. DARKSTAR-LABS owns all lab definitions and evidence; the automation platform owns deployment and operations. Accepted resident workflows will execute on that platform after commissioning. Engineering workstations may be used for offline development only. The planned shared-services platform remains the intended home for centralized shared services and security operations.

## Small lab backlog

Local identifiers below are sub-labs, not additions to the 95 reference labs. Reuse existing automation workstream references and the five integration projects in the [automation platform assessment](automation-platform.md). Each lab is planned and may share a workflow with another lab.

| Local ID | Lab | Acceptance evidence |
|---|---|---|
| RES-01 | Legacy inventory | Record each workflow, dependency, data and migration/retirement decision |
| RES-02 | Kestra deployment | Pinned licensed components, authenticated access, measured resource use |
| RES-03 | Cyber intelligence modernization | DAE-002: fixture-based RSS/API normalization, deduplication, ranking, briefing and failure path |
| RES-04 | Certification lifecycle modernization | DAE-003: synthetic records, renewal/CE calculations, authenticated submission and idempotent reminders |
| RES-05 | Career intelligence | Conditional only; consume existing career tooling outputs, no duplicate ranking or resume engine |
| RES-06 | Portfolio evidence | Reviewable sanitized evidence from existing records; no automatic publication |
| RES-07 | Documentation drift | Read-only Git comparison and proposed changes, no blind writes |
| RES-08 | Engineering reporting | Scheduled summary from existing evidence, distinguish missing data |
| RES-09 | Migration validation | Compare expected legacy behavior with new outputs using fixtures; record differences |
| RES-10 | Scheduling | Verify timezone, missed-run policy and duplicate prevention |
| RES-11 | Event-driven execution | Authenticated test webhook and replay rejection |
| RES-12 | API integration | Scoped credentials, pagination, timeout and rate-limit handling |
| RES-13 | Secrets | No secrets in Git, logs or exported fixtures |
| RES-14 | Failure handling | Bounded retries and actionable failure notification |
| RES-15 | Workflow health | Execution status and stale/missing observations; no new monitoring stack |
| RES-16 | Version control | Reviewed flow revisions and reproducible rollback |
| RES-17 | Regression testing | Known inputs, expected outputs and negative cases |
| RES-18 | Idempotency | Repeated execution produces no duplicate side effects |
| RES-19 | Recovery | Restore definitions and approved state in isolation under DRP |
| RES-20 | Assistant reporting | Conditional on accepted interface; sanitized advisory output only |
| RES-21 | Legacy retirement | Verified disposition, recovery and dependency checks before shutdown |

## Modernization scope

The public [Daedalus README](https://github.com/scott-renny/project-daedalus/blob/main/README.md) documents DAE-002 and DAE-003 as historically implemented. Current reliability is not established. Other Daedalus modules were planned, not verified existing workflows. Prioritize those two actual modernization candidates after the core health pilot; treat other resident labs as small new exercises or conditional extensions, not mandatory ports. Review sanitized export and implementation records before writing new flows; preserve private lifecycle data and delivery history as required. Daedalus has no selected license; do not assume its source is openly licensed. Verify Kestra release/plugin licenses and avoid unnecessary services.

## Execution gates

Offline synthetic tests first, then isolated runtime validation, commissioning of the dedicated automation platform, scoped credentials and explicit approval for live schedules/delivery. No duplicate production workflow delivery during migration. Keep domain logic with its owning repository and link to it rather than copying it. n8n and Project Daedalus are retired by owner decision effective December 18, 2026. Verify safe physical decommissioning and preservation of required data; shutdown is not yet evidenced. No additional hardware, autonomous remediation, or public publishing authorized.