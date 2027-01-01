# Architecture

DARKSTAR-LABS is a logical engineering program, not a separate physical environment. DARKSTAR SYSTEMS supplies infrastructure; DARKSTAR-GRC owns governance and risk.

| System or workstream | Role | State |
|---|---|---|
| MAIN-01 | Linux engineering, KVM, local Floci | Operational; final acceptance open |
| LT-01 | Education, Windows and remote administration | Operational; scoped Dec 18 maintenance and Wazuh overlay telemetry verified |
| Atlas v1 | Legacy household and security services; planned hardware reuse for independent recovery after service-role retirement | Operational legacy role; migration, recovery acceptance and repurpose pending |
| [HOST-01](docs/host-01-scope.md) | Consolidated shared homelab hosting, media/private cloud, centralized SOC and security services | Planned; recovery, capacity and service migration required |
| AUTO-01 | Dedicated orchestration; Kestra Core OSS selected | Private repository foundation established; hardware not acquired; pilot runtime and commissioning pending |
| DARKSTAR-NET | Networking and network security; successor name to OLYMPUS | Existing project; changes conditional |
| DARKSTAR-NOSTROMO | Network visibility and household DNS policy application; DARKSTAR-NET owns network boundaries | Planned modernization; no deployment claimed |
| ARES | Two independent isolated Proxmox hosts | Deferred until training and Network+ |
| [ROMULUS](docs/romulus-platform-ownership.md) | Reusable KVM/libvirt virtualization, isolation, startup authorization, runtime supervision and sandbox assurance on MAIN-01 | Restricted supervised-workload foundation accepted; dedicated repository migration pending; complete live policy loss, cold-start and independent recovery open |\n| DC-11 | Original COC Phase 10 enterprise identity-security lab; consumes ROMULUS as its virtualization foundation | Planning approved; Windows guests and lab exercises not yet provisioned |\n| [ROMULUS](https://github.com/scott-renny/darkstar-romulus) | Reusable KVM/libvirt virtualization, isolation, startup authorization, runtime supervision and sandbox assurance on MAIN-01 | Restricted supervised-workload foundation accepted; dedicated repository established; complete live policy loss, cold-start and independent recovery open |\n| DC-11 | Original COC Phase 10 enterprise identity-security lab; planned ROMULUS consumer | Planning approved; Windows guests and lab exercises not yet provisioned |\n| MAKER-01 | Fabrication and embedded research | Planned |
| DARKSTAR-CLOUDS | Live cloud engineering and local Floci learning lab | Scoped AWS and local validation; further work planned |
| BISHOP | Private AI analysis and operational reporting | Owner-led development; no operational integration |
| AI-assisted SOC | Whole-environment alert triage, enrichment and analyst reporting to BISHOP (in development) | Planned on HOST-01 centralized SOC; exact product and resources undecided |

Use existing infrastructure first. No Kubernetes, mandatory cluster or duplicate services. Keep production and authorized lab traffic separate. Tailscale remains interim; NetBird migration requires validation. See [MAIN-01](https://github.com/scott-renny/darkstar-main-01) and [DARKSTAR-CLOUDS](https://github.com/scott-renny/darkstar-clouds).

See [orchestration assessment](docs/automation-platform.md) and [AI-assisted SOC plan](docs/ai-assisted-soc.md). Wazuh remains authoritative; no auto-remediation from model output. LT-01 monitoring uses the interim private overlay; actual off-site behavior remains unverified.

## Confirmed platform and lab ownership

AUTO-01: Debian 13 Stable, Kestra Core OSS. HOST-01: Ubuntu Server 26.04.1 LTS, consolidated services and centralized SOC. Both planned, headless bare metal. BISHOP is the owner-developed DARKSTAR AI. Daedalus and n8n are retired; physical shutdown is unverified. DARKSTAR-LABS owns the lab catalogue, learning objectives and cross-project index. ROMULUS owns its platform engineering and operational record in a dedicated repository (creation/migration pending); DC-11 owns Phase 10 identity exercises and lab evidence; ARES remains the later broader cyber range. System repositories link to the relevant authoritative project records.
