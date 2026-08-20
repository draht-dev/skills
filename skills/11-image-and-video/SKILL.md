---
name: 11-image-and-video
description: Generate images and videos from text prompts and reference media using the ElevenLabs Image & Video API (flows). Use when creating AI images, generating or animating video clips, editing images with masks or reference photos, building image-to-video pipelines, lip-syncing a character image to audio, or collecting results via polling or webhooks.
license: MIT
compatibility: Requires internet access and an ElevenLabs API key (ELEVENLABS_API_KEY). API access requires a Pro plan or above.
metadata: {"openclaw": {"requires": {"env": ["ELEVENLABS_API_KEY"]}, "primaryEnv": "ELEVENLABS_API_KEY"}}
---

# ElevenLabs Image & Video

Generate images and videos from text prompts and reference media. Submit a generation, then collect the result by polling or via webhook.

> **Setup:** See [Installation Guide](references/installation.md). REST base URL is `https://api.elevenlabs.io` with your API key in the `xi-api-key` header; the SDKs read `ELEVENLABS_API_KEY` automatically. For JavaScript, use `@elevenlabs/*` packages only.

> **Access:** API generation requires a **Pro plan or above**, and an API key with the **Image & Video** (Flows) permission. The ByteDance models (Seedream, Seedance) are disabled by default — contact support for access. Enterprise workspaces have all models disabled until an admin enables them.

## How it works

Every generation is asynchronous — **submit, then collect**:

1. **Create** → `POST /v1/flows/image` or `POST /v1/flows/video` returns `{"id": ..., "status": "pending"}` immediately.
2. **Collect** → either poll `GET /v1/flows/{image,video}/{generation_id}`, or opt into a webhook and receive the terminal payload.
3. **Download** → a completed generation carries a `content_url` signed for **about one hour**. Re-fetch the generation for a fresh URL.

Webhook and polling payloads are identical, so one handler covers both.

| Status | Meaning |
|--------|---------|
| `pending` | Queued. Every new generation starts here. |
| `generating` | The model is running. |
| `completed` | Output ready — `content_url` and `content_mime_type` are present. |
| `failed` | No output — `failure_reason` and `error_message` are present. Not charged. |

## Quick Start — Image

### Python

```python
import os
import time

import requests
from elevenlabs import ImageGenerationRequest_Gemini3ProImage
from elevenlabs.client import ElevenLabs

elevenlabs = ElevenLabs(api_key=os.getenv("ELEVENLABS_API_KEY"))

generation = elevenlabs.flows.image.create(
    request=ImageGenerationRequest_Gemini3ProImage(
        prompt="A corgi in a tiny lifeguard chair on a sunlit beach at golden hour, photorealistic",
        aspect_ratio="16:9",
        resolution="2K",
    )
)
print(generation.id, generation.status)

# Poll no more than once every 2 seconds for images
while True:
    result = elevenlabs.flows.image.get(generation.id)
    if result.status in ("completed", "failed"):
        break
    time.sleep(2)

if result.status == "failed":
    raise RuntimeError(f"{result.failure_reason}: {result.error_message}")

with open("corgi.png", "wb") as f:
    f.write(requests.get(result.content_url).content)
```

The Python SDK uses a per-model request class — `ImageGenerationRequest_Gemini3ProImage`, `ImageGenerationRequest_GptImage2`, and so on — instead of a `model_id` string. See [Models](references/models.md) for the full class-name mapping.

### TypeScript

```typescript
import { ElevenLabsClient } from "@elevenlabs/elevenlabs-js";
import { writeFile } from "fs/promises";
import "dotenv/config";

const elevenlabs = new ElevenLabsClient();

const generation = await elevenlabs.flows.image.create({
  modelId: "gemini-3-pro-image",
  prompt: "A corgi in a tiny lifeguard chair on a sunlit beach at golden hour, photorealistic",
  aspectRatio: "16:9",
  resolution: "2K",
});

let result = await elevenlabs.flows.image.get(generation.id);
while (result.status === "pending" || result.status === "generating") {
  await new Promise((resolve) => setTimeout(resolve, 2000));
  result = await elevenlabs.flows.image.get(generation.id);
}

if (result.status === "failed") {
  throw new Error(`${result.failureReason}: ${result.errorMessage}`);
}

const response = await fetch(result.contentUrl);
await writeFile("corgi.png", Buffer.from(await response.arrayBuffer()));
```

### cURL

```bash
# Submit
curl -X POST "https://api.elevenlabs.io/v1/flows/image" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "model_id": "gemini-3-pro-image",
    "prompt": "A corgi in a tiny lifeguard chair on a sunlit beach at golden hour, photorealistic",
    "aspect_ratio": "16:9",
    "resolution": "2K"
  }'
# => {"id": "JWr5N6X9ZTqf8jD2LmQb", "status": "pending"}

# Collect
curl "https://api.elevenlabs.io/v1/flows/image/JWr5N6X9ZTqf8jD2LmQb" \
  -H "xi-api-key: $ELEVENLABS_API_KEY"
# => {"id": "...", "status": "completed",
#     "content_url": "https://storage.googleapis.com/generations/...",
#     "content_mime_type": "image/png"}
```

## Quick Start — Video

Video is the same shape on `/v1/flows/video`, outputs MP4, and takes several minutes. **Poll no more than once every 10 seconds**, or use a webhook.

### Python

```python
from elevenlabs import VideoGenerationRequest_Veo31FastGenerate001, WebhookTarget_All

generation = elevenlabs.flows.video.create(
    request=VideoGenerationRequest_Veo31FastGenerate001(
        prompt="A corgi rides a tiny surfboard across a sunlit wave at golden hour, cinematic",
        duration_secs=8,
        aspect_ratio="16:9",
        resolution="1080p",
        generate_audio=True,
        webhook=WebhookTarget_All(),
    )
)
print(generation.id)
```

### TypeScript

```typescript
const generation = await elevenlabs.flows.video.create({
  modelId: "veo-3.1-fast-generate-001",
  prompt: "A corgi rides a tiny surfboard across a sunlit wave at golden hour, cinematic",
  durationSecs: 8,
  aspectRatio: "16:9",
  resolution: "1080p",
  generateAudio: true,
  webhook: { type: "all" },
});
```

### cURL

```bash
curl -X POST "https://api.elevenlabs.io/v1/flows/video" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "model_id": "veo-3.1-fast-generate-001",
    "prompt": "A corgi rides a tiny surfboard across a sunlit wave at golden hour, cinematic",
    "duration_secs": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "generate_audio": true
  }'
```

## Choosing a model

| Need | Model |
|------|-------|
| High-quality image, up to 4K, 10 reference images | `gemini-3-pro-image` |
| Fast/cheap image iteration, many references, wide aspect ratios | `gemini-3.1-flash-image` |
| Image editing with a mask, transparent background | `gpt-image-2` (or `gpt-image-1.5`) |
| Cinematic video with native audio | `veo-3.1-generate-001` |
| Same, faster and cheaper | `veo-3.1-fast-generate-001` |
| Long clips (up to 30 s), many reference images/videos/audios | `bytedance-seedance-v2.5` *(access required)* |
| Lip-sync a still character image to a speech track | `creatify-aurora` |

Every model accepts **only its own parameters** — unknown fields are rejected before generation starts. See [Models](references/models.md) for per-model parameters and defaults, and [API Reference](references/api-reference.md) for the endpoint schemas.

## Reference media

Media-valued fields (`images`, `start_frame`, `end_frame`, `mask`, `videos`, `audios`, `image`, `audio`) take a **reference object**, never raw bytes:

| `type` | Points at | Fields |
|--------|-----------|--------|
| `generation` | The output of an earlier generation | `generation_id` |
| `asset` | A file uploaded to the assets API | `asset_id` |
| `inline_base64` | Media encoded into the request body | `content_base64`, `mime_type` |

The three are interchangeable wherever a reference is accepted.

### Chain image → video

The cheapest pipeline: nothing is uploaded, the still is used directly as the video's first frame.

```python
from elevenlabs import (
    ImageGenerationRequest_Gemini3ProImage,
    ImageReference_Generation,
    VideoGenerationRequest_Veo31FastGenerate001,
)

still = elevenlabs.flows.image.create(
    request=ImageGenerationRequest_Gemini3ProImage(
        prompt="A lighthouse on a cliff at dawn, heavy fog rolling in from the sea",
        aspect_ratio="16:9",
    )
)
# Wait for `still` to complete before referencing it
clip = elevenlabs.flows.video.create(
    request=VideoGenerationRequest_Veo31FastGenerate001(
        prompt="The fog thickens and the beam sweeps across the water",
        start_frame=ImageReference_Generation(generation_id=still.id),
        duration_secs=8,
    )
)
```

```typescript
const still = await elevenlabs.flows.image.create({
  modelId: "gemini-3-pro-image",
  prompt: "A lighthouse on a cliff at dawn, heavy fog rolling in from the sea",
  aspectRatio: "16:9",
});
// Wait for `still` to complete before referencing it

const clip = await elevenlabs.flows.video.create({
  modelId: "veo-3.1-fast-generate-001",
  prompt: "The fog thickens and the beam sweeps across the water",
  startFrame: { type: "generation", generationId: still.id },
  durationSecs: 8,
});
```

**Wait for the referenced generation to reach `completed` first** — submitting the dependent generation early fails it with `dependency_failed`.

### Upload an asset

Use an asset when the media comes from outside ElevenLabs and is reused across generations. Assets are workspace-scoped and persist until deleted.

```python
with open("lighthouse.png", "rb") as f:
    asset = elevenlabs.assets.create(asset=f, name="lighthouse.png")

clip = elevenlabs.flows.video.create(
    request=VideoGenerationRequest_Veo31FastGenerate001(
        prompt="The beam sweeps across the water as the fog thickens",
        start_frame=ImageReference_Asset(asset_id=asset.asset_id),
    )
)
```

```typescript
const asset = await elevenlabs.assets.create({
  asset: createReadStream("lighthouse.png"),
  name: "lighthouse.png",
});

const clip = await elevenlabs.flows.video.create({
  modelId: "veo-3.1-fast-generate-001",
  prompt: "The beam sweeps across the water as the fog thickens",
  startFrame: { type: "asset", assetId: asset.assetId },
});
```

### Pass media inline

Avoids an upload for one-off inputs. Capped at **25 MB per reference after decoding**; inline media is stored ephemerally and may be deleted once the generation completes.

```python
import base64

with open("headshot.jpg", "rb") as f:
    encoded = base64.b64encode(f.read()).decode()

generation = elevenlabs.flows.image.create(
    request=ImageGenerationRequest_GptImage2(
        prompt="Replace the background with a softly lit studio backdrop",
        images=[
            ImageReference_InlineBase64(content_base64=encoded, mime_type="image/jpeg")
        ],
    )
)
```

```typescript
const encoded = (await readFile("headshot.jpg")).toString("base64");

const generation = await elevenlabs.flows.image.create({
  modelId: "gpt-image-2",
  prompt: "Replace the background with a softly lit studio backdrop",
  images: [{ type: "inline_base64", contentBase64: encoded, mimeType: "image/jpeg" }],
});
```

Accepted MIME types — images: `image/jpeg`, `image/png`, `image/webp`, `image/heic`, `image/heif`. Audio: `audio/mpeg`, `audio/wav`. Video: `video/mp4`, `video/quicktime`, `video/webm`.

See [API Reference](references/api-reference.md#assets) for listing, retrieving, and deleting assets, plus per-plan storage limits.

## Webhooks

Preferred for video, where a generation can run for minutes. Add a `webhook` object to the create request; ElevenLabs sends a `flows_generation` event once the generation reaches `completed` or `failed`.

**Before you begin:** create a webhook with a public HTTPS callback at [Developers → Webhooks](https://elevenlabs.io/app/developers/webhooks) and subscribe it to **Image & Video API generation completed** (the `flows` event). A create request that asks for webhook delivery when no webhook is subscribed is **rejected** with `no_webhooks_configured`.

```python
webhook = WebhookTarget_All()                            # every subscribed webhook
webhook = WebhookTarget_Ids(ids=["Q8mVr2LpXcT4nB6yJdKw"])  # specific webhooks
```

```typescript
const webhook = { type: "all" };
const webhook = { type: "ids", ids: ["Q8mVr2LpXcT4nB6yJdKw"] };
```

Payload — the `data` object is exactly the terminal GET response:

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

Handler rules:

- **Always verify the signature** with `webhooks.construct_event` (Python: `rawBody`, `sig_header`, `secret`) / `webhooks.constructEvent` (JS: raw body string, signature, secret) against the `ElevenLabs-Signature` header. Preserve the **raw** body — verification runs over the exact bytes.
- Return 2xx promptly and download in a background worker; a large video download inside the request can outlast the delivery timeout.
- Deduplicate on `data.id` and keep the handler idempotent.
- Repeated failures auto-disable a webhook, and later generations targeting it are rejected at create time (`webhook_disabled`).
- For workflows where a missed result is unacceptable, treat webhooks as the fast path and reconcile with `flows.image.list` / `flows.video.list` filtered on `status`.

See [API Reference](references/api-reference.md#webhooks) for the full handler examples and error table.

## Polling guidelines

- Images: no more than once every **2 seconds**. Video: no more than once every **10 seconds**.
- Back off when a generation runs long — double the interval up to about a minute.
- Add a timeout ceiling so the loop is bounded.
- Aggressive polling risks `429`; use exponential backoff on rate limits.

## Listing generations

```python
page = elevenlabs.flows.image.list(page_size=20, status="completed")
for item in page.generations:
    print(item.id, item.content_url)

while page.has_more:
    page = elevenlabs.flows.image.list(page_size=20, status="completed", cursor=page.next_cursor)
```

```typescript
let page = await elevenlabs.flows.image.list({ pageSize: 20, status: "completed" });
for (const item of page.generations) {
  console.log(item.id, item.contentUrl);
}
while (page.hasMore) {
  page = await elevenlabs.flows.image.list({
    pageSize: 20,
    status: "completed",
    cursor: page.nextCursor,
  });
}
```

`page_size` is 1–100 (default 30), results are newest first, and `cursor` is opaque — stop when `has_more` is false. Filter with `status` and `model_id`.

## Failure handling

Failed generations produce no output and **incur no charges**.

```json
{
  "id": "JWr5N6X9ZTqf8jD2LmQb",
  "status": "failed",
  "failure_reason": "moderated",
  "error_message": "The prompt was rejected by content moderation. You were not charged for this generation."
}
```

| `failure_reason` | Cause |
|------------------|-------|
| `timeout` | The model did not return a result in time |
| `model_error` | Model provider error, or no output produced |
| `moderated` | Prompt or input rejected by content moderation |
| `invalid_parameters` | Parameters rejected once they reached the model |
| `dependency_failed` | A referenced generation did not complete |
| `charging_failed` | The workspace could not be charged |
| `internal_error` | Unexpected error |

Known-field validation happens **before** generation starts, so parameter mistakes surface as a create-time error rather than a charged failure.

## Billing

Generations are charged in credits. Cost depends on the model, its parameters (resolution, duration), and its inputs; API pricing matches the ElevenLabs app. Only failed generations are free.

## References

- [Installation Guide](references/installation.md)
- [Models](references/models.md) — per-model parameters, defaults, and SDK class names
- [API Reference](references/api-reference.md) — endpoints, schemas, assets, webhooks
