# Redesigned COC labs — DARKSTAR implementation

These are proposed implementation and validation projects derived from historical COC outcomes. Execution status is recorded below where evidence exists; other entries remain proposed. Use the smallest useful scope, existing equipment and authoritative system repositories for operational implementation. Lab definitions, procedures, validation and sanitized evidence belong in DARKSTAR-LABS. No automatic deployment.

| ID | COC foundation | DARKSTAR implementation | Acceptance |
|---|---|---|---|
| DS-01 | Phase 8 hardware security keys | MAIN-01 hardware-backed authentication | Inventory key model and supported interfaces; verify supported FIDO2/WebAuthn accounts; test recovery and spare/fallback before enforcing; evaluate Linux PAM or SSH hardware-backed keys separately |
| DS-02 | Phases 1–2 Ubuntu baseline | MAIN-01 Linux Mint hardening review | Verify existing encryption, Secure Boot, firewall, SSH and patch controls; document gaps without repeating passed tests |
| DS-03 | Phase 3 Compose platform | HOST-01 service migration and recovery | Validate persistent volumes, restricted listeners, bounded logs, restart and rollback |
| DS-04 | Phase 4 remote access | DARKSTAR-NET NetBird migration pilot | Test authorized paths, denied paths, fallback and reboot; preserve Tailscale until accepted |
| DS-05 | Phase 4 DNS and firewall | DARKSTAR-NET segmentation and DNS resilience | Validate household continuity, permitted and denied flows, rollback |
| DS-06 | Phase 5 Restic and SMB | DARKSTAR-GRC recovery validation | Restore representative data in sandbox, compare hashes, measure RTO/RPO; independent backup implementation waits for DRP |
| DS-07 | Phase 6 NET-WATCH | Reassess network visibility and profile controls in DARKSTAR-NOSTROMO | Confirm actual need, current dependencies, inherited findings and safe enforcement; no automatic redeployment |
| DS-08 | Phase 7 telemetry | Right-sized DARKSTAR observability | Measure resource use, prove collection and alert delivery, avoid duplicate platforms |
| DS-09 | Phase 8 endpoint security | MAIN-01 and LT-01 endpoint assurance | Verify platform-specific controls and exceptions; avoid duplicate agents |
| DS-10 | Phase 9 Nextcloud | HOST-01 private cloud migration | Test TLS trust, sync, antivirus failure handling, database restore and reboot |
| DS-11 | Phase 10 identity baseline | ARES isolated AD lab redesign | Rebuild privilege separation and audit baseline, then authorized defensive validation; deferred until training and Network+ |
| DS-12 | Phase 0 governance | GRC control and evidence reconciliation | Map existing evidence to NIST CSF and CIS IG1, record gaps and avoid duplicate records |

## DS-01 — hardware security key on DARKSTAR-MAIN-01

Objective: improve account and administrative authentication without creating a workstation lockout or compromising recovery.

1. Inventory existing key(s), model, firmware, USB/NFC support and enrolled services. Confirm spare or independent recovery methods; never publish identifiers or recovery codes.
2. Review current Bitwarden, GitHub and other account enrollment. Test browser WebAuthn with an existing supported account and verify recovery access before changing enforcement.
3. Evaluate FIDO2-backed OpenSSH keys separately from existing Bitwarden SSH agent keys. Do not replace working keys until a fresh authorized connection and fallback are tested.
4. Evaluate Linux login/sudo PAM integration only if it provides a clear benefit and is supported by the key. Test in a disposable VM first, preserve an administrative recovery path, and avoid mandatory enforcement until approved.
5. Keep LUKS recovery independent. Hardware-token disk unlock is optional, requires separate compatibility and recovery assessment, and is not authorized by this lab plan.
6. Record positive and negative tests, removal/recovery behavior, residual risks and rollback in DARKSTAR-LABS; link to MAIN-01 operational records. Use existing keys before considering purchases.

Source: [COC endpoint engineering](https://github.com/scott-renny/cyber-operations-center-engineering-program/tree/main/phases/phase-08-endpoint-engineering). See [historical evidence](historical-labs.md) and [planned catalogue](lab-catalogue.md).

## DS-01 progress — 2026-12-13

Approved; paused for repository work. TrustKey T110 USB detection and installed libfido2 library verified. Functional FIDO2 communication, enrollment and recovery testing remain open. No authentication changes made. Resume with diagnostic utilities and normal-user token enumeration. Historical workstation-associated key strategy: [ADR-009](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/docs/decisions/ADR-009-workstation-associated-hardware-security-keys.md).

## MAIN-01 security hardening integration (December 19)

Use the [integrated MAIN-01 security validation plan](main-01-hardening-labs.md) and [Phase 1 discovery procedure](main-01-security-discovery.md) before the first read-only status capture. Overlapping catalogue IDs are cross-referenced; subsequent exercises remain gated by actual observations, approval, recovery and scope. No new reference labs or completion claims; formal live GRC audits remain deferred.
