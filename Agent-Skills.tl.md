> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Hayaan ang AI agent na magpatakbo ng proyektong ito

Mag-install ng isang skill, pagkatapos ay sabihin lang ang resultang gusto mo

Standalone ang skill na ito — siya mismo ang nag-i-install ng serbisyo, gumagawa ng video at umaalamin kung bakit nabigo; ang proyektong ito ang engine na pinapagana niya. Hindi mo kailangang i-clone ang repo na ito o kabisaduhin ang anumang command.

> 📖 **Official page:** [Hayaan ang AI agent na magpatakbo ng proyektong ito](https://video.lichuanyang.top/tl/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/guides/agent-skills

## Ano ang ginagawa: isang loop

- I-install: siyasatin ang environment, humingi ng pahintay, ilagay ang serbisyo sa `~/.agnes-video`, simulan at i-verify
- Gumawa: pumili ng pipeline, tanggapin nang ligtas ang API key, isumite ang task at i-ulat ang progreso
- Ihatid: kopyahin ang file sa output directory at i-ulat ang path, tagal at resolution
- I-diagnose: kapag nabigo, kumuha ng ebidensya at uriin kung configuration, upstream capacity o tunay na depekto
- Ayusin: pagkatapos mong pumayag, ayusin ang maliit na depekto, patakbuhin ang pre-flight at magbukas ng PR

## Pag-install: dalawang command

**Inirerekomenda: i-install gamit ang flint**

Ang flint ay isang local-first, open-source na skill manager: irehistro ang skill na ito nang isang beses at ipamahagi sa anumang agent o project directory. Lokal na source lang ang binabasa nito at hindi ito nagko-clone para sa iyo, kaya ang irehistro mo ay ang directory na na-clone mo sa itaas. Libre at open source; malugod ang star.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Ang agent ang nag-i-install ng serbisyo**

Ini-install at sinisimulan ng skill ang serbisyo kapag kailangan, kaya wala nang kailangang i-clone bago. Ang runtime, configuration at mga tapos na video ay nasa isang data root, at wala nang ini-install sa mga susunod na paggamit.

**O: kopyahin nang manu-mano (walang flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Ang parehong skill ay ordinaryong directory: kopyahin sa .agents/skills/ ng proyekto (magagamit ito ng kahit anong agent na nagbabasa ng directory na iyon). Ang kapalit: uulitin mo ito sa bawat proyekto at bawat bagong agent.

## Pagkatapos i-install, humingi ng resulta

- Nabigo ang task ko — alamin ang dahilan at sabihin kung sulit bang ayusin.
- Walang tunog ang creative video. Gusto ko ng narration at subtitles — i-set up at patakbuhin.
- Kunin ang natapos kong task, pagbutihin ang storyboard prompts, at i-regenerate lang ang naapektuhan.

- [Skill repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Buong gabay (mga dokumento sa repo)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Kung saan pinakamalaking tulong ang agent: manual mode

Pinapahinto ng manual mode ang pipeline sa isang checkpoint: binabasa ng agent ang artifact manifest, ina-edit ang file doon mismo, ipinapakita kung aling downstream steps ang muling tatakbo, at nag-aapruba. Ang "pakinisin ang narration" ay nagiging isang kahilingan.

- [Gabay sa manual mode](https://video.lichuanyang.top/tl/guides/manual-mode)

## Magsimula na

Hindi kailangan ang agent: walang install ang web Studio, at ang self-hosted na bersyon ang pinakamalakas.

- [Gabay sa self-hosting](https://video.lichuanyang.top/tl/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/tl/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/tl/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top