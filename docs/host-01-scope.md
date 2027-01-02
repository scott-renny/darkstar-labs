# Consolidated shared-services platform — public scope

**Owner-confirmed design intent · December 18, 2026 · Planned, not commissioned.**

A future shared-services platform is intended to consolidate approved household applications, private cloud and storage, media services, and centralized security operations. It is a planning direction, not an acquired or deployed system. Workload selection, placement, capacity, hardware and migration acceptance remain open.

## Planned service domains

| Domain | Intended responsibility |
|---|---|
| Shared applications | Household media, private cloud and other approved shared applications. |
| Platform services | Shared databases, persistent application storage, reverse proxy and required internal infrastructure services, subject to dependency review. |
| Network and observability | Approved monitoring, logging and network-support services. Network boundaries and policy remain a separate responsibility. |
| Security operations | Centralized security monitoring, alert analysis and security management, reusing suitable existing capabilities rather than automatically migrating every historical component. |
| AI-assisted analysis | Potential whole-environment advisory triage and analyst-reviewed reporting. Product, model, interface and resource requirements remain undecided. No autonomous response is authorized. |

Endpoint agents, network sensors and collection points remain close to the systems they observe. Isolated training environments remain separate from household production. A future automation platform may coordinate approved workflows, but it is not a second SOC or a general-purpose application host. Engineering workstations remain administration and development clients. Existing production services stay in place until each replacement is commissioned, validated and accepted.

## Commissioning and migration gates

1. Inventory actual services, identities, dependencies, data classes, versions and licenses. Distinguish running services from disabled or historical candidates.
2. Define service isolation, scoped identities, least privilege, private management and household-facing interfaces. No new public exposure by default. Verify denied paths and sensor/agent routing.
3. Establish independent, application-consistent backups, protected credential recovery and representative restores before cutover. Consolidation creates a shared failure domain; document that risk and prove recovery, including security-operations continuity.
4. Commission and baseline the platform, then migrate approved workloads individually with validation, dependency ordering, operator rollback and retained legacy source. Verify availability, data integrity, access controls, monitoring and representative end-to-end security-event delivery. Validate household playback and cloud data separately.
5. Retain evidence and open gaps. Do not retire an existing production role or claim production readiness until approved acceptance, independent restoration and rollback gates pass.

## Capacity and engineering principles

Size against measured concurrent workloads, security-event retention and indexing, inference requirements, storage growth, usable memory, CPU, thermal/power limits and restore capacity before procurement. Avoid duplicate hosts, software and unnecessary capacity. Prefer FOSS for new infrastructure; document any exception. Separate production capacity from independent recovery capacity.

## Current status

As of January 1, 2027, this remains a planned architecture. No successor platform is commissioned, no service migration is accepted, and no production retirement is claimed. Existing production infrastructure remains subject to patching, hardening, monitoring, recovery planning and governance until replacements are validated. Independent recovery is not yet verified.

This document is a public scope summary. Detailed inventories, dependencies, risk records, recovery procedures and sensitive operational evidence belong in private governance records, not public architecture documentation.

See [DARKSTAR-LABS architecture](../ARCHITECTURE.md), [roadmap](../ROADMAP.md), [AI-assisted security operations](ai-assisted-soc.md) and [automation platform assessment](automation-platform.md).