> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.fa)

# AI 비디오 생성 도구 완전 가이드: 오픈소스 모델부터 온라인 플랫폼까지

18개 도구에 혼란? 하나의 매트릭스로 정리하고 GPU 없이 시작하는 방법을 알려드립니다.

**AI 비디오 생성 도구**은 텍스트, 이미지, 참조 이미지에서 자동으로 비디오 클립을 생성하는 소프트웨어입니다. 산업급 온라인 플랫폼, 무료 오픈소스 로컬 모델, 무료 API 온라인 도구 세 진영으로 나뉩니다.

'AI 비디오 생성 도구'를 검색하면 Kling, Seedance, Sora, Runway, Wan2.1, HunyuanVideo, CogVideoX, LTX-Video… 이름만 잔뜩. 초보자와 중소기업 소유주를 위해 6차원 매트릭스로 3가지 카테고리로 분류하고 선택 결정 트리와 3단계 실전을 제공합니다.

> 📝 **작성자 참고: ** Agnes Video Generator 작성자가 실무 기반으로 작성. 언급된 오픈소스 모델(Wan2.1, HunyuanVideo, CogVideoX, LTX-Video, SkyReels-V2)은 모두 arXiv 논문을 보유하고 있습니다.

> 📖 **Official page:** [AI 비디오 생성 도구 완전 가이드: 오픈소스 모델부터 온라인 플랫폼까지](https://video.lichuanyang.top/ko/learn/tools)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/learn/tools

## 핵심 요약

- 세 진영: 산업급 플랫폼(유료), 무료 오픈소스 로컬(GPU 필요), 무료 API 온라인(하드웨어 불필요).
- 오픈소스는 고품질이지만 GPU 장벽; 산업급은 강력하지만 유료.
- Agnes Video Generator는 무료 API, GPU 불필요, 브라우저에서 생성.
- GPU 없이도 AI 비디오 제작 가능 — 무료 API 도구로 가능.
- 선택 기준 4가지: 예산, 하드웨어, 일관성 요구, 클립 길이.

## 1. AI 비디오 생성 도구란?

텍스트, 이미지, 참조 이미지에서 자동으로 비디오를 생성하는 소프트웨어. 핵심 기능: **텍스트→비디오**와 **이미지→비디오**. 기존 편집 소프트웨어와의 차이: 전자는 무에서 생성, 후자는 기존 소재를 편집.

**핵심 기능:**

- **텍스트→비디오: ** 텍스트 프롬프트만으로 모델이 장면을 생성. agnes-video-2.5-flash의 주요 기능.
- **이미지→비디오: ** 이미지를 업로드하면 모델이 움직이게 합니다. Agnes는 **단일 참조 이미지**을 지원합니다.
- **참조 이미지 조건화: ** 참조 이미지로 외형, 스타일, 장면을 고정. 산업급 플랫폼이 가장 철저.

### ≠ 편집 소프트웨어: 생성 vs 편집

| 차원 | AI 도구 | 기존 편집 소프트웨어 |
| --- | --- | --- |
| 본질 | 무에서 **생성** | 기존 소재 **편집/결합** |
| 입력 | 텍스트 / 이미지 / 참조 이미지 | 촬영된 비디오, 이미지, 오디오 |
| 강점 | 크리에이티브 샷, 존재하지 않는 장면 | 리듬, 전환, 자막, 색보정 |
| 관계 | "소재 샷" 생성 | 샷을 "완성품"으로 결합 |

생성 도구는 "소재를 만들고", 편집 소프트웨어는 "완성품을 조립". 대체재가 아닌 상하류.

## 2. 6차원 분류 매트릭스

AI 비디오 도구 시장을 6차원으로 분류. 40+ 도구 중 엄선.

| 도구 | 유형 | 등급 | 가격 | 실행 | 오픈소스 | 커스텀 |
| --- | --- | --- | --- | --- | --- | --- |
| HunyuanVideo 1.5 | 모델 | 🏭 산업급 | 💻 GPU 필요 | 스크립트/Comfy | ✅ | ★★★ |
| Wan2.1 | 모델 | 🏭 산업급 | 💻 GPU 필요 | 스크립트/Comfy | ✅ | ★★★ |
| Open-Sora 2.0 | 모델 | 🏭 산업급 | 💻 GPU(대) | 스크립트 | ✅ | ★★★ |
| CogVideoX | 모델 | ⚙️ 중급 | 💻 GPU(4090) | 스크립트/Comfy | ✅ | ★★★ |
| LTX-Video | 모델 | ⚙️ 중급 | 💻 GPU(16G) | 스크립트/Comfy | ✅ | ★★★ |
| SkyReels-V2 | 모델 | ⚙️ 중급 | 💻 GPU 필요 | 스크립트 | ✅ | ★★★ |
| ViMax | 파이프라인 | 🏭 산업급 | 💰 API Key | CLI/TUI | ✅(MIT) | ★★★ |
| MoneyPrinterTurbo | 파이프라인 | ⚙️ 중급 | 💰 LLM API | Web GUI | ✅ | ★★ |
| OpenCut | 앱 | ⚙️ 중급 | 🈚 무료 | ☁️ 브라우저 | ✅ | ★★ |
| Agnes Video Generator (이 사이트) | 앱/API | 🏭 산업급 | 🈚 무료 API | ☁️ 온라인 | ✅(MIT) | ★★ |

## 세 진영 전체 보기

### ① 산업급 온라인 플랫폼: Kling / Seedance / Sora / Runway / Veo

'바로 사용 가능한 가장 강력한' 유료 진영. Kling, Seedance, Sora 2, Runway Gen-4, Veo.

- Seedance:  캐릭터별 참조 이미지. 4–15초, v2.5 30초.
- Kling:  1–4장 참조, Subject Library 3.0, 3분까지 연속.
- Sora 2:  캐릭터 프로필 크로스클립 재사용. 20초, extend 지원.
- Runway Gen-4:  World Consistency. 5/10초.

**구독 또는 크레딧제. 전문 팀向け.**

### ② 무료 오픈소스 로컬 모델

무료, 제어 가능, 데이터 로컬. 하지만 하드웨어 장벽. Wan2.1, HunyuanVideo 1.5, LTX-Video, SkyReels-V2, CogVideoX.

비용은 VRAM과 전기: RTX 4090 ~$1,600, 클라우드 GPU $0.34/시간~. '소프트웨어 무료, 하드웨어 유료'.

### ③ 무료 API 기반 온라인 도구: Agnes Video Generator

**Agnes Video Generator**는 프론트엔드에서 Agnes 모델 API를 호출하는 무료 AI 비디오 사이트. 로컬 설치나 GPU 불필요.

Agnes Video Generator

- 클립당 최대 4–12초 (4/5/6/8/10/12초 선택, 연속 없음);
- 이미지→비디오 참조 1장만;
- 크로스샷 일관성 관리 없음;
- 오디오 트랙 생성 없음.

Agnes는 '단일 세그먼트, 단일 참조, 최대 ~4–12초' 무료 즉시 생성 엔진.

| 진영 | 대표 | 가격 | GPU? | 대상 |
| --- | --- | --- | --- | --- |
| ① 산업급 | Kling/Seedance/Sora | 구독/크레딧 | ❌ | 전문 팀 |
| ② 오픈소스 | Wan2.1/CogVideoX | 무료 (GPU 필요) | ✅ | 기어/GPU 소유자 |
| ③ 무료 API | Agnes Video Generator | 🈚 무료 | ❌ | 초보/중소기업 |

## 4. 선택 결정 트리

네 가지 질문에 답하면 위치가 정해집니다:

- Q1 예산은?
- Q2 GPU가 있나요?
- Q3 크로스샷 일관성이 필요한가요?
- Q4 클립 길이는?

## 5. 초보 제로 장벽 시작

환경 설정 불필요, GPU 불필요, 3단계.

1. **데모를 열고 텍스트→비디오 또는 이미지→비디오를 선택.** [무료 데모](https://video.lichuanyang.top/ko/demo) 페이지에서 프롬프트를 작성하거나 참조 이미지를 업로드.
2. **명확한 프롬프트를 작성하고 파라미터 설정.** 피사체, 동작, 장면, 카메라. 팁: [AI 비디오 프롬프트 팁](https://video.lichuanyang.top/ko/guides/prompt-tips).
3. **생성, 미리보기, 다운로드 후 편집.** 다운로드 후 편집 소프트웨어에서 나레이션, 자막, 음악과 결합.

## 6. FAQ

**AI 비디오 생성 도구란?**

텍스트, 이미지, 참조에서 비디오를 자동 생성. 편집 소프트웨어와의 차이: 생성 vs 편집.

**종류는?**

세 진영: ① 산업급(유료); ② 무료 오픈소스(GPU 필요); ③ 무료 API(하드웨어 불필요).

**오픈소스 vs 플랫폼?**

오픈소스: 코드 공개, GPU 필요. 플랫폼: 브라우저, 구독, 더 강한 일관성, 폐쇄적.

**무료 생성기는?**

두 가지: 오픈소스 로컬(GPU 필요); 무료 API(Agnes Video Generator, GPU 불필요).

**GPU 없이 가능?**

네. 무료 API 도구(Agnes Video Generator)로 가능.

**Agnes Video Generator란?**

Agnes 모델 API를 호출하는 무료 AI 비디오 사이트. GPU 불필요, ~10초, 참조 1장.

**초보자는 무엇을?**

예산 없음 GPU 없음 → Agnes; GPU 있음 → CogVideoX; 상업 예산 → Kling/Sora.

## 7. 요약

세 진영; GPU 없이도 가능; Agnes가 최고의 제로コスト 파트너.

- 출력 타입을 알고 싶나요? 제②편 [AI 비디오 7가지 출력 타입 →](https://video.lichuanyang.top/ko/learn/outputs-pipelines)
- 비용을 알고 싶나요? 제③편 [AI 비디오 제작 비용 공개 →](https://video.lichuanyang.top/ko/learn/cost-control)
- 바로 시작! [첫 비디오 무료 생성 →](https://video.lichuanyang.top/ko/demo)

AI 비디오의 장벽은 생각보다 낮습니다 — 필요한 것은 GPU가 아니라 바로 시작할 수 있는 입구.

## Official Resources

- Official page: https://video.lichuanyang.top/ko/learn/tools
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top