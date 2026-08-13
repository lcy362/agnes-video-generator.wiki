> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Kumpletong Tutorial: Kumuha ng Libreng Agnes AI API Key

Lahat ng AI capabilities ng Agnes Video Generator ay pinapagana ng libreng Agnes API. Mag-register sa 3 minuto para makuha ang Key, i-configure sa tatlong paraan, at magsimula ng AI video creation nang walang gastos.

> 📖 **Official page:** [Kumpletong Tutorial: Kumuha ng Libreng Agnes AI API Key](https://video.lichuanyang.top/tl/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/guides/api-key

## Mga Hakbang sa Pagkuha

1. **Buksan ang registration page**

I-visit ang platform.agnes-ai.com at mag-register gamit ang email — ganap na libre, walang credit card na kailangan.
2. **Pumunta sa key management**

Pagkatapos mag-login, hanapin sa console ang "API Key" o "Key Management" na entry.
3. **Gumawa at kopyahin ang Key**

I-click ang create, tapos kopyahin ang iyong API Key — isang mahabang serye ng mga letra at numero, ingatan itong mabuti.
4. **Magsimula nang gamitin nang libre**

I-paste ang Key sa Web UI o i-configure sa environment variables, at makakapag-generate ka na ng videos nang walang limitasyon at libre. (maximum 16 API requests kada minuto)

## Tatlong Paraan ng Pag-configure

Pumili ng kahit alin; para sa mga baguhan, inirerekomenda ang Paraan 1.

### Paraan 1: I-paste sa Web UI (inirerekomenda para sa mga baguhan)

Pagkatapos mag-start ng service, buksan ang http://localhost:8765, i-paste ang Key sa input box sa tuktok ng page at i-save — epektibo agad.


### Paraan 2: Environment Variable AGNES_API_KEY

Angkop para sa Docker at server deployments — hindi nai-save ang Key sa interface.

```bash
export AGNES_API_KEY="your-api-key"
# o isama sa harap ng start command:
AGNES_API_KEY=iyong-key ./start.sh
```

### Paraan 3: I-set sa pamamagitan ng API

Katumbas ng pag-fill sa Web UI, angkop para sa scripted configuration.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Paano i-verify na successful ang configuration

- Pagkatapos mag-save, mag-generate na lang ng video — kung mali ang Key, magbabalik ng 401 error ang generation.
- Kapag nag-paste, ingat na huwag makasama ang extra space — magiging sanhi iyon ng authentication failure.

## Saan pwede gamitin ang Key pagkatapos makuha

- Online Demo sa opisyal na website (walang install, ilagay lang ang Key at gamitin na)
- Local deployment ng Agnes Video Generator (tingnan ang self-hosting tutorial)
- Web-based Studio (i-assemble ang final video sa loob ng browser)
- Direktang tawagan ang Agnes API (tingnan ang API docs at calling guide)

## Tapos na sa 3 minuto, simulan na ang paglikha

Pagkatapos makuha ang Key, ang pinakamabilis na paraan para maranasan ito ay ang online Demo sa opisyal na website — walang kailangang i-install na software.

[Buksan ang Online Demo →](https://video.lichuanyang.top/tl/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/tl/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top