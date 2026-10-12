> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# 무료 토큰: 텍스트 모델 API를 무료로 얻는 두 가지 방법

AMD Radeon Cloud와 OpenRouter 무료 모델을 Agnes Video Generator의 텍스트 공급자에 연결해 AI 시나리오와 프롬프트를 비용 없이 돌리세요

v7.0.0부터 Agnes Video Generator의 텍스트 생성 계층은 외부 공급자를 지원합니다. AI 시나리오 작성, 장면 프롬프트, 시 분할, 원고 세분화, 이미지 프롬프트 재작성을 내장 Agnes 모델 대신 직접 설정한 무료 모델로 처리할 수 있습니다. 지금 쓸 만한 두 가지는 AMD 공식 Radeon Cloud 무료 모델 API와 ID가 `:free`로 끝나는 OpenRouter 무료 모델입니다.

> 📖 **Official page:** [무료 토큰: 텍스트 모델 API를 무료로 얻는 두 가지 방법](https://video.lichuanyang.top/ko/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/guides/free-tokens

## 두 가지 무료 경로

### AMD Radeon Cloud — AMD 공식 무료 모델 API

텍스트 모델은 현재 AMD Radeon Cloud를 권장합니다 — AMD 공식 무료 모델 API입니다. 다른 업체의 무료 모델 연결도 지원합니다(유료 모델도 쓸 수 있지만 필요하지는 않습니다).

- 발급 경로: Token Factory에 로그인해 Public Free Model APIs를 열면 키를 받을 수 있습니다(휴대폰·이메일·GitHub 로그인 모두 가능, 카드 등록 불필요).
- 프로토콜은 ‘OpenAI 호환’을 선택하고 Base URL은 아래 값을 사용하세요.
- 무료 공유 엔드포인트에서 여러 주류 모델(예: DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B)을 제공하며 키 하나로 모든 모델을 씁니다. 실제 목록은 페이지에서 확인하세요.
- 주의: 공유 엔드포인트는 키와 IP 단위로 제한되며 일일 상한이 있습니다. 디버깅과 가벼운 텍스트 작업에 적합하고 프로덕션급 고동시성 API로는 권장하지 않습니다.

**Base URL(OpenAI 호환 프로토콜)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Token Factory에서 키 받기](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — 무료 모델 통합 게이트웨이

OpenRouter는 여러 업체의 모델을 하나의 OpenAI 호환 엔드포인트로 모아 주고, 상당수가 무료 변형을 제공합니다. 모델 ID가 `:free`로 끝나면 무료로 호출할 수 있고 키 하나로 모든 모델을 씁니다. 여러 모델을 한 번에 확보하거나 문체를 비교할 때 편합니다.

- 발급 경로: OpenRouter에 가입하고(Google/GitHub 로그인 가능) Keys 페이지에서 API 키를 만듭니다. 카드 등록은 필요 없습니다.
- 무료 모델 예시: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` 등. 목록은 수시로 바뀌니 공식 무료 모델 목록을 확인하세요.
- 요청 제한: 무료 변형은 분당·일일 요청 상한이 있고 등급은 계정의 누적 구매액으로 정해집니다. 계정이나 키를 늘려도 우회할 수 없습니다. 상위 공급자 제한으로 429가 올 수 있으며 이때는 재시도하면 됩니다.
- 사용법: 프로토콜은 역시 ‘OpenAI 호환’, Base URL은 아래 값이며 모델 id(`:free` 접미사 포함)를 공급자의 모델 목록에 넣으면 됩니다.

**Base URL(OpenAI 호환 프로토콜)**: `https://openrouter.ai/api/v1`

- [OpenRouter에서 키 만들기](https://openrouter.ai/keys)

## 자체 호스팅 버전에 연결하는 단계

1. 1. AMD 또는 OpenRouter에서 무료 키를 받습니다.
2. 2. 자체 호스팅 버전 v7.0.0 이상을 배포합니다(웹 Studio는 여전히 내장 Agnes 텍스트 모델을 사용하며 외부 공급자는 열려 있지 않습니다).
3. 3. 로컬 Web UI(기본 http://localhost:8765)를 열고 설정의 ‘공급자 관리’에서 ‘공급자 추가’를 누릅니다.
4. 4. ‘OpenAI 호환’ 프로토콜을 고르고 해당 Base URL과 키를 붙여 넣은 뒤, ‘가져오기’로 모델을 받아오거나 id를 직접 입력합니다. 저장 후 텍스트 모델을 그 공급자의 모델로 바꿉니다.

## 유의 사항

- 이 기능은 현재 자체 호스팅 버전(v7.0.0 이상)에서만 제공됩니다. 웹 Studio는 계속 내장 Agnes 텍스트 모델을 사용하며 이후 릴리스에서 지원될 예정입니다.
- 무료 한도는 제한적이고 언제든 바뀔 수 있습니다. 먼저 작은 작업으로 확인한 뒤 상시 사용 여부를 정하세요.
- 키는 사용자의 자체 호스팅 인스턴스(또는 브라우저)에만 저장되며 이 사이트로 전송되지 않습니다. 다만 키를 공개적으로 공유하지 마세요.
- 이미지·비디오 모델은 아직 적합한 무료 대안이 없어 설정할 수 없습니다. 좋은 모델을 알고 있다면 GitHub Issue나 Discussion으로 알려 주세요.

## 제작 시작하기

무료 텍스트 모델을 설정하면 AI 시나리오, 장면 프롬프트, 이미지 프롬프트가 모두 내 공급자를 거치고 영상 생성은 그대로 무료입니다.

- [웹 Studio 열기](https://video.lichuanyang.top/ko/studio)
- [셀프 호스팅 안내](https://video.lichuanyang.top/ko/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/ko/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top