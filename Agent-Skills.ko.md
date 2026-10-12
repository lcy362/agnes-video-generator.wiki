> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# AI 에이전트가 이 프로젝트를 운영하도록

"에이전트가 프로젝트를 읽게 하기"부터 "하나의 스킬 세트를 모든 에이전트에"까지 3단계

이 프로젝트에는 AI 코딩 어시스턴트를 위해 작성된 AGENTS.md 가 포함되어 있습니다. 이 문서 하나만 읽으면 에이전트가 설치하고, 영상을 만들고, 실패 원인을 파악할 수 있습니다. "먼저 배우게 하는" 단계를 생략하려면 스킬 세트를 설치하고, 여러 에이전트를 오간다면 3단계가 있습니다.

> 📖 **Official page:** [AI 에이전트가 이 프로젝트를 운영하도록](https://video.lichuanyang.top/ko/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/guides/agent-skills

## 3단계 접속 방식

### 1. 1단계: 에이전트를 이 저장소로 향하게

저장소에는 AGENTS.md 가 있어 환경 요구사항, 4계층 배포 검증 체크리스트, 공통 규약(로그 접두사, 재시도 모델, i18n 규칙)을 담고 있습니다. clone 후 아래 문장을 에이전트에게 전달하세요.

> 이 프로젝트의 AGENTS.md 를 읽고 의존성을 설치하고 API 키를 설정한 뒤 서버를 실행해 줘.

> 배포 검증 검사를 실행해 줘.

한계: AGENTS.md 는 저장소 안에 있으므로 에이전트가 읽을 수 있어야 하며, 코드 변경과 운영을 함께 다룹니다.

### 2. 2단계: 스킬 세트 설치

스킬 세트는 일상 작업을 세 개의 스킬로 묶어, 에이전트가 프로젝트를 처음부터 파악할 필요를 없앱니다. 문서와 작은 스크립트만 포함하며 서비스 코드는 없고, 키도 거치지 않습니다.

**세 가지 스킬**

- 사용: 배포, 모드 선택, 작업 제출과 관찰, 수동 모드 체크포인트에서 산출물 편집
- 문제 해결: 실패의 진짜 원인과 고칠 가치가 있는지 판단
- 기여: 코드를 바꾸고 PR 을 CI 에 통과시키기

**권장: flint 로 설치**

flint 는 로컬 우선 오픈소스 스킬 관리자입니다. 스킬을 한곳에 모아 한 번 등록하면 어떤 에이전트·프로젝트 디렉터리로든 배포됩니다. 로컬 소스만 읽고 대신 clone 하지 않으므로, 등록할 소스는 위에서 clone 한 디렉터리입니다. 무료 오픈소스이니 Star 를 눌러 주시면 감사합니다.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**또는: 직접 복사 (flint 없이)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

같은 스킬은 그냥 디렉터리입니다. 프로젝트의 .agents/skills/ 에 복사하면 됩니다(그 디렉터리를 읽는 에이전트면 모두 가능). 대신 프로젝트마다, 새 에이전트마다 반복해야 합니다.

**설치 후에는 결과를 요청하세요**

- 내 작업이 실패했어 — 원인을 찾고 고칠 가치가 있는지 알려줘.
- 크리에이티브 영상이 무음으로 나왔어. 나레이션과 자막을 설정해서 실행해 줘.
- 완료된 작업을 가져다 스토리보드 프롬프트를 개선하고 영향받는 부분만 다시 생성해 줘.

- [스킬 저장소](https://github.com/lcy362/agnes-video-generator-skills)
- [전체 설명(저장소 문서)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. 3단계: 하나의 스킬 세트, 모든 에이전트

여러 에이전트를 오간다면 스킬 저장소를 flint(로컬 우선 스킬 관리자)에 한 번 등록하세요. symlink 또는 복사로 사용하는 모든 에이전트와 프로젝트 디렉터리에 배포합니다. 전부 로컬에서 동작합니다: 클라우드, 계정, 텔레메트리 없음.

- [Flint](https://github.com/lcy362/flint)

## 에이전트가 가장 도움이 되는 곳: 수동 모드

수동 모드는 체크포인트에서 파이프라인을 멈춥니다. 에이전트는 산출물 매니페스트를 읽고 파일을 직접 편집하고, 다시 실행될 하위 단계를 미리 보여준 뒤 승인합니다. "나레이션을 다듬어 줘"가 한 번의 요청이 됩니다.

- [수동 모드 가이드](https://video.lichuanyang.top/ko/guides/manual-mode)

## 세 가지의 경계

- AGENTS.md — 이 프로젝트의 코드 변경용
- 스킬 세트 — 이 프로젝트 운영용
- 이 페이지 — 사이트가 참조하는 권위 있는 설명

## 시작하기

에이전트는 필수가 아닙니다. 웹 Studio 는 설치가 필요 없고, 자체 호스팅 버전이 가장 많은 기능을 제공합니다.

- [자체 호스팅 안내](https://video.lichuanyang.top/ko/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ko/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ko/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top