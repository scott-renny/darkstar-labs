# Planned lab catalogue

All entries below are proposed exercises, not completed deployments. Select one at a time by need and available resources. Historical COC outcomes are referenced in [inheritance register](coc-transition.md). New exercises reflect MAIN-01 KVM/Docker, Floci, existing toolkits, cloud learning and approved future systems. No new purchases or live cloud spend are authorized.

Before each lab define objective, prerequisites, authorized scope, resource ceiling, isolation, expected positive and negative tests, rollback and evidence. Use synthetic data and disposable guests; default libvirt NAT is not an isolated adversary range. Never expose vulnerable services to household networks or the internet. ARES offensive exercises remain deferred. Verify licenses and current capabilities before selecting tools. Record results in the owning project and link here; do not duplicate evidence.

## Infrastructure and platform

Execution boundary: MAIN-01 disposable KVM guests; Atlas read-only checks.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| INF-01 | Linux baseline and patch rollback | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-02 | Secure Boot and encrypted recovery rehearsal | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-03 | KVM guest provisioning and isolated networking | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-04 | Docker health, upgrade and rollback | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-05 | Private HTTPS and certificate trust | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-06 | Nextcloud disposable restore and antivirus failure recovery | Scoped test record, expected vs actual result, limitations and cleanup |
| INF-07 | Service monitoring and capacity baseline | Scoped test record, expected vs actual result, limitations and cleanup |

## Networking — DARKSTAR-NET

Execution boundary: MAIN-01 isolated virtual networks; physical changes conditional.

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

Execution boundary: Synthetic logs now; ARES for adversary exercises.

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| SOC-01 | Wazuh agent health and synthetic alert triage | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-02 | Sysmon and Windows event analysis | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-03 | Zeek and Suricata offline PCAP analysis | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-04 | Prometheus and Grafana health metrics | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-05 | Graylog pipeline and retention evaluation | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-06 | Detection rule validation and false positives | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-07 | Threat intelligence enrichment with public indicators | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-08 | Attack visualization using synthetic events | Scoped test record, expected vs actual result, limitations and cleanup |
| SOC-09 | Incident case workflow and SOAR manual override | Scoped test record, expected vs actual result, limitations and cleanup |

## Identity and adversary validation — ARES

Execution boundary: Deferred until training and Network+; isolated independent Proxmox hosts.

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
| DFIR-04 | Timeline reconstruction | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-05 | Malware investigation using benign simulators or approved training artifacts | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-06 | Ransomware tabletop | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-07 | Backup compromise tabletop | Scoped test record, expected vs actual result, limitations and cleanup |
| DFIR-08 | Incident reporting and lessons learned | Scoped test record, expected vs actual result, limitations and cleanup |

## Cloud engineering — DARKSTAR-CLOUDS

Execution boundary: MAIN-01 Floci for local learning and lab work, LT-01 SSH tunnel; live cloud only with approved budget. Record emulator and live-provider evidence separately in [DARKSTAR-CLOUDS](https://github.com/scott-renny/darkstar-clouds).

| ID | Planned lab | Acceptance evidence |
|---|---|---|
| CLD-01 | AWS IAM and storage policy concepts | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-02 | Azure Blob and resource lifecycle | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-03 | GCP storage and project lifecycle | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-04 | OCI storage and namespace lifecycle | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-05 | Multi-cloud API contract comparison | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-06 | Infrastructure as code with Terraform or OpenTofu evaluation | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-07 | Serverless and event-driven local prototypes | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-08 | Cloud logging and cost controls | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-09 | Cloud account compromise tabletop | Scoped test record, expected vs actual result, limitations and cleanup |
| CLD-10 | Live cloud scoped validation with teardown | Scoped test record, expected vs actual result, limitations and cleanup |

## Automation and software engineering

Execution boundary: MAIN-01 Git, Docker, VS Code; AUTO-01 conditional.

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
| AUTO-09 | Dependency and software supply-chain review | Scoped test record, expected vs actual result, limitations and cleanup |

## AI engineering — BISHOP

Execution boundary: MAIN-01 local development; model/runtime availability verified before tests.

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
| GRC-05 | Restic representative restore in sandbox | Scoped test record, expected vs actual result, limitations and cleanup |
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

## Source and scope notes

COC phases 1–10 inform infrastructure, networking, telemetry, recovery and identity labs. Original planned phases 11–25 inform detection, visualization, intelligence, response, SOAR, endpoint management, DFIR, purple team, integration, network and cloud work. Dedicated VPS VPN, attack maps and additional platforms are optional research, not deployment requirements. Media services belong to HOST-01 acceptance, not an adversary target. Velociraptor, MISP, TheHive and similar tools require a distinct need and license review before adoption.

## Implementation-focused redesigns

See [redesigned COC labs](redesigned-labs.md) for system-specific implementation and validation, including MAIN-01 YubiKey authentication. These cross-cutting projects may satisfy multiple catalogue entries; do not count overlapping work twice.
