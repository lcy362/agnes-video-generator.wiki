> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fa)

> ⚠️ **이 페이지는 이동되었습니다. 공식 사이트는 이 내용을 다음 위치에서 제공합니다:** [Agnes AI 비디오 모델 개요](https://video.lichuanyang.top/ko/api-docs)。对应 wiki 页面：[[API-Docs.ko]]。
> 🔗 **New official page:** https://video.lichuanyang.top/ko/api-docs

# Agnes AI 비디오 모델 개요

Agnes 비디오 모델의 모든 기능을 한번에 살펴보세요: 핵심 기능부터 버전 진화까지, 이 기사만으로도 충분합니다.

## Agnes란?

Agnes는 텍스트-투-비디오, 이미지-투-비디오 등 다양한 모드를 지원하는 무료 및 개방형 비디오 생성 AI 모델 시리즈입니다. 모델은 클라우드에서 추론되며, 사용자는 고성능 그래픽 카드 없이도 전문가급 AI 비디오를 얻을 수 있다. Agnes는 오픈소스 커뮤니티에 의해 지속적으로 반복되며, v1의 기본 빈센트 비디오부터 v3의 복잡한 장면 서사와 다국어 내레이션에 이르기까지 능력의 경계가 계속 넓어지고 있다.

## 핵심 기능

- **텍스트-비디오 (Text-to-Video)** — 텍스트 설명으로 동영상 자동 생성. 중영어 지원, 길이 3-30초, 해상도 720p-1080p, 스타일 제어.
- **이미지-비디오 (Image-to-Video)** — 이미지를 시작 프레임으로 업로드, 내용과 스타일 기반 동영상 생성. 제품 데모, 로고 애니메이션에 적합.
- **AI 음성 나레이션 (TTS)** — 다국어 나레이션 자동 합성. 22개 이상 언어 지원, 자연스러운 음성 무료 제공.
- **자동 자막** — 나레이션 기반 시간 정렬 자막 자동 생성. SRT 내보내기 지원.

## 모델 버전

| 버전 | 출시일 | 주요 개선 사항 | 상태 |
| --- | --- | --- | --- |
| Agnes v1 | 2024 Q1 | 기본 텍스트-비디오, 3-10초, 고정 스타일 | 보관됨 |
| Agnes v2 | 2024 Q3 | 이미지-비디오 추가, 다중 스타일, 해상도 선택 가능 | 사용 가능 |
| Agnes v3 | 2025 Q1 | 복잡 장면 내레이션, 다국어 TTS, 자동 자막, 30초 확장 | 권장 |

## 접근 방법

Agnes 모델 호출 3가지 방법:

- REST API 직접 사용——가장 유연, 개발자 앱 통합에 이상적
- Agnes Video Generator 사용——노코드 GUI, 원클릭 생성
- Agnes Cloud Platform 통해——온라인 웹 인터페이스, 등록 후 즉시 사용

## Official Resources

- Official page: https://video.lichuanyang.top/ko/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top