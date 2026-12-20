# MAIN-01 Wazuh audit collection — first scoped change

**Prepared:** 2026-12-19 · **Status:** planned, not executed. Existing references SOC-01, DS-02/09, INF-07, GRC-03/08/09. Private change CHG-REC-020, baseline EVD-0021. This is not a completed lab or formal assurance result. See [rollback preparation](main-01-audit-rollback-preparation.md) and [discovery](main-01-security-discovery.md).

## Design and boundaries

Wazuh agent/central 4.14.11 match, existing shared group has no configured localfile entries in inspected file, and local direct audit source not evidenced. Auditd active; no targeted rules loaded. Add only one workstation-local source with log_format audit and location /var/log/audit/audit.log, per [Wazuh 4.14 configuration](https://documentation.wazuh.com/4.14/user-manual/capabilities/system-calls-monitoring/audit-configuration.html). Use [version-specific logcollector -t/-c](https://documentation.wazuh.com/4.14/user-manual/reference/daemons/wazuh-logcollector.html). Preserve all other bytes; refuse exact/glob overlap in local XML, stop if parse structure unexpected. No assertion this detects every selector, wildcard or effective config. Do not change auditd rules, manager/default group, SSH, firewall, Tailscale, packages, AppArmor, active response or reboot. A temporary interruption in the Wazuh agent is expected during approved restart; independent backup media unavailable, low-impact local rollback only. Keep existing LT SSH and Atlas sessions. Scope is configuration and local service checks only; fresh manager receipt and bounded positive/negative validation separate. No malicious fixtures. Resource limit: one small file copy and config validation, one agent restart (additional restart only on rollback); no load generation; stop if unexpected failure, prolonged restart, loss of SSH, resource pressure, or unrelated workload degradation.

Use the verified directory from RB-01 privately in place of the placeholder. The script stops if current original differs from backup, parses candidate under root-only storage, checks version-matched collector syntax, requires typed APPLY, rechecks the baseline, performs same-directory atomic replacement retaining original mode/UID/GID, tests current configuration, restarts ONLY Wazuh agent, verifies all six core service statuses and five agent processes. Automatic best-effort reversal on failure following atomic replacement restores exact saved file and restarts the agent only if attempted. This does not guarantee recovery after power/SSH interruption or independent host loss; if terminal disconnects or rollback fails, stop and use the manual rollback below after reviewing status. No raw config or validation log content in public evidence. Candidate test log retained root-only. No automatic containment.

```bash
ROLLBACK_DIR='<verified root-only rollback directory>'
if [ "$(hostname -s)" = "darkstar-main-01" ]; then
    sudo bash -s -- "$ROLLBACK_DIR" <<'BASH'
set -euo pipefail
umask 077
base=$1
live=/var/ossec/etc/ossec.conf
saved="$base/before/var/ossec/etc/ossec.conf"
collector=/var/ossec/bin/wazuh-logcollector

metadata() { stat -c '%f:%u:%g:%y' -- "$1"; }
[[ "$base" == /root/darkstar-main-01-prechange.* && -d "$base" && ! -L "$base" ]]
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
    echo "STOP: this block belongs on MAIN-01."
fi
```

**Synthetic preflight:** Local Bash parse and synthetic XML candidate insertion passed; duplicate and overlapping wildcard cases refused as intended. This did not execute real service commands or validate Wazuh runtime behavior.

## Manual reversal if required (separate owner-approved recovery)

On MAIN-01 only, substitute the same privately recorded verified directory. Confirm baseline before-copy exists, mode/owner and bytes match saved scratch copy; do not select an unverified newest backup. Preserve any unexpected concurrent edits for review. Use a unique temporary file in /var/ossec/etc, copy saved ossec.conf with cp -a and atomically replace /var/ossec/etc/ossec.conf using mv -T. Check byte equality and selected metadata; run /var/ossec/bin/wazuh-logcollector -t. If it passes restart wazuh-agent only, verify agent/other core services locally and agent 005 status centrally. If a check fails, stop, preserve evidence and use authorized recovery; no SSH or network change. The protected same-disk copy is not a disaster backup.

| Test | Expected | Actual | Result |
|---|---|---|---|
| WC-01 candidate | Original baseline matches saved copy; candidate has exactly one new source and passes logcollector test | Pending | Planned |
| WC-02 approved application | Owner types APPLY; atomic replace, preserved owner/mode, installed syntax pass | Pending | Planned |
| WC-03 local health | Agent restart only; six core services active, five Wazuh processes running | Pending | Planned |
| WC-04 manager and event receipt | Verify existing agent identity/connection and new audit delivery with scoped benign fixture; separate documented step | Pending | Planned |

If local checks fail, record automatic reversal outcome; no repeat without assessment. Local checks alone do not establish ingestion or rule coverage, independent restore, detection effectiveness or lab acceptance. Continue to separately scoped manager event validation and targeted audit rules only after reviewed results.
