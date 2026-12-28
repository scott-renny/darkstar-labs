# DARKSTAR SYSTEMS security maintenance closeout — December 27–28, 2026

Scope: owner-executed maintenance on three operational systems. Scoped technical acceptance, not independent audit or estate-wide compliance. This is an engineering checkpoint, not an additional completed reference lab.

| System | Scoped outcome | Authoritative record |
|---|---|---|
| MAIN-01 | Selective intrusion prevention with controlled positive/benign checks, reboot and central attribution | [MAIN-01](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/operations/selective-ips-acceptance-2026-12-27.md) |
| Atlas v1 | Selective prevention and central Linux/Windows event correlation; platform healthy | [Atlas](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-selective-ips-2026-12-27.md) |
| LT-01 | Native Windows firewall telemetry, Defender correlation, ASR audit configuration, retention and reboot/collection checks | [LT-01](https://github.com/scott-renny/darkstar-lt-01/blob/main/docs/security-hardening-2026-12-28.md) |

The engineering decision was to validate narrowly defined security behavior instead of treating installed software or a running service as proof of protection. Three controlled Linux prevention events were matched centrally. Windows selected firewall records matched 2/2 before reboot and 8/8 afterward; initial observed forwarding reduction was 98.4%. All seven ASR configuration changes matched centrally, but runtime ASR enforcement is not accepted. Three fresh firewall events followed the final collection adjustment without observed historical replay.

## Open assurance work

- ASR observation review after at least seven days, extend for representative workloads; separate authorization before blocking.
- Final Windows collector revision at next scheduled reboot; prolonged outages and rotation recovery.
- Central retention expiry, ongoing maintenance and independent recoverable backups.
- Broader traffic coverage, endpoint effectiveness and formal governance assurance.

Actual system records own configuration and acceptance details. The private GRC register owns residual risks and control traceability. No lab count or formal control status is changed. Atlas v1 remains maintained until successor acceptance. Published records are sanitized; no raw production data is published.
