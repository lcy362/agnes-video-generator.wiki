> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# 셀프 호스팅 가이드 — AI 영상 생성기를 무료로 실행하는 4가지 방법

Agnes Video Generator를 자신의 컴퓨터나 서버에서 실행하세요: 수동, Docker, npm, AI 에이전트 — 하나만 선택하면 완전 무료, GPU 불필요.

> 📖 **Official page:** [셀프 호스팅 가이드 — AI 영상 생성기를 무료로 실행하는 4가지 방법](https://video.lichuanyang.top/ko/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/guides/self-hosting

## 시스템 요구사항

배포 전에 다음 요구사항을 확인하세요 (Docker를 선택하면 건너뛸 수 있음 — 이미지에 모든 의존성이 포함되어 있습니다):

- Python 3.10+ (수동 및 npm 방식에 필요)
- ffmpeg (수동 방식만 필요; Docker와 npm에는 내장)
- Node.js 18+ (npm 방식만 필요)
- Git (리포지토리 클론용)
- GPU 불필요, 큰 메모리 불필요 — 모든 AI 연산은 클라우드에서 이루어지며 일반 노트북으로 충분

## 4가지 배포 방법

하나만 선택하면 서비스가 시작됩니다. 브라우저에서 http://localhost:8765 를 여세요.

### 방법 A: 수동 배포 (start.sh)

가장 전통적인 방식 — 어떤 일이 일어나는지 한 단계씩 보고 싶은 분에게 적합합니다.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

스크립트가 가상 환경 생성, 의존성 설치, 브라우저 실행을 자동으로 처리합니다. 수동 실행: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### 방법 B: Docker 배포

Python과 ffmpeg 설치 불필요 — 한 줄 명령으로 시작. 이미지는 GHCR과 Docker Hub(linux/amd64, linux/arm64)에 게시됩니다.

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<당신의-키> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker Hub 사용자는 이미지 이름을 lcy362/free-short-video:latest 로 바꾸세요. 두 데이터 디렉터리를 반드시 마운트하세요 — 하지 않으면 컨테이너 재생성 시 영상과 설정이 사라집니다. PowerShell에서는 \ 줄바꿈을 백틱 ` 으로 바꿉니다.

### 방법 C: npm 배포 (CLI)

한 줄 명령으로 서비스 전체 시작 — 클론 불필요, 수동 환경 구성 불필요, ffmpeg 자동 포함.

```bash
npx free-short-video
# 또는 전역 설치 후 실행: free-short-video (짧은 별칭: fsv)
AGNES_API_KEY=<당신의-키> npx free-short-video
```

옵션: --port <n> 포트 변경, --host 0.0.0.0 LAN 접근 허용, --no-open 브라우저 자동 실행 안 함. 첫 실행 시 가상 환경과 의존성이 자동으로 설치됩니다.

### 방법 D: AI 에이전트 지원 배포

AI 코딩 어시스턴트를 위해 설계된 프로젝트 — 배포를 에이전트에게 맡기세요.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# 그런 다음 AI 에이전트에게 말하세요:
"이 프로젝트의 AGENTS.md를 읽고, 의존성을 설치하고, API 키를 설정하고, 서비스를 시작해줘."
```

프로젝트에는 AGENTS.md 배포 가이드와 4단계 검증 체크리스트가 포함되어 있으며, 에이전트가 실행하고 결과를 보고합니다.

## 배포 성공 확인 방법

- 브라우저가 자동으로 열리거나(또는 http://localhost:8765 방문) Agnes Video Generator 화면이 보이면 성공
- 페이지 상단에 무료 API 키를 붙여넣고 생성 시작
- 소요 시간 참고: 단순 영상 약 1~3분, 크리에이티브 장편(5개 장면) 약 10~20분

## 사용 팁

- 재개: 서비스가 중단되면 재시작한 뒤 작업 목록에서 미완료 작업의 '재개'를 클릭
- 출력 폴더: 모든 산출물은 .working_dir/{타임스탬프}_{task_id}/ 에 저장. final_video.mp4 가 최종 영상(내레이션·자막 포함)
- 포트 점유: 8765 포트가 사용 중이면 macOS/Linux는 lsof -ti:8765 | xargs kill, Windows는 netstat -ano | findstr :8765 로 PID 확인 후 taskkill
- API 호출은 분당 16회 제한 — 무료 서비스를 유지하기 위한 제한이며, 컴퓨터가 느린 것이 아닙니다

## 설치하고 싶지 않으신가요?

공식 웹사이트를 열면 설치 없이 온라인에서 무료로 체험할 수 있습니다.

[온라인으로 체험하기 →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/ko/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top