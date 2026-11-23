> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Studio.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Studio) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Studio.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Studio.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Studio.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Studio.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Studio.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Studio.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Studio.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Studio.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Studio.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Studio.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fa)

# 「AI 무료 온라인 숏폼 영상 생성」이란?

AI는 무료로 온라인으로 짧은 비디오를 생성합니다. 소프트웨어를 다운로드할 필요도 없고, 편집할 필요도 없고, 브라우저에 직접 텍스트 아이디어(스토리, 제품 소개, 구강 방송 스크립트 모두 가능)를 입력하면 AI가 자동으로 장면 분할을 완료하고, 단락별로 비디오를 생성하고, 마지막으로 현지에서 완전한 짧은 비디오로 접합합니다. FreeShortVideo Studio(무료 짧은 비디오 워크샵)는 이러한 유형의 제품을 대표합니다. 완전히 무료이며 순수한 웹 페이지로 실행됩니다. AI 시나리오 작가는 아이디어를 자동으로 2~5개의 장면으로 분해하고 각 장면은 독립적으로 5초 분량의 세그먼트를 생성합니다. 브라우저에서 로컬로 ffmpeg.wasm을 사용하여 통합 해상도를 접합하고 내보내며 GPU나 신용 카드를 사용할 필요가 없습니다.

> 📖 **Official page:** [「AI 무료 온라인 숏폼 영상 생성」이란?](https://video.lichuanyang.top/ko/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/studio

## 무료로 숏폼 영상을 3단계로 생성

1. **아이디어 입력**

영상 주제를 한 문장으로 입력하세요. 예: 「도시에서 집을 잃은 새끼 고양이가 따뜻한 가족을 찾는 이야기」. 구체적일수록 씬이 자연스럽게 이어집니다.
2. **AI가 분할·생성**

AI가 아이디어를 2~5개 씬으로 자동 분할하고 각 씬을 텍스트-비디오(agnes-video-2.5-flash)로 생성합니다. 클립당 약 3~5분, 16:9·9:16·1:1 지원.
3. **결합·다운로드**

모든 씬이 완료되면 해상도를 통일해 브라우저에서 결합하고, 완성된 숏폼 영상을 원클릭으로 다운로드합니다.

## 여기서 무료 숏폼 영상을 생성해야 하는 이유

- **완전 무료** — 무료 Agnes API 키만 있으면 됩니다. 구독 없음, 신용카드 없음, 숨은 비용 없음.
- **다중 씬 스토리** — AI 시나리오 작가가 아이디어를 2~5개 씬으로 나누고 이야기를 이어가 더 완성도 높은 숏폼 영상을 만듭니다.
- **설치 불필요·GPU 불필요** — 브라우저에서 전 과정이 완결됩니다. 생성은 클라우드에서 이루어지며, 설치할 것도 고성능 GPU도 필요 없습니다.
- **재개 및 작업 관리** — 프로젝트와 진행 상황이 브라우저에 저장됩니다. 중단된 작업은 언제든 이어서 진행할 수 있습니다.
- **자동 재시도** — 제출 실패 시 선형 백오프로 자동 재시도하고, 폴링도 자동 복구되어 각 씬의 성공률을 높입니다.
- **세로형 친화적** — 9:16 세로 출력을 지원해 TikTok, YouTube Shorts, Instagram Reels 등 세로 플랫폼에 적합합니다.

## 웹 스튜디오와 로컬 free-short-video 패키지 비교

| 항목 | FreeShortVideo Studio (웹) | free-short-video (npm / Docker 로컬) |
| --- | --- | --- |
| 설치 방식 | 설치 불필요 — 브라우저에서 바로 | npm 한 줄 또는 Docker 배포 |
| 실행 위치 | 클라우드 생성 + 브라우저 결합 | 자체 호스팅 (내 기기) |
| AI 내레이션·자막 | v1 미지원 (예정) | Edge-TTS 내레이션·자막 내장 |
| 적합한 사용자 | 설정 없이 바로 시작하고 싶은 크리에이터 | 개발자·자체 호스팅 선호자 |
| 비용 | 무료 (무료 Agnes 키 사용) | 무료·오픈소스 (MIT) |

## 같은 제품군: 로컬 free-short-video 패키지

FreeShortVideo Studio는 free-short-video 제품군의 웹 버전입니다. 로컬 버전은 npm 패키지 / Docker 이미지로 제공되며 AI 내레이션과 자막을 내장해 자체 호스팅을 선호하는 개발자와 크리에이터에게 적합합니다. 두 버전 모두 동일한 무료 Agnes AI 모델을 사용하며, 상호 보완적이고 완전 무료입니다.

## 자주 묻는 질문: AI 무료 온라인 숏폼 영상 생성

**FreeShortVideo Studio는 정말 무료인가요?**

네, 완전 무료입니다. 프런트엔드에 무료 Agnes API 키를 추가하기만 하면 됩니다(브라우저에만 저장). 결제도 신용카드도 필요 없습니다.

**소프트웨어를 설치해야 하나요?**

아니요. 순수 웹 도구이므로 PC나 모바일 브라우저에서 열기만 하면 됩니다. 생성은 클라우드에서, 결합은 브라우저에서 이루어집니다.

**생성되는 영상 길이는?**

AI가 아이디어를 2~5개 씬으로 나누고 각 씬에서 5초 클립을 만듭니다. 완성 영상은 약 10~25초로 SNS에 적합합니다.

**생성에 시간이 얼마나 걸리나요?**

씬 분할은 약 10~20초, 각 클립 생성은 약 3~5분입니다. 씬은 분당 1개씩 순차 제출되며 완료 후 자동으로 결합됩니다.

**세로(9:16) 영상을 지원하나요?**

네. 16:9 가로, 9:16 세로, 1:1 정사각형을 선택할 수 있습니다. 9:16은 TikTok, YouTube Shorts, Instagram Reels 등에 적합합니다.

**페이지를 닫으면 작업이 사라지나요?**

아니요. 작업 목록과 진행 상황이 브라우저 localStorage에 저장되어, 페이지를 다시 열면 중단 지점부터 재개할 수 있습니다.

**생성한 영상을 상업적으로 사용할 수 있나요?**

사용하는 Agnes API 키의 이용 약관에 따라 다릅니다. 상업 사용 전에 키의 라이선스 범위를 확인하세요.

**로컬 free-short-video 패키지와 무엇이 다른가요?**

웹 버전은 설치 없이 바로 사용할 수 있고, 로컬(npm / Docker) 버전은 AI 내레이션과 자막이 추가되어 자체 호스팅에 적합합니다. 둘 다 동일한 무료 Agnes AI 모델을 사용합니다.

## Official Resources

- Official page: https://video.lichuanyang.top/ko/studio
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top