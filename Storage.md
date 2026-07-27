# Storage

s3node uses a layered storage architecture that separates blobs (raw bytes) from metadata (SQLite) and provides configurable encryption and lifecycle management.

## Architecture

```
ObjectStore          — Orchestrator: coordinates blob + metadata + encryption
  ├── BlobStore      — Filesystem: content-addressed blob files
  ├── MetadataStore  — SQLite: buckets, objects, uploads, config
  └── EncryptionManager — SSE-S3 / SSE-C key management
```

## BlobStore — Content-Addressed Files

### Layout

```
{dataDir}/
  data/
    aa/
      bb/
        blob-uuid    — actual object data
    ...
  tmp/
    temp-uuid         — in-progress uploads (same filesystem for atomic rename)
```

Two-level fanout (`data/<first2>/<second2>/`) keeps directory sizes manageable (max ~65k entries per leaf directory with 256×256 fanout).

### Blob Naming

Blob file names are **UUIDs**, completely decoupled from the object key. This eliminates by construction:
- Path traversal via `../` in keys
- Case-folding issues on case-insensitive filesystems
- 255-byte component limits
- Windows reserved names

### Write Path

```
1. Stream request body → tmp/<uuid> (via HashingStream for MD5/SHA256/CRC)
2. Validate Content-MD5, x-amz-content-sha256, checksum trailers
3. fsync the temp file
4. rename(tmp/<uuid>, data/aa/bb/<blob-uuid>)
5. fsync the parent directory (data/aa/bb/)
6. Commit metadata row
```

A crash between steps 4–5–6 leaves an orphan blob. This is safe — garbage collection sweeps orphans. The reverse order (metadata before blob) would produce metadata pointing at missing data, which is **not** safe.

### Read Path

```js
// Full object
const stream = blobStore.createReadStream(blobId)

// Range (seeks within the blob)
const stream = blobStore.createRangeStream(blobId, { start, end })

// Multipart manifest (virtual concatenation across parts)
const stream = blobStore.createRangeStream(manifest, { start, end })
```

## MetadataStore — SQLite

Tables:

| Table | Purpose |
|---|---|
| `buckets` | Bucket names, creation date |
| `bucket_config` | Keyed config blobs (versioning, policy, CORS, lifecycle, tagging, notification) |
| `objects` | Object metadata: key (BLOB), size, ETag, content-type, user metadata, checksums, encryption info, version info |
| `uploads` | In-progress multipart uploads |
| `upload_parts` | Individual part metadata for each upload |

### Key Ordering

Keys are stored as `BLOB` (not `TEXT`) so SQLite orders them by UTF-8 byte comparison. JavaScript string comparison uses UTF-16 code units, which disagrees with UTF-8 on surrogate pairs (emoji, extended CJK). Storing as `BLOB` delegates ordering to `memcmp`, matching S3's byte-order contract.

### Listing Queries

`ListObjectsV2` with a prefix is an ordered range scan:

```sql
SELECT * FROM objects
WHERE bucket = ?
  AND key >= ?
  AND key < ?
ORDER BY key
LIMIT ?
```

SQLite's B-tree index makes this `O(log n + k)` — a filesystem `readdir` over the full bucket would be `O(n)` and unordered.

## Multipart Storage

Each upload part is stored as its own blob. `CompleteMultipartUpload` writes a **manifest** — a list of `(blobId, offset, length)` entries — instead of concatenating data. This means:

- `Complete` is cheap: just a metadata write
- Range reads across part boundaries stream from multiple files sequentially
- No data is rewritten during completion
- Part re-uploads by `partNumber` (last-write-wins) are handled at manifest creation time
- Aborted uploads leave orphan blobs (garbage collected)

## ETags

- **Simple PUT**: `"<md5-hex>"` — MD5 of the entire object content
- **Multipart**: `"<md5-of-concatenated-part-md5s>-<part-count>"`

`rclone` and `aws s3 sync` validate ETags to determine if a file changed. An incorrect ETag causes infinite sync loops or silent data misidentification.

## Object Metadata

Every object stores:
- Content-Type, Content-Disposition, Content-Encoding, Content-Language, Cache-Control
- Content-MD5 (MD5 hex)
- ETag
- Size (bytes)
- Last-Modified timestamp
- User metadata (`x-amz-meta-*`)
- Storage class (always `STANDARD`)
- Checksums (CRC32, CRC32C, SHA1, SHA256 — stored when provided by the client)
- Encryption metadata (algorithm, key MD5 for SSE-C, wrapped key for SSE-S3)
- Version ID and delete marker status

## Versioning

When versioning is enabled:
- Every object write creates a new version with a unique `versionId`
- `DELETE` creates a delete marker (does not remove data)
- `DELETE ?versionId=<id>` permanently deletes a specific version
- `DELETE` on a delete marker removes it (restoring the previous version)
- `ListObjectsV2` hides delete markers and non-current versions
- `ListObjectVersions` shows all versions and delete markers
- Suspended versioning reuses the `null` version ID for subsequent writes

## Garbage Collection

Orphan blobs can arise from:
- Crash during write
- Overwrites (old blob remains)
- Deletes (blob removed)
- Multipart aborts (part blobs remain)

Blob reclamation happens eagerly on overwrite and delete. Multipart abort blobs are cleaned up immediately on abort or via lifecycle rules.

## Encryption

See [Advanced Features](Advanced-Features#encryption) for SSE-S3 and SSE-C.
