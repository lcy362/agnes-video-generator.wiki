> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Gabay sa Manwal na Mode

Huminto sa mga checkpoint ng generation upang suriin o pinuhin ang mga artifact — auto para sa vibe, manwal para sa tumpak na output.

Ang Agnes Video Generator ay mayroon na ngayong Manwal na Mode: ang Auto Mode ay nagpapatakbo ng buong pipeline sa isang daan, ideal para sa «magbigay ng ideya at gumawa ayon sa vibe». Ang Manwal na Mode ay humihinto sa mga napiling checkpoint, pinapayagan kang kumpirmahin, baguhin o muling buuin ang mga intermediate artifact — ideal para sa mga gawaing may malinaw na layunin, at maaari mong ipasa ang mga artifact sa mas malakas na external na AI o iba pang tool upang mapabuti ang resulta.

> 📖 **Official page:** [Gabay sa Manwal na Mode](https://video.lichuanyang.top/tl/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/guides/manual-mode

## Auto Mode vs Manwal na Mode

Parehong ginagamit ng dalawang mode ang iisang pipeline — ang kaibahan lang ay kung hihinto ka para suriin sa daan:

### Auto Mode — vibe video generating

Maglagay ng ideya at ang buong pipeline ay tumatakbo sa isang daan: storyboard → references → clips → voice-over → subtitle → final, nang walang pakikialam.

- Pinakamainam para sa vibe generation mula sa ideya (vibe video generating)
- Walang manual na trabaho, output sa isang click
- May kaunting randomness — mahusay para sa paggalugad ng ideya

### Manwal na Mode — precise output

Huminto sa mga checkpoint upang kumpirmahin o pinuhin ang bawat artifact. Ayusin ang storyboard, pakintabin ang voice-over, itama ang subtitle, pinuhin ang mga clip — o ipasa ang mga artifact sa mas malakas na external na AI at ibalik ang resulta.

- Pinakamainam para sa malinaw na inaasahang output
- Bawat yugto ay maaaring i-preview, baguhin o muling buuin
- Gumagana sa mas malakas na external na AI / ffmpeg / PIL

## Saan humihinto ang Manwal na Mode

Nag-iiba ang mga pause point ayon sa uri ng gawain: sinusuportahan ng mga malikhaing mahabang video (creative) ang mas pinong checkpoint — bawat yugtong gumagawa ng artifact ay maaaring mag-pause; ang manuskrito, tula, tagapagbalita at iba pang uri ay gumagamit ng karaniwang punto. Lagyan ng tsek ang nais na punto kapag gumagawa ng gawain:

### Pinong checkpoint (Malikhaing video)

- **Pagsusuri ng imahe image_analysis** — Suriin ang mga reference at end-frame na imahe
- **Kuwento story** — Bumuo ng balangkas
- **Script script** — Bumuo ng storyboard script at voice-over text
- **Reference ng karakter character_ref** — Bumuo ng reference na imahe ng karakter
- **Prompt ng end-frame end_frame_prompts** — Bumuo ng end-frame prompts para sa bawat eksena
- **End-frame na imahe end_frame_gen** — Paunang bumuo ng end-frame na imahe
- **Video clip videos** — I-preview at pinuhin ang clip ng bawat eksena
- **Voice-over audio** — Pakinggan ang voice-over; pakintabin ang text bago muling i-synthesize kung kinakailangan
- **Subtitle subtitle** — Suriin ang timing at line breaks
- **Final final** — Kumpirmahin ang huling pinagsamang video

### Karaniwang checkpoint (Manuskrito / Tula / Tagapagbalita)

- **Storyboard scenes** — Suriin o i-optimize ang script, visual descriptions at voice-over text
- **References references** — Suriin ang reference na imahe ng karakter (tagapagbalita)
- **Video clip videos** — I-preview at pinuhin ang clip ng bawat eksena
- **Voice-over audio** — Pakinggan ang voice-over; pakintabin ang text bago muling i-synthesize kung kinakailangan
- **Subtitle subtitle** — Suriin ang timing at line breaks
- **Final final** — Kumpirmahin ang huling pinagsamang video

## Apat na paraan upang hawakan ang isang artifact

Kapag huminto, pumili ng isang paraan upang hawakan ang kasalukuyang artifact:

- **🤖 Baguhin ng AI para sa akin** — I-type ang kahilingan (hal. «gawing mas cinematic ang eksena 2»), babaguhin ng modelo, suriin ang diff at i-apply.
- **✏️ Ako mismo ang mag-eedit** — Kopyahin ang path ng artifact, i-edit nang lokal (JSON / subtitle / images / video), pagkatapos i-click ang «binago, magpatuloy».
- **🤝 External Agent** — Kopyahin ang collaboration prompt sa mas malakas na lokal na agent (hal. TraeCode / CodeBuddy CLI), ibalik ang resulta at magpatuloy.
- **💻 Online editor** — I-edit ang mga text artifact (script / voice-over / subtitle) nang direkta sa editor, ihambing sa orihinal anumang oras, i-save at magpatuloy.

## Tanging ang mga naapektuhang hakbang ang muling tatakbo

Pagkatapos ng pagbabago, tumpak na muling tatakbo ang system ayon sa artifact-level dependency graph: baguhin ang voice-over → audio/subtitle/final lang; baguhin ang visual descriptions → references/video/final lang. Ang mga hindi apektadong artifact ay mananatili.

## Magpalit kahit kailan

Ang auto task ay maaaring maging manual sa isang click (huminto sa susunod na ligtas na punto); ang naka-pause na manual task ay maaaring bumalik sa auto (i-clear ang pause points at agad tapusin).

## Paano pipili: auto o manual?

Walang iisang tamang sagot — piliin ang akma:

- Mabilis na output at paggalugad ng ideya → Auto Mode, vibe generation
- Malinaw na inaasahan sa visual / style / voice → Manwal na Mode, fine-tune ang bawat artifact
- Resulta lampas sa default ng modelo → Manwal na Mode + mas malakas na external na AI o tool

## Default na pause point

Awtomatikong pinupuno ang default na pause point ayon sa uri ng gawain kapag gumagawa (maaaring dagdagan/alisin; ang hindi naka-check ay kusang dadaan):

- Malikhaing video: kuwento, script, reference ng karakter, clip, subtitle
- Manuskrito / Tula: storyboard, clip, subtitle
- Tagapagbalita: storyboard, clip

## Saan hindi sinusuportahan ang manwal na mode

Ang simpleng (isang shot) text-to-video at simpleng uri ng imahe ay hindi sumusuporta sa manwal na mode (nakalista lang ang mga artifact pagkatapos makumpleto).

## Gamitin muli ang iyong mga Skills

Habang mas marami kang nagtatrabaho sa Manual Mode, mas nauulit ang iyong mga prompt, script at daloy ng trabaho. I-package ang mga ito bilang magagamit muli na Skills upang mailipat ang iyong proseso at mga gawi sa anumang ahente o tool ng AI.

Ang Flint — isang lokal-na-unang, open-source na tagapamahala ng Skills AI ng kaparehong may-akda — ay nag-sentra, nagba-tag, nag-deduplika at nagtatalaga ng iyong mga Skills sa anumang direktoryo ng ahente o proyekto sa pamamagitan ng symlink/kopya. Ang iyong mga file, iyong mga asset — hindi kailanman nakakandado.

- [Tuklasin ang Flint sa GitHub](https://github.com/lcy362/flint)

## Simulan ang paglikha

Ang online Demo ay gumagamit ng Auto Mode; ang Manwal na Mode ay desktop feature — i-download at piliin ang «Manwal» kapag gumagawa ng task para maranasan ang checkpoint pauses.

- [Buksan ang online demo](https://video.lichuanyang.top/tl/demo)
- [I-download ang desktop version](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/tl/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top