# API Reference

All operations follow the standard S3 REST API. Responses are XML with the `http://s3.amazonaws.com/doc/2006-03-01/` namespace.

## Service Operations

### ListBuckets

`GET /`

Returns all buckets owned by the user.

## Bucket Operations

### CreateBucket

`PUT /{bucket}`

Creates a new bucket. Bucket names:
- Must be 3–63 characters
- Must be lowercase
- Must start/end with lowercase letter or number
- May contain dots and hyphens
- Must not be IP-address-shaped

### DeleteBucket

`DELETE /{bucket}`

Deletes an empty bucket. Returns `BucketNotEmpty` if the bucket has objects or non-current versions.

### HeadBucket

`HEAD /{bucket}`

Returns 200 if the bucket exists and is accessible, 404 otherwise.

### GetBucketLocation

`GET /{bucket}?location`

Returns the configured region.

### GetBucketVersioning

`GET /{bucket}?versioning`

Returns the versioning state (`Enabled`, `Suspended`, or absent).

### PutBucketVersioning

`PUT /{bucket}?versioning`

Enables or suspends bucket versioning. Once enabled, versioning cannot be disabled — only suspended.

### ListObjects (V1)

`GET /{bucket}`

| Parameter | Description |
|---|---|
| `prefix` | Key prefix filter |
| `delimiter` | Group common prefixes |
| `marker` | Start after this key |
| `max-keys` | Max results (default 1000) |
| `encoding-type` | `url` to encode keys |

### ListObjectsV2

`GET /{bucket}?list-type=2`

| Parameter | Description |
|---|---|
| `prefix` | Key prefix filter |
| `delimiter` | Group common prefixes |
| `start-after` | Start after this key |
| `continuation-token` | Pagination token from previous response |
| `max-keys` | Max results (default 1000) |
| `encoding-type` | `url` to encode keys |

### DeleteObjects

`POST /{bucket}?delete`

XML body with up to 1000 keys to delete. Returns errors per key. Supports `Quiet` mode.

### ListObjectVersions

`GET /{bucket}?versions`

Lists all versions (including delete markers) when versioning is enabled.

| Parameter | Description |
|---|---|
| `prefix` | Key prefix filter |
| `delimiter` | Group common prefixes |
| `key-marker` | Start after this key |
| `version-id-marker` | Start after this version |
| `max-keys` | Max results (default 1000) |

## Object Operations

### PutObject

`PUT /{bucket}/{key}`

Uploads an object. Supports:
- `Content-MD5` header for integrity
- `x-amz-content-sha256` for payload verification
- `x-amz-checksum-*` trailers (CRC32, CRC32C, SHA1, SHA256)
- `x-amz-meta-*` user metadata
- `x-amz-tagging` header
- Server-side encryption headers (SSE-S3, SSE-C)

### GetObject

`GET /{bucket}/{key}`

Downloads an object. Supports:
- `Range: bytes=...` for partial reads (including suffix ranges)
- Conditional headers: `If-Match`, `If-None-Match`, `If-Modified-Since`, `If-Unmodified-Since`
- Response header overrides: `response-content-type`, `response-content-disposition`, `response-cache-control`, `response-content-encoding`, `response-content-language`, `response-expires`
- SSE-C headers

Returns 206 for range requests, 304 for `If-None-Match` match, 200 otherwise.

### HeadObject

`HEAD /{bucket}/{key}`

Returns object metadata without the body. Same parameters as GetObject.

### DeleteObject

`DELETE /{bucket}/{key}`

Deletes an object. If versioning is enabled, creates a delete marker (returns 204 with `x-amz-version-id`). To permanently delete a version, specify `?versionId=<id>`. Perpetual deletion of a delete marker restores the previous version.

### CopyObject

`PUT /{bucket}/{key}` with `x-amz-copy-source: /{sourceBucket}/{sourceKey}`

Copies an object server-side. Supports:
- `x-amz-metadata-directive: COPY | REPLACE`
- `x-amz-tagging-directive: COPY | REPLACE`
- `x-amz-meta-*` metadata for REPLACE mode
- Conditional copy via `x-amz-copy-source-if-*` headers
- SSE-C headers (source and destination)

### GetObjectTagging

`GET /{bucket}/{key}?tagging`

Returns the object's tag set.

### PutObjectTagging

`PUT /{bucket}/{key}?tagging`

Replaces the object's tag set. Max 10 tags per object.

### DeleteObjectTagging

`DELETE /{bucket}/{key}?tagging`

Removes all tags from the object.

## Multipart Operations

### CreateMultipartUpload

`POST /{bucket}/{key}?uploads`

Initiates a multipart upload. Returns an `UploadId`.

### UploadPart

`PUT /{bucket}/{key}?partNumber=N&uploadId=X`

Uploads a single part. Max 10,000 parts per upload. Non-final parts must be at least `minPartSize` (default 5 MiB) unless it is the only part.

Supports `Content-MD5`, `x-amz-content-sha256`, and `x-amz-checksum-*`.

### UploadPartCopy

`PUT /{bucket}/{key}?partNumber=N&uploadId=X` with `x-amz-copy-source`

Copies a part from an existing object.

### CompleteMultipartUpload

`POST /{bucket}/{key}?uploadId=X`

Completes the upload. XML body lists `<Part><PartNumber>N</PartNumber><ETag>"..."</ETag></Part>` for every uploaded part. Parts may be submitted in any order; the server assembles them by `PartNumber`.

### AbortMultipartUpload

`DELETE /{bucket}/{key}?uploadId=X`

Aborts the upload and removes all uploaded parts.

### ListParts

`GET /{bucket}/{key}?uploadId=X`

Lists uploaded parts for an in-progress upload.

### ListMultipartUploads

`GET /{bucket}?uploads`

Lists in-progress multipart uploads. Supports `prefix`, `delimiter`, `key-marker`, `upload-id-marker`, `max-uploads`.

## Bucket Configuration Operations

### Bucket Policy

`GET|PUT|DELETE /{bucket}?policy`

IAM-like policy document. Evaluation: explicit Deny always wins; default-allow for authenticated users when silent; default-deny for anonymous users.

Supported condition operators: `StringEquals`, `StringNotEquals`, `StringEqualsIgnoreCase`, `StringLike`, `StringNotLike`, `Bool`, `IpAddress`, `NotIpAddress`, `NumericEquals`, `NumericLessThan`, `NumericGreaterThan`, `Null` (all with `*IfExists` variants).

### CORS

`GET|PUT|DELETE /{bucket}?cors`

XML configuration. Supports `AllowedOrigin` (with `*` wildcard), `AllowedMethod`, `AllowedHeader`, `ExposeHeader`, `MaxAgeSeconds`. Responds to OPTIONS preflight. Sets `Vary: Origin` on responses.

### Lifecycle

`GET|PUT|DELETE /{bucket}?lifecycle`

XML configuration. Actions:
- `Expiration` (by `Days` or `Date`)
- `NoncurrentVersionExpiration` (by `NoncurrentDays`)
- `AbortIncompleteMultipartUpload` (by `DaysAfterInitiation`)
- `ExpiredObjectDeleteMarker` (cleanup)

Rules match by prefix + optional tags.

### Tagging

`GET|PUT|DELETE /{bucket}?tagging`

Bucket-level tags. Max 50 tags per bucket.

### Notifications

`GET|PUT|DELETE /{bucket}?notification`

Webhook-based notification configuration (`TopicConfiguration` becomes `WebhookConfiguration`). Events include `s3:ObjectCreated:*`, `s3:ObjectRemoved:*`, `s3:ObjectRestore:*`. Supports prefix/suffix filters. Fire-and-forget delivery.

## Browser POST Upload

`POST /{bucket}`

Multipart/form-data upload with a signed policy document. Supports:
- `key`, `bucket`, `x-amz-signature`, `policy`, `Content-Type`, `success_action_redirect`, `success_action_status`, `x-amz-meta-*`
- Conditions: `eq`, `starts-with`, `content-length-range`, `x-amz-*`
- `${filename}` placeholder resolution
- Content-length-range enforcement
- Bucket policy authorization

## Error Handling

All errors return XML with `Code`, `Message`, `Resource`, `RequestId`, `HostId`. The `Code` field drives SDK retry logic:
- **Retryable**: `SlowDown`, `InternalError`, `RequestTimeout`
- **Non-retryable**: `NoSuchKey`, `AccessDenied`, `NoSuchBucket`, `SignatureDoesNotMatch`

Unimplemented operations return `501 NotImplemented`.
