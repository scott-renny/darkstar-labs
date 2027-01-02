# ROMULUS platform ownership and repository transition

**Decision:** ROMULUS is a standalone DARKSTAR infrastructure engineering project. Its dedicated repository is intended to be `scott-renny/darkstar-romulus`. The public repository has been created at https://github.com/scott-renny/darkstar-romulus. Sanitized platform documentation has been published and the program index updated.

## Project boundaries

- **ROMULUS** owns the reusable virtualization and sandbox platform: KVM/QEMU and libvirt design, host-side containment, isolated virtual networking, startup authorization, session runtime supervision, guest lifecycle, recovery design, platform assurance, operational procedures and sanitized platform evidence.
- **DC-11** owns the original COC Phase 10 enterprise identity-security lab: Windows Server domain controller, Windows client, Kali testing workstation, Active Directory and DNS, identity administration, authorized exercises, telemetry, remediation and lab acceptance. DC-11 consumes ROMULUS as its virtualization foundation; it is not renamed ROMULUS.
- **ARES** remains the later, broader multi-range cybersecurity engineering environment. It is not a prerequisite for DC-11 and does not own ROMULUS.
- **DARKSTAR-LABS** remains the program catalogue and learning-objective register. It links to platform and lab repositories and retains reference-lab counts; it does not duplicate ROMULUS's detailed operational record.
- The primary Linux engineering workstation project owns host-specific implementation and operational records. Sensitive host evidence remains local or in appropriately restricted records.

## Current ROMULUS acceptance position

The foundation has passed restricted supervised-workload acceptance: 17/17 stopped-state checks, tested dual-stack internal connectivity and boundaries, independently simulated cross-network forwarding denial, supervised startup, and automatic guest shutdown after tested runtime policy drift and unexpected interface attachment. The production firewall comparison matched at recorded checkpoints, and protected services were not restarted during the scoped validation.

This is not unrestricted sandbox acceptance. Complete live policy removal, host cold-start/recovery, and independent backup restoration remain unverified. The two disposable guests are not evidence that DC-11's Windows guests have been provisioned or accepted. No hostile workloads are authorized by the current ROMULUS operating boundary.

## Repository migration plan

Once the dedicated repository exists:

1. Create `scott-renny/darkstar-romulus` with a clear description and appropriate public visibility.
2. Transfer and reconcile the existing authoritative ROMULUS documentation from this directory: `README.md`, `commissioning.md`, and `operational-runbook.md`. Preserve their evidence ledger and explicit limitations; do not rewrite historical test results.
3. Expand the new repository with architecture, security model, engineering decisions, networking, runtime supervision, recovery, validation and operations sections.
4. Publish only sanitized material. Do not copy raw host firewall exports, packet captures, UUIDs, MAC addresses, local paths, addresses, credentials, private keys or sensitive operational identifiers.
5. Replace this directory's detailed operational documents with a concise program-level pointer and migration note. Keep a minimal historical index or redirect so existing links do not silently break.
6. Update DARKSTAR-LABS README, architecture, roadmap and changelog with the verified new repository URL.
7. Audit DC-11 and ARES references to ensure their project ownership and dependencies remain accurate.

No repository migration is complete until the destination exists, its contents are verified, and all cross-repository links are checked.

## Immediate sequence

1. Create the dedicated repository.
2. Migrate and audit ROMULUS platform documentation and sanitized evidence.
3. Update DARKSTAR-LABS navigation and ownership references.
4. Update the LinkedIn draft with the verified repository URL.
5. Resume DC-11 preparation: reconcile the original Phase 10 specification, assess ROMULUS's outstanding acceptance gates, perform primary workstation capacity/licensing/network preflight, and provision the Windows Server and Windows client foundation before the separately gated Kali exercise.

No additional guest is authorized by this documentation change.
