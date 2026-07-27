# Development

## Running Tests

```bash
# Unit + HTTP integration (153 tests, no network needed)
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
node --experimental-test-coverage --test test/*.test.js
```

## Project Structure

```
s3node/
  src/              — Source code
    index.js        — Public API
    server.js       — HTTP server
    router.js       — Request routing
    http.js         — HTTP utilities
    errors.js       — S3 error codes
    xml.js          — XML serializer/parser
    auth/           — SigV4, credentials, chunked encoding
    storage/        — ObjectStore, BlobStore, MetadataStore
    features/       — CORS, encryption, lifecycle, notifications, policies, tagging, POST
    handlers/       — Request handlers
    util/           — CRC, hashing, byte ordering
  test/             — Tests
    helpers/        — Test utilities
    interop/        — AWS SDK interop
  bin/              — CLI entry point
  docs/             — Documentation
```

## Linting & Formatting

The project uses standard Node.js conventions. No external linter or formatter is required by the test suite.
