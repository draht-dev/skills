# Models

Each model accepts **only its own parameters**. Unknown fields are rejected before the generation starts, so a mismatched parameter is a create-time error, never a charged failure.

- **REST / TypeScript** select the model with a `model_id` / `modelId` string.
- **Python** selects it with a per-model request class passed as `request=...`.

## Table of Contents

- [Image models](#image-models)
- [Video models](#video-models)
- [Python request classes](#python-request-classes)
- [Reference-field constraints](#reference-field-constraints)
- [Picking a model](#picking-a-model)

## Image models

All image models take `prompt` (required) and an optional `webhook`. Output is PNG.

| `model_id` | Reference images | Aspect ratios (default `16:9` unless noted) | Resolution | Other |
|-----------|------------------|---------------------------------------------|------------|-------|
| `gpt-image-1` | up to 5, plus `mask` | `1:1` (default), `3:2`, `2:3` | — | `quality` (`low`/`medium`/`high`, default `medium`), `background` (`transparent`/`opaque`/`auto`, default `auto`) |
| `gpt-image-1.5` | up to 5, plus `mask` | `1:1` (default), `3:2`, `2:3` | — | `quality`, `background` — same as above |
| `gpt-image-2` | up to 10, plus `mask` | `auto`, `1:1`, `4:5`, `5:4`, `3:4`, `4:3`, `2:3`, `3:2`, `1:2`, `2:1`, `9:16`, `16:9`, `21:9`, `1:3`, `3:1` | `1K` (default), `2K`, `4K` | `quality` (default `medium`) |
| `gemini-2.5-flash-image` | up to 5 | `auto`, `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9` | — | — |
| `gemini-3-pro-image` | up to 10 | same as 2.5 Flash | `1K` (default), `2K`, `4K` | — |
| `gemini-3.1-flash-image` | up to 14 | Gemini set plus `1:4`, `4:1`, `1:8`, `8:1` | `512`, `1K` (default), `2K`, `4K` | — |
| `gemini-3.1-flash-lite-image` | up to 14 | Gemini set | `1K` only | — |
| `bytedance-seedream-5-lite` * | up to 10 | `auto`, `1:1`, `3:4`, `16:9`, `4:3`, `9:16` | `2K` (default), `3K` | `seed` |
| `bytedance-seedream-5-pro` * | up to 10 | same as Seedream Lite | `1K`, `2K` | `seed` |

\* Disabled by default — request access via support.

## Video models

All video models take an optional `webhook`. Output is MP4.

| `model_id` | Media inputs | `duration_secs` | Aspect ratios | Resolution | Other |
|-----------|--------------|-----------------|---------------|------------|-------|
| `veo-3.1-generate-001` | `start_frame`, `end_frame`, up to 3 `images` (each with a `role`) | `4`, `6`, `8` (default `8`) | `16:9` (default), `9:16` | `720p` (default), `1080p`, `4K` | `generate_audio` (default `true`), `enhance_prompt` (default `true`), `negative_prompt`, `seed` |
| `veo-3.1-fast-generate-001` | same as Veo 3.1 | `4`, `6`, `8` (default `8`) | `16:9`, `9:16` | `720p`, `1080p`, `4K` | same as Veo 3.1 |
| `bytedance-seedance-v2` * | `start_frame`, `end_frame`, ≤9 `images`, ≤3 `videos`, ≤3 `audios` | 4–15 (default `5`) | `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` | `480p`, `720p` (default), `1080p`, `4k` | `generate_audio` (default `true`), `seed` |
| `bytedance-seedance-v2-fast` * | same as Seedance 2.0 | 4–15 (default `5`) | same | `480p`, `720p` | `generate_audio`, `seed` |
| `bytedance-seedance-v2-mini` * | same as Seedance 2.0 | 4–15 (default `5`) | same | `480p`, `720p` | `generate_audio`, `seed` |
| `bytedance-seedance-v2.5` * | `start_frame`, `end_frame`, ≤30 `images`, ≤10 `videos`, ≤10 `audios` | 4–30 (default `5`) | same | `480p`, `720p` (default), `1080p` | `generate_audio` (default `true`) |
| `creatify-aurora` | `image` **(required)**, `audio` **(required)** | — | — | `480p`, `720p` (default) | `guidance_scale`, `audio_guidance_scale` |

\* Disabled by default — request access via support.

`veo-3.1-*` and Seedance take `prompt` as a required field. `creatify-aurora` takes no prompt — it animates the supplied character `image` to match the supplied speech `audio`.

## Python request classes

Pass these to `flows.image.create(request=...)` / `flows.video.create(request=...)`.

| `model_id` | Python class |
|-----------|--------------|
| `gpt-image-1` | `ImageGenerationRequest_GptImage1` |
| `gpt-image-1.5` | `ImageGenerationRequest_GptImage15` |
| `gpt-image-2` | `ImageGenerationRequest_GptImage2` |
| `gemini-2.5-flash-image` | `ImageGenerationRequest_Gemini25FlashImage` |
| `gemini-3-pro-image` | `ImageGenerationRequest_Gemini3ProImage` |
| `gemini-3.1-flash-image` | `ImageGenerationRequest_Gemini31FlashImage` |
| `gemini-3.1-flash-lite-image` | `ImageGenerationRequest_Gemini31FlashLiteImage` |
| `bytedance-seedream-5-lite` | `ImageGenerationRequest_BytedanceSeedream5Lite` |
| `bytedance-seedream-5-pro` | `ImageGenerationRequest_BytedanceSeedream5Pro` |
| `veo-3.1-generate-001` | `VideoGenerationRequest_Veo31Generate001` |
| `veo-3.1-fast-generate-001` | `VideoGenerationRequest_Veo31FastGenerate001` |
| `bytedance-seedance-v2` | `VideoGenerationRequest_BytedanceSeedance2` |
| `bytedance-seedance-v2-fast` | `VideoGenerationRequest_BytedanceSeedance2Fast` |
| `bytedance-seedance-v2-mini` | `VideoGenerationRequest_BytedanceSeedance2Mini` |
| `bytedance-seedance-v2.5` | `VideoGenerationRequest_BytedanceSeedance25` |
| `creatify-aurora` | `VideoGenerationRequest_CreatifyAurora` |

Reference wrappers follow the same pattern: `ImageReference_Generation`, `ImageReference_Asset`, `ImageReference_InlineBase64`, and the `Audio*` / `Video*` equivalents. Webhook targets are `WebhookTarget_All` and `WebhookTarget_Ids`.

If an import name is not found in the installed SDK version, check `dir(elevenlabs)` for the exact spelling — class names track the model IDs and shift as models are added.

## Reference-field constraints

Field names describe the role the media plays: `start_frame` / `end_frame` bound a video, `image` / `audio` are the required inputs of a lip-sync model, and the plurals `images` / `videos` / `audios` are free-form reference material. An `end_frame` always requires a `start_frame`. Violating a constraint returns a validation error naming the field — the generation never starts and is never charged.

### Veo 3.1

Each entry in `images` wraps the reference **together with its role**:

```json
{
  "images": [
    { "image": { "type": "asset", "asset_id": "5xM2KqOnZyce22SPZ9d4" }, "role": "subject" },
    { "image": { "type": "asset", "asset_id": "7pQ4LnBvXkR2mT9wYcHd" }, "role": "style" }
  ]
}
```

`subject` places the image's subject or scene elements into the video; `style` transfers its visual style. Reference images **cannot** be combined with `start_frame` or `end_frame`, and require the 8-second duration.

### Seedance 2.0 (`v2`, `v2-fast`, `v2-mini`)

- References cannot be combined with `start_frame` or `end_frame`.
- Reference audio requires at least one reference image or video (e.g. to drive lip-sync).
- The combined number of reference files must not exceed 12.

### Seedance 2.5

Raises the caps to 30 `images`, 10 `videos`, 10 `audios` with no combined total, and drops the rule that reference audio needs an accompanying image or video — audio-only input is accepted. References still cannot be combined with `start_frame` or `end_frame`.

### GPT Image

`mask` sits alongside `images`. **Fully transparent areas of the mask mark where the first reference image may be edited.** A mask without reference images is rejected.

## Picking a model

| Need | Model |
|------|-------|
| Best image quality, up to 4K | `gemini-3-pro-image` |
| Fast, cheap image iteration; extreme aspect ratios (`8:1`, `1:8`) | `gemini-3.1-flash-image` |
| Cheapest image pass | `gemini-3.1-flash-lite-image` |
| Masked inpainting / editing an existing photo | `gpt-image-2` |
| Transparent background (logo, sticker, cutout) | `gpt-image-1.5` or `gpt-image-1` with `background: "transparent"` |
| Cinematic video with native audio | `veo-3.1-generate-001` |
| Same, faster and cheaper for drafts | `veo-3.1-fast-generate-001` |
| Clips longer than 8 s, or many reference inputs | `bytedance-seedance-v2.5` *(access required)* |
| Talking-head lip-sync from a still + speech track | `creatify-aurora` |

Pair `creatify-aurora` with the `text-to-speech` skill to produce the speech track, or with `dubbing` to lip-sync a localized version.
