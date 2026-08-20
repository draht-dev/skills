# Image & Video API Reference

Base URL `https://api.elevenlabs.io`. Authenticate with the `xi-api-key` header; the SDKs read `ELEVENLABS_API_KEY` automatically. All generation endpoints require a **Pro plan or above** and an API key with the Image & Video (Flows) permission.

## Table of Contents

- [Endpoints at a glance](#endpoints-at-a-glance)
- [Create image generation](#create-image-generation)
- [Create video generation](#create-video-generation)
- [Get generation](#get-generation)
- [List generations](#list-generations)
- [Media references](#media-references)
- [Assets](#assets)
- [Webhooks](#webhooks)
- [Error handling](#error-handling)

## Endpoints at a glance

| Method & path | SDK (Python / TS) | Purpose |
|---------------|-------------------|---------|
| `POST /v1/flows/image` | `flows.image.create` | Submit an image generation |
| `GET /v1/flows/image/{generation_id}` | `flows.image.get` | Fetch one image generation |
| `GET /v1/flows/image` | `flows.image.list` | List image generations |
| `POST /v1/flows/video` | `flows.video.create` | Submit a video generation |
| `GET /v1/flows/video/{generation_id}` | `flows.video.get` | Fetch one video generation |
| `GET /v1/flows/video` | `flows.video.list` | List video generations |
| `POST /v1/assets` | `assets.create` | Upload a reusable media asset |
| `GET /v1/assets` | `assets.list` | List assets |
| `GET /v1/assets/{asset_id}` | `assets.get` | Fetch one asset |
| `DELETE /v1/assets/{asset_id}` | `assets.delete` | Delete an asset |

There is also `POST /v1/flows/text-to-speech` (`flows.text_to_speech.*`) with the same submit-and-collect shape, for speech generations inside the same Flows surface.

## Create image generation

`POST /v1/flows/image`

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `model_id` | string | Yes | Selects the model and therefore which other fields are legal. See [Models](models.md). |
| `prompt` | string | Yes | Text description of the image to generate. |
| `aspect_ratio` | enum | No | Allowed values vary per model; default `16:9` (GPT Image 1 / 1.5 default to `1:1`). |
| `resolution` | enum | No | Model-dependent (`512`, `1K`, `2K`, `3K`, `4K`). Not accepted by `gemini-2.5-flash-image` or GPT Image 1/1.5. |
| `quality` | enum | No | GPT Image only — `low`, `medium` (default), `high`. |
| `background` | enum | No | GPT Image 1 / 1.5 only — `transparent`, `opaque`, `auto` (default). |
| `images` | list of references | No | Reference images. Max count is model-dependent (5–14). |
| `mask` | reference | No | GPT Image only. Transparent areas mark the editable region of the first reference image. Rejected without `images`. |
| `seed` | integer | No | Seedream only. |
| `webhook` | object | No | `{"type": "all"}` or `{"type": "ids", "ids": [...]}`. |

Python takes these as fields on a per-model request class; TypeScript takes them flat with camelCase keys.

### Response `200`

```json
{ "id": "JWr5N6X9ZTqf8jD2LmQb", "status": "pending" }
```

### cURL

```bash
curl -X POST "https://api.elevenlabs.io/v1/flows/image" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "model_id": "gpt-image-2",
    "prompt": "Replace the background with a softly lit studio backdrop",
    "aspect_ratio": "1:1",
    "resolution": "2K",
    "quality": "high",
    "images": [{ "type": "asset", "asset_id": "5xM2KqOnZyce22SPZ9d4" }]
  }'
```

## Create video generation

`POST /v1/flows/video`

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `model_id` | string | Yes | Selects the model. See [Models](models.md). |
| `prompt` | string | Yes* | Required for Veo and Seedance. `creatify-aurora` takes no prompt. |
| `duration_secs` | integer/enum | No | Veo: `4`, `6`, `8` (default `8`). Seedance 2.0: 4–15 (default `5`). Seedance 2.5: 4–30 (default `5`). |
| `aspect_ratio` | enum | No | Veo: `16:9` (default), `9:16`. Seedance: `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`. |
| `resolution` | enum | No | Model-dependent, `480p`–`4K`. |
| `generate_audio` | boolean | No | Default `true`. Veo and Seedance. |
| `enhance_prompt` | boolean | No | Veo only. Default `true`. |
| `negative_prompt` | string | No | Veo only. |
| `seed` | integer | No | Veo and Seedance 2.0. |
| `start_frame` | image reference | No | First frame of the clip. |
| `end_frame` | image reference | No | Final frame. **Requires `start_frame`.** |
| `images` | list | No | Reference images. Veo wraps each as `{ "image": <ref>, "role": "subject" \| "style" }`. |
| `videos` | list of references | No | Seedance only. |
| `audios` | list of references | No | Seedance only. |
| `image` | image reference | Yes† | `creatify-aurora` only — the character image to animate. |
| `audio` | audio reference | Yes† | `creatify-aurora` only — the speech track driving lip movement. |
| `guidance_scale`, `audio_guidance_scale` | double | No | `creatify-aurora` only. |
| `webhook` | object | No | `{"type": "all"}` or `{"type": "ids", "ids": [...]}`. |

\* Required for every model except `creatify-aurora`. † Required for `creatify-aurora` only.

Combination rules (reference images vs. frames, per-model caps) are in [Models → Reference-field constraints](models.md#reference-field-constraints).

### Response `200`

```json
{ "id": "JWr5N6X9ZTqf8jD2LmQb", "status": "pending" }
```

### cURL

```bash
curl -X POST "https://api.elevenlabs.io/v1/flows/video" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "model_id": "veo-3.1-fast-generate-001",
    "prompt": "The fog thickens and the beam sweeps across the water",
    "start_frame": { "type": "generation", "generation_id": "JWr5N6X9ZTqf8jD2LmQb" },
    "duration_secs": 8,
    "resolution": "1080p",
    "generate_audio": true,
    "webhook": { "type": "all" }
  }'
```

## Get generation

`GET /v1/flows/image/{generation_id}` · `GET /v1/flows/video/{generation_id}`

The response is one of four shapes, discriminated by `status`:

| `status` | Fields |
|----------|--------|
| `pending` | `id` |
| `generating` | `id` |
| `completed` | `id`, `content_url`, `content_mime_type` |
| `failed` | `id`, `failure_reason`, `error_message` |

`content_url` is a signed URL that **expires about an hour** after the response is returned. Fetch the generation again for a fresh URL. `content_mime_type` is `image/png` for images and `video/mp4` for video.

```bash
curl "https://api.elevenlabs.io/v1/flows/video/JWr5N6X9ZTqf8jD2LmQb" \
  -H "xi-api-key: $ELEVENLABS_API_KEY"
```

### Polling

Images: at most once every 2 seconds. Video: at most once every 10 seconds. Back off — double the interval up to about a minute — and cap the loop with a timeout. Aggressive polling risks `429`; retry those with exponential backoff.

```python
import time

def wait_for(client, generation_id, *, kind="image", interval=2.0, timeout=900):
    deadline = time.monotonic() + timeout
    while True:
        result = getattr(client.flows, kind).get(generation_id)
        if result.status in ("completed", "failed"):
            return result
        if time.monotonic() > deadline:
            raise TimeoutError(f"{generation_id} still {result.status}")
        time.sleep(interval)
        interval = min(interval * 2, 60)
```

## List generations

`GET /v1/flows/image` · `GET /v1/flows/video`

### Query parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page_size` | integer | `30` | 1–100. |
| `status` | enum | — | Filter on `pending`, `generating`, `completed`, `failed`. |
| `model_id` | string | — | Filter to a single model. |
| `cursor` | string | — | Opaque pagination cursor from the previous response. |

### Response `200`

```json
{
  "generations": [
    {
      "id": "JWr5N6X9ZTqf8jD2LmQb",
      "status": "completed",
      "content_url": "https://storage.googleapis.com/generations/JWr5N6X9ZTqf8jD2LmQb",
      "content_mime_type": "image/png"
    }
  ],
  "next_cursor": "eyJ...",
  "has_more": true
}
```

Each entry has the same status-discriminated shape as the get response. Results are newest first. Treat `cursor` as opaque and stop when `has_more` is false.

## Media references

Every media-valued field takes a reference object tagged with `type`, never raw bytes. The three kinds are interchangeable wherever a reference is accepted.

| `type` | Points at | Fields |
|--------|-----------|--------|
| `generation` | Output of an earlier generation | `generation_id` |
| `asset` | A file uploaded to the assets API | `asset_id` |
| `inline_base64` | Media encoded into the request body | `content_base64`, `mime_type` |

| Reference | Accepted `mime_type` |
|-----------|----------------------|
| Image | `image/jpeg`, `image/png`, `image/webp`, `image/heic`, `image/heif` |
| Audio | `audio/mpeg`, `audio/wav` |
| Video | `video/mp4`, `video/quicktime`, `video/webm` |

Inline content is capped at **25 MB per reference after decoding**, and is stored as an ephemeral asset with no retention guarantee — it may be deleted once the generation completes. Upload to the assets API instead for anything reused or larger.

A `generation` reference to a generation that has not completed fails the dependent generation with `dependency_failed`. Wait for the referenced generation to reach `completed` first.

## Assets

Workspace-scoped uploads that persist until deleted. Requires a Pro plan or above, same as generation.

### Upload

`POST /v1/assets` — multipart form.

| Field | Type | Required |
|-------|------|----------|
| `asset` | file | Yes |
| `name` | string | Yes |

Response:

```json
{
  "asset_id": "5xM2KqOnZyce22SPZ9d4",
  "name": "lighthouse.png",
  "mime_type": "image/png",
  "created_at_unix": 1721520000,
  "content_url": "https://storage.googleapis.com/assets/5xM2KqOnZyce22SPZ9d4"
}
```

`content_url` is signed for about an hour and is `null` while the upload is still processing. Fetch the asset again for a fresh URL.

```bash
curl -X POST "https://api.elevenlabs.io/v1/assets" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" \
  -F "asset=@lighthouse.png" \
  -F "name=lighthouse.png"
```

### List, get, delete

`GET /v1/assets` accepts `page_size` (1–100, default 30), `search` (filter by name), and `cursor`. Results are newest first.

```python
page = elevenlabs.assets.list(page_size=20, search="lighthouse")
for asset in page.assets:
    print(asset.asset_id, asset.name, asset.mime_type)

if page.has_more:
    page = elevenlabs.assets.list(page_size=20, search="lighthouse", cursor=page.next_cursor)

asset = elevenlabs.assets.get("5xM2KqOnZyce22SPZ9d4")
elevenlabs.assets.delete("5xM2KqOnZyce22SPZ9d4")
```

```typescript
let page = await elevenlabs.assets.list({ pageSize: 20, search: "lighthouse" });
for (const asset of page.assets) {
  console.log(asset.assetId, asset.name, asset.mimeType);
}

if (page.hasMore) {
  page = await elevenlabs.assets.list({ pageSize: 20, search: "lighthouse", cursor: page.nextCursor });
}

const asset = await elevenlabs.assets.get("5xM2KqOnZyce22SPZ9d4");
await elevenlabs.assets.delete("5xM2KqOnZyce22SPZ9d4");
```

Deleting an asset does not affect generations that already used it.

### Storage limits

Only uploaded files count toward the limit; generated outputs do not.

| Plan | Asset storage |
|------|---------------|
| Pro | 11 GB |
| Scale | 33 GB |
| Business | 111 GB |
| Enterprise | 333 GB |

An upload that would exceed the limit is rejected with `asset_storage_limit_exceeded` before the file is read.

## Webhooks

### Setup

1. Create a webhook with a public HTTPS callback at [Developers → Webhooks](https://elevenlabs.io/app/developers/webhooks) and keep the signing secret.
2. Subscribe it to **Image & Video API generation completed** — the `flows` event. A webhook that exists but is not subscribed is never called.

Via the API, pass the event to [Update workspace webhook](https://elevenlabs.io/docs/api-reference/webhooks/update):

```json
{ "events": ["flows"] }
```

Requires the Webhooks Manage permission or workspace admin. A single event accepts up to 10 webhooks; beyond that the request fails with `too_many_webhooks`.

### Requesting delivery

Add a `webhook` object to the create request:

```json
{ "webhook": { "type": "all" } }
{ "webhook": { "type": "ids", "ids": ["Q8mVr2LpXcT4nB6yJdKw"] } }
```

`{"type": "all"}` reaches every webhook subscribed to generation events, which keeps the request stable as webhooks are added or replaced. The target is validated **before** the generation starts:

| Error status | Cause |
|--------------|-------|
| `no_webhooks_configured` | Delivery to all webhooks was requested, but the workspace has none |
| `invalid_webhook_id` | A listed webhook is not subscribed to generation events, or no longer exists |
| `webhook_disabled` | A targeted webhook is disabled, manually or automatically after failures |

### Payload

The `data` object is exactly the terminal GET response, so one parsing path covers polling and webhooks.

```json
{
  "type": "flows_generation",
  "event_timestamp": 1739721600,
  "data": {
    "id": "JWr5N6X9ZTqf8jD2LmQb",
    "status": "completed",
    "content_url": "https://storage.googleapis.com/generations/JWr5N6X9ZTqf8jD2LmQb",
    "content_mime_type": "video/mp4"
  }
}
```

```json
{
  "type": "flows_generation",
  "event_timestamp": 1739721600,
  "data": {
    "id": "JWr5N6X9ZTqf8jD2LmQb",
    "status": "failed",
    "failure_reason": "timeout",
    "error_message": "Timed out while processing. You were not charged for this generation."
  }
}
```

`completed` and `failed` are the only statuses a webhook can carry. `content_url` expires roughly an hour after the event is sent.

### Handler — Python (FastAPI)

```python
import os

import requests
from dotenv import load_dotenv
from elevenlabs.client import ElevenLabs
from elevenlabs.errors import BadRequestError
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

load_dotenv()

app = FastAPI()
elevenlabs = ElevenLabs(api_key=os.getenv("ELEVENLABS_API_KEY"))
WEBHOOK_SECRET = os.getenv("WEBHOOK_SECRET")


@app.post("/webhook/flows")
async def receive_generation(request: Request):
    payload = await request.body()
    signature = request.headers.get("elevenlabs-signature")

    try:
        event = elevenlabs.webhooks.construct_event(
            rawBody=payload.decode("utf-8"),
            sig_header=signature,
            secret=WEBHOOK_SECRET,
        )
    except BadRequestError:
        return JSONResponse(content={"error": "Invalid signature"}, status_code=401)

    # construct_event returns a parsed dict, not an object with attributes.
    if event.get("type") != "flows_generation":
        return {"status": "ignored"}

    generation = event["data"]
    if generation["status"] == "completed":
        media = requests.get(generation["content_url"]).content
        with open(f"{generation['id']}.mp4", "wb") as f:
            f.write(media)
    else:
        print(f"Generation {generation['id']} failed: {generation['failure_reason']}")

    return {"status": "received"}
```

Note the Python parameter names: `rawBody`, `sig_header`, `secret` — **not** `payload` / `signature`.

### Handler — TypeScript (Express)

```typescript
import { ElevenLabsClient } from "@elevenlabs/elevenlabs-js";
import "dotenv/config";
import express from "express";
import { writeFile } from "fs/promises";

const elevenlabs = new ElevenLabsClient();
const app = express();
const WEBHOOK_SECRET = process.env.WEBHOOK_SECRET;

// The raw body is required: verification runs over the exact bytes sent.
app.post("/webhook/flows", express.raw({ type: "application/json" }), async (req, res) => {
  const signature = req.headers["elevenlabs-signature"] as string;

  let event;
  try {
    event = await elevenlabs.webhooks.constructEvent(
      req.body.toString(),
      signature,
      WEBHOOK_SECRET
    );
  } catch {
    return res.status(401).json({ error: "Invalid signature" });
  }

  if (event.type !== "flows_generation") {
    return res.status(200).json({ received: true });
  }

  const generation = event.data;
  if (generation.status === "completed") {
    const response = await fetch(generation.content_url);
    await writeFile(`${generation.id}.mp4`, Buffer.from(await response.arrayBuffer()));
  } else {
    console.error(`Generation ${generation.id} failed: ${generation.failure_reason}`);
  }

  res.status(200).json({ received: true });
});

app.listen(3000);
```

Both examples download inside the request for brevity. A large video can outlast the delivery timeout — in production, hand the generation ID to a queue and return 2xx immediately. The signed URL stays valid for about an hour, which is ample for a background worker.

### Delivery behavior

Each generation delivers exactly one terminal event per targeted webhook. Delivery is independent of the generation: an unreachable webhook does not affect the result, which stays available from the GET and list endpoints. Return 2xx promptly — repeated failures auto-disable a webhook, and a disabled webhook causes later generations targeting it to be rejected at create time. Deduplicate on the generation `id`.

Where a missed result is unacceptable, treat webhooks as the fast path and reconcile periodically with `flows.image.list` / `flows.video.list` filtered on `status`.

## Error handling

### Create-time errors

Known fields are validated before the generation starts, so parameter mistakes, unknown fields, and bad webhook targets fail the create call outright — nothing is generated and nothing is charged. Common HTTP statuses: `401` (invalid key), `403` (plan or permission missing), `422` (invalid parameters), `429` (rate limit).

### Generation failures

A generation that starts and then fails returns `status: "failed"` with a reason. Failed generations incur no charges.

| `failure_reason` | Cause |
|------------------|-------|
| `timeout` | The model did not return a result in time |
| `model_error` | Model provider error, or no output produced |
| `moderated` | Prompt or input rejected by content moderation |
| `invalid_parameters` | Parameters rejected once they reached the model |
| `dependency_failed` | A referenced generation did not complete |
| `charging_failed` | The workspace could not be charged |
| `internal_error` | Unexpected error |

```python
result = wait_for(elevenlabs, generation.id, kind="video", interval=10)

if result.status == "failed":
    if result.failure_reason == "moderated":
        raise ValueError(f"Rewrite the prompt: {result.error_message}")
    raise RuntimeError(f"{result.failure_reason}: {result.error_message}")
```

```typescript
if (result.status === "failed") {
  if (result.failureReason === "moderated") {
    throw new Error(`Rewrite the prompt: ${result.errorMessage}`);
  }
  throw new Error(`${result.failureReason}: ${result.errorMessage}`);
}
```
