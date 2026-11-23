> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Studio.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Studio) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Studio.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Studio.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Studio.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Studio.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Studio.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Studio.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Studio.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Studio.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Studio.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Studio.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fa)

# Ano ang ibig sabihin ng "gumawa ng short videos online libre gamit ang AI"?

Ang AI ay bumubuo ng mga maiikling video online nang libre, at ito ang paraan ng paglalaro: hindi na kailangang mag-download ng software o marunong mag-edit, direktang maglagay ng isang piraso ng malikhaing teksto sa browser (mga kuwento, pagpapakilala ng produkto, oral script), at awtomatikong kumpletuhin ng AI ang paghahati ng eksena, Bumuo ng mga video nang paisa-isa, at sa wakas ay pinagdugtong ang mga ito sa isang kumpletong maikling video nang lokal. Ang FreeShortVideo Studio (libreng short video workshop) ay ang kinatawan ng ganitong uri ng produkto: ganap na libre, purong web page operation, ang AI screenwriter ay awtomatikong hinihati ang pagkamalikhain sa 2-5 na eksena, ang bawat eksena ay nakapag-iisa na bumubuo ng 5 segundong clip, at sa wakas ay inilalagay sa browser Gumamit ng ffmpeg.wasm unified resolution splicing at pag-export nang lokal, nang hindi nangangailangan ng GPU o credit card sa buong proseso.

> 📖 **Official page:** [Ano ang ibig sabihin ng "gumawa ng short videos online libre gamit ang AI"?](https://video.lichuanyang.top/tl/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/studio

## Gumawa ng short video online libre sa 3 hakbang

1. **Ilagay ang iyong ideya**

Ilarawan ang iyong video theme sa isang pangungusap, hal. "Isang healing story ng pusang gala na nakahanap ng mainit na tahanan sa siyudad." Kung mas tiyak, mas magkakaugnay ang mga scenes.
2. **Hinahati ng AI ang scenes at bumubuo**

Hinahati ng AI ang iyong ideya sa 2-5 scenes at bumubuo ng bawat clip gamit ang text-to-video (agnes-video-2.5-flash), mga 3-5 minuto kada clip, sa 16:9, 9:16 o 1:1.
3. **Pagsamahin at i-download**

Kapag handa na ang lahat ng scenes, i-scale ang video sa unipormeng resolution at isasama nang lokal sa final short video — isang click para i-download.

## Bakit dito gumawa ng short videos online libre

- **Ganap na libre** — Gumamit lang ng libreng Agnes API Key — walang subscription, walang credit card, walang nakatagong fees.
- **Multi-scene stories** — Hinahati ng AI screenwriter ang iyong ideya sa 2-5 scenes na may magkakaugnay na plot progression, gumagawa ng mas kumpletong short videos.
- **Walang install, walang GPU** — Ganap na tumatakbo sa browser. Nangyayari sa cloud ang generation; walang i-install at walang high-end graphics card.
- **Resume at task list** — Naka-save sa iyong browser ang mga projects at progress. Maaaring ipagpatuloy anumang oras ang mga naantalang tasks mula sa kung saan sila tumigil.
- **Automatic retry** — Nagre-retry ang mga submission na may linear backoff kapag nabigo; awtomatikong nakaka-recover ang polling, na pinalalaki ang tagumpay ng bawat scene.
- **Vertical-friendly** — Ang 9:16 portrait output ay akma sa TikTok, YouTube Shorts, Instagram Reels, at iba pang vertical short-video platforms.

## Web Studio vs. lokal na free-short-video package

| Feature | FreeShortVideo Studio (Web) | free-short-video (npm / Docker local) |
| --- | --- | --- |
| Setup | Walang install — buksan sa browser | npm one-liner o Docker deploy |
| Saan ito tumatakbo | Cloud generation + lokal na browser concat | Self-hosted sa iyong machine |
| AI voiceover at subtitles | Wala sa v1, nakaplano | Built-in na Edge-TTS voiceover at subtitles |
| Pinakamahusay para sa | Mga creator na gusto ng zero-setup | Mga developer at self-hosters |
| Gastos | Libre (magdala ng libreng Agnes Key) | Libre at open source (MIT) |

## Parehong product family: ang lokal na free-short-video package

Ang FreeShortVideo Studio ay ang web version ng free-short-video product family. Ipinapadala ang lokal na version bilang npm package / Docker image na may built-in na AI voiceover at subtitles, ideal para sa mga developer at creators na mas gusto ang self-hosting. Ibinabahagi ng parehong versions ang parehong libreng Agnes AI models — komplementaryo at ganap na libre.

## FAQ: gumagawa ng short videos online libre gamit ang AI

**Libre ba talaga ang FreeShortVideo Studio?**

Oo, ganap na libre. Magdagdag lang ng libreng Agnes API Key sa frontend (naka-store lamang sa iyong lokal na browser). Walang bayad, walang credit card.

**Kailangan ko bang mag-install ng anumang software?**

Hindi. Pure web tool ito — buksan ito sa iyong computer o mobile browser at magsimula. Nangyayari sa cloud ang generation at nangyayari naman nang lokal sa iyong browser ang concatenation.

**Gaano kahaba ang generated video?**

Hinahati ng AI ang iyong ideya sa 2-5 scenes, bawat isa ay gumagawa ng 5-segundong clip. Mga 10-25 segundo ang final video, ideal para sa social media.

**Gaano katagal ang generation?**

Mga 10-20 segundo ang scene splitting; mga 3-5 minuto ang bawat video clip. Sunod-sunod na nagsi-submit ang scenes (1 kada minuto) at awtomatikong nagko-concatenate kapag tapos na.

**Sinusuportahan ba nito ang vertical (9:16) videos?**

Oo. Pumili ng 16:9 landscape, 9:16 portrait, o 1:1 square. Akma ang 9:16 sa TikTok, YouTube Shorts, Instagram Reels at mga katulad na platforms.

**Mawawala ba ang aking task kung isara ko ang page?**

Hindi. Naka-persist sa browser localStorage ang task list at progress. Buksan muli ang page at ipagpatuloy mula sa kung saan ka huminto.

**Maaari ko bang gamitin nang komersyal ang mga generated videos?**

Nakadepende ito sa terms ng Agnes API Key na iyong ginagamit. Suriin ang license scope ng iyong Key bago gamitin nang komersyal.

**Ano ang pagkakaiba sa lokal na free-short-video package?**

Ang web version ay nangangailangan ng zero setup at gumagana out of the box; ang lokal na npm / Docker version ay nagdaragdag ng AI voiceover at subtitles para sa self-hosting. Ibinabahagi ng pareho ang parehong libreng Agnes AI models.

## Official Resources

- Official page: https://video.lichuanyang.top/tl/studio
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top