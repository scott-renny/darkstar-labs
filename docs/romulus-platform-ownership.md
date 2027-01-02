# ROMULUS platform ownership and repository transition

**Decision:** ROMULUS is a standalone DARKSTAR infrastructure engineering project. The dedicated [public repository](https://github.com/scott-renny/darkstar-romulus) is in place. Sanitized platform documentation has been published and the program index updated.

## Project boundaries

- **ROMULUS** owns the reusable virtualization and sandbox platform: KVM/QEMU and libvirt design, host-side containment, isolated virtual networking, startup authorization, session runtime supervision, guest lifecycle, recovery design, platform assurance, operational procedures and sanitized platform evidence.
- **DC-11** owns the original COC Phase 10 enterprise identity-security lab: Windows Server domain controller, Windows client, Kali testing workstation, Active Directory and DNS, identity administration, authorized exercises, telemetry, remediation and lab acceptance. DC-11 consumes ROMULUS as its virtualization foundation; it is not renamed ROMULUS.
- **ARES** remains the later, broader multi-range cybersecurity engineering environment. It is not a prerequisite for DC-11 and does not own ROMULUS.
- **DARKSTAR-LABS** remains the program catalogue and learning-objective register. It links to platform and lab repositories and retains reference-lab counts; it does not duplicate ROMULUS's detailed operational record.
- The primary Linux engineering workstation project owns host-specific implementation and operational records. Sensitive host evidence remains local or in appropriately restricted records.

## Current ROMULUS acceptance position

The foundation has passed restricted supervised-workload acceptance: 17/17 stopped-state checks, tested dual-stack internal connectivity and boundaries, independently simulated cross-network forwarding denial, supervised startup, and automatic guest shutdown after tested runtime policy drift and unexpected interface attachment. The production firewall comparison matched at recorded checkpoints, and protected services were not restarted during the scoped validation.

This is not unrestricted sandbox acceptance. Complete live policy removal, host cold-start/recovery, and independent backup restoration remain unverified. The two disposable guests are not evidence that DC-11's Windows guests have been provisioned or accepted. No hostile workloads are authorized by the current ROMULUS operating boundary.

## Repository migration — completed documentary transition

The dedicated repository now contains the [commissioning ledger](https://github.com/scott-renny/darkstar-romulus/blob/main/docs/commissioning.md), architecture, security model, networking, runtime supervision, validation, operations and recovery records. The former program-level directory retains historical pointers. Program-level ownership is retained here; current platform evidence belongs in the dedicated repository. No raw host evidence was moved to public Git.

The January 2 portfolio audit confirmed that the migrated platform documentation is available, and that the restricted acceptance and open gates remain consistent with the original record. The 95-reference-lab register retains its December 22 snapshot; platform milestones do not independently complete a lab.

## Next engineering work

Reconcile DC-11 against the original Phase 10 specification. Review the outstanding ROMULUS acceptance gates, document capacity/licensing/network prerequisites and obtain appropriate approval before provisioning Windows Server and Windows client guests. Kali or other hostile/adversarial workloads remain separately gated and out of current ROMULUS acceptance. No additional guest is authorized by this documentary update.
