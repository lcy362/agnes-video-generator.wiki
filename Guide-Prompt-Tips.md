# How to Write Prompts for the Six Task Types

Single-shot clip, multi-shot story, manuscript video, poetry video, digital anchor and simple image — how to prompt each one; includes free AI short video examples.

> 📖 **Official page:** [How to Write Prompts](https://video.lichuanyang.top/en/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/prompt-tips

Before you write, decide which task type you want: **Single-shot clip** (formerly Simple Video — one description, optionally with an image or first/last frames), **Multi-shot story** (formerly Creative Video — a storyline plus a scene list), **Manuscript video** (a whole article auto-split), **Poetry video** (a poem split line by line), **Digital anchor** (a reference portrait plus a voiceover script) or **Simple image** (one text-to-image / image-to-image call). Each type asks for a different emphasis. Free video generation uses `agnes-video-2.5-flash`: **4–12 s clips at 720P**, six aspect ratios, up to 5 reference images on Flash (8 on the paid 2.5 model).

## Six task types, six approaches

Let the task type decide the focus; then add the general tips below.

| Task type | What to write | Try an example |
| --- | --- | --- |
| **Single-shot clip (text-to-video)** | Describe the shot in one paragraph: subject, action, scene, light. To lock the subject, attach a reference image or first/last frames. | [[Prompt-Examples-Simple]] |
| **Multi-shot story** | Write a one-line story idea, then a scene-by-scene shot list: time, who, what, mood. The app renders 1–30 shots and stitches them with narration and subtitles. | [[Prompt-Examples-Creative]] |
| **Manuscript video** | Paste a whole article or script: AI splits it by reading duration, generates visuals per segment, then unifies narration and subtitles before stitching. | [[Prompt-Examples-Manuscript]] |
| **Poetry video** | Paste a poem: the original verse becomes narration and subtitles, visuals are generated per line, then stitched into an atmospheric short. | [[Prompt-Examples-Poetry]] |
| **Digital anchor** | Reference portrait + a voiceover script. The image decides the look; narration and subtitles are generated automatically. | [[Prompt-Examples-Anchor]] |
| **Simple image** | One concise visual description, optionally with a reference image for image-to-image. | — |

## General prompting tips

**Be concrete**

Turn a vague idea into something visible. Instead of "a beautiful girl", say "a girl in a red dress running on tiptoe across a rainy platform". If it can't be drawn, it won't be rendered well.

**One shot per sentence**

Use periods and semicolons to break your prompt into shots and beats, one action per sentence. Don't jam a whole story into a single action phrase.

**Describe light, camera and depth**

Say the light source, contrast, depth of field and camera angle, e.g. warm backlight, shallow depth of field, dutch angle.

**Set the style in the first line**

Open with one sentence that fixes the whole look, for example cyberpunk neon or ink-painting. Once the style is locked, later shots keep the vibe.

**Use reference images for consistency**

For multi-shot stories, upload a character plate or up to 5 reference images (8 on the paid 2.5 model); the app merges them with style plates and transition stills. In `reference` mode, refer to them as `<Picture 1>`, `<Picture 2>` and so on.

## Common pitfalls

- **Too many shots in one prompt** — explosion + car chase + romance in one sentence makes the model grab one randomly. Write one shot at a time; use Multi-shot story for the rest.
- **Adjectives instead of pictures** — "beautiful", "epic", "cool" are reviews, not directions. Translate them into light, framing, action and composition.
- **Ignoring subject consistency** — if a character keeps changing look, give a reference image or repeat key identity details.
- **Forgetting the free limits** — free clips are 4–12 s at 720P and the shared queue can be busy; the app's fast retry / long task mode (v8.2.0) handles waiting.

## Try one line in the Demo

Write a prompt following the tips, paste it into the [online demo](https://video.lichuanyang.top/en/demo) and it will be ready to render. Free.

## Prompt Examples

- [[Prompt-Examples-Simple]] — single-shot clip / image-to-video
- [[Prompt-Examples-Creative]] — multi-shot story
- [[Prompt-Examples-Manuscript]] — manuscript video
- [[Prompt-Examples-Poetry]] — poetry video
- [[Prompt-Examples-Anchor]] — digital anchor

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
