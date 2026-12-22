> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.fa)

# AI動画で何ができる？7つの出力タイプと完全パイプライン

AI動画は「画像を動かす」だけではない——短劇からデジタルヒューマンまで、7つの出力タイプ、それぞれ異なるツールとパイプライン。

**AI動画の出力タイプ**は7カテゴリに分類：短劇、テンプレート動画、企業プロモ、詩/芸術アニメ、EC動画、デジタルヒューマン、教育アニメ。

> 📝 **著者注：** ツールマッチングとパイプラインはAgnes Video Generator著者の実践から。

> 📖 **Official page:** [AI動画で何ができる？7つの出力タイプと完全パイプライン](https://video.lichuanyang.top/ja/learn/outputs-pipelines)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/learn/outputs-pipelines

## 1. 7つの出力タイプ概览

| 出力タイプ | 推奨ツール | パイプライン | ポイント |
| --- | --- | --- | --- |
| 短劇/マイクロドラマ | 工業級（Kling/Seedance/Sora）、オープンソース+ComfyUI | テキスト→分割生成→編集→ナレーション→完成 | クロスショット一貫性必要 |
| テンプレート短视频 | Seedance/Klingテンプレ、ReCamMaster | テンプレ選択→アップロード→自動生成→共有 | テンプレートエンジンが核心 |
| 企業プロモ/広告 | 工業級（Kling/Sora）、Agnesで単一ショット | 絵コンテ→生成→ナレーション→編集 | 品質優先 |
| 詩/芸術アニメ | Agnesの自然スローモーションが得意 | 詩の選択→文ごとに生成→AE/字幕→完成 | 独立ショット、一貫性不要 |
| EC動画 | 工業級+Agnes；Wan2.1 | 商品写真→画像から動画→字幕→BGM | 5–15秒 |
| デジタルヒューマン | HeyGen/Synthesia/D-ID | スクリプト→アバター→生成→B-roll | Agnes Video Generator はデジタル人キャスター（単一アバター）内蔵；複数アバターは外部プラットフォームが必要 |
| 教育アニメ | Seedance/Kling+オープンソース | 教案→ポイントごとに生成→ナレーション→字幕 | 混合ショット |

## 2. 共通パイプライン：11ステージ

すべてのAI動画は11ステージの共通パイプラインを経由。

① 要件定義 → → ② 絵コンテ → → ③ スタイル → → ④ 素材準備 → → ⑤ 生成 → → ⑥ 画質向上 → → ⑦ ナレーション → → ⑧ BGM → → ⑨ 編集 → → ⑩ 字幕 → → ⑪ 出力

## 3. タイプ別マッチング

- **短劇** — クロスショット一貫性が必要。工業級プラットフォーム+オープンソース。Agnesは単一ショット向け。
- **テンプレート短视频** — テンプレートエンジンに依存。Agnesは不向き。
- **企業プロモ/広告** — 品質優先。工業級+Agnesで単一ショット。
- **詩/芸術アニメ** — 各ショット独立——Agnesの得意分野。自然なスローモーションと芸術映像。
- **EC動画** — 5–15秒。Agnesの画像から動画で商品写真を動かす。
- **デジタルヒューマン** — Agnes Video Generator には「デジタル人キャスター」モードが内蔵：アバター参考画像1枚で喋る動画を生成（画像→ループ型 i2v→TTS 音声→字幕）。複数アバターや細かなリップシンク・モーションが必要なら HeyGen/Synthesia/D-ID などを利用。
- **教育アニメ** — ロングとショートショットの混合。知識ポイントごとに生成。

## 4. Agnesの最適出力タイプ

総合：Agnes Video Generator は**プロモショット、詩/芸術アニメ、EC素材、短劇単一ショット、デジタル人キャスター**が最も得意——単一独立・単一アバター・最長約4–12秒。強いアニメ風や複数キャラ一貫性は外部ツールとの組み合わせが必要。

## 5. よくある質問

**AI動画で何ができる？**

7カテゴリ：短劇、テンプレ、プロモ、詩、EC、デジタルヒューマン、教育。

**出力タイプは？**

短劇、テンプレ、プロモ、詩、EC、デジタルヒューマン、教育。

**制作ステップは？**

11ステージ：要件→絵コンテ→スタイル→素材→生成→画質→ナレーション→BGM→編集→字幕→出力。

**編集ソフトなしでも？**

短い動画は生成ツールだけで完成可能。

**初心者に適している？**

はい。Agnes Video Generatorなら3ステップで最初の動画。

**Agnesで作れるタイプは？**

プロモ、詩、EC、短劇ショット——4–12秒以内、一貫性不要。

## 次のステップは？

- 第1篇を読んでいない？ [AI動画ツール完全ガイド →](https://video.lichuanyang.top/ja/learn/tools)
- コストは？第③篇 [AI動画コストの真相 →](https://video.lichuanyang.top/ja/learn/cost-control)
- 試してみましょう！ [最初の動画を無料生成 →](https://video.lichuanyang.top/ja/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ja/learn/outputs-pipelines
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top