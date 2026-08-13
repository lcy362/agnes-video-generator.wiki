# How to Write Prompts for the Five Modes

Text-to-video, creative long video, manuscript video, poetry video and digital anchor — how to prompt each one.

> 📖 **Official page:** [How to Write Prompts for the Five Modes](https://video.lichuanyang.top/en/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/prompt-tips

Before you write, decide which mode you want: text-to-video (a single description, optionally with a reference image to lock the subject), creative long video (a storyline plus a scene list), manuscript video (a whole article auto-split), poetry video (a poem split line by line) or the digital anchor (a reference portrait plus a voiceover script; narration and subtitles are generated automatically — see the "Narration & Subtitles" guide). Each mode asks for a different emphasis in the prompt. All modes share the same limits: roughly 16 requests per minute, up to 720p, and a maximum of 20 seconds per clip.

## Five modes, five approaches

Let the mode decide the focus; then add the general tips below.

| Mode | What to write | Try an example |
| --- | --- | --- |
| **Text-to-video (single description)** | Describe the shot in one paragraph: subject, action, scene, light. Write as if narrating a line of voiceover — every phrase you type should be drawable. To lock the subject, attach a reference image (image-to-video). | Example: simple text-to-video |
| **Creative long video (multi-shot)** | Write a one-line story idea, then a scene-by-scene shot list: time, who, what, mood. The model renders each scene and stitches them into a long clip, great for stories and explainers. | Example: creative long video |
| **Manuscript long video** | Paste a whole article or script: AI splits it by reading duration, generates visuals per segment, then unifies narration and subtitles before stitching. Ideal for explainers and course content. | Example: manuscript long video |
| **Poetry video** | Paste a poem, AI splits it line by line: the original verse becomes narration and subtitles, visuals are generated per line, then stitched into an atmospheric short. Great for classical poetry and mood animation. | Example: poetry video |
| **Digital anchor** | Reference portrait + a voiceover script. The image decides the look, the script decides the tone; narration and subtitles come automatically. Ideal for talking-head reviews, tutorials and intros. | Example: digital anchor |

## General prompting tips

**Be concrete**

Turn a vague idea into something visible. Instead of "a beautiful girl", say "a girl in a red dress running on tiptoe across a rainy platform". If it can't be drawn, it won't be rendered well.

**One shot per sentence**

Use periods and semicolons to break your prompt into shots and beats, one action per sentence. Don't jam a whole story into a single action phrase.

**Describe light, camera and depth**

Say the light source, contrast, depth of field and camera angle, e.g., warm backlight, shallow depth of field, dutch angle. If light and angles work, the frame looks instantly better.

**Set the style in the first line**

Open with one sentence that fixes the whole look, for example cyberpunk neon or ink-painting. Once the style is locked, later shots keep the vibe.

## Common pitfalls

- **Too many shots in one prompt** — Explosion + car chase + romance packed into a single sentence makes the model grab one randomly. Write one shot at a time; use creative mode for the rest.
- **Adjectives instead of pictures** — "Beautiful", "epic", "cool" are reviews, not directions. Translate them into light, framing, action and composition so the model can shoot them.
- **Ignoring subject consistency** — If a character keeps changing look across shots, you likely forgot to describe the main subject. Give a reference image or repeat key identity details to anchor them.

## Try one line in the Demo

Write one prompt following the tips, paste it into the [online demo](https://video.lichuanyang.top/en/demo) and it will be ready to render. Free.

## Prompt Examples

- [Simple Video Prompt Examples](https://video.lichuanyang.top/en/guides/prompt-examples-simple)
- [Creative Video Prompt Examples](https://video.lichuanyang.top/en/guides/prompt-examples-creative)
- [Manuscript Video Examples](https://video.lichuanyang.top/en/guides/prompt-examples-manuscript)
- [Poetry Video Examples](https://video.lichuanyang.top/en/guides/prompt-examples-poetry)
- [Digital Anchor Prompt Examples](https://video.lichuanyang.top/en/guides/prompt-examples-anchor)

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
