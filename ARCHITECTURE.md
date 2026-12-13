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
| ARES | Two independent isolated Proxmox hosts | Deferred until training and Network+ |
| MAKER-01 | Fabrication and embedded research | Planned |
| OLYMPUS | Network engineering and segmentation | Existing project identity; changes requirements-dependent |
| BISHOP | AI engineering | In development |

Use existing infrastructure first. No Kubernetes, mandatory cluster or duplicate services. Keep production and authorized lab traffic separate. Tailscale remains interim; NetBird migration requires validation. See [MAIN-01](https://github.com/scott-renny/darkstar-main-01) and [cloud portfolio](https://github.com/scott-renny/cloud-engineering-portfolio).
