# Engineering workstreams and priorities

Approved consolidation direction, 2026-12-16. The existing [lab catalogue](lab-catalogue.md) is a reference library, not a mandatory checklist. [Cloud curriculum](cloud/LAB-CURRICULUM.md), [lab tracker](cloud/LAB-PLANS.md) and [CLD-01 procedure](cloud/labs/CLD-01/README.md) are the authoritative cloud module register and procedures, transferred from CLOUDS with pinned source provenance on December 18. DARKSTAR-LABS owns lab definitions, procedures, validation and sanitized evidence. Cloud implementation artifacts remain in CLOUDS. No new repositories, hardware or spending authorized.

| Workstream | Reference exercises | Priority / gate |
|---|---|---|
| Workstation engineering | INF-01–10; DS-09; primary workstation / Windows endpoint commissioning | Essential: finish outstanding scoped tasks |
| Network engineering | NET-01–07; CLD-05 | Essential / career: Network+ aligned; physical changes approved separately |
| Multi-cloud foundations | CLD-01–04 | Career: tooling, storage, identity, secrets |
| Multi-cloud infrastructure | CLD-05–07, CLD-11 | Career: Terraform, networking, compute, databases |
| Cloud application engineering | CLD-08–10 | Career / advanced: extend existing ticket application where appropriate |
| Security operations | SOC-01–09; CLD-13–14 | Career: synthetic telemetry first |
| DevSecOps and automation | automation platform–09; CLD-11–12 | Career: reusable validation and automation; Kestra Core OSS selected; private automation repository foundation with offline starter tests, runtime not deployed |
| Disaster recovery | GRC-04–08; CLD-16; INF-02/06 | Essential: design direction documented; [synthetic recovery pilot](recovery-pilot.md); capacity, independent restore and authorized deployment before migration |
| Digital forensics | DFIR-01–08 | Career: disposable evidence and USB-02 |
| Adversary simulation | ARES-01–09 | Advanced: deferred until classes and Network+ complete |
| AI engineering | AI-01–08; CLD-18 | Career / advanced: Azure AI aligned; bounded local experiments |
| Fabrication and IoT | MAKE-01–08 | Optional: design now, hardware conditional |

Cross-cutting governance: GRC-01–03/09 and CLD-15/17 apply to relevant workstreams; do not create duplicate projects. Formal live GRC audits remain deferred until after Christmas. Preserve existing media, NOSTROMO and other application projects in their owning repositories; this is a lab consolidation, not a replacement project inventory.

## Catalogue count and Windows endpoint scope

95 reference labs: 77 non-cloud entries plus 18 cloud modules, across the existing 12 workstreams. Redesigned DS projects and cloud capstones are overlapping integration targets, not additional reference labs. Windows endpoint diagnostics, WSL2 and isolated application testing are INF-08–10; other Windows exercises reuse existing IDs. Preserve school readiness and existing customization.

Current completion and evidence status is maintained in the [reference lab completion register](lab-completion-register.md). Workstreams remain an execution guide, not a second denominator.

## Execution rules

- Essential: required for existing infrastructure or recovery. Career: directly relevant to certifications or employment. Advanced: dependent on foundations. Optional: exploratory, only when justified.
- Select a small number of deliverables each session across workstreams; finish and verify before adding scope. No rigid weekend quota.
- Reuse existing evidence and combine overlapping exercises into one implementation. Cross-reference IDs rather than counting the same evidence twice.
- Compare all four cloud providers where applicable; repeat only where the provider difference or learning objective warrants it. Unsupported emulator behavior is documented, not passed. Live deployments require explicit approval.
- Terraform is the approved learning exception; OpenTofu preferred for production. KISS, FOSS, synthetic data, least privilege, near-zero recurring costs.
- Record objective, relevant lab IDs, certification relevance, acceptance criteria, evidence, limitations and cleanup in DARKSTAR-LABS; link to operational artifacts in the owning system repository. Update public portfolio only for meaningful, verified outcomes; keep operational GRC evidence private.
- The six cloud capstones are integration targets, not six mandatory new platforms. Reuse deliverables from earlier exercises.

## Next session — December 19–20

Review current blockers and choose a mix of essential infrastructure work and career-aligned cloud/lab exercises. CLD-01 tooling audit is ready; DRP planning and existing system maintenance remain candidates. No runtime work is claimed here.

## Cross-workstream integration — AI-assisted SOC (2026-12-17)

Use the [integration plan](ai-assisted-soc.md) to combine SOC-01/02/03/06/07/09, AUTO-05/07/09, AI-01/03/04/05/08, DFIR-08 and GRC-03 into one synthetic case exercise. Later ARES-06/08/09 validation follows the existing class and Network+ gate. Keep deterministic triage authoritative and compare optional local AI against the manual baseline. No added reference labs (95) or workstreams (12); no new deployment, hardware or spending.

## December 18 follow-up

Windows endpoint scoped engineering evidence is recorded in its baseline: updates, Docker, development tools, private overlay monitoring and controlled Wazuh alert delivery. Reuse evidence for INF-08–10, DS-09 and SOC-01/02 where applicable; do not mark unrelated lab acceptance complete. The [orchestration assessment](automation-platform.md) records Kestra Core OSS as selected for new and modernized workflows; patch automation follows commissioning. The AI SOC is a planned whole-environment capability reporting to BISHOP (in development), within the planned shared-services platform's centralized SOC; exact product, resources and rollout undecided. Retain the synthetic-first acceptance gates and existing 95 labs / 12 workstreams.

## Automation integration — repository overlap assessment (December 18)

Consolidate five practical projects within the existing 95 reference labs and 12 workstreams, without new IDs. The dedicated automation platform owns orchestration and evidence correlation; each specialist project retains its code, operational validation and authoritative service state; lab validation and evidence belong in DARKSTAR-LABS. Review differentiated learning outcomes instead of recreating existing tools.

| Sequence | Integration deliverable | Reuse existing lab references |
|---|---|---|
| 1 | Read-only cross-platform health and availability, including missing/stale evidence and bounded failure handling | AUTO-05/07, INF-04/05/07, SOC-01/04, GRC-01 |
| 2 | Patch assessment, then explicit canary approval and verified maintenance | INF-01/08, AUTO-03/04/07, GRC-03 |
| 3 | Baseline drift and security evidence review | automation platform/02/04/09, GRC-01/02/03/09, DS-09/12 |
| 4 | Backup verification and isolated recovery assurance | GRC-04–08, INF-02/06, AUTO-06/07, CLD-16, DS-06 |
| 5 | SOC alert workflow and analyst-reviewed reporting | SOC-01/02/06/07/09, AUTO-05/07/09, AI-03/04/05/08, DFIR-08, GRC-03 |

Reuse the validated Windows framework from retired Project Hermes through the Windows endpoint successor after migration acceptance, existing endpoint baselines/runbooks, native monitoring and backup tools, CLOUDS IaC/CI artifacts, and ARES scenario automation. Do not duplicate USB technician/DFIR workflows, introduce another SIEM, backup engine, dashboard, or recreate every Daedalus module. Begin with synthetic health inputs in the established private automation repository, before Kestra runtime/host commissioning; no live schedule or mutation. Cloud provisioning artifacts remain in CLOUDS; lab definitions and evidence belong in DARKSTAR-LABS; ARES retains the school and Network+ gate. Recovery implementation remains DRP-gated. SOC is intended to be hosted on the planned shared-services platform after migration acceptance, with BISHOP advisory reporting separately gated. Existing historical records are not current assurance.

See [21 resident automation sub-labs](resident-automation-labs.md). Daedalus and n8n are retired; physical shutdown unverified.

## December 19 engineering toolkit checkpoint

Reuse the [primary workstation engineering commissioning evidence](https://scott-renny.github.io/journal/): Terraform, Ansible, PowerShell and attested Conftest are available for planned exercises; local Ollama Qwen3 4B inference works on the current GPU. Cloud sign-in linked, test returned HTTP 402; no live cloud spend or external SOC telemetry approved. Conftest's synthetic allow/deny test is prerequisite evidence for future policy-as-code, DevSecOps and continuous-compliance exercises, not completion of an existing lab. Link to owning implementation records rather than copying procedures or introducing duplicate tools; no new lab IDs or changes to completion counts.

## Primary workstation security hardening integration (December 19)

Use the [integrated primary workstation security validation plan](linux-workstation-hardening-labs.md) and [Phase 1 discovery procedure](linux-workstation-security-discovery.md) before the first read-only status capture. Overlapping catalogue IDs are cross-referenced; subsequent exercises remain gated by actual observations, approval, recovery and scope. No new reference labs or completion claims; formal live GRC audits remain deferred.


## Practical build sequence — December 31, 2026

Owner-approved direction: carry forward useful COC learning outcomes as substantial engineering projects rather than a checklist of installations. [Phase/campaign crosswalk](coc-transition.md) retains the entire legacy plan. Priorities below apply to learning sessions alongside (not instead of or duplicating) operational hardening. Start one project, validate a meaningful milestone, and only then expand. All runtime work requires scoped approval; the sequence is a recommendation, not a completion claim.

| Priority | Integrated practical project | Demonstrable artifact / skill | Existing IDs / dependency |
|---|---|---|---|
| 1 | [Enterprise identity engineering](redesigned-labs.md#ds-11--enterprise-identity-engineering-coc-phase-10) | Isolated AD/DNS and Windows domain client; delegated access, GPO, event analysis, actual remediation and recovery; Kali later with separate gate | DS-11; INF-03; NET-02/05; SOC-02/06; primary workstation preflight |
| 2 | Virtual network architecture and troubleshooting | Network diagram, isolated segments, DNS/DHCP test matrix, packet analysis and diagnosed connectivity fault | INF-03; NET-01/02/03/04/05; no household changes |
| 3 | Reproducible infrastructure and DevSecOps | Git-controlled Ansible or IaC, CI checks, policy-as-code, SBOM and drift/rebuild tests on disposable resources | automation platform/02/03/04/08/09; CLD-11/12 |
| 4 | Detection engineering and local SOC analyst practice | Versioned synthetic event/PCAP dataset, regression-tested detections, manual alert explanation, false-positive measurement and public indicator enrichment | SOC-02/03/06/07/08; AI optional; SOC-09 and DFIR remain deferred |
| 5 | Service engineering and data recovery | Disposable application, database migration, verified restore, hash comparison and timed recovery | INF-04/06; AUTO-06; GRC-05/06; no independent backup coverage claim |
| 6 | Multi-cloud infrastructure and security | Reusable IaC modules and policy tests against local emulators; explain provider differences and unsupported behavior | CLD-01 onward per existing curriculum; emulator first; approval for live resources or spend |
| Later | Forensics, ARES/purple team, centralized automation/SOC and optional maker/IoT | Reuse earlier artifacts as capstone inputs; choose tools only for a demonstrated learning or operating need | DFIR and ARES gate retained; AUTO/HOST after commissioning; hardware conditional |

Each milestone should produce something runnable or inspectable (configuration, test, code, analysis or design with measured implementation result), plus a short case record: objective, design decision, expected and observed result, fault/root cause if encountered, corrective action and retest, cleanup/recovery, what was learned and what remains open. Explain tradeoffs in one's own words; do not present copied instructions or an installation screenshot alone as proof of ability. Sanitize public artifacts and use evidence links rather than duplicating reports. Map relevant NIST CSF 2.0 functions and CIS Controls v8.1 IG1 controls only where demonstrated; distinguish scoped lab validation from enterprise assurance. The reference count remains 95; no duplicate credit across DS, resident or cloud capstones. 
