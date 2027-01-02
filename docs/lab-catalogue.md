# Planned lab catalogue

The entries below define reference exercises, not deployment status. See the [completion register](lab-completion-register.md) for current scoped acceptance, evidence and outstanding requirements. Select bounded deliverables by need and available resources; a deliverable may cover multiple catalogue entries. Historical COC outcomes are referenced in [inheritance register](coc-transition.md). New exercises reflect primary Linux workstation KVM/Docker, Floci, existing toolkits, cloud learning and approved future systems. No new purchases or live cloud spend are authorized.

Before each lab define objective, prerequisites, authorized scope, resource ceiling, isolation, expected positive and negative tests, rollback and evidence. Use synthetic data and disposable guests; default libvirt NAT is not an isolated adversary range. Never expose vulnerable services to household networks or the internet. ARES offensive exercises remain deferred. Verify licenses and current capabilities before selecting tools. Record lab results and sanitized evidence in DARKSTAR-LABS; system repositories link here and retain operational records.

## Infrastructure and platform

Execution boundary: primary Linux workstation disposable KVM guests; Windows endpoint benign diagnostics and isolated testing; legacy server read-only checks. Preserve Windows endpoint school readiness; no destructive host tests or reprovisioning.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| INF-01 | Linux baseline and patch rollback | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-02 | Secure Boot and encrypted recovery rehearsal | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-03 | KVM guest provisioning and isolated networking | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-04 | Docker health, upgrade and rollback | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-05 | Private HTTPS and certificate trust | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-06 | Nextcloud disposable restore and antivirus failure recovery | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-07 | Service monitoring and capacity baseline | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-08 | Windows diagnostics and root cause analysis (Windows endpoint) | Reproduce a benign fault in a disposable environment; correlate Event Viewer, Reliability Monitor and Sysinternals evidence; verify resolution |
| INF-09 | WSL2 engineering and interoperability (Windows endpoint) | Validate distribution setup, filesystem permissions, networking, resource limits and recovery; WSL is not a malware sandbox |
| INF-10 | Windows Sandbox and isolated application testing (Windows endpoint) | Verify edition and feature support; test benign application with restricted networking and clipboard; verify disposal; use disposable VM if unsupported |

## Networking

Execution boundary: primary Linux workstation isolated virtual networks; Windows endpoint authorized SSH, DNS and connectivity diagnostics under NET-02/03/04/06; physical changes conditional.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| NET-01 | IPv4/IPv6 subnetting and routing | Scoped test record, expected vs actual result, limitations and cleanup |
| NET-02 | DNS and DHCP troubleshooting | Scoped test record, expected vs actual result, limitations and cleanup |
| NET-03 | Packet capture and protocol analysis | Scoped test record, expected vs actual result, limitations and cleanup |
| NET-04 | Firewall policy and rollback | Scoped test record, expected vs actual result, limitations and cleanup |
| NET-05 | VLAN segmentation and access validation | Scoped test record, expected vs actual result, limitations and cleanup |
| NET-06 | Tailscale access review and future NetBird pilot | Scoped test record, expected vs actual result, limitations and cleanup |
| NET-07 | Network visibility and DARKSTAR-NOSTROMO feasibility (NET-WATCH successor) | Scoped test record, expected vs actual result, limitations and cleanup |

## Security operations

Execution boundary: Synthetic logs and benign guest-local telemetry only; ARES for gated adversary exercises. See [DS-11](redesigned-labs.md#ds-11--enterprise-identity-engineering-coc-phase-10) for the separately approved direction for isolated defensive Windows identity engineering.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| SOC-01 | Wazuh agent health and synthetic alert triage | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-02 | Sysmon, PowerShell logging and Windows event analysis (Windows endpoint; synthetic events) | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-03 | Zeek and Suricata offline PCAP analysis | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-04 | Prometheus and Grafana health metrics | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-05 | Graylog pipeline and retention evaluation | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-06 | Detection rule validation and false positives | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-07 | Threat intelligence enrichment with public indicators | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-08 | Attack visualization using synthetic events | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-09 | Incident case workflow and SOAR manual override | Scoped test record, expected vs actual result, limitations and cleanup |

## Identity and adversary validation — ARES

Execution boundary: Dedicated ARES and adversary exercises deferred until training and Network+; isolated independent Proxmox hosts. The [DS-11 defensive rebuild on primary Linux workstation](redesigned-labs.md#ds-11--enterprise-identity-engineering-coc-phase-10) is a separate learning project; no authorization to execute deferred ARES references or count them complete.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| ARES-01 | AD DS/DNS baseline reconstruction | Scoped test record, expected vs actual result, limitations and cleanup |
| ARES-02 | Delegated administration and privilege separation | Scoped test record, expected vs actual result, limitations and cleanup |
| ARES-03 | Service identity and audit policy validation | Scoped test record, expected vs actual result, limitations and cleanup |
| ARES-04 | Authorized identity control exercises | Scoped test record, expected vs actual result, limitations and cleanup |
| ARES-05 | Vulnerability assessment and remediation | Scoped test record, expected vs actual result, limitations and cleanup |
| ARES-06 | Purple-team detection and investigation | Scoped test record, expected vs actual result, limitations and cleanup |
| ARES-07 | Honeypot and honeynet evaluation | Scoped test record, expected vs actual result, limitations and cleanup |
| ARES-08 | Endpoint containment and recovery | Scoped test record, expected vs actual result, limitations and cleanup |
| ARES-09 | Repeatable exercise reset and reporting | Scoped test record, expected vs actual result, limitations and cleanup |

## Digital forensics and incident response

Execution boundary: USB-02 and disposable images; no live evidence collection without authorization.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| DFIR-01 | Evidence hashing and chain of custody | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-02 | Disk image and filesystem analysis | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-03 | Memory analysis using training images | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-04 | Timeline reconstruction including Windows Registry, Prefetch and Amcache in disposable evidence | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-05 | Malware investigation using benign simulators or approved training artifacts | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-06 | Ransomware tabletop | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-07 | Backup compromise tabletop | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-08 | Incident reporting and lessons learned | Scoped test record, expected vs actual result, limitations and cleanup |

## Cloud engineering — DARKSTAR-CLOUDS

DARKSTAR-LABS owns the cloud lab definitions, procedures, validation and sanitized evidence. The earlier ten-entry cloud catalogue is superseded by the [18-module curriculum](cloud/LAB-CURRICULUM.md), [lab specifications and tracker](cloud/LAB-PLANS.md) and [CLD-01 procedure](cloud/labs/CLD-01/README.md), transferred from CLOUDS with source provenance on December 18. Operational implementation and commissioning records remain in CLOUDS. AWS, Azure, GCP and OCI only; primary Linux workstation and Windows endpoint. Terraform learning, OpenTofu production preference. Live cloud requires explicit approval. CLD-01 is prepared, not executed. Historical catalogue remains in Git history; use the new IDs going forward.

## Automation and software engineering

Execution boundary: primary Linux workstation Git, Docker, VS Code; dedicated automation platform conditional.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| AUTO-01 | Git branching and pull request validation | Scoped test record, expected vs actual result, limitations and cleanup |
| AUTO-02 | CI guardrails and secret detection | Scoped test record, expected vs actual result, limitations and cleanup |
| AUTO-03 | Ansible disposable guest configuration | Scoped test record, expected vs actual result, limitations and cleanup |
| AUTO-04 | Declarative infrastructure drift and rollback | Scoped test record, expected vs actual result, limitations and cleanup |
| AUTO-05 | API testing with Bruno | Scoped test record, expected vs actual result, limitations and cleanup |
| AUTO-06 | Database schema migration and restore | Scoped test record, expected vs actual result, limitations and cleanup |
| AUTO-07 | Health-check and alert automation | Scoped test record, expected vs actual result, limitations and cleanup |
| AUTO-08 | Reproducible lab provisioning and cleanup | Scoped test record, expected vs actual result, limitations and cleanup |
| AUTO-09 | Dependency and software supply-chain review, container SBOM and vulnerability scanning (primary Linux workstation/Windows endpoint) | Scoped test record, expected vs actual result, limitations and cleanup |

## AI engineering — BISHOP

Execution boundary: primary Linux workstation local development; model/runtime availability verified before tests.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| AI-01 | Local model resource benchmarking | Scoped test record, expected vs actual result, limitations and cleanup |
| AI-02 | Retrieval over sanitized documentation | Scoped test record, expected vs actual result, limitations and cleanup |
| AI-03 | Prompt injection and untrusted input evaluation | Scoped test record, expected vs actual result, limitations and cleanup |
| AI-04 | Least-privilege tool access | Scoped test record, expected vs actual result, limitations and cleanup |
| AI-05 | Human approval and audit logging | Scoped test record, expected vs actual result, limitations and cleanup |
| AI-06 | Provider routing and failure handling | Scoped test record, expected vs actual result, limitations and cleanup |
| AI-07 | Cloud emulator integration | Scoped test record, expected vs actual result, limitations and cleanup |
| AI-08 | Evaluation datasets and regression tests | Scoped test record, expected vs actual result, limitations and cleanup |

## Governance and resilience

Execution boundary: Tabletops and disposable restores now; independent backup design pending DRP.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| GRC-01 | Asset and dependency inventory | Scoped test record, expected vs actual result, limitations and cleanup |
| GRC-02 | NIST CSF and CIS IG1 evidence mapping | Scoped test record, expected vs actual result, limitations and cleanup |
| GRC-03 | Risk and change assessment | Scoped test record, expected vs actual result, limitations and cleanup |
| GRC-04 | Business impact analysis and RTO/RPO feasibility | Scoped test record, expected vs actual result, limitations and cleanup |
| GRC-05 | [Restic representative restore in sandbox](recovery-pilot.md) | Scoped test record, expected vs actual result, limitations and cleanup |
| GRC-06 | Backup integrity and mount guard validation | Scoped test record, expected vs actual result, limitations and cleanup |
| GRC-07 | Full environment recovery tabletop | Scoped test record, expected vs actual result, limitations and cleanup |
| GRC-08 | Recovery credential and key custody review | Scoped test record, expected vs actual result, limitations and cleanup |
| GRC-09 | Evidence publication review | Scoped test record, expected vs actual result, limitations and cleanup |

## Fabrication and embedded engineering — MAKER-01

Execution boundary: Design/simulation now; hardware work conditional on acquisition.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| MAKE-01 | CAD and printable design workflow | Scoped test record, expected vs actual result, limitations and cleanup |
| MAKE-02 | Print quality and material characterization | Scoped test record, expected vs actual result, limitations and cleanup |
| MAKE-03 | Raspberry Pi service hardening | Scoped test record, expected vs actual result, limitations and cleanup |
| MAKE-04 | Microcontroller sensor prototype | Scoped test record, expected vs actual result, limitations and cleanup |
| MAKE-05 | IoT network isolation | Scoped test record, expected vs actual result, limitations and cleanup |
| MAKE-06 | Robotics control simulation | Scoped test record, expected vs actual result, limitations and cleanup |
| MAKE-07 | Edge computer vision evaluation | Scoped test record, expected vs actual result, limitations and cleanup |
| MAKE-08 | Physical asset tracking prototype | Scoped test record, expected vs actual result, limitations and cleanup |

## Windows endpoint cross-cutting coverage

Use DS-09 for Defender, firewall, BitLocker, TPM, Secure Boot and least-privilege assurance; map evidence to GRC-02. Use INF-02 and GRC-05/06/08 for Windows recovery rehearsal subject to DRP approval; do not duplicate reusable Windows provisioning being migrated from retired Project Hermes to Windows endpoint. Use INF-04 for Docker Desktop validation where applicable. Keep telemetry synthetic and forensic evidence disposable; no live malware on Windows endpoint.

## Source and scope notes

COC phases 1–10 inform infrastructure, networking, telemetry, recovery and identity labs. Original planned phases 11–25 inform detection, visualization, intelligence, response, SOAR, endpoint management, DFIR, purple team, integration, network and cloud work. Dedicated VPS VPN, attack maps and additional platforms are optional research, not deployment requirements. Shared homelab services and centralized SOC/security belong to [shared-services platform acceptance](shared-services-host-scope.md), not an adversary target. Velociraptor, MISP, TheHive and similar tools require a distinct need and license review before adoption.

## Implementation-focused redesigns

See [redesigned COC labs](redesigned-labs.md) for system-specific implementation and validation, including primary Linux workstation YubiKey authentication. These cross-cutting projects may satisfy multiple catalogue entries; do not count overlapping work twice.

## Execution priority

This catalogue is retained as a reference library. The [engineering workstreams](engineering-workstreams.md) guide selection and consolidation. Cross-reference overlapping IDs without duplicating implementations or evidence.

## AI-assisted SOC integration target (2026-12-17)

See [AI-assisted SOC](ai-assisted-soc.md) for the existing-ID mapping and acceptance gates. This is an integration target, not an additional counted exercise. Synthetic telemetry and manual analysis first; use only license-cleared local inference and non-privileged tools. ARES detection/capstone validation remains deferred.

## December 18 scoped endpoint and orchestration update

The Windows endpoint baseline records observed tooling, Docker and controlled Sysmon/Wazuh monitoring validation. Reuse relevant INF and SOC evidence; no automatic lab completion or new IDs. A separate WSL Linux distribution is not necessary for the endpoint's current role; INF-09 remains an optional learning exercise, not a commissioning blocker. [Kestra Core OSS assessment](automation-platform.md) is the selected dedicated automation platform after commissioning; no deployed workflows. AI SOC and BISHOP integration remain separately gated.

## Resident automation labs

[21 resident automation sub-labs](resident-automation-labs.md) are maintained here, not in hardware repositories. They extend the existing reference catalogue without changing its 95 reference IDs. Live execution belongs on the dedicated automation platform after commissioning. BISHOP is the owner-developed DARKSTAR AI. The Linux base for the automation platform is selected; the shared-services platform's final operating system remains subject to commissioning review.

## primary Linux workstation security hardening integration (December 19)

Use the [integrated primary Linux workstation security validation plan](linux-workstation-hardening-labs.md) and [Phase 1 discovery procedure](linux-workstation-security-discovery.md) before the first read-only status capture. Overlapping catalogue IDs are cross-referenced; subsequent exercises remain gated by actual observations, approval, recovery and scope. No new reference labs or completion claims; formal live GRC audits remain deferred.
