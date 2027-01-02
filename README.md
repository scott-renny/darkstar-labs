# DARKSTAR-LABS

**Cybersecurity · Infrastructure Engineering · Cloud Security · Digital Forensics · Automation**

DARKSTAR-LABS is my practical engineering and research program. It documents how I design, build, secure, test and troubleshoot systems — including the decisions behind the work, failed approaches, corrective actions, validation evidence and remaining limitations.

The program is deliberately evidence-led. It distinguishes implemented, tested, planned and unverified capabilities. A successful component test is not presented as production acceptance, independent recovery or formal control effectiveness.

## What this work demonstrates

- **Security engineering:** Linux and Windows hardening, endpoint protection, centralized security telemetry, IDS validation and controlled security testing.
- **Infrastructure engineering:** Linux administration, virtualization, network isolation, service operations, troubleshooting, maintenance and lifecycle planning.
- **Cloud engineering:** AWS project delivery, multi-cloud API learning, local cloud emulation, infrastructure-as-code foundations and cost-aware experimentation.
- **Digital forensics and incident response:** repeatable offline workflows, evidence integrity, investigation structure and operator-controlled reporting.
- **Technology risk and GRC:** control mapping, acceptance criteria, risk-based prioritization, evidence traceability, recovery gates and clear treatment of exceptions.
- **Engineering discipline:** FOSS-first decisions, KISS, least privilege, human approval for consequential changes and preservation of rollback options.

## Selected engineering evidence

| Work | Recorded result | Important boundary |
|---|---|---|
| Supervised virtualization and isolation platform | Restricted foundation acceptance recorded 17/17 stopped-state checks; disposable guests validated selected dual-stack boundaries, supervised startup and runtime response. | Not unrestricted containment or disaster-recovery acceptance. Live policy-loss, cold-start recovery and independent backup restoration remain unverified. |
| Centralized security monitoring | Coordinated Wazuh 5 deployment and fresh telemetry from Linux, Windows and legacy infrastructure; scoped antivirus and network-sensor ingestion tests passed. | Does not establish full environment coverage, long-term retention effectiveness or formal assurance. |
| Passive network detection | Suricata 8.0.9 scoped detection validation recorded controlled negative/positive tests, log rotation and maintenance recovery. | This result is passive IDS only; later selective host prevention was tested separately. Broader visibility, general IPS and independent recovery remain open. |
| Selective host intrusion prevention | [December 27–28 scope](https://scott-renny.github.io/journal/scoped-security-hardening-and-validation.html): one controlled prevention event matched centrally, benign controls passed, and the scoped policy survived a controlled reboot. | Not full-network IPS; wider inspection, retention, failure recovery and independent restore remain unverified. |
| Windows engineering framework | Imported and integrity-verified a 212-file PowerShell framework; isolated regression recorded 382 passing Pester tests, zero failures or skips, and 15 valid module manifests. | Source and isolated-CI results; no live endpoint or recovery acceptance implied. |
| Multi-cloud learning | Local AWS, Azure, Google Cloud and OCI emulation completed 20/20 scoped storage lifecycle checks. | Local emulation is not production-provider equivalence. Live-provider validation remains separate. |
| Digital forensics toolkit | Staged validation recorded 128 passing tests for the documented release. | Operational acceptance remains partial; see the validation record for scope and open items. |
| Infrastructure maintenance and recovery | Documented production troubleshooting, security maintenance, storage optimization and controlled rollback. | Independent restoration is not yet verified; existing production services remain supported until replacement acceptance. |

Evidence is linked from the individual project records and the [engineering journal](https://scott-renny.github.io/journal/). Dates and scope matter: these are recorded results from specific exercises, not claims that every capability remains continuously available or has passed a fresh audit.

## Detailed Linux security engineering records

The following sanitized records preserve the technical decision trail, scoped test outcomes, failed approaches, rollback preparation and outstanding acceptance gates. Hostnames, SSH aliases and personal home paths have been replaced with placeholders; command examples containing placeholders are not executable as published.

- [Security discovery and read-only baseline](docs/linux-workstation-security-discovery.md) — platform posture, access, firewall, monitoring and recovery readiness.
- [Audit rollback preparation](docs/linux-workstation-audit-rollback-preparation.md) — protected copies, scratch restoration and boundaries of the rehearsal.
- [Wazuh audit collection](docs/linux-workstation-wazuh-audit-collection.md) — scoped local audit events and central alert correlation.
- [Risk-based audit baseline](docs/linux-workstation-audit-baseline.md) — policy selection, persistence and observed manager receipts.
- [ClamAV endpoint protection](docs/linux-workstation-clamav-preflight.md) — package provenance, confinement, bounded scanning and detection validation.
- [Integrated hardening plan](docs/linux-workstation-hardening-labs.md) — phased work packages, acceptance criteria and remaining gates.

## Program and project navigation

| Resource | Purpose |
|---|---|
| [Program scope](docs/program-scope.md) | Objectives, boundaries and operating principles |
| [Architecture](ARCHITECTURE.md) | Functional roles, dependencies and deployment status |
| [Roadmap](ROADMAP.md) | Prioritized engineering work |
| [Engineering standards](docs/engineering-standards.md) | KISS, FOSS, security and evidence expectations |
| [Capability register](docs/capability-register.md) | Current and historical capabilities |
| [Lab completion register](docs/lab-completion-register.md) | Reference lab IDs, evidence, status and outstanding gates |
| [Lab catalogue](docs/lab-catalogue.md) | Exercise definitions and acceptance criteria |
| [Cloud curriculum](docs/cloud/LAB-CURRICULUM.md) · [Cloud lab plans](docs/cloud/LAB-PLANS.md) | AWS, Azure, GCP and OCI learning paths |
| [Engineering workstreams](docs/engineering-workstreams.md) | Prioritized practical work |
| [Redesigned implementation labs](docs/redesigned-labs.md) | Practical exercises derived from earlier program work |
| [Historical lab evidence](docs/historical-labs.md) | Predecessor program outcomes and limitations |
| [Changelog](CHANGELOG.md) | Dated program decisions and milestones |

Related engineering projects:

- [Cloud engineering](https://github.com/scott-renny/darkstar-clouds) — AWS projects and multi-cloud learning.
- [Network intelligence platform](https://github.com/scott-renny/darkstar-nostromo) — planned network visibility and access-management successor.
- [Virtualization and isolation platform](https://github.com/scott-renny/darkstar-romulus) — supervised engineering sandbox.
- [Cybersecurity range](https://github.com/scott-renny/darkstar-ares) — planned isolated exercise environment; deployment deferred pending training and prerequisites.
- [IT support toolkit](https://github.com/scott-renny/darkstar-usb-01) — offline diagnostics, troubleshooting and recovery workflows.
- [DFIR toolkit](https://github.com/scott-renny/darkstar-usb-02) — guided digital forensics and incident response workflows.
- [Portfolio and journal](https://scott-renny.github.io/) — public professional overview, sanitized project outcomes and engineering narratives.
- [GRC showcase](https://scott-renny.github.io/governance/) — public methodology and sanitized examples; detailed governance and operational records remain private.

## Lab status and evidence discipline

The reference lab register records 95 established lab IDs. Its December 22, 2026 snapshot recorded 9 scoped completions, 34 partial, 18 deferred and 34 planned or unassessed. That is a dated historical snapshot, not a fresh January audit. Partial evidence is not completion; supplementary sub-labs and operational milestones are not double-counted.

Use the register for individual evidence and open acceptance gates. Do not infer completion from installation, tool availability, a successful isolated test or an automation definition.

## Governance, security and recovery boundaries

DARKSTAR-LABS owns lab definitions, procedures and sanitized lab evidence. Individual engineering projects own their implementation and operational records. Detailed governance, risk registers, raw telemetry, credentials, recovery material and sensitive asset information remain in private records.

The program uses NIST CSF 2.0, CIS Controls v8.1 IG1 and selected supporting guidance as reference frameworks. Mapping work does not establish certification or compliance. Recovery objectives are documented, but independent backup restoration has not yet been verified.

Existing production infrastructure remains maintained until each replacement is commissioned, validated and accepted. Planned platforms and integrations are not described as deployed. No autonomous security response is authorized.

## Working principles

- Prefer free and open-source tooling where practical.
- Keep designs and operations as simple as the requirements allow.
- Apply least privilege and explicit trust boundaries.
- Use synthetic data and isolated environments for exercises.
- Require operator review for consequential changes.
- Preserve source evidence, provenance, rollback and recovery gates.
- Publish useful technical depth without exposing credentials, private network details, sensitive operational records or production attack paths.

[MIT License](LICENSE) · Scott Renny
