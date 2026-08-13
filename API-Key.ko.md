> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Agnes AI API 키 무료로 받기 — 완전 가이드

Agnes Video Generator의 모든 AI 기능은 무료 Agnes API로 구동됩니다. 3분 등록, 세 가지 설정 방법, 제로 비용으로 AI 영상 제작을 시작하세요.

> 📖 **Official page:** [Agnes AI API 키 무료로 받기 — 완전 가이드](https://video.lichuanyang.top/ko/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/guides/api-key

## 키 받는 방법

1. **가입 페이지 열기**

platform.agnes-ai.com 에 접속해 이메일로 가입 — 완전 무료, 신용카드 불필요.
2. **키 관리 열기**

로그인 후 콘솔에서 'API Key' 또는 '키 관리'를 찾으세요.
3. **키 생성 및 복사**

생성을 클릭하고 API 키를 복사 — 긴 영문·숫자 문자열입니다. 안전한 곳에 보관하세요.
4. **무료로 사용 시작**

키를 Web UI에 붙여넣거나 환경 변수로 설정하면 무료로 무제한 영상을 생성할 수 있습니다.（API 요청 분당 최대 16회）

## 세 가지 설정 방법

하나만 선택하면 됩니다 — 초보자는 방법 1을 권장.

### 방법 1: Web UI에 붙여넣기 (초보자 권장)

서비스 시작 후 http://localhost:8765 를 열고 페이지 상단 입력란에 키를 붙여넣고 저장 — 즉시 적용됩니다.


### 방법 2: 환경 변수 AGNES_API_KEY

Docker 및 서버 배포에 최적 — 키가 UI에 노출되지 않습니다.

```bash
export AGNES_API_KEY="your-api-key"
# 또는 시작 명령 앞에:
AGNES_API_KEY=your-api-key ./start.sh
```

### 방법 3: API로 설정

Web UI에 입력하는 것과 동일한 효과 — 스크립트 설정에 편리합니다.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## 설정 성공 확인 방법

- 저장 후 바로 생성 시작 — 키가 잘못되면 생성 시 401 오류가 반환됩니다.
- 복사할 때 주변에 공백이 들어가지 않게 주의하세요. 공백 하나가 인증을 실패하게 만듭니다.

## 키를 사용할 수 있는 곳

- 공식 웹사이트 온라인 데모 (설치 불필요 — 키를 붙여넣고 바로 사용)
- 로컬에 배포한 Agnes Video Generator (셀프 호스팅 가이드 참조)
- 웹 스튜디오 (브라우저에서 장면 조립)
- Agnes API 직접 호출 (API 문서 및 호출 가이드 참조)

## 3분이면 끝 — 지금 시작하세요

키를 받았다면 가장 빠른 체험 방법은 공식 온라인 데모 — 설치할 소프트웨어가 없습니다.

[온라인 데모 열기 →](https://video.lichuanyang.top/ko/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ko/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top