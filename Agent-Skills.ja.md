> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# AI エージェントに本プロジェクトを操作させる

「エージェントにプロジェクトを読ませる」から「1 つのスキルを全エージェントへ」まで 3 段階

本プロジェクトには AI コーディングアシスタント向けの AGENTS.md が同梱されています。この 1 冊を読めば、エージェントは導入・動画生成・失敗の原因究明までこなせます。エージェントに「まず覚えてもらう」手間を省きたいならスキルセットを導入し、複数のエージェントを使い分けるなら第 3 段階があります。

> 📖 **Official page:** [AI エージェントに本プロジェクトを操作させる](https://video.lichuanyang.top/ja/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/guides/agent-skills

## 3 段階の導入方法

### 1. 第 1 段階：エージェントを本リポジトリに向ける

リポジトリには AGENTS.md があり、環境要件・4 層のデプロイ検証チェックリスト・共通規約（ログ接頭辞、リトライモデル、i18n 規約）をまとめています。clone して、下の一文をエージェントに渡してください。

> このプロジェクトの AGENTS.md を読んで、依存関係をインストールし、API キーを設定してサーバーを起動して。

> デプロイ検証チェックを実行して。

制限：AGENTS.md はリポジトリ内にあるため、エージェントが読める必要があります。またコード変更と操作の両方を扱っています。

### 2. 第 2 段階：スキルセットを導入する

スキルセットは日常操作を 3 つのスキルにまとめ、エージェントがプロジェクトを一から把握する必要をなくします。中身はドキュメントと小さなスクリプトのみで、サービスコードは含まず、鍵も通りません。

**3 つのスキル**

- 使用：デプロイ、モード選択、タスク投入と進捗確認、手動モードのチェックポイントでの成果物編集
- トラブルシューティング：失敗の本当の原因と、修正すべきかの判断
- コントリビュート：コードを変更し、PR を CI に通す

**推奨：flint でインストール**

flint はローカル優先のオープンソース・スキルマネージャーです。スキルを一か所に集め、一度登録すれば任意のエージェント／プロジェクトのディレクトリへ配布できます。ローカルのソースのみを読み、自動で clone はしません（登録するのは上で clone したディレクトリです）。無料・オープンソースなので Star をいただけると嬉しいです。

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**または：手動でコピー（flint なし）**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

同じスキルはただのディレクトリです。プロジェクトの .agents/skills/ へコピーすれば使えます（そのディレクトリを読むエージェントならどれでも）。代償は、プロジェクトごと・新しいエージェントごとに繰り返すことです。

**導入後は「結果」を依頼する**

- タスクが失敗した。原因を突き止めて、修正すべきか教えて。
- クリエイティブ動画が無音だった。ナレーションと字幕を設定して実行して。
- 完了したタスクの絵コンテ指示を改善して、影響する部分だけ再生成して。

- [スキルリポジトリ](https://github.com/lcy362/agnes-video-generator-skills)
- [詳細（リポジトリのドキュメント）](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. 第 3 段階：1 つのスキルを全エージェントへ

複数のエージェントを使い分けるなら、スキルリポジトリを flint（ローカル優先のスキルマネージャー）に一度登録するだけ。symlink かコピーで、使っている全エージェントとプロジェクトのディレクトリに配布します。すべてローカル動作：クラウドもアカウントもテレメトリもありません。

- [Flint](https://github.com/lcy362/flint)

## エージェントが最も役立つ場面：手動モード

手動モードはチェックポイントでパイプラインを止めます。エージェントは成果物マニフェストを読み、ファイルを直接編集し、再実行される下流工程を提示してから承認します。「ナレーションを推敲して」が 1 回の依頼で済みます。

- [手動モードガイド](https://video.lichuanyang.top/ja/guides/manual-mode)

## 三者の境界

- AGENTS.md — 本プロジェクトのコード変更用
- スキルセット — 本プロジェクトの操作用
- 本ページ — サイトが参照する権威的な説明

## はじめる

エージェントは必須ではありません。Web Studio はインストール不要、セルフホスト版が最も多機能です。

- [セルフホスト手順](https://video.lichuanyang.top/ja/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ja/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ja/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top