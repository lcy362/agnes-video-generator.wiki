> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **이 페이지는 이동되었습니다. 공식 사이트는 이 내용을 다음 위치에서 제공합니다:** [Agnes 모델 API 호출 가이드](https://video.lichuanyang.top/ko/api-docs)。对应 wiki 页面：[[API-Docs.ko]]。
> 🔗 **New official page:** https://video.lichuanyang.top/ko/api-docs

# Agnes 모델 API 호출 가이드

서드파티 도구 불필요——HTTP로 직접 Agnes 비디오 모델 호출, 완전한 Python 코드 예제 포함

## 사전 요구사항

API를 호출하기 전에 필요한 것:

- 유효한 Agnes API Key (Agnes Cloud Platform에서 획득)
- 기본적인 HTTP 요청 지식 (Python 예제 제공, 모든 언어에서 작동)

## API 엔드포인트

인증 방식 — 모든 API 요청은 헤더에 Bearer Token 인증을 포함해야 합니다:

## 요청 본문

POST 요청을 보내고 JSON 본문에 다음 매개변수를 포함합니다:

| 매개변수 | 유형 | 필수 | 설명 |
| --- | --- | --- | --- |
| string | string | 예 | 비디오 설명 텍스트 (영어 또는 중국어), 권장 20-200자 |
| number | string | 아니오 | 비디오 길이(초), 기본값 5, 범위 3-30 |
| string | string | 아니오 | 해상도: 720p / 1080p, 기본값 1080p |
| string | string | 아니오 | 비디오 스타일: cinematic / anime / realistic / abstract |
| boolean | string | 아니오 | AI 내레이션 생성 여부, 기본값 false |
| string | string | 아니오 | 내레이션 언어: zh / en / ja / ko 등, narration=true 필요 |
| boolean | string | 아니오 | 자막 생성 여부, 기본값 false |

## 완전한 Python 예제

작업 제출, 상태 폴링, 비디오 가져오기의 완전한 Python 예제:

코드를 작성하고 싶지 않으신가요? — 위의 모든 API 호출——인증, 매개변수 구성, 상태 폴링, 오류 재시도——는 Agnes Video Generator가 이미 처리합니다. 브라우저를 열고 아이디어를 입력한 후 원클릭으로 비디오를 생성하세요. Agnes 비디오 모델을 사용하는 가장 간단한 방법입니다.

## Official Resources

- Official page: https://video.lichuanyang.top/ko/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top