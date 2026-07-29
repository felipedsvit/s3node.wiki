# Configuration

## `createServer()` Options

```js
import { createServer } from '@felipedsvit/s3node'

const server = await createServer({
  dataDir: '/path/to/data',
  credentials: [{ accessKeyId: 'AKID', secretAccessKey: 'secret' }],
  port: 9000,
  host: '0.0.0.0',
  region: 'us-east-1',
  virtualHostDomain: 's3.example.com',
  minPartSize: 8 * 1024 * 1024,
  encryptionMasterKey: Buffer.alloc(32),
  lifecycleIntervalMs: 60000,  // 1 minute
  logger: { error: (entry) => console.error(JSON.stringify(entry)) },
})
```

### `dataDir` (required)

Directory where all persistent data lives:

```
{dataDir}/
  metadata.sqlite   — SQLite database (buckets, objects, uploads)
  master.key        — SSE-S3 master key (auto-generated if not provided)
  data/             — Content-addressed blob files (two-level fanout)
  tmp/              — Temporary files during uploads
```

The directory is created automatically if it doesn't exist.

### `credentials`

Array of `{ accessKeyId, secretAccessKey }` objects, or a `CredentialStore` instance.

```js
// Using array
credentials: [
  { accessKeyId: 'admin', secretAccessKey: 'admin-secret' },
  { accessKeyId: 'readonly', secretAccessKey: 'ro-secret' },
]

// Using CredentialStore
import { CredentialStore } from '@felipedsvit/s3node'
const store = new CredentialStore()
store.add({ accessKeyId: 'admin', secretAccessKey: 'admin-secret' })
credentials: store
```

### `port` / `host`

| Option | Default | Description |
|---|---|---|
| `port` | `0` (random free port) | HTTP listen port. Use `0` for in-process tests. |
| `host` | `'127.0.0.1'` | Listen address. Use `'0.0.0.0'` to accept external connections. |

### `region`

Default: `'us-east-1'`

Region reported via `GetBucketLocation` and used in bucket policy evaluation and SigV4 credential scope.

### `virtualHostDomain`

Default: `null`

Enables virtual-host-style addressing. For example, with `virtualHostDomain: 's3.example.com'`:

```
Path-style:           GET http://s3.example.com/my-bucket/key
Virtual-host-style:   GET http://my-bucket.s3.example.com/key
```

SigV4 signs the `Host` header. A reverse proxy that rewrites `Host` will break every signature.

### `minPartSize`

Default: `5 * 1024 * 1024` (5 MiB)

Minimum size of a non-final multipart upload part. Matches the aws-cli default of 8 MiB for uploads > 8 MiB. Smallest allowed value is 5 MiB by S3 spec.

### `encryptionMasterKey`

Default: `null`

32-byte Buffer (or base64 string) used as the master key for SSE-S3. If `null`, a random key is generated and persisted at `{dataDir}/master.key`.

### `lifecycleIntervalMs`

Default: `0` (disabled)

Interval in milliseconds between automatic lifecycle rule sweeps. A value of `60000` runs lifecycle rules every minute. The sweep applies expiration rules, noncurrent version expiration, multipart abort, and stale delete marker cleanup.

### `logger`

Default: `null`

Object with an `error(entry)` method. The entry is a JSON object that includes:

```json
{
  "requestId": "...",
  "method": "PUT",
  "url": "/bucket/key",
  "code": "SignatureDoesNotMatch",
  "message": "...",
  "canonicalRequest": "...",
  "stringToSign": "..."
}
```

The `canonicalRequest` and `stringToSign` fields are the server's computed values, useful for diffing against what `aws --debug` prints.

## CLI Flags

See [[Installation]] for the full CLI reference.

### Environment Variables

| Variable | Maps To |
|---|---|
| `S3NODE_ACCESS_KEY_ID` | `--access-key` |
| `S3NODE_SECRET_ACCESS_KEY` | `--secret-key` |
| `S3NODE_DATA_DIR` | `--data-dir` |
| `S3NODE_PORT` | `--port` |
| `S3NODE_HOST` | `--host` |
| `S3NODE_REGION` | `--region` |

Environment variables override nothing — they are read only when the corresponding flag is absent.

## SQLite Configuration

The built-in SQLite metadata store uses these PRAGMAs:

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA busy_timeout = 5000;
PRAGMA foreign_keys = ON;
```

## CredentialStore

```js
import { CredentialStore, generateCredential } from 's3node'

const store = new CredentialStore()

// Add credentials
store.add({ accessKeyId: 'user1', secretAccessKey: 'sekret1' })
store.add({ accessKeyId: 'user2', secretAccessKey: 'sekret2' })

// Look up (bound method suitable for verifyRequest)
const lookup = store.lookup
const credential = lookup('user1') // { accessKeyId, secretAccessKey }

// Generate random credential
const { accessKeyId, secretAccessKey } = generateCredential()
store.add({ accessKeyId, secretAccessKey })
```

## Advanced: ObjectStore

For full control, construct storage independently:

```js
import { ObjectStore, MetadataStore, BlobStore, S3NodeServer } from '@felipedsvit/s3node'

const blobStore = new BlobStore({ dataDir: './data' })
const metadata = await MetadataStore.open({ dataDir: './data', region: 'us-east-1' })
const store = new ObjectStore({ blobStore, metadata })
const server = new S3NodeServer({ store, credentials: [...] })
```
