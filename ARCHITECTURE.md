# Architecture

DARKSTAR-LABS is a logical engineering program, not a separate physical environment. DARKSTAR SYSTEMS supplies infrastructure; DARKSTAR-GRC owns governance and risk.

| System or workstream | Role | State |
|---|---|---|
| MAIN-01 | Linux engineering, KVM, local Floci | Operational; final acceptance open |
| LT-01 | Education, Windows and remote administration | Operational; scoped Dec 18 maintenance and Wazuh overlay telemetry verified |
| Atlas v1 | Legacy household and security services | Operational; transition planned |
| HOST-01 | Consolidated household hosting | Planned |
| AUTO-01 | Dedicated orchestration; Kestra Core OSS recommended | Planned; commissioning and practical acceptance first |
| DARKSTAR-NET | Networking and network security; successor name to OLYMPUS | Existing project; changes conditional |
| DARKSTAR-NOSTROMO | Network visibility and household DNS policy application; DARKSTAR-NET owns network boundaries | Planned modernization; no deployment claimed |
| ARES | Two independent isolated Proxmox hosts | Deferred until training and Network+ |
| MAKER-01 | Fabrication and embedded research | Planned |
| DARKSTAR-CLOUDS | Live cloud engineering and local Floci learning lab | Scoped AWS and local validation; further work planned |
| BISHOP | Private AI analysis and operational reporting | Owner-led development; no repository or operational integration |
| AI-assisted SOC | Whole-environment alert triage, enrichment and analyst reporting to BISHOP (in development) | Planned; platform and placement undecided |

Use existing infrastructure first. No Kubernetes, mandatory cluster or duplicate services. Keep production and authorized lab traffic separate. Tailscale remains interim; NetBird migration requires validation. See [MAIN-01](https://github.com/scott-renny/darkstar-main-01) and [DARKSTAR-CLOUDS](https://github.com/scott-renny/darkstar-clouds).

See [orchestration assessment](docs/automation-platform.md) and [AI-assisted SOC plan](docs/ai-assisted-soc.md). Wazuh remains authoritative; no auto-remediation from model output. LT-01 monitoring uses the interim private overlay; actual off-site behavior remains unverified.
