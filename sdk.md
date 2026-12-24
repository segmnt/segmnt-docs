---
title: Use the TypeScript SDK
description: Copy the SDK into your project, upload a video, create a playback token and check webhooks. About 10 minutes.
icon: "package"
---

**Status:** Beta.

The SDK is a small TypeScript client for the segmnt API. With it you can upload a
video, create a signed playback token and check a webhook signature. This takes
about 10 minutes. You can also call the [API](/api-overview) directly, without the SDK.

## Before you start

You need:

- Node.js 24. It runs TypeScript files directly, so these examples need no build step.
- Git.
- A project API key (`sk_...`), your project ID (`prj_...`) and a verified domain.
  See [Accounts, projects, API keys and domains](/accounts-and-projects).

Keep the API key on your server. Never put it in a browser page.

## 1. Copy the SDK into your project

The SDK is not on npm. Do not run `npm install` for it. Copy the source from
[github.com/segmnt/sdk](https://github.com/segmnt/sdk) into your project:

```bash
git clone https://github.com/segmnt/sdk segmnt-sdk
mkdir segmnt
cp segmnt-sdk/src/*.ts segmnt-sdk/LICENSE segmnt/
rm segmnt/*.test.ts
```

Your copy does not update itself. To get a newer version, copy the files again.

## 2. Upload a video and create a playback token

Save this file as `upload.mjs`, next to the `segmnt` folder:

```js upload.mjs
import { readFile } from "node:fs/promises";
import { createClient, SegmntError, uploadParts } from "./segmnt/index.ts";

const { SEGMNT_API_KEY, PROJECT_ID, SEGMNT_DOMAIN } = process.env;
const file = process.argv[2];
if (!SEGMNT_API_KEY || !PROJECT_ID || !SEGMNT_DOMAIN || !file) {
  throw new Error("Set SEGMNT_API_KEY, PROJECT_ID and SEGMNT_DOMAIN, then run: node upload.mjs <file.mp4>");
}

const segmnt = createClient({ apiKey: SEGMNT_API_KEY });

try {
  const bytes = await readFile(file);

  // 1. Create the upload.
  const upload = await segmnt.uploads.create(PROJECT_ID, {
    title: "Lesson 1",
    fileName: "lesson-01.mp4",
    sizeBytes: bytes.length,
    contentType: "video/mp4",
  });

  // 2. Send the file in parts.
  const parts = await uploadParts({ file: new Blob([bytes]), upload });

  // 3. Complete the upload, then wait until the video is ready.
  let video = await segmnt.uploads.complete(PROJECT_ID, upload.id, parts);
  while (video.status === "uploading" || video.status === "processing") {
    console.log("status:", video.status);
    await new Promise((resolve) => setTimeout(resolve, 10_000));
    video = await segmnt.videos.get(PROJECT_ID, video.id);
  }
  if (video.status !== "ready") throw new Error(`The video stopped with status ${video.status}.`);

  // 4. Create a playback token for this video and your domain.
  const playback = await segmnt.playbackTokens.create(PROJECT_ID, video.id, { domain: SEGMNT_DOMAIN });
  console.log("video:", video.id);
  console.log("token expires:", playback.expiresAt);
  console.log("embed URL:", playback.embedUrl);
} catch (error) {
  if (!SegmntError.is(error)) throw error;
  console.error(`${error.status} ${error.code}: ${error.detail ?? error.title}`);
  process.exitCode = 1;
}
```

Set your values and run it. `SEGMNT_DOMAIN` is the host only, with no `https://`:

```bash
export SEGMNT_API_KEY="sk_YOUR_API_KEY"
export PROJECT_ID="prj_YOUR_PROJECT_ID"
export SEGMNT_DOMAIN="courses.example.com"
node upload.mjs ./lesson-01.mp4
```

You see the video ID, the token expiry time and the embed URL. Next, put the video
on your page: see [Embed a video on any website](/embed-a-video).

## Check a webhook signature

Save this file as `webhook.mjs`. It checks the `Segmnt-Signature` header before
it trusts an event:

```js webhook.mjs
import { createServer } from "node:http";
import { assertWebhookSecret, verifyWebhook } from "./segmnt/index.ts";

const secret = process.env.SEGMNT_WEBHOOK_SECRET;
assertWebhookSecret(secret); // Stop at startup if the secret is missing.

createServer(async (req, res) => {
  if (req.method !== "POST" || req.url !== "/hooks/segmnt") return res.writeHead(404).end();

  // Check the exact bytes you received, before you parse the JSON.
  const chunks = [];
  for await (const chunk of req) chunks.push(chunk);
  const rawBody = Buffer.concat(chunks);

  const ok = await verifyWebhook(rawBody, req.headers["segmnt-signature"], secret);
  if (!ok) return res.writeHead(400).end();

  const event = JSON.parse(rawBody.toString("utf8"));
  console.log("received:", event.type);
  res.writeHead(200).end(); // Answer within 10 seconds.
}).listen(8787);
```

```bash
export SEGMNT_WEBHOOK_SECRET="whsec_YOUR_WEBHOOK_SECRET"
node webhook.mjs
```

Add your public HTTPS address with the path `/hooks/segmnt` as a webhook
endpoint. See [Webhooks](/webhooks).

## Upload from a browser

`uploadParts` can send the file from your user's browser, so the file does not
pass through your server and the API key stays there:

1. Your server calls `uploads.create` and sends the result to the browser.
2. The browser calls `uploadParts({ file, upload, onProgress })`.
3. The browser sends the returned `parts` to your server.
4. Your server calls `uploads.complete`.

The browser code needs a bundler that reads TypeScript. We have not tested this
flow with the SDK in a browser. See [Direct upload](/direct-upload) for the
upload rules.

## What the client can do

| Call | What it does |
| --- | --- |
| `uploads.create`, `uploads.complete`, `uploads.abort` | Start, finish or cancel an upload. |
| `videos.list`, `videos.get`, `videos.update`, `videos.delete` | List, read, rename or delete videos. |
| `playbackTokens.create` | Create a signed playback token. |
| `usage.get` | Read a project's usage. |
| `webhookEndpoints.list`, `webhookEndpoints.create`, `webhookEndpoints.delete` | Manage webhook endpoints. |
| `request` | Call an [API](/api-overview) path that has no method of its own. |

A failed call throws a `SegmntError` with `status`, `code` and `detail`. See
[Errors](/errors).

## Use it in a TypeScript project

The SDK files import each other with the `.ts` extension. If `tsc` reports this
as an error, set one of these options in `tsconfig.json`:

- `"rewriteRelativeImportExtensions": true`, if `tsc` writes your JavaScript files.
- `"allowImportingTsExtensions": true` with `"noEmit": true`, if another tool builds your code.
