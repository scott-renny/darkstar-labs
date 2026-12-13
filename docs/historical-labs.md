# Historical engineering and lab evidence

These are inherited documented outcomes, not newly executed DARKSTAR tests. Source phase records remain authoritative. Historical validation applies only to the original scope and date. Revalidation is required before claiming current operational coverage; no automatic redeployment. Draft runbooks and unfinished exercises remain unvalidated.

| ID | Historical outcome | Evidence | Status |
|---|---|---|---|
| COC-H00 | Governance and evidence standards; ADR and risk framework | [Original phase 00](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-00-program-governance/README.md) | Historical phase complete |
| COC-H01 | Verified Ubuntu media; scoped rebuild; SSH and reboot validation | [Original phase 01](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-01-foundation/README.md) | Historical phase complete |
| COC-H02 | Key-only SSH and negative password test; UFW; AppArmor; Auditd; private Caddy HTTPS | [Original phase 02](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-02-base-hardening/README.md) | Historical phase complete |
| COC-H03 | Docker hello-world; Dockge health; private proxy; Compose network and log standards | [Original phase 03](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-03-container-platform/README.md) | Historical phase complete |
| COC-H04 | WireGuard remote handshake; DNS filtering; Wazuh health; ClamAV; Suricata Wi-Fi failure and rollback (activation deferred) | [Original phase 04](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-04-core-network-security/README.md) | Historical phase complete |
| COC-H05 | Restic integrity and encrypted restore; Windows SMB restore and hash comparison; backup alert validation | [Original phase 05](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-05-backup-recovery/README.md) | Historical phase complete |
| COC-H06 | Device discovery; profile-specific DNS enforcement; reconciliation and service health | [Original phase 06](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-06-netwatch/README.md) | Historical phase complete |
| COC-H07 | Zeek DNS/TLS metadata; Prometheus exporter health; Grafana dashboards; Graylog aggregation | [Original phase 07](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-07-telemetry-backbone/README.md) | Historical phase complete |
| COC-H08 | Windows laptop security baseline; legacy workstation malware remediation and restore; phone and tablet security validation | [Original phase 08](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-08-endpoint-engineering/README.md) | Historical phase complete |
| COC-H09 | Private HTTPS sync; 2FA; FIM alert; EICAR scanning; database restore; reboot persistence | [Original phase 09](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-09-nextcloud/README.md) | Historical phase complete |
| COC-H10 | AD DS/DNS repair; AGDLP delegation; Tier-0 restrictions; machine-account quota hardening; gMSA foundation; pre-attack snapshots (partial phase only) | [Original phase 10](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-10-identity-services/README.md) | Historical partial validation |

## Reuse rules

Use the original phase evidence to inform the [planned catalogue](lab-catalogue.md). Reuse documented procedures only after checking current configuration, licensing, risk and prerequisites. Do not repeat a lab solely to obtain a new label. Phase 10 attack/detection work and later COC roadmap items remain planned; ARES deployment gate remains unchanged. Recovery evidence does not establish site-wide DRP readiness.
