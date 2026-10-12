# Let an AI Agent Operate This Project — Three Levels

Agnes Video Generator is built to be operated by AI coding assistants: hand your agent AGENTS.md, install the companion skill set, or distribute the same skills to every agent with flint.

> 📖 **Official page:** [Let an AI Agent Operate This Project](https://video.lichuanyang.top/en/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/agent-skills

This project ships an AGENTS.md written for AI coding assistants: read that one document and an agent can install the project, generate videos and work out why a run failed. Want to skip the learning step? Install the companion skill set. Switching between agents? There is a third level.

## Three Levels

### Level 1: point your agent at this repository

The repo ships AGENTS.md with the environment requirements, the four-layer deployment checklist and the shared conventions (log prefixes, retry model, i18n rules). Clone it, then give your agent the sentence below.

> Read the AGENTS.md in this project, install dependencies, configure the API key, and start the server.

> Run the deployment verification checks.

Limitation: AGENTS.md lives in the repository, so the agent must be able to read it — and it covers changing the project as much as operating it.

### Level 2: install the companion skill set

The skill set packages everyday operations into three ready-made skills, so the agent does not have to work the project out first. They are documentation and small scripts only — no service code, and no credentials pass through them.

**The three skills**

- Usage: deploy, pick a mode, submit and watch a task, edit artifacts at Manual Mode checkpoints
- Troubleshoot: find out why a run failed, and whether it is worth fixing
- Contrib: change the code and get the PR through CI

**How to install it**

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git /tmp/agnes-skills
cp -R /tmp/agnes-skills/skills/* .agents/skills/
```

The skills live in a skills/ directory of their own repository — exactly the layout flint understands. You can also copy them into a project by hand.

**Once installed, ask for outcomes**

- My task failed — find out why and tell me if it is worth fixing.
- The creative video came out silent. I want narration and subtitles — set it up and run it.
- Take my finished task, improve the storyboard prompts, then regenerate only what is affected.

- [Skill repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Full guide (repository docs)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### Level 3: one skill set, every agent

If you switch between agents, register the skill repository in flint, a local-first skills manager: it symlinks or copies the skills into every agent and project directory you use. Everything runs locally — no cloud, no account, no telemetry.

```bash
npx flint-skills-hub
```

- [Flint](https://github.com/lcy362/flint)

## Where an agent helps most: Manual Mode

Manual Mode pauses the pipeline at a checkpoint: the agent reads the artifact manifest, edits the file in place, previews which downstream steps will re-run, then approves. "Polish the narration" becomes one request.

- [Manual Mode guide](https://video.lichuanyang.top/en/guides/manual-mode)

## How the three differ

- AGENTS.md — for changing this project's code
- The companion skill set — for operating this project
- This page — the authoritative summary referenced by the website

## Get started

No agent required either: the Web Studio needs no install, and the self-hosted version is the most capable.

- [Self-hosting guide](https://video.lichuanyang.top/en/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/en/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
