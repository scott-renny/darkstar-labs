# ROMULUS — commissioning and control validation

Checkpoint: 2026-12-31 local / 2027-01-01 UTC. Scope: sandbox foundation and benign disposable test guests only. **Restricted foundation milestone complete; not full security commissioning.** Windows provisioning has not started.

## Design and measured implementation

Existing hardware virtualization and installed KVM/QEMU, libvirt, UEFI firmware and software TPM capability were assessed before changing configuration. The host had approximately 24 GiB available memory before the test and approximately 21 GiB available with two disposable live guests running (3 GiB allocated per guest). These are observed snapshots, not capacity guarantees. Host Secure Boot and encrypted storage were present. Package versions were checked against cached candidates; current security-advisory disposition must be reassessed before any higher-risk exercise.

The pre-existing default network was preserved, its autostart disabled, and the local read-only hypervisor socket restricted to the authorized management group. No new remote management listeners or SSH exceptions were introduced. The dedicated virtual network was defined without host addresses, NAT, DHCP or configured forwarding; its autostart and guest autostart were left disabled. Host-side bridge and IP-layer rules were placed in separate lab-owned tables without flushing unrelated firewall policy. Two diskless disposable guests booted official Linux Mint live media after signed checksum and media hash verification. Their running processes were observed as non-root, individually AppArmor-confined, without effective capabilities, with NoNewPrivs and seccomp filter mode. Guest UEFI Secure Boot was observed enabled.

## Evidence ledger (sanitized)

| ID | Test | Observation | Assessment |
|---|---|---|---|
| R-01 | Host virtualization and resources | Hardware virtualization, KVM device access and relevant host checks passed; secure-guest support warning remains distinct from observed Secure Boot | Scoped pass |
| R-02 | Media provenance and guest runtime | Signed checksum manifest matched pinned fingerprint; ISO hash matched; two disposable guests booted; non-root process confinement and Secure Boot observed | Scoped pass |
| R-03 | Internal IPv4, actual guests | 3/3 ICMP replies; 0% loss; mean RTT 0.277 ms; connected subnet only, no default gateway shown | Pass |
| R-04 | Actual guest synthetic boundary test | 5 transmitted, 0 replies; temporary route and neighbor entry subsequently removed; bridge input/output counters later nonzero | No replies observed; exact probe-to-counter attribution unavailable |
| R-05 | Host firewall regression | Ordered rule comparisons and non-rule object comparisons passed at the captured acceptance checkpoints; protected production services active; selected WAF artifact integrity and reserved listener checks passed at earlier checkpoints | Scoped pass, not blanket service assurance |
| R-06 | Policy staging and restore | Policy loaded in a temporary network namespace; initial restore succeeded; repeated activation was a no-op; partially missing policy was rejected | Pass in simulated namespace; host reboot restoration not performed |
| R-07 | Startup authorization | Real libvirt invalid diskless, networkless guest rejected by named hook; compliant guest started after compatibility correction and was stopped; direct missing-policy test rejected in isolated namespace | Pass within startup scope; no real live firewall removal test |
| R-08 | Simulated IPv6 internal path | 3/3 ICMP replies; 0% loss; mean RTT 0.029 ms | Pass in independent namespace, not actual guest IPv6 |
| R-09 | Simulated IPv6 guest-to-host | 3 transmitted, 0 replies; bridge input counter 11 → 15, IP-layer input 0 → 0 | Pass; counter delta includes possible background traffic |
| R-10 | Simulated IPv6 host-to-guest | 3 transmitted, 0 replies; bridge output 0 → 0, IP-layer output 6 → 10 | Pass; output blocked at IP layer; bridge output not independently exercised by this probe |
| R-11 | Final IPv6-test regression | Host firewall before/after exact match, six protected service active states and evidence-manifest checks passed | Scoped pass |
| R-12 | Reusable stopped-state control assurance and foundation closeout | 17 checks passed, 0 failed; 2 defined disposable guests stopped; host firewall before/after exact match; configuration and evidence manifests verified | Restricted foundation accepted; point-in-time checks only |

Local evidence is retained in access-restricted checkpoint directories with integrity manifests. The public ledger summarizes user-observed terminal output and screenshots; it is not a publication of raw system evidence.

## Engineering decisions, failures and corrective actions

1. **Do not assume a stopped daemon means a stopped virtual network.** Activation exposed a pre-existing active default NAT network. The bridge was empty; the network was preserved rather than removed. Its autostart was disabled and the new sandbox uses only the dedicated network.
2. **Do not mistake firewall object churn for policy change.** An initial strict comparison failed because socket activation re-created and reordered libvirt-managed rules. The new lab tables were rolled back. The next attempt settled the daemon before recording the baseline, and unrelated objects matched exactly. Subsequent chain comparisons preserved rule order while discounting runtime handles.
3. **Do not compromise management policy for convenience.** Remote virtual keyboard injection caused repeated input and a disposable guest needed a power-cycle. The input pacing was corrected; no SSH forwarding restrictions or management listeners were relaxed.
4. **Avoid competing firewall managers.** The standard nftables service was disabled and its global configuration/stop behavior used a ruleset flush. It was not enabled. The existing scoped IPS policy had no detected reference to the lab tables or global flush. Lab policy is restored on demand, never by a global firewall reload.
5. **Fail closed, then fix compatibility.** The first installed startup hook rejected the invalid guest correctly but denied a compliant guest because it could not execute a custom helper. Direct root execution worked. The effective AppArmor profile permitted the normal nft executable; the hook was simplified to inspect and hash canonical rule text directly. The compliant libvirt startup then passed, with production services and firewall unchanged. No AppArmor profile or broad filesystem permission changes were made. The permission-denial cause was not conclusively logged by AppArmor.
6. **Measure the correct firewall layer.** The initial IPv6 host-to-guest test showed no replies but no bridge-output counter increase, so its acceptance assertion failed. The retest measured both bridge and IP-layer counters and established an IP-layer output drop while bridge output remained zero. The initial failure was not reported as a completed test.
7. **Keep operational evidence separate from portfolio claims.** The two disposable guests were stopped. No Windows guest, dedicated adversary infrastructure, independent backup or continuous policy watcher was deployed.

## Reusable stopped-state control assurance

A root-owned, read-only utility now checks the authorized host and execution context, configuration integrity, live policy, installed startup guard, isolated network definition and autostart, unaddressed bridge and host bridge IPv6 state, related guest definitions and autostart, empty bridge membership, and six protected operational service active states. The closeout run reported 17 passed, 0 failed. Both diskless disposable guest definitions were retained and stopped. A separate before/after firewall comparison was an exact match and the closeout evidence manifest verified. No production services were restarted or live firewall rules changed in this step.

This utility is a stopped-state readiness assessment, not a full active guest test suite, runtime monitor, automatic remediation mechanism, reboot recovery test, or proof that a running workload remains contained. Any failure is a hold for review. It does not replay adversary exercises or re-test the startup hook's rejection behavior on each run.

## Restricted operating position

Trusted, supervised experiments may be considered only after a fresh policy and approved guest-definition check, within separately approved workload/resource limits. No unrestricted hostile systems, real malware, exploitation, production scanning, credential reuse, bridges to live networks, or internet-facing honeynets. Stop lab guests before production firewall maintenance. Direct guest hot-plug or network reconfiguration is outside the validated startup guard scope.

### Open acceptance gates

- Actual libvirt guest IPv6 validation; simulated namespace results are not a substitute.
- Independent exercise of cross-network forwarding deny rules, including alternate traffic paths; their counters were zero in the IPv6 simulation.
- Continuous runtime assurance and behavior under unexpected firewall removal; the startup gate does not supervise running guests.
- Host reboot, explicit policy restoration and cold-start validation in a separately scheduled change window; independent backup restoration is not verified.
- Fresh package/security-advisory and resource assessment before introducing Windows or any new workload.
- Final full-scope acceptance review and later disposable guest cleanup; the reusable stopped-state report has passed. No DS-11 or reference-lab completion credit claimed.

## Control-alignment examples (not compliance)

| Objective | Example alignment | Evidence |
|---|---|---|
| Secure platform configuration | NIST CSF PR.PS; CIS v8.1 Control 4 | R-01/R-02/R-07 |
| Technical infrastructure resilience | NIST CSF PR.IR | R-03/R-04/R-06/R-08–R-10 |
| Asset and configuration evidence | NIST CSF ID.AM; CIS Controls 1/2 | Scoped inventory, media provenance and integrity manifests |
| Risk-informed change oversight | NIST CSF GV.RM/ID.RA | Decision records, failed tests, explicit residual limits |

External resources: [libvirt hooks](https://libvirt.org/hooks.html), [nftables bridge filtering](https://wiki.nftables.org/wiki-nftables/index.php/Bridge_filtering), [netfilter hooks](https://wiki.nftables.org/wiki-nftables/index.php/Netfilter_hooks), [NIST CSF 2.0](https://www.nist.gov/cyberframework), [CIS Controls](https://www.cisecurity.org/controls). See the existing [engineering standards](../engineering-standards.md) and [DS-11 plan](../redesigned-labs.md) for learning boundaries.
