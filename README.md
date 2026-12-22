# Veo3 AI for Codex

The Codex plugin marketplace for [Veo3 AI](https://www.veo3ai.io). It ships one plugin,
[`veo3ai`](plugins/veo3ai), connecting Codex to the Veo3 AI MCP server (`2.0.0`)
so you can generate images, videos, audio, upscales, voice changes, cloud sandbox edits and multi-shot video edits directly from a Codex task.

| Install name | Display name | MCP server | Version |
| --- | --- | --- | --- |
| `veo3ai` | Veo3 AI | `https://www.veo3ai.io/mcp` | `2.1.0` |

The plugin connects to a remote Streamable HTTP MCP server over OAuth 2.1 (CIMD / Dynamic Client Registration + PKCE).
It holds no client ID, API keys or local server: every user signs in with their own Veo3 AI account.

## What's included

- **Images** (`generate_image`, `generate_image_batch`): text-to-image and reference-based editing across GPT Image 2.6, Nano Banana (2 / 3 / Pro), FLUX 3.1 and more, up to 4K/8K.
- **Videos** (`generate_video`, `generate_video_batch`, `upscale_video`): text-to-video, image-to-video, reference-to-video, video edit/extend, OmniHuman 2.0 lip sync and Topaz 1080p/2K/4K upscaling across Seedance 2.5, Kling, Wan 3.0, HappyWan, FLUX 3.1 Video, MiniMax H3, Magi 2 and Veo 3.1 Lite.
- **Audio & voice** (`generate_audio`, `generate_audio_batch`, `list_voices`, `voice_change`): speech (`seed-audio-1.0`, `gemini-3.8-flash-tts`), songs and instrumentals (`suno-v6`), and re-voicing audio recordings (`voice_change`).
- **Live model & workflow skills** (`models_explore`, `get_skill`): Codex discovers current models, constraints and the site's live prompt-writing and multi-step production skills directly from the server.
- **Quotes & batching** (`balance`, `transactions`, `estimate_*_cost`, `jobs_wait`): price any request before running, submit using `quote_ref`, and run up to 12 independent jobs in parallel.
- **Local & web media intake** (`media_upload`, `media_confirm`, `media_import_url`, `show_medias`): upload local media and general deliverable files (`pdf`, `zip`, `tar`, `docx`, `csv`, code, etc.) directly via presigned PUT URLs with no artificial file-size cap, or import public HTTPS media URLs up to 100 MB.
- **Cloud Linux sandbox** (`sandbox_exec`): run remote shell commands with preinstalled FFmpeg/ffprobe, ImageMagick, sox, Python (`Pillow`, `faster-whisper`), Node, Playwright and caption fonts for custom media post-production and file packaging, with background job polling, native frame inspection (`image_paths`), and direct presigned upload export (`0.15 credits/min`; runs under 4 minutes round to **0 credits**).
- **Projects, folders & free Canvas composition** (`create_project`, folders/assets tools, `canvas_import_assets`, `canvas_compose`, `canvas_composition_status`, `canvas_open`): organize assets in projects and folders, and assemble multi-shot videos with voiceover, BGM and SFX on your Veo3 AI Canvas at **0 credits**.
- **Codex skill** (`plugins/veo3ai/skills/veo3ai`): lightweight adapter skill that guides Codex through live model/skill discovery, direct local media and file uploads, `jobs_wait` polling, cloud Linux sandbox (`sandbox_exec`), and Canvas workflows without duplicating static model docs.

## Install

### Let Codex do it

Paste this into a Codex task:

```text
Install the Veo3 AI plugin so I can create images, videos and audio here.

1. Add the marketplace: run `codex plugin marketplace add veo3-ai/marketplace --ref main`
2. Install the plugin: run `codex plugin add veo3ai@veo3ai`
3. In a new task, sign in to my Veo3 AI account when asked

Tell me when it's ready to start creating.
```

### Or run it yourself

```bash
codex plugin marketplace add veo3-ai/marketplace --ref main
codex plugin add veo3ai@veo3ai
```

Then start a new Codex task and sign in to Veo3 AI when Codex asks (or from the MCP connections list). The
repository is public, so no GitHub sign-in is needed.

### Other MCP clients

Using Claude, Claude Code, ChatGPT, Cursor, Gemini or Grok? Connect directly to `https://www.veo3ai.io/mcp` (Streamable HTTP + OAuth).
See setup guides at [veo3ai.io/plugin](https://www.veo3ai.io/plugin).

## Use

Ask in plain words, for example:

- "Check my Veo3 AI credit balance and show the current video models"
- "Turn `./product.png` into an 8-second 9:16 video with a slow push-in using Veo3 AI"
- "Generate 4 variations of this sneaker hero shot, upscale the best clip to 4K, and compose a 15-second cut with voiceover and music"

Only starting a generation or running the cloud sandbox spends credits (Canvas video composition is 0 credits; cloud sandbox usage is billed at 0.15 credits/min and runs under 4 minutes round to 0 credits). Codex checks prices before running,
and failed runs are refunded automatically. You can view and revoke connected apps at [veo3ai.io/connected-apps](https://www.veo3ai.io/connected-apps), or from Codex's MCP connections list.

## Update

```bash
codex plugin marketplace upgrade veo3ai
codex plugin add veo3ai@veo3ai
```

Start a new Codex task afterwards. Before sign-in, `POST https://www.veo3ai.io/mcp` answers `401` with `WWW-Authenticate: Bearer`, and
both OAuth well-known endpoints answer `200`; that is expected.

## Uninstall

```bash
codex plugin remove veo3ai
codex plugin marketplace remove veo3ai
```

## Support

- Setup & docs: [https://www.veo3ai.io/plugin](https://www.veo3ai.io/plugin)
- Email: [support@veo3ai.io](mailto:support@veo3ai.io)
- Privacy Policy: [https://www.veo3ai.io/privacy-policy](https://www.veo3ai.io/privacy-policy)
- Terms of Service: [https://www.veo3ai.io/terms-of-service](https://www.veo3ai.io/terms-of-service)
