# Disaster recovery pilot — existing GRC-04–08

**Status:** planned, not executed. This integrates existing reference exercises, not a new lab ID or platform. Operational policies, data classes, physical placement, credentials and private procedure details belong in DARKSTAR-GRC. No purchase, deployment, live assessment or destructive production action is authorized.

## Objective and scope

Use a disposable Linux/Windows test environment, synthetic data and independent test repository locations to validate the selected Restic and rest-server candidate approach before any real backup. Use reviewed, supported, pinned release and verified package source. An isolated test receiver is optional for the first local restore exercise; it is required before remote repository acceptance. Keep all test repository paths, accounts and network interfaces separate from any live backups. Existing working system tools are not reconfigured.

| Existing lab | Exercise | Acceptance evidence |
|---|---|---|
| GRC-04 | Model recovery scope, dependency order and capacity; calculate RPO/RTO for sample timestamps | State simulated assumptions, measured transfer/restore throughput and uncertainty separately; record any missed targets |
| GRC-05 | Encrypted versioned synthetic file backup and independent restoration | Hash manifest of synthetic originals; snapshot records; restore earlier and later snapshots to separate empty test directories; compare content, permissions where supported and representative application usability |
| GRC-06 | Integrity, mount and append-only checks | Repository metadata/data verification; test missing destination guard fails safely; authorized backup and restore pass; unauthorized peer, overwrite and deletion denied in isolated disposable repository; no unexpected writes to OS disk |
| GRC-07 | Tabletop loss of primary and recovery ordering | Retrieve runbook and independent protected test credentials; re-create clean test environment, restore representative state and dependencies without relying on production services; record start/end and simulated limitations |
| GRC-08 | Independent credential custody | Test separate dummy backup and administration identities, independent recovery material access, denial of source-client maintenance authority; no real keys or personal data in evidence |

Related: INF-02/06 for encrypted recovery and representative Nextcloud restore, AUTO-06/07 for app-consistent state recovery and read-only verification, CLD-16 for disaster recovery concepts, DS-06 for redesigned implementation. Reuse the evidence rather than counting overlapping tests twice.

## Procedure

1. Read [Restic backup](https://restic.readthedocs.io/en/stable/040_backup.html), [repository check guidance](https://restic.readthedocs.io/en/stable/045_working_with_repos.html), [restore guidance](https://restic.readthedocs.io/en/stable/050_restore.html), [retention considerations](https://restic.readthedocs.io/en/stable/060_forget.html) and [rest-server](https://github.com/restic/rest-server). Document installed versions and verified license/source.
2. Create a clearly named disposable fixture and compute a SHA-256 manifest. Use two separated test repositories and unique dummy encryption secrets. Initialize only empty test destinations; never reuse an existing production repository. Back up, modify one fixture and add another, back up again, list both snapshots and verify integrity. Record elapsed time, actual bytes and result; repeat on native Windows where applicable, including separately approved VSS/permissions tests.
3. Restore each selected snapshot to its own new empty test directory. Verify expected manifest and absence of files not in that snapshot. Exercise a representative consistent disposable database/app export and restoration; a file snapshot alone does not prove app consistency.
4. In the isolated test receiver, establish authenticated TLS and append-only ingest with independent maintenance identity. Use only disposable data and scoped test accounts. Verify the normal backup client cannot remove/overwrite prior snapshots, unauthenticated/unauthorized requests fail, and expected restore remains possible. Simulate a missing mount or mismatched volume; observe failure before any write to incorrect storage. Model full storage, stale job, interrupted network and rejected credentials; missing evidence never passes. Preserve logs without secrets.
5. Evaluate a time-window retention policy on the test repository by dry-run inspection only. Include out-of-order or unexpected snapshots in the test design; verify selection will preserve known-good restore points. Do not perform actual deletion or prune in live storage.
6. Simulate primary/identity loss and restore a known-good synthetic version using independently stored dummy recovery instructions. Log recovery start/end, backup data consistency time, allowed and denied access, exact version tested, evidence and failures. Record actual observed loss/time and compare against the scoped target; a lab result does not establish production RPO/RTO.
7. Clean up only named disposable resources after confirming the test result. Record remaining limitations and obtain separate implementation approval in the owning repository/GRC. Never expose private data, repository paths, credentials, network addresses or real recovery materials in a public evidence commit.

## Outcome criteria

- All required synthetic content restored and verified, with app-consistent recovery where tested.
- Missing/incorrect storage does not silently create a misleading backup.
- Append-only test client cannot remove previous valid snapshots; admin privilege is segregated.
- Recovery material is accessible independently and unauthorized access is denied.
- Coverage, elapsed time, recovery point and limits are recorded. Production control effectiveness, actual disaster recovery readiness and all live implementation remain pending.

Use the [engineering workstreams](engineering-workstreams.md) and [roadmap](../ROADMAP.md). No new test result is claimed by this procedure.

December 22 operational checkpoint: temporary rollback artifacts were retired following scoped Atlas acceptance. Historical on-host recovery archives remain, but are not independent backup evidence. Prioritize the planned pilot and measured application-consistent restore; this maintenance did not complete GRC-04–08. [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md).
