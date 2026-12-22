> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.fa)

# AI 비디오로 무엇을 만들 수 있나? 7가지 산출물 유형과 완전한 파이프라인

AI 비디오는 '이미지를 움직이는 것' 그 이상 — 숏드라마부터 디지털 휴먼까지, 7가지 출력 타입, 각각 다른 도구와 파이프라인.

**AI 비디오 출력 타입**는 7가지 카테고리로 분류: 숏드라마, 템플릿短视频, 기업 홍보, 시/예술 애니메이션, 이커머스, 디지털 휴먼, 교육.

> 📝 **작성자 참고: ** 도구 매칭과 파이프라인은 Agnes Video Generator 작성자의 실무에서.

> 📖 **Official page:** [AI 비디오로 무엇을 만들 수 있나? 7가지 산출물 유형과 완전한 파이프라인](https://video.lichuanyang.top/ko/learn/outputs-pipelines)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/learn/outputs-pipelines

## 1. 7가지 출력 타입

| 출력 타입 | 추천 도구 | 파이프라인 | 핵심 |
| --- | --- | --- | --- |
| 숏드라마 | 산업급(Kling/Seedance/Sora), 오픈소스+ComfyUI | 텍스트→분할→편집→나레이션→완성 | 크로스샷 일관성 필요 |
| 템플릿短视频 | Seedance/Kling, ReCamMaster | 템플릿→업로드→자동생성→공유 | 템플릿 엔진 핵심 |
| 기업 홍보/광고 | 산업급(Kling/Sora), Agnes 단일샷 | 스토리보드→생성→나레이션→편집 | 품질 우선 |
| 시/예술 애니메이션 | Agnes 자연 슬로우모션 | 시→줄별 생성→AE/자막→완성 | 독립 샷, 일관성 불필요 |
| 이커머스 | 산업급+Agnes; Wan2.1 | 제품 사진→이미지→비디오→자막→BGM | 5–15초 |
| 디지털 휴먼 | HeyGen/Synthesia/D-ID | 스크립트→아바타→생성→B-roll | Agnes Video Generator에 디지털 휴먼 방송 모드 내장(단일 아바타); 여러 아바타는 외부 플랫폼 필요 |
| 교육 애니메이션 | Seedance/Kling+오픈소스 | 교안→포인트별 생성→나레이션→자막 | 혼합 샷 |

## 2. 공통 파이프라인: 11단계

모든 AI 비디오는 11단계 공통 파이프라인을 거칩니다.

① 요구사항 → → ② 스토리보드 → → ③ 스타일 → → ④ 소재 → → ⑤ 생성 → → ⑥ 화질 → → ⑦ 나레이션 → → ⑧ BGM → → ⑨ 편집 → → ⑩ 자막 → → ⑪ 내보내기

## 3. 타입별 매칭

- **숏드라마** — 크로스샷 일관성 필요. 산업급+오픈소스. Agnes는 단일 샷에 적합.
- **템플릿短视频** — 템플릿 엔진 의존. Agnes는 부적합.
- **기업 홍보/광고** — 품질 우선. 산업급+Agnes 단일 샷.
- **시/예술 애니메이션** — 각 샷 독립 — Agnes의 강점. 자연 슬로우모션과 예술 영상.
- **이커머스** — 5–15초. Agnes 이미지→비디오로 제품 사진 애니메이션.
- **디지털 휴먼** — Agnes Video Generator에는 '디지털 진행자' 모드가 내장되어 있습니다: 아바타 참조 이미지 한 장으로 말하는 영상을 생성합니다(이미지→루프형 i2v→TTS 음성→자막). 여러 아바타나 정밀 립싱크·모션 라이브러리가 필요하면 HeyGen/Synthesia/D-ID 등을 사용하세요.
- **교육 애니메이션** — 롱/숏 샷 혼합. 지식 포인트별 생성.

## 4. Agnes 최적 출력 타입

종합: Agnes Video Generator는 **프로모 샷, 시/예술, 이커머스, 숏드라마 단일 샷, 디지털 진행자**에 가장 적합 — 단일·독립·단일 아바타·최대 약 4–12초. 강한 애니메이션 스타일이나 다중 캐릭터 일관성은 외부 도구와 조합이 필요합니다.

## 5. FAQ

**AI 비디오로 무엇을?**

7가지: 숏드라마, 템플릿, 홍보, 시, 이커머스, 디지털 휴먼, 교육.

**출력 타입은?**

숏드라마, 템플릿, 홍보, 시, 이커머스, 디지털 휴먼, 교육.

**제작 단계?**

11단계: 요구사항→스토리보드→스타일→소재→생성→화질→나레이션→BGM→편집→자막→내보내기.

**편집 소프트웨어 없이?**

짧은 비디오는 생성 도구만으로 가능.

**초보자에게 적합한가?**

네. Agnes Video Generator로 3단계면 첫 비디오.

**Agnes로 만들 수 있는 타입?**

프로모, 시, 이커머스, 단일 샷 — 10초 이내.

## 다음 단계는?

- 1편을 안 읽었나요? [AI 비디오 도구 가이드 →](https://video.lichuanyang.top/ko/learn/tools)
- 비용은? ③편 [AI 비디오 비용 공개 →](https://video.lichuanyang.top/ko/learn/cost-control)
- 시작! [첫 비디오 무료 생성 →](https://video.lichuanyang.top/ko/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ko/learn/outputs-pipelines
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top