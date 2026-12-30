# Kie.ai Official n8n Multimodal Workflow Templates

Ready-to-import [n8n](https://n8n.io) v1 workflow templates powered by a single [Kie.ai](https://kie.ai) API key. All templates use standard built-in `n8n-nodes-base.httpRequest` nodes with Header Auth, so they run out of the box on both **n8n Cloud** and self-hosted Docker deployments without installing custom community nodes.

---

## Included Workflows

| Workflow File | Pipeline | Endpoints Used |
|---|---|---|
| [`workflows/01-faceless-shorts-sonnet56-tts-kling45.json`](./workflows/01-faceless-shorts-sonnet56-tts-kling45.json) | **Automated Faceless Shorts Pipeline**: Script generation -> Voiceover synthesis -> 9:16 1080p video rendering | `claude-sonnet-5-6` (`/anthropic/v1/messages`) -> `elevenlabs/text-to-speech-v4-turbo` -> `kling-4.5-preview/text-to-video` |
| [`workflows/02-ecommerce-product-photo-removebg-nb3-upscale.json`](./workflows/02-ecommerce-product-photo-removebg-nb3-upscale.json) | **E-Commerce Product Photography Pipeline**: Background removal -> Studio scene relighting -> 4K upscale | `recraft/remove-background` -> `nano-banana-3` -> `kie/image-upscale` |
| [`workflows/03-meeting-diarization-nemotron-sonnet56.json`](./workflows/03-meeting-diarization-nemotron-sonnet56.json) | **Meeting Transcription, Speaker Diarization & Structured Minutes** | `nvidia/nemotron-3-5-transcribe` -> `claude-sonnet-5-6` (`/anthropic/v1/messages`) |
| [`workflows/04-dtc-product-url-to-ugc-video-ads-factory.json`](./workflows/04-dtc-product-url-to-ugc-video-ads-factory.json) | **DTC & AI UGC Video Ad Factory**: Hook script -> Label-locked SKU first frame -> UGC voiceover -> 9:16 synced video + royalty-free ad BGM | `claude-sonnet-5-6` -> `nano-banana-3` -> `google/gemini-3-8-flash-tts` -> `muse/video-2-0` + `ai-music-api/generate` |
| [`workflows/05-telegram-bot-multimodal-kie-stars.json`](./workflows/05-telegram-bot-multimodal-kie-stars.json) | **Telegram Multimodal Bot & Stars Billing**: Telegram Webhook + Stars (`XTR`) checkout -> unified video, image, avatar, music & LLM routing | `muse/video-2-0`, `nano-banana-3`, `omnihuman-2-0`, `ai-music-api/generate`, `claude-sonnet-5-6` |
| [`workflows/06-supabase-edge-kie-async-webhook-bridge.json`](./workflows/06-supabase-edge-kie-async-webhook-bridge.json) | **Supabase & Lovable Timeout-Free Async Bridge**: Instant `202 Accepted` dispatch + background `recordInfo` fallback with explicit `success` & `$0.00 fail` refund branches | `muse/video-2-0`, `kling-4.5-preview/draft-to-video`, `nano-banana-3`, `omnihuman-2-0`, `ai-music-api/generate` |

---

## Setup in n8n (60 Seconds)

1. Generate an API key at [https://kie.ai/api-key](https://kie.ai/api-key).
2. In n8n, open **Credentials -> Add Credential -> Header Auth**:
   - **Name**: `Authorization`
   - **Value**: `Bearer YOUR_KIE_API_KEY`
3. Open **Workflows -> Import from File**, select any `.json` file from `workflows/`, and bind the `Header Auth` credential to the HTTP Request nodes.

## Documentation

- Kie.ai API Reference: [https://docs.kie.ai](https://docs.kie.ai)
- Live Model Latency & Pricing Benchmarks: [https://kie.ai/benchmarks](https://kie.ai/benchmarks)

## License

MIT — see [LICENSE](./LICENSE).
