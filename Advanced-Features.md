# Advanced Features

## CORS

Configure cross-origin resource sharing for browser-based access.

### XML Configuration

```xml
<CORSConfiguration>
  <CORSRule>
    <AllowedOrigin>https://app.example.com</AllowedOrigin>
    <AllowedOrigin>http://localhost:3000</AllowedOrigin>
    <AllowedMethod>GET</AllowedMethod>
    <AllowedMethod>PUT</AllowedMethod>
    <AllowedHeader>*</AllowedHeader>
    <ExposeHeader>x-amz-request-id</ExposeHeader>
    <MaxAgeSeconds>3600</MaxAgeSeconds>
  </CORSRule>
</CORSConfiguration>
```

- `AllowedOrigin` supports `*` wildcard
- OPTIONS preflight requests are handled automatically
- Responses include `Vary: Origin` to prevent cache poisoning

### API

```
GET    /{bucket}?cors   — Get current CORS config
PUT    /{bucket}?cors   — Set CORS config
DELETE /{bucket}?cors   — Remove CORS config
```

## Server-Side Encryption

### SSE-S3 (Server-Side Encryption with S3-Managed Keys)

A master key (32 bytes) wraps per-object data encryption keys.

```
Master Key (AES-256-GCM) → wraps → Data Key (AES-256-CTR) → encrypts → Object Data
```

- Master key is persisted at `{dataDir}/master.key` (auto-generated if not provided)
- Each object gets a unique random data key
- Data is encrypted with AES-256-CTR (seekable — range reads skip without decrypting from byte 0)
- Data key is wrapped with AES-256-GCM and stored alongside object metadata
- Multipart parts get disjoint counter windows (spaced 2^64 blocks apart)

**Client headers** (optional):

| Header | Value |
|---|---|
| `x-amz-server-side-encryption` | `AES256` |

### SSE-C (Server-Side Encryption with Customer-Provided Keys)

The customer provides the encryption key on every request. The server stores only the key's MD5 for integrity verification.

**Client headers** (required on every request):

| Header | Value |
|---|---|
| `x-amz-server-side-encryption-customer-algorithm` | `AES256` |
| `x-amz-server-side-encryption-customer-key` | Base64-encoded 32-byte key |
| `x-amz-server-side-encryption-customer-key-MD5` | Base64-encoded MD5 of the key |

For copy operations, source and destination can use different keys.

## Bucket Policies

IAM-style policy documents for fine-grained access control.

### Structure

```json
{
  "Version": "2026-07-01",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam:::user/admin" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "StringEquals": { "s3:x-amz-acl": "public-read" }
      }
    }
  ]
}
```

### Evaluation Rules

1. **Explicit Deny always wins** — regardless of statement order
2. Default: authenticated users allowed when silent; anonymous users denied
3. Supports `NotAction`, `NotResource` for inverse matching
4. Cross-bucket isolation: a policy on bucket A cannot grant access to bucket B

### Supported Actions

- `s3:*`, `s3:ListBucket`, `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:GetObjectVersion*`, `s3:*MultipartUpload*`, `s3:PutBucketPolicy`, `s3:DeleteBucketPolicy`, `s3:GetBucketPolicy`, `s3:PutBucketCORS`, `s3:GetBucketCORS`, `s3:PutBucketLifecycle`, `s3:GetBucketLifecycle`, `s3:PutBucketNotification`, `s3:GetBucketNotification`, `s3:PutBucketTagging`, `s3:GetBucketTagging`, `s3:ListBucketVersions`, `s3:PutBucketVersioning`, `s3:GetBucketVersioning`, and many more.

### Supported Conditions

| Operator | Description |
|---|---|
| `StringEquals` | Exact string match |
| `StringNotEquals` | Inverse string match |
| `StringEqualsIgnoreCase` | Case-insensitive match |
| `StringLike` | Wildcard match (`*`, `?`) |
| `StringNotLike` | Inverse wildcard |
| `Bool` | Boolean match (e.g., `"true"`) |
| `IpAddress` | IPv4 CIDR match |
| `NotIpAddress` | Inverse CIDR |
| `NumericEquals`, `NumericLessThan`, `NumericGreaterThan` | Numeric comparison |
| `Null` | Key existence check |
| All have `*IfExists` variants | No error if key is absent |

### API

```
GET    /{bucket}?policy   — Get current policy
PUT    /{bucket}?policy   — Set policy (validates at write time)
DELETE /{bucket}?policy   — Remove policy
```

## Lifecycle Rules

Automate object expiration and multipart cleanup.

### XML Configuration

```xml
<LifecycleConfiguration>
  <Rule>
    <ID>expire-logs</ID>
    <Status>Enabled</Status>
    <Filter>
      <Prefix>logs/</Prefix>
    </Filter>
    <Expiration>
      <Days>30</Days>
    </Expiration>
    <NoncurrentVersionExpiration>
      <NoncurrentDays>7</NoncurrentDays>
    </NoncurrentVersionExpiration>
    <AbortIncompleteMultipartUpload>
      <DaysAfterInitiation>1</DaysAfterInitiation>
    </AbortIncompleteMultipartUpload>
  </Rule>
</LifecycleConfiguration>
```

### Actions

| Action | Effect |
|---|---|
| `Expiration` (Days or Date) | Permanently delete matching objects |
| `NoncurrentVersionExpiration` | Delete non-current versions after N days |
| `AbortIncompleteMultipartUpload` | Abort multipart uploads after N days |
| `ExpiredObjectDeleteMarker` | Remove stale delete markers |

Rules match by `Prefix` and optional `Tag` filters. Set `lifecycleIntervalMs` in the server config to run automatic sweeps.

### API

```
GET    /{bucket}?lifecycle   — Get lifecycle config
PUT    /{bucket}?lifecycle   — Set lifecycle config
DELETE /{bucket}?lifecycle   — Remove lifecycle config
```

## Tagging

Key-value tags for objects and buckets.

### Limits

| Scope | Max Tags | Key Length | Value Length |
|---|---|---|---|
| Object | 10 | ≤ 128 chars | ≤ 256 chars |
| Bucket | 50 | ≤ 128 chars | ≤ 256 chars |

### Header Format (PutObject)

```
x-amz-tagging: project=alpha&environment=staging
```

### XML Format

```xml
<Tagging>
  <TagSet>
    <Tag>
      <Key>project</Key>
      <Value>alpha</Value>
    </Tag>
  </TagSet>
</Tagging>
```

### API (Object)

```
GET    /{bucket}/{key}?tagging   — Get tags
PUT    /{bucket}/{key}?tagging   — Replace tags
DELETE /{bucket}/{key}?tagging   — Remove tags
```

### API (Bucket)

```
GET    /{bucket}?tagging   — Get tags
PUT    /{bucket}?tagging   — Set tags
DELETE /{bucket}?tagging   — Remove tags
```

## Event Notifications

Webhook-based notifications when S3 events occur.

### XML Configuration

```xml
<NotificationConfiguration>
  <WebhookConfiguration>
    <Id>my-webhook</Id>
    <Event>s3:ObjectCreated:*</Event>
    <Event>s3:ObjectRemoved:Delete</Event>
    <Filter>
      <S3Key>
        <FilterRule>
          <Name>prefix</Name>
          <Value>incoming/</Value>
        </FilterRule>
      </S3Key>
    </Filter>
    <WebhookURL>https://hooks.example.com/s3-events</WebhookURL>
  </WebhookConfiguration>
</NotificationConfiguration>
```

### Supported Event Types

- `s3:ObjectCreated:*`, `s3:ObjectCreated:Put`, `s3:ObjectCreated:Post`, `s3:ObjectCreated:Copy`, `s3:ObjectCreated:CompleteMultipartUpload`
- `s3:ObjectRemoved:*`, `s3:ObjectRemoved:Delete`, `s3:ObjectRemoved:DeleteMarkerCreated`
- `s3:ObjectRestore:*`, `s3:ObjectRestore:Post`, `s3:ObjectRestore:Completed`
- `s3:LifecycleExpiration:*`, `s3:LifecycleExpiration:Delete`, `s3:LifecycleExpiration:DeleteMarkerCreated`
- `s3:LifecycleTransition`
- `s3:ReducedRedundancyLostObject`

### Delivery

Delivery is fire-and-forget: failures are logged but never propagate to the triggering request.

### API

```
GET    /{bucket}?notification   — Get notification config
PUT    /{bucket}?notification   — Set notification config
DELETE /{bucket}?notification   — Remove notification config
```

## Browser POST Upload

Browser-based uploads using signed HTML forms.

### Policy Document

A base64-encoded JSON policy that constrains the upload:

```json
{
  "expiration": "2026-12-31T23:59:59Z",
  "conditions": [
    {"bucket": "my-bucket"},
    ["starts-with", "$key", "uploads/"],
    ["content-length-range", 1, 10485760],
    {"x-amz-algorithm": "AWS4-HMAC-SHA256"}
  ]
}
```

### HTML Form

```html
<form action="http://localhost:9000/my-bucket" method="post" enctype="multipart/form-data">
  <input type="hidden" name="key" value="uploads/${filename}">
  <input type="hidden" name="x-amz-algorithm" value="AWS4-HMAC-SHA256">
  <input type="hidden" name="x-amz-credential" value="AKID/20260727/us-east-1/s3/aws4_request">
  <input type="hidden" name="x-amz-date" value="20260727T000000Z">
  <input type="hidden" name="policy" value="<base64-policy>">
  <input type="hidden" name="x-amz-signature" value="<signature>">
  <input type="file" name="file">
  <input type="submit" value="Upload">
</form>
```

### Supported Features

- `${filename}` placeholder in key
- `success_action_redirect` (302 redirect) and `success_action_status` (201/204)
- `content-length-range` enforcement
- All submitted fields must be covered by a condition (prevents policy escalation)
- Bucket policy authorization on the resulting object
