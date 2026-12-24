> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.fa)

# Infistar Paid Tier: Setup Walkthrough & Model Picks

An optional third-party paid lane: bring one Infistar API key and use stronger text, image and video models in the exact same workflow. The free tier is completely unaffected.

Agnes Video Generator itself is completely free and open source. Infistar is a third-party multi-model API gateway we partner with, wired in as an optional paid tier: one key calls models from many vendors, billed by usage in CNY and charged by Infistar directly — this tool never collects payment or adds markup. Without an Infistar key, every free feature keeps working as before.

> 📖 **Official page:** [Infistar Paid Tier: Setup Walkthrough & Model Picks](https://video.lichuanyang.top/bn/guides/infistar-paid-models)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/guides/infistar-paid-models

## How the two tiers split the work

- **Free · Agnes (default)** — Works out of the box — no payment, no credit card. Start your daily work here.
- **Paid · Infistar (optional)** — A third-party paid service: bring your own Infistar API key, billed per usage. When you want stronger models, switch text / image / video over individually — the workflow stays identical to the free tier.

Switching only changes where models come from — not the task flow, buttons or parameters. Switch back to the free tier any time with one click.

## Setup walkthrough (about 3 minutes)

1. **Create an Infistar account** — Sign up via the exclusive link at the bottom of this page. New users get ¥5 in trial credit — enough for a dozen or so short-video test runs.
2. **Create and copy an API key** — Create an API key (token) in the Infistar console and copy it. The key stays on your own computer or in your browser; it is never uploaded to any server of ours.
3. **Paste the key into the tool** — Web version: workspace “Settings → Advanced: connect Infistar (paid models)”. Downloadable version: “Settings → Provider management → Infistar”. The gateway defaults to the global site infistar.ai/v1; on mainland-China networks you can switch to infistar.cc/v1.
4. **Test the connection and save** — Click “Test connection” — a read-only model-list query that costs nothing. Once it passes, save and the paid tier is ready.
5. **Pick models per type** — Text, image and video can each use the free or the paid tier independently. The dropdowns carry the curated picks (see the tables below); you can also type any model ID from the Infistar catalogue.
6. **Start generating** — The flow is exactly the same as the free tier; every task card shows its tier and model. Done with it? One click switches back to the free tier.

## Model picks (curated by our partner)

These 8 models are Infistar’s recommended lineup for the “script breakdown → storyboard first frames → final video” pipeline, and they are pre-loaded into the tool’s dropdowns. Prices are reference figures provided by Infistar (2026-12-24); the model pages on infistar.cc and your actual bill are authoritative.

### Text · script breakdown / storyboards / subtitles

| Model | Reference price | Best for |
| --- | --- | --- |
| `deepseek-v4.1-flash` | Input ¥0.14 / 1M tokens · output ¥0.57 / 1M tokens | Extremely cheap for batch scripts and everyday storyboards — a solid default text model. |
| `gemini-3.6-flash` | Input ¥0.54 / 1M tokens · output ¥2.68 / 1M tokens | Very reliable multimodal understanding and structured output, for complex storyboards. |

### Image · storyboard first frames / characters / illustrations

| Model | Reference price | Best for |
| --- | --- | --- |
| `gpt-image-2.5-flare` | Per image; 1K from ¥0.02 / image | First choice for batch storyboard frames and illustrations. |
| `gpt-image-2.5-sunburst` | Per image; 1K from ¥0.02 / image | A sibling variant of flare — compare outputs, then stick with the one you like. |
| `gemini-3.1-flash-lite-image` | Input ¥0.81 / 1M tokens · output ¥4.84 / 1M tokens | Built for high-concurrency 1K generation and image editing. |

### Video · text-to-video / image-to-video

| Model | Reference price | Best for |
| --- | --- | --- |
| `doubao-seedance-2.0-mini` | 480p ≈ ¥0.13 / s (5 s ≈ ¥0.64) · 720p ≈ ¥0.29 / s | Best value for frequent, lightweight generation; supports multiple reference assets. |
| `wan3.0-video` | ≈ ¥0.26 / s (5 s ≈ ¥1.32) | Text-to-video, image-to-video and multimodal references. |
| `happywan` | 480p ≈ ¥0.23 / s (5 s ≈ ¥1.15) · 720p ≈ ¥0.46 / s | First/last frames and video extension. |

Reference prices only — the model pages on infistar.cc are authoritative. Failed or cancelled tasks are fully refunded under Infistar’s billing rules.

## How far does the ¥5 trial credit go?

At 480p and 5 seconds per clip (roughly ¥0.6–1.3 each), the ¥5 sign-up credit covers a dozen or so short-video test runs — enough to walk the whole “script → storyboard → final video” pipeline once. After that, a top-up of just a few yuan keeps you going. Tip: validate at low resolution and short duration first, then move to 720p or longer clips once you like the results.

## Good to know

- Infistar is a third-party paid service: Infistar bills you at their list price; this tool never collects payment or adds markup. The free tier and the tool itself are completely unaffected.
- Keys are isolated per tier: your Infistar key only ever goes to the Infistar gateway, and your Agnes key only to Agnes — never crossed.
- If a model errors out or is delisted, pick another recommended model or type a different model ID — the task flow stays the same.
- If the balance runs out or the key expires, tasks fail with a clear error and never auto-switch to the free tier. Switching back to free is always one click.

## Next steps

- [Sign up for Infistar via the exclusive link (¥5 trial credit)](https://www.infistar.cc/register?aff=QKXYFA2A&ref_source=link)
- [Open the web workspace and try it](https://video.lichuanyang.top/bn/demo)
- [Read the free-tier quick start first](https://video.lichuanyang.top/bn/guides/getting-started)

The paid tier is an optional boost, not a gate: get comfortable on the free tier first, then pay per usage when you want stronger models — a few yuan keeps you going.

## Official Resources

- Official page: https://video.lichuanyang.top/bn/guides/infistar-paid-models
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top