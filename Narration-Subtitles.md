# Narration & Subtitles: Adding Voice to AI Videos

Talking-head mode ships with built-in TTS voice and lip sync; plain text-to-video needs you to add narration and captions yourself.

> 📖 **Official page:** [Narration & Subtitles](https://video.lichuanyang.top/en/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/narration-subtitles

A common question when starting out: do AI-generated videos come with a voice-over? Do I need to add subtitles myself? The answer depends on which generation mode you use. The talking-head presenter mode generates the voice-over and lip sync internally. Regular text-to-video, however, produces only visuals — no narration, no captions. This guide explains both cases and where to add subtitles.

## Talking-head mode: one reference image is enough for a narrated presenter video

Talking-head mode needs only a single presenter reference image to produce a video of one person speaking. The narration is generated automatically by the built-in TTS, and lip sync is handled inside the model — no extra voice recording or manual alignment required.

Note that multi-character scenes and advanced motion libraries live on external platforms such as HeyGen, Synthesia or D-ID, and are not part of the presenter mode here.

> 💡 Tip: a single presenter image plus the built-in TTS is all you need — no extra voice tools required.

## Plain text-to-video: no narration by default

If you simply turn a text prompt into a video and no one is speaking in the frame, the result comes with no auto-generated voice and no captions. You get clean visuals only, and you'll handle the narration and subtitles yourself in your editing tool.

Also note the generation limits: up to 20 seconds per clip, 720p resolution, and a rate limit of 16 requests per minute.

## How do I add subtitles?

Plain text-to-video clips have no captions: burn them in after export using an editor such as CapCut, Premiere or similar. If you want captions built in, switch to talking-head mode instead — videos from that mode come with subtitles synced to the narration.

## Give it a try in the demo

Both the [online Demo](https://video.lichuanyang.top/en/demo) and [Studio](https://video.lichuanyang.top/en/studio) offer a talking-head entry point, and [the API docs](https://video.lichuanyang.top/en/api-docs) expose the full API. Generate a narrated presenter video from a single image right now.

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
