# MAIN-01 — initial risk-based Linux audit baseline

**Prepared:** 2026-12-19 · **Status:** runtime trial planned, not executed; persistence separately gated. Existing references DS-02/09, INF-07, SOC-01/06, GRC-03/08/09. Private change CHG-REC-021; prior evidence EVD-0021/EVD-0022. No new lab ID/complete claim. [Prior Wazuh validation](main-01-wazuh-audit-collection.md) proved one benign positive endpoint-to-manager audit alert and local negative control; no full coverage or formal audit claimed.

## Initial rule selection

Use narrowly scoped file/path and recursive directory write/attribute watches, not reads, unfiltered execve, bulk network auditing, broad /etc or home monitoring, immutable mode or automated blocking. Use standard audit-wazuh-w:write key verified on manager; combined wa means attribute changes share write-alert mapping, not a distinct attribute rule. Audit records can include process metadata/arguments concerning matched operations; do not include secrets in commands/tests or public evidence. Wazuh FIM complements these audit rules (actor/process attribution); avoid duplicating broad coverage. Use both b64 and b32 for x86-64 native/compat syscall paths; acceptance is loading both, not proof every ABI or atomic file replacement behavior tested. Check target path existence/types. Exact file watches track filesystem objects; subsequent package changes/replacement and directory recursion behavior require verification. See [Ubuntu Noble auditctl](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html) and [Wazuh audit key mapping](https://documentation.wazuh.com/4.14/user-manual/capabilities/system-calls-monitoring/audit-configuration.html).

| Risk area | Targets | Rationale |
|---|---|---|
| Local identity | /etc/passwd, /etc/group, /etc/shadow, /etc/gshadow | Account/group/password metadata changes (not file reads/contents) |
| Privilege and authentication | /etc/sudoers, /etc/sudoers.d, /etc/pam.d | Authorization and PAM configuration writes |
| Remote administration | /etc/ssh | Changes to SSH configuration and host key files; does not alter access |
| Host firewall | /etc/default/ufw, /etc/ufw | Changes to firewall configuration; does not alter network filtering |
| Service persistence | /etc/systemd/system | Local service and unit configuration modifications |
| Monitoring integrity | /etc/audit, /var/ossec/etc/ossec.conf | Audit and agent policy changes |

13 targets × 2 architectures = 26 scoped rules. No full filesystem scans, no audit daemon/agent restart, no network/boot/package change. Only runtime trial; **do not use augenrules --load, auditctl -D, or immutable mode.** Existing audit config and persistent source must still match verified before-state, one existing component only, audit enabled=1, no lost events, no loaded rules. Root-only candidate creation, explicit typed LOAD, exact per-rule append, read-only list/count and state check, six core services active. On failure remove only successfully added rules in reverse order; never clear all rules. Retain candidate privately. If terminal/power interruption or unexpected rule state, stop and inspect exact current list, remove only matching trial rules using identical arguments with -d in place of -a; do not delete unrelated rules. Same-disk rollback, no independent backup. No untrusted or abusive event simulation. Resource ceiling: 26 rules only, one read-only service pass, no workload generation; stop on unexpected loss, unstable SSH, significant load or unrelated service degradation. Both auth/SSH/UFW are monitored for changes only; no access policy modifications.

## Runtime trial

Substitute the privately confirmed RB-01 root-only backup directory. This script writes only a candidate under the existing protected directory, loads 26 runtime-only rules after approval, and retains them only if all checks pass. It does not change any persistent audit file. Kernel load verifies actual rule acceptance; there is no dry-run rule syntax claim. Compare listed rule count/key and actual paths/architectures when reviewing output.

```bash
ROLLBACK_DIR='<verified root-only rollback directory>'
if [ "$(hostname -s)" = "darkstar-main-01" ]; then
    sudo bash -s -- "$ROLLBACK_DIR" <<'BASH'
set -euo pipefail
umask 077
base=$1

echo "=== AUDIT BASELINE GUARDS ==="
[[ "$(uname -m)" == x86_64 ]]
[[ "$base" == /root/darkstar-main-01-prechange.* && -d "$base" && ! -L "$base" ]]
[[ "$(stat -c '%a:%u' -- "$base")" == 700:0 ]]
for path in /etc/audit/auditd.conf /etc/audit/rules.d/audit.rules /etc/audit/audit.rules; do
    cmp -s -- "$path" "$base/before/${path#/}" || { echo "STOP: audit config differs from backup: $path"; exit 1; }
done
shopt -s nullglob
components=(/etc/audit/rules.d/*.rules)
[[ "${#components[@]}" -eq 1 && "${components[0]}" == /etc/audit/rules.d/audit.rules ]]
state=$(auditctl -s)
printf '%s\n' "$state" | grep -E '^(enabled|lost|backlog) '
grep -qx 'enabled 1' <<< "$state"
grep -qx 'lost 0' <<< "$state"
stat -c 'Audit log bytes before trial=%s' /var/log/audit/audit.log
before=$(auditctl -l)
[[ "$before" == "No rules" ]] || { echo "STOP: unexpected runtime rules"; exit 1; }
systemctl is-active --quiet auditd
systemctl is-active --quiet wazuh-agent

files=(
    /etc/passwd
    /etc/group
    /etc/shadow
    /etc/gshadow
    /etc/sudoers
    /etc/default/ufw
    /var/ossec/etc/ossec.conf
)
dirs=(
    /etc/sudoers.d
    /etc/ssh
    /etc/pam.d
    /etc/ufw
    /etc/systemd/system
    /etc/audit
)
for path in "${files[@]}"; do
    [[ -f "$path" && ! -L "$path" ]] || { echo "STOP: expected regular file: $path"; exit 1; }
done
for path in "${dirs[@]}"; do
    [[ -d "$path" && ! -L "$path" ]] || { echo "STOP: expected directory: $path"; exit 1; }
done

echo "=== PREPARE SCOPED AUDIT POLICY ==="
candidate=$(mktemp "$base/audit-runtime-policy.XXXXXXXX")
for arch in b64 b32; do
    for path in "${files[@]}"; do
        printf '%s\n' "-a always,exit -F arch=$arch -F path=$path -F perm=wa -k audit-wazuh-w"
    done
    for path in "${dirs[@]}"; do
        printf '%s\n' "-a always,exit -F arch=$arch -F dir=$path -F perm=wa -k audit-wazuh-w"
    done
done > "$candidate"
expected=$(wc -l < "$candidate")
printf 'Candidate file: %s\nExpected runtime rules: %s\n' "$candidate" "$expected"
cat "$candidate"

printf 'Type LOAD to approve runtime-only audit rules (no persistent change): '
read -r approval </dev/tty
[[ "$approval" == LOAD ]] || { echo "Cancelled; no runtime rules loaded."; exit 0; }
[[ "$(auditctl -l)" == "$before" ]] || { echo "STOP: rule baseline changed"; exit 1; }

loaded=()
keep=0
rollback_on_exit() {
    rc=$?
    trap - EXIT
    if (( !keep )); then
        echo "=== REMOVE ONLY RULES ADDED BY THIS TRIAL ==="
        failed=0
        for ((j=${#loaded[@]}-1; j>=0; j--)); do
            read -r -a args <<< "${loaded[j]}"
            args[0]=-d
            if ! auditctl "${args[@]}"; then failed=1; fi
        done
        if (( failed )) || [[ "$(auditctl -l)" != "$before" ]]; then
            echo "STOP: exact rollback requires review; candidate retained."
            rc=1
        else
            echo "Original runtime rule baseline restored."
        fi
    fi
    exit "$rc"
}
trap rollback_on_exit EXIT

echo "=== LOAD RUNTIME RULES ==="
while IFS= read -r line; do
    read -r -a args <<< "$line"
    auditctl "${args[@]}"
    loaded+=("$line")
done < "$candidate"

echo "=== VERIFY LOADED POLICY ==="
runtime=$(auditctl -l)
printf '%s\n' "$runtime"
[[ "$(printf '%s\n' "$runtime" | grep -c '^-a always,exit ')" -eq "$expected" ]]
[[ "$(printf '%s\n' "$runtime" | grep -c -- '-F key=audit-wazuh-w')" -eq "$expected" ]]
sleep 3
state=$(auditctl -s)
printf '%s\n' "$state" | grep -E '^(enabled|lost|backlog|backlog_limit) '
grep -qx 'enabled 1' <<< "$state"
grep -qx 'lost 0' <<< "$state"

stat -c 'Audit log bytes after initial trial=%s' /var/log/audit/audit.log
echo "=== CORE SERVICE HEALTH ==="
for service in ssh tailscaled auditd wazuh-agent docker ollama; do
    systemctl is-active --quiet "$service"
    printf '%-20s active\n' "$service"
done
keep=1
printf 'Runtime policy: PASS (%s rules).\n' "$expected"
echo "Persistent audit rules unchanged; no services restarted."
printf 'Retain candidate for persistence review: %s\n' "$candidate"
BASH
else
    echo "STOP: this block belongs on MAIN-01."
fi
```

| Test | Expected | Actual | Result |
|---|---|---|---|
| AB-01 baseline | Existing persistent before-state intact, no loaded rules, all 13 targets present, 26 candidate rules | Pending | Planned |
| AB-02 runtime | Explicit LOAD, 26 rules accepted and mapped key listed; no persistent modification | Pending | Planned |
| AB-03 health | Enabled mutable audit, lost=0, backlog measured, six services active | Pending | Planned |
| AB-04 persistence | Separate approval after scoped trial, verify current rule identity and original config, compile one new component with augenrules (without --load), validate merged output | Pending | Planned |
| AB-05 operational follow-up | Measure audit size/loss/backlog and manager receipt of legitimate change, verify startup persistence only with approved reboot/recovery, tuning and retention | Pending | Planned |

Runtime trial is deliberately separate from persistence: [augenrules](https://manpages.ubuntu.com/manpages/noble/man8/augenrules.8.html) merges components; --load loads the rules and the existing baseline has -D. Avoid globally clearing/reloading just to persist a validated runtime ruleset. Subsequent step will use the exact reviewed candidate and generate the persistent rule file without loading again; verify both. Retention/thresholds and other controls remain unaccepted. No high-impact changes or reboot pending independent recovery.

Synthetic preflight: Bash syntax and empty rollback-list handling passed in the separate assistant workspace. Actual audit rule acceptance, path types and resource impact are not verified until MAIN-01 runs the trial.
