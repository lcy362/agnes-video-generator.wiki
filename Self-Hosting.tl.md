> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Self-Hosting Deployment Tutorial — 4 Paraan para Patakbuhin ang AI Video Generator nang Libre

Patakbuhin ang Agnes Video Generator sa iyong sariling computer o server: manual, Docker, npm, o AI Agent — pumili ng kahit alin, libre lahat, walang GPU requirement.

> 📖 **Official page:** [Self-Hosting Deployment Tutorial — 4 Paraan para Patakbuhin ang AI Video Generator nang Libre](https://video.lichuanyang.top/tl/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/guides/self-hosting

## Mga Requirement sa Kapaligiran

Bago mag-deploy, siguraduhin na natutugunan ng iyong machine ang mga sumusunod (pwede mong laktawan ito kung pipiliin mo ang Docker — naka-bundle na ang lahat ng dependencies sa image):

- Python 3.10+ (kailangan para sa manual at npm methods)
- ffmpeg (kailangan lang sa manual method; naka-bundle na sa Docker at npm)
- Node.js 18+ (kailangan lang sa npm method)
- Git (para i-clone ang repository)
- Walang GPU, walang malaking memory — lahat ng AI computations ay ginagawa sa cloud, sapat na ang ordinaryong laptop

## Apat na Paraan ng Deployment

Pumili ng kahit alin para simulan ang service, buksan ang http://localhost:8765 sa browser para gamitin.

### Paraan A: Manual Deployment (start.sh)

Ang pinaka-tradisyonal na paraan, para sa mga gustong malaman kung ano ang nangyayari sa bawat hakbang.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Awtomatikong gagawa ang script ng virtual environment, mag-i-install ng dependencies, at magbubukas ng browser. Pwede ring i-manual: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Paraan B: Docker Deployment

Hindi kailangang mag-install ng Python at ffmpeg — isang command lang at start na. Naka-push ang image sa GHCR at Docker Hub, sumusuporta sa linux/amd64 at linux/arm64.

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<iyong-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Para sa Docker Hub users, palitan ang image name ng lcy362/free-short-video:latest. Siguraduhing i-mount ang dalawang data directories, kung hindi mawawala ang videos at settings kapag nag-rebuild ng container. Sa PowerShell, palitan ang \ line break ng backtick `.

### Paraan C: npm Deployment (CLI)

Isang command lang at tatakbo na ang buong service — hindi na kailangang i-clone ang code o gumawa ng environment, naka-bundle na ang ffmpeg.

```bash
npx free-short-video
# o pagkatapos ng global install: free-short-video (short alias: fsv)
AGNES_API_KEY=<iyong-key> npx free-short-video
```

Mga available na parameter: --port <n> para tukuyin ang port, --host 0.0.0.0 para payagan ang LAN access, --no-open para hindi awtomatikong magbukas ng browser. Sa unang run, awtomatikong gagawa ng virtual environment at mag-i-install ng dependencies.

### Paraan D: AI Agent-Assisted Deployment

Dinisenyo ang project para sa AI coding assistants — ipagagawa mo na lang ang deployment sa Agent.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# tapos sabihin sa iyong AI Agent:
"Basahin ang AGENTS.md ng project na ito, i-install ang dependencies, i-configure ang API Key, tapos simulan ang service."
```

May kasamang AGENTS.md deployment guide at four-layer verification checklist ang project — isa-isang susuriin ng Agent ang bawat item at mag-uulat ng resulta.

## Mga Senyales na Matagumpay ang Deployment

- Awtomatikong bubukas ang browser (o manu-manong i-access) ang http://localhost:8765, at makikita ang Agnes Video Generator interface — ibig sabihin, success
- I-paste ang iyong libreng API Key sa tuktok ng page para makapagsimula nang mag-generate
- Tinatayang oras ng generation: mga 1-3 minuto para sa simpleng video, mga 10-20 minuto para sa creative long video (5 scenes)

## Mga Mahalagang Tandaan

- Resume support: kung na-interrupt ang service, i-restart lang ito, hanapin ang hindi natapos na task sa task list at i-click ang "Resume" para magpatuloy mula sa huling progress
- Output directory: lahat ng task outputs ay nasa .working_dir/{timestamp}_{task_id}/, ang final_video.mp4 ang panghuling video (may kasamang narration at subtitles)
- Port conflict: kung occupied ang port 8765, sa macOS/Linux i-execute ang lsof -ti:8765 | xargs kill; sa Windows gamitin ang netstat -ano | findstr :8765 para hanapin ang PID tapos taskkill
- May 16 requests-per-minute na API rate limit — ito ay rate limiting para manatiling libre, hindi dahil mabagal ang computer mo

## Ayaw mag-install?

Buksan ang opisyal na website at mag-try online nang libre — walang kailangang i-install.

[Mag-try Online →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/tl/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top