> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Hayaan ang AI agent na magpatakbo ng proyektong ito

Mula sa "basahin ng agent ang proyekto" hanggang "isang skill set sa lahat ng agent" — tatlong antas

May kasamang AGENTS.md ang proyektong ito na isinulat para sa AI coding assistants: sa isang dokumentong ito, maikakabit ng agent ang proyekto, makakagawa ng video at matutukoy kung bakit nabigo ang isang run. Ayaw mo sa hakbang na "mag-aral muna"? I-install ang skill set. Marami kang ginagamit na agent? May ikatlong antas.

> 📖 **Official page:** [Hayaan ang AI agent na magpatakbo ng proyektong ito](https://video.lichuanyang.top/tl/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/guides/agent-skills

## Tatlong antas

### 1. Antas 1: ituro ang agent sa repositoryong ito

May AGENTS.md ang repo: mga kinakailangan sa kapaligiran, ang apat na antas na checklist ng deployment at ang mga karaniwang kombensiyon (log prefix, retry model, i18n rules). I-clone ito at ibigay sa agent ang pangungusap sa ibaba.

> Basahin ang AGENTS.md sa proyektong ito, i-install ang dependencies, i-configure ang API key, at simulan ang server.

> Patakbuhin ang deployment verification checks.

Limitasyon: nasa repo ang AGENTS.md, kaya kailangang mabasa ito ng agent — at saklaw nito ang pagbabago ng code at ang pagpapatakbo ng proyekto.

### 2. Antas 2: i-install ang skill set

Pinagsasama ng skill set ang pang-araw-araw na gawain sa tatlong ready-made na skill, kaya hindi na kailangang pag-aralan ng agent ang proyekto. Dokumentasyon at maliliit na script lamang — walang service code, at walang key na dumadaan.

**Ang tatlong skill**

- Paggamit: mag-deploy, pumili ng mode, magsumite at magsubaybay ng task, mag-edit ng artifact sa checkpoints ng manual mode
- Pag-troubleshoot: alamin ang tunay na dahilan ng kabiguan at kung sulit bang ayusin
- Pag-ambag: baguhin ang code at ipasa ang PR sa CI

**Inirerekomenda: i-install gamit ang flint**

Ang flint ay isang local-first, open-source na skill manager: itago ang mga skill sa isang lugar, irehistro nang isang beses at ipamahagi sa alinmang agent o project directory. Lokal na source lang ang binabasa nito at hindi ito nag-clone para sa iyo — ang source na irehistro mo ay ang directory na na-clone sa itaas. Bukas at libre, malugod ang isang star.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**O: kopyahin nang manu-mano (walang flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Ang parehong mga skill ay karaniwang direktoryo — kopyahin sa .agents/skills/ ng proyekto (anumang agent na nagbabasa ng direktoryong iyon). Ang kapalit: ulitin para sa bawat proyekto at bawat bagong agent.

**Pagkatapos i-install, humingi ng resulta**

- Nabigo ang task ko — alamin ang dahilan at sabihin kung sulit bang ayusin.
- Walang tunog ang creative video. Gusto ko ng narration at subtitles — i-set up at patakbuhin.
- Kunin ang natapos kong task, pagbutihin ang storyboard prompts, at i-regenerate lang ang naapektuhan.

- [Skill repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Buong gabay (mga dokumento sa repo)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Antas 3: isang skill set, lahat ng agent

Kung palipat-lipat ka ng agent, irehistro ang skill repo isang beses sa flint, isang local-first na skill manager: nili-link o kinokopya nito ang mga skill sa bawat agent at project directory na ginagamit mo. Lokal ang lahat — walang cloud, account o telemetry.

- [Flint](https://github.com/lcy362/flint)

## Kung saan pinakamalaking tulong ang agent: manual mode

Pinapahinto ng manual mode ang pipeline sa isang checkpoint: binabasa ng agent ang artifact manifest, ina-edit ang file doon mismo, ipinapakita kung aling downstream steps ang muling tatakbo, at nag-aapruba. Ang "pakinisin ang narration" ay nagiging isang kahilingan.

- [Gabay sa manual mode](https://video.lichuanyang.top/tl/guides/manual-mode)

## Pagkakaiba ng tatlo

- AGENTS.md — para sa pagbabago ng code ng proyektong ito
- Skill set — para sa pagpapatakbo ng proyektong ito
- Ang page na ito — ang makapangyarihang buod na tinutukoy ng site

## Magsimula na

Hindi kailangan ang agent: walang install ang web Studio, at ang self-hosted na bersyon ang pinakamalakas.

- [Gabay sa self-hosting](https://video.lichuanyang.top/tl/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/tl/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/tl/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top