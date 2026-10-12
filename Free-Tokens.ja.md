> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# 無料トークン：テキストモデル API を無料で使う 2 つの手段

AMD Radeon Cloud と OpenRouter の無料モデルを Agnes Video Generator のテキストプロバイダーに接続し、AI 脚本とプロンプトを無料で回す

v7.0.0 以降、Agnes Video Generator のテキスト生成レイヤーは外部プロバイダーを接続できます。AI 脚本、シーンプロンプト、詩の分割、原稿のセグメント分割、画像プロンプトの書き換えは、内蔵の Agnes モデルではなく、自分で設定した無料モデルで実行できます。今すぐ使う価値のある無料の選択肢が 2 つあります。AMD 公式の無料モデル API「Radeon Cloud」と、ID が `:free` で終わる OpenRouter の無料モデルです。

> 📖 **Official page:** [無料トークン：テキストモデル API を無料で使う 2 つの手段](https://video.lichuanyang.top/ja/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/guides/free-tokens

## 2 つの無料の選択肢

### AMD Radeon Cloud — AMD 公式の無料モデル API

テキストモデルは現在 AMD Radeon Cloud を推奨しています —— AMD 公式の無料モデル API です。他社の無料モデルの接続にも対応しています（有料モデルも使えますが、必要ありません）。

- 取得方法：Token Factory にログインし、Public Free Model APIs を開けばキーを取得できます（電話番号・メール・GitHub ログインのいずれでも可、クレジットカード不要）。
- プロトコルは「OpenAI 互換」を選び、Base URL は下記のとおりです。
- 無料の共有エンドポイントでは複数の主要モデル（DeepSeek-V4-Flash、Qwen3.8-Flash-Next、MiniCPM5-1B など）が提供され、1 つのキーで全モデルを利用できます。実際の一覧はページでご確認ください。
- 注意：共有エンドポイントはキーと IP 単位でレート制限があり、1 日の上限もあります。デバッグや軽いテキスト処理向けで、本番の高並列 API には向きません。

**Base URL（OpenAI 互換プロトコル）**: `https://developer.amd.com.cn/radeon/api/v1`

- [Token Factory でキーを取得](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — 無料モデルの集約ゲートウェイ

OpenRouter は多数のベンダーのモデルを 1 つの OpenAI 互換エンドポイントに集約しており、その多くに無料版があります。モデル ID が `:free` で終わっていれば無料で呼び出せ、1 つのキーで全モデルを利用できます。多数のモデルを一度に試したい、文体を見比べたいときに便利です。

- 取得方法：OpenRouter に登録し（Google / GitHub ログイン可）、Keys ページで API キーを作成します。クレジットカードは不要です。
- 無料モデルの例：`z-ai/glm-5.2:free`、`qwen/qwen3.8-27b:free`、`google/gemma-4-31b-it:free`、`nvidia/nemotron-3-super-120b-a12b:free` など。一覧は随時変わるため、公式の無料モデル一覧で確認してください。
- レート制限：無料版には 1 分および 1 日のリクエスト上限があり、アカウントの累計購入額に応じて段階が決まります。アカウントやキーを増やしても回避できません。上流プロバイダーの制限で 429 が返ることもあり、その場合は再試行で問題ありません。
- 使い方：プロトコルは同じく OpenAI 互換、Base URL は下記、モデル ID（`:free` 付き）をプロバイダーのモデル一覧に入れるだけです。

**Base URL（OpenAI 互換プロトコル）**: `https://openrouter.ai/api/v1`

- [OpenRouter でキーを作成](https://openrouter.ai/keys)

## セルフホスト版への接続手順

1. 1. AMD または OpenRouter で無料キーを取得します。
2. 2. セルフホスト版の v7.0.0 以降をデプロイします（Web Studio は現在も内蔵の Agnes テキストモデルを使っており、外部プロバイダーは未開放です）。
3. 3. ローカル Web UI（既定では http://localhost:8765）を開き、設定の「プロバイダー管理」で「プロバイダーを追加」を押します。
4. 4. 「OpenAI 互換」プロトコルを選び、対応する Base URL とキーを貼り付け、「取得」でモデルを取り込むか ID を手入力します。保存後、テキストモデルをそのプロバイダーのモデルに切り替えます。

## 注意点

- この機能は現在セルフホスト版（v7.0.0 以降）でのみ利用できます。Web Studio は引き続き内蔵の Agnes テキストモデルを使用し、対応は今後のリリースで予定されています。
- 無料枠には限りがあり、いつでも変更され得ます。まず小さなタスクで試し、常用するかはそれから判断してください。
- キーはご自身のセルフホスト環境（またはブラウザ）にのみ保存され、当サイトには送信されません。ただし公開の場で共有しないでください。
- 画像・動画モデルは適した無料の代替が見つかっていないため設定できません。良いモデルをご存じなら GitHub の Issue / Discussion で教えてください。

## 制作を始める

無料のテキストモデルを設定すれば、AI 脚本・シーンプロンプト・画像プロンプトはすべて自分のプロバイダー経由になり、動画生成はこれまでどおり無料です。

- [Web Studio を開く](https://video.lichuanyang.top/ja/studio)
- [セルフホストガイド](https://video.lichuanyang.top/ja/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/ja/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top