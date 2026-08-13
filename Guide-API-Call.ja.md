> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **このページは移動しました。公式サイトはこの内容を以下の場所で公開しています：** [AgnesモデルAPI呼び出しガイド](https://video.lichuanyang.top/ja/api-docs)。对应 wiki 页面：[[API-Docs.ja]]。
> 🔗 **New official page:** https://video.lichuanyang.top/ja/api-docs

# AgnesモデルAPI呼び出しガイド

サードパーティツール不要——HTTPで直接Agnes動画モデルを呼び出す、完全なPythonコード例付き

## 前提条件

APIを呼び出す前に必要なもの：

- 有効なAgnes API Key（Agnes Cloud Platformから取得）
- 基本的なHTTPリクエストの知識（Pythonでの例を示しますが、任意の言語で動作します）

## APIエンドポイント

認証方法 — すべてのAPIリクエストはヘッダーにBearer Token認証を含める必要があります：

## リクエストボディ

POSTリクエストを送信し、JSONボディに以下のパラメータを含めます：

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| string | string | はい | 動画説明テキスト（英語または中国語）、推奨20〜200文字 |
| number | string | いいえ | 動画の長さ（秒）、デフォルト5、範囲3〜30 |
| string | string | いいえ | 解像度：720p / 1080p、デフォルト1080p |
| string | string | いいえ | 動画スタイル：cinematic / anime / realistic / abstract |
| boolean | string | いいえ | AIナレーションを生成するかどうか、デフォルトfalse |
| string | string | いいえ | ナレーション言語：zh / en / ja / ko など、narration=trueが必要 |
| boolean | string | いいえ | 字幕を生成するかどうか、デフォルトfalse |

## 完全なPython例

タスクの送信、ステータスのポーリング、動画の取得を行う完全なPython例：

コードを書きたくないですか？ — 上記のすべてのAPI呼び出し——認証、パラメータ構築、ステータスポーリング、エラーリトライ——はAgnes Video Generatorがすでに処理しています。ブラウザを開いてアイデアを入力し、ワンクリックで動画を生成するだけです。Agnes動画モデルを使用する最も簡単な方法です。

## Official Resources

- Official page: https://video.lichuanyang.top/ja/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top