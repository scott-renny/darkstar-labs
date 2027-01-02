# Linux workstation audit/log collection — local rollback preparation

> **Public sanitization notice:** This is a sanitized engineering record. Internal hostnames, SSH aliases and personal home-directory paths have been replaced with placeholders such as `WORKSTATION_HOSTNAME`, `LEGACY_SERVER_HOSTNAME`, `LEGACY_SERVER_SSH_ALIAS` and `LOCAL_USER`. Command examples containing these placeholders are illustrative and are **not executable as published**. Do not run them unchanged; use the private operational record and verify the target, scope, rollback and approval before any live action.

**Prepared:** 2026-12-19 · **Status:** RB-01–03 passed (scoped); live service rollback and independent recovery not tested. Reuse existing lab references DS-02/06/09, INF-01/02/07, SOC-01, GRC-04/08/09. This is supporting exercise evidence, not a new lab or independent DRP test. [Phase 1 discovery](linux-workstation-security-discovery.md) and [integrated plan](linux-workstation-hardening-labs.md) provide the baseline and gates.

## Scope and prerequisites

Phase 1 Step 9 technical checks returned healthy core services, available shared filesystem headroom, candidate file metadata, mutable auditing with no lost/backlogged events, and passing SSH/logcollector configuration tests. At owner direction reuse earlier console, LUKS slot-specific passphrase, recovery USB and controlled reboot evidence from the [commissioning journal](https://github.com/scott-renny/WORKSTATION_HOSTNAME/blob/main/docs/build/commissioning-journal.md). Independent recovery remains deferred; a same-disk Timeshift snapshot and local file copies do not survive loss of the host disk. No reboot, access/firewall/kernel/encryption change, service restart, policy edit or package action authorized.

Use only the existing authorized Linux workstation SSH session on Windows endpoint; retain legacy server separately. **This exercise writes small root-only copies and scratch files under a unique /root directory, not live configuration.** Copy only the four candidate files with GNU cp -a ([upstream documentation](https://www.gnu.org/software/coreutils/manual/html_node/cp-invocation.html)). Compare bytes and selected metadata (file type/mode, numeric UID/GID, mtime) twice, from original to backup and from backup to scratch. Do not expose content, file hashes, or credentials. Keep the root-only directory and path privately during change work. Scratch restoration does not verify live configuration activation, ACL/xattr preservation, service recovery or independent DR. Stop on wrong host, missing/nonregular/symlink file, failed copy/metadata check, sudo, SSH or capacity issue. No cleanup or live overwrite on failure until review. Bounded operation, no recursive production scan. Never commit real configurations or copy them outside protected storage.

```bash
if [ "$(hostname -s)" = "WORKSTATION_HOSTNAME" ]; then
    sudo bash -s <<'BASH'
set -euo pipefail
umask 077

base=$(mktemp -d /root/WORKSTATION_HOSTNAME-prechange.XXXXXXXX)
printf 'Rollback directory: %s\n' "$base"
stat -c 'Directory permissions=%a owner=%U:%G' -- "$base"
[[ "$(stat -c '%a:%u' -- "$base")" == "700:0" ]]

files=(
    /etc/audit/auditd.conf
    /etc/audit/rules.d/audit.rules
    /etc/audit/audit.rules
    /var/ossec/etc/ossec.conf
)

metadata() {
    stat -c '%f:%u:%g:%y' -- "$1"
}

for source in "${files[@]}"; do
    if [[ ! -f "$source" || -L "$source" ]]; then
        printf 'STOP: missing or unexpected file type: %s\n' "$source" >&2
        exit 1
    fi

    relative=${source#/}
    saved="$base/before/$relative"
    restored="$base/restore-check/$relative"

    mkdir -p -- "$(dirname "$saved")" "$(dirname "$restored")"
    cp -a -- "$source" "$saved"
    cp -a -- "$saved" "$restored"

    cmp -s -- "$source" "$saved"
    cmp -s -- "$saved" "$restored"
    [[ "$(metadata "$source")" == "$(metadata "$saved")" ]]
    [[ "$(metadata "$saved")" == "$(metadata "$restored")" ]]

    printf 'COPY AND SCRATCH RESTORE PASS: %s\n' "$source"
done

echo "All selected configuration files copied and scratch-restored successfully."
echo "Live configuration files were not overwritten."
BASH
else
    echo "STOP: this block belongs on Linux workstation."
fi
```

| Test | Expected | Observed | Result |
|---|---|---|---|
| RB-01 protected local directory | Unique root-owned mode 0700 directory; retain path privately | Unique root-owned 0700 directory observed | Passed (scoped) |
| RB-02 before-state copies | Four files copied; bytes and selected metadata match | Four candidate copies verified | Passed (scoped) |
| RB-03 scratch restoration | Four files restored into scratch, equal contents and selected metadata; production untouched | Four scratch restores verified; no live overwrite | Passed (scoped) |

**Next approval:** Review RB-01–03 results; prepare a single workstation-local Wazuh audit source change with exact reversal restoring the saved ossec.conf, version-matched syntax test, agent-only restart, local/manager health and bounded event tests and rollback triggers. Independently design a narrowly targeted audit rule trial with its own reversal; no broad rules or immutable configuration. No legacy server default group edit or automated blocking. Approve each actual change before application. Independent recovery and formal audit remain unaccepted.

**Observed result (December 19):** Owner reports all four copy and scratch-restore checks passed, directory root:root mode 0700. No live files overwritten. Record exact path privately. This is scoped file rollback rehearsal, not an actual restoration of live service or independent recovery. Continue with the [planned local audit collection procedure](linux-workstation-wazuh-audit-collection.md); execution remains pending and requires operator confirmation.
