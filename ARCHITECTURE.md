# Architecture

DARKSTAR-LABS is the logical engineering program and cross-project catalogue. DARKSTAR SYSTEMS provides the infrastructure; DARKSTAR-GRC owns governance, risk and assurance records.

| System or workstream | Role | State |
|---|---|---|
| Primary Linux workstation | Daily engineering, local virtualization, development and cloud emulation | Operational; hardening, extended acceptance and independent recovery remain open |
| Windows endpoint | Education, Windows administration and remote access | Operational; scoped maintenance and telemetry validation passed; formal assessment and independent recovery remain open |
| Legacy server | Existing household services and security monitoring; future recovery hardware reuse after service-role retirement | Production; replacement, recovery acceptance and repurposing remain pending |
| Shared-services host | Planned consolidated hosting for media, private cloud and centralized security operations | Not deployed; capacity, recovery and migration gates remain open |
| Automation host | Planned dedicated orchestration using Kestra Core OSS | Not implemented; not a prerequisite for current security validation |
| DARKSTAR-NET | Network boundaries and network security | Existing project; changes conditional on validated need |
| DARKSTAR-NOSTROMO | Network visibility and household DNS policy application | Modernization planned; no deployment claimed |
| ARES | Separate, broader isolated cybersecurity range | Deferred until training and Network+ gates are met |
| ROMULUS | Reusable KVM/libvirt virtualization, isolation, startup authorization, runtime supervision and sandbox assurance | Restricted supervised-workload foundation accepted; complete live policy loss, cold-start and independent recovery remain open |
| DC-11 | Enterprise identity-security exercises, originally planned as COC Phase 10 | Planning approved; Windows guests and exercises not yet provisioned |
| MAKER-01 | Fabrication and embedded research | Planned |
| DARKSTAR-CLOUDS | Live cloud engineering and local multi-cloud learning lab | Scoped AWS and local validation; further work planned |
| BISHOP | Owner-developed local AI assistant | Development ongoing; no operational SOC integration |
| AI-assisted SOC | Whole-environment alert triage, enrichment and advisory reporting | Planned; synthetic triage and governance gates precede integration |

Use existing infrastructure first. No Kubernetes, mandatory cluster or duplicate services. Keep production and authorized lab traffic separate. Tailscale remains the interim private overlay; any migration requires validation.

## Project ownership

- DARKSTAR-LABS owns the central learning catalogue, exercise definitions and cross-project index.
- System repositories own implementation records, operational procedures and host-specific evidence.
- DARKSTAR-GRC owns governance, risk registers, assurance plans and restricted evidence references.
- ROMULUS owns the reusable virtualization and containment platform.
- DC-11 owns enterprise identity lab exercises and their evidence; it consumes ROMULUS as its virtualization foundation.
- ARES remains a separate future cyber range, not an extension of ROMULUS.
- DARKSTAR-CLOUDS owns operational cloud engineering and local Floci learning records.
- BISHOP remains owner-led development. The planned AI-assisted SOC has no authority to remediate production systems.

## Security and lifecycle boundaries

Treat every existing system as production until its replacement is commissioned and validated. Continue patching, hardening, monitoring, maintenance and recovery planning throughout that period. Planned replacement is not evidence of retirement.

The shared-services and automation hosts are not deployed. The automation host must not be a prerequisite for environment-wide security validation. Until it exists, security validation remains manually controlled and operator-led from an isolated testing environment.

Disaster recovery objectives are documented, but independent backup restoration is not verified. Do not describe recovery as tested or accepted until an independent restoration exercise succeeds.

No formal NIST or CIS compliance certification is claimed. Framework references organize the work; they do not establish control effectiveness by themselves.
