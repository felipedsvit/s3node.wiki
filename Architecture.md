# Architecture

s3node is designed around a few foundational decisions that shape everything else.

## Scope: Single Node + Embeddable

A real S3 endpoint for one node that also runs in-process via `npm i`. No erasure coding (infeasible in JS/WASM), no multi-node replication. Durability is delegated to RAID/ZFS underneath. This is a deliberate scope: it is exactly where Node.js loses to Go/Rust.

## HTTP Layer

Uses bare `node:http` with a custom router. S3 routing is atypical — sub-resources come from the query string (`?uploads`, `?versioning`, `?policy`, etc.), which fits poorly in conventional routers.

- **Never buffer request bodies** — `req` is a stream that goes directly to disk.
- **`Expect: 100-continue`** — the server authenticates before inviting the body, so an unauthorized client is rejected early.

```
createContext() → resolveRoute() → verifyRequest() (SigV4)
  → authorize (bucket policy) → apply CORS → execute handler
```

## Module Structure

```
src/
  index.js       — Public API barrel
  server.js      — S3NodeServer (HTTP lifecycle, auth, routing)
  router.js      — resolveRoute(): sub-resource dispatch tree
  http.js        — Context, body parsing, response helpers, ranges, preconditions
  errors.js      — S3Error with ~45 error codes
  xml.js         — Custom XML serializer + parser (XXE-safe)

  auth/
    credentials.js  — CredentialStore + generateCredential()
    sigv4.js        — Full SigV4 implementation
    chunked.js      — aws-chunked decoder (Transform stream)

  storage/
    store.js        — ObjectStore: orchestrates blobs + metadata + encryption
    metadata.js     — MetadataStore: SQLite schema (5 tables)
    blobs.js        — BlobStore: content-addressed file storage

  features/
    cors.js         — CORS configuration and header handling
    encryption.js   — SSE-S3 / SSE-C encryption manager
    lifecycle.js    — Lifecycle rule engine
    notifications.js — Webhook event dispatcher
    policy.js       — Bucket policy evaluation engine
    postpolicy.js   — Browser POST upload policy verification
    tagging.js      — Object/bucket tag management
    formdata.js     — Streaming multipart/form-data parser
```

## Key Design Decisions

### 1. `aws-chunked` Decoding

The aws-cli does not send object bytes raw — it frames them with per-chunk signatures:

```
<hex-size>;chunk-signature=<sig>\r\n<data>\r\n...
```

A server that writes the body straight to disk stores the framing too, silently corrupting every CLI upload. `ChunkedDecoder` strips the framing and verifies the signature chain.

### 2. Content-Addressed Blobs

Blob names are UUIDs, decoupled from object keys. A key containing `../` can never be a path traversal — entire class of attack eliminated by construction.

Blobs are stored at `data/<aa>/<bb>/<blobId>` (two-level fanout, 256×256 directories). This avoids:
- Path traversal via `../` in keys
- Case-folding issues on macOS/Windows
- 255-byte component limits
- Windows reserved names

### 3. Metadata in SQLite

`ListObjectsV2` with a prefix is an ordered range scan. SQLite's B-tree index makes it `O(log n + k)`; a filesystem `readdir` over the bucket would be `O(n)` and unordered.

Keys are stored as `BLOB` so SQLite orders them by UTF-8 bytes. JavaScript string comparison uses UTF-16 code units and disagrees on surrogate pairs.

### 4. Durable Write Ordering

```
1. Stream body to tmp/<uuid> (same filesystem as target)
2. Compute hashes (MD5, SHA256, CRC32/C) in one pass
3. Validate Content-MD5, x-amz-content-sha256, checksum trailers
4. fsync the temp file
5. rename() tmp → blob path
6. fsync the parent directory
7. Commit metadata row to SQLite
```

A crash between steps 5–6–7 leaves an orphan blob (harmless, garbage-collected). Reversing the order would produce metadata pointing at missing data.

### 5. Multipart Manifests

`CompleteMultipartUpload` writes a **manifest** (list of part blobIds) instead of concatenating data. This makes `Complete` cheap and preserves efficient range reads. Range reads iterate over the manifest, streaming from each part as needed.

### 6. XXE-Safe XML

A custom recursive-descent parser rejects DOCTYPE, CDATA, and entity declarations by construction. Stronger than configuring a third-party parser to disable them.

### 7. Zero Runtime Dependencies

Only built-in modules: `node:http`, `node:sqlite`, `node:crypto`, `node:stream`, `node:fs`, `node:path`. CRC32/CRC32C are implemented in-tree with lookup tables.

## SigV4

Signing key derivation chain:

```
kDate    = HMAC("AWS4" + secret, yyyymmdd)
kRegion  = HMAC(kDate, region)
kService = HMAC(kRegion, "s3")
kSigning = HMAC(kService, "aws4_request")
```

`kSigning` changes only daily — cached by `(accessKey, date, region)`.

Four payload modes:
- **Literal SHA-256** — the body hash is known upfront
- **UNSIGNED-PAYLOAD** — presigned URLs, no body hash
- **STREAMING-AWS4-HMAC-SHA256-PAYLOAD** — per-chunk signed
- **STREAMING-UNSIGNED-PAYLOAD-TRAILER** — unsigned chunks, checksum in trailer (sent by `@aws-sdk/client-s3` >= v3.729.0)

## Security

- **Path traversal** — eliminated by content-addressed blobs
- **XXE + billion-laughs** — custom parser rejects DTD by construction
- **Batch limits** — `DeleteObjects` max 1000 keys enforced server-side
- **Signature comparison** — `crypto.timingSafeEqual`, never `===`
- **Replay window** — 15-minute clock skew rejection; presigned URLs max 7 days
- **Credentials at rest** — SigV4 requires plaintext secret keys; encrypted with master key on disk, never logged
- **Resource limits** — max-keys capped, body size limited, part count constrained
