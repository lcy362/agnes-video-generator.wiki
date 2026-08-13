> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# Narasyon at Subtitle: Pagdaragdag ng Boses sa Mga Video ng AI

Ang talking-head mode ay may built-in na TTS voice at lip sync; ang ordinaryong text-to-video ay kailangan mong magdagdag ng narasyon at subtitle mismo.

Karaniwang tanong kapag nagsisimula: may kasamang voice-over ba ang mga video na ginawa ng AI? Kailangan ko bang magdagdag ng sarili kong subtitle? Depende ito sa generation mode na ginagamit mo. Ang talking-head mode ay gumagawa ng boses at lip sync nang awtomatiko sa loob ng modelo. Ang ordinaryong text-to-video, gayunpaman, ay mga biswal lang — walang narasyon, walang subtitle. Ipinapaliwanag ng gabay na ito ang dalawang kaso at kung saan idadagdag ang subtitle.

> 📖 **Official page:** [Narasyon at Subtitle: Pagdaragdag ng Boses sa Mga Video ng AI](https://video.lichuanyang.top/tl/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/guides/narration-subtitles

## Talking-head mode: isang reference image lang ang sapat para sa narrated presenter video

Ang talking-head mode ay nangangailangan lang ng isang reference image ng digital human para makagawa ng video na may isang taong nagsasalita. Ang narasyon ay awtomatikong ginawa ng built-in na TTS, at ang lip sync ay hinahawakan sa loob ng modelo — hindi na kailangan ng karagdagang pagre-record ng boses o manu-manong pag-align. Tandaan: ang mga scene na maraming tauhan at advanced motion library ay nasa mga external platform tulad ng HeyGen, Synthesia o D-ID, at hindi kasama sa talking-head mode dito.

> 💡 Tip: isang presenter image plus built-in TTS ay sapat na — walang kailangang karagdagang tool sa boses.

## Ordinaryong text-to-video: walang narasyon bilang default

Kung i-convert mo lang ang text prompt sa video at walang nagsasalita sa frame, walang kasamang auto voice o subtitle ang resulta. Malinis na biswal lang ang makukuha mo, at ikaw na ang bahala sa narasyon at subtitle sa iyong editing tool. Pansinin din ang mga limitasyon: hanggang 15–20 segundo kada clip, 720p na resolution, at rate limit na 16 request bawat minuto.

## Paano magdagdag ng subtitle?

Walang caption ang mga ordinaryong text-to-video clip: idagdag ang subtitle pagkatapos mag-export gamit ang editor tulad ng CapCut, Premiere o katulad. Kung gusto mo ng built-in na subtitle, lumipat sa talking-head mode — may kasamang subtitle na naka-sync sa narasyon ang mga video mula sa mode na ito.

## Subukan sa demo

Parehong may talking-head entry point ang Demo at Studio online, at binuksan ng /api-docs ang kumpletong API. Gumawa ng narrated presenter video mula sa isang image ngayon na.

- [Subukan ang Demo](https://video.lichuanyang.top/tl/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/tl/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top