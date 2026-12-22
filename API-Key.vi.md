> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Get a Free Agnes AI API Key — Complete Guide

Every AI capability on this site is powered by the free Agnes API. Register in 3 minutes to get a key; using the website takes one paste, and only self-hosting needs extra configuration.

> 📖 **Official page:** [Get a Free Agnes AI API Key — Complete Guide](https://video.lichuanyang.top/vi/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/api-key

## Step 1 (both routes): sign up and get a free key

1. **Open the sign-up page**

Go to platform.agnes-ai.com and register with your email — completely free, no credit card required.
2. **Open key management**

After logging in, find "API Key" or "Key Management" in the console.
3. **Create and copy your key**

Click create, then copy your API key — a long string of letters and numbers. Keep it somewhere safe; it may not be shown in full again after you close the page.
4. **Keep the key on your clipboard**

Now pick the route that matches you: A if you use this website, B if you deployed the project yourself.

## Three ways to configure (self-hosted only)

Pick any one. Note that these addresses belong to your local service (localhost:8765 by default), not to this website.

### Method 1: paste into the local Web UI

After the service starts, open http://localhost:8765, paste the key into the input at the top of the page and save — it takes effect immediately.


### Method 2: environment variable AGNES_API_KEY

Best for Docker and server deployments — the key never lands in the UI.

```bash
export AGNES_API_KEY="your-api-key"
# Or prefix the start command:
AGNES_API_KEY=your-api-key ./start.sh
```

### Method 3: set it through the local API

Equivalent to filling in the local Web UI — good for scripted configuration.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## How to tell the key works

- Website: after saving, a green "Saved" label appears next to the panel title — just start generating.
- Self-hosted: generate once after starting the service; a 401 response means the key is wrong or the environment variable was not picked up.
- Don't copy extra spaces around the key — a single stray space breaks authentication.

## Where else the key works

- This website: the online studio and Studio page (no install, key stays in your browser)
- Self-hosted / local deployment: the same key works for your local service — see the self-hosting guide
- Direct Agnes API calls: see the API docs

## Done in 3 minutes — start creating now

Once you have the key, the fastest way to try it is the online studio on this site — nothing to install.

[Phiên bản Web](https://video.lichuanyang.top/vi/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top