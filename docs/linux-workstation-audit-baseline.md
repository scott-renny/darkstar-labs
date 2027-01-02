# Linux workstation — initial risk-based Linux audit baseline

> **Public sanitization notice:** This is a sanitized engineering record. Internal hostnames, SSH aliases and personal home-directory paths have been replaced with placeholders such as `WORKSTATION_HOSTNAME`, `LEGACY_SERVER_HOSTNAME`, `LEGACY_SERVER_SSH_ALIAS` and `LOCAL_USER`. Command examples containing these placeholders are illustrative and are **not executable as published**. Do not run them unchanged; use the private operational record and verify the target, scope, rollback and approval before any live action.

**Prepared:** 2026-12-19 · **Status:** runtime trial and persistent configuration preparation passed (scoped); local actual policy events and volume snapshot passed; manager receipt passed (3/3 actual events); retention and boot validation pending. Existing references DS-02/09, INF-07, SOC-01/06, GRC-03/08/09. Private change CHG-REC-021; prior evidence EVD-0021/EVD-0022; runtime evidence EVD-0023; persistence evidence EVD-0024; local operational observation EVD-0025; manager correlation EVD-0026. No new lab ID/complete claim. [Prior Wazuh validation](linux-workstation-wazuh-audit-collection.md) proved one benign positive endpoint-to-manager audit alert and local negative control; no full coverage or formal audit claimed.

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
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$ROLLBACK_DIR" <<'BASH'
set -euo pipefail
umask 077
base=$1

echo "=== AUDIT BASELINE GUARDS ==="
[[ "$(uname -m)" == x86_64 ]]
[[ "$base" == /root/WORKSTATION_HOSTNAME-prechange.* && -d "$base" && ! -L "$base" ]]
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
    echo "STOP: this block belongs on Linux workstation."
fi
```

| Test | Expected | Actual | Result |
|---|---|---|---|
| AB-01 baseline | Existing persistent before-state intact, no loaded rules, all 13 targets present, 26 candidate rules | Confirmed all preconditions; candidate 26 lines | Passed (scoped) |
| AB-02 runtime | Explicit LOAD, 26 rules accepted and mapped key listed; no persistent modification | Operator approved; all 26 b64/b32 rules listed, exact target/key reviewed | Passed (scoped) |
| AB-03 health | Enabled mutable audit, lost=0, backlog measured, six services active | enabled 1, lost/backlog 0, six active services; log +32,449 bytes during trial | Passed (scoped) |
| AB-04 persistence | Separate approval after scoped trial, verify current rule identity and original config, compile one new component with augenrules (without --load), validate merged output | Approved; component and generated comparison passed, active list unchanged | Passed (scoped) |
| AB-05 operational follow-up | Measure audit size/loss/backlog and manager receipt of legitimate change, verify startup persistence only with approved reboot/recovery, tuning and retention | Pending | Planned |

Runtime trial is deliberately separate from persistence: [augenrules](https://manpages.ubuntu.com/manpages/noble/man8/augenrules.8.html) merges components; --load loads the rules and the existing baseline has -D. Avoid globally clearing/reloading just to persist a validated runtime ruleset. Subsequent step will use the exact reviewed candidate and generate the persistent rule file without loading again; verify both. Retention/thresholds and other controls remain unaccepted. No high-impact changes or reboot pending independent recovery.

Synthetic preflight: Bash syntax and empty rollback-list handling passed in the separate assistant workspace. Actual audit rule acceptance, path types and resource impact are not verified until Linux workstation runs the trial.

## AB-04 — persist exact validated policy (passed, scoped)

AB-01–03 passed: operator LOAD, 26 expected file/directory rules (both b64 and b32) loaded and reviewed; mutable enabled=1, lost/backlog=0, backlog limit 8192; all six core services active, no restart. Audit log bytes 699114 to 731563 (+32449 during short trial including rule additions; not steady-state rate or long-term capacity evidence). Candidate path recorded privately. Persistent rules still unchanged. **This step writes one new component and regenerates the combined rules file but does not load it.** Use the [Noble augenrules 3.1.2 manual](https://manpages.ubuntu.com/manpages/noble/man8/augenrules.8.html): ordinary augenrules merges components; --check compares; --load performs kernel load, deliberately omitted. Baseline includes -D and existing control directives; do not remove or globally reload them. Require exact recorded candidate root-only regular mode 0600, compare current kernel list normalized solely for observed auditctl -S all and -F key spelling, all 26 rules match in order. Verify original auditd, source and generated files identical to saved baseline, only one old component, target absent. Typed PERSIST. Atomically create new /etc/audit/rules.d/50-darkstar-security.rules with root:root 0600 and no overwrite, verify candidate content. Run augenrules alone, compare sorted active generated lines to original generated directives plus exact candidate; verify --check and unchanged runtime list, lost=0, service health and descriptive auditd startup properties. Start-up property does not prove a boot test. No edits to auditd.conf, access controls, package install, global reset, runtime reload, immutable mode or reboot. Automatic best-effort rollback on failure removes only exact new component and restores saved generated file atomically if no concurrent component changes; leaves already validated runtime rules in place. If interruption/rollback failure, stop and inspect files/runtime, remove only matching new component, restore verified original combined file (not auditctl -R or augenrules --load), then compare runtime list and system services; no independent backup claim. No raw logs, bounded operation, stop on loss, unexpected state or workload impact. Use exact private path from trial, not latest-file heuristic.

```bash
ROLLBACK_DIR='<verified root-only rollback directory>'
CANDIDATE='<validated runtime policy file>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$ROLLBACK_DIR" "$CANDIDATE" <<'BASH'
set -euo pipefail
umask 077
base=$1
candidate=$2
persistent=/etc/audit/rules.d/50-darkstar-security.rules
generated=/etc/audit/audit.rules
saved_generated="$base/before/etc/audit/audit.rules"

echo "=== VERIFY APPROVED RUNTIME POLICY ==="
[[ "$base" == /root/WORKSTATION_HOSTNAME-prechange.* && -d "$base" && ! -L "$base" ]]
[[ "$(stat -c '%a:%u' -- "$base")" == 700:0 ]]
[[ "$candidate" == "$base"/audit-runtime-policy.* && -f "$candidate" && ! -L "$candidate" ]]
[[ "$(stat -c '%a:%u' -- "$candidate")" == 600:0 ]]
[[ "$(wc -l < "$candidate")" -eq 26 ]]
for path in /etc/audit/auditd.conf /etc/audit/rules.d/audit.rules "$generated"; do
    cmp -s -- "$path" "$base/before/${path#/}" || { echo "STOP: baseline changed: $path"; exit 1; }
done
shopt -s nullglob
components=(/etc/audit/rules.d/*.rules)
[[ "${#components[@]}" -eq 1 && "${components[0]}" == /etc/audit/rules.d/audit.rules ]]
[[ ! -e "$persistent" && ! -L "$persistent" ]]
command -v augenrules >/dev/null
runtime=$(auditctl -l)
normalize() { sed -e 's/ -S all / /g' -e 's/ -F key=/ -k /g'; }
cmp -s -- "$candidate" <(printf '%s\n' "$runtime" | normalize) ||
    { echo "STOP: active rules do not exactly match the approved candidate"; exit 1; }

state=$(auditctl -s)
printf '%s\n' "$state" | grep -E '^(enabled|lost|backlog|backlog_limit) '
grep -qx 'enabled 1' <<< "$state"
grep -qx 'lost 0' <<< "$state"
stat -c 'Audit log bytes before persistence=%s' /var/log/audit/audit.log
echo "Runtime candidate comparison: PASS"

printf 'Type PERSIST to save the validated rules without reloading them: '
read -r approval </dev/tty
[[ "$approval" == PERSIST ]] || { echo "Cancelled; runtime rules unchanged."; exit 0; }
[[ "$(auditctl -l)" == "$runtime" ]]
[[ ! -e "$persistent" && ! -L "$persistent" ]]
cmp -s -- "$generated" "$saved_generated"

created=0
merge_attempted=0
accepted=0
temp=''
rollback_on_exit() {
    rc=$?
    trap - EXIT
    if [[ -n "$temp" ]]; then rm -f -- "$temp" || true; fi
    if (( !accepted )); then
        echo "=== REVERSE PERSISTENT CHANGES ONLY ==="
        failed=0
        if (( created )); then
            if cmp -s -- "$persistent" "$candidate"; then
                rm -- "$persistent" || failed=1
            else
                echo "STOP: new component changed unexpectedly; retained for review."
                failed=1
            fi
        fi
        if (( merge_attempted )); then
            components=(/etc/audit/rules.d/*.rules)
            if (( !failed )) &&
               [[ "${#components[@]}" -eq 1 && "${components[0]}" == /etc/audit/rules.d/audit.rules ]] &&
               cmp -s -- /etc/audit/rules.d/audit.rules "$base/before/etc/audit/rules.d/audit.rules"; then
                if restore=$(mktemp /etc/audit/.darkstar-restore.XXXXXXXX) &&
                   cp -a -- "$saved_generated" "$restore" &&
                   mv -T -- "$restore" "$generated" &&
                   cmp -s -- "$generated" "$saved_generated"; then
                    echo "Original generated rule file restored."
                else
                    echo "STOP: generated file restoration requires review."
                    failed=1
                fi
            else
                echo "STOP: unexpected component state; original backup retained."
                failed=1
            fi
        fi
        if [[ "$(auditctl -l)" != "$runtime" ]]; then
            echo "STOP: runtime rule state differs; review required."
            failed=1
        fi
        if (( failed )); then rc=1; else echo "Persistence reversed; existing runtime rules retained."; fi
    fi
    exit "$rc"
}
trap rollback_on_exit EXIT

echo "=== INSTALL PERSISTENT COMPONENT ==="
temp=$(mktemp /etc/audit/rules.d/.darkstar-policy.XXXXXXXX)
install -o root -g root -m 0600 -- "$candidate" "$temp"
ln -- "$temp" "$persistent"
created=1
rm -- "$temp"
temp=''
cmp -s -- "$candidate" "$persistent"
stat -c '%n mode=%a owner=%U:%G' "$persistent"

echo "=== GENERATE RULE FILE (NO --load) ==="
merge_attempted=1
augenrules

active_lines() { sed -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' "$1"; }
expected=$( { active_lines "$saved_generated"; cat "$candidate"; } | LC_ALL=C sort)
actual=$(active_lines "$generated" | LC_ALL=C sort)
[[ "$actual" == "$expected" ]] ||
    { echo "STOP: generated rule content differs from baseline plus approved policy"; exit 1; }
echo "Generated rules comparison: PASS"
augenrules --check

echo "=== VERIFY RUNTIME WAS NOT RELOADED ==="
[[ "$(auditctl -l)" == "$runtime" ]]
echo "Active runtime rules unchanged: 26"
state=$(auditctl -s)
printf '%s\n' "$state" | grep -E '^(enabled|lost|backlog|backlog_limit) '
grep -qx 'enabled 1' <<< "$state"
grep -qx 'lost 0' <<< "$state"
stat -c 'Audit log bytes after persistence=%s' /var/log/audit/audit.log

echo "=== CORE SERVICES AND STARTUP CONFIGURATION ==="
for service in ssh tailscaled auditd wazuh-agent docker ollama; do
    systemctl is-active --quiet "$service"
    printf '%-20s active\n' "$service"
done
systemctl show auditd.service -p ExecStartPost -p UnitFileState --no-pager
accepted=1
echo "Persistent policy preparation: PASS"
echo "No audit rules reloaded and no services restarted. Reboot validation remains separate."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

| Test | Expected | Actual | Result |
|---|---|---|---|
| AB-04A exact baseline and runtime | Validated candidate matches current list and original persistent config, owner types PERSIST | Exact comparison passed; owner approved PERSIST | Passed (scoped) |
| AB-04B saved policy | New component root:root 0600, exact bytes, generated active lines equal baseline plus all 26 rules, check no changes | Correct owner/mode; exact comparison passed; augenrules --check: No change | Passed (scoped) |
| AB-04C post-change | Runtime list unchanged, mutable audit lost=0, six services active, startup properties recorded; no reload/restart | 26 unchanged, enabled=1, lost/backlog=0, six services active, auditd enabled and ExecStartPost configured to run augenrules --load (ignore_errors=yes); no reboot | Passed (scoped) |

Verify follow-up normal policy-write event receipt, measured retention/volume and boot persistence only under separate approval/recovery prerequisites. Completed local/manager fixture does not prove all new target events or formal control acceptance.

## AB-05 — operational policy-change receipt and volume observation (prepared)

Use actual authorized AB-04 file-change events rather than introducing an additional synthetic write on the workstation. Read only audit health, rotation and failure thresholds, filesystem headroom, numeric current/rotated log file sizes, and at most a bounded tail of the current and first rotated logs. Group by audit timestamp/serial and require a successful SYSCALL with the mapped key and an exact resolved PATH for either persistence file in the change-time window. Print only counts, selected event identities and target paths; do not export raw records. A no-match is not proof that no event occurred (rotation, encoding, time window, event grouping or delayed collection). Use one confirmed local event for separate manager correlation; no new agent or manager changes. Log sizes and sampled timestamp span are observations, not a measured steady-state rate, guaranteed days of retention or rotation stress test. No reboot, new test event, rule changes or service restarts.

```bash
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    echo "=== AUDIT HEALTH AND RETENTION SETTINGS ==="
    date -Is
    sudo auditctl -s | grep -E '^(enabled|lost|backlog|backlog_limit) '
    sudo grep -Ei '^[[:space:]]*(max_log_file|num_logs|max_log_file_action|space_left_action|admin_space_left_action|disk_full_action|disk_error_action)[[:space:]]*=' /etc/audit/auditd.conf
    df -h /var/log/audit

    echo "=== POLICY-CHANGE EVENTS AND LOG VOLUME (READ ONLY) ==="
    sudo python3 - <<'PY'
from pathlib import Path
from collections import defaultdict
from datetime import datetime, timezone
import os, re

targets = ["/etc/audit/rules.d/50-darkstar-security.rules",
           "/etc/audit/audit.rules"]
start = min(Path(p).stat().st_mtime for p in targets) - 120
logs = Path("/var/log/audit")
limit = 8 * 1024 * 1024
events = defaultdict(lambda: {"keyed": False, "success": False, "paths": [], "cwd": ""})
stamps = []
files = sorted(p for p in logs.iterdir()
               if re.fullmatch(r"audit\.log(?:\.\d+)?", p.name)
               and p.is_file() and not p.is_symlink())
print("Audit log files:", len(files))
print("Total existing log bytes:", sum(p.stat().st_size for p in files))

def value(line, field):
    m = re.search(r'(?<!\S)' + field + r'=(?:"([^"]*)"|([^\s]+))', line)
    return (m.group(1) if m.group(1) is not None else m.group(2)) if m else ""

def path_value(line, field):
    v = value(line, field)
    if v and len(v) % 2 == 0 and re.fullmatch(r"[0-9A-Fa-f]+", v):
        try:
            return bytes.fromhex(v).decode()
        except (ValueError, UnicodeError):
            pass
    return v

for p in (logs / "audit.log.1", logs / "audit.log"):
    if p not in files:
        continue
    with p.open("rb") as stream:
        size = os.fstat(stream.fileno()).st_size
        offset = max(0, size - limit)
        stream.seek(offset)
        if offset:
            stream.readline()
        for raw in stream:
            line = raw.decode("utf-8", "replace").split("\x1d", 1)[0]
            stamp = re.search(r"audit\((\d+\.\d+):(\d+)\)", line)
            if not stamp:
                continue
            epoch = float(stamp.group(1))
            stamps.append(epoch)
            if epoch < start:
                continue
            event = events[stamp.groups()]
            typ = value(line, "type")
            if typ == "SYSCALL":
                event["keyed"] = value(line, "key") == "audit-wazuh-w"
                event["success"] = value(line, "success") == "yes"
            elif typ == "PATH":
                event["paths"].append(path_value(line, "name"))
            elif typ == "CWD":
                event["cwd"] = path_value(line, "cwd")
    print(f"{p.name}: bytes={size} bounded_tail={bool(offset)}")

if stamps:
    print("Sampled earliest UTC:", datetime.fromtimestamp(min(stamps), timezone.utc).isoformat())
    print("Sampled latest UTC:", datetime.fromtimestamp(max(stamps), timezone.utc).isoformat())

for target in targets:
    matches = []
    for (epoch, serial), event in events.items():
        paths = {os.path.normpath(os.path.join(event["cwd"], p))
                 for p in event["paths"] if p and p != "(null)"}
        if event["keyed"] and event["success"] and target in paths:
            matches.append((epoch, serial))
    matches.sort(key=lambda x: float(x[0]), reverse=True)
    print(f"Target: {target} | successful keyed events={len(matches)}")
    for epoch, serial in matches[:3]:
        print(f"  epoch={epoch} serial={serial} key=audit-wazuh-w")
print("No writes or test events generated. No steady-state retention claim.")
PY
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

| Test | Expected | Actual | Result |
|---|---|---|---|
| AB-05A local actual policy event | One or more successful keyed events referencing the authorized persistence files | Three successful keyed events: one new component and two combined rule file events | Passed (scoped) |
| AB-05B central receipt | Exact same event from intended agent correlated to manager alert | 3/3 unique actual policy-change alerts, 80790 and 80781, all level 3; exact stamp, decoded serial, path, key and source matched; no partial/malformed entries | Passed (scoped) |
| AB-05C volume snapshot | Kernel health, configured thresholds, log count/bytes and sampled span recorded without changing retention | Enabled=1, lost/backlog=0; one file, rotation settings and filesystem headroom recorded; current log fully sampled | Passed (observation only) |

References: [Ubuntu Noble auditd.conf(5)](https://manpages.ubuntu.com/manpages/noble/man5/auditd.conf.5.html), [Wazuh 4.14 Linux system call monitoring](https://documentation.wazuh.com/4.14/user-manual/capabilities/system-calls-monitoring/audit-configuration.html). Retention adequacy and approved boot validation remain open.

## AB-05B — manager correlation of actual authorized changes (passed, scoped)

The endpoint recorded three successful keyed events during the approved persistence change (one new component, two generated-file events). Substitute the three exact observed timestamp/serial pairs from private evidence into the procedure. Inspect intended agent connectivity/synchronization and at most a 32 MiB tail of current alerts.json and, only for unmatched events, current archives.json. For confirmed receipt require intended agent, exact audit timestamp/serial in full_log, mapped key, audit source and (for alert) numeric rule/level. Display decoded serial/path separately; a manager log may omit a path, and partial serial/path matches without the exact stamp are not accepted. Count unique events, not alert rows; exclude unrelated agent events. Archive-only matches establish receipt but not alert generation, and no-match is inconclusive. No dashboard/indexing, responses, shared config, archive enablement or changes. No raw records exported. Shell/Python syntax and synthetic two-alert/wrong-agent/one-archive scenarios passed outside production. Manager result recorded below.

```bash
if [ "$(hostname -s)" = "LEGACY_SERVER_HOSTNAME" ]; then
    echo "=== Linux workstation AGENT STATUS ==="
    sudo /var/ossec/bin/agent_control -i 005 |
        grep -Ei '^[[:space:]]*(Agent ID|Agent Name|Status|Client version|Last keep alive):'
    sudo /var/ossec/bin/agent_groups -S -i 005

    echo "=== ACTUAL POLICY-CHANGE EVENT CORRELATION ==="
    sudo python3 - <<'PY'
from pathlib import Path
import json, re

expected = {
    ("<first-observed-epoch>", "<first-observed-serial>"): "/etc/audit/rules.d/50-darkstar-security.rules",
    ("<second-observed-epoch>", "<second-observed-serial>"): "/etc/audit/audit.rules",
    ("<third-observed-epoch>", "<third-observed-serial>"): "/etc/audit/audit.rules",
}
limit = 32 * 1024 * 1024
key = "audit-wazuh-w"

def obj(value):
    return value if isinstance(value, dict) else {}

def scan(path, wanted, alerts):
    path = Path(path)
    found = set()
    if not path.is_file():
        print(f"{path.name}: unavailable")
        return found
    partial = malformed = 0
    with path.open("rb") as stream:
        size = path.stat().st_size
        offset = max(0, size - limit)
        stream.seek(offset)
        if offset:
            stream.readline()
        for line in stream:
            try:
                entry = obj(json.loads(line))
            except (ValueError, UnicodeError):
                malformed += 1
                continue
            if str(obj(entry.get("agent")).get("id", "")) != "005":
                continue
            audit = obj(obj(entry.get("data")).get("audit"))
            full = str(entry.get("full_log", ""))
            decoded = str(audit.get("id", ""))
            for epoch, serial in sorted(wanted):
                event = (epoch, serial)
                path_match = (expected[event] in full or
                              obj(audit.get("file")).get("name") == expected[event])
                stamp_match = f"audit({epoch}:{serial})" in full
                if not (stamp_match or (decoded == serial and path_match)):
                    continue
                key_match = audit.get("key") == key or bool(
                    re.search(r'(?<!\S)key=(?:"audit-wazuh-w"|audit-wazuh-w)(?:\s|$)', full))
                decoder = str(obj(entry.get("decoder")).get("name", ""))
                source = (entry.get("location") == "/var/log/audit/audit.log" or
                          decoder.startswith("auditd"))
                rule = obj(entry.get("rule"))
                rid, level = str(rule.get("id", "")), str(rule.get("level", ""))
                confirmed = stamp_match and key_match and source and (
                    not alerts or (rid.isdigit() and level.isdigit()))
                if confirmed:
                    found.add(event)
                else:
                    partial += 1
                print(f"{path.name}: serial={serial} confirmed={confirmed} "
                      f"exact_stamp={stamp_match} decoded_serial={decoded == serial} "
                      f"path={path_match} key={key_match} source={source} "
                      f"rule={rid if rid.isdigit() else 'n/a'} "
                      f"level={level if level.isdigit() else 'n/a'} "
                      f"manager_time={str(entry.get('timestamp', 'n/a'))[:40]}")
    print(f"{path.name}: confirmed_unique={len(found)} partial={partial} "
          f"malformed={malformed} bounded_tail={bool(offset)}")
    return found

alerted = scan("/var/ossec/logs/alerts/alerts.json", set(expected), True)
missing = set(expected) - alerted
archived = scan("/var/ossec/logs/archives/archives.json", missing, False) if missing else set()
print("=== CORRELATION SUMMARY ===")
for event in expected:
    status = ("manager alert confirmed" if event in alerted else
              "archive receipt only" if event in archived else "not confirmed in bounded files")
    print(f"serial={event[1]}: {status}")
print(f"Unique matched manager alerts: {len(alerted)}/{len(expected)}")
PY
else
    echo "STOP: this block belongs on legacy server (LEGACY_SERVER_HOSTNAME)."
fi
```

Expected: report all three exact event dispositions, including rule/level where present, agent status and bounded-scan limitations. No claim of all target/architecture coverage, steady-state retention, formal audit or boot validation.

**AB-05B outcome:** Intended Wazuh 4.14.11 agent active and synchronized; all three local policy-change identities matched current manager alerts with exact stamp, decoded serial, target path, mapped key and audit source. One new-component event rule 80790 and two combined-file events rule 80781, all level 3. Three confirmed unique, zero partial/malformed entries, current alert file not tail-truncated; archive lookup unnecessary. No indexing/dashboard test, coverage of every rule/architecture, sustained retention or boot test; no formal assurance/lab completion. Proceed with the separate [ClamAV endpoint protection preflight](linux-workstation-clamav-preflight.md).
