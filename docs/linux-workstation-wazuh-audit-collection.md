# Linux workstation Wazuh audit collection — first scoped change

> **Public sanitization notice:** This is a sanitized engineering record. Internal hostnames, SSH aliases and personal home-directory paths have been replaced with placeholders such as `WORKSTATION_HOSTNAME`, `LEGACY_SERVER_HOSTNAME`, `LEGACY_SERVER_SSH_ALIAS` and `LOCAL_USER`. Command examples containing these placeholders are illustrative and are **not executable as published**. Do not run them unchanged; use the private operational record and verify the target, scope, rollback and approval before any live action.

**Prepared:** 2026-12-19 · **Status:** WC-01–03 applied and passed locally; WC-04A local event and cleanup passed after recheck; central positive alert correlation passed (scoped). Existing references SOC-01, DS-02/09, INF-07, GRC-03/08/09. Private change CHG-REC-020, baseline EVD-0021; implementation evidence EVD-0022. This is not a completed lab or formal assurance result. See [rollback preparation](linux-workstation-audit-rollback-preparation.md) and [discovery](linux-workstation-security-discovery.md).

## Design and boundaries

Wazuh agent/central 4.14.11 match, existing shared group has no configured localfile entries in inspected file, and local direct audit source not evidenced. Auditd active; no targeted rules loaded. Add only one workstation-local source with log_format audit and location /var/log/audit/audit.log, per [Wazuh 4.14 configuration](https://documentation.wazuh.com/4.14/user-manual/capabilities/system-calls-monitoring/audit-configuration.html). Use [version-specific logcollector -t/-c](https://documentation.wazuh.com/4.14/user-manual/reference/daemons/wazuh-logcollector.html). Preserve all other bytes; refuse exact/glob overlap in local XML, stop if parse structure unexpected. No assertion this detects every selector, wildcard or effective config. Do not change auditd rules, manager/default group, SSH, firewall, Tailscale, packages, AppArmor, active response or reboot. A temporary interruption in the Wazuh agent is expected during approved restart; independent backup media unavailable, low-impact local rollback only. Keep existing LT SSH and legacy server sessions. Scope is configuration and local service checks only; fresh manager receipt and bounded positive/negative validation separate. No malicious fixtures. Resource limit: one small file copy and config validation, one agent restart (additional restart only on rollback); no load generation; stop if unexpected failure, prolonged restart, loss of SSH, resource pressure, or unrelated workload degradation.

Use the verified directory from RB-01 privately in place of the placeholder. The script stops if current original differs from backup, parses candidate under root-only storage, checks version-matched collector syntax, requires typed APPLY, rechecks the baseline, performs same-directory atomic replacement retaining original mode/UID/GID, tests current configuration, restarts ONLY Wazuh agent, verifies all six core service statuses and five agent processes. Automatic best-effort reversal on failure following atomic replacement restores exact saved file and restarts the agent only if attempted. This does not guarantee recovery after power/SSH interruption or independent host loss; if terminal disconnects or rollback fails, stop and use the manual rollback below after reviewing status. No raw config or validation log content in public evidence. Candidate test log retained root-only. No automatic containment.

```bash
ROLLBACK_DIR='<verified root-only rollback directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$ROLLBACK_DIR" <<'BASH'
set -euo pipefail
umask 077
base=$1
live=/var/ossec/etc/ossec.conf
saved="$base/before/var/ossec/etc/ossec.conf"
collector=/var/ossec/bin/wazuh-logcollector

metadata() { stat -c '%f:%u:%g:%y' -- "$1"; }
[[ "$base" == /root/WORKSTATION_HOSTNAME-prechange.* && -d "$base" && ! -L "$base" ]]
[[ "$(stat -c '%a:%u' -- "$base")" == 700:0 ]]
[[ -f "$live" && ! -L "$live" && -f "$saved" && ! -L "$saved" ]]
cmp -s -- "$saved" "$live" || { echo "STOP: live file differs from backup"; exit 1; }
[[ "$(metadata "$saved")" == "$(metadata "$live")" ]]
systemctl is-active --quiet wazuh-agent
"$collector" -t >/dev/null 2>&1

echo "=== PREPARE CANDIDATE ==="
candidate=$(mktemp "$base/ossec-candidate.XXXXXXXX")
cp -a -- "$saved" "$candidate"
python3 - "$candidate" <<'PY'
from pathlib import Path
import fnmatch, re, sys
import xml.etree.ElementTree as ET

p = Path(sys.argv[1])
data = p.read_bytes()
target = "/var/log/audit/audit.log"

def parse(raw):
    raw = re.sub(rb"^\s*<\?xml[^?]*\?>", b"", raw, count=1)
    return ET.fromstring(b"<root>" + raw + b"</root>")

root = parse(data)
for block in root.findall(".//localfile"):
    loc = (block.findtext("location") or "").strip()
    if loc and fnmatch.fnmatchcase(target, loc):
        sys.exit("STOP: exact or potentially overlapping log source already configured")

pos = data.rfind(b"</ossec_config>")
if pos < 0:
    sys.exit("STOP: expected ossec_config closing tag not found")
addition = b"\n  <localfile>\n    <log_format>audit</log_format>\n    <location>/var/log/audit/audit.log</location>\n  </localfile>\n"
updated = data[:pos] + addition + data[pos:]
parsed = parse(updated)
matches = [b for b in parsed.findall("./ossec_config/localfile")
           if (b.findtext("location") or "").strip() == target
           and (b.findtext("log_format") or "").strip() == "audit"]
if len(matches) != 1:
    sys.exit("STOP: candidate verification failed")
p.write_bytes(updated)
print("Candidate contains exactly one new audit log source.")
PY

if ! "$collector" -t -c "$candidate" >"$base/candidate-validation.log" 2>&1; then
    echo "STOP: candidate config test failed; review protected log locally."
    exit 1
fi
echo "Candidate logcollector configuration test: PASS"

printf 'Type APPLY to accept local rollback only and restart ONLY wazuh-agent: '
read -r approval </dev/tty
[[ "$approval" == APPLY ]] || { echo "Cancelled; live config unchanged."; exit 0; }

cmp -s -- "$saved" "$live" || { echo "STOP: live file changed since backup"; exit 1; }
[[ "$(metadata "$saved")" == "$(metadata "$live")" ]]

atomic_replace() {
    local temp
    temp=$(mktemp /var/ossec/etc/.darkstar-ossec.XXXXXXXX) || return 1
    if cp -a -- "$1" "$temp" && mv -T -- "$temp" "$live"; then
        return 0
    fi
    rm -f -- "$temp"
    return 1
}

applied=0
accepted=0
restart_attempted=0
rollback_on_exit() {
    rc=$?
    trap - EXIT
    if (( applied && !accepted )); then
        echo "=== ROLLBACK: restore original ossec.conf ==="
        if atomic_replace "$saved" &&
           cmp -s -- "$saved" "$live" &&
           [[ "$(metadata "$saved")" == "$(metadata "$live")" ]] &&
           "$collector" -t >/dev/null 2>&1; then
            if (( restart_attempted )); then
                if systemctl restart wazuh-agent && systemctl is-active --quiet wazuh-agent; then
                    echo "Original config restored; Wazuh service active."
                else
                    echo "STOP: original config restored, agent recovery requires review."
                fi
            else
                echo "Original config restored; no agent restart attempted."
            fi
        else
            echo "STOP: rollback validation failed; manual recovery required."
        fi
        rc=1
    fi
    exit "$rc"
}
trap rollback_on_exit EXIT

echo "=== APPLY AND VALIDATE ==="
atomic_replace "$candidate"
applied=1
cmp -s -- "$candidate" "$live"
[[ "$(stat -c '%f:%u:%g' -- "$saved")" == "$(stat -c '%f:%u:%g' -- "$live")" ]]
"$collector" -t >/dev/null 2>&1
echo "Installed logcollector configuration test: PASS"

restart_attempted=1
systemctl restart wazuh-agent
for service in ssh tailscaled auditd wazuh-agent docker ollama; do
    systemctl is-active --quiet "$service"
    printf '%-20s active\n' "$service"
done
status=$(/var/ossec/bin/wazuh-control status)
printf '%s\n' "$status"
for daemon in wazuh-modulesd wazuh-logcollector wazuh-syscheckd wazuh-agentd wazuh-execd; do
    grep -Fqx "$daemon is running..." <<< "$status"
done
accepted=1
echo "Local configuration and service checks: PASS"
echo "Manager-side receipt and audit rules still require separate validation."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

**Synthetic preflight:** Local Bash parse and synthetic XML candidate insertion passed; duplicate and overlapping wildcard cases refused as intended. This did not execute real service commands or validate Wazuh runtime behavior.

## Manual reversal if required (separate owner-approved recovery)

On Linux workstation only, substitute the same privately recorded verified directory. Confirm baseline before-copy exists, mode/owner and bytes match saved scratch copy; do not select an unverified newest backup. Preserve any unexpected concurrent edits for review. Use a unique temporary file in /var/ossec/etc, copy saved ossec.conf with cp -a and atomically replace /var/ossec/etc/ossec.conf using mv -T. Check byte equality and selected metadata; run /var/ossec/bin/wazuh-logcollector -t. If it passes restart wazuh-agent only, verify agent/other core services locally and agent 005 status centrally. If a check fails, stop, preserve evidence and use authorized recovery; no SSH or network change. The protected same-disk copy is not a disaster backup.

| Test | Expected | Actual | Result |
|---|---|---|---|
| WC-01 candidate | Original baseline matches saved copy; candidate has exactly one new source and passes logcollector test | Candidate contained exactly one source; test passed | Passed (scoped) |
| WC-02 approved application | Owner types APPLY; atomic replace, preserved owner/mode, installed syntax pass | Owner typed APPLY; installed configuration test passed; script metadata checks completed | Passed (scoped) |
| WC-03 local health | Agent restart only; six core services active, five Wazuh processes running | All six services active and five Wazuh agent processes running | Passed (scoped) |
| WC-04 manager and event receipt | Verify existing agent identity/connection and new audit delivery with scoped benign fixture; separate documented step | Pending | Planned |

If local checks fail, record automatic reversal outcome; no repeat without assessment. Local checks alone do not establish ingestion or rule coverage, independent restore, detection effectiveness or lab acceptance. Continue to separately scoped manager event validation and targeted audit rules only after reviewed results.

## WC-04A — temporary audit write fixture (prepared)

**Scope:** WC-01–03 observed passed on December 19. Confirm a single benign locally generated event and its negative control before checking central receipt. Wazuh 4.14 ships a standard [audit key mapping](https://documentation.wazuh.com/4.14/user-manual/capabilities/system-calls-monitoring/audit-configuration.html) for audit-wazuh-w:write and [version-matched upstream rules 80780/80781](https://github.com/wazuh/wazuh/blob/v4.14.11/ruleset/rules/0365-auditd_rules.xml). Those are expectations, not proof of local manager configuration or alert threshold. Use [Noble auditctl](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html) and [ausearch](https://manpages.ubuntu.com/manpages/noble/en/man8/ausearch.8.html). Use one single-file b64 write rule with the mapped key on a newly created root-only disposable fixture; a second unwatched file serves as negative control, which must not have a keyed test event. No target outside the unique scratch directory. Require mutable audit state and no lost events or unexpected loaded rules; no broad audit rule, immutable mode, global deletion, persistent rules, Wazuh policy modification, service restart or malicious fixture. Owner types TEST to authorize this transient rule. Script traps exit to remove the exact added rule (not all rules), compare the original runtime baseline and remove only the two files and named directory; if removal fails preserve fixture and stop. No guarantee of cleanup under forced termination; if interrupted inspect auditctl -l, remove only the exact added rule using the recorded path and identical arch/path/perm/key arguments with -d always,exit, confirm baseline, then clean the named fixture. Never use auditctl -D. Expected runtime seconds, one rule, two short writes, bounded recent search; stop on any failure, increased loss or unexpected service behavior. Print only disposable path and test event epoch/serial, not raw logs or real account data. Keep record of those correlation IDs privately; no archive enablement or manager edits.

```bash
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s <<'BASH'
set -euo pipefail
umask 077

echo "=== BASELINE ==="
systemctl is-active --quiet auditd
systemctl is-active --quiet wazuh-agent
state=$(auditctl -s)
printf '%s\n' "$state" | grep -E '^(enabled|lost|backlog) '
grep -qx 'enabled 1' <<< "$state"
grep -qx 'lost 0' <<< "$state"
before=$(auditctl -l)
[[ "$before" == "No rules" ]] || { echo "STOP: audit rules differ from baseline"; exit 1; }

printf 'Type TEST to load one temporary file-write audit rule: '
read -r approval </dev/tty
[[ "$approval" == TEST ]] || { echo "Cancelled."; exit 0; }

dir=$(mktemp -d /tmp/darkstar-audit-test.XXXXXXXX)
fixture="$dir/positive.txt"
control="$dir/negative.txt"
key=audit-wazuh-w
rule=(always,exit -F arch=b64 -F path="$fixture" -F perm=w -k "$key")
loaded=0

cleanup() {
    rc=$?
    trap - EXIT
    echo "=== CLEANUP ==="
    if (( loaded )); then
        if ! auditctl -d "${rule[@]}"; then
            echo "STOP: temporary rule removal failed; fixture retained at $fixture"
            exit 1
        fi
    fi
    if [[ "$(auditctl -l)" != "$before" ]]; then
        echo "STOP: runtime rule baseline differs; fixture retained at $fixture"
        exit 1
    fi
    rm -f -- "$fixture" "$control"
    rmdir -- "$dir"
    echo "Temporary rule removed; original rule baseline restored."
    auditctl -l
    after=$(auditctl -s)
    printf '%s\n' "$after" | grep -E '^(enabled|lost|backlog) '
    if ! grep -qx 'lost 0' <<< "$after"; then
        echo "STOP: lost audit events reported; review before proceeding."
        exit 1
    fi
    exit "$rc"
}
trap cleanup EXIT

printf 'seed\n' > "$fixture"
printf 'seed\n' > "$control"

echo "=== TEMPORARY RULE AND FIXTURES ==="
printf 'Positive fixture: %s\nNegative control: %s\n' "$fixture" "$control"
auditctl -a "${rule[@]}"
loaded=1
auditctl -l

printf 'benign positive write\n' >> "$fixture"
printf 'benign negative write\n' >> "$control"
sleep 3

echo "=== LOCAL AUDIT EVIDENCE (TEST EVENTS ONLY) ==="
ausearch -ts recent -k "$key" --raw | python3 -c '
import re, sys
positive, negative = sys.argv[1:3]
events = {}
for line in sys.stdin:
    stamp = re.search(r"msg=audit\((\d+\.\d+):(\d+)\)", line)
    if not stamp:
        continue
    event = events.setdefault(stamp.groups(), {"success": False, "paths": set()})
    if re.search(r"\btype=SYSCALL\b", line) and re.search(r"\bsuccess=yes\b", line):
        event["success"] = True
    if re.search(r"\btype=PATH\b", line):
        name = re.search(r"\bname=\"([^\"]+)\"", line)
        if name:
            event["paths"].add(name.group(1))
hits = [(epoch, serial) for (epoch, serial), event in events.items()
        if event["success"] and positive in event["paths"]]
negative_hits = sum(negative in event["paths"] for event in events.values())
print("Successful positive audit events:", len(hits))
for epoch, serial in hits:
    print(f"Audit event: epoch={epoch} serial={serial} key=audit-wazuh-w")
print("Negative control events with test key:", negative_hits)
if not hits or negative_hits:
    sys.exit(1)
' "$fixture" "$control"
echo "Local positive/negative test: PASS"
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
``

| Test | Expected | Actual | Result |
|---|---|---|---|
| WC-04A-1 | Temporary one-file rule loads after owner confirmation | Owner approved TEST; expected rule loaded | Passed (scoped) |
| WC-04A-2 | Local successful audit event with exact fixture path and test key; no keyed event for unwatched control | Initial query zero matches; subsequent read-only raw log recheck confirmed one successful positive event and zero negative keyed events | Passed after diagnostic (scoped) |
| WC-04A-3 | Exact rule removal, no remaining rules compared to baseline, disposable files removed, no reported loss | Exact cleanup succeeded, no rules, enabled=1 and lost/backlog=0 | Passed (scoped) |
| WC-04B | Separate legacy server lookup correlates the same agent, audit serial/time, test key/path and alert rule where expected | Pending | Planned |

Synthetic preflight: Bash syntax, a synthetic positive path/serial and a negative-control refusal passed; no live audit rule tested in that preflight.

Observed local evidence alone does not prove receipt. If no alert, distinguish local source/transport/decoding/rule/threshold and bounded lookup coverage before alarm or policy change; no persistent rule approval yet.

## WC-04A follow-up — diagnose nonmatching positive control (prepared)

Initial temporary rule loaded with the expected b64 write key and exact fixture, owner-approved; no positive confirmed by the ausearch parser (zero positive, zero negative). Cleanup passed (No rules, enabled=1, lost/backlog=0). Do not claim no kernel event or a broken agent based on zero parsed matches. Possible reasons include raw name encoding/relative names, event grouping or a task-context difference: original shell performed builtin redirection; upstream [Linux v7.0 audit task allocation](https://github.com/torvalds/linux/blob/v7.0/kernel/auditsc.c) allocates per-task audit context at process creation. Root cause unverified. First search current audit.log and audit.log.1, max 8 MiB tail per file, only print keyed event counts and exact fixture matches. Resolve quoted/hex and relative path records using per-event CWD, require matching key on SYSCALL and success=yes. If previous positive recovered, stop without new rule. If still no match and no unexpected negative, request typed RETEST and repeat once with new external /usr/bin/tee processes started after rule loads. Same exact cleanup, no persistent rule, no global delete, no new software or restart; stop if prior inspection fails, baseline differs, lost events or unexpected negative. Resource ceiling two bounded log reads (at most 16 MiB each, current + .1), one transient rule and two small writes. Bounded search is not exhaustive; avoid printing full audit records. Supply prior disposable directory from owner transcript privately. No new lab ID or completed assertion.

```bash
PREVIOUS_FIXTURE='<previous disposable fixture directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$PREVIOUS_FIXTURE" <<'BASH'
set -euo pipefail
umask 077
previous=$1
key=audit-wazuh-w

inspect() {
    python3 - "$1" "$2" <<'PY'
from pathlib import Path
import os, re, sys

positive, negative = sys.argv[1:3]
events = {}
limit = 8 * 1024 * 1024

def field(line, name):
    m = re.search(r"(?<!\S)" + name + r'=(?:"([^"]*)"|([^\s]+))', line)
    if not m:
        return ""
    if m.group(1) is not None:
        return m.group(1)
    value = m.group(2)
    if len(value) % 2 == 0 and re.fullmatch(r"[0-9a-fA-F]+", value):
        try:
            return bytes.fromhex(value).decode()
        except (ValueError, UnicodeError):
            pass
    return value

for log in (Path("/var/log/audit/audit.log.1"), Path("/var/log/audit/audit.log")):
    if not log.exists():
        if log.name == "audit.log":
            sys.exit("STOP: current audit log unavailable")
        continue
    with log.open("rb") as f:
        start = max(0, log.stat().st_size - limit)
        f.seek(start)
        if start:
            f.readline()
        for raw in f:
            line = raw.decode("utf-8", errors="replace").split("\x1d", 1)[0]
            stamp = re.search(r"msg=audit\((\d+\.\d+):(\d+)\)", line)
            if not stamp:
                continue
            event = events.setdefault(stamp.groups(), {"key": False, "success": False, "paths": set(), "cwd": ""})
            kind = field(line, "type")
            if kind == "SYSCALL" and field(line, "key") == "audit-wazuh-w":
                event["key"] = True
                event["success"] = field(line, "success") == "yes"
            elif kind == "PATH":
                name = field(line, "name")
                if name:
                    event["paths"].add(name)
            elif kind == "CWD":
                event["cwd"] = field(line, "cwd")

hits, negative_hits, keyed = [], 0, 0
for stamp, event in events.items():
    if not event["key"]:
        continue
    keyed += 1
    paths = {os.path.normpath(os.path.join(event["cwd"], name)) for name in event["paths"]}
    if positive in paths and event["success"]:
        hits.append(stamp)
    if negative in paths:
        negative_hits += 1

print("Keyed syscall events in bounded logs:", keyed)
print("Successful positive events:", len(hits))
for epoch, serial in hits:
    print(f"Audit event: epoch={epoch} serial={serial} key=audit-wazuh-w")
print("Negative control events with test key:", negative_hits)
sys.exit(3 if negative_hits else 0 if hits else 2)
PY
}

echo "=== RECHECK PREVIOUS FIXTURE (READ ONLY) ==="
if inspect "$previous/positive.txt" "$previous/negative.txt"; then
    echo "Previous event confirmed; no retest needed."
    exit 0
else
    rc=$?
    [[ "$rc" == 2 ]] || { echo "STOP: diagnostic needs review."; exit "$rc"; }
fi

echo "=== BASELINE BEFORE CONDITIONAL RETEST ==="
systemctl is-active --quiet auditd
systemctl is-active --quiet wazuh-agent
state=$(auditctl -s)
printf '%s\n' "$state" | grep -E '^(enabled|lost|backlog) '
grep -qx 'enabled 1' <<< "$state"
grep -qx 'lost 0' <<< "$state"
before=$(auditctl -l)
[[ "$before" == "No rules" ]] || { echo "STOP: unexpected rules"; exit 1; }

printf 'Type RETEST to run one fresh-process write test: '
read -r approval </dev/tty
[[ "$approval" == RETEST ]] || { echo "Cancelled."; exit 0; }

dir=$(mktemp -d /tmp/darkstar-audit-test.XXXXXXXX)
fixture="$dir/positive.txt"
control="$dir/negative.txt"
rule=(always,exit -F arch=b64 -F path="$fixture" -F perm=w -k "$key")
loaded=0

cleanup() {
    rc=$?
    trap - EXIT
    echo "=== CLEANUP ==="
    if (( loaded )); then
        if ! auditctl -d "${rule[@]}"; then
            echo "STOP: temporary rule removal failed; fixture retained at $fixture"
            exit 1
        fi
    fi
    [[ "$(auditctl -l)" == "$before" ]] || { echo "STOP: baseline differs; fixture retained at $fixture"; exit 1; }
    rm -f -- "$fixture" "$control"
    rmdir -- "$dir"
    echo "Temporary rule removed; original rule baseline restored."
    auditctl -l
    after=$(auditctl -s)
    printf '%s\n' "$after" | grep -E '^(enabled|lost|backlog) '
    grep -qx 'lost 0' <<< "$after" || exit 1
    exit "$rc"
}
trap cleanup EXIT

printf 'seed\n' > "$fixture"
printf 'seed\n' > "$control"
printf 'Positive fixture: %s\nNegative control: %s\n' "$fixture" "$control"
auditctl -a "${rule[@]}"
loaded=1
auditctl -l
printf 'benign positive write\n' | /usr/bin/tee -a -- "$fixture" >/dev/null
printf 'benign negative write\n' | /usr/bin/tee -a -- "$control" >/dev/null
sleep 4
echo "=== RETEST AUDIT EVIDENCE ==="
inspect "$fixture" "$control"
echo "Local positive/negative test: PASS"
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
``

| Test | Expected | Actual | Result |
|---|---|---|---|
| WC-04A-R1 | Recover original keyed positive if present, distinguish missing evidence from parser omission | Recheck found one original event and zero negative keyed events | Passed (scoped) |
| WC-04A-R2 | Only if not confirmed, one fresh-process test with exact keyed positive and no keyed negative; owner approval | Original event confirmed before new rule | Not required |
| WC-04A-R3 | If retest executed, exact cleanup, baseline restored, lost=0 | Retest not executed; initial cleanup passed | Not required |

Manager correlation remains pending and no persistent audit changes authorized. If retest does not produce positive evidence, stop and review actual rule/kernel/log behavior before additional modifications.

Synthetic follow-up preflight: Bash syntax, hex-encoded relative path with CWD, matching success/key and negative refusal passed in separate workspace, not a production test.

## WC-04B — central audit alert correlation (prepared)

Read-only diagnostic confirmed the original local event (one matching successful keyed write, zero negative matches); no retest, rule load or user action needed. Preserve initial zero-match observation as query limitation; exact cause unconfirmed. Initial cleanup already restored no loaded rules with zero loss/backlog. Private evidence retains exact epoch, serial and disposable path. Now return to authorized separate legacy server SSH session, leave Linux workstation connected. Supply private observed correlation values in placeholders: expected agent 005, key audit-wazuh-w, exact audit epoch/serial; verify active connection/group sync and only selected mapping/alert threshold. Use [Wazuh 4.14 alert management](https://documentation.wazuh.com/4.14/user-manual/manager/alert-management.html) and [event logging](https://documentation.wazuh.com/4.14/user-manual/manager/event-logging.html). Match same agent and exact original audit stamp or decoded serial plus unique disposable fixture, require audit source and expected key; report rule ID/level and match booleans, not full logs or other agent details. Current alerts.json last 32 MiB, archives.json last 32 MiB only if no confirmed alert and available; no archive enablement, indexing config changes, manager restarts, recursive search, raw log disclosure or credentials. No-match is limited to current bounded files (could have rotated, been filtered, or not enabled); check actual threshold and scope before concluding failure. Expected default write alert 80780/80781 or matched related rule; actual rule may differ. Manager alert proves receipt and alert generation for fixture, not indexer/dashboard visibility, negative central behavior, sustained coverage or independent recovery. Stop after output review, no persistent rule yet.

```bash
EVENT_EPOCH='<observed audit epoch>'
EVENT_SERIAL='<observed audit serial>'
FIXTURE='<observed disposable positive file>'
if [ "$(hostname -s)" = "LEGACY_SERVER_HOSTNAME" ]; then
    echo "=== Linux workstation AGENT CONNECTION ==="
    sudo /var/ossec/bin/agent_control -i 005 |
        grep -Ei '^[[:space:]]*(Agent ID|Agent Name|Status|Client version|Last keep alive):'
    sudo /var/ossec/bin/agent_groups -S -i 005

    echo "=== SCOPED AUDIT EVENT CORRELATION ==="
    sudo python3 - "$EVENT_EPOCH" "$EVENT_SERIAL" "$FIXTURE" <<'PY'
from pathlib import Path
import json, re, sys
import xml.etree.ElementTree as ET

epoch, serial, fixture = sys.argv[1:4]
stamp = f"audit({epoch}:{serial})"
key = "audit-wazuh-w"
limit = 32 * 1024 * 1024

def mapping_summary():
    try:
        lines = Path("/var/ossec/etc/lists/audit-keys").read_text().splitlines()
        print("Standard audit write mapping:", "present" if key + ":write" in lines else "not found")
    except OSError:
        print("Standard audit write mapping: unavailable")
    try:
        raw = Path("/var/ossec/etc/ossec.conf").read_text()
        raw = re.sub(r"^\s*<\?xml[^?]*\?>", "", raw, count=1)
        root = ET.fromstring("<root>" + raw + "</root>")
        levels = [v.text.strip() for v in root.findall(".//alerts/log_alert_level")
                  if v.text and v.text.strip().isdigit()]
        print("Configured alert threshold:", ",".join(levels) if levels else "not explicitly reported")
    except (OSError, ET.ParseError, UnicodeError):
        print("Configured alert threshold: unavailable")

def as_dict(value):
    return value if isinstance(value, dict) else {}

def scan(path):
    path = Path(path)
    if not path.is_file():
        print(f"{path.name}: unavailable")
        return 0
    confirmed = partial = malformed = 0
    with path.open("rb") as f:
        size = path.stat().st_size
        start = max(0, size - limit)
        f.seek(start)
        if start:
            f.readline()
        for raw in f:
            try:
                entry = json.loads(raw)
            except (ValueError, UnicodeError):
                malformed += 1
                continue
            if not isinstance(entry, dict) or str(as_dict(entry.get("agent")).get("id", "")) != "005":
                continue
            audit = as_dict(as_dict(entry.get("data")).get("audit"))
            full = str(entry.get("full_log", ""))
            stamp_match = stamp in full
            serial_match = str(audit.get("id", "")) == serial
            decoded_file = audit.get("file", {})
            path_match = fixture in full or (isinstance(decoded_file, dict) and decoded_file.get("name") == fixture)
            if not (stamp_match or (serial_match and path_match)):
                continue
            key_match = audit.get("key") == key or bool(re.search(r'\bkey=(?:"audit-wazuh-w"|audit-wazuh-w)(?:\s|$)', full))
            decoder = str(as_dict(entry.get("decoder")).get("name", ""))
            audit_source = entry.get("location") == "/var/log/audit/audit.log" or decoder.startswith("auditd")
            rule = as_dict(entry.get("rule"))
            rule_id = str(rule.get("id", ""))
            level = str(rule.get("level", ""))
            matched = key_match and audit_source and (path.name != "alerts.json" or (rule_id.isdigit() and level.isdigit()))
            confirmed += int(matched)
            partial += int(not matched)
            print(f"Candidate from {path.name}: confirmed={matched}")
            print(f"  agent=005 serial={serial} exact_stamp={stamp_match} decoded_serial={serial_match}")
            print(f"  fixture_path={path_match} key={key_match} audit_source={audit_source}")
            print(f"  rule_id={rule_id if rule_id.isdigit() else 'not reported'} level={level if level.isdigit() else 'not reported'}")
            print(f"  manager_timestamp={str(entry.get('timestamp', 'not reported'))[:40]}")
    print(f"{path.name}: confirmed={confirmed} partial={partial} malformed_lines={malformed} bounded_tail={start > 0}")
    return confirmed

mapping_summary()
alerts = scan("/var/ossec/logs/alerts/alerts.json")
if alerts:
    print("RESULT: matched manager audit alert.")
else:
    archives = scan("/var/ossec/logs/archives/archives.json")
    if archives:
        print("RESULT: matched manager audit event in archive; alert not confirmed.")
    else:
        print("RESULT: no confirmed match in bounded current files; investigate before drawing a conclusion.")
PY
else
    echo "STOP: this block belongs on legacy server (LEGACY_SERVER_HOSTNAME)."
fi
``

| Test | Expected | Actual | Result |
|---|---|---|---|
| WC-04B-1 | Existing agent active and sync status captured | Intended agent active, version aligned, synchronized | Passed (scoped) |
| WC-04B-2 | Expected write mapping/threshold summary captured | Standard write mapping present; threshold 3 | Passed (scoped) |
| WC-04B-3 | Same agent/event identity, key and audit source confirmed with actual manager alert rule/level or limited archive/no-match disposition | One exact correlated manager alert, rule 80781 level 3; no partial/malformed entries reported | Passed (scoped) |

Synthetic correlation preflight: Bash syntax, exact event match, and exclusion of same-stamp different-agent event passed outside production. legacy server manager results subsequently passed as above.

**WC-04B result:** Local successful audit test event correlated to an exact manager alert, including stamp, decoded serial, fixture, source, and mapped key. Manager rule 80781 level 3. Timestamp difference about 1.28 s between endpoint audit and manager alert records (clock-dependent, not performance SLA). Agent active and synchronized. Local negative input produced no keyed test event; no separate central negative-event search or indexer/dashboard visibility test. This proves scoped endpoint-to-manager alert generation, not full audit coverage, sustained resilience or formal conformity. Proceed with the separate [risk-based audit baseline runtime trial](linux-workstation-audit-baseline.md).

**Lifecycle note (December 21–22):** this is historical Wazuh 4.14 evidence and its commands/IDs/rollback paths are not current instructions. Wazuh 5 deployment and fresh telemetry passed scoped acceptance. [Current central evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/LEGACY_SERVER_SSH_ALIAS-wazuh5-2026-12-21.md).
