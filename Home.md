# s3node

S3-compatible object storage server for Node.js.

## Installation

```bash
npm install s3node
```

## CLI Usage

```bash
npx s3node --port 9000 --data-dir ./data
```

## Programmatic Usage

```js
import { createServer } from "s3node";

const server = await createServer({
  dataDir: "./data",
  credentials: [{ accessKeyId: "...", secretAccessKey: "..." }],
});

console.log(server.endpoint);
```

## License

ISC
