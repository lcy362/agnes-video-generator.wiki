> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# AI 에이전트가 이 프로젝트를 운영하도록

스킬 하나만 설치하면, 그다음엔 원하는 결과만 말하면 됩니다

이 스킬은 독립적입니다. 서비스 설치, 영상 제작, 실패 원인 파악을 스스로 하며, 이 프로젝트는 그가 다루는 엔진일 뿐입니다. 저장소를 clone 하거나 명령을 외울 필요가 없습니다.

> 📖 **Official page:** [AI 에이전트가 이 프로젝트를 운영하도록](https://video.lichuanyang.top/ko/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/guides/agent-skills

## 하는 일: 하나의 루프

- 설치: 환경을 확인하고 동의를 받아 서비스를 `~/.agnes-video`에 설치한 뒤 시작하고 검증
- 제작: 파이프라인을 고르고 API 키를 안전하게 받아 작업을 제출하고 진행을 보고
- 전달: 완성 파일을 출력 디렉터리로 복사하고 경로·길이·해상도를 보고
- 진단: 실패 시 증거를 모아 설정·업스트림 용량·실제 결함 중 무엇인지 분류
- 수정: 동의 후 작은 결함을 고치고 사전 점검을 통과시켜 PR을 엽니다

## 설치: 명령 두 줄

**권장: flint 로 설치**

flint는 로컬 우선 오픈소스 스킬 관리자입니다. 이 스킬을 한 번 등록하면 어떤 에이전트나 프로젝트 디렉터리로든 배포할 수 있습니다. 로컬 소스만 다루고 대신 clone 하지 않으므로, 등록할 대상은 위에서 clone 한 디렉터리입니다. 무료이며 스타를 환영합니다.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**에이전트가 서비스를 직접 설치**

스킬이 필요할 때 서비스를 설치하고 시작하므로 미리 clone 할 필요가 없습니다. 실행 환경, 설정, 완성 영상은 하나의 데이터 루트에 남고 다음 실행에서는 아무것도 설치하지 않습니다.

**또는: 직접 복사 (flint 없이)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

같은 스킬은 평범한 디렉터리입니다. 프로젝트의 .agents/skills/에 복사하면 그 디렉터리를 읽는 에이전트가 사용할 수 있습니다. 대신 프로젝트마다, 새 에이전트마다 반복해야 합니다.

## 설치 후에는 결과를 요청하세요

- 내 작업이 실패했어 — 원인을 찾고 고칠 가치가 있는지 알려줘.
- 크리에이티브 영상이 무음으로 나왔어. 나레이션과 자막을 설정해서 실행해 줘.
- 완료된 작업을 가져다 스토리보드 프롬프트를 개선하고 영향받는 부분만 다시 생성해 줘.

- [스킬 저장소](https://github.com/lcy362/agnes-video-generator-skills)
- [전체 설명(저장소 문서)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## 에이전트가 가장 도움이 되는 곳: 수동 모드

수동 모드는 체크포인트에서 파이프라인을 멈춥니다. 에이전트는 산출물 매니페스트를 읽고 파일을 직접 편집하고, 다시 실행될 하위 단계를 미리 보여준 뒤 승인합니다. "나레이션을 다듬어 줘"가 한 번의 요청이 됩니다.

- [수동 모드 가이드](https://video.lichuanyang.top/ko/guides/manual-mode)

## 시작하기

에이전트는 필수가 아닙니다. 웹 Studio 는 설치가 필요 없고, 자체 호스팅 버전이 가장 많은 기능을 제공합니다.

- [자체 호스팅 안내](https://video.lichuanyang.top/ko/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ko/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ko/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top