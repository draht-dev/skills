# Installation

## JavaScript / TypeScript

```bash
npm install @elevenlabs/elevenlabs-js dotenv
```

> **Important:** Always use `@elevenlabs/elevenlabs-js`. The old `elevenlabs` npm package (v1.x) is deprecated and should not be used.

```javascript
import { ElevenLabsClient } from "@elevenlabs/elevenlabs-js";
import "dotenv/config";

// Option 1: Environment variable (recommended)
// Set ELEVENLABS_API_KEY in your environment
const client = new ElevenLabsClient();

// Option 2: Pass directly
const client = new ElevenLabsClient({ apiKey: "your-api-key" });
```

## Python

```bash
pip install elevenlabs python-dotenv requests
```

```python
from elevenlabs.client import ElevenLabs

# Option 1: Environment variable (recommended)
# Set ELEVENLABS_API_KEY in your environment
client = ElevenLabs()

# Option 2: Pass directly
client = ElevenLabs(api_key="your-api-key")
```

`requests` is only needed to download the signed `content_url` returned by a completed generation.

## cURL / REST API

Set your API key as an environment variable:

```bash
export ELEVENLABS_API_KEY="your-api-key"
```

Include it in requests via the `xi-api-key` header:

```bash
curl -X POST "https://api.elevenlabs.io/v1/flows/image" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_id": "gemini-3-pro-image", "prompt": "A lighthouse at dawn"}'
```

## Getting an API Key

1. Sign up at [elevenlabs.io](https://elevenlabs.io)
2. Go to [API Keys](https://elevenlabs.io/app/settings/api-keys)
3. Click **Create API Key**
4. Grant it the **Image & Video** (Flows) permission
5. Copy and store securely

Or use the `setup-api-key` skill for guided setup.

## Plan requirements

| Capability | Requirement |
|------------|-------------|
| Image generation in the app | Free plan, 3 requests/day |
| Video generation in the app | Any paid plan |
| **Generation via the API** | **Pro plan or above** |
| Assets API | Pro plan or above |

Additional gates to be aware of:

- The API key must carry the **Image & Video / Flows** permission.
- ByteDance models (Seedream, Seedance) are **disabled by default** — contact support for access.
- **Enterprise** workspaces start with all image and video models disabled; a workspace admin must enable them under Model approvals.
- Some models and input-upload capabilities are **restricted in the United States** for regulatory or provider reasons.
- Creating and subscribing webhooks requires the **Webhooks Manage** permission or workspace admin.

## Webhook environment

If you collect results by webhook rather than polling, you also need:

```bash
export WEBHOOK_SECRET="whsec_..."   # signing secret shown when the webhook is created
```

and a publicly reachable HTTPS endpoint. For local development, expose your server with a tunnel such as [ngrok](https://ngrok.com/) and use the HTTPS URL it gives you as the webhook callback.
