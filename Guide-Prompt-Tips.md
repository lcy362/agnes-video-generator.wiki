# Agnes Model Prompt Engineering

5 core techniques for writing better video prompts — from beginner to pro, make AI understand your vision.

> 📖 **Official page:** [Agnes Model Prompt Engineering](https://video.lichuanyang.top/en/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/prompt-tips

## Core Principle

The essence of video prompting: clearly tell the model what you want to see, what's happening, and what mood you want. Unlike text generation, video prompts must describe visual content, camera movement, and temporal change. The following 5 tips go from easy to advanced.

## #1 Scene First — describe the setting before the subject

The model needs spatial context first. Start with the environment (location, lighting, atmosphere), then the subject and action. A good prompt reads like the first line of a storyboard.

- **Good:** A misty bamboo forest at dawn, soft golden light filtering through the leaves. A white fox walks slowly along a moss-covered stone path, occasionally looking back.
- **Bad:** A white fox walking in a forest.

## #2 Action Specificity — use verbs, not adjectives

The model understands specific actions far better than abstract adjectives. Instead of "dancing gracefully", say "spins on her toes, skirt flaring outward". Every action should be something you could draw frame by frame.

- **Good:** A woman in a red dress spins on her toes, arms extended. Her skirt flares outward. She pauses mid-spin, hair cascading over her shoulder.
- **Bad:** A woman gracefully dancing in a red dress.

## #3 Camera Movement — tell the model what the camera is doing

The Agnes model supports camera movement descriptions. Add camera instructions (drone shot, close-up, tracking shot) at the beginning or end of your prompt.

- **Good:** Drone shot: flying low over a turquoise ocean, gradually ascending to reveal a small tropical island with white sand beaches.
- **Bad:** A tropical island with an ocean.

## #4 Temporal Sequence — use punctuation to describe time progression

For videos over 10 seconds, use periods or semicolons to separate events happening at different times. The model processes them in order.

- **Good:** Sunset over a city skyline. Lights begin to flicker on in office windows. The sky transitions from orange to deep purple. Stars appear one by one.
- **Bad:** City at sunset with lights turning on.

## #5 Negative Prompts — tell the model what NOT to include

If the model repeatedly generates unwanted elements (text, watermarks, specific colors), use "avoid:" or "negative:" at the end of your prompt.

- **Good:** A sleek modern living room with large windows. Natural lighting, warm tones. Avoid: text, logos, watermarks, dark shadows.
- **Bad:** A nice modern living room.

## Common Mistakes

**Too short**
"A video of a cat" — the model lacks context, output is random. Include at minimum: setting, action, and atmosphere.

**Too abstract**
"Show the eternity and sorrow of love" — models can't understand abstract concepts. Convert to concrete imagery: "Two people embrace on a rainy train platform as the train slowly pulls away."

**Mixed languages**
"A cat running in the park" mixed with other languages — mixing languages can cause semantic conflicts. Use all one language.

## Don't Want to Craft Prompts by Hand?

Agnes Video Generator comes with battle-tested prompt templates. You don't need to memorize any techniques — just pick a style, describe your scene, and it auto-assembles a high-quality video prompt. It is the best way to create videos with the Agnes model.

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/prompt-tips
- GitHub repo: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
