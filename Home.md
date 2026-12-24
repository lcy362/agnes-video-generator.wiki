# Agnes Video Generator — Free AI Video Generator (Wiki)

<!-- WIKI-LANGS:START -->
> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Home.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Home) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Home.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Home.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Home.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Home.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Home.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Home.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Home.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Home.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Home.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Home.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Home.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Home.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Home.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Home.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Home.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Home.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Home.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Home.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Home.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Home.fa)
<!-- WIKI-LANGS:END -->

**Agnes Video Generator** is a completely free, open-source (MIT) AI video generator: type a text prompt to get a 4–12 s, 720P clip from Agnes Video 2.5 Flash, or turn one idea into a narrated, auto-subtitled multi-shot story. No subscription, no credits, no watermark, no GPU. This wiki mirrors the guides published on the official website; the [GitHub repository](https://github.com/lcy362/agnes-video-generator) is the project's primary home — the usual result for "agnes video generator github".

> 🌐 **Official website:** [video.lichuanyang.top](https://video.lichuanyang.top)
> 💻 **GitHub repository:** [lcy362/agnes-video-generator](https://github.com/lcy362/agnes-video-generator) · [README](https://github.com/lcy362/agnes-video-generator#readme)
> 🆕 **Current release:** [v8.2.0 (2026-11-19)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/release-notes/release_notes_v8.2.0.md)

## 🚀 Quick Start

- [[Getting-Started]] — From free API key to your first AI video → <https://video.lichuanyang.top/en/guides/getting-started>
- [[API-Key]] — Get a free Agnes AI API key → <https://video.lichuanyang.top/en/guides/api-key>
- [[Demo]] — Try the online demo (text to video & image) → <https://video.lichuanyang.top/en/demo>
- [[Studio]] — Web Studio: multi-scene creative video → <https://video.lichuanyang.top/en/studio>
- [[Self-Hosting]] — Run it locally: manual / Docker / npm / AI Agent → <https://video.lichuanyang.top/en/guides/self-hosting>

## 📘 Documentation

- [[FAQ]] — Frequently asked questions about free AI video generation → <https://video.lichuanyang.top/en/faq>
- [[API-Docs]] — Free text-to-video & image API reference → <https://video.lichuanyang.top/en/api-docs>
- [[Agent-Skills]] — Let one AI-agent skill install, generate, deliver and debug → <https://video.lichuanyang.top/en/guides/agent-skills>
- [[Manual-Mode]] — Pause at checkpoints and edit artifacts → <https://video.lichuanyang.top/en/guides/manual-mode>
- [[Narration-Subtitles]] — Narration & subtitles explained → <https://video.lichuanyang.top/en/guides/narration-subtitles>
- [[Infistar-Paid-Models]] — Optional paid tier: setup walkthrough & partner-curated model picks (free tier unaffected) → <https://video.lichuanyang.top/en/guides/infistar-paid-models>
- [[Free-AI-Tools]] · [[Free-Tokens]] — Extra free AI resources for manual mode
- [Repository docs (features, usage, API, architecture)](https://github.com/lcy362/agnes-video-generator/tree/master/docs/public) — maintained with the code

## 🆕 What's new (app version 8.2.0)

- **Six task types**, renamed in all 22 UI languages: **Single-shot clip** (one 4–12 s clip) and **Multi-shot story** (1–30 shots), plus Manuscript video, Digital anchor, Poetry video and Simple image.
- **Free model chain**: `agnes-3.0-flash` (text) → `agnes-image-2.5-flash` (image) → `agnes-video-2.5-flash` (video, 4–12 s, 720P) → Edge TTS (narration). The old `agnes-video-v2.0` and `agnes-image-2.1-flash` channels have been retired.
- **Long task mode, fast retry with auto chaining, fatal-error classification**: busy free queues can now be waited out with a cumulative budget (60 minutes by default) instead of a fixed retry count.
- **Multi reference images** (up to 5 on Flash / 8 on 2.5), first/last frames, reference audio, manual-mode checkpoints and experimental external-asset import (Jimeng).
- **22-language Web UI**, word-level subtitles, checkpoint resume and a standalone AI-agent skill.

Full details: [v8.2.0 release notes](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/release-notes/release_notes_v8.2.0.md) · [all release notes](https://github.com/lcy362/agnes-video-generator/tree/master/docs/public/release-notes).

## ❓ Quick answers

- **Is this free AI video generator really free?** Yes — MIT licensed, self-hosted, no paid tier, no credits and no watermark. You supply one free [Agnes AI](https://platform.agnes-ai.com) API key.
- **Is there a sign-up?** No account, subscription or credit card for this project; the free API key comes from Agnes AI and stays on your machine.
- **Can I make free AI short videos for YouTube Shorts, TikTok or Reels?** Yes — portrait single clips, or 1–30-shot stories with narration and subtitles. Note the upstream 9:16 rotation defect on 2.5 models (16:9 / 3:4 are safe).
- **Is "Agnes Video" this repository?** Agnes Video refers to Agnes AI's video models; this GitHub repository is the independent open-source app built on them.
- **What if the free queue is full?** Use fast retry or long task mode on the progress page; rejected submissions consume nothing.

More answers in [[FAQ]].

## ✍️ Prompt Guides & Examples

- [[Guide-Prompt-Tips]] — How to prompt the creation modes → <https://video.lichuanyang.top/en/guides/prompt-tips>
- [[Prompt-Examples-Simple]] — Single-shot clip prompt examples → <https://video.lichuanyang.top/en/guides/prompt-examples-simple>
- [[Prompt-Examples-Creative]] — Multi-shot / story video examples → <https://video.lichuanyang.top/en/guides/prompt-examples-creative>
- [[Prompt-Examples-Manuscript]] — Manuscript video examples → <https://video.lichuanyang.top/en/guides/prompt-examples-manuscript>
- [[Prompt-Examples-Poetry]] — Poetry video examples → <https://video.lichuanyang.top/en/guides/prompt-examples-poetry>
- [[Prompt-Examples-Anchor]] — Digital anchor examples → <https://video.lichuanyang.top/en/guides/prompt-examples-anchor>

## 🧠 AI Video Learning Center

- [[Learn]] — AI video guide series overview → <https://video.lichuanyang.top/en/learn>
- [[Learn-Tools]] — Tools: open-source to online platforms → <https://video.lichuanyang.top/en/learn/tools>
- [[Learn-Outputs-Pipelines]] — Output types & complete pipelines → <https://video.lichuanyang.top/en/learn/outputs-pipelines>
- [[Learn-Cost-Control]] — Cost guide: free to paid → <https://video.lichuanyang.top/en/learn/cost-control>

## 💬 Community

- [[Community]] — Join the community → <https://video.lichuanyang.top/en/community>

---

*This wiki is maintained alongside the official website and the [GitHub repository](https://github.com/lcy362/agnes-video-generator). For the latest and fully interactive version, always refer to the [official pages](https://video.lichuanyang.top).*
