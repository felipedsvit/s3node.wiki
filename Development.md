# Development

## Building

The source is TypeScript. The tests run against the compiled output in `dist/`,
so a build has to happen first — `pretest` does it for you.

```bash
npm run build       # tsc -> dist/
npm run build:watch # rebuild on change
npm run typecheck   # tsc --noEmit, no output written
npm run clean       # rm -rf dist
```

> Node cannot resolve a `.js` import specifier to a `.ts` file. Running the test
> files straight off `src/` with `--experimental-strip-types` therefore fails at
> module resolution — build first and run `dist/`.

## Running Tests

```bash
# Unit + HTTP integration (301 tests, no network needed). Builds first.
npm test

# Watch mode (re-runs on file changes)
npm run test:watch

# Interoperability with real @aws-sdk/client-s3
npm run test:interop
```

### Test Structure

| File | Type | Coverage |
|---|---|---|
| `test/api.test.js` | HTTP integration | Auth, buckets, objects, multipart, errors, bulk delete, XXE rejection |
| `test/sigv4.test.js` | Unit | URI encoding, canonical query string, known-answer vectors (AWS docs), key caching |
| `test/chunked.test.js` | Unit | aws-chunked encode/decode, signature chain, tampering, trailers |
| `test/storage.test.js` | Unit | Bucket/object CRUD, ranges, byte ordering, prefix listing, multipart assembly |
| `test/encryption.test.js` | Unit + Integration | SSE-S3 round-trip, SSE-C, counter arithmetic, multipart with encryption |
| `test/features.test.js` | Integration | CORS, tagging, lifecycle, notifications |
| `test/policy.test.js` | Unit + Integration | Policy evaluation, conditions, HTTP enforcement |
| `test/post-upload.test.js` | Unit + Integration | Form parsing, POST upload, policy verification |
| `test/versioning.test.js` | Integration | Enable/suspend, versions, delete markers, pagination |
| `test/util.test.js` | Unit | CRC32/C, byte ordering, HashingStream, multipart ETag, range parsing |
| `test/xml.test.js` | Unit | Serialization, parsing, XXE rejection |
| `test/router.test.js` | Unit | Sub-resource dispatch, resource ARNs, self-authenticating routes |
| `test/upload-part-copy.test.js` | Integration | UploadPartCopy, ranges, mixed copied/uploaded parts |
| `test/object-lock.test.js` | Unit + Integration | Retention precedence, legal holds, governance bypass |
| `test/console.test.js` | Integration | Console auth, CSP, bucket/object API |
| `test/cluster.test.js` | Integration | Spawns a real multi-worker process and shares state across it |

### Test Helpers

- `test/helpers/harness.js` — `startServer()` creates a temp-directory server with two credential pairs
- `test/helpers/client.js` — `TestClient`: minimal SigV4-signing HTTP client supporting all 4 payload modes

## Interoperability Suite

`npm run test:interop` drives the real `@aws-sdk/client-s3` v3.1095.0 against an in-process server. It exercises:

- CreateBucket, ListBuckets, HeadBucket
- PutObject (with default CRC32 trailer, explicit CRC32/SHA256)
- GetObject (full + range), HeadObject
- Special character keys
- ListObjectsV2 (delimiter + pagination), ListObjects V1
- CopyObject
- MultipartUpload via `@aws-sdk/lib-storage` (12 MiB in 5 MiB parts)
- Cross-part range reads
- Presigned GET/PUT URLs
- UploadPartCopy across ranges of another object
- Object Lock retention, legal holds and the governance bypass
- SDK typed errors (NoSuchKey, NoSuchBucket)
- DeleteObjects, DeleteBucket

### Why Interop Matters

The AWS SDK builds the requests. Testing with the real SDK catches protocol divergences that your own signing code might agree with accidentally. This is the most valuable compatibility signal in the project.

The `@aws-sdk/client-s3` >= v3.729.0 sends CRC32 checksums in trailers by default. This broke Cloudflare R2 and several other S3-compatible services — making interop testing essential.

## SigV4 Debugging

Use `aws --debug` to troubleshoot signature failures:

```bash
aws --debug --endpoint-url http://localhost:9000 s3 ls 2>&1 | grep -E '(CanonicalRequest|StringToSign)'
```

The server logs (when configured) emit the same `canonicalRequest` and `stringToSign` values. Diff the two outputs to find the discrepancy:

```bash
# Server-side (if using --quiet is off):
# Each error log entry contains canonicalRequest and stringToSign

# Client-side:
aws --debug --endpoint-url http://localhost:9000 s3 ls 2>&1
```

Common mismatches:
- URI encoding: S3 encodes the canonical URI once, not twice; space is `%20`, never `+`
- Header order: Signed headers must be sorted
- Payload hash: `UNSIGNED-PAYLOAD` vs SHA-256 hex
- `Host` header mismatch (especially behind proxies)

## Code Coverage

Run tests with coverage:

```bash
npm run build && node --experimental-test-coverage --test test/*.test.js
```

Coverage is reported against `dist/`, since that is what the tests import.

## Project Structure

```
s3node/
  src/              — TypeScript source
    index.ts        — Public API
    server.ts       — HTTP server
    router.ts       — Request routing
    http.ts         — HTTP utilities
    errors.ts       — S3 error codes
    xml.ts          — XML serializer/parser
    auth/           — SigV4, credentials, chunked encoding
    storage/        — ObjectStore facade + Bucket/Object/Multipart services
    cluster.ts      — Multi-core supervision
    console/        — Admin console (separate listener)
    features/       — CORS, encryption, lifecycle, notifications, policies, tagging, POST
    handlers/       — Request handlers
    util/           — CRC, hashing, byte ordering
  dist/             — Compiled output (generated; what tests and consumers load)
  test/             — Tests, plain JavaScript, importing from dist/
    helpers/        — Test utilities
    interop/        — AWS SDK interop
  bin/              — CLI entry point
  docs/             — Documentation
  tsconfig.json     — strict, NodeNext, ES2022
```

## Linting & Formatting

The project uses standard Node.js conventions. No external linter or formatter is
required by the test suite — `npm run typecheck` is the gate.

`tsconfig.json` runs `strict` with `noImplicitOverride`. New code should avoid
`as unknown as`: the only casts left in the tree are the SQLite row mapping in
`storage/metadata.ts`, where the driver returns untyped rows. Everywhere else,
declare the minimal interface the consumer actually needs — see
`LifecycleTarget` in `features/lifecycle.ts` or `NotificationConfigSource` in
`features/notifications.ts`.
