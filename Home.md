<img src="https://raw.githubusercontent.com/felipedsvit/s3node/main/assets/logo.png" alt="s3node" width="96">

# s3node

**Embeddable, S3-compatible object storage server for Node.js.** Zero runtime dependencies — metadata in `node:sqlite`, hashing in `node:crypto`, HTTP in `node:http`. Written in TypeScript; declaration files ship with the package.

## Why s3node?

- **Embeddable.** A real S3 endpoint inside your test or application process. No containers, no Go/Rust binaries — just `npm install`.
- **Protocol-first.** Compatible with `aws-cli`, `@aws-sdk/client-s3`, `rclone`, `mc`, `s5cmd`, and Terraform's S3 backend.
- **No dependencies.** Uses only Node.js built-in modules.
- **Typed.** TypeScript source under `strict`, with `.d.ts` files published alongside the compiled output.
- **Production-capable.** Full SigV4 authentication, multipart uploads, durable write ordering, SSE-C/SSE-S3 encryption, bucket policies, lifecycle rules, CORS, event notifications.

## Quick Start

```bash
npx @felipedsvit/s3node --data-dir ./data --port 9000
```

A credential pair is generated and printed at startup.

```bash
aws --endpoint-url http://127.0.0.1:9000 s3 mb s3://my-bucket
aws --endpoint-url http://127.0.0.1:9000 s3 cp ./file.bin s3://my-bucket/
```

## In-process

```js
import { createServer } from '@felipedsvit/s3node'
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3'

const credentials = { accessKeyId: 'AKIDTEST', secretAccessKey: 'test-secret' }
const s3node = await createServer({ dataDir: './tmp-data', credentials: [credentials] })

const client = new S3Client({
  endpoint: s3node.endpoint,
  region: 'us-east-1',
  forcePathStyle: true,
  credentials,
})

await client.send(new PutObjectCommand({ Bucket: 'b', Key: 'k', Body: 'hello' }))
await s3node.close()
```

## Supported API

| Category | Operations |
|---|---|
| **Service** | ListBuckets |
| **Bucket** | CreateBucket, DeleteBucket, HeadBucket, GetBucketLocation, GetBucketVersioning, ListObjectsV2, ListObjects (V1), DeleteObjects |
| **Object** | PutObject, GetObject, HeadObject, DeleteObject, CopyObject, range reads, conditional headers, response header overrides |
| **Multipart** | CreateMultipartUpload, UploadPart, UploadPartCopy, CompleteMultipartUpload, AbortMultipartUpload, ListParts, ListMultipartUploads |
| **Auth** | SigV4 header + presigned URL, all 4 payload modes (literal SHA-256, unsigned, streaming signed, streaming unsigned with trailer) |
| **Features** | Bucket policies, CORS, server-side encryption (SSE-S3, SSE-C), lifecycle rules, object/bucket tagging, event notifications (webhook), browser POST uploads, versioning, Object Lock (WORM) |
| **Operations** | Cluster mode across cores (SO_REUSEPORT), optional admin console |

## Limitations

- **Single node** — no erasure coding, no multi-node replication. Durability is delegated to the filesystem (RAID/ZFS). Cluster mode scales across cores on one machine, not across machines; metadata writes serialise cluster-wide.
- **No `sendfile`** — Node lacks a zero-copy path. Every read goes kernel → userspace → kernel.
- **Not implemented** — ACL, Glacier/tiering, S3 Select, Access Points, Requester Pays, SigV4a, cross-region replication.

## Design Rationale

See [[Architecture]] and [`docs/plan.md`](https://github.com/felipedsvit/s3node/blob/main/docs/plan.md) for the full analysis — compatibility traps, honest limits, and the reasoning behind every major decision.

## License

ISC
