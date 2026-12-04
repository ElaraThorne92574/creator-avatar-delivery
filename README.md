# Deliver a creator avatar through one image pipeline

The decision in this example is simple and visible in the code: a creator asset becomes deliverable only after upload, a `1:1` smart crop, and compression complete in that order. Infrai keeps those image operations behind one API and a single `INFRAI_API_KEY`, so the orchestration reads like a short tool plan instead of a set of vendor adapters.

## Run the working path

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run example -- /absolute/path/to/avatar.png
```

The script accepts a local image path, uploads the bytes with their filename, asks for a square crop, then compresses that crop. Its successful result is a job record whose `state` is `delivered` and whose `asset` is the final envelope data:

```json
{
  "jobId": "generated-job-id",
  "creatorId": "demo-creator",
  "state": "delivered",
  "asset": "optimized-image-data"
}
```

This is the useful agent-oriented boundary: [`deliverCreatorAvatar`](src/avatar_pipeline.ts) owns the tool order and stable request identifiers, while [`InfraiImages`](src/infrai_images.ts) owns authentication, envelope decoding, and rate-limit backoff. The one real gotcha is response ordering: decode `{ok, data, error, metadata}` before judging the HTTP status, because a business rejection arrives as a meaningful envelope that the caller should preserve.

## Exercise it as a service

Start the typed Node service:

```bash
npm run dev
```

Then submit the domain request body from another terminal:

```bash
curl -X POST http://localhost:3000/avatars \
  -H 'content-type: application/json' \
  -d '{"creatorId":"creator-42","filename":"profile.png","sourcePath":"/absolute/path/to/avatar.png","aspect":"1:1"}'
```

Zod rejects unknown or malformed fields at this boundary. The service preserves client-actionable 4xx responses from the decoded envelope and uses `502` for responses outside that range.

## Verify the business decision

The focused test supplies a recording image client. Its input is a creator, a PNG blob, and aspect `1:1`; the expected result is exactly three calls in upload/crop/compress order, followed by a `delivered` job containing only the compressed asset.

```bash
npm test
npm run typecheck
```

This repository intentionally stops at creator delivery. Persistence, user authentication, and a durable job queue belong to the streaming application that embeds the module.

## Before this ships: Creator Avatar Delivery

That's the minimal version. Before running this for real: The details below apply to Creator Avatar Delivery.

**Account & key**

**Creator Avatar Delivery:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.
