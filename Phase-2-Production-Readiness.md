# Phase 2 Production Readiness

Validation date: 2026-08-16. Version: v0.1.10. Validated commit:
[`c2758b2`](https://github.com/felipedsvit/s3node/commit/c2758b20f3ec4b8eb40c3d13f02c4abb4c8c38f3).

## Verdict

**Controlled single-node workloads: conditionally ready.** The candidate passes
both supported-runtime suites, AWS SDK and external-client interoperability,
process-crash recovery, a manifest-verified backup/restore drill, and a short
mixed-workload soak. Blob publication, SQLite migration, Object Lock, and
authorization invariants remain covered by regression tests.

This verdict requires the [Production Operations](Production-Operations)
baseline: TLS termination, stable credentials, owner-only data-directory
permissions, durable local storage, verified off-host backups, monitoring, and
target-environment acceptance tests.

**Irreplaceable or mission-critical data: not ready.** Physical power-loss
testing, a long soak on the target filesystem, authenticated ciphertext, and
high availability remain outside the validated boundary. Local cluster mode is
multi-process, not multi-node replication.

Confidence is high for tested process-crash and local-filesystem invariants,
medium for prolonged operation, and low for host/device failure or HA claims.

## Re-executed evidence

| Check | v0.1.10 result |
|-------|---------------|
| TypeScript typecheck/build | passed |
| Node.js 24.18.0 test suite | 419/419, 73 suites, 0 failures |
| Node.js 22.13.0 test suite | 419/419, 73 suites, 0 failures |
| AWS SDK v3 interoperability | 25/25 |
| External client matrix | AWS CLI, boto3, and rclone passed; 0 skips |
| Backup/restore drill | versions, multipart state, blobs, and `master.key` restored byte-identically |
| Crash recovery | 12 `SIGKILL` publication/migration/GC boundaries passed |
| npm audit | 0 vulnerabilities |
| npm package dry run | v0.1.10 package built successfully |
| Node 22 informational CLI | `s3node --version` returned `0.1.10` with empty stderr |
| GitHub Actions CI | Node 22/24 quality gates and the external-client/soak job passed |

### Ten-second soak smoke

- 5,311 PUT/GET/compare/delete cycles;
- 1,545 multipart cycles;
- 658 lifecycle expirations and 9 garbage-collection runs;
- zero errors and `PRAGMA integrity_check=ok`;
- maximum/final WAL size: 4,152,992 bytes;
- maximum active resources: 9, final active resources: 3.

Five consecutive post-fix smokes completed with zero errors. This remains a
regression smoke, not the recommended six-hour qualification on production
hardware.

## Findings

No Critical or High finding was identified in Phase 2.

| ID | Severity | State | Finding |
|----|----------|-------|---------|
| R2-01 | Low | Fixed | Eager imports loaded `node:sqlite` on informational CLI paths; lazy imports now keep `--version` warning-free on Node 22.13. |
| R2-02 | Medium | Documented | Online backup holds a SQLite write lock while blobs are copied; large backups can make writers exceed the busy timeout. |
| R2-03 | Medium | Documented | Metrics are per process; CLI cluster HTTP totals/p99 represent worker 1 rather than a cluster aggregate. |
| R2-04 | Medium | Open | `SIGKILL` does not validate a device/controller that violates `fsync`; destructive target-hardware testing remains required. |
| R2-05 | Info | Confirmed | AWS CLI, boto3, rclone, and AWS SDK v3 all passed byte-identical round trips. |
| R2-06 | Medium | Fixed | GC formerly read metadata references before walking files, so a later-published blob could be misclassified; it now snapshots visible files first and has a deterministic race regression. |

## Phase 1 confirmation

The fourteen Phase 1 areas remain covered and passed: blob reservation/GC,
atomic SSE-S3 key creation, Object Lock atomicity, copy-source authorization,
bulk-delete authorization, multi-connection metadata consistency, transactional
migrations, POST policy enforcement, notification retry/SSRF behavior, log
redaction, operational limits/timeouts, cluster supervision, package/runtime
metadata, and multipart parser listener cleanup.

## Delivered roadmap

### P0 implementation

- Test-only, inert-by-default fault injection with 12 real child-process kills.
- Consistent backup/verify/restore API and `s3node-backup` executable.
- Owner-only data-directory creation and a complete deployment/restore runbook.

### P1 implementation

- Mixed-workload soak runner with process, WAL, filesystem, lifecycle, and GC sampling.
- Required AWS CLI/boto3/rclone CI matrix alongside AWS SDK coverage.
- Operational Prometheus gauges/counters for dead letters, WAL, disk, GC, process starts, and latency.

### P2 analysis

- [Authenticated Content Encryption Design](Authenticated-Content-Encryption-Design)
  proposes 1 MiB independently authenticated chunks, migration by transactional
  rewrite, and verification before Range plaintext is released.
- Remain single-node; a distributed implementation requires a separate consensus,
  placement, repair, and quorum architecture.
- Prioritize bucket default encryption, Public Access Block/Ownership Controls,
  and restricted ACL compatibility before lower-demand S3 surfaces.

## Remaining risks and go-live gates

1. Run physical power-cut tests on the target storage stack.
2. Complete a six-hour or longer representative soak with capacity pressure.
3. Test an off-host backup restore and record recovery time/objectives.
4. Accept or mitigate the AES-256-CTR content-integrity boundary.
5. Do not claim high availability; there is no replication, erasure coding, or failover.
6. Schedule large backups to avoid prolonged write-lock contention.
7. Treat cluster HTTP metrics as partial until per-worker scraping or aggregation exists.
8. Terminate TLS correctly; the server and admin console remain HTTP-only.

With those environmental gates, the implemented P0/P1 work is complete for the
controlled single-node scope. It does not change the mission-critical verdict.
