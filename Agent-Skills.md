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

**Recommended: install it with flint**

flint is a local-first, open-source skills manager: it keeps your skill directories in one place and deploys them into any agent or project directory by symlink or copy. It works on **local sources only — it never clones anything for you** — so the source you register is the directory you clone first:

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Or copy it in by hand (no flint)**

The same skills are just plain directories:

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

The trade-off of the by-hand route is that you repeat it for every project and every new agent.

**Once installed, ask for outcomes**

- My task failed — find out why and tell me if it is worth fixing.
- The creative video came out silent. I want narration and subtitles — set it up and run it.
- Take my finished task, improve the storyboard prompts, then regenerate only what is affected.

- [Skill repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Full guide (repository docs)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### Level 3: one skill set, every agent

Installing once is the point: when you switch between agents (Cursor today, Claude Code tomorrow, TRAE next week) nothing is re-copied by hand, a new agent is one toggle away, and a project keeps its skills in `<project>/.agents/skills/` so a team can commit them. Likewise the skills stay plain directories on your disk, so they keep working even if you stop using flint.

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
