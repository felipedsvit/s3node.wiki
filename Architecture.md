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

The source is TypeScript, compiled to `dist/` and published with declaration files.

```
src/
  index.ts       — Public API barrel
  server.ts      — S3NodeServer (HTTP lifecycle, auth, routing)
  router.ts      — resolveRoute(): sub-resource dispatch tree
  http.ts        — Context, body parsing, response helpers, ranges, preconditions
  errors.ts      — S3Error with ~45 error codes
  xml.ts         — Custom XML serializer + parser (XXE-safe)

  auth/
    credentials.ts  — CredentialStore + generateCredential()
    sigv4.ts        — Full SigV4 implementation
    chunked.ts      — aws-chunked decoder (Transform stream)

  storage/
    store.ts        — ObjectStore: facade over the three services below
    buckets.ts      — BucketService: buckets and their config documents
    objects.ts      — ObjectService: reads, writes, versioning, ranges, tags
    multipart.ts    — MultipartService: upload lifecycle
    context.ts      — StoreContext: the shared dependency bundle
    types.ts        — Input/result shapes at the service boundary
    parts.ts        — sliceParts(): the multipart range walk
    metadata.ts     — MetadataStore: SQLite schema (5 tables)
    blobs.ts        — BlobStore: content-addressed file storage

  features/
    cors.ts         — CORS configuration and header handling
    encryption.ts   — SSE-S3 / SSE-C encryption manager
    lifecycle.ts    — Lifecycle rule engine
    notifications.ts — Webhook event dispatcher
    policy.ts       — Bucket policy evaluation engine
    postpolicy.ts   — Browser POST upload policy verification
    tagging.ts      — Object/bucket tag management
    formdata.ts     — Streaming multipart/form-data parser
```

## Storage Layer

`ObjectStore` is a facade. The work is split across three services that share one
dependency bundle:

```
ObjectStore
  ├─ BucketService     buckets, per-bucket config documents
  ├─ ObjectService     put/get/copy/delete, versioning, ranged reads, tags
  └─ MultipartService  create, upload part, complete, abort
```

Each service takes a `StoreContext` — `metadata`, `blobs`, `encryption`, plus the
size and concurrency limits — already constructed. Nothing is nullable and nothing
is looked up lazily, so the services carry no null checks over their collaborators.

`ObjectStore.open({ dataDir })` builds the context from a directory. Passing your
own lets you substitute a collaborator:

```ts
import { ObjectStore, BlobStore, MetadataStore, EncryptionManager } from '@felipedsvit/s3node'

const store = new ObjectStore({
  metadata: new MetadataStore(':memory:'),
  blobs,
  encryption: new EncryptionManager(masterKey),
  region: 'us-east-1',
  minPartSize: 5 * 1024 * 1024,
  maxObjectSize: 5 * 1024 ** 4,
  maxConcurrentUploads: 1000,
})
```

The three services are also reachable directly as `store.buckets`, `store.objects`
and `store.multipart`.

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

`sliceParts()` performs that walk — clipping the parts that straddle the range edges — and is shared by the plaintext and the encrypted reader, so the two cannot drift apart.

### 6. XXE-Safe XML

A custom recursive-descent parser rejects DOCTYPE, CDATA, and entity declarations by construction. Stronger than configuring a third-party parser to disable them.

### 7. Zero Runtime Dependencies

Only built-in modules: `node:http`, `node:sqlite`, `node:crypto`, `node:stream`, `node:fs`, `node:path`. CRC32/CRC32C are implemented in-tree with lookup tables.

## Cluster Mode

Workers are independent servers, not request handlers behind a dispatcher. Each
binds the same port with `SO_REUSEPORT`, so the kernel load-balances and no
primary sits in the data path.

The issue that requested this listed three ways to handle metadata contention:
an RPC layer to a single metadata worker, a writer lease over WAL, or swapping
SQLite for a lock-free engine. The choice here is the second, and it needed
almost no code: SQLite already ran in WAL with `busy_timeout`, which lets readers
proceed while one writer commits and makes a blocked writer wait rather than
fail. Crucially it keeps `MetadataStore` synchronous — RPC would have forced
every metadata call to become async, and a different engine would have cost the
zero-dependency guarantee.

**The honest limit:** writes serialise across the whole cluster. Workers scale
request handling, hashing and encryption; they do not scale the metadata write
rate.

Worker 1 additionally owns the lifecycle sweep and the console, since neither
tolerates being run by every worker at once. A replacement worker inherits the
slot number of the one it replaced, so that ownership is never lost.

## Object Lock

Retention and legal holds live on the object row, so they are per *version* —
which is why a versioned bucket is required. The precedence, in order:

1. a **legal hold** blocks deletion unconditionally
2. **COMPLIANCE** blocks until the retain-until date, with no override
3. **GOVERNANCE** blocks, but yields to `x-amz-bypass-governance-retention`

Locks guard the destruction of a version. Writing a delete marker over a locked
object stays legal, because it hides the object without losing the bytes. The
same guard applies to deletes in an unversioned bucket, where a `DELETE` really
does destroy the only copy.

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
