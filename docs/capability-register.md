# Capability register

| Capability | State | Authoritative destination |
|---|---|---|
| Linux workstation, encryption, SSH, KVM | Operational; scoped tests; Dec 19 SSH recovery after Tailscale restart and full reboot passed | MAIN-01 |
| Floci local learning lab: four-cloud storage lifecycle and remote access | Validated locally | MAIN-01 / DARKSTAR-CLOUDS |
| AWS live learning projects | Historical completed scoped projects | DARKSTAR-CLOUDS |
| Shared homelab services (including household media, private cloud and centralized SOC/security) | Operational legacy services on Atlas; planned service-by-service migration and recovery verification | Atlas / HOST-01 |
| Recovery | Historical COC restores; current DRP open | GRC |
| Network segmentation and remote access | Interim Tailscale; future changes planned | DARKSTAR-NET |
| Wazuh and observability | Scoped LT-01 and MAIN-01 private-overlay telemetry and FIM verified; broader coverage unassessed | LT-01 / MAIN-01 / Atlas (interim) / GRC |
| NET-WATCH | Historical predecessor; current operation not revalidated | [Historical repository](https://github.com/scott-renny/netwatch) |
| DARKSTAR-NOSTROMO | Successor; modernization and redeployment planned | [DARKSTAR-NOSTROMO](https://github.com/scott-renny/darkstar-nostromo) |
| Identity, detection, incident exercises | Historical identity baseline; future exercises deferred | ARES |
| USB diagnostics and DFIR | Existing toolkits; scoped acceptance | USB-01 / USB-02 |
| Windows endpoint tooling | Dec 18 scoped maintenance and development validation recorded; formal control and recovery acceptance open | LT-01 |
| Automation orchestration | Kestra Core OSS selected on planned Debian 13 AUTO-01; private AUTO-01 repo foundation established; hardware not acquired, no deployment | AUTO-01 / [assessment](automation-platform.md) |
| AI-assisted SOC and BISHOP | Future SOC reporting; BISHOP in development; planned centralized SOC on HOST-01; exact AI SOC product and resources undecided | [integration plan](ai-assisted-soc.md) |
| Fabrication | Planned | MAKER-01 |

No blanket acceptance or service deployment is implied. Update only with evidence.

Lab definitions and sanitized lab evidence are centralized in DARKSTAR-LABS; the destinations above own operational implementation and records. See the [planned lab catalogue](lab-catalogue.md). DARKSTAR-NET is the approved successor name to OLYMPUS; historical references remain intact.
