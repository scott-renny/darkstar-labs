# ROMULUS — supervised operating runbook

Status: restricted supervised-workload procedure; no autonomous or hostile workloads. This public runbook describes the verified operating sequence, not private paths, command credentials or a production authorization. Use the approved root-owned local utilities and definitions on the authorized host.

## Before starting a session

- [ ] Confirm specific objective, owner approval, trusted media provenance and valid licenses.
- [ ] Confirm guests are stopped before changing firewall policy. Do not coordinate a lab session with planned production firewall maintenance.
- [ ] Confirm guest resource ceilings and host headroom; capture protected service, listener and firewall baselines.
- [ ] Verify root-owned policy, expected reference, guard, activation utility and checksums. Review guest network attachments, autostart state, confinement, console access and absence of host sharing or production credentials.
- [ ] Use the on-demand activation utility (`activate-policy`) to restore only the scoped lab tables if both are absent. If both exist, it must verify and do nothing. Partial or unexpected policy is a stop condition.
- [ ] Confirm the dedicated network is running or explicitly start only that approved network after the policy is valid. Verify it has no host IP, NAT, DHCP or unintended attachment. Do not use the default network.
- [ ] Run the approved read-only stopped-state assurance utility (`assure`) before starting guests. Its foundation baseline was 17/17 checks passed. A failure is a hold, not a reason to bypass the guard. This check requires the dedicated bridge to be present and empty; it is not meant to certify live guest isolation.
- [ ] Start the session-only runtime guard and confirm it is active; run its approved runtime check. Do not enable it at boot. Start only explicitly enrolled, approved guest definitions through libvirt, which invokes the startup guard. Capture the runtime confinement, network attachment and local console state. Keep guest and network autostart disabled.

The startup guard verifies approved guest identity, attachment, policy and active supervision. The separate runtime guard polls for policy or attachment deviation and requests force-stop of enrolled disposable guests on failure or loss of supervision. This is not instantaneous, physical isolation, or protection against privileged host compromise. Do not bypass either guard.

## During a session

Record expected behavior and a positive/negative test for the specific change. Use synthetic identities, data and logs. Keep sessions supervised; make no production changes to facilitate a lab. Compare results and explain deviations. Do not attach an external NIC, share host directories or connect the guest network to real services. Do not run real malware, vulnerability campaigns or hostile workloads in this shared-host environment.

Stop the exercise if policy or guest definition verification fails, unexpected connectivity occurs, host availability degrades, a security control stops working, production maintenance is required, or the approved scope changes. If containment is missing or supervision fails, verify enrolled guests were stopped; use authorized scoped emergency shutdown if necessary. If management is unavailable, escalate and treat containment as unverified. Do not continue testing or blindly restore over unknown rules.

## Shutdown and evidence

1. Save sanitized test results and record unresolved issues; gracefully shut down persistent guests. Force-stop only explicitly approved diskless disposable guests when needed.
2. Verify no test guest remains running, then stop session supervision. Confirm the containment policy, guard inactive state and capture post-session protected service and firewall state.
3. Compare baseline and final rule contents/order; distinguish runtime counter/handle churn from meaningful policy changes. Record and review differences rather than silently normalizing them away.
4. Shut down the dedicated network only when approved and no guests are attached; leave unrelated networks intact. Guest/network autostart remains disabled.
5. Record expected vs observed results, change decision, validation scope, limitations, rollback and local integrity manifests. Publish only a sanitized summary in the relevant lab record.

At restricted acceptance closeout both disposable guests are stopped, guard inactive, live policy installed and stopped-state assurance passed 17/17. Re-run it after shutdown. Actual internal IPv6 and synthetic guest boundary, independent namespace forwarding, and actual responses to supervision stop, restrictive policy drift and unexpected same-network interface passed. Complete live policy loss, cold-start and independent backup restoration remain unverified.

## Recovery and rollback

- When a host reboot or authorized maintenance removes the lab tables, do not start guests until the on-demand activation utility confirms the approved policy. Validate startup behavior and production health afterward.
- If a policy table is partial or differs, do not flush or overwrite unrelated rules. Inspect and resolve under scoped change control while guests remain stopped.
- If the startup hook rejects a guest, preserve its error and inspect the approved network definition, current policy and configuration integrity. Do not bypass it or weaken confinement.
- If a proposed hook change fails, restore the previously verified fail-closed hook and its integrity manifest, with guests stopped; retest before resuming.
- Reconcile policy-reference hash, startup and runtime guards and integrity manifests through the same reviewed change whenever containment changes. New guests require explicit enrollment, definition review, resource and recovery assessment before startup. Independent backup restoration and actual cold-start behavior are unverified; do not claim disaster recovery completion.

See [commissioning](commissioning.md) for the actual evidence and open acceptance criteria, and [DS-11](../redesigned-labs.md) for the approved Windows identity-learning scope.
