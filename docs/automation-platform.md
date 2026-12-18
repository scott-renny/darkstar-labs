# AUTO-01 orchestration platform assessment — December 18, 2026

**Status: Kestra Core OSS recommended; deployment decision and practical acceptance pending.** The owner confirmed new automation workflows may start from scratch. Centralized patch management follows system commissioning. Daedalus n8n remains operational until deliberate retirement; preserve its records and data. No runtime retirement or migration has been performed. The repository retirement/successor naming decision is deferred.

## Requirements and alternatives

FOSS is a hard gate. Prefer one orchestration platform, no extra hardware or subscription, versioned deterministic workflows, bounded retries, auditable outcomes, explicit human approval and recoverable state. AUTO-01 candidate hardware is the previously specified 16 GB/256 GB mini PC; no benchmark or procurement status is inferred.

| Platform | License assessment | Workload fit | Result |
|---|---|---|---|
| [Kestra Core](https://github.com/kestra-io/kestra/blob/develop/LICENSE) | Apache-2.0 core; exact release/plugins require review | YAML workflows, native execution history, retries, flow concurrency, approvals | Recommended |
| [Node-RED](https://github.com/node-red/node-red/blob/main/LICENSE) | Apache-2.0; added nodes separately reviewed | Lightweight event routing; durable job state and approval logic require extra design | Runner-up; do not install in parallel |
| [Windmill](https://github.com/windmill-labs/windmill/blob/main/LICENSE) | Non-enterprise source build AGPLv3; distributed Community Edition includes proprietary code and restrictions | Strong engineering automation; source-build maintenance conflicts with KISS | Standard distribution excluded under FOSS gate |

Research basis: [Kestra edition matrix](https://kestra.io/pricing.html), [hardware requirements](https://kestra.io/docs/administrator-guide/requirements), [approvals](https://kestra.io/docs/workflow-components/approvals), [concurrency](https://kestra.io/docs/workflow-components/concurrency), [Node-RED error handling](https://nodered.org/docs/user-guide/handling-errors), [Node-RED persisted context](https://nodered.org/docs/api/context/store/localfilesystem). No practical comparative performance test conducted. Core licensing is zero additional license cost, not zero operating cost.

## Boundaries and initial priorities

Kestra orchestrates; Ansible performs approved Linux maintenance, Project Hermes remains independent and may supply approved Windows entrypoints when validated, Terraform/OpenTofu provisioning remains separate, Wazuh is authoritative for detection, and the future AI SOC reports sanitized advisory summaries to BISHOP. BISHOP is in owner-led development; no repository or operational integration has been established. Use endpoint-local Windows execution initially rather than opening inbound management solely for the orchestrator. No new lab IDs.

Initial workflows: read-only inventory and service checks; update assessment; manual approval and canary maintenance with post-validation; backup verification and reporting; then selected security, education and career workflows based on actual need. Offline targets are pending, not successful.

## Acceptance before operation

- Verify pinned Core edition, plugins and provenance; private authenticated HTTPS; trusted single administrator, no model admin access, no privileged container/rootful Docker socket. [Security hardening](https://kestra.io/docs/security-hardening).
- Core lacks enterprise RBAC, SSO, managed secret store and platform audit capabilities. [OSS secret handling](https://kestra.io/docs/concepts/secret) is base64, not encryption. Protect config, secrets and logs; scoped endpoint identities and allowlisted entrypoints; independent structured change evidence. Disable optional telemetry.
- One modest standalone service with PostgreSQL and persistent storage; not a cluster. Keep execution/log retention bounded and measure resources before acceptance. [Backup and restore](https://kestra.io/docs/administrator-guide/backup-and-restore): independent protected copies of database, storage and configuration; isolated restore and reconciled job state.
- Pilot read-only inventory, Linux dry-run and approved canary, Windows local/opt-in maintenance, harmless failure and retry, denied/expired approval (no writes), offline target, interrupted job reconciliation (no duplicate change or reboot), and controlled alert/report delivery. Record run ID, revision, operator, target, outcome and post-validation.
- Inventory existing n8n workflows and data; preserve historical evidence, verify protected recoverable export where required and resolve operational dependencies before retiring the legacy service. Do not recreate every historical workflow or run redundant orchestrators.

See [AI SOC integration](ai-assisted-soc.md), [workstreams](engineering-workstreams.md) and [Project Daedalus](https://github.com/scott-renny/project-daedalus). Separate GRC approval is required for deployment, live remediation, licensing exceptions and real telemetry. No new procurement, operational control acceptance or deployment is claimed. The choice of continuing or retiring the Daedalus repository and establishing a successor repository remains open.