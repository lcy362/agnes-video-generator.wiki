# Manual Mode Guide

Pause at generation checkpoints to review or refine artifacts before continuing — auto for vibe, manual for precise output.

Agnes Video Generator now offers a Manual Mode: the default Auto Mode runs the whole pipeline in one pass, great for "give me a rough idea and vibe-generate". Manual Mode pauses at the checkpoints you choose, letting you confirm, modify or regenerate intermediate artifacts before continuing — ideal for creative work with a clear target output, and you can hand artifacts to stronger external AI or other tools to enhance the result.

> 📖 **Official page:** [Manual Mode Guide](https://video.lichuanyang.top/en/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/manual-mode

## Auto Mode vs Manual Mode

Both modes share the same pipeline — the only difference is whether you stop to inspect along the way:

### Auto Mode — vibe video generating

Enter a creative idea and the whole pipeline runs in one pass: storyboard → references → video clips → narration → subtitles → final cut, with no intervention.

- Best for vibe video generating from a rough idea
- Zero manual work, one-click output
- Some randomness in results — great for exploring ideas

### Manual Mode — precise output

Pause at checkpoints to confirm or refine each artifact before continuing. Tune the storyboard, polish the narration, fix subtitles, refine clips — or hand artifacts to stronger external AI or tools and feed the result back in.

- Best for clearly specified output expectations
- Every stage can be previewed, modified or regenerated
- Works with stronger external AI / ffmpeg / PIL tools

## Where Manual Mode pauses

Pause points differ by task type: creative long videos support fine-grained checkpoints — every stage that produces an artifact can pause; manuscript, poetry and talking-head tasks use the standard checkpoints. Tick the points you want when creating a task:

### Fine-grained checkpoints (Creative)

- **Image analysis** — Analyze reference and end-frame images
- **Story** — Generate the story plot
- **Script** — Generate the storyboard script and narration
- **Character reference** — Generate the character reference image
- **End-frame prompts** — Generate end-frame prompts for each scene
- **End-frame images** — Pre-generate end-frame images
- **Video clips** — Preview and refine each scene's video clip
- **Narration** — Listen to the voice-over; polish the script before re-synthesis
- **Subtitles** — Check subtitle timing and line breaks
- **Final cut** — Confirm the final composited video

### Standard checkpoints (Manuscript / Poetry / Talking-head)

- **Storyboard** — Review or refine the script, visual descriptions and narration text
- **References** — Check the character reference image (talking-head)
- **Video clips** — Preview and refine each scene's video clip
- **Narration** — Listen to the voice-over; polish the script before re-synthesis
- **Subtitles** — Check subtitle timing and line breaks
- **Final cut** — Confirm the final composited video

## Four ways to handle an artifact

When paused at a checkpoint, pick any one way to handle the current artifact:

- **🤖 AI modify for me** — Type a change request (e.g. "make scene 2 more cinematic"), the system modifies it via model, review the diff and apply.
- **✏️ Edit myself** — Copy the artifact path, edit it locally (JSON / subtitles / images / video), then click "modified, continue".
- **🤝 External Agent** — Copy the collaboration prompt to a stronger local Agent (e.g. TraeCode / CodeBuddy CLI), then feed the result back and continue.
- **💻 Online editor** — Edit text artifacts (script / narration / subtitles) directly in an in-page editor, compare with the original anytime, save and continue.

## Only affected steps re-run

After a modification, the system re-runs precisely by the artifact-level dependency graph: editing narration re-runs only audio/subtitles/final; editing visual descriptions re-runs only references/videos/final. Unaffected artifacts are kept as-is.

## Switch anytime while running

An auto task can switch to manual in one click (pauses at the next safe point); a paused manual task can switch back to auto (clears pause points and runs to completion immediately).

## How to choose: auto or manual?

There is no single right answer — pick what fits:

- Quick output & exploring ideas → Auto Mode, vibe video generating
- Clear visual / style / voice expectations → Manual Mode, fine-tune each artifact
- Want output beyond the model default → Manual Mode + stronger external AI or tools

## Default pause points

Default pause points are pre-filled by task type when creating a task (add or remove any; unchecked ones pass automatically):

- Creative: story, script, character reference, video clips, subtitles
- Manuscript / Poetry: storyboard, video clips, subtitles
- Talking-head: storyboard, video clips

## Where manual mode is not supported

Simple (single-shot) text-to-video and simple image types do not support manual mode (artifacts are only listed after completion).

## Reuse your own Skills

The more you work in Manual Mode, the more your prompts, scripts and workflows repeat. Package them into your own reusable Skills so your process and habits carry over to any AI agent or tool.

Flint — a local-first, open-source AI skills manager by the same author — centralizes, tags, deduplicates and deploys your Skills into any agent or project directory via symlink/copy. Your files, your assets — never locked in.

- [Explore Flint on GitHub](https://github.com/lcy362/flint)

## Start creating

The online Demo uses Auto Mode; Manual Mode is a desktop feature — download and choose "Manual" when creating a task to experience checkpoint pauses.

- [Open online Demo](https://video.lichuanyang.top/en/demo)
- [Download desktop](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
