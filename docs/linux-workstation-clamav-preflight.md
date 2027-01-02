# Linux workstation — ClamAV endpoint protection and Wazuh integration

> **Public sanitization notice:** This is a sanitized engineering record. Internal hostnames, SSH aliases and personal home-directory paths have been replaced with placeholders such as `WORKSTATION_HOSTNAME`, `LEGACY_SERVER_HOSTNAME`, `LEGACY_SERVER_SSH_ALIAS` and `LOCAL_USER`. Command examples containing these placeholders are illustrative and are **not executable as published**. Do not run them unchanged; use the private operational record and verify the target, scope, rollback and approval before any live action.

**Prepared:** 2026-12-19. **Status:** read-only compatibility preflight passed at observed scope; protected archive staging passed; controlled masked installation passed; restricted scanner/socket/logging settings saved and three databases verified; initial activation blocked and masks restored; exact package-generated drop-in provenance verified, guarded retry passed; restricted scanner runtime ready, local detection prepared, startup enablement and receipt pending. Existing Phase 5 lab references DS-09, SOC-01/06/07, DFIR-05, AUTO-09, GRC-03; no new counted lab. [Integrated validation plan](linux-workstation-hardening-labs.md) · [Audit baseline](linux-workstation-audit-baseline.md).

## Decision and boundaries

Use ClamAV (GPLv2 engine) as a complementary signature-based malware scanner on the authorized Linux Mint 22.3/Ubuntu 24.04-based workstation; use the existing centrally managed Wazuh 4.14.11 agent/legacy server for alerts. Wazuh audit configuration-change detection is now evidenced for three actual events, not a substitute for malware detection. ClamAV does not replace general behavioral detection, file integrity or network IDS. No second EDR agent, custom decoder, network socket, broad scan, full filesystem or shared storage scan, automatic removal/quarantine, active response, root-wide blocking or reboot at this stage. No live malware. FOSS/KISS; use supported signed distro packages, not third-party install scripts. Candidate package versions/provenance and maintenance status must be reviewed from Linux workstation, no assumption from public package pages. ClamAV upstream recommends at least 3 GiB RAM and 5 GiB disk free for its scanner alone; require measured headroom for existing Docker, Ollama, desktop and Wazuh workloads as well. No change to package holds, unrelated packages, SSH, Tailscale, firewall, boot or legacy server services. No independent physical backup media; preserve local rollback limitations, require separate owner approval and verify package/service reversal before applying an install plan.

Wazuh **4.14** documents ClamAV via syslog and prebuilt rules (including expected detection rule 52502); not the 5.x integration workflow. Verify existing local/received collection and actual syslog route; avoid duplicate inputs. Check manager's built-in decoder/rule with a scoped synthetic logtest if needed, then use actual benign fixture correlation, not changes to default group. Use Unix-domain socket with minimal necessary permissions; do not expose port 3310. Never treat a running clamd process as on-access protection; `clamonacc` would be a separate later decision, notification-only initially and narrow designated directory. Do not enable interception/prevention automatically.

## CV-01 — read-only compatibility preflight

Verify cached distro package candidates and dependency simulation (no removal; no package installs/updates; do not bypass holds), resource headroom, service status and rsyslog, residual paths and listeners, exact or potentially overlapping existing source entries in local XML, optional kernel fanotify support. A local XML match is not proof of effective collection or complete centralized policy. Current local apt cache is not proof of current security patch availability; verify refresh and re-simulation separately if necessary. Do not proceed on incompatible source, package conflict, removal/upgrade of unrelated services, failed health or insufficient headroom. No configuration output exposing secrets; candidate package origin URLs can be reviewed locally before sharing if sensitive.

```bash
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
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
    echo "STOP: this block belongs on Linux workstation."
fi
```

## Subsequent stages (planned, separate approval)

| Stage | Expected acceptance | Status |
|---|---|---|
| CV-01 compatibility | Intended packages from trusted supported signed distribution sources; no unrelated removals/upgrades, adequate resource headroom; intended log route established and no existing listener conflict | Package candidates/simulation, resource and footprint checks passed (scoped); local journald/audit entries present, syslog route gap identified; signature/route acceptance pending |
| CV-02 rollback and install | Record before-state package set/config/socket/service metadata, exact package plan, rollback/same-disk limits, owner approval; stage verified packages without installation; separate approval to install; verify signatures and updater, Unix socket and no TCP listener; no automatic on-access or unrelated changes | CV-02A staging, CV-02B masked installation and CV-02C restricted settings/initial DB verification passed; CV-02D first activation blocked before startup; masks restored; CV-02D-1 provenance and CV-02D-2 guarded runtime readiness passed |
| CV-03 local scanner | Up-to-date signature DB metadata/health, ClamD readiness, benign clean control returns clean and designated harmless EICAR fixture returns detected; no deletion/quarantine actions; fixture removed; bounded scan only; process/memory/service health observed | Runtime readiness passed; bounded clean/EICAR local tests prepared |
| CV-04 central detection | Existing syslog route verified; standard decoder/rule and exact positive fixture/path/agent/time received as manager alert; negative control reviewed, no automatic response, no default-group edits; if source missing, design one narrowly scoped collection change with fresh validated backup | Planned |
| CV-05 operational coverage | Determine update freshness, log rotation, scoped on-demand scanning and resource/false-positive implications, later evaluate narrow notification-only on-access under a separate approved change | Planned |

Use only recognized harmless EICAR material in unique private non-synchronized temporary location, remove test artifact and verify cleanup. Never fetch actual malicious samples or upload private files. No formal audit claim or completed lab until scoped acceptance and cleanup evidence satisfied. Record change/evidence in private DARKSTAR-GRC and operational implementation in Linux workstation; keep public procedures sanitized.

## Upstream references

- [Wazuh 4.14 ClamAV logs collection](https://documentation.wazuh.com/4.14/user-manual/capabilities/malware-detection/clam-av-logs-collection.html)
- [ClamAV license, supported/tested platform and system recommendations](https://docs.clamav.net/Introduction.html)
- [ClamAV installation](https://docs.clamav.net/manual/Installing.html), [configuration](https://docs.clamav.net/manual/Usage/Configuration.html), [scanning and on-access limitations](https://docs.clamav.net/manual/Usage/Scanning.html)
- Ubuntu Noble: [clamav](https://packages.ubuntu.com/noble/clamav), [clamav-daemon](https://packages.ubuntu.com/noble/clamav-daemon), [clamav-freshclam](https://packages.ubuntu.com/noble/clamav-freshclam), [clamdscan](https://packages.ubuntu.com/noble/clamdscan)

Shell/Python syntax preflight checked outside production; package candidates, actual host evidence and configuration remain pending.

## CV-01 observation (2026-12-19)

Cached candidates for clamav, clamav-daemon, clamav-freshclam and clamdscan all 1.5.5+dfsg-0ubuntu0.24.04.1 from Ubuntu Noble updates/security main. Simulation returned exactly six new packages (four requested, clamav-base and libclamav12), zero upgrades/removals. No installed candidates or existing ClamAV paths/units, zero TCP 3310 listeners. Available memory 25 GiB, root free 754 GiB at 13% use, swap unused; load 0.00 at snapshot. Six core services and rsyslog active. /var/log/syslog exists syslog:adm mode 0640, zero matching local Wazuh syslog entries, one journald and one audit entry, no dedicated ClamAV log entry. Existing Wazuh 4.14 route therefore needs validation rather than adding duplicate broad collection; do not assume journal-only behavior is equivalent to the documented syslog route. Fanotify and fanotify access permissions compiled in; this is not on-access application readiness. No package change or fresh package-list refresh; local source/candidate and simulation checked, verify hashes of actual archives and version compatibility. Preflight evidence EVD-0027; proposed CHG-REC-022 pending owner package-staging approval.

## CV-02A — protected before-state and archive inspection (passed, scoped)

Separate the download from installation. Recheck no existing package records except not-installed, paths absent, dpkg audit clean, no 3310 listener, core service health, exact resolver output (six specific new packages at observed version, no removals). Owner types STAGE. Root-only newly created staging directory stores package inventory, manual/hold lists, reviewed simulation, and fresh Wazuh local config copy (not used to restore package DB). APT download-only retrieves exact archives without installing or invoking package maintainer scripts; verify each cached package name/version/architecture and SHA256 against trusted local APT metadata, copy to root-only stage, record manifest; extract vendor control scripts, daemon/updater payload and inspect selected systemd units, maintainer start hooks and debconf defaults without executing them. Refuse unexpected package state, mismatch, missing archive or service degradation. Compare package inventory, manual/hold lists and Wazuh configuration before/after. APT cache and protected scratch files are disk writes; no service/configuration package change. Result is staging and inspection only, not a signature DB or engine test, actual package install or proof of operational defaults. Vendor defaults/install hooks must be reviewed before separately approved installation. If staging fails retain evidence and review, do not purge package cache or execute vendor scripts. Later rollback: confirm exact six package delta; simulate removal/purge of only additions and verify no unrelated impact, preserve evidence, review service/socket/account/data remnants; never overwrite dpkg database, autoremove unrelated packages or claim independent recovery. Same-disk preparation does not address disk failure. No changes to Wazuh, network, boot or package holds.

```bash
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s <<'BASH'
set -euo pipefail
umask 077
version='1.5.5+dfsg-0ubuntu0.24.04.1'
packages=(clamav clamav-base clamav-daemon clamav-freshclam clamdscan libclamav12)
spec=()
for pkg in "${packages[@]}"; do
    status=$(dpkg-query -W -f='${db:Status-Status}' "$pkg" 2>/dev/null || true)
    [[ -z "$status" || "$status" == not-installed ]] ||
        { echo "STOP: existing package state: $pkg $status"; exit 1; }
    spec+=("$pkg=$version")
done
for path in /etc/clamav /var/lib/clamav /var/log/clamav /run/clamav; do
    [[ ! -e "$path" && ! -L "$path" ]] ||
        { echo "STOP: unexpected existing path $path"; exit 1; }
done
audit=$(dpkg --audit)
[[ -z "$audit" ]]
[[ -z "$(ss -H -lnt 'sport = :3310')" ]]
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
done

echo "=== RECONFIRM EXACT SIX-PACKAGE PLAN ==="
plan=$(apt-get -s --no-remove --no-install-recommends install "${spec[@]}")
printf '%s\n' "$plan"
expected=$(for pkg in "${packages[@]}"; do printf '%s %s\n' "$pkg" "$version"; done | LC_ALL=C sort)
actual=$(printf '%s\n' "$plan" | awk '/^Inst / {sub(/^\(/,"",$3); print $2, $3}' | LC_ALL=C sort)
[[ "$expected" == "$actual" ]] ||
    { echo "STOP: package plan differs from the reviewed six new packages"; exit 1; }
if grep -Eq '^(Remv|Purg) ' <<< "$plan"; then
    echo "STOP: unexpected package removal"; exit 1
fi

printf 'Type STAGE to save before-state and download these packages only: '
read -r approval </dev/tty
[[ "$approval" == STAGE ]] || { echo "Cancelled."; exit 0; }
stage=$(mktemp -d /root/WORKSTATION_HOSTNAME-clamav-preinstall.XXXXXXXX)
printf 'Staging directory: %s\n' "$stage"
stat -c 'Permissions=%a owner=%U:%G' "$stage"
mkdir "$stage/debs" "$stage/control" "$stage/payload"
snapshot_packages() {
    dpkg-query -W -f='${binary:Package}\t${Version}\t${db:Status-Abbrev}\n' | LC_ALL=C sort
}
snapshot_packages > "$stage/packages-before.tsv"
apt-mark showmanual | LC_ALL=C sort > "$stage/manual-before.txt"
apt-mark showhold | LC_ALL=C sort > "$stage/holds-before.txt"
printf '%s\n' "$plan" > "$stage/install-plan.txt"
cp -a /var/ossec/etc/ossec.conf "$stage/ossec.conf.before"
cmp -s /var/ossec/etc/ossec.conf "$stage/ossec.conf.before"

echo "=== DOWNLOAD ONLY — NO PACKAGE INSTALLATION ==="
apt-get --download-only -y --no-remove --no-install-recommends install "${spec[@]}"

echo "=== VERIFY ARCHIVES AGAINST APT METADATA ==="
shopt -s nullglob
for pkg in "${packages[@]}"; do
    matches=()
    for deb in /var/cache/apt/archives/"$pkg"_*.deb; do
        [[ "$(dpkg-deb -f "$deb" Package)" == "$pkg" &&
           "$(dpkg-deb -f "$deb" Version)" == "$version" ]] || continue
        arch=$(dpkg-deb -f "$deb" Architecture)
        [[ "$arch" == amd64 || "$arch" == all ]] || continue
        matches+=("$deb")
    done
    [[ "${#matches[@]}" -eq 1 ]] ||
        { echo "STOP: exact cached archive not unique for $pkg"; exit 1; }
    dest="$stage/debs/$(basename "${matches[0]}")"
    install -m 0600 "${matches[0]}" "$dest"
    digest=$(sha256sum "$dest" | awk '{print $1}')
    hashes=$(apt-cache show "$pkg=$version" | awk '/^SHA256: / {print $2}')
    grep -Fxq "$digest" <<< "$hashes" ||
        { echo "STOP: APT metadata hash mismatch for $pkg"; exit 1; }
    printf '%s %s SHA256 MATCH\n' "$pkg" "$version"
    dpkg-deb -e "$dest" "$stage/control/$pkg"
    case "$pkg" in
        clamav-daemon|clamav-freshclam)
            dpkg-deb -x "$dest" "$stage/payload/$pkg"
            ;;
    esac
done
(cd "$stage/debs" && sha256sum ./*.deb) > "$stage/SHA256SUMS"

echo "=== INSPECT PACKAGED SYSTEMD UNITS (NOT EXECUTED) ==="
while IFS= read -r -d '' unit; do
    printf '\n--- %s ---\n' "$(basename "$unit")"
    grep -E '^(Type|ExecStart|ExecStartPre|ListenStream|SocketMode|SocketGroup|WantedBy|Also|Condition[^=]*)=' "$unit" || true
done < <(find "$stage/payload" -type f \( -name '*.service' -o -name '*.socket' \) -print0)

echo "=== INSPECT PACKAGE DEFAULTS AND STARTUP HOOKS ==="
for pkg in clamav-base clamav-daemon clamav-freshclam; do
    printf '\n--- %s ---\n' "$pkg"
    for script in postinst config; do
        file="$stage/control/$pkg/$script"
        [[ -f "$file" ]] || continue
        echo "$script:"
        grep -nEi 'LocalSocket|TCPSocket|TCPAddr|LogSyslog|OnAccess|clamonacc|invoke-rc.d|deb-systemd-invoke|systemctl|start-stop-daemon' "$file" || true
    done
    file="$stage/control/$pkg/templates"
    if [[ -f "$file" ]]; then
        awk 'BEGIN {RS=""; FS="\n"} tolower($0) ~ /^template: [^\n]*(socket|tcp|syslog|onaccess|clamonacc|start)/ {
            for(i=1;i<=NF;i++) if($i ~ /^(Template|Type|Default):/) print $i
        }' "$file"
    fi
done

echo "=== CONFIRM NO PACKAGE OR CORE CONFIGURATION CHANGE ==="
cmp -s "$stage/packages-before.tsv" <(snapshot_packages) ||
    { echo "STOP: package state changed during staging; review locally"; exit 1; }
cmp -s "$stage/manual-before.txt" <(apt-mark showmanual | LC_ALL=C sort)
cmp -s "$stage/holds-before.txt" <(apt-mark showhold | LC_ALL=C sort)
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
    printf '%-20s active\n' "$svc"
done
echo "Staging and before-state checks: PASS"
printf 'Retain for install/rollback review: %s\n' "$stage"
echo "No ClamAV packages installed, no service started by this procedure."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

Shell syntax of outer and inner script checked outside Linux workstation. Archive availability, hashes, default review, before-state comparison and package installation not yet observed. [Ubuntu Noble apt-get(8)](https://manpages.ubuntu.com/manpages/noble/man8/apt-get.8.html).

**CV-02A observed result:** Owner approved STAGE. Root-owned 0700 protected before-state retained. Exact pinned six-package plan, 15.9 MB downloaded in download-only mode (estimated added installed footprint 49.6 MB, not yet installed). Six archive SHA256 values matched local trusted APT metadata. Extracted vendor controls and selected payload inspected without executing package scripts. Package set/manual/hold flags and Wazuh config unchanged; seven services active. No packages installed or services started by the procedure. Local staging is not an independent restore. EVD-0028 / CHG-REC-022.

## CV-02B — install verified packages with scanner activation blocked (passed, scoped)

**Vendor default finding:** The packaged on-access unit invokes clamonacc with automatic file-moving behaviour; do not allow this service to start. The packaged daemon socket targets /run/clamav/clamd.ctl and uses group clamav but did not declare SocketMode in the inspected lines; systemd's default filesystem socket mode is 0666. Debconf default TcpOrLocal=UNIX, LocalSocketMode=666, LogSyslog=false, TCP port/address defaults 3310/any apply if TCP selected. Maintainer hooks may request daemon/socket starts, and freshclam postinst requests updater startup. Defaults do not establish actual installed configuration. No file moving, quarantine, prevention or network scanner listener allowed. Persistently mask clamav-clamonacc.service, clamav-daemon.service and clamav-daemon.socket **before** installation; do not enable/activate on access. Keep daemon/socket masks until separate approved hardening of both ClamAV and systemd socket configuration, including 0660 and only UNIX local socket; remove only exact daemon/socket masks after validation, retain clamonacc mask. FreshClam allowed to start/init signature updates; if updater cannot notify masked daemon, record and diagnose later, no repeated manual update or forced start. No global policy-rc.d, no SSH/firewall/reboot or Wazuh changes.

Recheck exact before-state and local package archives: protected stage, manifest and current APT SHA256, byte-for-byte cached archive, identical pinned resolver result, absent prior scanner units/paths/listener, existing core health. Owner types INSTALL. Mask only the three verified absent-to-be-installed units persistently; no unrelated masks. Verify /dev/null and masked state; install six pinned cached packages with --no-download --no-remove, no recommendations, typed approval, noninteractive package defaults. Verify exact installed versions and no unrelated installed-package/flag, hold or Wazuh config changes; dpkg audit; mask status and inactive, no expected UNIX socket/TCP 3310 listener or clamd/clamonacc process, seven core services active. Inspect installed daemon/updater selected non-secret settings and signature file presence; updater readiness and signature freshness remain separate. On failure retain protected stage, masks and exact package state and stop for review; no automatic unmask, purge or rollback of dpkg database. Subsequent reversal requires separately simulated exact package purge/remove without impact, explicit owner approval and reviewed residual masks/account/data/caches; same-disk backup not independent restore. If apt maintainer script fails because of the masks, diagnose without bypassing guard; do not start unsafe defaults. No live scan, deletion or malware test. Prepared shell syntax and isolated systemctl --root mask creation checked outside production.

```bash
STAGE='<verified root-only package staging directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$STAGE" <<'BASH'
set -euo pipefail
umask 077
stage=$1
version='1.5.5+dfsg-0ubuntu0.24.04.1'
packages=(clamav clamav-base clamav-daemon clamav-freshclam clamdscan libclamav12)
units=(clamav-clamonacc.service clamav-daemon.service clamav-daemon.socket)
spec=()
[[ "$stage" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.* && -d "$stage" && ! -L "$stage" ]]
[[ "$(stat -c '%a:%u' "$stage")" == 700:0 ]]
snapshot_packages() {
    dpkg-query -W -f '${binary:Package}\t${Version}\t${db:Status-Abbrev}\n' | LC_ALL=C sort
}
cmp -s "$stage/packages-before.tsv" <(snapshot_packages)
cmp -s "$stage/manual-before.txt" <(apt-mark showmanual | LC_ALL=C sort)
cmp -s "$stage/holds-before.txt" <(apt-mark showhold | LC_ALL=C sort)
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
for path in /etc/clamav /var/lib/clamav /var/log/clamav /run/clamav; do
    [[ ! -e "$path" && ! -L "$path" ]]
done
[[ -z "$(ss -H -lnt 'sport = :3310')" ]]
for unit in "${units[@]}"; do
    [[ "$(systemctl show "$unit" -p LoadState --value)" == not-found ]]
    for dir in /etc/systemd/system /run/systemd/system; do
        [[ ! -e "$dir/$unit" && ! -L "$dir/$unit" ]]
    done
done
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
done

echo "=== VERIFY STAGED AND CACHED ARCHIVES ==="
(cd "$stage/debs" && sha256sum -c "$stage/SHA256SUMS")
shopt -s nullglob
for pkg in "${packages[@]}"; do
    debs=("$stage/debs/${pkg}_"*.deb)
    [[ "${#debs[@]}" -eq 1 ]]
    deb=${debs[0]}
    [[ "$(dpkg-deb -f "$deb" Package)" == "$pkg" ]]
    [[ "$(dpkg-deb -f "$deb" Version)" == "$version" ]]
    digest=$(sha256sum "$deb" | awk '{print $1}')
    hashes=$(apt-cache show "$pkg=$version" | awk '/^SHA256: / {print $2}')
    grep -Fxq "$digest" <<< "$hashes"
    cmp -s "$deb" "/var/cache/apt/archives/$(basename "$deb")" ||
        { echo "STOP: matching APT cache archive missing or changed: $pkg"; exit 1; }
    spec+=("$pkg=$version")
done
plan=$(apt-get -s --no-remove --no-install-recommends install "${spec[@]}")
expected=$(for pkg in "${packages[@]}"; do printf '%s %s\n' "$pkg" "$version"; done | LC_ALL=C sort)
actual=$(printf '%s\n' "$plan" | awk '/^Inst / {sub(/^\(/,"",$3); print $2, $3}' | LC_ALL=C sort)
[[ "$actual" == "$expected" ]]
if grep -Eq '^(Remv|Purg) ' <<< "$plan"; then
    echo "STOP: unexpected package removal"; exit 1
fi
printf '%s\n' "$plan"

printf 'Type INSTALL to mask scanner units and install the six verified packages: '
read -r approval </dev/tty
[[ "$approval" == INSTALL ]] || { echo "Cancelled."; exit 0; }

echo "=== PREVENT SCANNER AND ON-ACCESS ACTIVATION ==="
trap 'rc=$?; if (( rc != 0 )); then echo "STOP: retain package state, staging evidence and protective masks for review; do not unmask or purge automatically."; fi' EXIT
systemctl mask "${units[@]}"
for unit in "${units[@]}"; do
    [[ "$(readlink "/etc/systemd/system/$unit")" == /dev/null ]]
    [[ "$(systemctl is-enabled "$unit" 2>/dev/null || true)" == masked ]]
    printf '%s: masked\n' "$unit"
done

echo "=== INSTALL ONLY VERIFIED CACHED PACKAGES ==="
if ! DEBIAN_FRONTEND=noninteractive apt-get --no-download --no-remove \
    --no-install-recommends -y install "${spec[@]}"; then
    echo "STOP: install failed; retain scanner masks and staging directory for review."
    exit 1
fi

echo "=== VALIDATE PACKAGE DELTA ==="
for pkg in "${packages[@]}"; do
    [[ "$(dpkg-query -W -f='${db:Status-Status}:${Version}' "$pkg")" == "installed:$version" ]]
    dpkg-query -W -f='${binary:Package}\t${Version}\n' "$pkg"
done
audit=$(dpkg --audit)
[[ -z "$audit" ]]
snapshot_packages > "$stage/packages-after-install.tsv"
exclude_new() {
    awk -F '\t' '$1 !~ /^(clamav|clamav-base|clamav-daemon|clamav-freshclam|clamdscan|libclamav12)(:[^[:space:]]+)?$/'
}
installed_only() {
    awk -F '\t' 'substr($3,2,1) == "i"'
}
cmp -s <(installed_only < "$stage/packages-before.tsv" | exclude_new) \
       <(installed_only < "$stage/packages-after-install.tsv" | exclude_new)
cmp -s <(exclude_new < "$stage/manual-before.txt") <(apt-mark showmanual | LC_ALL=C sort | exclude_new)
cmp -s "$stage/holds-before.txt" <(apt-mark showhold | LC_ALL=C sort)
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf

echo "=== CONFIRM MASKS AND NO SCANNER LISTENER ==="
for unit in "${units[@]}"; do
    if systemctl is-active --quiet "$unit"; then
        systemctl stop "$unit"
        echo "STOP: unexpected scanner activation: $unit"
        exit 1
    fi
    [[ "$(readlink "/etc/systemd/system/$unit")" == /dev/null ]]
    [[ "$(systemctl is-enabled "$unit" 2>/dev/null || true)" == masked ]]
    printf '%s: masked and inactive\n' "$unit"
done
[[ -z "$(ss -H -lnt 'sport = :3310')" ]]
[[ ! -S /run/clamav/clamd.ctl ]]
if pgrep -x clamd || pgrep -x clamonacc; then
    echo "STOP: unexpected scanner process"; exit 1
fi
echo "No ClamAV TCP 3310 or expected UNIX scanner socket listener; no scanner process."

echo "=== INSTALLED SCANNER AND UPDATE CONFIGURATION ==="
grep -Ei '^[[:space:]]*(LocalSocket|LocalSocketMode|LocalSocketGroup|TCPSocket|TCPAddr|LogSyslog|LogFile|LogTime|LogRotate|User|OnAccessIncludePath|OnAccessMountPath|OnAccessPrevention)[[:space:]]' /etc/clamav/clamd.conf || true
grep -Ei '^[[:space:]]*(DatabaseDirectory|DatabaseMirror|UpdateLogFile|LogSyslog|NotifyClamd|Checks)[[:space:]]' /etc/clamav/freshclam.conf || true
for svc in clamav-freshclam.service clamav-freshclam-once.service; do
    printf '%-35s %s\n' "$svc" "$(systemctl is-active "$svc")"
done
printf 'Signature files present: '
find /var/lib/clamav -maxdepth 1 -type f \( -name '*.cvd' -o -name '*.cld' \) -printf '%f ' 
echo

echo "=== CORE SERVICE HEALTH ==="
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
    printf '%-20s active\n' "$svc"
done
echo "Package installation checks: PASS"
echo "Scanner remains masked; configuration review and signature validation still required."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

[systemctl mask (Ubuntu Noble)](https://manpages.ubuntu.com/manpages/noble/man1/systemctl.1.html) · [systemd.socket SocketMode](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html) · [ClamAV scanner/socket behavior](https://docs.clamav.net/manual/Usage/Scanning.html). Package installation succeeded; scanner activation remains pending.

**CV-02B observed result (2026-12-19):** All six pinned archives reverified; owner approved INSTALL; three protective masks created before installation. APT installed exactly six specified packages (zero upgrades/removals). Package preset warnings against masked service/socket were expected from policy; APT completed and dpkg audit and exact package delta/flags/holds/Wazuh config checks passed. All three masks remained and units inactive; no scanner process, TCP 3310 or expected UNIX socket. Seven pre-existing services active. Installed defaults LocalSocket /var/run/clamav/clamd.ctl, group clamav, mode 666, User clamav, LogSyslog false; no reported TCP or active on-access path settings. FreshClam active, once unit inactive; database directory configured with NotifyClamd, 24 checks and vendor mirror defaults. No signature files present at snapshot, not proof of updater failure or success. EVD-0029. No scanner/EDR readiness, no malware detection yet.

## CV-02C — restricted local scanner settings and signature observation (passed, scoped)

Keep all three persistent masks throughout. Require baseline protected stage, regular config files, absent new socket override, no scanner process/listeners, existing Wazuh config unchanged and core service health. Protected fresh before-state copy (clamd.conf and freshclam.conf) and exact candidate edit restricted to two lines: LocalSocketMode 666 -> 660, LogSyslog false -> true per Wazuh 4.14 guidance. Verify unique intended local UNIX socket, group and user; refuse active TCP settings or on-access include/mount/prevention. Preserve remaining generated config (including timestamp/rotation settings); do not edit FreshClam or agent collector. Prepare new root-owned socket drop-in 10-darkstar-socket.conf under /etc/systemd/system/clamav-daemon.socket.d with [Socket] SocketMode=0660 (socket unit separately controls filesystem mode). Clamconf candidate inspection is not proof scanner can start. After typed CONFIGURE and fresh before-state comparisons, install only clamd.conf atomically with preserved mode/ownership and new exact drop-in, verify bytes and all masks/inactive/no listeners/core health and unchanged updater/agent config. Best-effort reverse exact new drop-in/directory and restore verified clamd.conf on pre-acceptance failure; retain masks and private before-state, no overwrite of unexpected concurrent changes. No systemd daemon-reload, scanner activation or service restarts; effective socket property/actual permissions tested after separately approved unmask/activation.

Observe FreshClam state and main/daily/bytecode .cvd/.cld presence, timestamps, size and bounded sigtool --info metadata with verification if reported, recent updater journal status/errors. Do not invoke freshclam manually or start scanner against missing/stale database, do not mistake active updater or file presence for freshness/verified DB loading. NotifyClamd can report connection failure while daemon masked and is reviewed separately. Database acceptance, scoped scan, central alert and runtime permissions remain pending. Shell/Python syntax and synthetic exact two-line replacement and TCP config rejection passed outside production. Same-disk recovery only, no independent backup or formal audit.

```bash
STAGE='<verified root-only package staging directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$STAGE" <<'BASH'
set -euo pipefail
umask 077
stage=$1
live=/etc/clamav/clamd.conf
fresh=/etc/clamav/freshclam.conf
dropdir=/etc/systemd/system/clamav-daemon.socket.d
drop="$dropdir/10-darkstar-socket.conf"
units=(clamav-clamonacc.service clamav-daemon.service clamav-daemon.socket)
[[ "$stage" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.* && -d "$stage" && ! -L "$stage" ]]
[[ "$(stat -c '%a:%u' "$stage")" == 700:0 ]]
[[ -f "$live" && ! -L "$live" && -f "$fresh" && ! -L "$fresh" ]]
[[ ! -e "$dropdir" && ! -L "$dropdir" ]]
for unit in "${units[@]}"; do
    [[ "$(readlink "/etc/systemd/system/$unit")" == /dev/null ]]
    [[ "$(systemctl is-enabled "$unit" 2>/dev/null || true)" == masked ]]
    if systemctl is-active --quiet "$unit"; then
        echo "STOP: unexpected active unit $unit"; exit 1
    fi
done
[[ -z "$(ss -H -lnt 'sport = :3310')" && ! -S /run/clamav/clamd.ctl ]]
if pgrep -x clamd || pgrep -x clamonacc; then
    echo "STOP: unexpected scanner process"; exit 1
fi
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
done

echo "=== PREPARE PROTECTED CONFIGURATION CANDIDATE ==="
work=$(mktemp -d "$stage/config-preparation.XXXXXXXX")
printf 'Configuration preparation directory: %s\n' "$work"
mkdir "$work/before" "$work/candidate"
cp -a "$live" "$fresh" "$work/before/"
cp -a "$live" "$fresh" "$work/candidate/"
cmp -s "$live" "$work/before/clamd.conf"
cmp -s "$fresh" "$work/before/freshclam.conf"
candidate="$work/candidate/clamd.conf"
python3 - "$candidate" <<'PY'
from pathlib import Path
import re, sys
p = Path(sys.argv[1])
data = p.read_bytes()
values = {}
for line in data.splitlines():
    s = line.strip()
    if s and not s.startswith(b"#"):
        parts = s.split(None, 1)
        if len(parts) == 2:
            values.setdefault(parts[0], []).append(parts[1])
expected = {b"LocalSocket": [b"/var/run/clamav/clamd.ctl"],
            b"LocalSocketGroup": [b"clamav"], b"LocalSocketMode": [b"666"],
            b"User": [b"clamav"], b"LogSyslog": [b"false"]}
for name, value in expected.items():
    if values.get(name) != value:
        raise SystemExit("STOP: unexpected current directive " + name.decode())
for name in (b"TCPSocket", b"TCPAddr", b"OnAccessIncludePath",
             b"OnAccessMountPath", b"OnAccessPrevention"):
    if name in values:
        raise SystemExit("STOP: unexpected active directive " + name.decode())
data, count1 = re.subn(rb"(?m)^([ \t]*LocalSocketMode[ \t]+)666([ \t]*)$", rb"\g<1>660\2", data)
data, count2 = re.subn(rb"(?m)^([ \t]*LogSyslog[ \t]+)false([ \t]*)$", rb"\g<1>true\2", data)
if (count1, count2) != (1, 1):
    raise SystemExit("STOP: exact two-directive replacement failed")
p.write_bytes(data)
print("Candidate: exactly LocalSocketMode 660 and LogSyslog true")
PY
printf '[Socket]\nSocketMode=0660\n' > "$work/candidate/10-darkstar-socket.conf"
echo "=== CANDIDATE INSPECTION ==="
if ! clamconf -n -c "$work/candidate" > "$work/clamconf-candidate.txt" 2>&1; then
    echo "STOP: clamconf inspection returned failure; see protected report"
    exit 1
fi
if grep -Eiq 'error.*(parse|config)|can.t (open|parse).*\.conf' "$work/clamconf-candidate.txt"; then
    echo "STOP: candidate configuration parse error; review protected report"
    exit 1
fi
grep -E '^(LocalSocket|LocalSocketGroup|LocalSocketMode|User|LogSyslog)[[:space:]]' "$candidate"
cat "$work/candidate/10-darkstar-socket.conf"
printf 'Type CONFIGURE to install only the reviewed scanner settings (no activation): '
read -r approval </dev/tty
[[ "$approval" == CONFIGURE ]] || { echo "Cancelled; candidate retained."; exit 0; }
cmp -s "$live" "$work/before/clamd.conf"
cmp -s "$fresh" "$work/before/freshclam.conf"
[[ ! -e "$dropdir" && ! -L "$dropdir" ]]

changed=0
dir_created=0
drop_created=0
accepted=0
temp=''
rollback() {
    rc=$?
    trap - EXIT
    if [[ -n "$temp" ]]; then rm -f "$temp" || true; fi
    if (( !accepted )); then
        echo "=== REVERSE ONLY THE NEW CONFIGURATION CHANGES ==="
        if (( drop_created )); then
            if cmp -s "$drop" "$work/candidate/10-darkstar-socket.conf"; then
                rm -- "$drop" || rc=1
            else
                echo "STOP: drop-in changed unexpectedly; retain for review"; rc=1
            fi
        fi
        if (( dir_created )); then rmdir -- "$dropdir" || rc=1; fi
        if (( changed )); then
            if cmp -s "$live" "$candidate"; then
                restore=$(mktemp /etc/clamav/.darkstar-restore.XXXXXXXX)
                if cp -a "$work/before/clamd.conf" "$restore" &&
                   mv -T "$restore" "$live" &&
                   cmp -s "$live" "$work/before/clamd.conf"; then
                    echo "Original clamd.conf restored."
                else
                    echo "STOP: restoration requires review"; rc=1
                fi
            else
                echo "STOP: clamd.conf changed unexpectedly; retain before-state"; rc=1
            fi
        fi
        echo "Scanner masks remain in place."
    fi
    exit "$rc"
}
trap rollback EXIT

echo "=== SAVE CONFIGURATION WITHOUT STARTING SCANNER ==="
temp=$(mktemp /etc/clamav/.darkstar-clamd.XXXXXXXX)
cp -a "$candidate" "$temp"
mv -T "$temp" "$live"
changed=1
temp=''
mkdir -m 0755 "$dropdir"
dir_created=1
install -o root -g root -m 0644 "$work/candidate/10-darkstar-socket.conf" "$drop"
drop_created=1
cmp -s "$candidate" "$live"
cmp -s "$work/candidate/10-darkstar-socket.conf" "$drop"
[[ "$(stat -c '%a:%u:%g' "$work/before/clamd.conf")" == "$(stat -c '%a:%u:%g' "$live")" ]]
cmp -s "$fresh" "$work/before/freshclam.conf"
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf

echo "=== PROTECTIVE MASKS AND CORE SERVICES ==="
for unit in "${units[@]}"; do
    [[ "$(readlink "/etc/systemd/system/$unit")" == /dev/null ]]
    [[ "$(systemctl is-enabled "$unit" 2>/dev/null || true)" == masked ]]
    if systemctl is-active --quiet "$unit"; then
        echo "STOP: unexpected active scanner unit"; exit 1
    fi
    printf '%s: masked and inactive\n' "$unit"
done
[[ -z "$(ss -H -lnt 'sport = :3310')" && ! -S /run/clamav/clamd.ctl ]]
if pgrep -x clamd || pgrep -x clamonacc; then
    echo "STOP: unexpected scanner process"; exit 1
fi
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
    printf '%-20s active\n' "$svc"
done
accepted=1
echo "Configuration preparation: PASS (no daemon reload or activation)"

echo "=== FRESHCLAM AND SIGNATURE DATABASE OBSERVATION ==="
printf 'FreshClam: %s\n' "$(systemctl is-active clamav-freshclam.service || true)"
for db in main daily bytecode; do
    found=0
    for ext in cvd cld; do
        file="/var/lib/clamav/$db.$ext"
        if [[ -f "$file" && ! -L "$file" ]]; then
            found=1
            stat -c '%n bytes=%s modified=%y' "$file"
            if info=$(timeout 30s sigtool --info "$file" 2>&1); then
                printf '%s\n' "$info" | grep -Ei '^(Build time|Version|Signatures|Verification|Functionality level)' || true
            else
                printf '%s: signature database inspection not confirmed\n' "$file"
            fi
        fi
    done
    if (( !found )); then echo "$db: not present yet"; fi
done
journalctl -u clamav-freshclam.service -n 20 --no-pager -o cat |
    grep -Ei 'updated|up.to.date|download|warning|error|retry|rate.limit' || true
echo "No scanner started; database acceptance and effective socket validation remain separate."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

[Clamconf inspection, Ubuntu Noble](https://manpages.ubuntu.com/manpages/noble/man1/clamconf.1.html) · [FreshClam signature management](https://docs.clamav.net/manual/Usage/SignatureManagement.html) · [Sigtool](https://manpages.ubuntu.com/manpages/noble/man1/sigtool.1.html) · [Wazuh 4.14 ClamAV collection](https://documentation.wazuh.com/4.14/user-manual/capabilities/malware-detection/clam-av-logs-collection.html).

**CV-02C actual outcome:** Owner CONFIGURE; protected before-state and exact candidate saved, clamconf inspection passed; LocalSocketMode 660, LogSyslog true, new dedicated systemd SocketMode=0660 drop-in. Three masks active as settings and scanner units inactive, no sockets/scanner process; seven core services active. FreshClam active, main.cvd (v63, 3,287,027 signatures), daily.cvd (v28216, 355,844 signatures; 2026-12-19 06:27 UTC build), bytecode.cvd (v339, 80 signatures); each sigtool verification OK and updater log confirmed matching downloaded versions. Main/bytecode older build dates are distinct databases, not evidence of failed daily updates. FreshClam log warned that ClamD notification RELOAD command is disabled; downloads succeeded and scanner remained masked. EVD-0030. Actual future reload, effective startup socket permissions, loaded scanner DB and local/manager detection remain unverified. No daemon reload or activation yet.

## CV-02D — restricted daemon/socket runtime readiness (initial attempt blocked before start)

Retain on-access mask, no scanning or automatic response. Keep administrative RELOAD protocol disabled rather than broaden socket privileges in response to FreshClam notification warning. Verify effective ClamD positive SelfCheck interval no more than 3600 seconds; periodic database checks handle update discovery when direct NotifyClamd is not used (upstream freshclam.conf(5), clamd.conf(5)). Leave FreshClam unchanged for now, observe future real signature/engine reload separately; no redundant manual FreshClam. Daily build age gate ≤48 hours at activation (initial engineering threshold, not compliance requirement), expected verified main/daily/bytecode CVDs and ≥6 GiB available host RAM (trial guard for scanner and concurrent workloads). If normal signature rotation changes expected file form, stop for new verification. Exact protected candidate/drop-in, updater and agent config still match, three masks and no process/listeners, core/updater health, restrictive group membership checked. Owner types START; unmask only daemon/socket, systemd reload via unmask; inspect effective Listen Unix path, group, mode and exact drop-in; no unexpected daemon drop-in and intended ExecStart. Do not enable startup; disable only newly installed daemon/socket if package enabled them. Start socket first and require actual 660 with root or clamav owner and clamav group; bounded daemon start and read-only protocol PING readiness; report actual VERSION reply if available without enabling version or reload admin commands. Verify clamd process runs as clamav, effective socket unchanged, no default or ClamD TCP listener, on-access masked/nonrunning, unchanged updater/agent config, eight existing core/updater services active. On failed validation stop and re-mask scanner units only, retain configuration/DB/prep, no purge, no restart of unrelated services. Runtime readiness not detection; local positive/negative and central alerts separately gated, persistent enablement and later reload verification still pending. Shell/Python syntax and mock PING/VERSION response handling checked outside production; actual Unix socket test not available in execution sandbox, real acceptance requires Linux workstation's response. No independent backup or formal assurance.

```bash
PREP='<verified root-only configuration preparation directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$PREP" <<'BASH'
set -euo pipefail
umask 077
export LC_ALL=C
prep=$1
stage=${prep%/*}
live=/etc/clamav/clamd.conf
drop=/etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf
socket=/run/clamav/clamd.ctl
units=(clamav-daemon.service clamav-daemon.socket)
[[ "$prep" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.*/config-preparation.* && -d "$prep" && ! -L "$prep" ]]
[[ "$(stat -c '%a:%u' "$prep")" == 700:0 ]]
cmp -s "$prep/candidate/clamd.conf" "$live"
cmp -s "$prep/candidate/10-darkstar-socket.conf" "$drop"
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf

for unit in clamav-clamonacc.service "${units[@]}"; do
    [[ "$(readlink "/etc/systemd/system/$unit")" == /dev/null ]]
    [[ "$(systemctl is-enabled "$unit" 2>/dev/null || true)" == masked ]]
    if systemctl is-active --quiet "$unit"; then
        echo "STOP: unexpected active scanner unit"; exit 1
    fi
done
[[ -z "$(ss -H -lnt 'sport = :3310')" && ! -S "$socket" ]]
if pgrep -x clamd || pgrep -x clamonacc; then
    echo "STOP: unexpected scanner process"; exit 1
fi
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog clamav-freshclam; do
    systemctl is-active --quiet "$svc"
done

echo "=== SIGNATURE DATABASE AND UPDATE POLICY ==="
checks=$(mktemp -d "$prep/activation-check.XXXXXXXX")
for db in main daily bytecode; do
    file="/var/lib/clamav/$db.cvd"
    [[ -f "$file" && ! -L "$file" ]] ||
        { echo "STOP: expected verified CVD changed or missing: $db"; exit 1; }
    timeout 30s sigtool --info "$file" > "$checks/$db.info" 2>&1
    grep -Fq 'Verification OK.' "$checks/$db.info" ||
        { echo "STOP: verification not confirmed: $db"; exit 1; }
    echo "$db: verified"
    grep -E '^(Build time|Version|Signatures)' "$checks/$db.info"
done
build=$(sed -n 's/^Build time: //p' "$checks/daily.info")
build_ts=$(date -d "$build" +%s)
age=$(( $(date +%s) - build_ts ))
(( age >= 0 && age <= 172800 )) ||
    { echo "STOP: daily database outside 48-hour trial freshness gate"; exit 1; }
printf 'Daily database age: %s seconds\n' "$age"

clamconf -c /etc/clamav > "$checks/clamconf.txt" 2>&1
grep -E '^(SelfCheck|EnableReloadCommand|EnableShutdownCommand|VirusEvent)([[:space:]]|$)' "$checks/clamconf.txt"
selfcheck=$(awk '$1=="SelfCheck" && match($0,/[0-9]+/) {print substr($0,RSTART,RLENGTH)}' "$checks/clamconf.txt")
[[ "$selfcheck" =~ ^[0-9]+$ ]] && (( selfcheck > 0 && selfcheck <= 3600 )) ||
    { echo "STOP: effective periodic database check not confirmed within one hour"; exit 1; }
grep -Eiq '^EnableReloadCommand[[:space:]]+(disabled|=[[:space:]]*"?(no|false)"?)[[:space:]]*$' "$checks/clamconf.txt" ||
    { echo "STOP: disabled administrative reload command not confirmed"; exit 1; }
if grep -Eq '^[[:space:]]*VirusEvent[[:space:]]' "$live"; then
    echo "STOP: unexpected automatic response directive"; exit 1
fi
[[ "$(id -gn clamav)" == clamav ]]
members=$(getent group clamav | cut -d: -f4)
[[ -z "$members" || "$members" == clamav ]] ||
    { echo "STOP: unexpected explicit ClamAV group membership"; exit 1; }
available=$(awk '/^MemAvailable:/ {print $2}' /proc/meminfo)
(( available >= 6291456 )) ||
    { echo "STOP: less than 6 GiB available RAM"; exit 1; }
printf 'Available RAM: %s KiB\n' "$available"

printf 'Type START to activate only the restricted scanner and socket for a runtime trial: '
read -r approval </dev/tty
[[ "$approval" == START ]] || { echo "Cancelled."; exit 0; }

accepted=0
rollback() {
    rc=$?
    trap - EXIT
    if (( !accepted )); then
        echo "=== STOP AND RE-MASK SCANNER ONLY ==="
        systemctl stop clamav-daemon.socket clamav-daemon.service || rc=1
        systemctl mask clamav-daemon.socket clamav-daemon.service || rc=1
        for u in "${units[@]}"; do
            if [[ "$(readlink "/etc/systemd/system/$u" 2>/dev/null || true)" != /dev/null ]] ||
               systemctl is-active --quiet "$u"; then
                echo "STOP: protective state requires review: $u"; rc=1
            fi
        done
        echo "Preserve scanner configuration, signatures and protected evidence."
    fi
    exit "$rc"
}
trap rollback EXIT

echo "=== UNMASK ONLY DAEMON AND SOCKET; VERIFY BEFORE START ==="
systemctl unmask "${units[@]}"
[[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
systemctl show clamav-daemon.socket -p Listen -p SocketMode -p SocketGroup -p DropInPaths --no-pager
systemctl show clamav-daemon.service -p FragmentPath -p ExecStart -p DropInPaths --no-pager
[[ "$(systemctl show clamav-daemon.socket -p Listen --value)" == "$socket (Stream)" ]]
mode=$(systemctl show clamav-daemon.socket -p SocketMode --value)
[[ "$mode" == 0660 || "$mode" == 660 ]]
[[ "$(systemctl show clamav-daemon.socket -p SocketGroup --value)" == clamav ]]
[[ "$(systemctl show clamav-daemon.socket -p DropInPaths --value)" == "$drop" ]]
[[ -z "$(systemctl show clamav-daemon.service -p DropInPaths --value)" ]]
if ! systemctl show clamav-daemon.service -p ExecStart --value | grep -Fq '/usr/sbin/clamd --foreground=true'; then
    echo "STOP: unexpected daemon command"; exit 1
fi
for u in "${units[@]}"; do
    state=$(systemctl is-enabled "$u" 2>/dev/null || true)
    if [[ "$state" == enabled || "$state" == enabled-runtime ]]; then
        systemctl disable "$u"
    fi
done

echo "=== START RESTRICTED SOCKET AND SCANNER ==="
systemctl start clamav-daemon.socket
[[ -S "$socket" && ! -L "$socket" ]]
socket_metadata=$(stat -c '%a:%U:%G' "$socket")
[[ "$socket_metadata" == 660:root:clamav || "$socket_metadata" == 660:clamav:clamav ]]
printf 'Socket permissions: %s\n' "$socket_metadata"
timeout 120s systemctl start clamav-daemon.service

python3 - "$socket" <<'PY'
import socket, sys, time
path = sys.argv[1]
deadline = time.monotonic() + 60
while time.monotonic() < deadline:
    try:
        with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as s:
            s.settimeout(2)
            s.connect(path)
            s.sendall(b"zPING\0")
            if s.recv(128).strip(b"\0\r\n") == b"PONG":
                print("ClamD protocol readiness: PONG")
                break
    except OSError:
        pass
    time.sleep(2)
else:
    raise SystemExit("STOP: no readiness response within bounded wait")
try:
    with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as s:
        s.settimeout(3)
        s.connect(path)
        s.sendall(b"zVERSION\0")
        response = s.recv(512).decode("utf-8", "replace").strip("\0\r\n")
        print("Daemon VERSION response:", response)
except OSError:
    print("Daemon VERSION response unavailable; loaded DB version requires separate evidence")
PY

echo "=== SCANNER AND CORE SERVICE ACCEPTANCE ==="
for u in "${units[@]}"; do
    systemctl is-active --quiet "$u"
    state=$(systemctl is-enabled "$u" 2>/dev/null || true)
[[ "$state" != enabled && "$state" != enabled-runtime ]]
printf '%s: active, startup=%s\n' "$u" "$state"
done
pid=$(systemctl show clamav-daemon.service -p MainPID --value)
[[ "$pid" =~ ^[1-9][0-9]*$ ]]
[[ "$(ps -o user= -p "$pid" | xargs)" == clamav ]]
ps -o user,rss,%cpu,comm -p "$pid"
[[ "$(stat -c '%a:%U:%G' "$socket")" == "$socket_metadata" ]]
[[ -z "$(ss -H -lnt 'sport = :3310')" ]]
if ss -H -lntp | grep -F '("clamd"'; then
    echo "STOP: ClamD has a TCP listener"; exit 1
fi
[[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
if systemctl is-active --quiet clamav-clamonacc.service || pgrep -x clamonacc; then
    echo "STOP: unexpected on-access activation"; exit 1
fi
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog clamav-freshclam; do
    systemctl is-active --quiet "$svc"
    printf '%-20s active\n' "$svc"
done
accepted=1
echo "Restricted scanner runtime readiness: PASS"
echo "No test file scanned, no on-access service or startup enablement requested."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

References: [ClamD protocol](https://docs.clamav.net/manual/Usage/ClamdProtocol.html), [Ubuntu Noble freshclam.conf(5)](https://manpages.ubuntu.com/manpages/noble/man5/freshclam.conf.5.html), [ClamD SelfCheck interval](https://github.com/Cisco-Talos/clamav/blob/main/docs/man/clamd.conf.5.in), [systemd socket permissions](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html). Actual running scanner readiness remains pending. The original exact drop-in guard intentionally stopped before starting the socket or daemon; follow CV-02D-1 below, not a blind rerun.

**CV-02D initial observation:** The three signed CVDs again verified, daily build age 67748 seconds (about 18 h 49 min), effective SelfCheck=3600, EnableShutdownCommand and EnableReloadCommand disabled, VirusEvent disabled, MemAvailable 26172996 KiB. Owner approved START. Unmask and effective socket inspection confirmed group clamav, mode 0660, single /run/clamav/clamd.ctl Stream, intended clamd command and vendor unit fragment. However DropInPaths included /run/systemd/generator/clamav-daemon.socket.d/listen.conf in addition to the intended override and /etc/systemd/system/clamav-daemon.service.d/extend.conf on the service. These were not in the original strict allowlist, which stopped before start. Rollback printed both persistent /dev/null masks re-created, no startup requested, config/DB retained. CV-02D blocked (not scanner failure or readiness); confirm post-rollback mask/health state in next diagnostic. EVD-0031. Do not bypass guard or remove generated vendor files. Systemd generators can add runtime drop-ins at configuration reload; prior Debian/Ubuntu packaging examples suggest candidate provenance but current actual files require inspection.

## CV-02D-1 — read-only vendor drop-in provenance and rollback health (passed, scoped)

Inspect the exact three observed paths, owner/mode/hash and bounded contents, including the package-generated listener if present even while masked. Compare installed generator (identified through package-owned path list) against the verified staged package payload, inspect relevant source lines, compare installed clamav-daemon maintainer script against staged control and show its service-extension creation logic. No generator execution, daemon-reload, file modifications, service action or unmask. If generated file is absent while masked, preserve observation; separate guarded inspection after unmask may be needed. Confirm all scanner masks inactive and no process/expected UNIX socket or TCP 3310, eight core/updater services healthy. Vendor provenance alone is insufficient: review exact directives and effective final listener/permissions/command, reject unexpected additional listeners or commands, then design a narrowly allowlisted retry. Do not publish unrelated host configuration/raw secrets. Shell syntax checked; live result pending.

```bash
STAGE='<verified root-only package staging directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$STAGE" <<'BASH'
set -euo pipefail
stage=$1
[[ "$stage" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.* && -d "$stage" && ! -L "$stage" ]]
[[ "$(stat -c '%a:%u' "$stage")" == 700:0 ]]

echo "=== CONFIRM PROTECTIVE STATE ==="
for unit in clamav-daemon.service clamav-daemon.socket clamav-clamonacc.service; do
    printf '%-30s state=%s mask=%s\n' "$unit" \
      "$(systemctl is-active "$unit" || true)" \
      "$(readlink "/etc/systemd/system/$unit" || true)"
done
printf 'TCP 3310 listeners: '
ss -H -lnt 'sport = :3310' | wc -l
if [[ -S /run/clamav/clamd.ctl ]]; then
    echo "UNEXPECTED: scanner socket exists"
else
    echo "Scanner UNIX socket absent"
fi
if ! pgrep -x clamd && ! pgrep -x clamonacc; then
    echo "No scanner processes"
fi

echo "=== EXACT OBSERVED UNIT DROP-INS ==="
for path in \
    /etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf \
    /run/systemd/generator/clamav-daemon.socket.d/listen.conf \
    /etc/systemd/system/clamav-daemon.service.d/extend.conf; do
    printf '\n--- %s ---\n' "$path"
    if [[ -f "$path" && ! -L "$path" ]]; then
        stat -c 'owner=%U:%G mode=%a size=%s' "$path"
        sha256sum "$path"
        sed -n '1,80p' "$path"
    else
        echo "Absent or unexpected file type; not modified"
    fi
done

echo "=== INSTALLED PACKAGE GENERATOR AND VENDOR UNITS ==="
dpkg-query -L clamav-daemon | grep -E 'systemd/(system-generators/|system/clamav-daemon\.)' || true
mapfile -t staged_generators < <(find "$stage/payload/clamav-daemon" -type f -name clamav-daemon-socket-generator)
mapfile -t installed_generators < <(dpkg-query -L clamav-daemon | grep -E '/system-generators/clamav-daemon-socket-generator$' || true)

if [[ "${#staged_generators[@]}" -eq 1 && "${#installed_generators[@]}" -eq 1 ]]; then
    generator=${installed_generators[0]}
    stat -c '%n owner=%U:%G mode=%a' "$generator"
    if cmp -s "$generator" "${staged_generators[0]}"; then
        echo "Installed generator matches verified package payload: PASS"
    else
        echo "Installed generator differs from verified package payload: REVIEW"
    fi
    grep -nE 'clamd\.conf|LocalSocket|TCPSocket|TCPAddr|ListenStream|SocketMode|SocketGroup|SocketUser|listen\.conf' "${staged_generators[0]}" || true
else
    echo "Exact generator provenance not established; review"
fi

echo "=== SERVICE EXTENSION PROVENANCE ==="
postinst="$stage/control/clamav-daemon/postinst"
if [[ -f "$postinst" ]]; then
    if cmp -s "$postinst" /var/lib/dpkg/info/clamav-daemon.postinst; then
        echo "Installed maintainer script matches verified package: PASS"
    else
        echo "Installed maintainer script match not established"
    fi
    grep -nE -C 3 'DEBSYSTEMDCLAMDCONF|extend\.conf|ExecStartPre=' "$postinst" || true
fi

echo "=== CORE SERVICES ==="
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog clamav-freshclam; do
    printf '%-20s %s\n' "$svc" "$(systemctl is-active "$svc" || true)"
done
echo "Read-only diagnostic complete; scanner remains masked."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
````

Reference: [Ubuntu Noble systemd.generator(7)](https://manpages.ubuntu.com/manpages/noble/man7/systemd.generator.7.html). No acceptance of unreviewed overrides or scanner startup claimed.

**CV-02D-1 observed outcome:** All three units inactive with /dev/null masks, no TCP 3310 listeners, expected UNIX socket absent, no scanner processes, eight core/updater services active. Three reviewed files root:root 0644: DARKSTAR socket override size 25 SHA256 1aa42cfe51425cd2c2b0cf74dbf4889ff372c6d4399a1e91018759b9799549f9 (SocketMode=0660); generated listen.conf size 253 SHA256 2394f7b372f099e8e9e6778610948ada73cb860c1dbb2b8973325ca326c856aa (clears previous listeners then single /var/run/clamav/clamd.ctl, SocketMode=660, SocketGroup=clamav); service extend.conf size 93 SHA256 73a7e14f4f968e2f6ed3de89c992fe255d217fc7f7bdb26b17e3109273ca04bd (ExecStartPre=-/bin/mkdir -p /run/clamav and ExecStartPre=/bin/chown clamav /run/clamav). Installed /usr/lib/systemd/system-generators/clamav-daemon-socket-generator matched verified staged payload; source derives listener/mode/group from clamd.conf. Installed maintainer script matched staged control and explicitly creates the two pre-start commands using configured User; no other directive in observed extension. Verified current exact contents/provenance, no edits or unmask. EVD-0032. Initial guard stopped as designed; narrowly allowlist these two exact files, do not remove vendor overrides or accept arbitrary future drop-ins.

## CV-02D-2 — retry with exact verified package-generated drop-ins (passed, scoped)

Same guarded runtime trial as CV-02D; replace only original overly narrow expected DropInPaths with exact reviewed socket pair and exact service extension, require SHA256 and root-owned 0644 regular files before and after unmask and again after any startup disable. Recompare installed generator, maintainer script and both vendor unit fragments to staged verified package files. Require exact effective fragment paths, one UNIX stream, mode 0660, group clamav, expected ExecStart, no additional drop-in; validate effective configuration immediately before start. Other unchanged prerequisites: saved config/agent/updater, masks, three verified CVDs, daily ≤48h trial freshness, positive SelfCheck ≤3600, disabled admin RELOAD, no VirusEvent, group, ≥6GiB MemAvailable and core/updater health. Explicit START, no startup enablement; bounded PING, actual socket mode/owner/group and process user, no TCP or on-access process. Any discrepancy stops and re-masks daemon/socket only, retains proven config/DB; on-access remains masked. No deletion, quarantine or scan yet. Shell syntax checked locally; real service/socket acceptance pending Linux workstation. Do not rerun original guard. No independent restore or formal assurance.

```bash
PREP='<verified root-only configuration preparation directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$PREP" <<'BASH'
set -euo pipefail
umask 077
export LC_ALL=C
prep=$1
stage=${prep%/*}
live=/etc/clamav/clamd.conf
drop=/etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf
generated=/run/systemd/generator/clamav-daemon.socket.d/listen.conf
extension=/etc/systemd/system/clamav-daemon.service.d/extend.conf
socket=/run/clamav/clamd.ctl
units=(clamav-daemon.service clamav-daemon.socket)
[[ "$prep" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.*/config-preparation.* && -d "$prep" && ! -L "$prep" ]]
[[ "$(stat -c '%a:%u' "$prep")" == 700:0 ]]
cmp -s "$prep/candidate/clamd.conf" "$live"
cmp -s "$prep/candidate/10-darkstar-socket.conf" "$drop"
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf

for unit in clamav-clamonacc.service "${units[@]}"; do
    [[ "$(readlink "/etc/systemd/system/$unit")" == /dev/null ]]
    [[ "$(systemctl is-enabled "$unit" 2>/dev/null || true)" == masked ]]
    if systemctl is-active --quiet "$unit"; then
        echo "STOP: unexpected active scanner unit"; exit 1
    fi
done
[[ -z "$(ss -H -lnt 'sport = :3310')" && ! -S "$socket" ]]
if pgrep -x clamd || pgrep -x clamonacc; then
    echo "STOP: unexpected scanner process"; exit 1
fi
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog clamav-freshclam; do
    systemctl is-active --quiet "$svc"
done

echo "=== REVIEWED PACKAGE AND DROP-IN INTEGRITY ==="
verify_dropins() {
    for path in "$drop" "$generated" "$extension"; do
        [[ -f "$path" && ! -L "$path" ]]
        [[ "$(stat -c '%a:%u:%g' "$path")" == 644:0:0 ]]
    done
    printf '%s  %s\n' \
        1aa42cfe51425cd2c2b0cf74dbf4889ff372c6d4399a1e91018759b9799549f9 "$drop" \
        2394f7b372f099e8e9e6778610948ada73cb860c1dbb2b8973325ca326c856aa "$generated" \
        73a7e14f4f968e2f6ed3de89c992fe255d217fc7f7bdb26b17e3109273ca04bd "$extension" |
        sha256sum -c -
}
verify_dropins
mapfile -t generators < <(find "$stage/payload/clamav-daemon" -type f -name clamav-daemon-socket-generator)
[[ "${#generators[@]}" -eq 1 ]]
cmp -s "${generators[0]}" /usr/lib/systemd/system-generators/clamav-daemon-socket-generator
cmp -s "$stage/control/clamav-daemon/postinst" /var/lib/dpkg/info/clamav-daemon.postinst
for unit in "${units[@]}"; do
    mapfile -t vendors < <(find "$stage/payload/clamav-daemon" -type f -name "$unit")
    [[ "${#vendors[@]}" -eq 1 ]]
    cmp -s "${vendors[0]}" "/usr/lib/systemd/system/$unit"
done
echo "Verified package generator, maintainer script and vendor units match."

echo "=== SIGNATURE DATABASE AND UPDATE POLICY ==="
checks=$(mktemp -d "$prep/activation-check.XXXXXXXX")
for db in main daily bytecode; do
    file="/var/lib/clamav/$db.cvd"
    [[ -f "$file" && ! -L "$file" ]] ||
        { echo "STOP: expected verified CVD changed or missing: $db"; exit 1; }
    timeout 30s sigtool --info "$file" > "$checks/$db.info" 2>&1
    grep -Fq 'Verification OK.' "$checks/$db.info" ||
        { echo "STOP: verification not confirmed: $db"; exit 1; }
    echo "$db: verified"
    grep -E '^(Build time|Version|Signatures)' "$checks/$db.info"
done
build=$(sed -n 's/^Build time: //p' "$checks/daily.info")
build_ts=$(date -d "$build" +%s)
age=$(( $(date +%s) - build_ts ))
(( age >= 0 && age <= 172800 )) ||
    { echo "STOP: daily database outside 48-hour trial freshness gate"; exit 1; }
printf 'Daily database age: %s seconds\n' "$age"

clamconf -c /etc/clamav > "$checks/clamconf.txt" 2>&1
grep -E '^(SelfCheck|EnableReloadCommand|EnableShutdownCommand|VirusEvent)([[:space:]]|$)' "$checks/clamconf.txt"
selfcheck=$(awk '$1=="SelfCheck" && match($0,/[0-9]+/) {print substr($0,RSTART,RLENGTH)}' "$checks/clamconf.txt")
[[ "$selfcheck" =~ ^[0-9]+$ ]] && (( selfcheck > 0 && selfcheck <= 3600 )) ||
    { echo "STOP: effective periodic database check not confirmed within one hour"; exit 1; }
grep -Eiq '^EnableReloadCommand[[:space:]]+(disabled|=[[:space:]]*"?(no|false)"?)[[:space:]]*$' "$checks/clamconf.txt" ||
    { echo "STOP: disabled administrative reload command not confirmed"; exit 1; }
if grep -Eq '^[[:space:]]*VirusEvent[[:space:]]' "$live"; then
    echo "STOP: unexpected automatic response directive"; exit 1
fi
[[ "$(id -gn clamav)" == clamav ]]
members=$(getent group clamav | cut -d: -f4)
[[ -z "$members" || "$members" == clamav ]] ||
    { echo "STOP: unexpected explicit ClamAV group membership"; exit 1; }
available=$(awk '/^MemAvailable:/ {print $2}' /proc/meminfo)
(( available >= 6291456 )) ||
    { echo "STOP: less than 6 GiB available RAM"; exit 1; }
printf 'Available RAM: %s KiB\n' "$available"

printf 'Type START to activate only the restricted scanner and socket using the reviewed drop-ins: '
read -r approval </dev/tty
[[ "$approval" == START ]] || { echo "Cancelled."; exit 0; }

accepted=0
rollback() {
    rc=$?
    trap - EXIT
    if (( !accepted )); then
        echo "=== STOP AND RE-MASK SCANNER ONLY ==="
        systemctl stop clamav-daemon.socket clamav-daemon.service || rc=1
        systemctl mask clamav-daemon.socket clamav-daemon.service || rc=1
        for u in "${units[@]}"; do
            if [[ "$(readlink "/etc/systemd/system/$u" 2>/dev/null || true)" != /dev/null ]] ||
               systemctl is-active --quiet "$u"; then
                echo "STOP: protective state requires review: $u"; rc=1
            fi
        done
        echo "Preserve scanner configuration, signatures and protected evidence."
    fi
    exit "$rc"
}
trap rollback EXIT

echo "=== UNMASK ONLY DAEMON AND SOCKET; VERIFY BEFORE START ==="
systemctl unmask "${units[@]}"
[[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
verify_effective() {
    verify_dropins
    systemctl show clamav-daemon.socket -p FragmentPath -p Listen -p SocketMode -p SocketGroup -p DropInPaths --no-pager
    systemctl show clamav-daemon.service -p FragmentPath -p ExecStart -p DropInPaths --no-pager
    [[ "$(systemctl show clamav-daemon.socket -p FragmentPath --value)" == /usr/lib/systemd/system/clamav-daemon.socket ]]
    [[ "$(systemctl show clamav-daemon.service -p FragmentPath --value)" == /usr/lib/systemd/system/clamav-daemon.service ]]
    [[ "$(systemctl show clamav-daemon.socket -p Listen --value)" == "$socket (Stream)" ]]
    mode=$(systemctl show clamav-daemon.socket -p SocketMode --value)
    [[ "$mode" == 0660 || "$mode" == 660 ]]
    [[ "$(systemctl show clamav-daemon.socket -p SocketGroup --value)" == clamav ]]
    paths=$(systemctl show clamav-daemon.socket -p DropInPaths --value)
    [[ "$paths" == "$drop $generated" || "$paths" == "$generated $drop" ]]
    [[ "$(systemctl show clamav-daemon.service -p DropInPaths --value)" == "$extension" ]]
    if ! systemctl show clamav-daemon.service -p ExecStart --value | grep -Fq '/usr/sbin/clamd --foreground=true'; then
        echo "STOP: unexpected daemon command"; exit 1
    fi
}
verify_effective
for u in "${units[@]}"; do
    state=$(systemctl is-enabled "$u" 2>/dev/null || true)
    if [[ "$state" == enabled || "$state" == enabled-runtime ]]; then
        systemctl disable "$u"
    fi
done

verify_effective
echo "=== START RESTRICTED SOCKET AND SCANNER ==="
systemctl start clamav-daemon.socket
[[ -S "$socket" && ! -L "$socket" ]]
socket_metadata=$(stat -c '%a:%U:%G' "$socket")
[[ "$socket_metadata" == 660:root:clamav || "$socket_metadata" == 660:clamav:clamav ]]
printf 'Socket permissions: %s\n' "$socket_metadata"
timeout 120s systemctl start clamav-daemon.service

python3 - "$socket" <<'PY'
import socket, sys, time
path = sys.argv[1]
deadline = time.monotonic() + 60
while time.monotonic() < deadline:
    try:
        with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as s:
            s.settimeout(2)
            s.connect(path)
            s.sendall(b"zPING\0")
            if s.recv(128).strip(b"\0\r\n") == b"PONG":
                print("ClamD protocol readiness: PONG")
                break
    except OSError:
        pass
    time.sleep(2)
else:
    raise SystemExit("STOP: no readiness response within bounded wait")
try:
    with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as s:
        s.settimeout(3)
        s.connect(path)
        s.sendall(b"zVERSION\0")
        response = s.recv(512).decode("utf-8", "replace").strip("\0\r\n")
        print("Daemon VERSION response:", response)
except OSError:
    print("Daemon VERSION response unavailable; loaded DB version requires separate evidence")
PY

echo "=== SCANNER AND CORE SERVICE ACCEPTANCE ==="
for u in "${units[@]}"; do
    systemctl is-active --quiet "$u"
    state=$(systemctl is-enabled "$u" 2>/dev/null || true)
[[ "$state" != enabled && "$state" != enabled-runtime ]]
printf '%s: active, startup=%s\n' "$u" "$state"
done
pid=$(systemctl show clamav-daemon.service -p MainPID --value)
[[ "$pid" =~ ^[1-9][0-9]*$ ]]
[[ "$(ps -o user= -p "$pid" | xargs)" == clamav ]]
ps -o user,rss,%cpu,comm -p "$pid"
[[ "$(stat -c '%a:%U:%G' "$socket")" == "$socket_metadata" ]]
[[ -z "$(ss -H -lnt 'sport = :3310')" ]]
if ss -H -lntp | grep -F '("clamd"'; then
    echo "STOP: ClamD has a TCP listener"; exit 1
fi
[[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
if systemctl is-active --quiet clamav-clamonacc.service || pgrep -x clamonacc; then
    echo "STOP: unexpected on-access activation"; exit 1
fi
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
for svc in ssh tailscaled docker ollama auditd wazuh-agent rsyslog clamav-freshclam; do
    systemctl is-active --quiet "$svc"
    printf '%-20s active\n' "$svc"
done
accepted=1
echo "Restricted scanner runtime readiness: PASS"
echo "No test file scanned, no on-access service or startup enablement requested."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

**CV-02D-2 observed outcome:** Owner START. All three reviewed drop-in hashes and generator/maintainer/vendor unit bytes passed before and after unmask/reload and effective properties matched single UNIX stream /run/clamav/clamd.ctl, group clamav, SocketMode 0660 and exact allowed drop-ins. Three CVD verifications passed, daily age 68529s, positive SelfCheck=3600, reload/shutdown/VirusEvent disabled, MemAvailable 26296716 KiB. Actual socket 660:clamav:clamav; live PING PONG; VERSION response COMMAND UNAVAILABLE (existing disabled command, not scanner failure; no direct loaded version claim). Daemon and socket active, startup disabled; daemon user clamav, RSS 994180 KiB, reported CPU 94.5% at startup snapshot, not steady-state average or sustained impact. No observed scanner TCP listener, on-access remains masked/nonrunning; eight existing core/updater services active and updater/Wazuh config unchanged. CV-02D-2 passed scoped runtime readiness, EVD-0033. No scan/detection, future loaded database refresh or startup persistence tested yet.

## CV-03 — local clean control and harmless EICAR positive (prepared)

Use industry-standard 68-byte EICAR test material only, not a genuine malicious sample; never execute fixture, never use network download or shared/synchronized user storage. Verify unchanged approved config, active restricted socket/daemon/updater/core services, on-access masked, no TCP listener. Owner TEST required. Create unique non-synchronized /var/tmp root-owned directory with access 0750 root:clamav; two files 0640 root:clamav named eicar-test.txt and clean-control.txt; standard test length and SHA256 checked, no additional test artifacts in repository. Scan only individual files through existing Unix daemon path (no broad scan; neither --remove, --move, --copy, response or quarantine). Clean rc 0 plus exact OK, EICAR rc 1 plus exact-path EICAR FOUND; rc 2/timeout/other mismatch not accepted. Confirm both hashes unchanged (no automatic file action). Capture only scoped matching log lines from current ClamAV log and syslog bounded 2MiB tails, journald tag clamd since test start bounded 200 lines; no unrelated record exports. Log absence not proof of non-generation (timing, filtering, rotation), central source/alert correlation separately. Protected scan evidence and exact event path/time retained privately; delete only two fixture files and empty unique test directory in EXIT trap (including failures), verify cleanup. Core service health after bounded scans, no startup enablement or agent/manager changes, future database reload and access/retention coverage remain separate. Shell syntax and exact fixture length/hash verified outside production without creating a fixture file there. No independent backup, formal audit or full lab completion.

```bash
PREP='<verified root-only configuration preparation directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$PREP" <<'BASH'
set -euo pipefail
umask 077
prep=$1
stage=${prep%/*}
[[ "$prep" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.*/config-preparation.* && -d "$prep" && ! -L "$prep" ]]
[[ "$(stat -c '%a:%u' "$prep")" == 700:0 ]]
cmp -s "$prep/candidate/clamd.conf" /etc/clamav/clamd.conf
cmp -s "$prep/candidate/10-darkstar-socket.conf" /etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf

echo "=== SCANNER AND PROTECTIVE STATE ==="
for svc in clamav-daemon.service clamav-daemon.socket clamav-freshclam ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
    printf '%-25s active\n' "$svc"
done
[[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
if systemctl is-active --quiet clamav-clamonacc.service || pgrep -x clamonacc; then
    echo "STOP: unexpected on-access activation"; exit 1
fi
[[ -S /run/clamav/clamd.ctl && ! -L /run/clamav/clamd.ctl ]]
metadata=$(stat -c '%a:%U:%G' /run/clamav/clamd.ctl)
[[ "$metadata" == 660:clamav:clamav || "$metadata" == 660:root:clamav ]]
[[ -z "$(ss -H -lnt 'sport = :3310')" ]]
if ss -H -lntp | grep -F '("clamd"'; then
    echo "STOP: unexpected scanner TCP listener"; exit 1
fi
printf 'Socket: %s; on-access: masked\n' "$metadata"

printf 'Type TEST to scan one harmless EICAR fixture and one clean file, then delete only those fixtures: '
read -r approval </dev/tty
[[ "$approval" == TEST ]] || { echo "Cancelled."; exit 0; }

evidence=$(mktemp -d "$prep/local-scan-evidence.XXXXXXXX")
dir=$(mktemp -d /var/tmp/darkstar-clamav-test.XXXXXXXX)
positive="$dir/eicar-test.txt"
negative="$dir/clean-control.txt"
printf 'Test directory: %s\nEvidence directory: %s\n' "$dir" "$evidence"

cleanup() {
    rc=$?
    trap - EXIT
    echo "=== EXACT FIXTURE CLEANUP ==="
    if [[ "$dir" == /var/tmp/darkstar-clamav-test.* && -d "$dir" && ! -L "$dir" &&
          "$(stat -c '%u' "$dir")" == 0 ]]; then
        if rm -f -- "$positive" "$negative" && rmdir -- "$dir" &&
           [[ ! -e "$dir" && ! -L "$dir" ]]; then
            echo "Test fixtures and directory removed."
        else
            echo "STOP: cleanup requires review"; rc=1
        fi
    else
        echo "STOP: unexpected fixture directory type; review cleanup"; rc=1
    fi
    exit "$rc"
}
trap cleanup EXIT

chgrp clamav "$dir"
chmod 0750 "$dir"
printf '%s\n' 'DARKSTAR authorized clean scan control.' > "$negative"
printf '%s' 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > "$positive"
chgrp clamav "$positive" "$negative"
chmod 0640 "$positive" "$negative"
[[ "$(wc -c < "$positive")" -eq 68 ]]
positive_hash=$(sha256sum "$positive" | awk '{print $1}')
negative_hash=$(sha256sum "$negative" | awk '{print $1}')
[[ "$positive_hash" == 275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f ]]
start=$(date '+%F %T')
date -u -Is
printf 'EICAR fixture: %s\nClean control: %s\n' "$positive" "$negative"

echo "=== NEGATIVE CONTROL (CLEAN FILE) ==="
if output=$(timeout 30s clamdscan --no-summary "$negative" 2>&1); then
    clean_rc=0
else
    clean_rc=$?
fi
printf '%s\n' "$output" | tee "$evidence/clean-result.txt"
printf 'Clean control exit code: %s\n' "$clean_rc"
[[ "$clean_rc" -eq 0 ]]
grep -Fxq "$negative: OK" <<< "$output"

echo "=== POSITIVE CONTROL (HARMLESS EICAR TEST FILE) ==="
if output=$(timeout 30s clamdscan --no-summary "$positive" 2>&1); then
    positive_rc=0
else
    positive_rc=$?
fi
printf '%s\n' "$output" | tee "$evidence/eicar-result.txt"
printf 'EICAR exit code: %s\n' "$positive_rc"
[[ "$positive_rc" -eq 1 ]]
printf '%s\n' "$output" | grep -F "$positive: " | grep -Ei 'EICAR.*FOUND'

echo "=== VERIFY NO AUTOMATIC FILE ACTION ==="
[[ "$(sha256sum "$positive" | awk '{print $1}')" == "$positive_hash" ]]
[[ "$(sha256sum "$negative" | awk '{print $1}')" == "$negative_hash" ]]
echo "Both fixture hashes unchanged."

echo "=== SCOPED LOCAL LOG ROUTES ==="
sleep 2
for logfile in /var/log/clamav/clamav.log /var/log/syslog; do
    printf '\n--- %s ---\n' "$logfile"
    if [[ -f "$logfile" && ! -L "$logfile" ]]; then
        matches=$(tail -c 2097152 "$logfile" | grep -F "$dir/" || true)
        if [[ -n "$matches" ]]; then
            printf '%s\n' "$matches" | grep -F "$positive" | grep -i 'FOUND' || true
            printf '%s\n' "$matches" | grep -F "$negative" | grep -i 'FOUND' || true
            printf '%s\n' "$matches" > "$evidence/$(basename "$logfile").matches"
        else
            echo "No matching fixture record in bounded log tail"
        fi
    else
        echo "Log unavailable"
    fi
done

echo "=== CLAMD JOURNAL (TEST PATH ONLY) ==="
matches=$(journalctl -t clamd --since "$start" -n 200 --no-pager -o short-iso-precise | grep -F "$dir/" || true)
if [[ -n "$matches" ]]; then
    printf '%s\n' "$matches" | tee "$evidence/journal.matches"
else
    echo "No matching fixture record in bounded clamd journal"
fi

echo "=== LOCAL TEST RESULT ==="
printf 'Clean expected 0, observed %s; EICAR expected 1, observed %s\n' "$clean_rc" "$positive_rc"
for svc in clamav-daemon.service clamav-daemon.socket clamav-freshclam ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
    printf '%-25s active\n' "$svc"
done
echo "Local detection controls: PASS; local log routes and central alert receipt require output review."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

References: [EICAR official harmless anti-malware test file](https://www.eicar.org/download-anti-malware-testfile/), [Ubuntu Noble clamdscan(1) scan exit codes](https://manpages.ubuntu.com/manpages/noble/man1/clamdscan.1.html), [Wazuh 4.14 built-in ClamAV alert example rule 52502](https://documentation.wazuh.com/4.14/user-manual/capabilities/malware-detection/clam-av-logs-collection.html). Expected rule is a reference, not a claim of actual deployed alert. Local and manager detection outcomes pending.

## CV-03 observation and CV-03A — confinement-aware controlled scan retry

CV-03 first local test failed at the clean control (access denied, exit 2); both temporary fixtures and directory removed; positive scan not attempted. Runtime daemon/socket, updater and all core services were active at precheck, on-access masked and restricted actual socket unchanged. Root cause not yet established. CV-03A inspects effective service visibility and scoped AppArmor denials then selects a shared temporary test parent without changing security policy; clean first, EICAR only after clean passes. Central detection and startup remain pending.

Default path scanning requires the daemon to see and read the path; PrivateTmp can isolate both /tmp and /var/tmp; AppArmor may independently deny access. Do not disable or loosen either control. Inspect the actual loaded service properties and process profile, bounded old-fixture denials (absence not conclusive), host/daemon directory identities. Use shared /tmp if available, else a unique top-level /home sibling directory only if its parent is shared; never put test data in an actual user profile, signature database, or socket directory. Stop if no suitable shared parent. No scan via untrusted paths or changes to the mount namespace. Validate the clean file's DAC readability and inode visibility before path-mode scan. Keep only scoped output in protected evidence, exact fixture cleanup, no auto-remediation. Replace the three placeholders below from the private evidence before execution. Positive scan only after negative passes; no configuration, package, startup or service changes. A successful retry proves local scanning of this chosen fixture, not arbitrary directory coverage. Correlate central alerts independently.

```bash
PREP='/root/WORKSTATION_HOSTNAME-clamav-preinstall.<stage>/config-preparation.<id>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$PREP" <<'BASH'
set -euo pipefail
umask 077
prep=$1
stage=${prep%/*}
old='/var/tmp/darkstar-clamav-test.<previous-id>/'
[[ "$prep" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.*/config-preparation.* && -d "$prep" && ! -L "$prep" ]]
[[ "$(stat -c '%a:%u' "$prep")" == 700:0 ]]
cmp -s "$prep/candidate/clamd.conf" /etc/clamav/clamd.conf
cmp -s "$prep/candidate/10-darkstar-socket.conf" /etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
for svc in clamav-daemon.service clamav-daemon.socket clamav-freshclam; do
    systemctl is-active --quiet "$svc"
done
[[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
if pgrep -x clamonacc; then exit 1; fi
[[ -S /run/clamav/clamd.ctl && ! -L /run/clamav/clamd.ctl ]]
[[ "$(stat -c '%a:%G' /run/clamav/clamd.ctl)" == 660:clamav ]]
[[ -z "$(ss -H -lnt 'sport = :3310')" ]]
pid=$(systemctl show clamav-daemon.service -p MainPID --value)
[[ "$pid" =~ ^[1-9][0-9]*$ && "$(cat "/proc/$pid/comm")" == clamd ]]

echo "=== CONFINEMENT AND PREVIOUS DENIAL ==="
systemctl show clamav-daemon.service -p PrivateTmp -p ProtectHome -p ProtectSystem -p InaccessiblePaths
printf 'ClamD profile: '
cat "/proc/$pid/attr/current"
tail -c 2097152 /var/log/audit/audit.log | grep -F "$old" | grep -F 'apparmor="DENIED"' || true
journalctl -k --since '<previous-test-start-UTC-minus-one-minute>' -n 500 --no-pager | grep -F "$old" | grep -F 'apparmor="DENIED"' || true

echo "=== SELECT SHARED FIXTURE LOCATION ==="
shared() {
    local host daemon
    [[ -d "$1" && ! -L "$1" && "$(stat -c '%u' "$1")" == 0 ]] || return 1
    host=$(stat -Lc '%d:%i' "$1") || return 1
    daemon=$(stat -Lc '%d:%i' "/proc/$pid/root$1") || return 1
    [[ "$host" == "$daemon" ]]
}
for path in /var/tmp /tmp /home; do
    if shared "$path"; then
        printf '%s: same directory in host and daemon views\n' "$path"
    else
        printf '%s: not confirmed shared\n' "$path"
    fi
done
if shared /tmp; then
    parent=/tmp
elif shared /home; then
    parent=/home
else
    echo "STOP: no suitable shared test parent; review confinement"; exit 1
fi
printf 'Type RETEST to create two temporary test-only files under %s: ' "$parent"
read -r approval </dev/tty
[[ "$approval" == RETEST ]] || exit 0

evidence=$(mktemp -d "$prep/local-scan-evidence.XXXXXXXX")
dir=$(mktemp -d "$parent/darkstar-clamav-test.XXXXXXXX")
negative="$dir/clean-control.txt"
positive="$dir/eicar-test.txt"
cleanup() {
    local rc=$?
    trap - EXIT
    if [[ "$dir" == "$parent"/darkstar-clamav-test.* &&
          -d "$dir" && ! -L "$dir" && "$(stat -c '%u' "$dir")" == 0 ]] &&
       rm -f -- "$negative" "$positive" && rmdir -- "$dir"; then
        echo "Test fixtures and directory removed."
    else
        echo "STOP: fixture cleanup requires review"; rc=1
    fi
    exit "$rc"
}
trap cleanup EXIT
chgrp clamav "$dir"
chmod 0750 "$dir"
start=$(date -u -Is)
start_local=$(date '+%F %T')
printf 'Evidence directory: %s\nTest start UTC: %s\n' "$evidence" "$start"
printf 'Clean control: %s\nEICAR fixture (only created after clean pass): %s\n' "$negative" "$positive"
printf '%s\n' 'DARKSTAR authorized clean scan control.' > "$negative"
chgrp clamav "$negative"
chmod 0640 "$negative"
runuser -u clamav -- test -r "$negative"
[[ "$(stat -Lc '%d:%i' "$negative")" == "$(stat -Lc '%d:%i' "/proc/$pid/root$negative")" ]]
negative_hash=$(sha256sum "$negative" | awk '{print $1}')

echo "=== CLEAN CONTROL ==="
rc=0
timeout 30s clamdscan --no-summary "$negative" > "$evidence/clean-result.txt" 2>&1 || rc=$?
cat "$evidence/clean-result.txt"
printf 'Clean exit code: %s\n' "$rc"
if [[ "$rc" != 0 ]] || ! grep -Fxq "$negative: OK" "$evidence/clean-result.txt"; then
    echo "STOP: clean control failed; EICAR not created."
    tail -c 2097152 /var/log/audit/audit.log | grep -F "$dir/" | grep -F 'apparmor="DENIED"' || true
    exit 1
fi

echo "=== HARMLESS EICAR POSITIVE CONTROL ==="
printf '%s' 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > "$positive"
chgrp clamav "$positive"
chmod 0640 "$positive"
positive_hash=$(sha256sum "$positive" | awk '{print $1}')
[[ "$(wc -c < "$positive")" -eq 68 && "$positive_hash" == 275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f ]]
rc=0
timeout 30s clamdscan --no-summary "$positive" > "$evidence/eicar-result.txt" 2>&1 || rc=$?
cat "$evidence/eicar-result.txt"
printf 'EICAR exit code: %s\n' "$rc"
[[ "$rc" == 1 ]]
grep -F "$positive: " "$evidence/eicar-result.txt" | grep -Ei 'EICAR.*FOUND'
[[ "$(sha256sum "$positive" | awk '{print $1}')" == "$positive_hash" ]]
[[ "$(sha256sum "$negative" | awk '{print $1}')" == "$negative_hash" ]]
echo "Both fixture hashes unchanged."

echo "=== SCOPED LOG ROUTES ==="
sleep 2
for log in /var/log/clamav/clamav.log /var/log/syslog; do
    printf '%s:\n' "$log"
    if [[ -f "$log" && ! -L "$log" ]]; then
        tail -c 2097152 "$log" | grep -F "$dir/" | tee "$evidence/$(basename "$log").matches" || true
    fi
done
journalctl -t clamd --since "$start_local" -n 200 --no-pager -o short-iso-precise |
    grep -F "$dir/" | tee "$evidence/journal.matches" || true

echo "=== CORE HEALTH ==="
for svc in clamav-daemon.service clamav-daemon.socket clamav-freshclam ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
    printf '%-25s active\n' "$svc"
done
echo "Local controls PASS; manager receipt requires separate correlation."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

References: [ClamAV scanning](https://docs.clamav.net/manual/Usage/Scanning.html), [systemd PrivateTmp](https://www.freedesktop.org/software/systemd/man/255/systemd.exec.html), [Ubuntu AppArmor](https://ubuntu.com/server/docs/how-to/security/apparmor/). Shell syntax checked outside production; actual retry pending.

## CV-03A — local detection result and CV-04 manager correlation (prepared)

CV-03A local controls passed: the prior denial was confirmed as AppArmor read denial under the enforcing clamd profile (not systemd private temporary isolation); all three inspected parents shared. Retry used /tmp without changing confinement. Clean rc0/OK, harmless EICAR rc1/Eicar-Test-Signature FOUND, both file hashes unchanged, exact cleanup passed, all ten core/scanner/updater services active. Dedicated ClamAV log and syslog contained matching detection; scoped journal query also returned matching records. Multiple output records are one fixture, not multiple detections. Central rule receipt, startup, future loaded DB update and sustained resource impact remain open.

CV-04 is read-only on legacy server. Verify Linux workstation agent 005 status/synchronization and correlate the exact private fixture path, signature and test start (replace placeholders) against bounded current manager alerts.json. Confirm native rule 52502 with alert level >=3 and ClamAV decoder/program identity; report actual timestamp/location and duplicate record count rather than claim unique threats. No clean FOUND match expected. If no qualifying alert, inspect only the same bounded archive if available; an archive match is receipt, not a rule alert, and no match is not exhaustive. No manager or agent config, restarts, direct syslog addition or archive enablement; review actual route and rules before new collection. Wazuh 4.14 documents the native ClamAV syslog decoder and sample rule 52502 level 8; journald acceptance must be demonstrated from actual records, not assumed. [Version-specific documentation](https://documentation.wazuh.com/4.14/user-manual/capabilities/malware-detection/clam-av-logs-collection.html).

```bash
POSITIVE='/tmp/darkstar-clamav-test.<fixture-id>/eicar-test.txt'
NEGATIVE='/tmp/darkstar-clamav-test.<fixture-id>/clean-control.txt'
START_UTC='<test-start-UTC>'

if [ "$(hostname -s)" = "LEGACY_SERVER_HOSTNAME" ]; then
    echo "=== Linux workstation AGENT STATUS ==="
    sudo /var/ossec/bin/agent_control -i 005 |
        grep -Ei '^[[:space:]]*(Agent ID|Agent Name|Status|Client version|Last keep alive):'
    sudo /var/ossec/bin/agent_groups -S -i 005

    echo "=== SCOPED CLAMAV EVENT CORRELATION ==="
    sudo python3 - "$POSITIVE" "$NEGATIVE" "$START_UTC" <<'PY'
from pathlib import Path
from datetime import datetime, timedelta, timezone
import json, re, sys

positive, negative, start = sys.argv[1:4]
earliest = datetime.fromisoformat(start) - timedelta(minutes=1)
latest = datetime.now(timezone.utc) + timedelta(minutes=1)
limit = 32 * 1024 * 1024

def obj(value):
    return value if isinstance(value, dict) else {}

def path_record(raw, path):
    return re.search(r"(?<!\S)" + re.escape(path) + r":\s*([^\r\n]+)", raw)

def within_window(value):
    try:
        return earliest <= datetime.fromisoformat(value) <= latest
    except (TypeError, ValueError):
        return False

def scan(filename, alerts):
    path = Path(filename)
    if not path.is_file():
        print(f"{path.name}: unavailable")
        return 0, 0
    confirmed = partial = negative_found = malformed = 0
    with path.open("rb") as stream:
        size = stream.seek(0, 2)
        stream.seek(max(0, size-limit))
        if size > limit:
            stream.readline()
        for line in stream:
            if positive.encode() not in line and negative.encode() not in line:
                continue
            try:
                entry = json.loads(line)
            except (ValueError, UnicodeError):
                malformed += 1
                continue
            if not isinstance(entry, dict):
                malformed += 1
                continue
            if str(obj(entry.get("agent")).get("id")) != "005":
                continue
            raw = str(entry.get("full_log", ""))
            data = obj(entry.get("data"))
            pos = path_record(raw, positive)
            neg = path_record(raw, negative)
            ts = entry.get("timestamp", "")
            time_ok = within_window(ts)
            if neg and re.search(r"\bFOUND\b", neg.group(1), re.I) and time_ok:
                negative_found += 1
            if not pos and data.get("url") != positive:
                continue
            signature_ok = bool(pos and re.search(
                r"\bEicar-Test-Signature\b.*\bFOUND\b", pos.group(1), re.I))
            rule = obj(entry.get("rule"))
            rid = str(rule.get("id", ""))
            level = rule.get("level")
            decoder = obj(entry.get("decoder")).get("name")
            program = obj(entry.get("predecoder")).get("program_name")
            clamd_source = decoder == "clamd" or program == "clamd"
            native_rule = rid == "52502" and isinstance(level, int) and level >= 3
            ok = bool(signature_ok and time_ok and
                      (native_rule and clamd_source if alerts else True))
            confirmed += int(ok)
            partial += int(not ok)
            print(f"{path.name}: confirmed={ok} time_ok={time_ok} "
                  f"exact_detection={signature_ok} decoded_path={data.get('url') == positive} "
                  f"rule={rid or 'none'} level={level} decoder={decoder} "
                  f"program={program} location={entry.get('location')} timestamp={ts}")
    print(f"{path.name}: confirmed_records={confirmed} partial={partial} "
          f"clean_FOUND_records={negative_found} malformed_fixture_lines={malformed} "
          f"bounded_tail={size > limit}")
    return confirmed, negative_found

hits, negative_hits = scan("/var/ossec/logs/alerts/alerts.json", True)
if hits and not negative_hits:
    print("RESULT: native ClamAV alert receipt confirmed for Linux workstation.")
    print("Multiple matching records, if present, represent one fixture test.")
else:
    archived, archive_negative = scan("/var/ossec/logs/archives/archives.json", False)
    print("Archive receipt is not an alert; no configuration changed.")
    print("RESULT: central alert acceptance not confirmed; review scoped results.")
PY
else
    echo "STOP: this block belongs on legacy server (LEGACY_SERVER_HOSTNAME)."
fi
```

Shell/Python syntax and synthetic positive/duplicate/wrong-agent/incorrect-rule/clean correlation checks passed outside production. Central acceptance pending.

## CV-04 observed and CV-05 — restricted scanner startup configuration (prepared)

CV-04 passed scoped: Linux workstation agent 005 active/synchronized, two records for the one EICAR fixture matched exact raw path/signature/time and native ClamAV rule 52502 level 8, decoder/program clamd, location journald. Zero clean FOUND records, no partial/malformed fixture lines, bounded tail not reached. Decoded path was not an exact match in either record; raw log correlation confirmed, structured path extraction not validated. Existing journal source delivers native alerts; no redundant syslog/dedicated file source, custom decoder or response needed for this result. Dashboard/indexer receipt and generalized scanning coverage not checked.

CV-05: Both runtime scanner units active but disabled; verify approved configuration bytes, three exact drop-in hashes/effective properties, verified package generator/vendor units, install directives (Also limited to the same two units), restricted Unix socket/no TCP, masked on-access, clamd user and enforcing AppArmor. FreshClam must already be active/enabled; stop rather than assume if not. Snapshot core and scanner invocation IDs/PIDs/active timestamps. Owner ENABLE permits only daemon/socket startup links (no --now). systemctl enable implicitly reloads manager configuration/generators but does not start the units; verify effective settings and links, updater and mask unchanged, same service invocations, bounded PING, resource snapshot. Failure reverses startup enablement only without stop/restart. No actual reboot or startup outcome claim, no changes to updater/agent/firewall/AppArmor/on-access, no scan or automated action. Future first boot and loaded signature update remain separate. [systemctl(1), version 255](https://www.freedesktop.org/software/systemd/man/255/systemctl.html#enable%20UNIT%E2%80%A6).

```bash
PREP='<verified root-only configuration preparation directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$PREP" <<'BASH'
set -euo pipefail
export LC_ALL=C
umask 077
prep=$1
stage=${prep%/*}
units=(clamav-daemon.service clamav-daemon.socket)
core=(ssh tailscaled docker ollama auditd wazuh-agent rsyslog clamav-freshclam.service)
drop=/etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf
generated=/run/systemd/generator/clamav-daemon.socket.d/listen.conf
extension=/etc/systemd/system/clamav-daemon.service.d/extend.conf

[[ "$prep" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.*/config-preparation.* && -d "$prep" && ! -L "$prep" ]]
[[ "$(stat -c '%a:%u' "$prep")" == 700:0 ]]

verify_config() {
    cmp -s "$prep/candidate/clamd.conf" /etc/clamav/clamd.conf
    cmp -s "$prep/candidate/10-darkstar-socket.conf" "$drop"
    cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
    cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
    for path in "$drop" "$generated" "$extension"; do
        [[ -f "$path" && ! -L "$path" && "$(stat -c '%a:%u:%g' "$path")" == 644:0:0 ]]
    done
    printf '%s  %s\n' \
        1aa42cfe51425cd2c2b0cf74dbf4889ff372c6d4399a1e91018759b9799549f9 "$drop" \
        2394f7b372f099e8e9e6778610948ada73cb860c1dbb2b8973325ca326c856aa "$generated" \
        73a7e14f4f968e2f6ed3de89c992fe255d217fc7f7bdb26b17e3109273ca04bd "$extension" |
        sha256sum -c -
    [[ "$(systemctl show clamav-daemon.socket -p Listen --value)" == '/run/clamav/clamd.ctl (Stream)' ]]
    [[ "$(systemctl show clamav-daemon.socket -p SocketMode --value)" == 0660 ]]
    [[ "$(systemctl show clamav-daemon.socket -p SocketGroup --value)" == clamav ]]
    [[ "$(systemctl show clamav-daemon.socket -p DropInPaths --value)" == "$drop $generated" ]]
    [[ "$(systemctl show clamav-daemon.service -p DropInPaths --value)" == "$extension" ]]
    for u in "${units[@]}"; do
        [[ "$(systemctl show "$u" -p FragmentPath --value)" == "/usr/lib/systemd/system/$u" ]]
    done
    [[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
    [[ "$(systemctl is-enabled clamav-clamonacc.service 2>/dev/null || true)" == masked ]]
    if systemctl is-active --quiet clamav-clamonacc.service || pgrep -x clamonacc; then
        echo "STOP: unexpected on-access activation"; return 1
    fi
    [[ -S /run/clamav/clamd.ctl && ! -L /run/clamav/clamd.ctl ]]
    [[ "$(stat -c '%a:%U:%G' /run/clamav/clamd.ctl)" == 660:clamav:clamav ]]
    [[ -z "$(ss -H -lnt 'sport = :3310')" ]]
    if ss -H -lntp | grep -F '"clamd"'; then
        echo "STOP: ClamD TCP listener detected"; return 1
    fi
}

echo "=== CURRENT CONFIGURATION AND STARTUP STATE ==="
verify_config
mapfile -t generators < <(find "$stage/payload/clamav-daemon" -type f -name clamav-daemon-socket-generator)
[[ "${#generators[@]}" -eq 1 ]]
cmp -s "${generators[0]}" /usr/lib/systemd/system-generators/clamav-daemon-socket-generator

for u in "${units[@]}"; do
    mapfile -t vendors < <(find "$stage/payload/clamav-daemon" -type f -name "$u")
    [[ "${#vendors[@]}" -eq 1 ]]
    cmp -s "${vendors[0]}" "/usr/lib/systemd/system/$u"
    state=$(systemctl is-enabled "$u" 2>/dev/null || true)
    printf '%s startup=%s\n' "$u" "$state"
    [[ "$state" == disabled ]]
    echo "--- $u install section ---"
    sed -n '/^\[Install\]/,/^\[/p' "/usr/lib/systemd/system/$u"
    while IFS= read -r related; do
        [[ "$related" == clamav-daemon.service || "$related" == clamav-daemon.socket ]] || {
            echo "STOP: unexpected Also= unit: $related"; exit 1;
        }
    done < <(awk '/^\[Install\]$/ {i=1;next} /^\[/ {i=0} i && /^[[:space:]]*Also[[:space:]]*=/ {sub(/^[^=]*=/, ""); for(n=1;n<=NF;n++) print $n}' "/usr/lib/systemd/system/$u")
done

updater=$(systemctl is-enabled clamav-freshclam.service 2>/dev/null || true)
printf 'clamav-freshclam.service startup=%s\n' "$updater"
[[ "$updater" == enabled ]] || { echo "STOP: updater startup state requires review"; exit 1; }

snapshot() {
    for svc in "${units[@]}" "${core[@]}"; do
        systemctl is-active --quiet "$svc" || return 1
        printf '%s\n' "$svc"
        systemctl show "$svc" -p MainPID -p InvocationID -p ActiveEnterTimestampMonotonic || return 1
    done
}
before=$(snapshot)
pid=$(systemctl show clamav-daemon.service -p MainPID --value)
[[ "$pid" =~ ^[1-9][0-9]*$ ]]
[[ "$(ps -p "$pid" -o user= | xargs)" == clamav ]]
[[ "$(cat "/proc/$pid/attr/current")" == '/usr/sbin/clamd (enforce)' ]]
printf 'ClamD PID=%s; profile enforcing\n' "$pid"

printf 'Type ENABLE to enable only the scanner service and socket at boot (no --now): '
read -r approval </dev/tty
[[ "$approval" == ENABLE ]] || { echo "Cancelled."; exit 0; }

accepted=0
rollback() {
    rc=$?
    trap - EXIT
    if (( !accepted )); then
        echo "=== REVERT SCANNER STARTUP ENABLEMENT ONLY ==="
        systemctl disable "${units[@]}" || rc=1
        for u in "${units[@]}"; do
            [[ "$(systemctl is-enabled "$u" 2>/dev/null || true)" == disabled ]] || rc=1
        done
        echo "No service stop or restart requested; review any failed checks."
    fi
    exit "$rc"
}
trap rollback EXIT

echo "=== ENABLE SCANNER STARTUP ==="
systemctl enable "${units[@]}"

echo "=== POST-ENABLE CHECKS ==="
verify_config
for u in "${units[@]}" clamav-freshclam.service; do
    [[ "$(systemctl is-enabled "$u")" == enabled ]]
    printf '%s: active=%s startup=enabled\n' "$u" "$(systemctl is-active "$u")"
done

after=$(snapshot)
[[ "$before" == "$after" ]] || { echo "STOP: service invocation state changed"; exit 1; }
echo "Service invocation IDs, PIDs and active timestamps unchanged."

python3 - <<'PY'
import socket
with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as s:
    s.settimeout(5)
    s.connect("/run/clamav/clamd.ctl")
    s.sendall(b"zPING\0")
    reply = s.recv(64).rstrip(b"\0\n")
    assert reply == b"PONG", repr(reply)
    print("ClamD readiness: PONG")
PY

ps -p "$pid" -o user,pid,rss,pcpu,etime,comm
free -h
accepted=1
echo "Startup configuration PASS; actual boot still requires separate validation."
echo "No services restarted, no on-access activation, no reboot."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

Shell and socket probe syntax checked outside production; actual startup configuration pending.

## CV-05 initial attempt observed; CV-05A — scanner and updater startup configuration retry (prepared)

CV-05 initial startup attempt safely blocked before approval and any enablement: three reviewed drop-in hashes were OK, ClamD service/socket both disabled; vendor service WantedBy=multi-user.target and Also=clamav-daemon.socket, socket WantedBy=sockets.target. FreshClam startup was also disabled, contrary to the earlier assumption. This is a boot-persistence gap for both scanner and updater, not an observed failure of their previously validated runtime. CV-05A requires explicit owner approval for all three units, updater vendor fragment independently checked against the previously verified staged FreshClam package, no unreviewed updater drop-ins, no unrelated Also activation, all three currently active/disabled, exact config/socket/AppArmor guards. No restart, on-access activation, or reboot; actual boot and future database reload remain pending.

Supersedes the CV-05 startup command. Enable only the verified ClamD daemon, socket and FreshClam service without --now; if guard validation fails, stop before approval. If post-approval validation fails, disable only the three previously disabled units without --now and retain runtime services. Verify all service invocation IDs/PIDs/timestamps, restrictive socket, on-access mask and PING. No new package, direct reload command, or automatic response. FreshClam must remain active after boot to keep databases current; actual boot and periodic loaded signature refresh separately validated. [systemctl(1) v255](https://www.freedesktop.org/software/systemd/man/255/systemctl.html) and [official ClamAV signature management](https://docs.clamav.net/manual/Usage/SignatureManagement.html).

```bash
PREP='<verified root-only configuration preparation directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$PREP" <<'BASH'
set -Eeuo pipefail
trap 'echo "STOP: check failed at line $LINENO" >&2' ERR
export LC_ALL=C
umask 077
prep=$1
stage=${prep%/*}
units=(clamav-daemon.service clamav-daemon.socket clamav-freshclam.service)
core=(ssh tailscaled docker ollama auditd wazuh-agent rsyslog)
drop=/etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf
generated=/run/systemd/generator/clamav-daemon.socket.d/listen.conf
extension=/etc/systemd/system/clamav-daemon.service.d/extend.conf

[[ "$prep" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.*/config-preparation.* && -d "$prep" && ! -L "$prep" ]]
[[ "$(stat -c '%a:%u' "$prep")" == 700:0 ]]

verify_config() {
    cmp -s "$prep/candidate/clamd.conf" /etc/clamav/clamd.conf
    cmp -s "$prep/candidate/10-darkstar-socket.conf" "$drop"
    cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
    cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
    for path in "$drop" "$generated" "$extension"; do
        [[ -f "$path" && ! -L "$path" && "$(stat -c '%a:%u:%g' "$path")" == 644:0:0 ]]
    done
    printf '%s  %s\n' \
        1aa42cfe51425cd2c2b0cf74dbf4889ff372c6d4399a1e91018759b9799549f9 "$drop" \
        2394f7b372f099e8e9e6778610948ada73cb860c1dbb2b8973325ca326c856aa "$generated" \
        73a7e14f4f968e2f6ed3de89c992fe255d217fc7f7bdb26b17e3109273ca04bd "$extension" |
        sha256sum -c -
    [[ "$(systemctl show clamav-daemon.socket -p Listen --value)" == '/run/clamav/clamd.ctl (Stream)' ]]
    [[ "$(systemctl show clamav-daemon.socket -p SocketMode --value)" == 0660 ]]
    [[ "$(systemctl show clamav-daemon.socket -p SocketGroup --value)" == clamav ]]
    [[ "$(systemctl show clamav-daemon.socket -p DropInPaths --value)" == "$drop $generated" ]]
    [[ "$(systemctl show clamav-daemon.service -p DropInPaths --value)" == "$extension" ]]
    fresh_dropins=$(systemctl show clamav-freshclam.service -p DropInPaths --value)
    if [[ -n "$fresh_dropins" ]]; then
        echo "STOP: review unexpected FreshClam drop-ins: $fresh_dropins"; return 1
    fi
    for u in "${units[@]}"; do
        [[ "$(systemctl show "$u" -p FragmentPath --value)" == "/usr/lib/systemd/system/$u" ]]
    done
    [[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
    [[ "$(systemctl is-enabled clamav-clamonacc.service 2>/dev/null || true)" == masked ]]
    if systemctl is-active --quiet clamav-clamonacc.service || pgrep -x clamonacc; then
        echo "STOP: unexpected on-access activation"; return 1
    fi
    [[ -S /run/clamav/clamd.ctl && ! -L /run/clamav/clamd.ctl ]]
    [[ "$(stat -c '%a:%U:%G' /run/clamav/clamd.ctl)" == 660:clamav:clamav ]]
    [[ -z "$(ss -H -lnt 'sport = :3310')" ]]
    if ss -H -lntp | grep -F '"clamd"'; then
        echo "STOP: ClamD TCP listener detected"; return 1
    fi
}

echo "=== CURRENT CONFIGURATION AND STARTUP STATE ==="
verify_config
mapfile -t generators < <(find "$stage/payload/clamav-daemon" -type f -name clamav-daemon-socket-generator)
[[ "${#generators[@]}" -eq 1 ]]
cmp -s "${generators[0]}" /usr/lib/systemd/system-generators/clamav-daemon-socket-generator

for u in "${units[@]}"; do
    package=clamav-daemon
    [[ "$u" != clamav-freshclam.service ]] || package=clamav-freshclam
    mapfile -t vendors < <(find "$stage/payload/$package" -type f -name "$u")
    [[ "${#vendors[@]}" -eq 1 ]]
    cmp -s "${vendors[0]}" "/usr/lib/systemd/system/$u"
    state=$(systemctl is-enabled "$u" 2>/dev/null || true)
    printf '%s startup=%s\n' "$u" "$state"
    [[ "$state" == disabled ]]
    echo "--- $u install section ---"
    sed -n '/^\[Install\]/,/^\[/p' "/usr/lib/systemd/system/$u"
    while IFS= read -r related; do
        [[ "$related" == clamav-daemon.service || "$related" == clamav-daemon.socket || "$related" == clamav-freshclam.service ]] || {
            echo "STOP: unexpected Also= unit: $related"; exit 1;
        }
    done < <(awk '/^\[Install\]$/ {i=1;next} /^\[/ {i=0} i && /^[[:space:]]*Also[[:space:]]*=/ {sub(/^[^=]*=/, ""); for(n=1;n<=NF;n++) print $n}' "/usr/lib/systemd/system/$u")
done


snapshot() {
    for svc in "${units[@]}" "${core[@]}"; do
        systemctl is-active --quiet "$svc" || return 1
        printf '%s\n' "$svc"
        systemctl show "$svc" -p MainPID -p InvocationID -p ActiveEnterTimestampMonotonic || return 1
    done
}
before=$(snapshot)
pid=$(systemctl show clamav-daemon.service -p MainPID --value)
[[ "$pid" =~ ^[1-9][0-9]*$ ]]
[[ "$(ps -p "$pid" -o user= | xargs)" == clamav ]]
[[ "$(cat "/proc/$pid/attr/current")" == '/usr/sbin/clamd (enforce)' ]]
printf 'ClamD PID=%s; profile enforcing\n' "$pid"

printf 'Type ENABLE to enable only ClamD, its socket and FreshClam at boot (no --now): '
read -r approval </dev/tty
[[ "$approval" == ENABLE ]] || { echo "Cancelled."; exit 0; }

accepted=0
rollback() {
    rc=$?
    trap - EXIT
    if (( !accepted )); then
        echo "=== REVERT THREE CLAMAV STARTUP LINKS ONLY ==="
        systemctl disable "${units[@]}" || rc=1
        for u in "${units[@]}"; do
            [[ "$(systemctl is-enabled "$u" 2>/dev/null || true)" == disabled ]] || rc=1
        done
        echo "No service stop or restart requested; review any failed checks."
    fi
    exit "$rc"
}
trap rollback EXIT

echo "=== ENABLE SCANNER AND UPDATER STARTUP ==="
systemctl enable "${units[@]}"

echo "=== POST-ENABLE CHECKS ==="
verify_config
for u in "${units[@]}"; do
    [[ "$(systemctl is-enabled "$u")" == enabled ]]
    printf '%s: active=%s startup=enabled\n' "$u" "$(systemctl is-active "$u")"
done

after=$(snapshot)
[[ "$before" == "$after" ]] || { echo "STOP: service invocation state changed"; exit 1; }
echo "Service invocation IDs, PIDs and active timestamps unchanged."

python3 - <<'PY'
import socket
with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as s:
    s.settimeout(5)
    s.connect("/run/clamav/clamd.ctl")
    s.sendall(b"zPING\0")
    reply = s.recv(64).rstrip(b"\0\n")
    assert reply == b"PONG", repr(reply)
    print("ClamD readiness: PONG")
PY

ps -p "$pid" -o user,pid,rss,pcpu,etime,comm
free -h
accepted=1
echo "Startup configuration PASS; actual boot still requires separate validation."
echo "No services restarted, no on-access activation, no reboot."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

Syntax checked outside production. Actual enablement pending owner execution.

## CV-05A observed and CV-06 — targeted scheduled-scan preflight (prepared)

CV-05A owner ENABLE passed: matched reviewed scanner configuration/drop-ins before and after, vendor installer sections verified including FreshClam, original three disabled states; systemctl synchronized legacy SysV startup for ClamD/FreshClam and created the intended three systemd links. Daemon/socket/updater active/enabled, all ten service invocation IDs, PIDs and active timestamps unchanged, ClamD PONG, enforcing AppArmor and on-access mask retained, restricted socket/no TCP. RSS 999080 KiB (~976 MiB), ps CPU 0.0% lifetime rounded after 06:10:06, available RAM 23 GiB and swap 4 KiB (point-in-time, not a scan performance benchmark). Startup configuration passed; actual boot, future loaded signature refresh, targeted/on-access coverage and sustained scan impact remain separate. No reboot or service restart.

Design decision: start with the actual user's XDG Downloads directory only, not a whole disk, home, container/VM volume, cloud/lab state, or network/removable mount. No automatic quarantine/deletion, no new packages, no duplicated collectors, no on-access enablement. Use a bounded read-only inventory of counts/sizes (no filenames or file contents), canonical path validation and nested-mount check; physical traversal without symlink following, timeout with explicit incomplete result; examine daemon-user directory DAC, local client supported descriptor/stream modes and engine limits. Inspect existing scheduler units/timers for overlap and bounded natural updater/engine status lines (no direct reload or forced update). Scope and privilege choice, specific schedule, limits, positive/negative fixture test and manager correlation before timer creation. Descriptor passing through a local socket may allow the invoking user to open files but still requires a separate confined test and path attribution validation. CPU/I/O limits applied only to a client would not automatically constrain the daemon; single-stream/bounded workload and measured impact required. [Official ClamAV scanning](https://docs.clamav.net/manual/Usage/Scanning.html), [Ubuntu Noble clamdscan(1)](https://manpages.ubuntu.com/manpages/noble/man1/clamdscan.1.html), [systemd.timer(5)](https://www.freedesktop.org/software/systemd/man/255/systemd.timer.html). Actual target and daily schedule not yet accepted.

```bash
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ] && [ "$(id -un)" = scott ]; then
    bash <<'BASH'
set -u
export LC_ALL=C

echo "=== PROPOSED SCAN SCOPE ==="
home=$(realpath -e -- "$HOME") || exit 1
if command -v xdg-user-dir >/dev/null; then
    scope=$(xdg-user-dir DOWNLOAD) || exit 1
else
    scope="$HOME/Downloads"
    echo "XDG helper unavailable; checking conventional Downloads directory."
fi
if [[ -z "$scope" || ! -d "$scope" ]]; then
    echo "STOP: no existing Downloads directory"; exit 1
fi
target=$(realpath -e -- "$scope") || exit 1
if [[ "$target" != "$home/"* || "$target" != "$scope" ]]; then
    echo "STOP: Downloads resolves outside the expected home subtree or through a link."
    exit 1
fi
printf 'Proposed target: %s\n' "$target"
stat -c 'Directory: mode=%a owner=%U:%G' -- "$target"
findmnt --target "$target" --noheadings -o FSTYPE

echo "=== MOUNT BOUNDARY CHECK ==="
if ! python3 - "$target" <<'PY'
import re, sys
target = sys.argv[1]
mounts = []
for line in open("/proc/self/mountinfo"):
    mount = line.split()[4]
    mount = re.sub(r"\\([0-7]{3})", lambda m: chr(int(m[1], 8)), mount)
    if mount == target or mount.startswith(target + "/"):
        mounts.append(mount)
print("Target or nested mounts:", len(mounts))
sys.exit(1 if mounts else 0)
PY
then
    echo "STOP: scan scope contains a mount boundary; review before traversal."
    exit 1
fi

echo "=== BOUNDED INVENTORY (COUNTS AND SIZES ONLY) ==="
set -o pipefail
if timeout 20s find -P "$target" -xdev -printf '%y\t%s\n' 2>/dev/null |
    awk -F '\t' '
    $1=="f" {files++; bytes+=$2; if ($2>104857600) large++; if ($2>max) max=$2}
    $1=="d" {dirs++}
    $1=="l" {links++}
    $1!="f" && $1!="d" && $1!="l" {other++}
    END {
        printf "Regular files: %d\nDirectories: %d\nSymlinks (not followed): %d\nOther entries: %d\nTotal logical size: %.2f MiB\nLargest file: %.2f MiB\nFiles >100 MiB: %d\n", files, dirs, links, other, bytes/1048576, max/1048576, large
    }'; then
    echo "Inventory traversal completed."
else
    echo "Inventory incomplete (timeout or access/traversal error); do not infer full coverage."
fi

echo "=== SCANNER ACCESS AND LIMITS ==="
if sudo -u clamav test -r "$target" && sudo -u clamav test -x "$target"; then
    echo "ClamAV user has DAC read/traverse access to target directory."
else
    echo "ClamAV user lacks directory read/traverse access; evaluate descriptor passing."
fi
clamdscan --help 2>&1 | grep -E -- '--(fdpass|stream|file-list|no-summary|infected)' || true
sudo clamconf -c /etc/clamav 2>/dev/null |
    grep -E '^(FollowDirectorySymlinks|FollowFileSymlinks|CrossFilesystems|MaxFileSize|MaxScanSize|MaxRecursion|MaxFiles|MaxScanTime|StreamMaxLength|SelfCheck|AlertExceedsMax)([[:space:]]|$)' || true

echo "=== EXISTING SCAN SCHEDULERS ==="
systemctl list-unit-files '*clamav*' '*darkstar*scan*' --no-pager --no-legend
systemctl list-timers --all --no-pager |
    grep -Ei 'clamav|darkstar.*scan' || true

echo "=== NATURAL SIGNATURE UPDATE OBSERVATION ==="
for log in /var/log/clamav/freshclam.log /var/log/clamav/clamav.log; do
    printf '%s:\n' "$log"
    if sudo test -f "$log"; then
        sudo tail -c 524288 "$log" |
            grep -Ei 'SelfCheck|database (correctly )?reloaded|reading databases|database modification detected|daily\.(cvd|cld).*(updated|up.to.date)|main\.(cvd|cld).*(updated|up.to.date)|bytecode\.(cvd|cld).*(updated|up.to.date)' |
            tail -n 12 || true
    else
        echo "Log unavailable."
    fi
done
sudo find /var/lib/clamav -maxdepth 1 -type f \( -name daily.cvd -o -name daily.cld \) \
    -printf 'Daily database: %f bytes=%s modified=%TY-%Tm-%TdT%TH:%TM:%TS\n'

echo "=== SERVICE HEALTH ==="
for u in clamav-daemon.service clamav-daemon.socket clamav-freshclam.service \
         ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    printf '%-28s %s\n' "$u" "$(systemctl is-active "$u")"
done

echo "Preflight only: no file contents scanned, no timer or configuration created."
BASH
else
    echo "STOP: this block belongs in Scott's Linux workstation session."
fi
```

Shell/Python syntax checked outside production; read-only scope output pending.

## CV-06 observation; CV-06A — bounded private descriptor-passing test (prepared)

CV-06 observed: canonical user Downloads ext4 mode 755, no target/nested mounts, complete metadata-only inventory (12 regular files, one directory, no links/other, 5280.39 MiB logical, largest 2948.44 MiB, ten >100 MiB). Daemon account lacks directory read/traverse DAC; client supports fdpass/stream; effective MaxFileSize=25 MiB, MaxScanSize=100 MiB, StreamMaxLength=25 MiB, MaxScanTime=120000 ms, MaxRecursion=16, MaxFiles=10000, directory/file symlink following disabled, CrossFilesystems yes, AlertExceedsMax disabled, SelfCheck=3600. At least ten files exceed current top-level file limit; exact eligible count not yet known. No existing targeted scan timer; vendor FreshClam-once disabled and clamonacc masked. Hourly FreshClam checks observed, daily.cld updated v28217 at 01:57:11 local, main v63 and bytecode v339 current; daemon last SelfCheck OK at 01:42:39 before update, new loaded version/reload not confirmed. All ten services active; no scan/timer/config created.

Design decision: retain existing engine limits for initial scheduled scope, explicitly count and report all top-level files above 25 MiB as unscanned, not clean; 100 MiB decompression/time/recursion/file-count limits and disabled AlertExceedsMax mean even an eligible file's clean verdict is not an exhaustive inspection claim. Larger downloads are a separate coverage gap: evaluate file categories and authentic publisher signatures/checksums where applicable and a separate justified large-file scan policy, not arbitrary maximum increases or automatic actions. CV-06A rechecks approved config and restricted active socket/mask/enforcing AppArmor, fresh target mount boundary and size eligibility counts. Use a temporary client with scott UID/primary GID and only clamav supplementary group via setpriv; no persistent membership, NNP on, effective/bounding capabilities dropped. Owner TEST creates a unique unsynchronized private fixture directory directly under the user's home (not actual Downloads), mode 0700, 0600 files; exact DAC denial for daemon user; pass clean rc0 first, then one harmless EICAR rc1, no real malware, unchanged hashes, exact cleanup. Capture local client path and test-only daemon path/descriptor records in protected evidence; descriptor labels may lose exact central path, so no automatic claim of central attribution. No new collector, restart, on-access activation, engine-limit/config change or real download scan. Observe natural reload lines only; no forced update. [ClamAV scan modes](https://docs.clamav.net/manual/Usage/Scanning.html), [clamd.conf limits (Debian)](https://manpages.debian.org/trixie/clamav-daemon/clamd.conf.5.en.html), [setpriv(1)](https://www.man7.org/linux/man-pages/man1/setpriv.1.html).

```bash
PREP='<verified root-only configuration preparation directory>'
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s -- "$PREP" <<'BASH'
set -Eeuo pipefail
trap 'echo "STOP: check failed at line $LINENO" >&2' ERR
umask 077
export LC_ALL=C
prep=$1
stage=${prep%/*}
[[ "$prep" == /root/WORKSTATION_HOSTNAME-clamav-preinstall.*/config-preparation.* && -d "$prep" && ! -L "$prep" ]]
[[ "$(stat -c '%a:%u' "$prep")" == 700:0 ]]
cmp -s "$prep/candidate/clamd.conf" /etc/clamav/clamd.conf
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
[[ -S /run/clamav/clamd.ctl && ! -L /run/clamav/clamd.ctl ]]
[[ "$(stat -c '%a:%U:%G' /run/clamav/clamd.ctl)" == 660:clamav:clamav ]]
[[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]]
if pgrep -x clamonacc; then exit 1; fi
[[ -z "$(ss -H -lnt 'sport = :3310')" ]]
for u in clamav-daemon.service clamav-daemon.socket clamav-freshclam.service; do
    systemctl is-active --quiet "$u"
    [[ "$(systemctl is-enabled "$u")" == enabled ]]
done
pid=$(systemctl show clamav-daemon.service -p MainPID --value)
[[ "$pid" =~ ^[1-9][0-9]*$ ]]
[[ "$(cat "/proc/$pid/attr/current")" == '/usr/sbin/clamd (enforce)' ]]

echo "=== TEMPORARY LEAST-PRIVILEGE CLIENT IDENTITY ==="
uid=$(id -u scott)
gid=$(id -g scott)
clamgid=$(getent group clamav | cut -d: -f3)
[[ "$uid" =~ ^[1-9][0-9]*$ && "$gid" =~ ^[1-9][0-9]*$ && "$clamgid" =~ ^[1-9][0-9]*$ ]]
[[ "$gid" != "$clamgid" ]]
account_groups=$(id -G scott)
client=(setpriv --reuid="$uid" --regid="$gid" --groups="$clamgid"
    --no-new-privs --inh-caps=-all --ambient-caps=-all --bounding-set=-all --reset-env)
as_user() { "${client[@]}" "$@"; }
[[ "$(as_user id -u)" == "$uid" && "$(as_user id -g)" == "$gid" ]]
expected=$(printf '%s\n' "$gid" "$clamgid" | sort -nu | paste -sd ' ' -)
actual=$(as_user id -G | tr ' ' '\n' | sort -nu | paste -sd ' ' -)
[[ "$actual" == "$expected" ]]
as_user sh -c 'grep -E "^(Uid|Gid|Groups|CapEff|NoNewPrivs):" /proc/self/status'
[[ "$(as_user sh -c "awk '/^NoNewPrivs:/ {print \$2}' /proc/self/status")" == 1 ]]
[[ "$(as_user sh -c "awk '/^CapEff:/ {print \$2}' /proc/self/status")" == 0000000000000000 ]]
echo "Only private client process gets the ClamAV socket group."

echo "=== SIZE LIMIT COVERAGE (METADATA ONLY) ==="
target=/home/LOCAL_USER/Downloads
[[ -d "$target" && "$(realpath -e "$target")" == "$target" ]]
python3 - "$target" <<'PY'
import re, sys
target = sys.argv[1]
for line in open("/proc/self/mountinfo"):
    mount = re.sub(r"\\([0-7]{3})", lambda m: chr(int(m[1], 8)), line.split()[4])
    if mount == target or mount.startswith(target + "/"):
        print("STOP: target or nested mount detected")
        sys.exit(1)
print("No target/nested mounts.")
PY
timeout 20s "${client[@]}" find -P "$target" -xdev -type f -printf '%s\n' |
    awk '
    {n++; if ($1<=26214400) {eligible++; bytes+=$1} else {skip++;skipped_bytes+=$1}
     if ($1>2147483648) huge++}
    END {printf "Files=%d eligible_at_25MiB=%d (%0.2f MiB) over_limit=%d (%0.2f MiB) over_2GiB=%d\n", n,eligible,bytes/1048576,skip,skipped_bytes/1048576,huge}'
echo "No actual Downloads files scanned."

printf 'Type TEST to scan only two private synthetic fixtures using descriptor passing: '
read -r approval </dev/tty
[[ "$approval" == TEST ]] || { echo "Cancelled."; exit 0; }
evidence=$(mktemp -d "$prep/fdpass-evidence.XXXXXXXX")
dir=$(as_user mktemp -d /home/LOCAL_USER/.darkstar-clamav-fd-test.XXXXXXXX)
negative="$dir/clean-control.txt"
positive="$dir/eicar-test.txt"
cleanup() {
    rc=$?
    trap - EXIT
    if [[ "$dir" == /home/LOCAL_USER/.darkstar-clamav-fd-test.* && -d "$dir" && ! -L "$dir" && "$(stat -c '%u' "$dir")" == "$uid" ]] &&
       as_user rm -f -- "$negative" "$positive" && as_user rmdir -- "$dir"; then
        echo "Private test fixtures and directory removed."
    else
        echo "STOP: test fixture cleanup requires review"; rc=1
    fi
    exit "$rc"
}
trap cleanup EXIT

[[ "$(stat -c '%a:%u' "$dir")" == "700:$uid" ]]
start=$(date -u -Is)
start_local=$(date '+%F %T')
printf 'Test UTC: %s\nEvidence: %s\nClean: %s\nPositive (created only after clean PASS): %s\n' \
    "$start" "$evidence" "$negative" "$positive"
as_user bash -c 'umask 077; printf "%s\n" "DARKSTAR descriptor-passing clean control." > "$1"' _ "$negative"
[[ "$(stat -c '%a:%u' "$negative")" == "600:$uid" ]]
if runuser -u clamav -- test -r "$negative"; then
    echo "STOP: clean fixture unexpectedly readable by daemon user"; exit 1
fi
echo "Daemon user cannot ordinarily read the private fixture."
negative_hash=$(sha256sum "$negative" | awk '{print $1}')

echo "=== CLEAN DESCRIPTOR-PASSING CONTROL ==="
rc=0
timeout 30s "${client[@]}" clamdscan --fdpass --no-summary -- "$negative" > "$evidence/clean.txt" 2>&1 || rc=$?
cat "$evidence/clean.txt"
printf 'Clean exit code: %s\n' "$rc"
[[ "$rc" == 0 ]]
grep -Fxq "$negative: OK" "$evidence/clean.txt"

echo "=== HARMLESS EICAR DESCRIPTOR-PASSING CONTROL ==="
printf '%s' 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' |
    as_user bash -c 'umask 077; cat > "$1"' _ "$positive"
[[ "$(wc -c < "$positive")" -eq 68 && "$(stat -c '%a:%u' "$positive")" == "600:$uid" ]]
positive_hash=$(sha256sum "$positive" | awk '{print $1}')
[[ "$positive_hash" == 275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f ]]
rc=0
timeout 30s "${client[@]}" clamdscan --fdpass --no-summary -- "$positive" > "$evidence/eicar.txt" 2>&1 || rc=$?
cat "$evidence/eicar.txt"
printf 'EICAR exit code: %s\n' "$rc"
[[ "$rc" == 1 ]]
grep -F "$positive: " "$evidence/eicar.txt" | grep -i 'EICAR.*FOUND'
[[ "$(sha256sum "$positive" | awk '{print $1}')" == "$positive_hash" ]]
[[ "$(sha256sum "$negative" | awk '{print $1}')" == "$negative_hash" ]]
echo "Both fixture hashes unchanged."

echo "=== SCOPED DAEMON ATTRIBUTION ==="
sleep 2
journalctl -t clamd --since "$start_local" -n 100 --no-pager -o short-iso-precise |
    grep -Ei 'fd\[[0-9]+\].*Eicar-Test-Signature.*FOUND' |
    tee "$evidence/descriptor-journal.matches" || true
journalctl -t clamd --since "$start_local" -n 100 --no-pager -o short-iso-precise |
    grep -F "$dir/" | tee "$evidence/path-journal.matches" || true
echo "Descriptor-only records are not proof of exact central path attribution."

echo "=== NATURAL DATABASE RELOAD OBSERVATION ==="
tail -c 524288 /var/log/clamav/clamav.log |
    grep -Ei 'SelfCheck|database (correctly )?reloaded|reading databases|database modification detected' |
    tail -n 12 || true

echo "=== HEALTH AND ACCOUNT GROUPS ==="
[[ "$(id -G scott)" == "$account_groups" ]]
for svc in clamav-daemon.service clamav-daemon.socket clamav-freshclam.service ssh tailscaled docker ollama auditd wazuh-agent rsyslog; do
    systemctl is-active --quiet "$svc"
    printf '%-28s active\n' "$svc"
done
echo "Local descriptor controls PASS; central attribution and scheduled policy require review."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

Shell/Python syntax checked outside Linux workstation; privilege and real daemon behaviour require host evidence.

## CV-06A observed and CV-06B — read-only central attribution, reload and oversize triage (prepared)

CV-06A owner TEST passed: process-only UID/GID 1000, supplementary group 133 (ClamAV), CapEff zero, NoNewPrivs=1; persistent account groups unchanged. No target/nested mounts; eligibility inventory 12 files, one <=25 MiB (4.41 MiB), 11 above limit (5275.98 MiB), one >2 GiB. No actual Downloads files scanned. Private 0700 user fixture directory, 0600 files, ordinary daemon DAC denial, descriptor-passing clean rc0 OK and EICAR rc1 FOUND, both hashes unchanged, exact cleanup passed; two local clamd journal records contained actual positive fixture path and signature (no descriptor-only matches reported). All ten services active, approved config/socket/on-access mask/AppArmor unchanged. ClamD SelfCheck at 02:51:16 detected database modification and began reading databases after FreshClam v28217 update; completion or exact loaded version not established by that output. Native manager alert for this exact descriptor fixture pending. Coverage is limited; 11 current files are ineligible at existing top-level size limit, not clean.

Do not treat the limited Downloads scan as comprehensive coverage. Retain engine limits pending classification of oversized files: extension-derived aggregate categories only (not actual type or integrity proof), no names or contents, canonical target/no nested mounts and non-following physical traversal. Later evaluate publisher checksum/signature for trusted installation/VM images where available, and a separate justified bounded scan for other types. One file currently qualifies by top-level size; future influx may change. On Linux workstation inspect bounded ClamD natural SelfCheck/reload messages and on-disk sigtool info; reload initiation is not completion, and even completed reload plus disk version is not a direct loaded-version query. No enabling administrative protocol, forced update/reload or configuration edits. On legacy server report installed manager version (separate upgrade work may change it); match exact fixture/time/agent 005/native ClamAV rule 52502 (level >=3)/clamd decoder or program, count duplicate records as one test, no clean FOUND expected. Report raw and decoded path independently; if no record, optional existing archive read only; bounded current files not exhaustive, especially after upgrade/rotation. No new collector, timer, scan, restart or on-access. [Wazuh native rule reference](https://documentation.wazuh.com/4.14/user-manual/capabilities/malware-detection/clam-av-logs-collection.html) · [ClamD SelfCheck and concurrent database reload](https://manpages.debian.org/trixie/clamav-daemon/clamd.conf.5.en.html).

Linux workstation:

```bash
if [ "$(hostname -s)" = WORKSTATION_HOSTNAME ] && [ "$(id -un)" = scott ]; then
    echo "=== NATURAL DATABASE RELOAD ==="
    sudo tail -c 524288 /var/log/clamav/clamav.log |
        grep -Ei 'SelfCheck|Reading databases|database.*reload|reload.*database|activating.*database|reload.*fail' |
        tail -n 18
    echo "=== CURRENT ON-DISK DAILY DATABASE ==="
    for db in /var/lib/clamav/daily.cld /var/lib/clamav/daily.cvd; do
        if sudo test -f "$db"; then
            sudo timeout 30s sigtool --info "$db" |
                grep -E '^(Build time|Version|Signatures|Verification)'
        fi
    done
    echo "=== OVERSIZE FILE CATEGORIES (NO FILENAMES) ==="
    timeout 20s python3 - <<'PY'
from pathlib import Path
from collections import defaultdict
import os, re, stat, sys

root = Path.home() / "Downloads"
if not root.is_dir() or root.resolve() != root:
    sys.exit("STOP: unexpected Downloads path")
for line in open("/proc/self/mountinfo"):
    mount = re.sub(r"\\([0-7]{3})", lambda m: chr(int(m[1], 8)), line.split()[4])
    if mount == str(root) or mount.startswith(str(root) + "/"):
        sys.exit("STOP: target or nested mount")
groups = (
    ("disk / VM image", (".iso", ".img", ".qcow2", ".vhd", ".vhdx", ".vmdk", ".ova")),
    ("installer / package", (".deb", ".rpm", ".msi", ".exe", ".appimage", ".run", ".msix", ".apk")),
    ("archive", (".zip", ".7z", ".rar", ".tar", ".tar.gz", ".tar.xz", ".tgz", ".gz", ".xz", ".bz2", ".zst")),
    ("media", (".mp4", ".mkv", ".mov", ".avi", ".webm", ".mp3", ".flac", ".wav")),
    ("document / data", (".pdf", ".docx", ".xlsx", ".pptx", ".csv", ".json", ".sql", ".db")),
)
counts = defaultdict(lambda: [0, 0])
dev = root.stat().st_dev
def fail(error):
    sys.exit('STOP: directory traversal incomplete')
try:
    for base, dirs, files in os.walk(root, followlinks=False, onerror=fail):
        dirs[:] = [d for d in dirs if
                   (s := os.lstat(Path(base) / d)).st_dev == dev and stat.S_ISDIR(s.st_mode)]
        for name in files:
            s = os.lstat(Path(base) / name)
            if s.st_dev != dev or not stat.S_ISREG(s.st_mode):
                continue
            if s.st_size <= 25 * 1024**2:
                continue
            category = next((label for label, suffixes in groups
                             if name.lower().endswith(suffixes)), "other / unknown")
            counts[category][0] += 1
            counts[category][1] += s.st_size
except OSError:
    sys.exit('STOP: metadata traversal incomplete')
for category, (n, size) in sorted(counts.items()):
    print(f"{category}: files={n}, total={size/1024**2:.2f} MiB")
print("Extension categories only; no file contents or names disclosed.")
PY
else
    echo "STOP: run on Linux workstation as Scott."
fi
```

legacy server (replace fixture ID and start from private evidence):

```bash
if [ "$(hostname -s)" = LEGACY_SERVER_HOSTNAME ]; then
    echo "=== Linux workstation AGENT STATUS ==="
    dpkg-query -W -f='${Package}\t${Version}\n' wazuh-manager
    sudo /var/ossec/bin/agent_control -i 005 |
        grep -Ei '^[[:space:]]*(Agent ID|Agent Name|Status|Client version|Last keep alive):'
    sudo /var/ossec/bin/agent_groups -S -i 005

    echo "=== EXACT DESCRIPTOR-PASSING EVENT CORRELATION ==="
    sudo python3 - <<'PY'
from pathlib import Path
from datetime import datetime, timedelta, timezone
import json, re

positive = "/home/LOCAL_USER/.darkstar-clamav-fd-test.<fixture-id>/eicar-test.txt"
negative = "/home/LOCAL_USER/.darkstar-clamav-fd-test.<fixture-id>/clean-control.txt"
start = datetime.fromisoformat("<fixture-start-utc>")
limit = 32 * 1024 * 1024

def obj(value):
    return value if isinstance(value, dict) else {}

def scan(filename, alerts):
    path = Path(filename)
    if not path.is_file():
        print(f"{path.name}: unavailable")
        return 0, 0
    confirmed = partial = clean_found = malformed = 0
    with path.open("rb") as f:
        size = f.seek(0, 2)
        f.seek(max(0, size-limit))
        if size > limit:
            f.readline()
        for line in f:
            if positive.encode() not in line and negative.encode() not in line:
                continue
            try:
                event = json.loads(line)
                if not isinstance(event, dict):
                    raise ValueError("not an object")
            except (ValueError, UnicodeError):
                malformed += 1
                continue
            if str(obj(event.get("agent")).get("id")) != "005":
                continue
            raw = str(event.get("full_log", ""))
            ts = event.get("timestamp", "")
            try:
                time_ok = start - timedelta(minutes=1) <= datetime.fromisoformat(ts) <= datetime.now(timezone.utc) + timedelta(minutes=1)
            except (TypeError, ValueError):
                time_ok = False
            if time_ok and re.search(re.escape(negative) + r":.*\bFOUND\b", raw, re.I):
                clean_found += 1
            decoded = obj(event.get("data")).get("url") == positive
            if positive + ":" not in raw and not decoded:
                continue
            exact = bool(re.search(re.escape(positive) + r":\s*Eicar-Test-Signature.*\bFOUND\b", raw, re.I))
            rule = obj(event.get("rule"))
            decoder = obj(event.get("decoder")).get("name")
            program = obj(event.get("predecoder")).get("program_name")
            native = (str(rule.get("id")) == "52502" and
                      isinstance(rule.get("level"), int) and rule["level"] >= 3 and
                      (decoder == "clamd" or program == "clamd"))
            ok = exact and time_ok and (native if alerts else True)
            confirmed += int(ok)
            partial += int(not ok)
            print(f"{path.name}: confirmed={ok} exact_path_signature={exact} "
                  f"decoded_path={decoded} time_ok={time_ok} rule={rule.get('id')} "
                  f"level={rule.get('level')} decoder={decoder} "
                  f"location={event.get('location')} timestamp={ts}")
    print(f"{path.name}: confirmed={confirmed} partial={partial} "
          f"clean_FOUND={clean_found} malformed={malformed} bounded_tail={size > limit}")
    return confirmed, clean_found

hits, clean = scan("/var/ossec/logs/alerts/alerts.json", True)
if hits and not clean:
    print("RESULT: native manager alert matched exact descriptor-passing fixture.")
    print("Multiple records refer to one test.")
else:
    scan("/var/ossec/logs/archives/archives.json", False)
    print("RESULT: manager alert acceptance not confirmed; archive receipt is not an alert.")
PY
else
    echo "STOP: run on legacy server."
fi
```

Shell/Python syntax checked outside production; actual outcomes pending.

## CV-06B — results (scoped)

CV-06B passed (scoped; 2026-12-20). FreshClam daily.cld v28217 downloaded at 01:57:11 Toronto time; ClamD SelfCheck noted modification at 02:51:16, logged successful database reload (3628218 signatures) and activation at 02:51:20, then subsequent hourly SelfChecks OK through 05:51. On-disk daily.cld v28217 verification OK (build 06:27 UTC); exact loaded version was not queried (VERSION disabled). legacy server manager and agent v4.14.11, agent active/synchronized. Two native rule 52502 level 8 clamd/journald alert records at 07:51:17.208 UTC match the exact raw private descriptor-test path, EICAR signature and time (one test, decoded path did not match); zero partial, clean FOUND or malformed fixture records, no bounded-tail truncation. Existing collector sufficient for tested route; no custom detection or duplicate collector. Above 25 MiB: 9 installer/package candidates (1935.69 MiB), 1 archive (391.85 MiB), 1 disk/VM image (2948.44 MiB), extension classification only. These are unscanned, not clean; the 2+ GiB image is outside documented ClamAV single-file design limits. No Downloads file scanned; no new changes.

## CV-07 — bounded read-only scan-limit sizing (prepared)

CV-07 (prepared) — bounded read-only scan-limit sizing: report aggregate largest size and counts by extension category, top-level eligibility and installer counts at 25/100/256/512/1024 MiB, >2 GiB count; check canonical Downloads scope, mount boundaries, regular-file metadata, traversal completeness, installed effective limits and memory/daemon snapshot. No names or content, no setting change or scan. Select the smallest useful top-level candidate after observing results; any raised MaxFileSize/MaxScanSize requires separately approved guarded daemon-only change and controlled resource/limit validation. Preserve on-access mask, restrictive socket, AppArmor and existing logging; no removal/quarantine or automated response, no independent restore or boot acceptance. MaxScanSize includes container/expanded content, so top-level eligibility is not comprehensive scan coverage; preserve time, recursion and inner file limits and document unsupported/limited results. Treat publisher checksums/signatures as a separate integrity control for large images. Do not install a second scanner or timer at this stage. Reference: https://manpages.debian.org/trixie/clamav-daemon/clamd.conf.5.en.html (validate installed version's documentation before changing settings).

Run as the authorized workstation user from Linux workstation, not legacy server:

```bash
if [ "$(hostname -s)" = WORKSTATION_HOSTNAME ] && [ "$(id -un)" = scott ]; then
    echo "=== SIZE-LIMIT COVERAGE OPTIONS (METADATA ONLY) ==="
    if ! timeout 20s python3 - <<'PY'
from pathlib import Path
from collections import defaultdict
import os, re, stat, sys

root = Path.home() / "Downloads"
if not root.is_dir() or root.resolve() != root:
    sys.exit("STOP: unexpected Downloads path")

for line in open("/proc/self/mountinfo"):
    mount = re.sub(r"\\([0-7]{3})", lambda m: chr(int(m[1], 8)), line.split()[4])
    if mount == str(root) or mount.startswith(str(root) + "/"):
        sys.exit("STOP: target or nested mount")

groups = (
    ("disk / VM image", (".iso", ".img", ".qcow2", ".vhd", ".vhdx", ".vmdk", ".ova")),
    ("installer / package", (".deb", ".rpm", ".msi", ".exe", ".appimage", ".run", ".msix", ".apk")),
    ("archive", (".zip", ".7z", ".rar", ".tar", ".tar.gz", ".tar.xz", ".tgz", ".gz", ".xz", ".bz2", ".zst")),
)
data = defaultdict(list)
device = root.stat().st_dev
def fail(error):
    sys.exit("STOP: directory traversal incomplete")

try:
    for base, dirs, files in os.walk(root, followlinks=False, onerror=fail):
        dirs[:] = [d for d in dirs if (s := os.lstat(Path(base) / d)).st_dev == device
                   and stat.S_ISDIR(s.st_mode)]
        for name in files:
            s = os.lstat(Path(base) / name)
            if s.st_dev != device or not stat.S_ISREG(s.st_mode):
                continue
            category = next((label for label, suffixes in groups
                             if name.lower().endswith(suffixes)), "other")
            data[category].append(s.st_size)
except OSError:
    sys.exit("STOP: metadata traversal incomplete")

all_files = [size for files in data.values() for size in files]
for category, sizes in sorted(data.items()):
    print(f"{category}: count={len(sizes)} largest={max(sizes)/1024**2:.2f} MiB")

print("\nProposed limits (eligibility only; not scan results):")
for mib in (25, 100, 256, 512, 1024):
    cap = mib * 1024**2
    eligible = [size for size in all_files if size <= cap]
    installers = data.get("installer / package", [])
    n = sum(size <= cap for size in installers)
    print(f"{mib:4d} MiB: files={len(eligible)}/{len(all_files)} "
          f"installers={n}/{len(installers)} "
          f"eligible_size={sum(eligible)/1024**2:.2f} MiB")
print(f"Files over 2 GiB: {sum(size > 2*1024**3 for size in all_files)}")
PY
    then
        echo 'STOP: inventory incomplete; do not use partial counts.'
        exit 1
    fi

    echo "=== ACTIVE SCAN LIMITS ==="
    sudo clamconf -c /etc/clamav 2>/dev/null |
        grep -E '^(MaxFileSize|MaxScanSize|MaxScanTime|MaxRecursion|MaxFiles|ConcurrentDatabaseReload|AlertExceedsMax|MaxThreads|MaxQueue|SelfCheck)([[:space:]]|$)'

    echo "=== RESOURCE BASELINE ==="
    free -h
    pid=$(systemctl show clamav-daemon.service -p MainPID --value)
    ps -p "$pid" -o user,pid,rss,pcpu,etime,comm
    uptime

    echo "Read-only sizing; no file contents scanned or settings changed."
else
    echo "STOP: run on Linux workstation as Scott."
fi
```

Bash and Python syntax checked outside production; metadata and resource outcomes pending.

## CV-07 — assessment results

CV-07 observed (2026-12-20 06:19 Toronto time, owner terminal, metadata only): Downloads now 13 files; 10 installer/package candidates (largest 478.20 MiB), one archive (391.85 MiB), one image (2948.44 MiB), one other (2.18 MiB). Top-level eligibility at 25/100/256/512/1024 MiB respectively 2/13, 3/13, 7/13, 12/13, 12/13; installer eligibility 1/10, 2/10, 6/10, 10/10, 10/10; eligible sizes 6.59, 99.14, 623.64, 2334.13, 2334.13 MiB. One file >2 GiB. Current MaxFileSize 25 MiB, MaxScanSize 100 MiB, MaxScanTime 120000 ms, MaxThreads 12, MaxQueue 100, MaxRecursion 16, MaxFiles 10000, AlertExceedsMax disabled, SelfCheck 3600, concurrent DB reload yes. 21 GiB available RAM, 4 KiB swap used, ClamD RSS 1046520 KiB, low load. No file contents scanned; scope is dynamic, no filename disclosure.

## CV-08 — guarded ClamD scan-limit tuning (prepared)

CV-08 prepared (not applied): select 512 MiB MaxFileSize and 1024 MiB MaxScanSize (smallest tested top-level threshold covering all installers/archive; 12/13, not scan completeness). Cap MaxThreads at 2 and MaxQueue at 8 to reduce concurrent scan pressure on shared workstation; no absolute memory cap inferred. Enable AlertExceedsMax to make specific size/recursion-limit hits visible as Heuristics.Limits.Exceeded (report incomplete inspection, not confirmed malware; central classification to be verified, no auto-removal/response). Retain scan time, recursion, MaxFiles, StreamMaxLength, reload and all other settings. Protected before/candidate, effective clamconf comparison (not proof of loaded engine), exact diff and owner TUNE approval; require 12 GiB available RAM, restricted local socket, no TCP or on-access, enforcing AppArmor, unchanged existing approved ClamD/FreshClam/Wazuh config and health/startup, retain local rollback. Atomically replace only clamd.conf, restart only clamav-daemon, bounded PONG, new PID, check persisted settings, socket and profile, other service invocation IDs unchanged; on failure restore exact prior config and restart only ClamD, report failure/manual recovery if needed. No actual file scan, timer, reboot or independent recovery; separate synthetic detection/limit and resource tests before controlled real scan. One >2GiB image excluded; archive and installer eligibility does not prove full coverage; publisher authenticity and checksums separate. Source: https://manpages.debian.org/trixie/clamav-daemon/clamd.conf.5.en.html and https://docs.clamav.net/manual/Usage/Scanning.html. Installed-package effective configuration validated before approval.

```bash
if [ "$(hostname -s)" = WORKSTATION_HOSTNAME ]; then
    sudo bash -s <<'BASH'
set -Eeuo pipefail
export LC_ALL=C
umask 077
prep=/root/WORKSTATION_HOSTNAME-clamav-preinstall.61aUgly1/config-preparation.6FNDSqwm
stage=${prep%/*}
live=/etc/clamav/clamd.conf
svc=clamav-daemon.service
sock=/run/clamav/clamd.ctl
other=(clamav-daemon.socket clamav-freshclam.service ssh tailscaled docker ollama auditd wazuh-agent rsyslog)

[[ -d "$prep" && ! -L "$prep" && "$(stat -c '%a:%u' "$prep")" == 700:0 ]]
[[ -f "$live" && ! -L "$live" ]]
cmp -s "$prep/candidate/clamd.conf" "$live"
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
cmp -s "$prep/candidate/10-darkstar-socket.conf" /etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf

ready() {
    timeout 5s python3 - "$sock" <<'PY'
import socket, sys
with socket.socket(socket.AF_UNIX) as s:
    s.settimeout(3)
    s.connect(sys.argv[1])
    s.sendall(b"zPING\0")
    if s.recv(64).rstrip(b"\0\n") != b"PONG":
        sys.exit(1)
PY
}

guard() {
    for u in "$svc" "${other[@]}"; do
        systemctl is-active --quiet "$u" || return 1
    done
    for u in "$svc" clamav-daemon.socket clamav-freshclam.service; do
        [[ "$(systemctl is-enabled "$u")" == enabled ]] || return 1
    done
    [[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]] || return 1
    ! pgrep -x clamonacc || return 1
    [[ -S "$sock" && ! -L "$sock" ]] || return 1
    [[ "$(stat -c '%a:%U:%G' "$sock")" == 660:clamav:clamav ]] || return 1
    local tcp pid
    tcp=$(ss -H -lntp) || return 1
    [[ "$tcp" != *'"clamd"'* && -z "$(ss -H -lnt 'sport = :3310')" ]] || return 1
    pid=$(systemctl show "$svc" -p MainPID --value)
    [[ "$pid" =~ ^[1-9][0-9]*$ ]] || return 1
    [[ "$(ps -o user= -p "$pid" | xargs)" == clamav ]] || return 1
    [[ "$(cat "/proc/$pid/attr/current")" == '/usr/sbin/clamd (enforce)' ]] || return 1
    ready || return 1
}

echo "=== BASELINE GUARDS ==="
guard
awk '/^MemAvailable:/ {ok=($2 >= 12*1024*1024)} END {exit !ok}' /proc/meminfo
oldpid=$(systemctl show "$svc" -p MainPID --value)

snapshot() {
    for u in "${other[@]}"; do
        printf '%s %s\n' "$u" "$(systemctl show "$u" -p InvocationID --value)"
    done
}

trial=$(mktemp -d "$prep/scan-limits.XXXXXXXX")
mkdir -m 700 "$trial/before" "$trial/candidate"
cp -a -- "$live" "$trial/before/clamd.conf"
cp -a -- "$live" "$trial/candidate/clamd.conf"
cp -a -- /etc/clamav/freshclam.conf "$trial/candidate/freshclam.conf"
snapshot > "$trial/other-invocations.before"
echo "Rollback and candidate directory: $trial"

echo "=== PREPARE EXACT FIVE-SETTING CANDIDATE ==="
python3 - "$trial/candidate/clamd.conf" <<'PY'
import re, sys
from pathlib import Path
p = Path(sys.argv[1])
values = {"MaxFileSize": "512M", "MaxScanSize": "1024M",
          "MaxThreads": "2", "MaxQueue": "8", "AlertExceedsMax": "yes"}
s = p.read_text()
for key, value in values.items():
    pattern = rf"(?m)^[ \t]*{re.escape(key)}[ \t]+[^\n]*$"
    matches = list(re.finditer(pattern, s))
    if len(matches) > 1:
        sys.exit("STOP: duplicate active setting " + key)
    if matches:
        s = re.sub(pattern, f"{key} {value}", s)
    else:
        s = s.rstrip("\n") + f"\n{key} {value}\n"
p.write_text(s)
PY

inspect() {
    clamconf -c "$1" > "$trial/$2.clamconf" 2>&1
    python3 - "$trial/$2.clamconf" "$2" <<'PY'
import re, sys
from pathlib import Path
s = Path(sys.argv[1]).read_text()
before = sys.argv[2] == "before"
expected = {
    "MaxFileSize": "26214400" if before else "536870912",
    "MaxScanSize": "104857600" if before else "1073741824",
    "MaxThreads": "12" if before else "2",
    "MaxQueue": "100" if before else "8",
    "AlertExceedsMax": "disabled" if before else "yes",
    "MaxScanTime": "120000", "MaxRecursion": "16", "MaxFiles": "10000",
    "SelfCheck": "3600"
}
for key, want in expected.items():
    pattern = rf'(?m)^{re.escape(key)}(?:\s*=\s*"([^"\n]+)"|\s+(disabled))\s*$'
    matches = re.findall(pattern, s)
    actual = (matches[0][0] or matches[0][1]) if len(matches) == 1 else None
    if actual != want:
        sys.exit(f"STOP: {key}: expected {want}, observed {actual}")
    print(f"{key} = {actual}")
PY
}

echo "=== EFFECTIVE BEFORE AND CANDIDATE SETTINGS ==="
inspect /etc/clamav before
inspect "$trial/candidate" candidate
diff -u "$trial/before/clamd.conf" "$trial/candidate/clamd.conf" || [[ $? == 1 ]]
printf 'Type TUNE to apply and restart ONLY ClamD (local rollback only): '
read -r approval </dev/tty
[[ "$approval" == TUNE ]] || { echo "Cancelled; live config unchanged."; exit 0; }

cmp -s "$trial/before/clamd.conf" "$live"
guard
cmp -s "$trial/other-invocations.before" <(snapshot)

replace_config() {
    local temp
    temp=$(mktemp /etc/clamav/.darkstar-clamd.XXXXXXXX)
    cp -a -- "$1" "$temp" || { rm -f -- "$temp"; return 1; }
    mv -Tf -- "$temp" "$live"
}

wait_ready() {
    for ((i=0; i<60; i++)); do
        if ready 2>/dev/null; then return 0; fi
        sleep 2
    done
    return 1
}

changed=0
cleanup() {
    rc=$?
    trap - EXIT INT TERM
    if [[ "$changed" == 1 && "$rc" != 0 ]]; then
        echo "=== RESTORE PRIOR CLAMD CONFIGURATION ==="
        if replace_config "$trial/before/clamd.conf" &&
           systemctl restart "$svc" && wait_ready && guard; then
            echo "Rollback: PASS; prior configuration restored."
        else
            echo "ROLLBACK REQUIRES MANUAL REVIEW: $trial" >&2
        fi
    fi
    exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

echo "=== APPLY AND RESTART ONLY CLAMD ==="
changed=1
replace_config "$trial/candidate/clamd.conf"
systemctl restart "$svc"
wait_ready
guard
newpid=$(systemctl show "$svc" -p MainPID --value)
[[ "$newpid" != "$oldpid" ]]
cmp -s "$live" "$trial/candidate/clamd.conf"
inspect /etc/clamav installed
cmp -s "$trial/other-invocations.before" <(snapshot)
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
awk '/^MemAvailable:/ {ok=($2 >= 12*1024*1024)} END {exit !ok}' /proc/meminfo

changed=0
echo "=== POST-CHANGE ACCEPTANCE ==="
echo "ClamD old PID=$oldpid new PID=$newpid; PONG; AppArmor enforcing."
echo "Socket restrictions, startup settings and other service invocations unchanged."
ps -p "$newpid" -o user,pid,rss,pcpu,etime,comm
free -h
sudo auditctl -s | grep -E '^(enabled|lost|backlog) '
echo "CV-08 configuration and runtime readiness: PASS."
echo "Retain rollback directory: $trial"
echo "Actual scan, resource validation, limit alerts and timer remain separate."
BASH
else
    echo "STOP: run on Linux workstation."
fi
```

Bash and Python syntax checked outside production; candidate parse and runtime acceptance require host execution.

## CV-08 — results (scoped)

CV-08 owner TUNE passed (2026-12-20 about 06:24 local): candidate clamconf and exact five-setting diff verified; MaxFileSize 536870912, MaxScanSize 1073741824, MaxThreads 2, MaxQueue 8, AlertExceedsMax yes, unchanged MaxScanTime 120000/MaxRecursion 16/MaxFiles 10000/SelfCheck 3600. Only ClamD restarted (old/new PIDs differed); PONG, enforcing AppArmor, restricted socket, startup settings, updater/agent configuration and other service invocation IDs unchanged. 993596 KiB RSS, 71.1% CPU at elapsed 5 seconds (initial startup snapshot, not sustained load), 21 GiB available, 4 KiB swap, audit enabled 1/lost 0/backlog 0. Scoped installed config/runtime readiness pass; no actual file scan, schedule, boot or independent restore.

## CV-09 — synthetic scan and limit controls (prepared)

CV-09 prepared — three synthetic fixtures under a private user-owned 0700 temporary home directory, no existing user files: non-sparse 64 MiB random benign file, >25 MiB ZIP (compressed synthetic benign data and exact 68-byte standard EICAR fixture, known SHA-256 verified), 513 MiB sparse logical-size file (not a throughput benchmark). Process-only descriptor access as workstation user, ClamAV supplementary group, zero extra caps/no-new-privileges; account groups unchanged; ordinary daemon DAC denied. One scan at a time with 150s client timeout, sample daemon RSS / available memory every 250ms plus endpoints, 12 GiB headroom guard before and after each scan, stop further scans on unexpected outcome. Expected clean rc0 OK, archive rc1 Eicar-Test-Signature FOUND, oversized rc1 Heuristics.Limits.Exceeded.MaxFileSize FOUND (incomplete inspection, not confirmed malware). Separate exact raw local path/alert correlation, manager correlation later; compare clean/archive hashes and oversize metadata, exact synthetic cleanup, daemon PID/conf and core services stable. No removal/quarantine/active response, no full inspection or archive performance claim, no actual Downloads scan, config change, restart, boot or timer. Source: https://www.eicar.org/download-anti-malware-testfile/ ; https://manpages.debian.org/trixie/clamav-daemon/clamd.conf.5.en.html ; https://manpages.debian.org/testing/clamdscan/clamdscan.1.en.html .

```bash
LIMITS='/root/WORKSTATION_HOSTNAME-clamav-preinstall.61aUgly1/config-preparation.6FNDSqwm/scan-limits.1u2zV2yu'
if [ "$(hostname -s)" = WORKSTATION_HOSTNAME ] && [ "$(id -un)" = scott ]; then
    sudo bash -s -- "$LIMITS" <<'BASH'
set -Eeuo pipefail
export LC_ALL=C
umask 077

trial=$1
prep=${trial%/*}
stage=${prep%/*}
svc=clamav-daemon.service
sock=/run/clamav/clamd.ctl
core=(clamav-daemon.service clamav-daemon.socket clamav-freshclam.service ssh tailscaled docker ollama auditd wazuh-agent rsyslog)

[[ -d "$trial" && ! -L "$trial" && "$(stat -c '%a:%u' "$trial")" == 700:0 ]]
cmp -s "$trial/candidate/clamd.conf" /etc/clamav/clamd.conf
cmp -s "$prep/before/freshclam.conf" /etc/clamav/freshclam.conf
cmp -s "$stage/ossec.conf.before" /var/ossec/etc/ossec.conf
cmp -s "$prep/candidate/10-darkstar-socket.conf" /etc/systemd/system/clamav-daemon.socket.d/10-darkstar-socket.conf

health() {
    for u in "${core[@]}"; do systemctl is-active --quiet "$u" || return 1; done
    [[ "$(readlink /etc/systemd/system/clamav-clamonacc.service)" == /dev/null ]] || return 1
    ! pgrep -x clamonacc || return 1
    [[ -S "$sock" && "$(stat -c '%a:%U:%G' "$sock")" == 660:clamav:clamav ]] || return 1
    [[ -z "$(ss -H -lnt 'sport = :3310')" ]] || return 1
    [[ "$(cat "/proc/$pid/attr/current")" == '/usr/sbin/clamd (enforce)' ]] || return 1
}

pid=$(systemctl show "$svc" -p MainPID --value)
[[ "$pid" =~ ^[1-9][0-9]*$ ]]
health
awk '/^MemAvailable:/ {ok=($2 >= 12*1024*1024)} END {exit !ok}' /proc/meminfo

uid=$(id -u scott)
gid=$(id -g scott)
clamgid=$(getent group clamav | cut -d: -f3)
[[ "$uid" -gt 0 && "$gid" -gt 0 && "$clamgid" -gt 0 && "$gid" != "$clamgid" ]]
account_groups=$(id -G scott)
client=(setpriv --reuid="$uid" --regid="$gid" --groups="$clamgid"
    --no-new-privs --inh-caps=-all --ambient-caps=-all --bounding-set=-all --reset-env)

echo "=== SCOPED SYNTHETIC TEST ==="
printf 'Type TEST to create and scan three synthetic files only: '
read -r approval </dev/tty
[[ "$approval" == TEST ]] || exit 0

evidence=$(mktemp -d "$trial/synthetic-evidence.XXXXXXXX")
dir=$("${client[@]}" mktemp -d /home/LOCAL_USER/.darkstar-clamav-limits-test.XXXXXXXX)
[[ "$dir" == /home/LOCAL_USER/.darkstar-clamav-limits-test.* && -d "$dir" && ! -L "$dir" ]]
cleanup() {
    rc=$?
    trap - EXIT
    rm -f -- "$dir/clean.bin" "$dir/eicar-archive.zip" "$dir/over-limit.bin"
    if rmdir -- "$dir"; then
        echo "Exact synthetic fixtures removed."
    else
        echo "STOP: fixture directory not empty; inspect locally." >&2
        rc=1
    fi
    exit "$rc"
}
trap cleanup EXIT
start_epoch=$(date +%s)
start=$(date -u -Is)
printf 'Evidence directory: %s\nFixture directory: %s\nTest start UTC: %s\n' "$evidence" "$dir" "$start"

"${client[@]}" python3 - "$dir" <<'PY'
import hashlib, os, sys, zipfile
from pathlib import Path

p = Path(sys.argv[1])
clean = p / "clean.bin"
with clean.open("xb") as f:
    for _ in range(64):
        f.write(os.urandom(1024**2))
eicar = bytes.fromhex("58354f2150254041505b345c505a58353428505e2937434329377d2445494341522d5354414e444152442d414e544956495255532d544553542d46494c452124482b482a")
assert len(eicar) == 68
assert hashlib.sha256(eicar).hexdigest() == "275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f"
with zipfile.ZipFile(p / "eicar-archive.zip", "x", compression=zipfile.ZIP_DEFLATED) as z:
    z.write(clean, "benign.bin")
    z.writestr("eicar-test.txt", eicar)
with (p / "over-limit.bin").open("xb") as f:
    f.truncate(513 * 1024**2)
assert 25 * 1024**2 < (p / "eicar-archive.zip").stat().st_size < 512 * 1024**2
for entry in sorted(p.iterdir()):
    print(f"{entry.name}: {entry.stat().st_size} bytes")
PY

[[ "$(stat -c '%a:%u' "$dir")" == "700:$uid" ]]
if runuser -u clamav -- test -r "$dir/clean.bin"; then
    echo "STOP: daemon unexpectedly has ordinary read access"; exit 1
fi
sha256sum -- "$dir/clean.bin" "$dir/eicar-archive.zip" > "$evidence/hashes.before"
stat -c '%s:%b:%i:%y' "$dir/over-limit.bin" > "$evidence/oversize.before"

echo "=== SEQUENTIAL DESCRIPTOR SCANS ==="
python3 - "$dir" "$evidence" "$pid" "${client[@]}" <<'PY'
import subprocess, sys, time
from pathlib import Path

root, evidence, pid = Path(sys.argv[1]), Path(sys.argv[2]), sys.argv[3]
client = sys.argv[4:]
def field(path, key):
    for line in Path(path).read_text().splitlines():
        if line.startswith(key + ":"):
            return int(line.split()[1])
    raise RuntimeError("missing " + key)

tests = [
    ("clean.bin", "clean", 0),
    ("eicar-archive.zip", "EICAR", 1),
    ("over-limit.bin", "limit", 1)
]
for name, kind, expected in tests:
    target = root / name
    avail = field("/proc/meminfo", "MemAvailable")
    if avail < 12 * 1024**2:
        sys.exit("STOP: available memory below guard")
    rss = field(f"/proc/{pid}/status", "VmRSS")
    peak, minimum = rss, avail
    begin = time.monotonic()
    logfile = evidence / (kind + ".out")
    with logfile.open("wb") as output:
        with subprocess.Popen(["timeout", "-k", "5s", "150s", *client,
                               "clamdscan", "--fdpass", "--no-summary", str(target)],
                              stdout=output, stderr=subprocess.STDOUT) as process:
            while process.poll() is None:
                peak = max(peak, field(f"/proc/{pid}/status", "VmRSS"))
                minimum = min(minimum, field("/proc/meminfo", "MemAvailable"))
                time.sleep(0.25)
            rc = process.returncode
    peak = max(peak, field(f"/proc/{pid}/status", "VmRSS"))
    minimum = min(minimum, field("/proc/meminfo", "MemAvailable"))
    text = logfile.read_text()
    print(text, end="" if text.endswith("\n") else "\n")
    prefix = str(target) + ": "
    lines = [line[len(prefix):] for line in text.splitlines() if line.startswith(prefix)]
    result = lines[0] if len(lines) == 1 else ""
    valid = rc == expected and (
        (kind == "clean" and result == "OK") or
        (kind == "EICAR" and result.lower().startswith("eicar-test-signature") and result.endswith(" FOUND")) or
        (kind == "limit" and result.startswith("Heuristics.Limits.Exceeded.MaxFileSize") and result.endswith(" FOUND"))
    )
    print(f"{kind}: rc={rc} elapsed={time.monotonic()-begin:.2f}s sampled_peak_rss={peak/1024:.1f} MiB "
          f"min_available={minimum/1024:.0f} MiB expected_match={valid}", flush=True)
    if not valid or minimum < 12 * 1024**2:
        sys.exit("STOP: control or resource guard failed; no further scans")
PY

echo "=== FIXTURE INTEGRITY AND LOCAL ALERT ATTRIBUTION ==="
sha256sum -c "$evidence/hashes.before"
cmp -s "$evidence/oversize.before" <(stat -c '%s:%b:%i:%y' "$dir/over-limit.bin")
journalctl --since "@$start_epoch" -t clamd --no-pager -o short-iso |
    grep -F "$dir/" | tee "$evidence/journal-matches.txt"
grep -F "$dir/eicar-archive.zip:" "$evidence/journal-matches.txt" | grep -i 'Eicar-Test-Signature.*FOUND'
grep -F "$dir/over-limit.bin:" "$evidence/journal-matches.txt" | grep 'Heuristics.Limits.Exceeded.MaxFileSize.*FOUND'

echo "=== POST-TEST HEALTH ==="
health
[[ "$(systemctl show "$svc" -p MainPID --value)" == "$pid" ]]
[[ "$(id -G scott)" == "$account_groups" ]]
auditctl -s | grep -E '^(enabled|lost|backlog) '
echo "CV-09 scoped synthetic controls PASS; limit is not malware."
echo "No actual Downloads scanned; central receipt and real workload still pending."
BASH
else
    echo "STOP: run on Linux workstation as Scott."
fi
```

Bash/Python syntax and standard EICAR bytes hash checked outside production. Host scan, log and performance outcomes pending.

## CV-09 — results (scoped)

CV-09 owner TEST passed (2026-12-20 11:33:31 UTC, detection log 11:33:34 UTC/06:33:34 Toronto): private synthetic descriptor controls sequential, clean 67108864 bytes rc0 OK, compressed archive 67129631 bytes rc1 Eicar-Test-Signature FOUND, sparse 537919488 bytes rc1 Heuristics.Limits.Exceeded.MaxFileSize FOUND. Sampled elapsed/peak daemon RSS/min free-available memory: clean 1.25s/981.6 MiB/22343 MiB; EICAR 0.25s/973.8 MiB/22347 MiB; limit 0.25s/973.8 MiB/22352 MiB; all expected_match true. 250ms sampling, not worst-case benchmark, sparse file only size-boundary control. Exact clean/archive hashes and oversize metadata verified, two distinct local log formats per positive/limit fixture (the displayed print/grep repeats are not additional events), no actual Downloads content scanned, exact cleanup, unchanged daemon PID/account memberships and protective state, core services active; audit enabled 1/lost0/backlog0. Limit flag is incomplete inspection, not actual malware; central receipt/classification pending.

## CV-10 — exact scoped manager correlation (prepared)

CV-10 prepared — on legacy server read-only manager version / agent005 active/sync and bounded alerts.json exact synthetic archive EICAR and oversized limit record correlation, matching agent, time window, exact raw fixture path and signature and clamd/journald route. Report native rule ID/level/description and structured URL match separately, count duplicate records as one fixture per category, no clean FOUND, partial/malformed/truncation stated; if alert acceptance incomplete, read existing archives only, archive receipt not alert. Do not change manager rules or disable upstream alert; classification of a limit warning separately assessed (not infection even if native malware rule describes it as virus). No real-file scan, collector changes, agent/manager restart, timer, on-access, reboot, or independent recovery. Reference https://manpages.debian.org/trixie/clamav-daemon/clamd.conf.5.en.html and installed native Wazuh rule evidence.

```bash
if [ "$(hostname -s)" = LEGACY_SERVER_HOSTNAME ]; then
    echo "=== Linux workstation AGENT STATUS ==="
    dpkg-query -W -f='${Package}\t${Version}\n' wazuh-manager
    sudo /var/ossec/bin/agent_control -i 005 |
        grep -Ei '^[[:space:]]*(Agent ID|Agent Name|Status|Client version|Last keep alive):'
    sudo /var/ossec/bin/agent_groups -S -i 005

    echo "=== EXACT SYNTHETIC ALERT CORRELATION ==="
    sudo python3 - <<'PY'
from pathlib import Path
from datetime import datetime, timedelta
from collections import Counter
import json, re

root = "/home/LOCAL_USER/.darkstar-clamav-limits-test.6wFLsaJv/"
expected = {
    "eicar-archive.zip": "Eicar-Test-Signature",
    "over-limit.bin": "Heuristics.Limits.Exceeded.MaxFileSize",
}
clean = root + "clean.bin"
start = datetime.fromisoformat("2026-12-20T11:33:31+00:00")
earliest = start - timedelta(minutes=1)
latest = start + timedelta(minutes=5)
limit = 32 * 1024**2

def obj(value):
    return value if isinstance(value, dict) else {}

def scan(filename, alerts):
    path = Path(filename)
    if not path.is_file():
        print(f"{path.name}: unavailable")
        return Counter(), 0

    hits, partial, malformed, clean_found = Counter(), 0, 0, 0

    with path.open("rb") as f:
        size = f.seek(0, 2)
        f.seek(max(0, size-limit))
        if size > limit:
            f.readline()

        for line in f:
            if root.encode() not in line:
                continue
            try:
                event = json.loads(line)
                if not isinstance(event, dict):
                    raise ValueError("not an object")
            except (ValueError, UnicodeError):
                malformed += 1
                continue

            if str(obj(event.get("agent")).get("id")) != "005":
                continue

            try:
                ts = datetime.fromisoformat(event.get("timestamp", ""))
                time_ok = earliest <= ts <= latest
            except (ValueError, TypeError):
                time_ok = False

            raw = str(event.get("full_log", ""))
            if time_ok and re.search(re.escape(clean) + r":.*\bFOUND\b", raw):
                clean_found += 1

            for name, signature in expected.items():
                target = root + name
                if target + ":" not in raw and obj(event.get("data")).get("url") != target:
                    continue

                exact = bool(re.search(
                    r"(?<!\S)" + re.escape(target) + r":\s*" +
                    re.escape(signature) + r"(?:\([^\r\n)]*\))?\s+FOUND\b",
                    raw
                ))

                rule = obj(event.get("rule"))
                decoder = obj(event.get("decoder")).get("name")
                program = obj(event.get("predecoder")).get("program_name")
                route = (event.get("location") == "journald" and
                         (decoder == "clamd" or program == "clamd"))
                native = str(rule.get("id")) == "52502"
                ok = exact and time_ok and route and (
                    not alerts or (isinstance(rule.get("level"), int) and rule["level"] >= 3)
                )

                hits[name] += int(ok)
                partial += int(not ok)

                print(f"{path.name}: test={name} confirmed={ok} "
                      f"time_ok={time_ok} exact_path_signature={exact} "
                      f"decoded_path={obj(event.get('data')).get('url') == target} "
                      f"native_52502={native} rule={rule.get('id')} level={rule.get('level')} "
                      f"decoder={decoder} location={event.get('location')} timestamp={event.get('timestamp')}")
                print("  rule_description=" + str(rule.get("description", "(none)")))

    print(f"{path.name}: EICAR_records={hits['eicar-archive.zip']} "
          f"limit_records={hits['over-limit.bin']} partial={partial} "
          f"clean_FOUND={clean_found} malformed={malformed} bounded_tail={size > limit}")
    return hits, clean_found

hits, clean_hits = scan("/var/ossec/logs/alerts/alerts.json", True)

if all(hits[name] > 0 for name in expected) and not clean_hits:
    print("RESULT: both scoped manager alerts confirmed; inspect rule descriptions for classification.")
    print("Duplicate records are one fixture exercise per category.")
else:
    print("RESULT: central alert acceptance incomplete; checking existing archives only.")
    scan("/var/ossec/logs/archives/archives.json", False)
    print("Archive receipt alone is not a manager alert.")
PY
else
    echo "STOP: run on legacy server."
fi
```

Bash/Python syntax checked outside production. Actual central receipt and classification pending.

## CV-10 — results and classification gap

CV-10 scoped central receipt passed; classification gap open (2026-12-20). legacy server manager 4.14.11-1, Linux workstation agent 005 active/synchronized v4.14.11. Two exact EICAR archive records 11:33:34.662/.663 UTC and two exact MaxFileSize limit records 11:33:34.670 UTC; all native rule 52502 level 8, description "ClamAV: Virus detected", decoder clamd, location journald; exact raw path/signature/time true, decoded_path false, partial=0, clean_FOUND=0, malformed=0, bounded_tail=False. Two records per exercise, not separate infections. Native broad malware classification treats the intentional limit warning as malware; preserve limit visibility and genuine detection. No manager rule or configuration changed, actual Downloads scanning/timer not yet tested.

## CV-11 — manager ruleset preflight (prepared)

CV-11 prepared — read-only legacy server installed ruleset preflight: check manager version/active status and existing wazuh-analysisd -t; extract configured rule directories, includes/excludes and log_alert_level, manager active-response selectors (no credentials or whole config); inventory candidate XML rule IDs (comment-stripped textual inventory, not full loaded-ruleset proof), related vendor 52500/52502/52511 and related custom rules, provide unused candidate IDs not reserved until review. Proposed narrow child of 52502 with terminal signature matching Heuristics.Limits.Exceeded[.specific-limit] FOUND, explicit level 5 incomplete-inspection warning (if threshold allows), keep true malware rule 52502 level 8 and its escalation behavior, no broad suppression, no automatic action or vendor file overwrite. Verify groups, conflicting rules and active response, isolated positive/negative/correlation tests and exact rollback before separately approved apply; 4.14-specific rule syntax, track compatibility with planned Wazuh 5 migration. No manager restart/config change in this preflight. See https://documentation.wazuh.com/4.14/user-manual/ruleset/rules/custom.html , https://documentation.wazuh.com/4.14/user-manual/ruleset/testing.html , https://documentation.wazuh.com/4.14/user-manual/ruleset/ruleset-xml-syntax/rules.html .

```bash
if [ "$(hostname -s)" = LEGACY_SERVER_HOSTNAME ]; then
    echo "=== MANAGER HEALTH AND RULESET PREFLIGHT ==="
    dpkg-query -W -f='${Package}\t${Version}\n' wazuh-manager
    systemctl is-active wazuh-manager
    if ! sudo /var/ossec/bin/wazuh-analysisd -t; then
        echo "STOP: existing ruleset validation failed."
        exit 1
    fi
    echo "Existing ruleset validation: PASS"

    sudo python3 - <<'PY'
from pathlib import Path
from collections import Counter
import re, xml.etree.ElementTree as ET

base = Path("/var/ossec")
def parse(p):
    s = p.read_text()
    s = re.sub(r"^\s*<\?xml[^?]*\?>", "", s, count=1)
    return ET.fromstring("<root>" + s + "</root>")

cfg = parse(base / "etc/ossec.conf")

print("=== RULE LOADING AND ALERT THRESHOLD ===")
for node in cfg.findall(".//ruleset"):
    for tag in ("rule_dir", "rule_include", "rule_exclude"):
        for entry in node.findall(tag):
            print(tag, (entry.text or "").strip(), dict(entry.attrib))

print("log_alert_level:", [e.text for e in cfg.findall(".//alerts/log_alert_level")])

print("=== ACTIVE RESPONSE SELECTORS (MANAGER ONLY) ===")
responses = cfg.findall(".//active-response")
print("Total response sections:", len(responses))
for section in responses:
    print({k: (section.findtext(k) or "").strip()
           for k in ("disabled", "command", "location", "level", "rules_id", "rules_group")
           if section.find(k) is not None})

print("=== INSTALLED CLAMAV RULES AND CUSTOM-ID INVENTORY ===")
files = set()
for directory in (base / "ruleset/rules", base / "etc/rules"):
    files.update(directory.glob("*.xml"))

for entry in cfg.findall(".//ruleset/rule_dir"):
    directory = base / (entry.text or "").strip()
    if not directory.is_dir():
        print("STOP: unavailable rule directory:", directory)
        raise SystemExit(1)
    files.update(directory.glob("*.xml"))

for entry in cfg.findall(".//ruleset/rule_include"):
    name = (entry.text or "").strip()
    candidates = [base / name, base / "ruleset/rules" / name, base / "etc/rules" / name]
    matched = {p for p in candidates if p.is_file()}
    if not matched:
        print("STOP: rule_include requires review:", name)
        raise SystemExit(1)
    files.update(matched)

ids = Counter()
custom = []
related = []
for p in sorted(files):
    try:
        content = re.sub(r"<!--.*?-->", "", p.read_text(), flags=re.S)
    except (OSError, UnicodeError) as ex:
        print("STOP: rule file requires review:", p.name, type(ex).__name__)
        raise SystemExit(1)
    for match in re.finditer(r"<rule(?=\s)[^>]*>.*?</rule\s*>", content, re.S):
        raw = match.group()
        opening = raw.split(">", 1)[0]
        idmatch = re.search(r"""\bid\s*=\s*["'](\d+)["']""", opening)
        if not idmatch:
            continue
        rid = idmatch.group(1)
        ids[int(rid)] += 1
        vendor = (base / "ruleset/rules") in p.parents

        if not vendor:
            custom.append((p.name, rid))

        if (rid in ("52500", "52502", "52511") or
            (not vendor and re.search(r"clam(?:d|av)|52500|52502|52511|Heuristics\.Limits", raw, re.I))):
            related.append((p.name, raw.strip()))

print("Rule files inspected:", len(files))
print("Related rules:")
for filename, snippet in related:
    print(filename, snippet)

print("Custom rule IDs by file:")
for filename in sorted({f for f, _ in custom}):
    print(filename, " ".join(rid for f, rid in custom if f == filename))

print("Candidate unoccupied rule IDs (not reserved):",
      [n for n in range(100500, 100510) if n not in ids])
print("Duplicate ID entries:", sum(v > 1 for v in ids.values()))
print("Read-only inventory; no rule edits or manager restart.")
PY
else
    echo "STOP: run on legacy server."
fi
```

Syntax checked outside production; actual rule inventory, threshold, and custom rule behavior pending.

## CV-11 — installed ruleset preflight results

CV-11 scoped read-only preflight passed (2026-12-20 11:43:40 UTC): manager 4.14.11-1 active; analysisd -t PASS; configured ruleset/rules and etc/rules, existing 0215-policy_rules.xml exclusion, log_alert_level=3; zero manager active-response sections. 170 rule files inspected, zero duplicate IDs in textual inventory. Native 52500 groups clamd, 52502 level8 broad FOUND, 52511 level10 frequency8 same_id correlation; existing custom Suricata IDs 100300–100304 and local 100001/100200/100201; 100500–100509 observed unoccupied, candidate 100500 chosen subject to recheck. No rule changes/restart.

## CV-12 — temporary candidate regression (prepared)

CV-12 (prepared, not permanent deployment) — separate candidate darkstar_clamav_rules.xml ID100500 level5 child of native 52502, PCRE2 terminal signature exact Heuristics.Limits.Exceeded or dot suffix optionally extended detection info followed by FOUND; group clamd,scan_incomplete, no virus group intended; preserve all other native and custom rules. Before approval recheck exact manager version/current service, absent target and unused ID, existing analysisd -t. Root-protected candidate and synthetic regression script; owner TEST approval; baseline logtest uses 12 single fixture shapes plus three repeated/mixed sessions, compare native 52502 behavior and genuine repeated detection vs candidate, near-match and misleading filename negative guards and unrelated log; warning variants must 100500/5 with scan_incomplete not virus; repeated warnings remain warning, mixed warning prefix must not contaminate genuine correlation. Only then report pass. Use documented Logtest sandbox with temporary on-disk root:wazuh 0640 rule file created via atomic no-overwrite link, exact inode/content removal on EXIT, manager invocation must stay unchanged, candidate plus original ruleset analysisd -t checks, no restart or permanent live-rule activation intended. An unexpected manager restart or power loss while trial file exists can load candidate; report and review rather than claim unchanged; separate permanent activation approval and new live endpoint events required. If repeated malware escalation not reproduced in baseline logtest, report that limitation and do not claim 52511 proven. No active response, vendor edit, schedule or actual Downloads scan. References https://documentation.wazuh.com/4.14/user-manual/ruleset/rules/custom.html and https://documentation.wazuh.com/4.14/user-manual/reference/tools/wazuh-logtest.html.

```bash
if [ "$(hostname -s)" = LEGACY_SERVER_HOSTNAME ]; then
    sudo bash -s <<'BASH'
set -Eeuo pipefail
export LC_ALL=C
umask 077

live=/var/ossec/etc/rules/darkstar_clamav_rules.xml
svc=wazuh-manager.service
[[ ! -e "$live" && ! -L "$live" ]]
systemctl is-active --quiet "$svc"
[[ "$(dpkg-query -W -f='${Version}' wazuh-manager)" == 4.14.11-1 ]]
invocation=$(systemctl show "$svc" -p InvocationID --value)
[[ -n "$invocation" ]]

if grep -RPq 'id\s*=\s*["\x27]100500["\x27]' /var/ossec/etc/rules /var/ossec/ruleset/rules; then
    echo "STOP: candidate ID appears in existing rules"; exit 1
else
    [[ $? == 1 ]] || { echo "STOP: rule ID search failed"; exit 1; }
fi

/var/ossec/bin/wazuh-analysisd -t

stage=$(mktemp -d /root/LOCAL_CLAMAV_RULE_STAGE.XXXXXXXX)
echo "Protected candidate and test evidence: $stage"

cat > "$stage/candidate.xml" <<'XML'
<group name="clamd,scan_incomplete,">
  <rule id="100500" level="5">
    <if_sid>52502</if_sid>
    <regex type="pcre2">:[ \t]+Heuristics\.Limits\.Exceeded(?:\.[A-Za-z0-9_]+)?(?:\([^()\r\n]*\))?[ \t]+FOUND[ \t]*$</regex>
    <description>ClamAV: Scan incomplete (engine limit exceeded)</description>
  </rule>
</group>
XML

cat "$stage/candidate.xml"

cat > "$stage/regression.py" <<'PY'
import json, re, subprocess, sys
from pathlib import Path

stage, mode = Path(sys.argv[1]), sys.argv[2]
prefix = "Dec 20 06:33:34 WORKSTATION_HOSTNAME clamd[1686851]: "
p = "/synthetic/limit-check"
virus = prefix + p + "/eicar.zip: Eicar-Test-Signature FOUND"
limit = prefix + p + "/large.bin: Heuristics.Limits.Exceeded.MaxFileSize FOUND"

single = {
    "virus": virus,
    "virus_timestamp": prefix + "Sun Dec 20 06:33:34 2026 -> " + p + "/eicar.zip: Eicar-Test-Signature FOUND",
    "other_signature": prefix + p + "/sample.bin: Synthetic-Example-Signature FOUND",
    "misleading_filename": prefix + p + "/Heuristics.Limits.Exceeded.MaxFileSize FOUND: Eicar-Test-Signature FOUND",
    "size_limit": limit,
    "limit_timestamp": prefix + "Sun Dec 20 06:33:34 2026 -> " + p + "/large.bin: Heuristics.Limits.Exceeded.MaxFileSize FOUND",
    "expanded_limit": prefix + p + "/archive.zip: Heuristics.Limits.Exceeded.MaxScanSize FOUND",
    "legacy_limit": prefix + p + "/archive.zip: Heuristics.Limits.Exceeded FOUND",
    "extended_limit": prefix + p + "/large.bin: Heuristics.Limits.Exceeded.MaxFileSize(0123456789abcdef0123456789abcdef:537919488) FOUND",
    "near_match": prefix + p + "/sample.bin: Heuristics.Limits.ExceededExample FOUND",
    "clean": prefix + p + "/clean.bin: OK",
    "unrelated": "Dec 20 06:33:34 WORKSTATION_HOSTNAME synthetic[1]: " + p + "/large.bin: Heuristics.Limits.Exceeded.MaxFileSize FOUND",
}
warnings = {"size_limit", "limit_timestamp", "expanded_limit", "legacy_limit", "extended_limit"}
cases = {key: [line] for key, line in single.items()}
cases.update({
    "repeat_virus": [virus] * 10,
    "repeat_limit": [limit] * 10,
    "mixed": [limit] * 8 + [virus] * 2,
})

def run(name, lines):
    proc = subprocess.run(
        ["/var/ossec/bin/wazuh-logtest", "-l", "journald"],
        input="\n".join(lines)+"\n", text=True,
        stdout=subprocess.PIPE, stderr=subprocess.STDOUT, timeout=90)
    out = proc.stdout
    (stage / f"{mode}-{name}.log").write_text(out)
    if proc.returncode:
        raise SystemExit(f"STOP: logtest rc={proc.returncode}, case={name}; inspect protected output")
    blocks = re.split(r"\*\*Phase 1: Completed pre-decoding\.", out)[1:]
    if len(blocks) != len(lines):
        raise SystemExit(f"STOP: unexpected logtest output for {name}; inspect protected output")

    records = []
    for block in blocks:
        phase = block.split("**Phase 3: Completed filtering (rules).", 1)
        if len(phase) == 1:
            records.append([None, None, ""])
            continue
        result = phase[1]
        rid = re.search(r"(?m)^\s*id:\s*'(\d+)'", result)
        level = re.search(r"(?m)^\s*level:\s*'(\d+)'", result)
        group = re.search(r"(?m)^\s*groups:\s*(.+)$", result)
        if not rid or not level:
            raise SystemExit(f"STOP: unparsed Phase 3 for {name}")
        records.append([int(rid[1]), int(level[1]), group[1] if group else ""])
    return records

results = {}
for name, lines in cases.items():
    results[name] = run(name, lines)
    print(f"{mode} {name}: {[(r[0], r[1]) for r in results[name]]}", flush=True)

(stage / f"{mode}-results.json").write_text(json.dumps(results, indent=2))

def pairs(records):
    return [r[:2] for r in records]

if mode == "baseline":
    for name in ("virus", "virus_timestamp", "size_limit", "limit_timestamp", "misleading_filename"):
        if pairs(results[name]) != [[52502, 8]]:
            raise SystemExit(f"STOP: baseline mismatch {name}")
    print("Baseline synthetic receipt reproduced.")
else:
    before = json.loads((stage / "baseline-results.json").read_text())
    for name in single:
        if name in warnings:
            row = results[name][0]
            if pairs(results[name]) != [[100500, 5]] or "scan_incomplete" not in row[2] or re.search(r"""['"]virus['"]""", row[2]):
                raise SystemExit(f"STOP: incorrect classification/groups {name}")
        elif results[name] != before[name]:
            raise SystemExit(f"STOP: unrelated or genuine detection changed: {name}")

    if results["repeat_virus"] != before["repeat_virus"]:
        raise SystemExit("STOP: genuine repetition behavior changed")
    if pairs(results["repeat_limit"]) != [[100500, 5]] * 10:
        raise SystemExit("STOP: repeated limits escalated or misclassified")
    if pairs(results["mixed"]) != [[100500, 5]] * 8 + pairs(before["repeat_virus"][:2]):
        raise SystemExit("STOP: limit warnings contaminated genuine malware correlation")

    print("Genuine virus escalation observed in baseline:",
          any(r[0] == 52511 for r in before["repeat_virus"]))
    print("Candidate regression suite: PASS")
PY

printf 'Type TEST to run baseline and temporarily stage the candidate for Logtest (no manager restart): '
read -r approval </dev/tty
[[ "$approval" == TEST ]] || exit 0

python3 "$stage/regression.py" "$stage" baseline

[[ "$(systemctl show "$svc" -p InvocationID --value)" == "$invocation" ]]
[[ ! -e "$live" && ! -L "$live" ]]

staged=0
tmp=''
token=''
cleanup() {
    rc=$?
    trap - EXIT INT TERM
    if [[ "$staged" == 1 ]]; then
        if [[ -f "$live" && ! -L "$live" && "$(stat -c '%d:%i' "$live")" == "$token" ]] && cmp -s "$stage/candidate.xml" "$live"; then
            rm -- "$live"
            echo "Temporary candidate removed."
        else
            echo "STOP: candidate path changed unexpectedly; manual review required." >&2
            rc=1
        fi
    fi
    if [[ -n "$tmp" && -f "$tmp" && ! -L "$tmp" ]]; then rm -- "$tmp"; fi
    if [[ "$(systemctl show "$svc" -p InvocationID --value)" != "$invocation" ]]; then
        echo "STOP: manager invocation changed; verify loaded rules before proceeding." >&2
        rc=1
    fi
    /var/ossec/bin/wazuh-analysisd -t || rc=1
    exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

tmp=$(mktemp /var/ossec/etc/rules/.darkstar-clamav.XXXXXXXX)
install -o root -g wazuh -m 640 "$stage/candidate.xml" "$tmp"
token=$(stat -c '%d:%i' "$tmp")
ln -- "$tmp" "$live"
staged=1
rm -- "$tmp"
tmp=''

/var/ossec/bin/wazuh-analysisd -t
python3 "$stage/regression.py" "$stage" candidate

echo "=== VERIFY PRODUCTION MANAGER INVOCATION ==="
systemctl is-active --quiet "$svc"
[[ "$(systemctl show "$svc" -p InvocationID --value)" == "$invocation" ]]
echo "CV-12 candidate tests passed; cleanup will remove the temporary rule."
echo "Retain protected evidence: $stage"
BASH
else
    echo "STOP: run on legacy server."
fi
```

Bash/Python/XML syntax checked outside production; actual Logtest acceptance, cleanup and runtime invocation checks require host execution.

## CV-12 — candidate Logtest results (scoped)

CV-12 owner TEST passed (2026-12-20 11:48:57–11:49:31 UTC): 15 baseline and 15 candidate Logtest scenarios passed, 12 single fixture shapes and three sequential/repetition sessions per suite. Five warning forms now 100500/5 scan_incomplete, no virus group (test asserts), four genuine detection/filename guard cases and near-match unchanged 52502/8, clean/unrelated no alert, 10 repeated genuine baseline/candidate 52502/8, 10 repeated limit warnings 100500/5, eight limit plus two genuine mixed stream 100500/5 then 52502/8. Native 52511 was NOT triggered by baseline repetitions; escalation not independently proven. Candidate syntax validated, manager invocation unchanged, exact temporary candidate removed and original ruleset revalidated. No production rule activated; scoped synthetic Logtest evidence only.

## CV-13 — guarded manager-only deployment (prepared)

CV-13 prepared — permanent activation of exact tested candidate only: protected candidate SHA-256 pinned, retained 15-scenario baseline/candidate JSON checked, target absent/ID unused, manager v4.14.11 active, pre-existing rule and main config hashes captured, connected agent IDs including 005 captured, nonmanager service invocations and running container IDs saved. Owner DEPLOY approval; atomic no-overwrite creation of root:wazuh 0640 custom rule; validate analysisd before manager-only restart; bounded reconnection wait for all previously connected IDs; verify new manager invocation, exact old rules unchanged, candidate matches, two post-start Logtest assertions 100500:5:clamd and 52502:8:clamd, report sync/process/service state and flag nonmanager/container drift for review. On deployment failure remove only exact installed candidate (inode/hash), validate original rules and restart only manager if restart attempted; recover prior agent connectivity; report manual review if rollback fails. Brief manager disruption expected; no indexer/dashboard/firewall/Docker restart, no active response or vendor rule edit, no independent recovery claim. Live endpoint events and indexer/dashboard receipt separate; migration regression required. References https://documentation.wazuh.com/4.14/user-manual/ruleset/rules/custom.html and https://documentation.wazuh.com/4.14/user-manual/reference/tools/agent-control.html.

```bash
STAGE='/root/LOCAL_CLAMAV_RULE_STAGE.8nCEdLk4'

if [ "$(hostname -s)" = LEGACY_SERVER_HOSTNAME ]; then
    sudo bash -s -- "$STAGE" <<'BASH'
set -Eeuo pipefail
export LC_ALL=C
umask 077

stage=$1
candidate="$stage/candidate.xml"
live=/var/ossec/etc/rules/darkstar_clamav_rules.xml
svc=wazuh-manager.service
other=(wazuh-indexer wazuh-dashboard ssh tailscaled docker suricata)

[[ "$stage" == /root/LOCAL_CLAMAV_RULE_STAGE.* &&
   -d "$stage" && ! -L "$stage" &&
   "$(stat -c '%a:%u' "$stage")" == 700:0 ]]
[[ -f "$candidate" && ! -L "$candidate" && ! -e "$live" && ! -L "$live" ]]
printf '%s  %s\n' 9f3de1f58e279a8d20bcbdfdff72466ab24ae017d1b10710a3f5651ed71af576 "$candidate" |
    sha256sum -c -
[[ "$(dpkg-query -W -f='${Version}' wazuh-manager)" == 4.14.11-1 ]]

if grep -RPq 'id\s*=\s*["\x27]100500["\x27]' /var/ossec/etc/rules /var/ossec/ruleset/rules; then
    echo "STOP: rule 100500 already exists"; exit 1
else
    [[ $? == 1 ]] || { echo "STOP: rule ID search failed"; exit 1; }
fi

python3 - "$stage" <<'PY'
import json, sys
from pathlib import Path
p = Path(sys.argv[1])
before = json.loads((p / "baseline-results.json").read_text())
after = json.loads((p / "candidate-results.json").read_text())
assert len(before) == len(after) == 15 and before.keys() == after.keys()
warnings = {"size_limit","limit_timestamp","expanded_limit","legacy_limit","extended_limit"}
assert all(after[n][0][:2] == [100500,5] for n in warnings)
for n in before:
    if n not in warnings | {"repeat_limit", "mixed"}:
        assert after[n] == before[n], n
assert [r[:2] for r in after["repeat_limit"]] == [[100500,5]]*10
assert [r[:2] for r in after["mixed"]] == [[100500,5]]*8 + [r[:2] for r in before["repeat_virus"][:2]]
print("Retained candidate regression evidence: PASS")
PY

systemctl is-active --quiet "$svc"
for u in "${other[@]}"; do systemctl is-active --quiet "$u"; done
if systemctl is-active --quiet filebeat; then other+=(filebeat); fi
/var/ossec/bin/wazuh-analysisd -t

connected() {
    timeout 15s /var/ossec/bin/agent_control -lc |
        grep -oE 'ID: [0-9]+' | awk '{print $2}' | sort -u
}

snapshot() {
    for u in "${other[@]}"; do
        printf '%s %s\n' "$u" "$(systemctl show "$u" -p InvocationID --value)"
    done
}

echo "=== PRE-DEPLOYMENT BASELINE ==="
oldinv=$(systemctl show "$svc" -p InvocationID --value)
[[ -n "$oldinv" ]]
deployment=$(mktemp -d "$stage/deployment.XXXXXXXX")
echo "Protected deployment evidence: $deployment"

connected > "$deployment/agents.before"
grep -qx 005 "$deployment/agents.before"
cat "$deployment/agents.before"
snapshot > "$deployment/other-invocations.before"
docker ps -q | sort > "$deployment/containers.before"

find /var/ossec/etc/rules -maxdepth 1 -type f -name '*.xml' -print0 |
    sort -z | xargs -0 -r sha256sum > "$deployment/rules.before.sha256"
sha256sum /var/ossec/etc/ossec.conf /var/ossec/ruleset/rules/0320-clam_av_rules.xml >> "$deployment/rules.before.sha256"

wait_agents() {
    local missing
    for ((i=0; i<36; i++)); do
        if connected > "$deployment/agents.current"; then
            missing=$(comm -23 "$deployment/agents.before" "$deployment/agents.current")
            if [[ -z "$missing" ]]; then return 0; fi
        fi
        sleep 5
    done
    return 1
}

printf 'Type DEPLOY to install tested rule 100500 and restart ONLY Wazuh manager: '
read -r approval </dev/tty
[[ "$approval" == DEPLOY ]] || { echo "Cancelled."; exit 0; }

[[ "$(systemctl show "$svc" -p InvocationID --value)" == "$oldinv" ]]
[[ ! -e "$live" && ! -L "$live" ]]
sha256sum -c "$deployment/rules.before.sha256" >/dev/null

staged=0
restart_attempted=0
tmp=''
token=''
cleanup() {
    rc=$?
    trap - EXIT INT TERM
    if [[ "$rc" != 0 && "$staged" == 1 ]]; then
        echo "=== TARGETED ROLLBACK ==="
        if [[ -f "$live" && ! -L "$live" && "$(stat -c '%d:%i' "$live")" == "$token" ]] &&
           cmp -s "$candidate" "$live"; then
            rm -- "$live"
            if /var/ossec/bin/wazuh-analysisd -t; then
                if [[ "$restart_attempted" == 1 ]]; then
                    if systemctl restart "$svc" && wait_agents; then
                        echo "Rollback restored original rules and agent connectivity."
                    else
                        echo "STOP: manager rollback requires manual review." >&2
                    fi
                else
                    echo "Candidate removed before manager restart."
                fi
            else
                echo "STOP: original ruleset validation requires manual review." >&2
            fi
        else
            echo "STOP: candidate identity changed; manual review required." >&2
        fi
    fi
    if [[ -n "$tmp" && -f "$tmp" && ! -L "$tmp" ]]; then rm -- "$tmp"; fi
    exit "$rc"
}

trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

echo "=== INSTALL ONLY TESTED RULE ==="
tmp=$(mktemp /var/ossec/etc/rules/.darkstar-clamav.XXXXXXXX)
install -o root -g wazuh -m 640 "$candidate" "$tmp"
token=$(stat -c '%d:%i' "$tmp")
ln -- "$tmp" "$live"
staged=1
rm -- "$tmp"
tmp=''

cmp -s "$candidate" "$live"
/var/ossec/bin/wazuh-analysisd -t
[[ "$(systemctl show "$svc" -p InvocationID --value)" == "$oldinv" ]]

echo "=== RESTART ONLY WAZUH MANAGER ==="
restart_attempted=1
systemctl restart "$svc"
systemctl is-active --quiet "$svc"
newinv=$(systemctl show "$svc" -p InvocationID --value)
[[ -n "$newinv" && "$newinv" != "$oldinv" ]]
wait_agents

echo "=== RULE AND ALERT PATH CHECKS ==="
printf '%s\n' 'Dec 20 06:33:34 WORKSTATION_HOSTNAME clamd[1686851]: /synthetic/limit-check/large.bin: Heuristics.Limits.Exceeded.MaxFileSize FOUND' |
    timeout 90s /var/ossec/bin/wazuh-logtest -l journald -U 100500:5:clamd
printf '%s\n' 'Dec 20 06:33:34 WORKSTATION_HOSTNAME clamd[1686851]: /synthetic/limit-check/eicar.zip: Eicar-Test-Signature FOUND' |
    timeout 90s /var/ossec/bin/wazuh-logtest -l journald -U 52502:8:clamd

cmp -s "$candidate" "$live"
sha256sum -c "$deployment/rules.before.sha256" >/dev/null
systemctl is-active --quiet "$svc"

echo "=== CONNECTIVITY AND SERVICE ACCEPTANCE ==="
/var/ossec/bin/agent_control -lc
/var/ossec/bin/agent_groups -S -i 005
/var/ossec/bin/wazuh-control status

for u in "${other[@]}"; do
    printf '%-20s %s\n' "$u" "$(systemctl is-active "$u" || true)"
done

snapshot > "$deployment/other-invocations.after"
docker ps -q | sort > "$deployment/containers.after"

if ! cmp -s "$deployment/other-invocations.before" "$deployment/other-invocations.after" ||
   ! cmp -s "$deployment/containers.before" "$deployment/containers.after"; then
    echo "REVIEW: unrelated service/container state changed; inspect before proceeding."
fi

staged=0
echo "Rule 100500 installed; manager restart and agent reconnection passed."
echo "Existing rules/config unchanged; two Logtest checks passed."
echo "Retain deployment evidence: $deployment"
echo "Fresh endpoint-to-manager alert validation remains separate."
BASH
else
    echo "STOP: run on legacy server."
fi
```

Bash/Python syntax checked outside production. Actual permanent deployment and live receipt not yet observed.
