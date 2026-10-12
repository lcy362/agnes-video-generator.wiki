> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Libreng token: dalawang paraan para makakuha ng API ng text model nang walang bayad

Ikonekta ang mga libreng modelo ng AMD Radeon Cloud at OpenRouter sa text provider ng Agnes Video Generator at patakbuhin ang AI scriptwriting at prompts nang walang gastos

Mula v7.0.0, tinatanggap na ng text-generation layer ng Agnes Video Generator ang mga third-party provider. Ang AI scriptwriting, scene prompts, paghahati ng tula, manuscript segmentation at muling pagsulat ng image prompt ay hindi na kailangang tumakbo sa built-in na Agnes model — maaari silang tumakbo sa libreng modelong ikaw mismo ang nag-configure. Dalawang opsyon ang sulit ngayon: ang opisyal na libreng model API na Radeon Cloud ng AMD, at ang mga libreng modelo ng OpenRouter na nagtatapos sa `:free` ang ID.

> 📖 **Official page:** [Libreng token: dalawang paraan para makakuha ng API ng text model nang walang bayad](https://video.lichuanyang.top/tl/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/guides/free-tokens

## Dalawang libreng opsyon

### AMD Radeon Cloud — Opisyal na libreng model API ng AMD

Para sa mga text model, inirerekomenda namin ngayon ang AMD Radeon Cloud — ang opisyal na libreng model API ng AMD. Sinusuportahan din ang mga libreng modelo mula sa ibang vendor (gumagana rin ang bayad, pero hindi kailangan).

- Paano makakuha ng key: mag-log in sa Token Factory at buksan ang Public Free Model APIs (sapat na ang telepono, email o GitHub login — walang kailangang credit card).
- Piliin ang OpenAI-compatible na protocol at gamitin ang Base URL sa ibaba.
- Ang libreng shared endpoint ay may ilang mainstream na modelo (hal. DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); isang key para sa lahat — tingnan ang aktwal na listahan sa pahina.
- Paalala: ang shared endpoint ay may limitasyon kada key at kada IP at may daily cap; angkop ito sa debugging at magaan na text task, hindi para sa production-grade na API na may mataas na sabay-sabay na load.

**Base URL (OpenAI-compatible na protocol)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Kumuha ng key sa Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Gateway ng libreng modelo

Pinagsasama ng OpenRouter ang mga modelo ng maraming vendor sa isang OpenAI-compatible na endpoint, at marami sa kanila ay may libreng variant: kung ang ID ng modelo ay nagtatapos sa `:free` maaari mo itong tawagin nang libre, at isang key ang gumagana para sa lahat ng modelo. Kapaki-pakinabang kapag gusto mo ng maraming modelo nang sabay o ihambing ang kanilang istilo ng pagsulat.

- Paano makakuha ng key: mag-sign up sa OpenRouter (sapat na ang Google o GitHub login), pagkatapos ay gumawa ng API key sa pahina ng Keys — walang credit card.
- Mga halimbawa ng libreng modelo: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` at iba pa; nagbabago ang listahan sa paglipas ng panahon, kaya tingnan ang opisyal na listahan ng libreng modelo.
- Mga limitasyon: ang mga libreng variant ay may cap kada minuto at kada araw, na may antas ayon sa kabuuang credits na nabili ng account, at hindi ito nalalampasan ng dagdag na account o key; ang upstream provider ay maaari ring magbalik ng 429, at sapat na ang muling pagsubok.
- Paano gamitin: OpenAI-compatible din ang protocol, ang Base URL ay nasa ibaba, at ilagay lang ang id ng modelo (kasama ang `:free` suffix) sa listahan ng modelo ng provider.

**Base URL (OpenAI-compatible na protocol)**: `https://openrouter.ai/api/v1`

- [Gumawa ng key sa OpenRouter](https://openrouter.ai/keys)

## Pagkonekta sa self-hosted na bersyon

1. 1. Kumuha ng libreng key mula sa AMD o OpenRouter.
2. 2. Patakbuhin ang self-hosted na bersyon 7.0.0 o mas bago (ginagamit pa rin ng web Studio ang built-in na Agnes text model at hindi pa bukas ang mga third-party provider).
3. 3. Buksan ang lokal na Web UI (default http://localhost:8765), pumunta sa Pamamahala ng Provider sa mga setting at i-click ang Magdagdag ng provider.
4. 4. Piliin ang OpenAI-compatible na protocol, i-paste ang katumbas na Base URL at ang key mo, gamitin ang Kunin o i-type ang id ng modelo; i-save at ilipat ang text model sa modelo ng provider na iyon.

## Mga dapat tandaan

- Ang kakayahang ito ay nasa self-hosted na bersyon pa lamang (v7.0.0 pataas): ginagamit pa rin ng web Studio ang built-in na Agnes text model at susunod sa susunod na release.
- Limitado ang libreng quota at maaaring magbago anumang oras: subukan muna ang maliit na gawain, saka magpasya kung aasa ka rito araw-araw.
- Ang mga key ay nasa self-hosted instance mo (o browser) lang at hindi ina-upload sa site na ito — ngunit huwag ibahagi ang key nang pampubliko.
- Ang mga modelo ng larawan at video ay wala pang angkop na libreng alternatibo, kaya hindi pa maisaayos; kung may alam kang magandang modelo, magbukas ng GitHub Issue o Discussion.

## Magsimulang gumawa

Kapag na-configure na ang libreng text model, ang AI scriptwriting, scene prompts at image prompts ay dumadaan sa provider mo, at libre pa rin ang paggawa ng video.

- [Buksan ang web Studio](https://video.lichuanyang.top/tl/studio)
- [Gabay sa self-hosting](https://video.lichuanyang.top/tl/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/tl/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top