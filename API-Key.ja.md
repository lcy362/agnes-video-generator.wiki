> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Agnes AI APIキーを無料で取得する完全ガイド

Agnes Video Generator のAI機能はすべて無料のAgnes APIで動いています。3分で登録、3つの方法で設定、ゼロコストでAI動画制作を始められます。

> 📖 **Official page:** [Agnes AI APIキーを無料で取得する完全ガイド](https://video.lichuanyang.top/ja/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/guides/api-key

## キー取得の手順

1. **登録ページを開く**

platform.agnes-ai.com にアクセスし、メールアドレスで登録 — 完全無料、クレジットカード不要。
2. **キー管理を開く**

ログイン後、コンソールで「API Key」または「キー管理」を探します。
3. **キーを作成してコピー**

作成をクリックし、APIキーをコピー — 長い英数字の文字列です。安全な場所に保管しましょう。
4. **無料で使い始める**

キーをWeb UIに貼り付けるか環境変数に設定すれば、無料で無制限に動画を生成できます。（API リクエストは毎分最大 16 回）

## 3つの設定方法

どれかひとつでOK — 初心者は方法1がおすすめ。

### 方法1：Web UIに貼り付ける（初心者におすすめ）

サービス起動後、http://localhost:8765 を開き、ページ上部の入力欄にキーを貼り付けて保存 — 即座に有効になります。


### 方法2：環境変数 AGNES_API_KEY

Dockerやサーバーデプロイに最適 — キーがUIに表示されません。

```bash
export AGNES_API_KEY="your-api-key"
# または起動コマンドの前に：
AGNES_API_KEY=your-api-key ./start.sh
```

### 方法3：API経由で設定

Web UIで入力するのと同じ効果 — スクリプトでの設定に便利。

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## 設定成功の確認方法

- 保存してすぐに生成を開始 — キーが間違っていると生成時に401エラーが返ります。
- コピー時に余分なスペースを入れないでください。スペースが入ると認証が失敗します。

## キーを使える場所

- 公式サイトのオンラインデモ（インストール不要 — キーを貼ればすぐ使える）
- ローカルにデプロイした Agnes Video Generator（セルフホスティングガイド参照）
- Web版Studio（ブラウザ内でシーンを組み立て）
- Agnes APIの直接呼び出し（APIドキュメントと呼び出しガイド参照）

## 3分で完了 — 今すぐ始めよう

キーを手に入れたら、一番手軽なのは公式のオンラインデモ — ソフトウェアのインストールは不要です。

[オンラインデモを開く →](https://video.lichuanyang.top/ja/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ja/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top