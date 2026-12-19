# MAIN-01 security discovery — Phase 1 procedure

**Prepared:** 2026-12-19 · **Status:** ready for owner-controlled execution, not executed.  
**Existing lab references:** DS-02, DS-09, INF-01, INF-02, INF-07, NET-04, NET-06, SOC-01, GRC-01/03/09. This is an observation supporting those exercises; it does not complete their individual acceptance. See the [integrated plan](main-01-hardening-labs.md).

## Objective and preconditions

Record current observed platform, hardware trust, health, listeners, firewall status, container status and audit subsystem before proposing any changes. Compare with the owning workstation's [acceptance matrix](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/testing/test-plan.md) and [commissioning journal](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/build/commissioning-journal.md). Previous results are historical, not current assurance. Formal live GRC audits remain on their existing schedule; this is engineering discovery.

- Owner administers the approved workstation through an already authorized SSH connection. Verify the prompt/host is the intended MAIN-01 before continuing; no alternate access or new firewall opening.
- Use authorized sudo only. These commands read status; normal authentication and audit log events may be generated. No installs, network policy updates, package metadata refresh, service restart, snapshot, reboot, scanning or configuration write.
- Resource ceiling: one sequential status pass (target under two minutes excluding legitimate interactive authentication), no load generation, no raw packet capture, no recursive filesystem scans, no new network connections beyond authorized SSH. Stop on unexpected host, loss of remote access, sudo authentication failure, a time-consuming command or other unexpected behavior. Record unavailable commands rather than installing them.
- Do not enter credentials anywhere except genuine local prompts on your own system. Never share or commit secrets, keys, raw logs, internal topology, hardware serials, identifiers or full effective private configuration.

## Step 1 — Initial status capture

On the authorized **LT-01** PowerShell terminal, use the existing alias if not already connected: `ssh darkstar-main-01`. Verify the destination before running the following single block on **MAIN-01**, in Bash. Wait for operator/reviewer assessment after this block; no subsequent procedure is authorized by this page.

```bash
echo "=== SYSTEM BASELINE ==="
hostname
grep '^PRETTY_NAME=' /etc/os-release
uname -r
uptime
df -h /

echo "=== SECURE BOOT ==="
mokutil --sb-state

echo "=== FAILED SERVICES ==="
systemctl --failed --no-pager

echo "=== CORE SECURITY AND ENGINEERING SERVICES ==="
for service in ssh tailscaled docker wazuh-agent auditd ollama; do
    printf "%-20s active=%-12s enabled=%s\n" \
        "$service" \
        "$(systemctl is-active "$service")" \
        "$(systemctl is-enabled "$service" 2>/dev/null)"
done

echo "=== SSH CONFIGURATION VALIDATION ==="
sudo sshd -t && echo "SSH configuration syntax: PASS"

echo "=== FIREWALL BASELINE ==="
sudo ufw status verbose

echo "=== NETWORK LISTENERS ==="
sudo ss -lntup

echo "=== DOCKER ENGINE VERSION ==="
sudo docker version --format '{{.Server.Version}}'

echo "=== CONTAINER HEALTH AND PORT BINDINGS ==="
sudo docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'

echo "=== AUDIT SUBSYSTEM ==="
sudo auditctl -s

echo "=== APPARMOR STATUS ==="
sudo aa-status --enabled && echo "AppArmor: ENABLED"
```

If the first host check is not the expected workstation, stop before performing the privileged checks. Preserve the original authenticated session. Read-only does not mean zero events are generated; ordinary system/audit logs may record the privileged observations.

## Expected observations and result worksheet

Complete the actual/result columns only after the real command output is reviewed. These test IDs are internal observation labels, not new counted labs.

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-01 host/OS/kernel | Intended host; OS and kernel identifiable; compare against recorded scope | Pending | Planned |
| P1-02 uptime and root space | Recorded uptime and available filesystem capacity; review unexpected pressure or changes | Pending | Planned |
| P1-03 Secure Boot | State reported and consistent with approved baseline; unknown is not a pass | Pending | Planned |
| P1-04 failed units | No unexplained failures, or identify and record deviations | Pending | Planned |
| P1-05 core service state | Compare active and enabled state individually against the approved service baseline; intentionally static/indirect unit states require context | Pending | Planned |
| P1-06 SSH syntax | Validation succeeds; effective policy and denial tests still separate | Pending | Planned |
| P1-07 UFW and listeners | Status/policies and listener inventory recorded; expected/restricted bindings checked privately; not proof of complete network filtering | Pending | Planned |
| P1-08 container engine/workloads | Actual engine version, container health where defined, published bindings and recognized workloads captured; running does not prove application health | Pending | Planned |
| P1-09 audit status | Status returned; review enabled state, backlog, failure mode and lost counters; rules and central delivery still separate | Pending | Planned |
| P1-10 AppArmor | Enabled state reported; profile coverage/enforcement still separate | Pending | Planned |

**Acceptance for this initial observation:** the intended host was identified, each required check produced usable evidence or a documented blocker, the existing authorized session remained available, anomalies were classified for follow-up, the output was protected, and no configuration change occurred. A specific control can fail without invalidating the observation itself. There are intentionally no active negative-path tests during Step 1; those tests are separately gated in Phase 2 and later work packages. Do not treat missing or incomplete output as compliant.

## Evidence and next review

Record observation time (include time zone), authorized scope, commands/results, limitations, and reviewer decisions. Keep raw output privately if needed; redact consistently before sharing outside the private operational boundary. Preserve loopback versus wildcard versus interface-specific binding distinctions, protocol/port and status; substitute stable placeholders for private addresses, user/peer names and paths. Report unexpected findings privately, not in public Git.

Map this one result to relevant catalogue references and existing private GRC evidence/assessment records; do not create new formal evidence or control closure solely on procedure preparation. There is no test fixture to clean up and no reconfiguration to roll back. Normal sudo/audit logs must not be deleted.

The next reviewed steps will be selected from: effective SSH/access and rule-set review; targeted package/security version and trust review; audit rules/log collection inspection; current posture assessment; recovery readiness. Each is read-only initially, with scoped output redaction and separate approvals before changes. No formal benchmark, penetration test, EDR, antivirus, IDS, credential change, lab completion or recovery acceptance is implied by this status capture.
