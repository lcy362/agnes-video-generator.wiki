# Self-Hosting Guide — Run the AI Video Generator Free, 4 Ways

Run Agnes Video Generator on your own computer or server: manual, Docker, npm or AI Agent — pick any one, completely free, no GPU required.

> 📖 **Official page:** [Self-Hosting Guide](https://video.lichuanyang.top/en/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/self-hosting

## Environment Requirements

Make sure your machine meets these requirements before deploying (skip this if you choose Docker — the image bundles everything):

- Python 3.10+ (required for the manual and npm methods)
- ffmpeg (manual method only; Docker and npm bundle it)
- Node.js 18+ (npm method only)
- Git (for cloning the repository)
- No GPU, no large RAM needed — all AI computation happens in the cloud, a regular laptop is enough

## Four Deployment Methods

Pick any one and the service starts; open http://localhost:8765 in your browser.

### Method A: Manual deployment (start.sh)

The most traditional way — great if you want to see every step of what happens.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

The script automatically creates a virtual environment, installs dependencies and opens the browser. Manual start: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py`

### Method B: Docker deployment

No Python or ffmpeg installation needed — one command to start; images are published to both GHCR and Docker Hub for linux/amd64 and linux/arm64.

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<your-api-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker Hub users: replace the image name with `lcy362/free-short-video:latest`. Always mount both data directories, otherwise your videos and settings are lost when the container is recreated. In PowerShell, replace the `\` line continuations with backticks `` ` ``.

### Method C: npm deployment (CLI)

One command starts the entire service — no cloning, no manual environment setup, ffmpeg bundled automatically.

```bash
npx free-short-video
# Or install globally and run: free-short-video (short alias: fsv)
AGNES_API_KEY=<your-api-key> npx free-short-video
```

Options: `--port <n>` to change the port, `--host 0.0.0.0` for LAN access, `--no-open` to skip auto-opening the browser. The first run creates a virtual environment and installs dependencies automatically.

### Method D: AI Agent assisted deployment

The project is designed for AI coding assistants — let an Agent handle the deployment for you.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Then tell your AI agent:
"Read this project's AGENTS.md, install dependencies, configure the API key, and start the service."
```

The project ships an AGENTS.md deployment guide with a four-layer verification checklist that the Agent runs through and reports on.

## How to Verify Deployment

- The browser opens (or you visit) http://localhost:8765 — seeing the Agnes Video Generator UI means success.
- Paste your free API key at the top of the page and start generating.
- Timing reference: **Single-shot clip** (formerly Simple Video) ≈ 1–3 min for one 4–12 s clip; **Multi-shot story** (formerly Creative Video, 5 shots) ≈ 10–20 min. A busy free queue can add waiting time — v8.2.0 offers fast retry and long task mode for that case.

## Usage Tips

- **Resume:** after an interruption, restart the service and click 'Resume' on the unfinished task in the task list.
- **Output directory:** all artifacts live in `.working_dir/{timestamp}_{task_id}/`; `final_video.mp4` is the final video (with narration and subtitles).
- **Port busy:** if port 8765 is taken, run `lsof -ti:8765 | xargs kill` on macOS/Linux; on Windows use `netstat -ano | findstr :8765` to find the PID, then `taskkill`.
- **Rate limit & busy queue:** the app's local token bucket allows about 16 requests/min per key (it scales with the number of keys); this is client-side pacing, not your machine being slow. The upstream free queue may separately reject submissions with `503 video_queue_full` — nothing is consumed, and fast retry / long task mode (v8.2.0) handle the wait.
- **Current version:** the app is at v8.2.0 (2026-11-19); `ghcr.io/lcy362/free-short-video:8.2.0` pins that release, `latest` tracks the newest one.

## Method D: AI Agent Assisted

Open your project in a coding agent and install the standalone [`agnes-video` skill](https://github.com/lcy362/agnes-video-generator-skills) once. It installs the service, generates videos, delivers files, diagnoses failures, and — with your agreement — fixes real defects and opens a PR. See the [AI Agent Operations guide](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md) and [[Agent-Skills]].

## Don't Want to Install?

Open the [official website](https://video.lichuanyang.top) and try it online for free — no installation needed.

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
