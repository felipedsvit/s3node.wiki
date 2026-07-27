# Authentication

s3node implements **AWS Signature Version 4 (SigV4)** — the standard authentication protocol for S3. Both header-based and query-string (presigned URL) authentication are supported.

## How It Works

Every request (except anonymous) carries a signature computed from:

1. The request parameters (method, path, headers, query)
2. A signing key derived from the secret access key
3. The current timestamp

The server recomputes the signature and compares it using `crypto.timingSafeEqual`.

## Credential Store

```js
import { CredentialStore, generateCredential } from '@felipedsvit/s3node'

// Manual
const store = new CredentialStore([
  { accessKeyId: 'AKID001', secretAccessKey: 'very-secret' },
])

// Generate random
const cred = generateCredential()
store.add(cred)
```

Credentials must be provided at server creation time. There is no runtime API to add or remove credentials.

## Signing Key Derivation

```
kDate    = HMAC-SHA256("AWS4" + secret,    yyyymmdd)
kRegion  = HMAC-SHA256(kDate,               region)
kService = HMAC-SHA256(kRegion,             "s3")
kSigning = HMAC-SHA256(kService,            "aws4_request")
```

The final `kSigning` key changes only daily and is cached by `(accessKey, date, region)` for performance.

## Authentication Modes

### Header Authentication

`Authorization: AWS4-HMAC-SHA256 Credential=..., SignedHeaders=..., Signature=...`

The canonical request includes:
- HTTP method
- Canonical URI (encoded once, not double-encoded — S3 is the exception among AWS services)
- Canonical query string
- Signed headers (sorted)
- Payload hash

### Presigned URL Authentication

Query parameters:

| Parameter | Description |
|---|---|
| `X-Amz-Algorithm` | Always `AWS4-HMAC-SHA256` |
| `X-Amz-Credential` | Access key / scope |
| `X-Amz-Date` | ISO 8601 timestamp |
| `X-Amz-Expires` | Seconds (max 604800 = 7 days) |
| `X-Amz-SignedHeaders` | Semicolon-separated header list |
| `X-Amz-Signature` | The signature |

The signature excludes the `X-Amz-Signature` parameter itself.

## Payload Modes

Four payload modes are supported:

### 1. Literal SHA-256

The body hash is computed and sent in `x-amz-content-sha256: sha256=<hex>`. The server recomputes the hash and verifies it matches.

### 2. UNSIGNED-PAYLOAD

`x-amz-content-sha256: UNSIGNED-PAYLOAD`. No body hash verification. Used by presigned URLs and some SDK operations.

### 3. STREAMING-AWS4-HMAC-SHA256-PAYLOAD

The body is framed with per-chunk signatures:

```
<hex-size>;chunk-signature=<64 hex chars>\r\n
<data>\r\n
0;chunk-signature=<final-sig>\r\n\r\n
```

Each chunk signature is chained from the previous one. The server verifies the entire chain.

- `Content-Encoding: aws-chunked`
- Content-Length is the **encoded** size (not the actual object size)
- Actual size is in `x-amz-decoded-content-length`

### 4. STREAMING-UNSIGNED-PAYLOAD-TRAILER

Chunks without per-chunk signatures; the checksum (CRC32 by default for `@aws-sdk/client-s3` >= v3.729.0) is sent in a trailer:

```
0\r\n
x-amz-checksum-crc32:<base64>\r\n
x-amz-trailer-signature:<sig>\r\n\r\n
```

The trailer signature is computed over the full payload.

## Time Constraints

| Check | Limit |
|---|---|
| Clock skew (header auth) | 15 minutes from server time |
| Presigned URL expiration | Max 7 days (`X-Amz-Expires` <= 604800) |
| Presigned URL freshness | Validated against server clock |

Requests outside these windows are rejected with `SignatureDoesNotMatch` or `AccessDenied`.

## Canonical Request Details

### URI Encoding

S3 is the exception in SigV4: the canonical URI is encoded **once**, not twice.
- Space → `%20` (never `+`)
- `/` remains literal (path separator)
- `!'()*` must be percent-encoded

JavaScript's `encodeURIComponent` does not encode `!'()*` correctly for S3.

### Query String

Parameters are sorted by encoded name, then by encoded value. Duplicate parameter names are allowed (each value is listed separately).

### Headers

Signed headers are sorted by lowercase name. The `Host` header is always included. Common signed headers: `host`, `x-amz-content-sha256`, `x-amz-date`, `content-type`, `x-amz-*`.

## Anonymous Access

By default, anonymous requests are denied. Bucket policies can grant anonymous access explicitly:

```json
{
  "Version": "2026-07-01",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::public-bucket/*"
  }]
}
```

## Logging Signature Failures

When a signature verification fails, the server logs (if a logger is configured):

```json
{
  "canonicalRequest": "...",
  "stringToSign": "..."
}
```

Compare these with `aws --debug` output to find discrepancies.
