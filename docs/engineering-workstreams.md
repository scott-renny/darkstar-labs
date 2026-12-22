# Engineering workstreams and priorities

Approved consolidation direction, 2026-12-16. The existing [lab catalogue](lab-catalogue.md) is a reference library, not a mandatory checklist. [Cloud curriculum](cloud/LAB-CURRICULUM.md), [lab tracker](cloud/LAB-PLANS.md) and [CLD-01 procedure](cloud/labs/CLD-01/README.md) are the authoritative cloud module register and procedures, transferred from CLOUDS with pinned source provenance on December 18. DARKSTAR-LABS owns lab definitions, procedures, validation and sanitized evidence. Cloud implementation artifacts remain in CLOUDS. No new repositories, hardware or spending authorized.

| Workstream | Reference exercises | Priority / gate |
|---|---|---|
| Workstation engineering | INF-01–10; DS-09; MAIN-01/LT-01 commissioning | Essential: finish outstanding scoped tasks |
| Network engineering | NET-01–07; CLD-05 | Essential / career: Network+ aligned; physical changes approved separately |
| Multi-cloud foundations | CLD-01–04 | Career: tooling, storage, identity, secrets |
| Multi-cloud infrastructure | CLD-05–07, CLD-11 | Career: Terraform, networking, compute, databases |
| Cloud application engineering | CLD-08–10 | Career / advanced: extend existing ticket application where appropriate |
| Security operations | SOC-01–09; CLD-13–14 | Career: synthetic telemetry first |
| DevSecOps and automation | AUTO-01–09; CLD-11–12 | Career: reusable validation and automation; Kestra Core OSS selected; private AUTO-01 repo foundation with offline starter tests, runtime not deployed |
| Disaster recovery | GRC-04–08; CLD-16; INF-02/06 | Essential: design direction documented; [synthetic recovery pilot](recovery-pilot.md); capacity, independent restore and authorized deployment before migration |
| Digital forensics | DFIR-01–08 | Career: disposable evidence and USB-02 |
| Adversary simulation | ARES-01–09 | Advanced: deferred until classes and Network+ complete |
| AI engineering | AI-01–08; CLD-18 | Career / advanced: Azure AI aligned; bounded local experiments |
| Fabrication and IoT | MAKE-01–08 | Optional: design now, hardware conditional |

Cross-cutting governance: GRC-01–03/09 and CLD-15/17 apply to relevant workstreams; do not create duplicate projects. Formal live GRC audits remain deferred until after Christmas. Preserve existing media, NOSTROMO and other application projects in their owning repositories; this is a lab consolidation, not a replacement project inventory.

## Catalogue count and LT-01 scope

95 reference labs: 77 non-cloud entries plus 18 cloud modules, across the existing 12 workstreams. Redesigned DS projects and cloud capstones are overlapping integration targets, not additional reference labs. LT-01 diagnostics, WSL2 and isolated application testing are INF-08–10; other Windows exercises reuse existing IDs. Preserve school readiness and existing customization.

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

LT-01 scoped engineering evidence is recorded in its [baseline](https://github.com/scott-renny/darkstar-lt-01/blob/main/docs/baseline.md): updates, Docker, development tools, private overlay monitoring and controlled Wazuh alert delivery. Reuse evidence for INF-08–10, DS-09 and SOC-01/02 where applicable; do not mark unrelated lab acceptance complete. The [orchestration assessment](automation-platform.md) records Kestra Core OSS as selected for new and modernized workflows; patch automation follows commissioning. The AI SOC is a planned whole-environment capability reporting to BISHOP (in development), within the planned HOST-01 centralized SOC; exact product, resources and rollout undecided. Retain the synthetic-first acceptance gates and existing 95 labs / 12 workstreams.

## Automation integration — repository overlap assessment (December 18)

Consolidate five practical projects within the existing 95 reference labs and 12 workstreams, without new IDs. AUTO-01 owns orchestration and evidence correlation; each specialist project retains its code, operational validation and authoritative service state; lab validation and evidence belong in DARKSTAR-LABS. Review differentiated learning outcomes instead of recreating existing tools.

| Sequence | Integration deliverable | Reuse existing lab references |
|---|---|---|
| 1 | Read-only cross-platform health and availability, including missing/stale evidence and bounded failure handling | AUTO-05/07, INF-04/05/07, SOC-01/04, GRC-01 |
| 2 | Patch assessment, then explicit canary approval and verified maintenance | INF-01/08, AUTO-03/04/07, GRC-03 |
| 3 | Baseline drift and security evidence review | AUTO-01/02/04/09, GRC-01/02/03/09, DS-09/12 |
| 4 | Backup verification and isolated recovery assurance | GRC-04–08, INF-02/06, AUTO-06/07, CLD-16, DS-06 |
| 5 | SOC alert workflow and analyst-reviewed reporting | SOC-01/02/06/07/09, AUTO-05/07/09, AI-03/04/05/08, DFIR-08, GRC-03 |

Reuse the validated Windows framework from retired Project Hermes through its LT-01 successor after migration acceptance, existing endpoint baselines/runbooks, native monitoring and backup tools, CLOUDS IaC/CI artifacts, and ARES scenario automation. Do not duplicate USB technician/DFIR workflows, introduce another SIEM, backup engine, dashboard, or recreate every Daedalus module. Begin with synthetic health inputs in the established AUTO-01 repository, before Kestra runtime/host commissioning; no live schedule or mutation. Cloud provisioning artifacts remain in CLOUDS; lab definitions and evidence belong in DARKSTAR-LABS; ARES retains the school and Network+ gate. Recovery implementation remains DRP-gated. SOC remains authoritative on HOST-01 after migration acceptance, with BISHOP advisory reporting separately gated. Existing historical records are not current assurance.

See [21 resident automation sub-labs](resident-automation-labs.md). Daedalus and n8n are retired; physical shutdown unverified.

## December 19 engineering toolkit checkpoint

Reuse the [MAIN-01 engineering commissioning record](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/build/commissioning-journal.md#entry-009--engineering-toolkit-and-final-commissioning-health-checkpoint-2026-12-19): Terraform, Ansible, PowerShell and attested Conftest are available for planned exercises; local Ollama Qwen3 4B inference works on the current GPU. Cloud sign-in linked, test returned HTTP 402; no live cloud spend or external SOC telemetry approved. Conftest's synthetic allow/deny test is prerequisite evidence for future policy-as-code, DevSecOps and continuous-compliance exercises, not completion of an existing lab. Link to owning implementation records rather than copying procedures or introducing duplicate tools; no new lab IDs or changes to completion counts.

## MAIN-01 security hardening integration (December 19)

Use the [integrated MAIN-01 security validation plan](main-01-hardening-labs.md) and [Phase 1 discovery procedure](main-01-security-discovery.md) before the first read-only status capture. Overlapping catalogue IDs are cross-referenced; subsequent exercises remain gated by actual observations, approval, recovery and scope. No new reference labs or completion claims; formal live GRC audits remain deferred.
