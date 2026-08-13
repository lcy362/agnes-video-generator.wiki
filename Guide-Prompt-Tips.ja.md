> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# 5つのモードのプロンプトの書き方

テキスト動画・クリエイティブ長尺・原稿長尺・詩動画・デジタルアンカー——モード別の書き方

プロンプトワードを书く前に、どのモードを使用するかを考えてください。ビンセントビデオ（単一セグメントの说明、参照図を添えて主体をロックすることもできます）、クリエイティブロングビデオ（ストーリーライン+シーンリスト）、原稿ロングビデオ（原稿全体が自动的にセグメントに分割されます）、诗ビデオ（原诗を文ごとに分割して画面を生成します）、またはデジタル人口放送（イメージ図+口头放送原稿を参照して、吹き替えと字幕が自动的に生成されます。详细は「ナレーションと字幕」を参照してください）。5つのパターンの書き方にはそれぞれ重点があるので、以下では1つずつ分解して説明します。すべてのモードには、約 16 リクエスト/分、最大 720p、シングル レンズで最大 20 秒という同じ制限があります。

> 📖 **Official page:** [5つのモードのプロンプトの書き方](https://video.lichuanyang.top/ja/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/guides/prompt-tips

## 5つのモード、5つの書き方

モードごとに重点が変わり、共通のコツが重なります。

| Mode | What to write | Try an example |
| --- | --- | --- |
| テキスト動画（単一段落） | 1段落で映像を直接説明します。シーン・主体・動作・光をまとめて書き、そのまま字幕にできる言葉を選びます。主体を固定したい場合は参考画像を添付します（画像動画）。 | 例：シンプルなテキスト動画 |
| クリエイティブ長尺（多カット） | 一言のあらすじ＋各シーンのリスト（時間・場所・人物・動作・雰囲気）を渡します。モデルがシーンごとに作って繋ぎ、長尺に仕上げます。 | 例：クリエイティブ長尺 |
| 原稿長尺動画 | 記事や原稿をそのまま貼り付けます。AIが読み上げ時間で自動分割し、パートごとに映像を生成、最後にナレーションと字幕を統一して接続します。解説・講座コンテンツ向き。 | 例：原稿長尺動画 |
| 詩動画 | 詩を入力すると、句ごとに分割。原句が読み上げと字幕になり、各句の意味に合わせて映像を生成し、情緒ある短編に仕上げます。漢詩・詩の世界観アニメーションに最適。 | 例：詩動画 |
| デジタルアンカー（口演） | 参考肖像＋口演原稿。顔は画像が、語調は原稿が決めます。ナレーション・字幕は自動生成。口演・知識解説・商品紹介向き。 | 例：デジタルアンカー |

## 共通の書き方ポイント

**具体的に書く**

抽象語を絵にできる言葉へ。「美しい女性」ではなく「赤いドレスの女性が雨の駅でつま先立ちでくるっと回る」。描けない言葉は描かれません。

**1文1カット**

句点・セミコロンでカットを区切り、1文に1動作を原則に。3つの出来事を1文に詰めない。

**光とカメラを明記**

光源・コントラスト・被写界深度・アングルを書きます（例：暖かい逆光、浅い被写界深度、手ぶれ風）。光とカメラが揃うと一気に質が上がります。

**冒頭一句でスタイル決定**

冒頭に「サイバーパンクのネオン」「水墨画風」のようなスタイルを一句。スタイルが決まれば、後続のカットも崩れません。

## よくある失敗

- **1プロンプトにカット大量** — 「爆発＋追跡＋恋愛」を1文にすると、モデルが1点をランダムに拾って画面が壊れます。まず1カットから。
- **形容詞だけ** — 「綺麗」「すごい」は感想であって命令ではありません。光・構図・動作・構成に置き換えます。
- **一貫性を忘れる** — シーンごとに顔が変わるのは、主体を固定していないからです。参考画像を渡すか、特徴を繰り返し指定します。

## Demoで試す

上記の要点で1文書き、Demoに貼ってすぐ生成。

- [デモを開く →](https://video.lichuanyang.top/ja/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ja/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top