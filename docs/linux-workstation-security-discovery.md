# Linux workstation security discovery — Phase 1 procedure

> **Public sanitization notice:** This is a sanitized engineering record. Internal hostnames, SSH aliases and personal home-directory paths have been replaced with placeholders such as `WORKSTATION_HOSTNAME`, `LEGACY_SERVER_HOSTNAME`, `LEGACY_SERVER_SSH_ALIAS` and `LOCAL_USER`. Command examples containing these placeholders are illustrative and are **not executable as published**. Do not run them unchanged; use the private operational record and verify the target, scope, rollback and approval before any live action.

**Prepared:** 2026-12-19 · **Status:** Steps 1–9 observed and reviewed (scoped); change-specific local rollback rehearsal passed (scoped). Independent recovery remains deferred.  
**Existing lab references:** DS-02, DS-09, INF-01, INF-02, INF-07, NET-04, NET-06, SOC-01, GRC-01/03/09. This is an observation supporting those exercises; it does not complete their individual acceptance. See the [integrated plan](linux-workstation-hardening-labs.md).

## Objective and preconditions

Record current observed platform, hardware trust, health, listeners, firewall status, container status and audit subsystem before proposing any changes. Compare with the owning workstation's [acceptance matrix](https://github.com/scott-renny/WORKSTATION_HOSTNAME/blob/main/docs/testing/test-plan.md) and [commissioning journal](https://github.com/scott-renny/WORKSTATION_HOSTNAME/blob/main/docs/build/commissioning-journal.md). Previous results are historical, not current assurance. Formal live GRC audits remain on their existing schedule; this is engineering discovery.

- Owner administers the approved workstation through an already authorized SSH connection. Verify the prompt/host is the intended Linux workstation before continuing; no alternate access or new firewall opening.
- Use authorized sudo only. These commands read status; normal authentication and audit log events may be generated. No installs, network policy updates, package metadata refresh, service restart, snapshot, reboot, scanning or configuration write.
- Resource ceiling: one sequential status pass (target under two minutes excluding legitimate interactive authentication), no load generation, no raw packet capture, no recursive filesystem scans, no new network connections beyond authorized SSH. Stop on unexpected host, loss of remote access, sudo authentication failure, a time-consuming command or other unexpected behavior. Record unavailable commands rather than installing them.
- Do not enter credentials anywhere except genuine local prompts on your own system. Never share or commit secrets, keys, raw logs, internal topology, hardware serials, identifiers or full effective private configuration.

## Step 1 — Initial status capture

On the authorized **Windows endpoint** PowerShell terminal, use the existing alias if not already connected: `ssh WORKSTATION_HOSTNAME`. Verify the destination before running the following single block on **Linux workstation**, in Bash. Wait for operator/reviewer assessment after this block before selecting the next procedure.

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
| P1-01 host/OS/kernel | Intended host; OS and kernel identifiable; compare against recorded scope | Intended workstation; recorded Linux Mint release and kernel matched | Observed (scoped) |
| P1-02 uptime and root space | Recorded uptime and available filesystem capacity; review unexpected pressure or changes | Uptime and root capacity recorded; no immediate storage pressure observed | Observed (scoped) |
| P1-03 Secure Boot | State reported and consistent with approved baseline; unknown is not a pass | Enabled | Observed (scoped) |
| P1-04 failed units | No unexplained failures, or identify and record deviations | Zero failed units | Observed (scoped) |
| P1-05 core service state | Compare active and enabled state individually against the approved service baseline; intentionally static/indirect unit states require context | Six core services active and enabled | Observed (scoped) |
| P1-06 SSH syntax | Validation succeeds; effective policy and denial tests still separate | Syntax passed | Observed (scoped) |
| P1-07 UFW and listeners | Status/policies and listener inventory recorded; expected/restricted bindings checked privately; not proof of complete network filtering | Policy and listener inventory captured; effective filtering review pending | Observed (scoped) |
| P1-08 container engine/workloads | Actual engine version, container health where defined, published bindings and recognized workloads captured; running does not prove application health | Engine version recorded; five containers running, four provider health checks healthy; bindings consistent with recorded scope | Observed (scoped) |
| P1-09 audit status | Status returned; review enabled state, backlog, failure mode and lost counters; rules and central delivery still separate | Enabled; zero lost events and zero backlog at observation | Observed (scoped) |
| P1-10 AppArmor | Enabled state reported; profile coverage/enforcement still separate | Enabled; profile review pending | Observed (scoped) |

**Acceptance for this initial observation:** the intended host was identified, each required check produced usable evidence or a documented blocker, the existing authorized session remained available, anomalies were classified for follow-up, the output was protected, and no configuration change occurred. A specific control can fail without invalidating the observation itself. There are intentionally no active negative-path tests during Step 1; those tests are separately gated in Phase 2 and later work packages. Do not treat missing or incomplete output as compliant.

## Evidence and next review

Record observation time (include time zone), authorized scope, commands/results, limitations, and reviewer decisions. Keep raw output privately if needed; redact consistently before sharing outside the private operational boundary. Preserve loopback versus wildcard versus interface-specific binding distinctions, protocol/port and status; substitute stable placeholders for private addresses, user/peer names and paths. Report unexpected findings privately, not in public Git.

Map this one result to relevant catalogue references and existing private GRC evidence/assessment records; do not create new formal evidence or control closure solely on procedure preparation. There is no test fixture to clean up and no reconfiguration to roll back. Normal sudo/audit logs must not be deleted.

The next reviewed steps will be selected from: effective SSH/access and rule-set review; targeted package/security version and trust review; audit rules/log collection inspection; current posture assessment; recovery readiness. Each is read-only initially, with scoped output redaction and separate approvals before changes. No formal benchmark, penetration test, EDR, antivirus, IDS, credential change, lab completion or recovery acceptance is implied by this status capture.

## December 19 — Step 1 observed result

Owner-provided terminal transcript, observed workstation clock 15:11:45 (UTC offset not captured). All ten observation rows returned usable output. Existing session remained available; no configuration change was requested. The prior scoped engineering baseline was consistent with these observations. Acceptance is for the status capture only, not blanket compliance, delivery of new manager alerts, a lab completion, or a full posture assessment. Operational discussion and further risk review remain in the private GRC evidence record. The next review is authorized to remain read-only; no service changes, negative access probes or reboot.

## Step 2 — Read-only SSH effective policy (observed)

**Existing references:** DS-02, DS-09, NET-06, NET-04, GRC-01/03. Stay in the original authorized SSH session on Linux workstation. Inspect the service launch information and selected effective daemon directives using the current connection context, without connecting again or editing files. `sshd -T -C` evaluates configuration and applicable conditional settings; it is not proof of live enforcement or the effective running daemon if service arguments differ. The numeric remote address is passed for the host context; if hostname-based matching or DNS resolution matters, inspect that condition separately. See [OpenSSH daemon manual](https://man.openbsd.org/sshd.8) and [configuration manual](https://man.openbsd.org/sshd_config.5). Redact private user/group names, peer addresses, paths or destinations consistently before sharing beyond the approved operational boundary; preserve directive names, yes/no values, loopback distinctions and port numbers. No keys, key file contents or full daemon config are requested.

```bash
echo "=== SSH SERVICE AND SOCKET CONFIGURATION ==="
systemctl show ssh.service -p FragmentPath -p DropInPaths -p ExecStart
systemctl show ssh.socket -p LoadState -p ActiveState -p UnitFileState

echo "=== SSH POLICY FOR CURRENT CONNECTION ==="
if [ -n "${SSH_CONNECTION:-}" ]; then
    read -r client_addr client_port server_addr server_port <<< "$SSH_CONNECTION"
    if policy=$(sudo /usr/sbin/sshd -T -C "user=$(id -un),addr=$client_addr,host=$client_addr,laddr=$server_addr,lport=$server_port"); then
        printf '%s\n' "$policy" | grep -Ei '^(port|listenaddress|addressfamily|usedns|permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|authenticationmethods|permitemptypasswords|allowusers|allowgroups|denyusers|denygroups|authorizedkeysfile|authorizedkeyscommand|allowtcpforwarding|permitopen|permitlisten|gatewayports|allowagentforwarding|allowstreamlocalforwarding|x11forwarding|disableforwarding|permittty|maxauthtries|maxsessions|logingracetime|loglevel|clientaliveinterval|clientalivecountmax) '
    fi
else
    echo "STOP: current SSH connection context unavailable."
fi

echo "=== CONDITIONAL SSH CONFIGURATION ==="
sudo grep -HiE '^[[:space:]]*(Match|Include)[[:space:]]' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf 2>/dev/null || true
```

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-11 service/socket provenance | Launch arguments, fragment/drop-in and socket state reported; compare to recorded startup design, no change | Service and drop-in information observed, socket masked/inactive; long launch/drop-in fields truncated, supplement needed | Observed (scoped) |
| P1-12 authentication policy | Selected effective auth, root, user/group restrictions, session and logging values available for current source context | Selected effective policy consistent with intended key-only restricted administrative access; runtime tests separate | Observed (scoped) |
| P1-13 forwarding policy | Local/remote forwarding and permit restrictions evaluated against required workloads | Selected local-forwarding policy consistent with approved workload scope; no new tunnel or denial test | Observed (scoped) |
| P1-14 conditional settings | Active Match/Include scope identified (additional paths if present need separate review); context limitations noted | Main Include observed; no Match line returned from inspected paths; nested include/error review not exhaustive | Observed (scoped) |

**Acceptance:** capture the selected policy and service information, note mismatches/unknowns and preserve the existing connection. Do not equate configured policy with successful or denied access tests. Stop after output and await review. If a command is missing or exits unexpectedly, report it instead of installing, restarting or modifying anything. One sequential pass, no new load or active network probing. No test fixtures or configuration changes to clean up or roll back.

## December 19 — Step 2 observed result

Owner-provided terminal output confirms the intended restricted administrative policy for the inspected connection context and scoped local forwarding. The original session was preserved; no reconfiguration or new network probes were performed. Service startup and socket state were observed, but long service fields were truncated. Supplement those fields in Step 3. No conclusion about unrelated connection contexts, authorized-key file inventory, live denial tests, idle-session requirements or all active firewall layers is made. See the private operational evidence for specific review conclusions; no keys, exact addresses or raw policy output are committed.

## Step 3 — Effective firewall backend and rule inventory (observed)

**Existing references:** NET-04, NET-06, DS-02, DS-09, INF-04, GRC-01/03. Remain in the approved existing SSH session on Linux workstation. Obtain untruncated SSH startup details from Step 2, firewall backend versions, interface names/states, forwarding settings, nftables table inventory, and IPv4/IPv6 iptables rule dumps from all currently available tables. The save commands without a filename write to stdout; omitting a table selector avoids loading otherwise absent table modules solely to inspect them. See [iptables-save manual](https://manpages.ubuntu.com/manpages/noble/en/man8/iptables-save.8.html), [Docker firewall and filtering](https://docs.docker.com/engine/network/packet-filtering-firewalls/) and [Tailscale netfilter modes](https://tailscale.com/docs/reference/netfilter-modes). This captures existing configuration, not proof of reachability or end-to-end security. Any native nftables rules not represented in iptables output need subsequent scoped inspection before rule-matrix decisions. Do not use restore, flush, policy, forwarding write or service actions.

```bash
echo "=== SSH STARTUP DETAILS (UNTRUNCATED) ==="
systemctl --no-pager --full show ssh.service -p ExecStart -p DropInPaths -p EnvironmentFiles

echo "=== FIREWALL BACKENDS ==="
iptables --version
ip6tables --version
if command -v nft >/dev/null; then
    nft --version
    echo "=== NFTABLES TABLE INVENTORY ==="
    sudo nft list tables
else
    echo "nft command unavailable"
fi

echo "=== NETWORK INTERFACES (NAMES AND STATE ONLY) ==="
ip -br link | awk '{print $1, $2}'

echo "=== FORWARDING STATUS ==="
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding

echo "=== IPV4 IPTABLES RULES (ALL CURRENT TABLES) ==="
sudo iptables-save

echo "=== IPV6 IPTABLES RULES (ALL CURRENT TABLES) ==="
sudo ip6tables-save
```

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-15 startup detail | Untruncated fragment startup arguments and drop-in list, identify any remaining override questions | Complete service metadata and named startup drop-ins returned; environment file identified, inspection of override contents remains separate | Observed (scoped) |
| P1-16 firewall backends | Record active compatibility frontend versions and available native table inventory; unknowns documented | IPv4/IPv6 frontends use nftables compatibility; native table inventory captured | Observed (scoped) |
| P1-17 interfaces and forwarding | Interface names/states and IPv4/IPv6 global forwarding values; assess role requirements, no write | Interface states and global forwarding values captured and reviewed against workload roles | Observed (scoped) |
| P1-18 firewall rules | Ordered IPv4 and IPv6 available tables, base policies and user/managed chains; identify additional native tables to review | IPv4 and IPv6 current table dumps reviewed; chain layering and managed rules recorded privately; active reachability and native hook verification still separate | Observed (scoped) |

**Acceptance:** obtain usable rule inventory or documented blockers and keep SSH available. Compare UFW, overlay, Docker and libvirt chain order before recommending changes. No configurations written, no probes, no restart, no fixtures to clean up. One sequential observation pass; stop if a command hangs or permission fails. Retain output privately and redact private address ranges consistently, preserving interface names, rule order/action, masks, ports and loopback versus wildcard distinctions; do not publish raw firewall data or sensitive gaps. Stop for review before subsequent commands.

## December 19 — Step 3 observed result

The owner returned the complete IPv4/IPv6 compatibility rules, native table inventory, interface/forwarding status and untruncated SSH launch metadata. The approved session remained available. The inventory confirms layered host-managed and workload-managed filtering. The observed rule design supports intended scoped bindings, but full native hook precedence, overlay access grants, workload routing and denied-path tests are separate. A private provisional rule matrix and review limitations are recorded under the existing GRC evidence reference. No rules, routes, forwarding or service configuration changed.

## Step 4 — Native hook, bridge and overlay scope (observed)

**Existing references:** NET-04, NET-06, INF-04, DS-02, DS-09, GRC-01/03. Review only base-chain hook metadata from nftables, expected bridge mode/IPv6 and trusted-interface options from Docker, a filtered Tailscale node summary and existing Serve/Funnel status. See [nftables JSON schema](https://manpages.ubuntu.com/manpages/noble/man5/libnftables-json.5.html), [Docker network inspection](https://docs.docker.com/reference/cli/docker/network/inspect/), [port publication](https://docs.docker.com/engine/network/port-publishing/), [Tailscale Serve](https://tailscale.com/docs/reference/tailscale-cli/serve), [Funnel](https://tailscale.com/docs/reference/tailscale-cli/funnel) and [access controls](https://tailscale.com/docs/features/access-control). The JSON pipelines deliberately emit only selected fields, not full rules or peer/device identifiers. Missing Docker option values mean not explicitly shown by this inspection, not independently verified global daemon defaults. Missing reported primary routes does not prove no routes are advertised or pending. Node status does not prove ACL/grant policy; review current policy through the authorized admin console separately, without saving changes. If Serve/Funnel shows configured paths or hostnames, redact them before sharing. Do not install utilities or change configuration on unexpected errors.

```bash
echo "=== NFTABLES BASE CHAINS AND HOOK PRIORITIES ==="
sudo nft -j list ruleset | python3 -c '
import json, sys
data = json.load(sys.stdin)
for item in data["nftables"]:
    chain = item.get("chain", {})
    if "hook" in chain:
        print("{} {} {} hook={} priority={} policy={}".format(
            chain.get("family"), chain.get("table"), chain.get("name"),
            chain.get("hook"), chain.get("prio"), chain.get("policy")))
'

echo "=== DOCKER BRIDGE NETWORK SCOPE ==="
while IFS= read -r network; do
    [ -n "$network" ] || continue
    sudo docker network inspect --format '{{.Name}} driver={{.Driver}} internal={{.Internal}} ipv6={{.EnableIPv6}} gateway4={{index .Options "com.docker.network.bridge.gateway_mode_ipv4"}} gateway6={{index .Options "com.docker.network.bridge.gateway_mode_ipv6"}} trusted_interfaces={{index .Options "com.docker.network.bridge.trusted_host_interfaces"}}' "$network"
done < <(sudo docker network ls --filter driver=bridge --format '{{.Name}}')

echo "=== TAILSCALE NODE SUMMARY ==="
tailscale status --json | python3 -c '
import json, sys
s = json.load(sys.stdin)
node = s.get("Self") or {}
print("Backend state:", s.get("BackendState", "not reported"))
print("Node online:", node.get("Online", "not reported"))
print("Available as exit node:", node.get("ExitNodeOption", "not reported"))
print("Primary subnet routes reported:", len(node.get("PrimaryRoutes") or []))
print("Selected exit-node status present:", bool(s.get("ExitNodeStatus")))
'

echo "=== TAILSCALE SERVE STATUS ==="
tailscale serve status

echo "=== TAILSCALE FUNNEL STATUS ==="
tailscale funnel status
```

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-19 native base hooks | Inventory family, table, hook, priority and policy; identify unaccounted chain layers | 19 base hooks reported, consistent with compatibility table families and expected priority stages; no additional base chain observed | Observed (scoped) |
| P1-20 bridge scope | Record each bridge driver, internal/IPv6 status and selected explicit options; identify direct routing questions | Two bridge networks reported with IPv6 disabled; both non-internal, no explicit selected options returned; daemon defaults and active path tests separate | Observed (scoped) |
| P1-21 overlay role | Record filtered local state, reported route/exit-node scope; admin policy review and negative path tests remain separate | Node running and online; no exit role or primary subnet route reported; admin policy and pending advertisement state separate | Observed (scoped) |
| P1-22 shared endpoint status | Inspect whether local Serve/Funnel reports any configured exposure; no actual external access testing | Serve/Funnel status both reported no serve configuration; no active external probing | Observed (scoped) |

**Acceptance:** observation outputs captured or blockers recorded, compare to approved workload roles, preserve active authorized connection. No traffic probes, changes, restarts, service publication or fixtures. One bounded sequential status pass; stop for review. Changes to admin policy, daemon/firewall settings or forwarding require separate approvals and tested rollback.

## December 19 — Step 4 observed result

Owner-provided terminal output from the existing session returned native hook metadata, two bridge network summaries, running local overlay state and local sharing status. Native base-chain families, hooks and priorities are consistent with the compatibility rule inventory; the filter defaults remain consistent across both IP families. No extra base hook is shown in this snapshot. Two bridge networks report IPv6 disabled and are not internal networks; no explicit gateway mode/trusted-interface values were returned. Local overlay status did not report an exit role or primary subnet routes; Serve/Funnel reported no serve configuration. This does not establish daemon-wide routing settings, pending route advertisements, peer authorization or negative reachability. No changes. Authorized admin-console policy review and applicable positive/negative checks remain separately gated before any remote-access modification; no changes to Tailscale or migration to NetBird planned in this exercise. Continue with independent read-only endpoint telemetry discovery.

## Step 5 — Auditd and Wazuh discovery (observed)

**Existing references:** DS-08, DS-09, SOC-01, SOC-06, INF-07, GRC-01/03. Record installed package versions, effective kernel audit status and loaded rules, persistent rule file inventory/active lines, selected auditd retention and disk failure settings, audit log metadata, Wazuh process status and whether the expected audit log path appears in selected local/received configuration files. See [Ubuntu auditctl](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html), [auditd.conf](https://manpages.ubuntu.com/manpages/noble/en/man5/auditd.conf.5.html), [Wazuh 4.14 audit configuration](https://documentation.wazuh.com/4.14/user-manual/capabilities/system-calls-monitoring/audit-configuration.html) and [centralized configuration](https://documentation.wazuh.com/4.14/user-manual/reference/centralized-configuration.html). Literal matches are configuration clues, not proof that the logcollector actually ingests audit records. A missing literal is not definitive evidence against all possible collection methods; compare manager configuration and validate benign events in a separate approved stage. Do not dump agent environment, enrollment keys, full XML, merged configuration or raw audit log. Redact sensitive paths/user names in rules before sharing, retain syscall/permission/key distinctions. If a file is absent or a command errors, record it and stop for review rather than making adjustments. No audit rules, retention changes, restarts, deletion or tests authorized.

```bash
echo "=== INSTALLED AUDIT AND MONITORING PACKAGES ==="
dpkg-query -W -f='${Package}\t${Version}\n' auditd wazuh-agent

echo "=== EFFECTIVE KERNEL AUDIT STATUS ==="
sudo auditctl -s

echo "=== CURRENTLY LOADED AUDIT RULES ==="
sudo auditctl -l

echo "=== PERSISTENT AUDIT RULE FILES ==="
sudo find /etc/audit/rules.d -maxdepth 1 -type f -name '*.rules' -printf '%f\n'

echo "=== PERSISTENT AUDIT RULE CONTENT (ACTIVE LINES) ==="
sudo find /etc/audit/rules.d -maxdepth 1 -type f -name '*.rules' \
    -exec grep -HnE '^[[:space:]]*[^[:space:]#]' {} +

echo "=== AUDIT LOG RETENTION AND FAILURE SETTINGS ==="
sudo grep -Ei '^[[:space:]]*(write_logs|log_file|log_group|log_format|flush|freq|max_log_file|num_logs|max_log_file_action|space_left|space_left_action|admin_space_left|admin_space_left_action|disk_full_action|disk_error_action)[[:space:]]*=' /etc/audit/auditd.conf

echo "=== AUDIT LOG FILE METADATA ==="
sudo stat -c 'permissions=%a owner=%U:%G bytes=%s' /var/log/audit/audit.log

echo "=== WAZUH AGENT PROCESS STATUS ==="
sudo /var/ossec/bin/wazuh-control status

echo "=== AUDIT LOG COLLECTION CONFIGURATION CHECK ==="
for file in /var/ossec/etc/ossec.conf /var/ossec/etc/shared/agent.conf /var/ossec/etc/shared/merged.mg; do
    if sudo test -f "$file"; then
        if sudo grep -qF '/var/log/audit/audit.log' "$file"; then
            printf '%s: audit log path reference found\n' "$file"
        else
            rc=$?
            if [ "$rc" -eq 1 ]; then
                printf '%s: no literal audit log path found\n' "$file"
            else
                printf '%s: inspection failed (exit %s)\n' "$file" "$rc"
            fi
        fi
    else
        printf '%s: file not present\n' "$file"
    fi
done
```

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-23 audit package and kernel state | Installed versions and current status, lost/backlog, mutable state captured; no config write | Package versions and kernel status captured, zero current reported lost/backlog; no immutable mode asserted | Observed (scoped) |
| P1-24 audit rule inventory | Current loaded rules and active persistent rule lines/files compared | Loaded rule state and persistent control directives reviewed; coverage limitations recorded privately | Observed (scoped) |
| P1-25 audit log handling | Selected retention and failure actions, log permission/owner/size reviewed; unknowns recorded | Selected retention, failure handling and restricted file metadata recorded; tuning dependent on measured event volume | Observed (scoped) |
| P1-26 Wazuh collection clues | Process health and literal path-reference status in inspected configuration only; separate manager and delivery validation | Five agent components running; inspected local/received configuration clues evaluated privately; manager ingestion test still separate | Observed (scoped) |

**Acceptance:** obtain usable read-only observations or documented blockers; compare current versus prior state and record gaps privately. No audit or Wazuh config changes, active alert tests, load, or service restart. One bounded sequential pass, stop for review. No test fixtures/rollback needed; ordinary authentication log events may be generated.

## December 19 — Step 5 observed result

The owner returned installed version information, kernel audit state, loaded/persistent rule inventory, retention and failure settings, log metadata and five running Wazuh component statuses. This confirms the prior recorded deployment scope and evidence of a monitoring configuration gap; details are retained privately in EVD-0021/FND-014. An active audit daemon is not proof of targeted syscall/file/process coverage; a running agent is not proof of audit-event ingestion. No changes were made or tests generated. Prioritize risk-based audit rule design, bounded retention and safe log collection with version-matched Wazuh validation in the implementation work packages. Neither immutable mode nor automatic failure shutdown is assumed appropriate before recovery and workload review.

## Step 6 — Platform confinement, package and clock readiness (observed)

**Existing references:** DS-02, DS-09, INF-01/07, AUTO-09, GRC-01/03. Remain on the authorized Linux workstation SSH session. Summarize AppArmor loaded policy and process counts (not individual profile names), query selected package records and executable presence, inspect dpkg audit, holds and available upgrades using the existing local cached package index, check package timer state, clock synchronization and reboot marker. See [AppArmor status manual](https://manpages.ubuntu.com/manpages/noble/en/man8/aa-status.8.html) and [APT manual](https://manpages.ubuntu.com/manpages/noble/en/man8/apt.8.html). An absent binary on current PATH or package record does not prove software was never installed through another method. Profile count does not prove individual workload confinement. Cached upgrade list is not a fresh vulnerability assessment. Timer listing is scheduling evidence, not proof of successful updates; reboot marker only one indicator. No update/refresh, upgrade, install, package hold change, profile enforcement or restart authorized. Do not paste private package URLs or profile/process names; only status summaries are needed.

```bash
echo "=== APPARMOR PROFILE AND PROCESS SUMMARY ==="
sudo aa-status | grep -Ei '^(apparmor module|[[:space:]]*[0-9]+ (profiles|processes))'

echo "=== SECURITY PACKAGE INVENTORY (DPKG) ==="
for pkg in apparmor apparmor-utils unattended-upgrades clamav clamav-daemon clamav-freshclam suricata osquery falco; do
    if record=$(dpkg-query -W -f='${db:Status-Abbrev}\t${binary:Package}\t${Version}\n' "$pkg" 2>/dev/null); then
        printf '%s\n' "$record"
    else
        printf '%s: no matching dpkg record\n' "$pkg"
    fi
done

echo "=== OPTIONAL SECURITY TOOLS ON CURRENT PATH ==="
for tool in clamscan clamd clamonacc freshclam suricata osqueryi falco yara yr tetra; do
    if command -v "$tool" >/dev/null; then
        printf '%s: available on PATH\n' "$tool"
    else
        printf '%s: not found on PATH\n' "$tool"
    fi
done

echo "=== PACKAGE DATABASE AUDIT ==="
sudo dpkg --audit

echo "=== PACKAGE HOLDS ==="
apt-mark showhold

echo "=== UPGRADABLE PACKAGES (LOCAL CACHE ONLY) ==="
apt list --upgradable

echo "=== APT TIMER STATUS ==="
systemctl --no-pager list-timers --all apt-daily.timer apt-daily-upgrade.timer

echo "=== TIME SYNCHRONIZATION ==="
timedatectl show -p NTP -p NTPSynchronized -p Timezone

echo "=== REBOOT REQUIREMENT ==="
if [ -f /var/run/reboot-required ]; then
    echo "Reboot-required marker present"
else
    echo "No reboot-required marker present"
fi
```

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-27 AppArmor profile/process counts | Capture policy and process summary; identify need for scoped workload profile review | Module loaded; mixed profile and process modes, scoped workload review needed | Observed (scoped) |
| P1-28 security package/tool inventory | Record installed status/version and current PATH clues; assess overlap before selection | Selected package and PATH evidence captured; assess gaps and duplication before changes | Observed (scoped) |
| P1-29 package readiness | dpkg audit, deliberate holds, cached upgrade list and timer state observed; no patch changes | No dpkg audit output; deliberate agent hold retained; cached list empty and timer scheduling observed | Observed (scoped) |
| P1-30 clock/reboot readiness | Clock synchronization and reboot marker captured; no reboot authorized | NTP enabled/synchronized; no reboot marker | Observed (scoped) |

**Acceptance:** observations or documented blockers, no system change, no interruption to authorized SSH or production workloads. Stop for review before further commands. Manager-side status, independent recovery readiness, formal benchmark and trust/source review are separate follow-up items. No fixtures or rollback needed.

**Step 6 result:** Scoped observations captured. No package, profile, clock or update-policy changes. Linux Mint-specific update mechanism and actual update history require verification; no blanket AppArmor enforcement, unhold or additional endpoint stack authorized. Detailed inventory is retained privately.

## Step 7 — Central monitoring and group policy readiness (observed)

**Existing references:** SOC-01, DS-02, INF-07, GRC-01/03/09. On Windows endpoint, keep the existing Linux workstation SSH session open and use a separate PowerShell window to run `ssh LEGACY_SERVER_SSH_ALIAS`. Confirm the prompt is legacy server (legacy hostname LEGACY_SERVER_HOSTNAME). This is a local manager read-only observation, not a manager change or event-generation test. Compare installed central versions and active status, status of manager processes, existing Linux workstation agent identity/status, group membership and shared-file sync. Agent 005 is the previously recorded identity; stop and review if identity does not match. See the version-specific [agent_control](https://documentation.wazuh.com/4.14/user-manual/reference/tools/agent-control.html) and [agent_groups](https://documentation.wazuh.com/4.14/user-manual/reference/tools/agent-groups.html) references (in 4.14 lowercase -s shows groups, uppercase -S shows shared-file sync). Do not paste keys, private addresses, unrelated agents, raw event records or shared configuration contents; use only status output. No restarts, scans, group edits, agent enrollment or active response.

```bash
if [ "$(hostname -s)" = "LEGACY_SERVER_HOSTNAME" ]; then
    echo "=== LEGACY SERVER WAZUH PACKAGE VERSIONS ==="
    dpkg-query -W -f='${Package}\t${Version}\n' wazuh-manager wazuh-indexer wazuh-dashboard

    echo "=== CENTRAL SERVICE STATUS ==="
    for service in wazuh-manager wazuh-indexer wazuh-dashboard; do
        printf '%-20s %s\n' "$service" "$(systemctl is-active "$service")"
    done

    echo "=== WAZUH MANAGER PROCESSES ==="
    sudo /var/ossec/bin/wazuh-control status

    echo "=== Linux workstation AGENT STATUS (005) ==="
    sudo /var/ossec/bin/agent_control -i 005 | grep -Ei '^[[:space:]]*(Agent ID|Agent Name|Name|Status|Operating system|Client version|Version|Last keep alive|Last keepalive|Syscheck last started|Syscheck last ended|Rootcheck last started|Rootcheck last ended):'

    echo "=== Linux workstation GROUP MEMBERSHIP ==="
    sudo /var/ossec/bin/agent_groups -s -i 005

    echo "=== Linux workstation GROUP SYNCHRONIZATION ==="
    sudo /var/ossec/bin/agent_groups -S -i 005
else
    echo "STOP: this block belongs on legacy server (LEGACY_SERVER_HOSTNAME)."
fi
```

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-31 central components | Installed versions and service/process health recorded | All three central services active and versions aligned; manager processes reported | Observed (scoped) |
| P1-32 workstation agent | Prior agent identity confirmed and manager-reported connection/version captured | Linux workstation identity confirmed; active connection and matching agent version | Observed (scoped) |
| P1-33 centrally managed policy | Group membership and synchronization status captured; exact applicable policy review separate | Existing group membership recorded; shared-file sync reported | Observed (scoped) |

**Acceptance:** scoped status captured or blocker recorded, no policy change/no interruption. Connected and synchronized does not prove receipt of all events; explicit benign-event delivery and workload safety tests remain subsequent acceptance gates. Stop for review before any further action.

**Step 7 result:** legacy server confirmed version alignment, central service health, intended enrolled agent active and shared configuration synchronized. Optional manager processes not running are not by themselves faults; feature applicability must be assessed separately. No new audit events, end-to-end delivery, active response or service changes tested. Retain detailed group/agent metadata privately.

## Step 8 — Shared policy scope and automatic response review (observed)

**Existing references:** SOC-01, DS-02, INF-07, GRC-01/03/09. Stay in the separate authorized legacy server SSH session; leave Linux workstation session open. The observed Linux workstation agent is assigned to the default group. Determine potential group-wide change scope from the member count without printing other agent identities. Inspect the existing shared agent.conf and manager ossec.conf read-only; parse XML fragments (ignoring commented-out elements) and report only counts of selectors/localfile/active-response blocks, exact audit log source/format matches and bounded response fields. See [4.14 shared configuration](https://documentation.wazuh.com/4.14/user-manual/reference/centralized-configuration.html) and [4.14 active response](https://documentation.wazuh.com/4.14/user-manual/reference/ossec-conf/active-response.html). Parsed file summaries do not establish effective active settings, selector matching, duplicate wildcard coverage, runtime response risk or event delivery; a parsing failure or absent count is a review blocker, not absence of controls. No raw config, credential, unrelated agent name or log output. No group edits, restarts, enrollment, scans, events or automated response. Never enable audit collection by changing a shared default policy for unrelated endpoints; favor a narrowly scoped local workstation change or dedicated policy if justified and approved.

```bash
if [ "$(hostname -s)" = "LEGACY_SERVER_HOSTNAME" ]; then
    echo "=== DEFAULT GROUP SCOPE (COUNT ONLY) ==="
    sudo /var/ossec/bin/agent_groups -l -g default |
        awk '/agent\(s\) in group/{print; found=1} END{if (!found) print "Group count not reported; review locally."}'

    echo "=== SHARED POLICY AND ACTIVE RESPONSE SUMMARY ==="
    sudo python3 - <<'PY'
from pathlib import Path
import re
import xml.etree.ElementTree as ET

def read_config(path):
    try:
        content = Path(path).read_text()
        content = re.sub(r"^\s*<\?xml[^?]*\?>", "", content, count=1)
        return ET.fromstring("<root>" + content + "</root>")
    except (OSError, UnicodeError, ET.ParseError):
        print(path + ": unavailable or XML parsing failed; review locally")
        return None

group = read_config("/var/ossec/etc/shared/default/agent.conf")
if group is not None:
    blocks = group.findall("agent_config")
    localfiles = group.findall(".//localfile")
    audit = [b for b in localfiles
             if (b.findtext("location") or "").strip() == "/var/log/audit/audit.log"]
    print("Shared agent_config blocks:", len(blocks))
    print("Blocks with selectors:", sum(bool(b.attrib) for b in blocks))
    print("Shared localfile entries:", len(localfiles))
    print("Exact audit log localfile entries:", len(audit))
    print("Matching entries using audit format:",
          sum((b.findtext("log_format") or "").strip() == "audit" for b in audit))
    print("Shared active-response sections:", len(group.findall(".//active-response")))

manager = read_config("/var/ossec/etc/ossec.conf")
if manager is not None:
    responses = manager.findall(".//active-response")
    print("Manager active-response sections:", len(responses))
    for number, response in enumerate(responses, 1):
        disabled = (response.findtext("disabled") or "").strip().lower()
        location = (response.findtext("location") or "").strip()
        disabled = disabled if disabled in {"yes", "no"} else "unspecified/other"
        location = location if location in {"local", "server", "all", "defined-agent"} else "unspecified/other"
        command = bool((response.findtext("command") or "").strip())
        print(f"Section {number}: disabled={disabled}, location={location}, command_configured={command}")
PY
else
    echo "STOP: this block belongs on legacy server (LEGACY_SERVER_HOSTNAME)."
fi
```

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-34 shared group scope | Count group members without identifying unrelated agents; limit future change blast radius | Multiple agents share the default group; do not change it for a workstation-specific requirement | Observed (scoped) |
| P1-35 shared audit collection | Record configured exact audit localfile and format counts plus selector presence; confirm inspection limitations | No exact audit source or localfile entries in inspected shared group file | Observed (scoped) |
| P1-36 automatic response | Summarize configured manager response and shared blocks before benign-event tests; no invocation | No active-response sections in inspected shared and manager files; runtime validation separate | Observed (scoped) |

**Acceptance:** scoped outputs or documented blockers; no system changes. Stop for review. Workstation-local rollback/recovery preconditions and owner approval are required before the first actual security configuration change.

**Step 8 result:** Confirmed more than one endpoint shares the existing group. The inspected shared configuration has no localfile entries and neither inspected file has active-response sections. This supports a narrow workstation-local collection change rather than group-wide modification, subject to current effective local configuration, safe test, recovery and owner approval. No host settings were changed; configured-file inspection does not guarantee absence of other response mechanisms or alternate collection sources.

## Step 9 — Workstation change-specific rollback and recovery readiness (observed)

**Existing references:** DS-02/06/09, INF-01/02/07, SOC-01, GRC-04/08/09. Return to the existing Linux workstation session on Windows endpoint; leave legacy server available separately. Do not run the block on legacy server. Inspect current core service health, disk/inode headroom, metadata of candidate audit and agent config files, auditd stop/reload properties and kernel audit state, SSH syntax and existing Wazuh logcollector configuration validation, and selected backup-tool package records. The logcollector `-t` is a configuration test per [Wazuh 4.14 daemon documentation](https://documentation.wazuh.com/4.14/user-manual/reference/daemons/wazuh-logcollector.html); capture only exit status and review errors locally. Auditctl `-s` reports status without loading rules; see [Ubuntu Noble auditctl manual](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html). No files copied, snapshots mounted/created, policies loaded, services restarted or backup tools installed; normal sudo/log activity may occur. Package presence does not establish an actual recoverable backup, and current filesystem capacity is not retention assurance.

```bash
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    echo "=== WORKSTATION HEALTH ==="
    systemctl --failed --no-pager
    for service in ssh tailscaled auditd wazuh-agent docker ollama; do
        printf '%-20s %s\n' "$service" "$(systemctl is-active "$service")"
    done

    echo "=== DISK AND INODE HEADROOM ==="
    df -h --output=target,size,used,avail,pcent / /var/log/audit /var/ossec
    df --output=target,itotal,iused,iavail,ipcent / /var/log/audit /var/ossec

    echo "=== PRE-CHANGE CONFIGURATION METADATA ==="
    sudo stat -c '%n type=%F permissions=%a owner=%U:%G bytes=%s' \
        /etc/audit/auditd.conf /etc/audit/rules.d \
        /etc/audit/rules.d/audit.rules /etc/audit/audit.rules \
        /var/ossec/etc/ossec.conf

    echo "=== AUDIT SERVICE RECOVERY PROPERTIES ==="
    systemctl show auditd.service -p ActiveState -p RefuseManualStop -p CanReload
    sudo auditctl -s

    echo "=== BASELINE CONFIGURATION VALIDATION ==="
    if sudo /usr/sbin/sshd -t; then
        echo "SSH configuration syntax: PASS"
    else
        echo "SSH configuration syntax: FAIL"
    fi
    if sudo /var/ossec/bin/wazuh-logcollector -t >/dev/null 2>&1; then
        echo "Wazuh logcollector configuration test: PASS"
    else
        printf 'Wazuh logcollector configuration test: FAILED (exit %s); review locally\n' "$?"
    fi

    echo "=== RECOVERY TOOL PACKAGE INVENTORY ==="
    for pkg in timeshift restic; do
        dpkg-query -W -f='${db:Status-Abbrev}\t${binary:Package}\t${Version}\n' "$pkg" 2>/dev/null ||
            printf '%s: no matching dpkg record\n' "$pkg"
    done
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

**Owner confirmation required separately:** (1) Can the owner physically reach the workstation console with an authorized login if SSH becomes unavailable? (2) Is an offline/recovery unlock path available to the owner (yes/no/unknown; never disclose credentials, passphrases or recovery keys)? (3) Is an independent backup and verified restore actually available, or still deferred under the DRP? Record yes/no/unknown, not secret values. Do not treat local rollback copies or a detected backup package as independent recovery.

| Observation | Expected / review criterion | Actual | Result |
|---|---|---|---|
| P1-37 change baseline | Intended core services, disk and inode headroom captured; no workload disruption | Six services active, no failed units, ample free filesystem space and inodes | Observed (scoped) |
| P1-38 rollback inputs | Existing config metadata, audit runtime state and reload/stop properties captured; missing files flagged | Four candidate files and directory metadata captured; auditd active, mutable and zero reported lost/backlog | Observed (scoped) |
| P1-39 syntax readiness | SSH syntax and existing logcollector configuration checks succeed or blockers recorded | Both SSH syntax and logcollector test passed | Observed (scoped) |
| P1-40 recovery readiness | Tool inventory and owner-confirmed console/unlock/independent restore status recorded without secrets | Timeshift present; prior commissioning console, unlock and recovery-media evidence reused at owner request; local scratch restore subsequently passed; independent backup deferred | Observed (scoped) |

**Acceptance:** Read-only baseline information captured or blocker recorded, no changes. This is NOT a completed rollback or DR test. Before any approved live change, specify narrow scope, root-only before-state copy, demonstrate scratch restore with integrity/metadata checks, document precise reversal and stop conditions; rehearse disruptive changes in isolation. Keep remote access controls, SSH, firewall, network, encryption, kernel boot, reboot and high-impact changes gated by physical and independent recovery prerequisites. Low-risk local audit/log collection work may only proceed after change-specific rollback is tested and owner explicitly approves scope and residual recovery limitations. Independent backup/restore acceptance stays separate under the private DRP.

**Step 9 result:** Technical readiness passed within its scope. Owner directed reuse of prior commissioning recovery evidence rather than repetition; the commissioning journal records console diagnosis, successful passphrase slot tests, recovery USB boots and controlled reboot/authorized SSH recovery. Same-disk Timeshift evidence and deferred independent backup/restore are unchanged; no new physical access or independent restore test performed. Proceed only to the [separate configuration rollback preparation procedure](linux-workstation-audit-rollback-preparation.md) (root-only copies and scratch verification, not a live configuration change). Actual collection/rule changes require rollback evidence and scoped approval.
