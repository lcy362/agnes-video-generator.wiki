> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Demo.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Demo) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Demo.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Demo.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Demo.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Demo.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Demo.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Demo.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Demo.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Demo.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Demo.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Demo.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Demo.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Demo.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Demo.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Demo.fa)

# 無料オンライン AI 動画・画像ジェネレーター

プロンプトを入力してAI動画・画像を生成

このページは Agnes Video Generator の作業台です。画像・シンプル動画・クリエイティブ動画は同じツールの 3 タブです。初期表示はシンプル動画。「ウェブ版」を開くとクリエイティブ動画になります。動画モデルは期間限定無料の Video 2.5 Flash（agnes-video-2.5-flash）です。無料の Agnes API キーを上部に貼り付けてください。キーはこのブラウザにだけ残ります。

> 📖 **Official page:** [無料オンライン AI 動画・画像ジェネレーター](https://video.lichuanyang.top/ja/demo)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/demo

## オンラインデモ

| 機能 | 詳細 |
| --- | --- |
| 完全無料、カード不要 | サイトは課金しません。無料の Agnes API キーがあれば生成できます。 |
| ブラウザだけで完結 | 画像、単発動画、複数シーンの結合はこのページで行います。結合した動画はブラウザからダウンロードします。 |
| 画像生成 | agnes-image-2.5-flash。正方形、横、縦の 3 サイズ。 |
| シンプル動画 | Video 2.5 Flash。テキスト、参照画像最大 5 枚、開始/終了フレーム。4–12 秒。比率は 21:9、16:9、4:3、1:1、3:4、9:16。 |
| クリエイティブ動画 | 1 つのアイデアを 2–5 シーン（各 5・8・10・12 秒）に分け、ブラウザで 1 本に結合します。「ウェブ版」はこのタブを直接開きます。 |

## ユースケース

- **風景と自然の動き** — プロンプトから、流れる波、漂う雲、森の光など自然の動きを生成します。
- **商品プロモ動画** — eコマースやランディングページ向けに、撮影や編集なしで商品紹介アニメーションをすばやく作成。
- **縦型ソーシャル動画** — TikTok、Reels、Shorts などに対応した 9:16 縦型クリップを生成。
- **AI アートとイラスト** — 一文からコンセプトアート、ポスター素材、国風やサイバーパンク風の画像を生成。
- **コンセプトとブログ用ビジュアル** — 記事やスライド、プレゼン向けのオリジナルビジュアルとコンセプトを数秒で作成。
- **アバターとキャラクター** — テキストから人物のポートレート、ゲームキャラ、バーチャルアバターのラフ案を生成。

## よくある質問

**このオンライン生成は無料ですか？**

サイトは課金せず、クレジットカードも不要です。無料の Agnes API キーが必要で、このブラウザの localStorage にだけ保存されます。

**インストールは必要ですか？**

不要です。3 つのタブはすべてブラウザで動きます。クリエイティブ動画の結合は ffmpeg.wasm を使うため、ffmpeg を別途入れる必要はありません。

**シンプル動画のモデルと待ち時間は？**

モデルは agnes-video-2.5-flash（Video 2.5 Flash）で、1 本 4–12 秒です。30 秒ごとに状態を確認し、最長 15 分待ちます。無料キューが空いていれば数分、混んでいればより長くなります。

**参照画像や開始/終了フレームは使えますか？**

使えます。参照画像は最大 5 枚、参照音声 URL も渡せます。開始/終了フレームは開始フレームが必須、終了は任意です。このモードの比率は上流で正方形に固定されます。

**クリエイティブ動画とシンプル動画の違いは？**

シンプル動画は 1 本のクリップです。クリエイティブ動画はアイデアを 2–5 シーンに分けて生成し、ブラウザで結合します。ナビゲーションの「ウェブ版」はクリエイティブ動画を直接開きます。

**503 や video queue is full とは？**

無料キューが満杯です。タスクは作られておらず、枠も消費しません。ページは自動で再試行します。続く場合は時間をずらしてください。詳しくはキューの FAQ にあります。

**9:16 が横倒しに見えるのはなぜ？**

Video 2.5 Flash の 9:16 は、ときに 90 度回転して届きます。構図自体は縦です。ダウンロード後に回転してください。上流の既知の問題です。

## Official Resources

- Official page: https://video.lichuanyang.top/ja/demo
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top