# MAIN-01 security hardening — integrated lab validation plan

**Prepared:** 2026-12-19 · **Status:** planning / Phase 1 scoped discovery steps 1–9 observed; local rollback rehearsal passed (scoped); first workstation-local log collection applied and passed local checks; temporary local audit positive/negative test and cleanup passed; central positive alert receipt passed (scoped); initial risk-based runtime policy passed local checks; persistent configuration passed scoped checks without reload; three actual keyed policy-change events and volume snapshot observed, all three correlated to exact manager alerts; ClamAV package simulation/compatibility observed, verified archive staging and masked install passed; restricted scanner configuration and initial DB verification passed, runtime trial prepared; retention sufficiency, boot and independent recovery gates pending. This is an integration of existing lab references, not a new lab, new platform or completed assessment. Catalogue remains 95 reference IDs and 12 workstreams.

## Purpose and ownership

Develop a risk-based workstation security baseline with repeatable evidence while preserving engineering, remote administration, virtualization, local cloud learning and AI functionality. Apply the existing [engineering workstreams](engineering-workstreams.md), [reference catalogue](lab-catalogue.md) and [redesigned labs](redesigned-labs.md). MAIN-01 owns its operational implementation, exact configuration, commissioning and acceptance records; DARKSTAR-LABS owns exercise procedures and sanitized validation evidence; private DARKSTAR-GRC owns risks, controls, exceptions, changes, evidence, decisions, recovery and formal assurance. Link to records rather than copying them. Use [MAIN-01 security baseline](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/configuration/hardening.md), [acceptance matrix](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/testing/test-plan.md) and [commissioning journal](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/build/commissioning-journal.md) as existing historical evidence, not fresh effectiveness claims.

**Start here:** [Phase 1 read-only discovery runbook](main-01-security-discovery.md). Before audit/log-collection work, use [local rollback preparation](main-01-audit-rollback-preparation.md), then the [workstation-local Wazuh audit collection procedure](main-01-wazuh-audit-collection.md) and the [initial audit baseline](main-01-audit-baseline.md). Each subsequent phase requires a reviewed change/test procedure based on actual system observations, acceptance criteria, scope, compatibility, recovery and owner approval as applicable; the plans below deliberately do not pre-authorize commands or installations.

## Boundaries and stop conditions

- Perform safe operational discovery from the authorized administration workstation. Practice disruption, patch rollback, blocked access, adversarial simulation and forensic handling using disposable, isolated test environments; NAT alone is not an adversary isolation boundary. No live malware, scans outside approved devices, destructive production exercises, or unauthorized exposure.
- Retain the existing [ARES gate](https://github.com/scott-renny/darkstar-ares) (class completion and Network+). This project does not activate ARES, NetBird, HOST-01 or AUTO-01 deployment, AI SOC reporting or cloud spending.
- Require a pre-change baseline, configuration copy and a tested rollback appropriate to the change. For remote access changes verify physical recovery readiness, keep an existing session and validate an independent authorized session and required application paths before removing rollback protection. No reboot without a confirmed unlock/recovery path. High-impact changes require independent recovery readiness per private DRP; a local snapshot is not independent backup.
- Avoid competing sensors/scanners, broad audit collection, real credentials in fixtures, unrestricted Docker or elevated runtime access, and destructive automated response. New products require source/license/support/compatibility and resource assessment, authorized scope, and observed benefit.
- Set resource ceilings before each test (CPU, memory, disk/log volume, network, duration and impact to daily workloads); compare against observed pre-change usage, abort if service or access health degrades, disk/log capacity is threatened, or test scope expands. Do not publish real network addresses, key fingerprints, raw logs, private claims or exploitable findings.
- Formal live GRC audits remain deferred until after Christmas. Operational check results are scoped engineering evidence; no automatic formal control closure, standards conformity, or certification.

## Work package and acceptance crosswalk

| Phase | Existing reference IDs (reuse only) | Supporting exercise and acceptance evidence |
|---|---|---|
| 1. Discovery and recovery readiness | DS-02, DS-09, INF-01, INF-02, INF-07, NET-04, NET-06, SOC-01, GRC-01/03/04/08/09 | Execute the read-only discovery runbook; compare recorded and observed platform and services; record unknowns, recovery dependencies and deviations. Historical commissioning evidence is reused. |
| 2. Access and firewall | DS-01 (conditional), DS-02, DS-09, NET-02/03/04/06, GRC-03 | Document effective access policy, permitted and denied tests, approved forwarding, actual IPv4/IPv6 and workload bindings; demonstrate rollback in an isolated equivalent before approved remote changes. |
| 3. OS hardening | DS-02, DS-09, INF-01/02, AUTO-03 (disposable guest), GRC-02/03 | Review applicable CIS Linux Mint guidance; validate chosen hardening changes against baseline and workloads; exercise patch/config rollback in a test guest, record exclusions and impact. |
| 4. Logging and SOC | DS-08, DS-09, INF-07, SOC-01/06, AUTO-07 (future automation), GRC-02/03 | Validate targeted audit, FIM, log collection, manager-delivered alert and integrity, retention and service health; monitor lost events and volume. |
| 5. Endpoint and malware protection | DS-09, SOC-01/06/07, DFIR-05, AUTO-09, GRC-03 | Map EDR coverage, evaluate genuine gaps, validate scanner/IOC detection in controlled benign tests with clean negative controls and manager alerts; assess resource impact and false positives. |
| 6. IDS and response | DS-08/09, NET-03/04, SOC-03/06/07/09, DFIR-01/05/06/08 | Analyze authorized offline synthetic PCAP; test alert correlation and analyst-run response tabletop; conditional passive local IDS only after visibility/performance need is proved; no live inline IPS or automated containment. |
| 7. Workload and software supply chain | INF-03/04/05, AUTO-01/02/03/04/09, AI-01/03/04/05/06/08 (bounded only), DS-02/09 | Verify guest and container boundaries, image provenance, dependency and policy checks, service permissions and AI data protection in synthetic/local tests. Workload changes require separate acceptance. |
| 8. Policy and governance | DS-12, GRC-01/02/03/09, AUTO-01/02/04/07/09 | Link validated evidence to existing register IDs; policy-as-code positive and negative tests on synthetic inputs; propose drift detection without deploying orchestration. |
| 9. Acceptance and resilience | DS-02/06/09/12, INF-01/02/04/07, GRC-04–09, SOC-01/06/09 | Compare like-for-like pre/post benchmark checks; repeat approved positive and negative tests; validate workload, monitoring and reboot persistence only when recovery gated; use existing [recovery pilot](recovery-pilot.md) for sandbox restoration. |

Related references are reused only when their individual learning objectives and acceptance criteria are actually met. This is not a completion checklist or credit for every ID. CLD-01 tooling and cloud-module outcomes remain separate [cloud lab specifications](cloud/LAB-PLANS.md); reusing Floci availability evidence does not complete any provider module. GRC-05/06/07 and DS-06 require distinct recovery evidence, not a service restart. DS-01 remains subject to existing hardware-key recovery requirements; do not impose mandatory authentication based on this plan.

## Phase-specific exercise specifications

### Phase 1 · Read-only discovery (prepared)
**Objective:** Obtain a live system and service-health observation without reconfiguration. Identify current vs recorded security state and prerequisites for later changes. Use the linked runbook and its individual acceptance table. Follow with scoped read-only account/access, effective packet-filtering, package-source, log, security posture and recovery reviews once the initial evidence has been reviewed. The first block is not a comprehensive audit or passing result. Preserve previous benchmark policy/version/check IDs and capture a fresh comparable score in a separate approved assessment. Stop if wrong host, unexpected security failure or remote connectivity instability.

### Phase 2 · Access and firewall (planned)
**Procedure design:** Inspect effective OpenSSH settings for approved connection context, account/permission scope, approved overlay policy, rule families and hook ordering, Docker publication and libvirt networks; do not change them during discovery. Build a private rule matrix with direction, interface, source/destination, protocol, action, justification, test and rollback. Test equivalent rules in an isolated guest; compare one permitted path and one denied path with controlled, owner-approved probes from appropriate endpoints. Preserve intended local forwarding. Hardware-backed identity is a separate conditional decision following DS-01.  
**Accept:** approved session and required tunnels succeed; unauthorized path fails for the expected reason; actual bindings and routing align with policy; rollback restores authorized paths in the isolated test; post-change health and owner authorization recorded. A timeout alone does not identify which control denied access. No blanket outbound restrictions or firewall reset.

### Phase 3 · Linux hardening and patch management (planned)
**Procedure design:** Review role-appropriate controls using the CIS Linux Mint 22 Benchmark; retain the previous Wazuh policy separately for a comparable baseline. Assess package trust and update execution, permissions, kernel/security settings, service confinement, scheduled tasks and unnecessary listeners. Rehearse compatible changes in a disposable guest, capture config before/after, validate syntax and workload tests, and apply one approved host change at a time.  
**Accept:** selected controls pass their individual checks; justified nonapplicability/false positives/exceptions reviewed privately; rollback and required workload functionality documented. Secure Boot, graphics, encryption and virtualization must remain functional. Patch availability is not proof of vulnerability absence.

### Phase 4 · Endpoint logging and detection (planned)
**Procedure design:** Review installed agent/manager compatibility, existing FIM, log paths, permissions, audit settings and retention. Use scoped benign fixtures and narrowly targeted test rules in a disposable environment; validate local event, agent collection, authorized transport, manager ingestion and finding (with timestamps, source and expected rule). Verify an unaffected control event and tune noisy results. Measure loss/backlog and retention; avoid logging credentials or bulk command arguments.  
**Accept:** expected fixture correlated at the manager, negative fixture handled as expected, no unexplained loss or excessive resource/log impact, monitoring and configuration persist within the approved test scope. Local logging alone does not prove central detection.

### Phase 5 · Endpoint coverage and malware defense (compatibility observed; archive staging, masked install, restricted configuration and DB verification passed; runtime activation prepared)
**Procedure design:** Follow the [ClamAV endpoint protection preflight](main-01-clamav-preflight.md) before any package changes. Inventory existing capabilities before introducing another agent. Build a coverage matrix for process, privilege, persistence, file integrity and suspicious configuration signals; mark each as supported, configured, tested or gap. Assess a distinct signature-scanning capability (ClamAV is the initial candidate), verified package source, update readiness, log integration and resource budget. If approved, use the harmless industry-standard EICAR test file in a designated temporary test location, not a synchronized directory; perform a clean benign control test, validate local and manager alert, and remove test artifacts. Start notification-only; never introduce actual malicious samples. Additional runtime instrumentation or YARA-family scanning requires a distinct documented gap, current license/compatibility validation and separate acceptance.  
**Accept:** expected EICAR finding and clean test outcome, tested signature freshness and scanner permissions, appropriate central event, documented scan scope/limitations and performance. Coverage and response tests remain distinct; no automatic quarantine or deletion of real files.

### Phase 6 · Passive IDS and incident response (planned)
**Procedure design:** Use a synthetic or approved offline PCAP (no raw private captures in public Git); inspect packet visibility and expected detection against version-matched rules. Compare expected alerts with clean traffic, rule versions, capture/drop statistics and observed workload impact. Verify log delivery to the authorized manager if a sensor is in scope. Walk through triage, evidence preservation, manual containment decision, recovery and lessons learned using synthetic incident evidence. Existing centralized sensors do not prove workstation visibility.  
**Accept:** test alert matched the intended rule; clean test reviewed; capture limitations, measured packet loss and resource budget documented; manager-side evidence where applicable; tabletop decision and approval trail preserved. Inline prevention, active blocking and real malware are excluded.

### Phase 7 · Workload security and supply chain (planned)
**Procedure design:** Check container privileges, capability and mount scope, security profiles, network publication, logging and content digest without exposing environment secrets; validate required service health. In an isolated disposable VM, test authorized guest network paths and a denied path using synthetic services, then remove test resources. Evaluate one verified on-demand SBOM/dependency/image scanner if justified; use synthetic secret and policy fixtures, not real credentials, and record scanner database date, artifact digest and vendor-confirmed exposure. Validate AI service permissions, local-only sensitive data handling, model licensing/provenance, resource use and synthetic prompt injection/human approval policy; no external private telemetry or BISHOP integration.  
**Accept:** workload continuity, intended access and denial, artifact provenance and reproducible findings, positive/negative policy tests, clean teardown, and bounded synthetic AI tests. Do not grant excess privilege just to make a test pass.

### Phase 8 · Policy-as-code and continuous compliance (planned)
**Procedure design:** Reuse the existing policy tooling and CI guardrails. Define a minimal sanitized configuration fixture, a deliberately noncompliant fixture and an explicit expected outcome; exercise allow and deny, test repeatability and document limitations. Correlate control evidence with the private authoritative risk/change/control/evidence records. Document remediation owners, applicability/exception rationale and review date.  
**Accept:** deterministic expected allow/deny decisions, reproducibility, control ownership and evidence traceability; no automatic risk acceptance, no deployed drift platform or live orchestration.

### Phase 9 · Acceptance and recovery (planned)
**Procedure design:** Repeat the same scoped checks and benchmark version as before; assess Mint-specific checks independently. Repeat authorized workloads, access and denial, central event delivery, and approved boot persistence tests after verified recovery readiness. Follow the [existing recovery pilot](recovery-pilot.md) for synthetic restore, not production backup; actual independent restore needs the approved DRP and separate measured evidence. Review risks and exceptions; no formal assurance claim during the existing audit hold.  
**Accept:** expected versus observed tests, comparable before/after results, justified residual limitations, restore evidence where applicable and approved operational handover. Report partial or deferred results honestly.

## Evidence and completion convention

For each scoped observation or test, retain one authoritative result and link related IDs rather than duplicating data. Keep operational evidence in the owning system/private GRC; store only sanitized lab artifacts and pointers here. Sample record:

| Field | Entry |
|---|---|
| Reference IDs and phase | Existing IDs; which individual requirement is tested |
| Date/time and scope | UTC or explicit offset; environment; owner-approved boundary |
| Prerequisites and resource ceiling | Recovery, isolation, version/provenance, duration, stop condition |
| Observation or test ID | Unique within this work package, not a new counted lab |
| Expected vs actual | Include negative and positive tests, state, rule family or finding ID where safe |
| Evidence and integrity | Sanitized artifact/pinned owner record; private evidence ID/hash where appropriate |
| Result | Planned / observed / passed (scoped) / failed / deferred / not applicable |
| Cleanup and rollback | What was restored/deleted; impact; remaining dependency |
| Review | Owner, risk/exception reference if applicable, next review or action |

A lab is complete only after its own defined prerequisites and positive/negative acceptance, cleanup and evidence are satisfied. One operational observation can inform several existing IDs but cannot substitute for missing exercises. Track documented, configured, validated, operational and formally assessed distinctly.

## Official upstream references for review

- [CIS Linux Mint benchmark](https://www.cisecurity.org/benchmark/linux_mint) · [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) · [NIST CSF 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)
- [ISO/IEC 27001](https://www.iso.org/standard/27001), [2024 amendment](https://www.iso.org/standard/88435.html), [ISO/IEC 27002](https://www.iso.org/standard/75652.html) — use authorized full standards for normative mapping; no certification claim.
- [MITRE ATT&CK version history](https://attack.mitre.org/resources/versions/) · [NIST incident response SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [Version-specific Wazuh audit integration](https://documentation.wazuh.com/4.14/user-manual/capabilities/system-calls-monitoring/audit-configuration.html) · [ClamAV integration](https://documentation.wazuh.com/4.14/user-manual/capabilities/malware-detection/clam-av-logs-collection.html) · [Vulnerability compatibility](https://documentation.wazuh.com/4.14/user-manual/capabilities/vulnerability-detection/how-it-works.html#compatibility-matrix)
- [Docker packet filtering](https://docs.docker.com/engine/network/packet-filtering-firewalls/) · [Overlay netfilter modes](https://tailscale.com/docs/reference/netfilter-modes) · [libvirt network format](https://libvirt.org/formatnetwork.html)
- [ClamAV on-access](https://docs.clamav.net/manual/OnAccess.html) · [Ollama API authentication](https://docs.ollama.com/api/authentication)

Reconfirm installed versions, maintenance, license and package availability before implementing changes. References establish guidance; they do not establish control effectiveness on the workstation.
