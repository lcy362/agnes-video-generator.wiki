# Let an AI Agent Operate This Project

Install one skill, then just describe the result you want

> 📖 **Official page:** [Let an AI Agent Operate This Project](https://video.lichuanyang.top/en/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/agent-skills

The skill is standalone — it installs the service, makes the video and works out failures itself; this project is the engine it drives. You never clone this repository or memorise a command.

## What it does: one loop

- Install: probe the machine, get consent, put the service under `~/.agnes-video`, start and verify it
- Create: pick the pipeline, take the API key safely, submit the task and report progress
- Deliver: copy the file to the output directory and report path, duration and resolution
- Diagnose: on failure, collect evidence and classify it as configuration, upstream capacity or a real defect
- Fix: after you agree, patch a small defect, run the pre-flight and open a PR

## Install: two commands

**Recommended: install with flint**

flint is a local-first, open-source skills manager: register this skill once and deploy it into any agent or project directory. It works on local sources only — it never clones anything for you — so the source you register is the directory you cloned above. Free and open source; a star is welcome.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**The agent installs the service itself**

The skill installs and starts the service on demand, so nothing has to be cloned first. Runtime, configuration and finished videos stay in one data root, and later runs install nothing.

**Or: copy it in by hand (no flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

The same skill is just a plain directory: copy it into a project's `.agents/skills/` (any agent that reads that directory can use it). The trade-off is that you repeat it per project and per new agent.

## Once installed, ask for outcomes

- My task failed — find out why and tell me if it is worth fixing.
- The creative video came out silent. I want narration and subtitles — set it up and run it.
- Take my finished task, improve the storyboard prompts, then regenerate only what is affected.

- [Skill repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Full guide (repository docs)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Where an agent helps most: Manual Mode

Manual Mode pauses the pipeline at a checkpoint: the agent reads the artifact manifest, edits the file in place, previews which downstream steps will re-run, then approves. "Polish the narration" becomes one request.

- [Manual Mode guide](https://video.lichuanyang.top/en/guides/manual-mode)

## Get started

No agent required either: the Web Studio needs no install, and the self-hosted version is the most capable.

- [Self-hosting guide](https://video.lichuanyang.top/en/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/en/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
