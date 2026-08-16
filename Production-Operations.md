# Production Operations

s3node v0.1.10 is conditionally suitable for controlled single-node workloads.
It is not a replicated or highly available object store. Use this runbook with
the [documented limits](Limits) before placing persistent data on it.

## Secure deployment baseline

- Run a supported Node.js release (22.13 or newer) as a dedicated unprivileged user.
- Keep the data directory owner-only (`0700`) and its files owner-readable only.
- Bind to loopback or a private interface and terminate TLS at a trusted reverse proxy.
- Configure stable credentials; CLI-generated credentials are ephemeral.
- Put the data directory on a local, durable filesystem that honors `fsync`.
- Do not place SQLite and blobs on a shared network filesystem to simulate HA.
- Scrape the admin console metrics and alert on dead notifications, low disk,
  WAL growth, GC failures, restarts, and latency.
- Store verified backups outside the host and perform regular restore drills.

The server relies on the filesystem for durability. RAID or filesystem-level
redundancy can reduce device risk, but it does not provide application-level
replication or automatic failover.

## Consistent backup and restore

The package installs `s3node-backup`. A backup holds a SQLite `BEGIN IMMEDIATE`
transaction, captures a standalone database snapshot, copies `master.key` and
the exact referenced blobs (including active multipart parts), and writes a
SHA-256 manifest.

```sh
s3node-backup backup \
  --source /srv/s3node/data \
  --destination /mnt/backups/s3node-2026-08-16

s3node-backup verify \
  --source /mnt/backups/s3node-2026-08-16

s3node-backup restore \
  --source /mnt/backups/s3node-2026-08-16 \
  --destination /srv/s3node/restored-data
```

The source and destination must be separate trees, and backup/restore
destinations must not already exist. Restore verifies every file checksum,
SQLite integrity, schema compatibility, blob references, and the manifest
before publishing the destination atomically.

For an embedded application, the same operations are exported as
`createBackup()`, `verifyBackup()`, and `restoreBackup()`.

### Backup availability trade-off

Reads continue during an online backup, but the SQLite write lock remains held
while referenced blobs are copied. On a large dataset, writers can exceed the
busy timeout and fail. Schedule a maintenance window for large backups, monitor
write errors, and prefer filesystem snapshots only when the target filesystem
provides a tested, atomic snapshot of both SQLite and the blob tree.

### Restore drill

1. Run `verify` on the off-host backup.
2. Restore into a new empty path.
3. Start s3node on the restored path with the same external credentials.
4. Run `PRAGMA integrity_check`, list buckets/versions/uploads, and compare a
   sample of encrypted and unencrypted objects byte-for-byte.
5. Record the backup size, duration, restore time, and tested recovery point.

Never restore `metadata.sqlite` without its matching `master.key` and blobs.

## Crash and power-loss validation

`npm test` includes child-process `SIGKILL` tests at blob publication, metadata
commit, migration, multipart, and garbage-collection boundaries. The fault
hooks are inert unless an explicit test-only environment variable is present.

These tests prove recovery from process termination on the tested local
filesystem. They do not prove that a storage controller, drive cache, or remote
filesystem honors `fsync`. Run destructive power-cut tests on the production
hardware/filesystem before using s3node for irreplaceable data.

## Soak and load harness

The soak runner mixes concurrent PUT/GET/compare/delete cycles, multipart
uploads, lifecycle expiration, and garbage collection while sampling heap,
RSS, active resources, WAL size, and free disk space.

```sh
npm run test:soak
npm run test:soak:smoke
node tools/soak.mjs --duration-seconds 21600 --concurrency 8 --keep
```

The ten-second smoke is a CI regression check. Use at least six hours with
representative object sizes, concurrency, capacity, and the target filesystem
before production acceptance.

## Client interoperability matrix

The AWS SDK v3 suite covers the supported API directly. The external matrix
drives AWS CLI, Python+boto3, and rclone and compares downloaded bytes.

```sh
npm run test:interop
npm run test:interop:matrix
node test/interop/client-matrix.mjs --require aws-cli,boto3,rclone
```

Without `--require`, unavailable clients are reported as skips. CI installs and
requires all three external clients, so absence or incompatibility is blocking.

## Metrics and alerts

Enable the admin console and scrape its unauthenticated `/metrics` endpoint from
a trusted monitoring network.

| Metric | Operational use |
|--------|-----------------|
| `s3node_notification_queue_messages{status="dead"}` | dead notification detection |
| `s3node_sqlite_wal_bytes` | WAL growth or stalled checkpoints |
| `s3node_storage_free_bytes`, `s3node_storage_total_bytes` | capacity alerts |
| `s3node_gc_runs_total{result="error"}` | GC failures |
| `s3node_gc_last_success_timestamp_seconds` | missing/stale successful GC |
| `s3node_process_start_time_seconds` | restart detection |
| `s3node_http_request_duration_seconds` | request latency by S3 action |

Starter PromQL checks (tune thresholds to the workload):

```promql
s3node_notification_queue_messages{status="dead"} > 0
s3node_storage_free_bytes / s3node_storage_total_bytes < 0.10
s3node_sqlite_wal_bytes > 1073741824
increase(s3node_gc_runs_total{result="error"}[15m]) > 0
absent(s3node_gc_last_success_timestamp_seconds)
  or (time() - s3node_gc_last_success_timestamp_seconds > 86400)
changes(s3node_process_start_time_seconds[15m]) > 2
histogram_quantile(0.99,
  sum by (le, action) (rate(s3node_http_request_duration_seconds_bucket[5m]))) > 0.5
```

Metrics are process-local. In CLI cluster mode the console belongs to worker 1,
so HTTP totals and p99 are not cluster aggregates. SQLite, queue, disk, and WAL
gauges still describe the shared data directory.

## Production acceptance boundary

Controlled single-node use requires green tests, a target-filesystem soak,
verified off-host backup/restore, monitored capacity, TLS, stable credentials,
and a documented recovery objective. For high availability, multi-node
replication, erasure coding, or irreplaceable mission-critical data, use a
mature replicated object store.
