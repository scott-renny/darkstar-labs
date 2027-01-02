# DARKSTAR-LABS

**Practical engineering · Cybersecurity · Infrastructure · Multi-cloud · Automation · Digital forensics · AI**

DARKSTAR-LABS is my hands-on engineering and research program. I build, secure, test and document systems, including failures and the decisions behind their resolution. It succeeds the [Cyber Operations Center](https://github.com/scott-renny/cyber-operations-center-engineering-program), which remains a separate historical record.

DARKSTAR SYSTEMS is the infrastructure ecosystem; DARKSTAR-GRC provides governance and assurance. This repository is the authoritative home for all lab definitions, procedures, validation and lab evidence. System repositories own architecture, commissioning, configuration and operations and link to relevant labs.

## Lab completion — December 22, 2026

**9/95 reference labs complete within their scoped learning objectives (9.5%); 34 partial, 18 deferred, 34 planned/unassessed.** Current in-scope evidence coverage: 43/95 (45.3%), not completion. See the [reference lab completion register](docs/lab-completion-register.md) for individual IDs, evidence, closure dates and outstanding gates. USB toolkit work is excluded at owner direction; media benchmarking is not yet accepted. Historical phases, supplementary sub-labs and operational milestones are not counted twice.


## Reference lab status at a glance

```mermaid
pie showData
    title Recorded status — December 22, 2026 (95 reference labs)
    "Scoped complete" : 9
    "Partial" : 34
    "Deferred" : 18
    "Planned or unassessed" : 34
```

Historical register snapshot, not a fresh audit. Partial evidence is not lab completion. Source: [reference lab completion register](docs/lab-completion-register.md).

## Start here

| Resource | Purpose |
|---|---|
| [Scope](docs/program-scope.md) | Objectives and boundaries |
| [Architecture](ARCHITECTURE.md) | System roles and deployment status |
| [Roadmap](ROADMAP.md) | Requirements-driven priorities |
| [Engineering standards](docs/engineering-standards.md) | KISS, security, licensing and evidence |
| [Capability register](docs/capability-register.md) | Current and historical capabilities |
| [COC inheritance](docs/coc-transition.md) | All 27 historical phase entries and 12 campaigns mapped to current lab plans |
| [Planned lab catalogue](docs/lab-catalogue.md) | Engineering exercises and execution gates |
| [Four-cloud curriculum](docs/cloud/LAB-CURRICULUM.md) · [Plans and tracker](docs/cloud/LAB-PLANS.md) · [CLD-01 procedure](docs/cloud/labs/CLD-01/README.md) | AWS, Azure, GCP and OCI lab definitions and acceptance criteria |
| [Historical lab evidence](docs/historical-labs.md) | Completed COC work and partial identity baseline |
| [Redesigned implementation labs](docs/redesigned-labs.md) | Adapted exercises and current progress |
| [ROMULUS platform repository](https://github.com/scott-renny/darkstar-romulus) · [Ownership and project boundaries](docs/romulus-platform-ownership.md) | Standalone virtualization, isolation, runtime supervision and platform assurance |
| [Changelog](CHANGELOG.md) | Program history |

## Engineering evidence and project navigation

- [Cross-system security maintenance closeout — 2026-12-28](docs/security-maintenance-closeout-2026-12-28.md) — scoped technical acceptance; broader assurance, retention and recovery remain open.

- Windows endpoint: Windows endpoint engineering and maintenance; December 18 scoped software, development, core endpoint protection, repository audit and end-to-end Wazuh monitoring validation passed; primary Linux workstation authorized SSH revalidated December 19; formal assurance, off-site validation and recovery open.
- primary Linux workstation: Linux engineering workstation and local cloud lab; December 19 SSH resilience and Wazuh telemetry validated within scope. Controlled full reboot and scoped engineering toolkit commissioning passed (Terraform, Ansible, PowerShell, Conftest and local Ollama inference); extended acceptance, hardening and recovery open.
- legacy server: December 19 USB Ethernet primary/Wi-Fi fallback, storage incident recovery, 213 GiB reclaimed and passive Suricata capture verified; the legacy host remains in service pending migration and independent recovery.
- [DARKSTAR-CLOUDS](https://github.com/scott-renny/darkstar-clouds): live AWS engineering projects and Floci local lab work and learning.
- [DARKSTAR-ARES](https://github.com/scott-renny/darkstar-ares): isolated cybersecurity lab, deferred until training and Network+.
- [DARKSTAR-USB-01](https://github.com/scott-renny/darkstar-usb-01): IT diagnostics and recovery toolkit; scoped acceptance.
- [DARKSTAR-USB-02](https://github.com/scott-renny/darkstar-usb-02): DFIR toolkit; scoped acceptance.
- [Governance methodology](https://scott-renny.github.io/governance/): sanitized public GRC showcase; operational records remain private.
- [Engineering dashboard](https://scott-renny.github.io/dashboard/): public engineering status snapshot.
- [Portfolio and journal](https://scott-renny.github.io/): engineering outcomes and lessons learned.

The program foundation is established; inherited COC procedures are still being reconciled. Planned capabilities are not represented as operational. No mandatory phase sequence or unnecessary infrastructure.

[MIT License](LICENSE) · Scott Renny

## Redesigned COC labs

[Practical DARKSTAR implementation labs](docs/redesigned-labs.md) adapt earlier work to current systems. The first new hands-on project is [enterprise identity engineering (COC Phase 10)](docs/redesigned-labs.md#ds-11--enterprise-identity-engineering-coc-phase-10): isolated Windows AD, DNS, delegated administration, detection, remediation and recovery; Kali is retained for later authorized validation. Dedicated ARES remains deferred. Follow the [practical build sequence](docs/engineering-workstreams.md#practical-build-sequence--december-31-2026) and publish verified, sanitized engineering artifacts rather than installation counts. [ROMULUS](https://github.com/scott-renny/darkstar-romulus) is now maintained in its own repository as a standalone virtualization and containment platform. Its foundation passed restricted supervised-workload acceptance (17/17 stopped-state checks, tested dual-stack boundaries and automatic shutdown on tested runtime deviations). Complete live policy loss, cold-start/recovery and independent backup restoration remain open. DC-11 (the original COC Phase 10 identity-security lab) is a separate consumer project; Windows provisioning and DC-11 completion remain open.

## Network application engineering

[DARKSTAR-NOSTROMO](https://github.com/scott-renny/darkstar-nostromo) is the planned successor to [NET-WATCH](https://github.com/scott-renny/netwatch), whose complete historical repository is retained. Modernization and validation precede redeployment.

## Household media engineering

[DARKSTAR-MEDIA](https://github.com/scott-renny/darkstar-media) documents the household media service domain (formerly Project Hestia), portable infrastructure and active custom viewing application development. planned shared-services host migration remains planned.

## Engineering workstreams

Use the [12 prioritized engineering workstreams](docs/engineering-workstreams.md) as the execution guide. The catalogue is a reference library, not a mandatory checklist. Reuse evidence across overlapping exercises and select deliverables by need, career relevance and dependencies.

## AI-assisted security operations — planned

[Integration plan](docs/ai-assisted-soc.md) combines existing security operations, automation and AI exercises. Synthetic manual triage first; local inference only if useful and license-approved. A separate AI-assisted SOC capability reporting to BISHOP (in development) is intended for the whole environment; planned shared-services host is the intended centralized SOC and security host; exact AI SOC product and sizing remain undecided. No new lab IDs, hardware or implementation claim.

## December 18 orchestration direction

[planned automation host platform assessment](docs/automation-platform.md): Kestra Core OSS selected for new and modernized workflows. The private planned automation host repository has been established with a documented foundation, synthetic pilot definitions and tested offline health classification; hardware not acquired, Kestra not deployed. Project Daedalus and n8n are retired by owner decision effective December 18, 2026; physical decommissioning is not verified. Preserve historical evidence. planned shared-services host is planned for consolidated shared homelab services including the centralized SOC and security stack. No parallel production platform, extra hardware or subscription. Windows endpoint records the completed scoped maintenance. BISHOP is in owner-led development, in the owner's darkstar-bishop-ai repository; no deployed integration.

[planned shared-services host consolidated hosting scope](docs/host-01-scope.md) defines the planned shared service and centralized SOC/security host; deployment remains pending.

## Resident automation labs

[21 planned automation host resident sub-labs](docs/resident-automation-labs.md) are maintained here, not in hardware repositories. They extend the existing reference catalogue without changing its 95 reference IDs. Live execution belongs on planned automation host after commissioning. BISHOP is the owner-developed DARKSTAR AI. Debian 13 Stable is selected for planned automation host; Ubuntu Server 26.04.1 LTS is selected for planned shared-services host.

## Disaster recovery design baseline

A requirements-driven recovery design has been documented privately in DARKSTAR-GRC. Local independent protection precedes service migration; Atlas hardware reuse for a future recovery role is planned only after accepted planned shared-services host cutover and legacy-role retirement. [Synthetic recovery pilot](docs/recovery-pilot.md) maps existing exercises to testable acceptance. No storage purchase, deployment, recovery measurement or lab completion is claimed.

## primary Linux workstation security hardening (December 19)

The [integrated primary Linux workstation security validation plan](docs/main-01-hardening-labs.md) maps the approved workstation hardening work to existing infrastructure, endpoint, networking, SOC, DFIR, supply-chain, AI and GRC exercise references. The [Phase 1 read-only discovery procedure](docs/main-01-security-discovery.md) is prepared for owner-controlled execution. No additional lab IDs, execution, change, completion or formal audit is claimed.

## Atlas operational maintenance — December 20

[Scoped monitoring and firewall evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-monitoring-firewall-2026-12-20.md) records recurring decoder error remediation, tested IDS tuning, transactional firewall maintenance and validated rollback with no access-policy change. Atlas remains production infrastructure until an implemented, validated and accepted replacement; expected transition 8–12 months. The separate [Wazuh 5 deployment](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wazuh5-2026-12-21.md) subsequently passed scoped technical acceptance; independent recovery remains open.

## December 21–22 — Wazuh 5 production acceptance

The owner completed a clean, coordinated Wazuh 5.0.0 deployment on legacy server, primary Linux workstation and Windows endpoint, with final acceptance on December 22 UTC (December 21 local). All three agents delivered fresh telemetry, the central cluster was healthy, and scoped antivirus and network-sensor ingestion tests passed. All 21 inspected retention assignments were verified after reconciliation. The historical Wazuh 4/Filebeat stack and identified migration artifacts were retired; earlier custom detection definitions are reference material, not deployed Wazuh 5 detection content.

Atlas remains production infrastructure until its successor is accepted. Ongoing work includes independently recoverable backups, coordinated signed package updates, observed retention rollover/expiry, and further version-specific detection validation. [Sanitized acceptance evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wazuh5-2026-12-21.md) · [Technical journal](https://scott-renny.github.io/journal/wazuh5-production-acceptance.html).

## December 22 — Atlas production maintenance

Completed owner-executed scoped production maintenance: targeted software/container changes, controlled legacy retirement, bounded log rotation, reboot and final cleanup with evidence integrity. Final 19 running containers and 15 protected services; no failed system units. This is operational engineering evidence rather than additional completed labs. Independently verified recovery, storage capacity and successor commissioning remain open. [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md) · [Journal](https://scott-renny.github.io/journal/atlas-production-maintenance.html).

## December 24 — Atlas interim capacity optimization

December 24 interim storage optimization: 1,042.916 GiB (1.019 TiB) comparable net logical media reduction after counted additions; external volume utilization 92% → 63% (rounded df, ~300 GiB → 1.4 TiB available). Six of eight series and all 450 original oversized movie candidates accounted for; 37 episode mappings pending. Zero failed systemd units at checkpoint. Independent recovery, playback and final capacity reconciliation remain open. [Engineering evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-storage-optimization-2026-12-24.md). Operational work does not add a reference lab or close the media benchmarking objective. planned shared-services host capacity will be reassessed before purchase.

## December 26 — Atlas IDS migration and detection validation

[Sanitized Atlas acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-suricata8-2026-12-26.md): Suricata 8.0.9 passive IDS, 93.28% observed central event-volume reduction (equal 15-minute durations, not traffic-normalized), controlled 0 negative/3 positive local and central alerts, verified log rotation and scoped maintenance recovery. Original production rules restored, no policy changes. Further evidence supports existing SOC-01/SOC-06 objectives; no new reference lab is counted. Offline PCAP exercises, independent recovery, scheduled maintenance observation, primary Linux workstation closeout and IPS/roaming endpoint assessment remain open. [Journal](https://scott-renny.github.io/journal/atlas-suricata8-production-acceptance.html).

- [December 28 Wazuh capacity and retention assessment](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wazuh-capacity-audit-2026-12-28.md) — read-only operational checkpoint; no new lab completion or formal control acceptance.
