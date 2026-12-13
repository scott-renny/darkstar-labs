# Architecture

DARKSTAR-LABS is a logical engineering program, not a separate physical environment. DARKSTAR SYSTEMS supplies infrastructure; DARKSTAR-GRC owns governance and risk.

| System or workstream | Role | State |
|---|---|---|
| MAIN-01 | Linux engineering, KVM, local Floci | Operational; final acceptance open |
| LT-01 | Education, Windows and remote administration | Operational |
| Atlas v1 | Legacy household and security services | Operational; transition planned |
| HOST-01 | Consolidated household hosting | Planned |
| AUTO-01 | Dedicated automation | Planned; justify before deployment |
| DARKSTAR-NET | Networking and network security; successor name to OLYMPUS | Existing project; changes conditional |
| DARKSTAR-NOSTROMO | Network visibility and household DNS policy application; DARKSTAR-NET owns network boundaries | Planned modernization; no deployment claimed |
| ARES | Two independent isolated Proxmox hosts | Deferred until training and Network+ |
| MAKER-01 | Fabrication and embedded research | Planned |
| DARKSTAR-CLOUDS | Live cloud engineering and local Floci learning lab | Scoped AWS and local validation; further work planned |
| BISHOP | AI engineering | In development |

Use existing infrastructure first. No Kubernetes, mandatory cluster or duplicate services. Keep production and authorized lab traffic separate. Tailscale remains interim; NetBird migration requires validation. See [MAIN-01](https://github.com/scott-renny/darkstar-main-01) and [DARKSTAR-CLOUDS](https://github.com/scott-renny/darkstar-clouds).
