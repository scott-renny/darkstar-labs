# MAIN-01 — ClamAV endpoint protection and Wazuh integration

**Prepared:** 2026-12-19. **Status:** read-only implementation preflight prepared; no packages installed or daemon enabled. Existing Phase 5 lab references DS-09, SOC-01/06/07, DFIR-05, AUTO-09, GRC-03; no new counted lab. [Integrated validation plan](main-01-hardening-labs.md) · [Audit baseline](main-01-audit-baseline.md).

## Decision and boundaries

Use ClamAV (GPLv2 engine) as a complementary signature-based malware scanner on the authorized Linux Mint 22.3/Ubuntu 24.04-based workstation; use the existing centrally managed Wazuh 4.14.11 agent/Atlas v1 for alerts. Wazuh audit configuration-change detection is now evidenced for three actual events, not a substitute for malware detection. ClamAV does not replace general behavioral detection, file integrity or network IDS. No second EDR agent, custom decoder, network socket, broad scan, full filesystem or shared storage scan, automatic removal/quarantine, active response, root-wide blocking or reboot at this stage. No live malware. FOSS/KISS; use supported signed distro packages, not third-party install scripts. Candidate package versions/provenance and maintenance status must be reviewed from MAIN-01, no assumption from public package pages. ClamAV upstream recommends at least 3 GiB RAM and 5 GiB disk free for its scanner alone; require measured headroom for existing Docker, Ollama, desktop and Wazuh workloads as well. No change to package holds, unrelated packages, SSH, Tailscale, firewall, boot or Atlas services. No independent physical backup media; preserve local rollback limitations, require separate owner approval and verify package/service reversal before applying an install plan.

Wazuh **4.14** documents ClamAV via syslog and prebuilt rules (including expected detection rule 52502); not the 5.x integration workflow. Verify existing local/received collection and actual syslog route; avoid duplicate inputs. Check manager's built-in decoder/rule with a scoped synthetic logtest if needed, then use actual benign fixture correlation, not changes to default group. Use Unix-domain socket with minimal necessary permissions; do not expose port 3310. Never treat a running clamd process as on-access protection; `clamonacc` would be a separate later decision, notification-only initially and narrow designated directory. Do not enable interception/prevention automatically.

## CV-01 — read-only compatibility preflight

Verify cached distro package candidates and dependency simulation (no removal; no package installs/updates; do not bypass holds), resource headroom, service status and rsyslog, residual paths and listeners, exact or potentially overlapping existing source entries in local XML, optional kernel fanotify support. A local XML match is not proof of effective collection or complete centralized policy. Current local apt cache is not proof of current security patch availability; verify refresh and re-simulation separately if necessary. Do not proceed on incompatible source, package conflict, removal/upgrade of unrelated services, failed health or insufficient headroom. No configuration output exposing secrets; candidate package origin URLs can be reviewed locally before sharing if sensitive.

```bash
if [ "$(hostname -s)" = "darkstar-main-01" ]; then
    echo "=== CLAMAV PACKAGE CANDIDATES ==="
    apt-cache policy clamav clamav-daemon clamav-freshclam clamdscan
    echo "=== PACKAGE INSTALL SIMULATION (NO CHANGES) ==="
    sudo apt-get -s --no-remove --no-install-recommends install \
        clamav clamav-daemon clamav-freshclam clamdscan

    echo "=== REMAINING RESOURCE HEADROOM ==="
    free -h
    df -h / /var/lib /var/log
    uptime
    echo "=== CORE SERVICE HEALTH ==="
    for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
        printf '%-20s %s\n' "$svc" "$(systemctl is-active "$svc")"
    done

    echo "=== EXISTING CLAMAV FOOTPRINT ==="
    systemctl list-unit-files 'clamav*' --no-pager --no-legend
    for path in /etc/clamav /var/lib/clamav /var/log/clamav /run/clamav /var/log/syslog; do
        if sudo test -e "$path"; then
            sudo stat -c '%n type=%F mode=%a owner=%U:%G' "$path"
        else
            printf '%s: absent\n' "$path"
        fi
    done
    printf 'TCP listeners on port 3310: '
    sudo ss -H -lnt 'sport = :3310' | wc -l

    echo "=== WAZUH LOCAL COLLECTION ROUTES ==="
    sudo python3 - <<'PY'
from pathlib import Path
import fnmatch, re, xml.etree.ElementTree as ET

path = Path("/var/ossec/etc/ossec.conf")
try:
    raw = re.sub(r"^\s*<\?xml[^?]*\?>", "", path.read_text(), count=1)
    root = ET.fromstring("<root>" + raw + "</root>")
except (OSError, UnicodeError, ET.ParseError):
    print("Local agent XML inspection failed; stop before changing collection.")
    raise SystemExit(1)
sources = []
for block in root.findall(".//localfile"):
    location = (block.findtext("location") or "").strip()
    fmt = (block.findtext("log_format") or "").strip()
    if location:
        sources.append((location, fmt))
for label, wanted in [
    ("syslog", "/var/log/syslog"),
    ("journald", "journald"),
    ("audit", "/var/log/audit/audit.log"),
    ("ClamAV log", "/var/log/clamav/clamav.log"),
]:
    matches = [(loc, fmt) for loc, fmt in sources
               if loc == wanted or (loc.startswith("/") and fnmatch.fnmatchcase(wanted, loc))]
    print(f"{label}: matching local entries={len(matches)} formats="
          + (",".join(fmt for _, fmt in matches) if matches else "none"))
PY
    echo "=== OPTIONAL ON-ACCESS KERNEL CAPABILITIES (FUTURE PHASE) ==="
    if [ -r "/boot/config-$(uname -r)" ]; then
        grep -E '^(CONFIG_FANOTIFY|CONFIG_FANOTIFY_ACCESS_PERMISSIONS)=' "/boot/config-$(uname -r)" || true
    else
        echo "Kernel configuration not readable; defer capability determination."
    fi
else
    echo "STOP: this block belongs on MAIN-01."
fi
```

## Subsequent stages (planned, separate approval)

| Stage | Expected acceptance | Status |
|---|---|---|
| CV-01 compatibility | Intended packages from trusted supported signed distribution sources; no unrelated removals/upgrades, adequate resource headroom; intended log route established and no existing listener conflict | Prepared |
| CV-02 rollback and install | Record before-state package set/config/socket/service metadata, exact package plan, rollback/same-disk limits, owner approval; install only approved packages; verify signatures and updater, Unix socket and no TCP listener; no automatic on-access or unrelated changes | Planned |
| CV-03 local scanner | Up-to-date signature DB metadata/health, ClamD readiness, benign clean control returns clean and designated harmless EICAR fixture returns detected; no deletion/quarantine actions; fixture removed; bounded scan only; process/memory/service health observed | Planned |
| CV-04 central detection | Existing syslog route verified; standard decoder/rule and exact positive fixture/path/agent/time received as manager alert; negative control reviewed, no automatic response, no default-group edits; if source missing, design one narrowly scoped collection change with fresh validated backup | Planned |
| CV-05 operational coverage | Determine update freshness, log rotation, scoped on-demand scanning and resource/false-positive implications, later evaluate narrow notification-only on-access under a separate approved change | Planned |

Use only recognized harmless EICAR material in unique private non-synchronized temporary location, remove test artifact and verify cleanup. Never fetch actual malicious samples or upload private files. No formal audit claim or completed lab until scoped acceptance and cleanup evidence satisfied. Record change/evidence in private DARKSTAR-GRC and operational implementation in MAIN-01; keep public procedures sanitized.

## Upstream references

- [Wazuh 4.14 ClamAV logs collection](https://documentation.wazuh.com/4.14/user-manual/capabilities/malware-detection/clam-av-logs-collection.html)
- [ClamAV license, supported/tested platform and system recommendations](https://docs.clamav.net/Introduction.html)
- [ClamAV installation](https://docs.clamav.net/manual/Installing.html), [configuration](https://docs.clamav.net/manual/Usage/Configuration.html), [scanning and on-access limitations](https://docs.clamav.net/manual/Usage/Scanning.html)
- Ubuntu Noble: [clamav](https://packages.ubuntu.com/noble/clamav), [clamav-daemon](https://packages.ubuntu.com/noble/clamav-daemon), [clamav-freshclam](https://packages.ubuntu.com/noble/clamav-freshclam), [clamdscan](https://packages.ubuntu.com/noble/clamdscan)

Shell/Python syntax preflight checked outside production; package candidates, actual host evidence and configuration remain pending.
