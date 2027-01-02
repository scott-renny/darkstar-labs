# Capability register

| Capability | State | Authoritative destination |
|---|---|---|
| Linux workstation, encryption, SSH, KVM | Operational; scoped tests; Dec 19 SSH recovery after Tailscale restart and full reboot passed | Primary Linux workstation project |
| Floci local learning lab: four-cloud storage lifecycle and remote access | Validated locally | Primary Linux workstation project / DARKSTAR-CLOUDS |
| AWS live learning projects | Historical completed scoped projects | DARKSTAR-CLOUDS |
| Shared homelab services (including household media, private cloud and centralized SOC/security) | Operational legacy services on the legacy server; Dec 19 ext4 recovery, Docker/Hestia restoration and ~213 GiB capacity reclaimed; Dec 24 interim comparable net media reduction 1,042.916 GiB and volume 63% utilized; planned service-by-service migration and independent recovery verification | Legacy server / planned shared-services platform |
| Recovery | Historical COC restores; current DRP open | GRC |
| Network segmentation and remote access | Interim Tailscale; Atlas wired primary and Wi-Fi link-loss fallback/timed restoration verified Dec 19; segmentation and future changes planned | DARKSTAR-NET |
| Wazuh and observability | Scoped Windows endpoint and primary workstation private-overlay telemetry and FIM verified; broader coverage unassessed | Windows endpoint / primary workstation / legacy server (interim) / GRC |
| Suricata passive network IDS | legacy server and primary Linux workstation scoped production detection and central telemetry verified on 8.0.9; legacy server first scheduled maintenance passed, primary workstation timer enabled but first run/boot pending; wider visibility and IPS open | [Legacy server evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-suricata8-2026-12-26.md) / [public engineering journal](https://scott-renny.github.io/journal/) |
| NET-WATCH | Historical predecessor; current operation not revalidated | [Historical repository](https://github.com/scott-renny/netwatch) |
| DARKSTAR-NOSTROMO | Successor; modernization and redeployment planned | [DARKSTAR-NOSTROMO](https://github.com/scott-renny/darkstar-nostromo) |
| Identity, detection, incident exercises | Historical identity baseline; future exercises deferred | ARES |
| USB diagnostics and DFIR | Existing toolkits; scoped acceptance | USB-01 / USB-02 |
| Windows endpoint tooling | Dec 18 scoped maintenance and development validation recorded; formal control and recovery acceptance open | Windows endpoint project |
| Automation orchestration | Kestra Core OSS selected; dedicated automation platform remains planned, hardware not acquired and runtime not deployed | Automation platform / [assessment](automation-platform.md) |
| Engineering toolkit / policy as code | Terraform, Ansible, PowerShell and Conftest functional checks completed; no lab or production enforcement claimed | Primary workstation commissioning evidence, summarized in the [public engineering journal](https://scott-renny.github.io/journal/) |
| Local AI inference | Ollama/Qwen3 4B synthetic GPU test passed; cloud sign-in linked but HTTP 402 blocked inference | Primary Linux workstation project |
| AI-assisted SOC and BISHOP | Future SOC reporting; BISHOP in development; planned centralized SOC on the shared-services platform; exact AI SOC product and resources undecided | [integration plan](ai-assisted-soc.md) |
| Fabrication | Planned | MAKER-01 |

No blanket acceptance or service deployment is implied. Update only with evidence.

Lab definitions and sanitized lab evidence are centralized in DARKSTAR-LABS; the destinations above own operational implementation and records. See the [planned lab catalogue](lab-catalogue.md). DARKSTAR-NET is the approved successor name to OLYMPUS; historical references remain intact.

December 20 scoped [Atlas production monitoring and firewall evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-monitoring-firewall-2026-12-20.md): recurring decoder errors corrected within observation; detection boundary/regression tests passed; per-family firewall transactions preserved effective policy and targeted rollback. Local and agent connection checks passed; wider telemetry, lifecycle and denied-path tests not established. [Wazuh major migration](https://github.com/scott-renny/project-atlas/issues/9) planned, not implemented.
