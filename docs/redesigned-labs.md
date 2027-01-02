# Redesigned COC labs — DARKSTAR implementation

These are proposed implementation and validation projects derived from historical COC outcomes. Execution status is recorded below where evidence exists; other entries remain proposed. Use the smallest useful scope, existing equipment and authoritative system repositories for operational implementation. Lab definitions, procedures, validation and sanitized evidence belong in DARKSTAR-LABS. No automatic deployment.

| ID | COC foundation | DARKSTAR implementation | Acceptance |
|---|---|---|---|
| DS-01 | Phase 8 hardware security keys | primary Linux workstation hardware-backed authentication | Inventory key model and supported interfaces; verify supported FIDO2/WebAuthn accounts; test recovery and spare/fallback before enforcing; evaluate Linux PAM or SSH hardware-backed keys separately |
| DS-02 | Phases 1–2 Ubuntu baseline | primary Linux workstation Linux Mint hardening review | Verify existing encryption, Secure Boot, firewall, SSH and patch controls; document gaps without repeating passed tests |
| DS-03 | Phase 3 Compose platform | planned shared-services platform service migration and recovery | Validate persistent volumes, restricted listeners, bounded logs, restart and rollback |
| DS-04 | Phase 4 remote access | DARKSTAR-NET NetBird migration pilot | Test authorized paths, denied paths, fallback and reboot; preserve Tailscale until accepted |
| DS-05 | Phase 4 DNS and firewall | DARKSTAR-NET segmentation and DNS resilience | Validate household continuity, permitted and denied flows, rollback |
| DS-06 | Phase 5 Restic and SMB | DARKSTAR-GRC recovery validation | Restore representative data in sandbox, compare hashes, measure RTO/RPO; independent backup implementation waits for DRP |
| DS-07 | Phase 6 NET-WATCH | Reassess network visibility and profile controls in DARKSTAR-NOSTROMO | Confirm actual need, current dependencies, inherited findings and safe enforcement; no automatic redeployment |
| DS-08 | Phase 7 telemetry | Right-sized DARKSTAR observability | Measure resource use, prove collection and alert delivery, avoid duplicate platforms |
| DS-09 | Phase 8 endpoint security | primary Linux workstation and Windows endpoint endpoint assurance | Verify platform-specific controls and exceptions; avoid duplicate agents |
| DS-10 | Phase 9 Nextcloud | planned shared-services platform private cloud migration | Test TLS trust, sync, antivirus failure handling, database restore and reboot |
| DS-11 | Phase 10 identity baseline | primary Linux workstation isolated enterprise identity engineering; dedicated ARES remains deferred | Rebuild and test AD, DNS, delegated access, audit telemetry and recovery; Kali and adversary validation separately gated |
| DS-12 | Phase 0 governance | GRC control and evidence reconciliation | Map existing evidence to NIST CSF and CIS IG1, record gaps and avoid duplicate records |

## DS-01 — hardware security key on primary Linux workstation

Objective: improve account and administrative authentication without creating a workstation lockout or compromising recovery.

1. Inventory existing key(s), model, firmware, USB/NFC support and enrolled services. Confirm spare or independent recovery methods; never publish identifiers or recovery codes.
2. Review current Bitwarden, GitHub and other account enrollment. Test browser WebAuthn with an existing supported account and verify recovery access before changing enforcement.
3. Evaluate FIDO2-backed OpenSSH keys separately from existing Bitwarden SSH agent keys. Do not replace working keys until a fresh authorized connection and fallback are tested.
4. Evaluate Linux login/sudo PAM integration only if it provides a clear benefit and is supported by the key. Test in a disposable VM first, preserve an administrative recovery path, and avoid mandatory enforcement until approved.
5. Keep LUKS recovery independent. Hardware-token disk unlock is optional, requires separate compatibility and recovery assessment, and is not authorized by this lab plan.
6. Record positive and negative tests, removal/recovery behavior, residual risks and rollback in DARKSTAR-LABS; link to primary Linux workstation operational records. Use existing keys before considering purchases.

Source: [COC endpoint engineering](https://github.com/scott-renny/cyber-operations-center-engineering-program/tree/main/phases/phase-08-endpoint-engineering). See [historical evidence](historical-labs.md) and [planned catalogue](lab-catalogue.md).

## DS-01 progress — 2026-12-13

Approved; paused for repository work. TrustKey T110 USB detection and installed libfido2 library verified. Functional FIDO2 communication, enrollment and recovery testing remain open. No authentication changes made. Resume with diagnostic utilities and normal-user token enumeration. Historical workstation-associated key strategy: [ADR-009](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/docs/decisions/ADR-009-workstation-associated-hardware-security-keys.md).

## primary Linux workstation security hardening integration (December 19)

Use the [integrated primary Linux workstation security validation plan](linux-workstation-hardening-labs.md) and [Phase 1 discovery procedure](linux-workstation-security-discovery.md) before the first read-only status capture. Overlapping catalogue IDs are cross-referenced; subsequent exercises remain gated by actual observations, approval, recovery and scope. No new reference labs or completion claims; formal live GRC audits remain deferred.


## DS-11 — enterprise identity engineering (COC Phase 10)

**Planning approved December 31, 2026; restricted supervised sandbox acceptance passed.** See [ROMULUS commissioning](romulus/commissioning.md) for 17/17 stopped-state checks, tested live dual-stack containment, supervised startup and runtime response, and remaining recovery gates. Windows guests, identity-service implementation and DS-11 completion remain open. First practical lab in the renewed program. [Historical Phase 10 evidence](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/b65c7bcd4e8455432ee42a668fd46fef7c0be0b8/phases/phase-10-identity-services/README.md) establishes a validated Windows Server 2025 and Windows 11 Enterprise pre-attack baseline in the former VirtualBox lab. Kali, logging validation, vulnerability management, investigation and closure remained pending. Rebuild deliberately on primary Linux workstation using KVM/libvirt, not by assuming the old images or snapshots still exist or are usable. Existing ARES references are future overlap only, not credit or a waiver of the training/Network+ gate.

### Build and validation sequence

| Stage | Hands-on deliverable | Acceptance evidence |
|---|---|---|
| 0. Resource and isolation preflight | Verify available virtualization support, free RAM/storage, host load, image provenance/license and isolated virtual network design; select sustainable guest allocations | Recorded actual capacity and headroom, explicit go/no-go, network diagram and rollback plan; no host changes until separately approved |
| 1. Enterprise Windows foundation | Windows Server 2025 and Windows 11 Enterprise evaluation guests; AD DS, DNS and domain join using synthetic identities | Domain health checks, DNS/service resolution and client secure channel; reproduce and troubleshoot a benign domain/DNS fault |
| 2. Identity administration | OUs, grouped role assignment, delegated administration, separate daily/admin/privileged identities, GPO and managed service identity | Expected/observed allowed and denied access, policy validation; standard account cannot administer; recovery access maintained |
| 3. Monitoring and detection | Guest-local Windows auditing, Sysmon and local/offline log processing; isolated Wazuh option only if needed and capacity permits | Relevant benign log fixtures, time correlation, reproducible positive/negative detection tests and false-positive notes; no production SIEM enrollment |
| 4. Kali and vulnerability assessment (separate gate) | Kali is explicitly retained as the isolated testing VM from COC; plan controlled authorized identity and vulnerability-validation exercises; assess Greenbone/OpenVAS feasibility or a smaller lab-only assessment tool | Owner-approved scope, isolation verification, resource and licensing review, clean restore path and telemetry before any exercise; adversary exercise execution remains deferred under existing training/Network+ gate; no exploitation or scanning of production |
| 5. Remediate and retest | Resolve observed benign configuration findings; apply approved lab-only changes and rerun same test cases | Before/after results, explained root cause, reproducible verification and residual limitations |
| 6. Recover and demonstrate | Document and perform controlled guest restoration/rebuild and compare post-recovery domain health | Measured recovery time, validated identity and client health, cleaned-up guests/network and sanitized case study; guest snapshots are not independent production backup verification |

Start with only the two Windows guests, then add Kali or isolated supporting services only when capacity and scope are accepted. A full concurrent SOC stack is not assumed viable. Prefer FOSS hypervisor and supporting tooling; Windows evaluation media is a scoped learning exception for authentic enterprise AD administration, subject to valid license, official provenance and evaluation expiration.

### Execution boundary

Private disposable lab network with no forwarding, bridge, routing to production/household/overlay, external listeners or production credentials/data. Default libvirt NAT is not sufficient. Updates and downloads, if required, use an explicitly reviewed clean provisioning path before isolation; no Internet access during validation exercises. Verify guest-to-host and guest-to-outside denial and stop on unexpected connectivity, resource pressure or monitoring failure. Do not alter production security policy or use primary Linux workstation itself as a target. Dedicated ARES infrastructure and adversary execution remain gated; no new hardware, subscriptions or live cloud. Before guest creation, approve preflight and rollback; before any later exercise, approve its distinct scope. No tabletop required for the initial build.

### Portfolio evidence

Deliver a sanitized topology, versioned guest provisioning/configuration artifacts as appropriate, identity and detection tests with expected versus observed results, actual troubleshooting and reasoned remediation, and measured guest recovery evidence. Explain why the chosen solution works and what remains untested. Link to existing reference IDs (INF-03, NET-02/05, SOC-02/06; future ARES overlap), updating their register only when scope is satisfied and verified. Never publish credentials, raw event data, secrets, local addresses or operational identifiers. Keep GRC evidence mapping brief (NIST CSF 2.0 and CIS v8.1 IG1); focus on demonstrable implementation skills rather than documentation volume. This lab neither duplicates ongoing production hardening nor asserts formal control compliance.
