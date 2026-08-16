# Authenticated Content Encryption Design

This is a proposed v2 on-disk format. It is not implemented in s3node v0.1.10.

## Current boundary

Object data is encrypted with AES-256-CTR so arbitrary byte ranges can start at
the enclosing 16-byte block. CTR detects neither malicious ciphertext changes
nor latent storage corruption. ETags and stored upload checksums are not checked
on every read and are not cryptographic authentication tags.

## Proposed format

Use independently authenticated fixed-size chunks, with a format version in
object metadata:

- Generate one random 256-bit data key per object and wrap it with the SSE-S3
  master key using AES-256-GCM.
- Split plaintext into 1 MiB chunks. Encrypt each chunk with AES-256-GCM using a
  unique nonce derived from a random 96-bit object nonce plus the chunk index.
- Bind immutable associated data: format version, bucket/key identity hash,
  version ID, total plaintext size, chunk index, and chunk plaintext length.
- Store each chunk as ciphertext followed by its 16-byte tag, or use a compact
  tag table alongside the blob. Multipart parts use a disjoint nonce domain.
- Expand a Range read to the covering chunks, authenticate every complete chunk,
  and trim the leading/trailing plaintext only after authentication succeeds.

The nonce construction must be specified byte-for-byte and tested at maximum
object, chunk, and part counts. Random-nonce-plus-index is preferable to an
unreviewed hash construction.

## Trade-offs and migration

- Storage overhead is 16 bytes per chunk (about 0.0015% at 1 MiB), plus metadata.
- Small Range reads perform up to roughly 1 MiB of I/O and authentication.
- Existing CTR objects need a format marker and remain readable during migration.
- Migration must write and verify a new authenticated blob, then swap metadata
  transactionally. In-place conversion is unsafe.
- Copy and multipart completion must authenticate input before publishing output.
- SSE-C should derive distinct encryption and nonce keys from the customer key.

This is a large effort: it needs a reviewed format specification, streaming and
Range implementation, migration tooling, crash tests, backward compatibility,
and performance qualification. Treat it as a new on-disk format release, not a
cipher substitution.

## Availability recommendation

s3node should remain explicitly single-node. Multi-node replication would need
consensus for metadata, content placement and repair, quorum semantics,
split-brain prevention, version/delete-marker convergence, rebalancing, and a
new backup model. Local cluster workers improve CPU utilization but do not add
availability.

For mission-critical data, use a mature replicated object store. A future
distributed s3node would be a separate architecture, not an extension of SQLite
WAL on a shared network filesystem.

## S3 surface priorities

1. Bucket default encryption (`?encryption`) for provisioning and compliance tools.
2. Public Access Block and Ownership Controls for modern client compatibility.
3. Restricted owner/full-control ACL compatibility for legacy tools.
4. Restore only after a real archival storage class exists.
5. Replication configuration only with a real replication engine.

Inventory, analytics, select, website hosting, acceleration, request payment,
and intelligent tiering remain lower priority for an embedded single-node server.
