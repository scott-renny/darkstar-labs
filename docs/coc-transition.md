# COC inheritance register

Source: [retired COC repository](https://github.com/scott-renny/cyber-operations-center-engineering-program). Preserve its original identity and records. On December 31, 2026 the owner approved migration of relevant lab plans into DARKSTAR, optimized for demonstrable practical engineering and learning. This reconciles all 27 historical roadmap entries (including 8.5) and all 12 planned campaigns at the planning level, not every underlying file, procedure or runtime. Sources pinned to retirement history: [roadmap](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/b65c7bcd4e8455432ee42a668fd46fef7c0be0b8/ROADMAP.md), [campaign index](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/b65c7bcd4e8455432ee42a668fd46fef7c0be0b8/campaigns/README.md), [Phase 10](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/b65c7bcd4e8455432ee42a668fd46fef7c0be0b8/phases/phase-10-identity-services/README.md).

Use [existing reference catalogue](lab-catalogue.md), [redesigned implementation labs](redesigned-labs.md), and [prioritized practical builds](engineering-workstreams.md#practical-build-sequence--december-31-2026). Historical statuses reflect COC at retirement, not current DARKSTAR acceptance. No new lab IDs, deployments, or completion claims. Existing evidence, rather than repeating production hardening, should support the learning portfolio.

## Phase crosswalk

| COC phase | Original subject | Historical status | DARKSTAR disposition / practical outcome | Existing references |
|---|---|---|---|---|
| 00 | Program governance | Complete | Preserve; apply only relevant controls and risks to each build | DS-12; GRC-01/02/03/09 |
| 01 | Foundation / clean-slate rebuild | Complete | Preserve; reusable disposable Linux guest provisioning, not production wipe | INF-01/02/03; AUTO-03/08 |
| 02 | Base hardening and operations portal | Complete | Reuse current system evidence; validate guest baseline and right-sized observability | DS-02/08; INF-01/07 |
| 03 | Container platform and service management | Complete | Modernize via disposable Compose application lifecycle, supply-chain test and rollback; HOST migration separate | DS-03; INF-04; AUTO-09 |
| 04 | Core network and security services | Complete | Virtual DNS/DHCP, routing, segmentation, traffic and firewall validation; physical network separate | DS-04/05; NET-01/02/03/04/05/06; SOC-03/06 |
| 05 | Backup and recovery | Complete | Synthetic restore, integrity and measured recovery; independent operational backup still unverified | DS-06; INF-02/06; GRC-04/05/06/08 |
| 06 | NET-WATCH | Complete | Preserve historical implementation; NOSTROMO bounded feasibility and validation only if useful | DS-07; NET-07 |
| 07 | Telemetry backbone | Complete | Reuse Wazuh evidence; local event replay and capacity comparison; no duplicate monitoring stack | DS-08; INF-07; SOC-01/04/05 |
| 08 | Endpoint engineering | Complete | Reuse current endpoint evidence; guest-based Windows/Linux diagnosis and role-specific controls | DS-01/09; INF-08/09/10; SOC-02 |
| 8.5 | Linux Mint workstation migration | Blocked | primary Linux workstation commissioned within recorded scope; reconcile outstanding legacy data/retirement separately | DS-02/09; INF-01/02 |
| 09 | Nextcloud | Complete | Disposable service/data restoration; live planned shared-services platform migration gated independently | DS-10; INF-04/06; AUTO-06 |
| 10 | Identity services | In progress | First practical build: isolated primary Linux workstation Windows AD identity engineering; Kali validation separately gated | DS-11; INF-03; NET-02/05; SOC-02/06; ARES-01–09 (deferred) |
| 11 | Detection engineering | Planned | Versioned synthetic detection fixtures, regression and false-positive analysis | SOC-02/03/06; AUTO-02 |
| 12 | Attack map | Planned | Optional synthetic event visualization; no separate live attack map deployment | SOC-08 |
| 13 | Threat intelligence | Planned | Enrichment using curated public or synthetic indicators; MISP only if justified | SOC-07; AUTO-05 |
| 14 | Incident response | Planned | Synthetic case investigation design; full workflow and tabletop deferred | SOC-09; DFIR-08 |
| 15 | SOAR platform | Planned | Offline workflow and failure tests first; existing Kestra selection; live orchestration deferred | AUTO-05/07/09; SOC-09 |
| 16 | Endpoint management | Planned | Reusable disposable guest configuration, compliance and drift; avoid duplicating live hardening | DS-09; AUTO-03/04; INF-08 |
| 17 | Digital forensics | Planned | Retain training images, verification, timeline and reporting; deferred until owner resumes | DFIR-01–08 |
| 18 | Velociraptor deployment | Planned | Evaluate on disposable images only when DFIR resumed and distinct benefit established; no agent rollout | DFIR-02/03/04/08 |
| 19 | Purple team operations | Planned | Retain exercise goals for dedicated ARES; training/Network+ and separate authorization required | ARES-04/05/06/08/09 |
| 20 | Security operations | Planned | Local synthetic SOC analyst workspace; reuse existing monitoring and manual analysis first | SOC-01–09; AI-03/05/08 (optional) |
| 21 | Integration validation | Planned | Use repeatable integrated acceptance tests and evidence across projects; no duplicate project count | AUTO-08; SOC-06; GRC-03 |
| 22 | Omada network upgrade | Planned | Replace hardware-first plan with virtual segmentation; hardware conditional on demonstrated need | NET-05; DS-05 |
| 23 | Cloud laboratory | Planned | Existing 18-module curriculum; emulator and local IaC first; live cloud separately approved | CLD-01–18 |
| 24 | VPS VPN infrastructure | Planned | Compare existing remote-access architecture and offline tunnel design only if useful; no VPS purchase or exposure | NET-06; DS-04 |
| 25 | Media services platform | Planned | Reuse DARKSTAR-MEDIA engineering, bounded app and restore tests; planned shared-services platform deployment separate | DS-03; INF-04; AUTO-06/09 |

## Campaign crosswalk

All original campaigns were planned. Their benign defensive equivalents can be considered as bounded lab exercises, subject to ordinary approval and isolation; original adversary-emulation work remains gated. No campaign is recorded as executed.

| COC campaign | DARKSTAR disposition | Existing references |
|---|---|---|
| Container Misconfiguration Validation | Disposable container configuration, health and negative tests | INF-04; AUTO-09 |
| Network Detection Validation | Offline packet fixtures and expected/observed sensor signals | NET-03; SOC-03/06 |
| Backup Resilience Exercise | Synthetic restore and checksum comparison; no production disruption | DS-06; GRC-05/06 |
| Endpoint Detection Validation | Benign Windows guest audit events and local log checks | SOC-02/06; DS-11 |
| Identity Attack-Path Exercise | Retain Kali-based controlled exercise objective under explicit adversary gate; defensive AD build first | DS-11; ARES-04/06 (deferred) |
| Detection-Engineering Regression | Versioned synthetic fixtures and repeatable positive/negative regression tests | SOC-06; AUTO-02 |
| Threat-Intelligence Enrichment Exercise | Curated local indicators; manual enrichment before tooling | SOC-07; AUTO-05 |
| Incident-Response Coordination Exercise | Retain case workflow; deferred until resumed by owner | SOC-09; DFIR-08 |
| SOAR Failure Injection | Offline synthetic workflow test with manual override and rejection path; runtime separate | AUTO-07/09; SOC-09 (deferred) |
| Forensic Readiness Exercise | Disposable image acquisition, hashing and timeline; deferred | DFIR-01/02/04 |
| Purple-Team Campaign | Preserve scenario and detection objectives; deferred under ARES gate | ARES-06/08/09 |
| Cloud Control Validation | Local test plans and policy tests; live isolated account and cost approval required | CLD-11/12/13; GRC-02 |

Keep historic runbooks, playbooks, templates and ADRs 001–012 as references; individual procedures require relevance, source, changes, validation and residual-risk review before use. Do not copy private data into public repositories. DARKSTAR-NET is the successor to OLYMPUS. [NOSTROMO](https://github.com/scott-renny/darkstar-nostromo) succeeds NET-WATCH; no automatic redeployment. The original adversary campaigns retain authorization, rules of engagement, isolation, telemetry, stop/cleanup and recovery prerequisites; dedicated ARES remains deferred. Tabletop and DFIR deferrals remain intact. Independent backup restoration is not verified.

## December 19 transition decision

All legacy COC dashboards are intended for controlled retirement and refresh/modernization under DARKSTAR SYSTEMS. Preserve source, data, configuration and historical evidence; do not repair legacy sync or branding during unrelated maintenance. Shutdown, migration and replacement acceptance are separate decisions, not claimed complete. The Phase 4 Suricata Wi-Fi deferral was resolved on Atlas Ethernet; household-wide DNS remains unchanged. [Scoped evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md).
