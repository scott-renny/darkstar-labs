# Requirements-driven roadmap

No mandatory sequential phases. Prioritize safety, actual need, cost and learning value.

| Priority | Work | Gate |
|---|---|---|
| Dec 31 (planning reconciled) | [COC inheritance](docs/coc-transition.md): 27 phase entries and 12 campaigns | Individual procedure readiness and runtime acceptance remain open; preserve history |
| Platform documentation | [ROMULUS standalone platform](https://github.com/scott-renny/darkstar-romulus) | Repository established and sanitized platform documentation published; remaining acceptance gates tracked in ROMULUS; no host changes from repository migration |
| First practical lab | [DC-11 / DS-11 enterprise identity engineering](docs/redesigned-labs.md#ds-11--enterprise-identity-engineering-coc-phase-10) | Treat ROMULUS as the separate virtualization foundation; reconcile original Phase 10 specification, complete outstanding platform gates as required, then primary workstation resource/licensing/isolation preflight; Windows Server and client foundation first; Kali exercise separately gated; no production changes |
| Next practical builds | [Prioritized engineering projects](docs/engineering-workstreams.md#practical-build-sequence--december-31-2026) | One verified implementation milestone at a time; virtual network, DevSecOps, detection, recovery and local cloud |
| Now | primary workstation and Windows endpoint acceptance, and legacy migration | Actual validation and documented closure; scoped Windows endpoint maintenance passed |
| Now | GRC disaster recovery design and [synthetic pilot](docs/recovery-pilot.md) | Design direction recorded; essential RTO 14 days; general RPO 7 days; irreplaceable personal RPO 24 hours; near-zero recurring cost. Capacity, implementation and measured feasibility open; verify local recovery before migrations. |
| Dec 21–22 (scoped technical acceptance passed) | [Atlas Wazuh 5 deployment](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wazuh5-2026-12-21.md) | Three agents reporting, native sensor/antivirus tests, 21/21 retention assignments and reboot verified; independent recovery, ongoing patching and retention observation open |
| Dec 22 (scoped operational acceptance passed) | [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md) | Targeted updates, retention/cleanup, reboot and service continuity verified; independent recovery and capacity open |
| Next | [Consolidated shared-services platform](docs/host-01-scope.md) for shared applications and centralized SOC/security | Hardware, service inventory, recovery, sizing and migration readiness |
| Repository foundation now; deployment after acquisition/commissioning | Dedicated automation platform (Kestra Core OSS selected), centralized patching | Offline starter tests passed; platform and security pilot, recovery and safe rollback remain pending |
| Conditional | Network changes, NetBird | Demonstrated need and safe rollback |
| Conditional | DARKSTAR-NOSTROMO modernization | Resolve inherited findings; isolated validation before deployment |
| Deferred | ARES | Training complete and Network+ obtained |
| Conditional | MAKER-01, BISHOP expansion | Approved scope, resources and safety |

Cloud learning continues according to need; Floci is a local emulator, not proof of live provider parity. Do not deploy inherited tools solely because they appeared in COC plans.

See the [planned lab catalogue](docs/lab-catalogue.md). DARKSTAR-NET is the approved successor name to OLYMPUS; historical references remain intact.

Use the [12 engineering workstreams](docs/engineering-workstreams.md) to prioritize and consolidate laboratory work. The catalogue is reference material, not a mandatory sequence.

AI-assisted SOC: plan a self-hosted capability for the whole environment reporting to BISHOP (in development); The planned shared-services platform is intended to host centralized SOC and security; exact AI SOC product, sizing and deployment remain unresolved. Begin with bounded synthetic triage within existing workstreams; [integration plan](docs/ai-assisted-soc.md). [Automation platform assessment](docs/automation-platform.md) records Kestra as selected for new and modernized workflows. ARES capstone remains deferred; live telemetry, model licensing, runtime and orchestration require separate acceptance.

## Confirmed platform and lab ownership

The planned automation platform uses Kestra Core OSS; the shared-services platform's final operating system and hardware remain subject to commissioning review. Both platforms remain planned, not commissioned. Daedalus and n8n are retired; physical shutdown is unverified. DARKSTAR-LABS owns lab definitions, procedures, validation and evidence; system repositories link to relevant labs. See [resident automation labs](docs/resident-automation-labs.md).
