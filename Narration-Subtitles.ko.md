> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# 내레이션과 자막: AI 영상에 음성을 추가하는 방법

토킹헤드 모드는 TTS 음성과 립싱크가 기본 제공되지만, 일반 텍스트-투-비디오는 내레이션과 자막을 직접 추가해야 합니다.

처음 시작할 때 흔한 질문이 있습니다. "AI가 만든 영상에 내레이션이 자동으로 붙나요? 자막도 직접 추가해야 하나요?" 답은 어떤 생성 모드를 쓰느냐에 따라 달라집니다. 토킹헤드 모드는 모델 내부에서 음성과 립싱크를 자동 생성합니다. 하지만 일반 텍스트-투-비디오는 화면만 나오고 내레이션도 자막도 없습니다. 이 가이드에서 두 경우를 설명하고 자막을 어디서 추가할지 알려드립니다.

> 📖 **Official page:** [내레이션과 자막: AI 영상에 음성을 추가하는 방법](https://video.lichuanyang.top/ko/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/guides/narration-subtitles

## 토킹헤드 모드: 참조 이미지 한 장이면 내레이션 있는 발표자 영상 생성

토킹헤드 모드는 디지털 휴먼 참조 이미지 한 장만 제공하면 한 사람이 말하는 영상을 생성합니다. 내레이션은 내장 TTS가 자동 생성하고, 립싱크도 모델 내부에서 처리하므로 별도로 음성을 녹음하거나 수동으로 맞출 필요가 없습니다. 단, 다인 장면이나 고급 모션 라이브러리는 HeyGen, Synthesia, D-ID 같은 외부 플랫폼에서 제공되며 본 사이트의 토킹헤드 모드에는 포함되지 않습니다.

> 💡 팁: 디지털 휴먼 이미지 한 장과 내장 TTS만 있으면 충분합니다. 별도 음성 도구가 필요 없습니다.

## 일반 텍스트-투-비디오: 기본적으로 내레이션 없음

텍스트 프롬프트를 영상으로 만들기만 하고 화면에 말하는 사람이 없다면 자동 음성도 자막도 생성되지 않습니다. 순수한 화면만 나오므로 내레이션과 자막은 편집 도구에서 직접 처리해야 합니다. 생성 제한도 참고하세요: 클립당 최대 15–20초, 해상도 720p, 요청 제한 분당 16회입니다.

## 자막은 어떻게 추가하나요?

일반 텍스트-투-비디오 영상에는 자막이 없습니다. CapCut, Premiere 같은 편집 도구에서 내보낸 후 자막을 굽는(burn-in) 방식으로 추가하세요. 처음부터 자막이 필요하다면 토킹헤드 모드로 전환하세요. 이 모드의 영상에는 내레이션과 동기화된 자막이 포함됩니다.

## 데모에서 직접 체험해 보세요

온라인 Demo와 Studio 양쪽에 토킹헤드 진입점이 있고, /api-docs에서 전체 API도 공개되어 있습니다. 지금 바로 이미지 한 장으로 내레이션 있는 발표자 영상을 만들어 보세요.

- [데모 체험하기](https://video.lichuanyang.top/ko/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ko/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top