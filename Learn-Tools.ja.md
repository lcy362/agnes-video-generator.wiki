> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.fa)

# AI動画生成ツール完全ガイド：オープンソースモデルからオンラインプラットフォームまで

18のツールに混乱？1つのマトリックスで全部解説し、GPUなしでの始め方をお教えします。

**AI動画生成ツール**とは、テキスト・画像・参考画像から自動的に動画クリップを生成するソフトウェアです。工業級オンラインプラットフォーム、無料オープンソースローカルモデル、無料APIオンラインツールの3つの陣営に分かれます。

「AI動画生成ツール」を検索すると、Kling、Seedance、Sora、Runway、Wan2.1、HunyuanVideo、CogVideoX、LTX-Video…名前だらけでどれが自分に合うの？この記事は初心者向けに6次元マトリックスで市場を3分類し、選択ツリーと3ステップを提供します。

> 📝 **著者注：** Agnes Video Generatorの著者が実践に基づいて執筆。言及されたオープンソースモデル（Wan2.1、HunyuanVideo、CogVideoX、LTX-Video、SkyReels-V2）はすべてarXiv論文を公開しています。

> 📖 **Official page:** [AI動画生成ツール完全ガイド：オープンソースモデルからオンラインプラットフォームまで](https://video.lichuanyang.top/ja/learn/tools)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/learn/tools

## 重要ポイント

- AI動画ツールは3陣営：工業級プラットフォーム（有料）、無料オープンソースローカル（GPU必要）、無料APIオンライン（ハードウェア不要）。
- オープンソースは高品質だがGPUが门槛；工業級は強力だが有料。
- Agnes Video Generatorは無料API、GPU不要、ブラウザで生成。
- GPUなしでもAI動画は作れる——無料APIツールで可能。
- 選択は4つで判断：予算、ハードウェア、一貫性要件、クリップ長。

## 1. AI動画生成ツールとは？

テキスト・画像・参考画像から自動的に動画を生成するソフトウェア。**テキストから動画**と**画像から動画**が核心能力。従来の編集ソフトとの違い：前者は何からでも生成、後者は既存素材を編集。

**主な機能：**

- **テキストから動画：** テキストプロンプトだけでモデルが映像を生成。agnes-video-2.5-flashの主要能力。
- **画像から動画：** 画像をアップロードするとモデルが動かします。Agnesは**単一参考画像**に対応。
- **参考画像条件付け：** 参考画像で外観・スタイル・シーンを固定。工業級プラットフォームが最も徹底。

### ≠編集ソフト：生成的 vs 編集的

| 次元 | AI動画ツール | 従来の編集ソフト |
| --- | --- | --- |
| 本質 | 何からでも**生成** | 既存素材を**編集・結合** |
| 入力 | テキスト/画像/参考画像 | 撮影済み動画・画像・音声 |
| 得意 | クリエイティブショット、存在しないシーン | リズム、トランジション、字幕、カラー |
| 関係 | 「素材ショット」を生成 | ショットを「完成品」に結合 |

生成ツールは「素材を作る」、編集ソフトは「完成品を組み立てる」。代替ではなく上下流。

## 2. 6次元分類マトリックス

AI動画ツール市場を6次元で分類。40+ツールから厳選。

| ツール | タイプ | グレード | 価格 | 実行 | オープンソース | カスタマイズ |
| --- | --- | --- | --- | --- | --- | --- |
| HunyuanVideo 1.5 | モデル | 🏭 工業級 | 💻 GPU必要 | スクリプト/Comfy | ✅ | ★★★ |
| Wan2.1 | モデル | 🏭 工業級 | 💻 GPU必要 | スクリプト/Comfy | ✅ | ★★★ |
| Open-Sora 2.0 | モデル | 🏭 工業級 | 💻 GPU(大) | スクリプト | ✅ | ★★★ |
| CogVideoX | モデル | ⚙️ 中級 | 💻 GPU(4090) | スクリプト/Comfy | ✅ | ★★★ |
| LTX-Video | モデル | ⚙️ 中級 | 💻 GPU(16G) | スクリプト/Comfy | ✅ | ★★★ |
| SkyReels-V2 | モデル | ⚙️ 中級 | 💻 GPU必要 | スクリプト | ✅ | ★★★ |
| ViMax | パイプライン | 🏭 工業級 | 💰 API Key | CLI/TUI | ✅(MIT) | ★★★ |
| MoneyPrinterTurbo | パイプライン | ⚙️ 中級 | 💰 LLM API | Web GUI | ✅ | ★★ |
| OpenCut | アプリ | ⚙️ 中級 | 🈚 無料 | ☁️ ブラウザ | ✅ | ★★ |
| Agnes Video Generator（当サイト） | アプリ/API | 🏭 工業級 | 🈚 無料API | ☁️ オンライン | ✅(MIT) | ★★ |

## 三大陣営の全体像

### ① 工業級オンラインプラットフォーム：Kling / Seedance / Sora / Runway / Veo

「すぐに使える、最も強力」な有料陣営。Kling、Seedance、Sora 2、Runway Gen-4、Veo。

- Seedance： キャラクターごとに参考画像を追加。4–15秒、v2.5は30秒。
- Kling： 1–4枚の参考画像、Subject Library 3.0、3分まで継続。
- Sora 2： キャラクタープロファイルでクロスクリップ再利用。20秒、extend対応。
- Runway Gen-4： World Consistency。5/10秒。

**サブスクリプションまたはクレジット制。プロフェッショナルチーム向け。**

### ② 無料オープンソースローカルモデル

無料、制御可能、データはローカル。ただしハードウェアが门槛。Wan2.1、HunyuanVideo 1.5、LTX-Video、SkyReels-V2、CogVideoX。

代償はVRAMと電気代：RTX 4090は約$1,600、クラウドGPUは$0.34/時間〜。「ソフト無料、ハード有料」。

### ③ 無料API駆動オンラインツール：Agnes Video Generator

**Agnes Video Generator**はフロントエンドからAgnesモデルAPIを呼び出す無料AI動画サイト。ローカルインストールもGPUも不要。

Agnes Video Generator

- 1クリップ最長4–12秒（4/5/6/8/10/12秒から選択、継続なし）；
- 画像から動画は参考画像1枚のみ；
- クロスショット一貫性の管理なし；
- 音声トラック生成なし。

Agnesは「単一セグメント、単一参考画像、最長約4–12秒」の無料即時生成エンジン。

| 陣営 | 代表 | 料金 | GPU？ | 対象 |
| --- | --- | --- | --- | --- |
| ① 工業級 | Kling/Seedance/Sora | サブスク/クレジット | ❌ | プロチーム |
| ② オープンソース | Wan2.1/CogVideoX | 無料（GPU必要） | ✅ | ギーク/GPU所有者 |
| ③ 無料API | Agnes Video Generator | 🈚 無料 | ❌ | 初心者/中小企業 |

## 4. 選択デシジョンツリー

4つの質問に答えれば位置が定まります：

- Q1 予算は？
- Q2 GPUはある？
- Q3 クロスショット一貫性が必要？
- Q4 1クリップの長さは？

## 5. 初心者ゼロバリアスタート

環境設定不要、GPU不要、3ステップで完成。

1. **デモを開き、テキストから動画または画像から動画を選択。** [無料デモ](https://video.lichuanyang.top/ja/demo)ページで「テキストから動画」を選ぶか、参考画像をアップロード。
2. **クリアなプロンプトを書き、パラメータを設定。** 被写体、アクション、シーン、カメラを記述。コツ：[AI動画プロンプトのコツ](https://video.lichuanyang.top/ja/guides/prompt-tips)。
3. **生成、プレビュー、ダウンロードして編集。** ダウンロード後、編集ソフトでナレーション・字幕・音楽と結合。

## 6. よくある質問

**AI動画生成ツールとは？**

テキスト・画像・参考画像から動画を自動生成するソフトウェア。編集ソフトとの違い：生成 vs 編集。

**種類は？**

3陣営：①工業級（有料）；②無料オープンソース（GPU必要）；③無料API（ハードウェア不要）。

**オープンソースとプラットフォームの違い？**

オープンソース：コード公開、GPU必要。プラットフォーム：ブラウザ完結、サブスク、より強力な一貫性。

**無料ジェネレーターは？**

2つの無料ルート：オープンソースローカル（GPU必要）；無料API（Agnes Video Generator、GPU不要）。

**GPUなしでも作れる？**

はい。無料APIツール（Agnes Video Generator）で可能。

**Agnes Video Generatorとは？**

AgnesモデルAPIを呼び出す無料AI動画サイト。GPU不要、最長約4–12秒、参考画像1枚。

**初心者はどれ？**

予算なしGPUなし → Agnes；GPUあり → CogVideoX等；商業予算 → Kling/Sora等。

## 7. まとめ

AI動画ツールは3陣営；GPUなしでも可能；Agnesはゼロコストの最高のパートナー。

- 出力タイプを知りたい？第②篇 [AI動画の7つの出力タイプ →](https://video.lichuanyang.top/ja/learn/outputs-pipelines)
- コストを知りたい？第③篇 [AI動画制作コストの真相 →](https://video.lichuanyang.top/ja/learn/cost-control)
- 試してみましょう！ [最初の動画を無料生成 →](https://video.lichuanyang.top/ja/demo)

AI動画の敷居は思っているより低い——必要なのはGPUではなく、すぐに始められる入口。

## Official Resources

- Official page: https://video.lichuanyang.top/ja/learn/tools
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top