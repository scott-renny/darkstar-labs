# DARKSTAR-HOST-01 — consolidated hosting scope

**Owner-confirmed design intent · 2026-12-18 · Planned, not commissioned.**

HOST-01 is the central host for shared DARKSTAR homelab services, including the entire centralized SOC and security service stack. Media and private cloud are service domains, not the limits of this host. Individual workload selection, actual placement, hardware acquisition, and migration acceptance remain open.

| Domain | Planned responsibility |
|---|---|
| Shared applications | Household media (DARKSTAR-MEDIA), private cloud and other approved shared applications. |
| Platform services | Shared databases, persistent application storage, reverse proxy and necessary internal infrastructure services; inventory and dependencies to confirm. |
| Network and observability | Approved centralized DNS/network-support, monitoring and logging services where appropriate; DARKSTAR-NET owns network boundaries and policy. |
| SOC and security | Centralized security monitoring, SIEM, alert analysis and security management, including the intended Wazuh manager/indexer/dashboard and planned AI-assisted SOC. Existing tooling is assessed for reuse; not every historic component is automatically selected. |
| AI-assisted SOC | Whole-environment advisory triage and analyst-reviewed reporting to BISHOP (owner-led development). Product, model, interface, deployment and resource requirements TBD. No autonomous response or new AI hardware assumed. |
 
Endpoint agents, network sensors and collection points remain where needed to observe their sources. ARES is an isolated future range; use only approved telemetry exports and management paths. No production/lab bridging. AUTO-01 is the dedicated automation/orchestration system, not a second SOC or general-purpose application host. MAIN-01 is the engineering workstation; LT-01 is the education and remote administration endpoint. BISHOP runtime placement is not decided. Atlas v1 remains operational legacy infrastructure pending approved service-by-service migration; n8n is retired by owner decision; physical decommissioning remains unverified and it is not a target HOST-01 workload.

## Capacity and commissioning

The earlier candidate (MSI Codex R2 AI, 32 GB RAM, 2 TB NVMe, staged 20 TB media disk) is research, not an approved final specification or verified acquisition. Reassess sizing against measured concurrent workloads, SOC retention and indexing, AI inference requirements, storage growth, usable memory, CPU, thermal/power limits, and restore capacity before purchase. Avoid duplicate hosts, software and unnecessary capacity; require FOSS for new infrastructure unless explicitly excepted.

1. Inventory actual services, identities, dependencies, data classes, versions and licenses on Atlas; distinguish running services from disabled/historical candidates.
2. Define service isolation, scoped identities, least privilege, approved private management and household-facing interfaces. No new public exposure by default. Verify denied paths and sensor/agent routing.
3. Establish independent, app-consistent backups, protected credential recovery and representative restores under DARKSTAR-GRC before cutover. Consolidation creates a shared failure domain; document the risk and prove recovery, including SOC continuity.
4. Commission and baseline the host, then migrate approved workloads individually with validation, dependency ordering, operator rollback and retained legacy source. Verify availability, data integrity, access controls, monitoring and representative end-to-end SOC event delivery. Validate household playback and cloud data separately.
5. Record actual evidence and remaining gaps. Do not retire the Atlas legacy service role or claim production readiness until approved acceptance, independent restoration and rollback gates pass. Hardware reuse for the future recovery role is conditional on approved role retirement and health/secure commissioning. See the [synthetic recovery pilot](recovery-pilot.md).

See [architecture](../ARCHITECTURE.md), [roadmap](../ROADMAP.md), [AI-assisted SOC](ai-assisted-soc.md) and [automation platform](automation-platform.md). Protected operational inventory and risk records belong in DARKSTAR-GRC, not public architecture documentation.

## Confirmed platform and lab ownership

AUTO-01: Debian 13 Stable, Kestra Core OSS. HOST-01: Ubuntu Server 26.04.1 LTS, consolidated services and centralized SOC. Both planned, headless bare metal. BISHOP is the owner-developed DARKSTAR AI. Daedalus and n8n are retired; physical shutdown is unverified. DARKSTAR-LABS owns lab definitions, procedures, validation and evidence; system repositories link to relevant labs.

**December 20 lifecycle decision:** Atlas v1 remains production infrastructure for an expected additional 8–12 months until the successor is implemented, validated and accepted. Maintain its security, monitoring, patching, recovery, and governance obligations now. [Scoped December 20 remediation](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-monitoring-firewall-2026-12-20.md); [separate Wazuh migration project](https://github.com/scott-renny/project-atlas/issues/9). No HOST-01 cutover or retirement is implied.

**December 22 maintenance checkpoint:** Atlas remains operational with 19 containers and 15 protected services active after reboot. Legacy portal and selected old services retired; Pi-hole and legacy network visibility retained as dependencies. Before HOST-01 cutover, reconcile the actual service inventory, verify application-consistent independent recovery, test target workloads and obtain explicit retirement approval. [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md). No target deployment.

**December 24 capacity review:** Atlas external storage is now 63% utilized (about 1.4 TiB available), versus 92% at the December 22 baseline. Interim comparable logical media savings exceed 1 TiB despite library growth. The owner questions whether the earlier 20 TB NAS HDD candidate is oversized. Reassess after final reconciliation: measure actual data by domain, forecast growth across the intended service life, reserve headroom for staging/maintenance and SOC retention, and size independent recovery separately. A 10 TB nominal drive (~9.09 TiB before filesystem overhead) is the owner's provisional alternative to evaluate, not a final specification; at the rounded 2.3 TiB current bulk-volume usage it would be about 25% occupied before headroom and other workload allocations. Do not purchase or confirm a substitute capacity yet; no change to the planned OS/app NVMe or service scope. [Evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-storage-optimization-2026-12-24.md).
