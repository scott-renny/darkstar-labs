# ROMULUS — pre-production engineering sandbox

**Status:** Restricted supervised-workload acceptance passed, 2026-12-31 (local date; evidence captured through 2027-01-01 UTC). Stopped-state assurance: 17/17 checks passed. Live dual-stack connectivity and tested boundary and automatic runtime responses validated. Complete live policy loss, cold-start and independent backup restoration remain unverified; Windows provisioning has not started.

ROMULUS is a reusable, security-controlled virtual engineering sandbox hosted on an existing operational workstation. Its purpose is to assess, reproduce and validate changes before they are considered for operational infrastructure. It is not a production service, a dedicated adversary range, or an assurance claim that workloads cannot escape their host.

## Why it exists

- Separate routine experimentation from operational services, household networks, production credentials and data.
- Build reproducible Linux and Windows test environments for infrastructure engineering, troubleshooting, integration, configuration validation and recovery rehearsal.
- Apply engineering change control: establish a baseline, set acceptance criteria, test permitted and prohibited behavior, review regressions, and record residual limitations.
- Produce practical evidence for engineering, cybersecurity, GRC and technology risk without duplicating the production-hardening workstream or creating an unnecessary second cyber range.

## Architecture and boundaries

```mermaid
flowchart TD
  P["Operational workstation and services"]
  H["KVM / libvirt — local management"]
  F["Dedicated containment policy, startup gate and session guard"]
  N["Isolated virtual network — no host IP, NAT, DHCP or gateway"]
  G1["Trusted disposable guest"]
  G2["Trusted disposable guest"]
  A["Future dedicated adversary range — separate infrastructure"]
  P --> H
  H --> F
  F --> N
  N --- G1
  N --- G2
  A -. "Separate scope; no live connection implied" .-> P
```

The diagram is a logical boundary, not a claim of physical isolation. The hypervisor and guest operating systems share hardware with operational workloads. The dedicated virtual network permits guest-to-guest traffic while the host-side bridge and IP-layer firewall rules deny traffic at the lab boundary. Local console access is retained without opening new remote listening ports. Guest and network autostart are disabled. Policy activation is on demand, not automatic at host boot.

| Layer | Design |
|---|---|
| Hypervisor | Existing KVM/QEMU and libvirt; hardware virtualization, non-root guest process and mandatory access control checked |
| Guest platform | Disposable official Linux live media first; Windows evaluation media planned for the identity-engineering workstream |
| Network | Separate bridge, no host IP or configured forwarding, NAT or DHCP; host-side bridge and IP-layer rules scoped to the lab |
| Startup authorization | Native libvirt hook checks approved guest identity, network attachment, policy reference and active session supervision |
| Runtime supervision | Session-only guard periodically verifies policy and approved guest/network state; automatic force-stop limited to enrolled disposable guests on detected deviation or loss of supervision |
| Recovery | Root-owned on-demand policy restoration; idempotent if policy is already valid, rejects partial or altered policy |
| Evidence | Local access-restricted evidence captures with integrity manifests; only sanitized summaries are published |
| Operations | Supervised trusted workloads only; root-owned read-only stopped-state assurance utility; guests stopped before production firewall maintenance; no new firewall management service |

## Relationship to other workstreams

- [DS-11, enterprise identity engineering](../redesigned-labs.md#ds-11--enterprise-identity-engineering-coc-phase-10) is the first planned Windows use case. The restricted sandbox is accepted for separately approved trusted workloads; Windows identity services are not implemented yet.
- [Existing lab catalogue](../lab-catalogue.md) remains authoritative for learning objectives and reference-lab counts. ROMULUS is an enabling platform, not an extra counted lab.
- Dedicated adversary exercises, vulnerability campaigns and honeynet evaluation remain assigned to the [separate cyber range](../lab-catalogue.md#identity-and-adversary-validation--ares), deferred under the existing training/Network+ and authorization gates.
- Production hardening, centralized monitoring, independent backup restoration and live cloud deployment remain separate initiatives. No operational SIEM enrollment, production attack targets or new public listeners are authorized here.

## Intended change workflow

Propose a change → define scope, expected behavior and rollback → reproduce in the sandbox → test functionality, security and recovery → review residual risk → separately authorize operational deployment → verify production after the change.

A sandbox result is not automatic authority to deploy on production.

## Documentation

- [Commissioning and evidence](commissioning.md): what was actually implemented and tested, failed checks, corrective actions, limitations and next gates.
- [Operational runbook](operational-runbook.md): supervised startup, change testing, stop conditions, shutdown and recovery.

The public documentation intentionally excludes host identifiers, local addresses, MAC addresses, UUIDs, private paths, credentials, raw packet captures and operational firewall exports. Detailed local records remain restricted. No formal NIST or CIS compliance certification is asserted.
