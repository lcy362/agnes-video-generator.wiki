# Get a Free Agnes AI API Key — Complete Guide

Every AI capability of Agnes Video Generator is powered by the free Agnes API. Register in 3 minutes, configure in three ways, start creating AI videos at zero cost.

> 📖 **Official page:** [Get a Free Agnes AI API Key](https://video.lichuanyang.top/en/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/api-key

## How to Get the Key

**1. Open the sign-up page**

Go to [platform.agnes-ai.com](https://platform.agnes-ai.com) and register with your email — completely free, no credit card required.

**2. Open key management**

After logging in, find "API Key" or "Key Management" in the console.

**3. Create and copy your key**

Click create, then copy your API key — a long string of letters and numbers. Store it somewhere safe.

**4. Start using it for free**

Paste the key into the Web UI or set it as an environment variable, and start generating videos for free, with no per-user quota. The app paces requests with a local token bucket (about 16 requests/min per key, scaling with the number of keys); the free upstream queue can also be busy, which v8.2.0 handles with fast retry and long task mode.

## Three Ways to Configure

Pick any one — beginners should start with method 1.

### Method 1: Paste in the Web UI (recommended for beginners)

After the service starts, open http://localhost:8765, paste the key into the input box at the top of the page and save — it takes effect immediately.

### Method 2: Environment variable AGNES_API_KEY

Best for Docker and server deployments — the key never lands in the UI.

```bash
export AGNES_API_KEY="your-api-key"
# Or prefix the start command:
AGNES_API_KEY=your-api-key ./start.sh
```

### Method 3: Set via API

Equivalent to filling in the Web UI — good for scripted configuration. The endpoint accepts **form data**, not a JSON body:

```bash
curl -X POST http://localhost:8765/api/config \
  -F 'api_key=your-api-key'
```

## How to Verify the Key Works

- Save it and start generating — if the key is wrong, generation returns a 401 error.
- Don't copy extra spaces around the key; a stray space breaks authentication.

## Where You Can Use the Key

- Official website [online demo](https://video.lichuanyang.top/en/demo) (no installation — paste the key and go)
- Locally deployed Agnes Video Generator (see the [Self-Hosting Guide](https://video.lichuanyang.top/en/guides/self-hosting))
- [Web-based Studio](https://video.lichuanyang.top/en/studio) (assemble scenes in your browser)
- Direct Agnes API calls (see the [API docs](https://video.lichuanyang.top/en/api-docs))

## Done in 3 minutes — start creating now

The fastest way to try it once you have the key is the [official online demo](https://video.lichuanyang.top/en/demo) — no software to install.

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
