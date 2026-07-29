# Installation

## Requirements

- **Node.js >= 22.5.0** (requires built-in `node:sqlite`)
- No other runtime dependencies

## Install

```bash
npm install @felipedsvit/s3node
```

The package ships compiled JavaScript plus TypeScript declaration files, so it
works from either language with no `@types` package.

## CLI Usage

```bash
npx s3node [options]
```

### Options

| Flag | Env Var | Default | Description |
|---|---|---|---|
| `--data-dir` | `S3NODE_DATA_DIR` | `./s3node-data` | Directory for blobs and metadata |
| `--port` | `S3NODE_PORT` | `9000` | HTTP listen port |
| `--host` | `S3NODE_HOST` | `127.0.0.1` | Listen address |
| `--region` | `S3NODE_REGION` | `us-east-1` | Region reported to clients |
| `--access-key` | `S3NODE_ACCESS_KEY_ID` | _(generated)_ | Access key for first credential |
| `--secret-key` | `S3NODE_SECRET_ACCESS_KEY` | _(generated)_ | Secret access key |
| `--virtual-host-domain` | — | `null` | Domain for `bucket.domain` addressing |
| `--cluster [count]` | — | _(off)_ | One worker per core, or the given count. Needs Node >= 22.12 |
| `--console-port` | — | _(off)_ | Serve the admin console on this port |
| `--min-part-size` | — | `5 MiB` | Minimum non-final multipart part size |
| `--encryption-master-key` | — | `null` | SSE-S3 master key (base64, 32 bytes) |
| `--lifecycle-interval-ms` | — | `0` (disabled) | Lifecycle sweep interval |
| `--quiet` | — | `false` | Suppress request error logging |
| `--help` | — | — | Show help message |

If no credentials are supplied, one pair is generated and printed at startup. Pass `--access-key` / `--secret-key` or set the env vars to keep them stable.

### Example

```bash
# Generate credential on first run
npx s3node --data-dir ./data --port 9000

# With fixed credential
S3NODE_ACCESS_KEY_ID=AKID \
S3NODE_SECRET_ACCESS_KEY=secret \
npx s3node --data-dir ./data --port 9000

# Virtual-host style (bucket.yourdomain.com)
npx s3node --data-dir ./data --virtual-host-domain localhost
```

## Cluster Mode

```bash
npx s3node --data-dir ./data --port 9000 --cluster       # one worker per core
npx s3node --data-dir ./data --port 9000 --cluster 4     # exactly four
```

Each worker binds the port with `SO_REUSEPORT`; the kernel spreads connections,
so no primary process relays traffic. Metadata stays consistent through SQLite's
WAL: readers proceed while one writer commits.

**What this scales:** request handling, hashing, encryption.
**What it does not:** the metadata write rate, since SQLite serialises writers
across the whole cluster.

Worker 1 owns the lifecycle sweep and the console, so workers do not race to
expire the same objects or fight over the console port.

## Admin Console

```bash
npx s3node --data-dir ./data --console-port 9001
```

Off unless the flag is given. It runs on its own port because every path on the
S3 endpoint is already a bucket name. Authentication is HTTP Basic with an
s3node access key and secret.

> The console speaks plain HTTP and binds `--host` (loopback by default). It is
> intended for local and embedded use — put it behind TLS before exposing it.

## Programmatic Usage

### `createServer(options)`

```js
import { createServer } from '@felipedsvit/s3node'

const server = await createServer({
  dataDir: './my-data',
  credentials: [
    { accessKeyId: 'AKID', secretAccessKey: 'secret' },
  ],
  port: 9000,
  host: '0.0.0.0',
  region: 'us-east-1',
})
// server.endpoint -> 'http://0.0.0.0:9000'
```

### Options

| Option | Type | Default | Description |
|---|---|---|---|
| `dataDir` | `string` | **required** | Data directory |
| `credentials` | `Array` | `[]` | `{ accessKeyId, secretAccessKey }` entries or `CredentialStore` |
| `port` | `number` | `0` (random) | Listen port |
| `host` | `string` | `127.0.0.1` | Listen address |
| `region` | `string` | `us-east-1` | AWS region |
| `virtualHostDomain` | `string` | `null` | Domain for `bucket.host` addressing |
| `minPartSize` | `number` | `5 * 1024 * 1024` | Minimum non-final multipart part |
| `encryptionMasterKey` | `Buffer|string` | `null` | SSE-S3 master key (32 bytes) |
| `lifecycleIntervalMs` | `number` | `0` | Lifecycle sweep interval |
| `logger` | `object` | `null` | `{ error(entry) }` logger |

### `S3NodeServer` class

`ObjectStore.open()` is the factory: it creates the data directory, opens SQLite
and loads (or generates) the SSE-S3 master key. Prefer it over calling the
constructor, which expects an already-resolved `StoreContext`.

```js
import { S3NodeServer, ObjectStore, CredentialStore } from '@felipedsvit/s3node'

const store = await ObjectStore.open({ dataDir: './data' })
const credentials = new CredentialStore([
  { accessKeyId: 'AKID', secretAccessKey: 'secret' },
])

const server = new S3NodeServer({ store, credentials, region: 'us-east-1' })
await server.listen(9000, '127.0.0.1')
console.log(server.address()) // { address, family, port, endpoint }

// Later
await server.close()
```

## Graceful Shutdown

The CLI binary handles `SIGINT` and `SIGTERM`:

```js
process.on('SIGTERM', async () => {
  await server.close() // drains notifications, closes SQLite, stops HTTP
  process.exit(0)
})
```
