# Automation platform assessment

**Decision: Kestra Core OSS selected; deployment and practical acceptance pending.**

A dedicated automation platform is planned, but hardware has not been acquired and the Kestra runtime is not deployed. The previous automation program and its n8n workflows were retired by owner decision. Physical shutdown and data disposition remain unverified. Preserve historical records and required data; do not treat historical milestones as proof of current reliability. No runtime migration has been performed.

## Selected platform and requirements

FOSS is a hard gate. Prefer one orchestration platform, avoid unnecessary hardware or subscriptions, and use versioned deterministic workflows, bounded retries, auditable outcomes, explicit human approval and recoverable state. Commissioning and workload sizing remain pending.

Kestra Core OSS is the selected orchestration platform. Its core is Apache-2.0 licensed; verify the exact release and each plugin's license before deployment. YAML workflows, execution history, retries and concurrency support the intended workload. Validate approval controls in the selected edition before use.

Node-RED and Windmill were evaluated but not selected. The former would require additional durable-state and approval design; the latter did not meet the selected FOSS/KISS requirements without maintaining a separate source build. No comparative performance test was conducted. Core licensing has no additional license fee; that does not mean zero operating cost.

## Boundaries and initial priorities

Kestra orchestrates approved workflows; Ansible performs approved Linux maintenance; reviewed Windows lifecycle tooling remains owned by the Windows endpoint project; Terraform/OpenTofu provisioning remains separate; Wazuh remains authoritative for security telemetry. A future AI-assisted security-operations capability may provide sanitized advisory summaries for human review. No operational AI integration or autonomous response is established.

Use endpoint-local execution initially rather than opening inbound management solely for the orchestrator. No new lab IDs.

Initial workflows, in order of need:

1. Read-only inventory and service checks.
2. Update assessment without automatic installation or reboot.
3. Human-approved canary maintenance with post-validation and rollback.
4. Backup verification and reporting.
5. Selected security, education and career workflows only where they add measurable value.

Offline targets are pending, not successful. Missing observations must never be represented as healthy.

## Acceptance before operation

- Verify the pinned Core edition, plugins and provenance; use private authenticated HTTPS and a trusted administrator. No model administrator access, privileged container or Docker-socket access.
- The OSS edition does not provide enterprise RBAC, SSO, a managed secret store or platform audit capabilities. Base64 secret handling is not encryption. Protect configuration, secrets and logs; use scoped endpoint identities and allowlisted entrypoints; disable optional telemetry where appropriate.
- Begin with one modest standalone service and persistent storage, not a cluster. Bound execution and log retention, measure resource use, and test independent backups of database, storage and configuration with an isolated restore and reconciled job state.
- Pilot read-only inventory, Linux dry-run and approved canary, endpoint-local Windows maintenance, harmless failure/retry, denied or expired approval (no writes), offline target handling, interrupted-job reconciliation (no duplicate change or reboot), and controlled alert/report delivery.
- Record execution ID, revision, operator, target, outcome and post-validation.
- Inventory retired workflow definitions and data; preserve historical evidence, verify protected recoverable exports where required, and resolve operational dependencies before physically decommissioning the retired service. Do not recreate every historical workflow or run redundant orchestrators.

See [AI-assisted security operations](ai-assisted-soc.md), [engineering workstreams](engineering-workstreams.md) and [Project Daedalus](https://github.com/scott-renny/project-daedalus). Separate GRC approval is required for deployment, live remediation, licensing exceptions and real telemetry. No procurement, operational control acceptance or deployment is claimed.

## Resident automation labs

The [21 resident automation sub-labs](resident-automation-labs.md) are maintained here, not in hardware repositories. They extend the existing reference catalogue without changing its 95 reference IDs. Live execution belongs on the dedicated automation platform after commissioning. The automation runtime and all integrated workflows remain subject to their own acceptance gates.