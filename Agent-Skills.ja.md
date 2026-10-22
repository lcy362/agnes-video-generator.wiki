> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# AI エージェントに本プロジェクトを操作させる

スキルを 1 つ入れたら、あとは結果を伝えるだけ

このスキルは独立しています。サービスの導入、動画の生成、失敗の原因調査まで自分で行い、このプロジェクトはそのためのエンジンにすぎません。リポジトリの clone も、コマンドの暗記も不要です。

> 📖 **Official page:** [AI エージェントに本プロジェクトを操作させる](https://video.lichuanyang.top/ja/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/guides/agent-skills

## やること：1 つのループ

- 導入：環境を確認し、同意を得てサービスを `~/.agnes-video` に入れ、起動して検証
- 制作：パイプラインを選び、API キーを安全に受け取り、タスクを投入して進捗を報告
- 納品：完成ファイルを出力ディレクトリにコピーし、パス・尺・解像度を報告
- 診断：失敗時は証拠を集め、設定・上流の容量・実際の不具合のどれかを切り分け
- 修正：同意後に小さな不具合を直し、事前チェックを通して PR を出す

## インストール：2 行のコマンド

**推奨：flint でインストール**

flint はローカル優先のオープンソース技能マネージャーです。このスキルを一度登録すれば、任意のエージェントやプロジェクトのディレクトリへ配布できます。ローカルソースのみを扱い、clone は行わないため、登録するのは上で clone したディレクトリです。無料・オープンソースで、スターを歓迎します。

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Agent がサービスを自分で導入**

スキルが必要に応じてサービスを導入・起動するため、事前の clone は不要です。実行環境・設定・完成動画は 1 つのデータルートにまとまり、次回以降は何もインストールしません。

**または：手動でコピー（flint なし）**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

同じスキルは普通のディレクトリです。プロジェクトの .agents/skills/ にコピーすれば、そのディレクトリを読むエージェントが使えます。代わりに、プロジェクトごと・新しいエージェントごとに繰り返す必要があります。

## 導入後は「結果」を依頼する

- タスクが失敗した。原因を突き止めて、修正すべきか教えて。
- クリエイティブ動画が無音だった。ナレーションと字幕を設定して実行して。
- 完了したタスクの絵コンテ指示を改善して、影響する部分だけ再生成して。

- [スキルリポジトリ](https://github.com/lcy362/agnes-video-generator-skills)
- [詳細（リポジトリのドキュメント）](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## エージェントが最も役立つ場面：手動モード

手動モードはチェックポイントでパイプラインを止めます。エージェントは成果物マニフェストを読み、ファイルを直接編集し、再実行される下流工程を提示してから承認します。「ナレーションを推敲して」が 1 回の依頼で済みます。

- [手動モードガイド](https://video.lichuanyang.top/ja/guides/manual-mode)

## はじめる

エージェントは必須ではありません。Web Studio はインストール不要、セルフホスト版が最も多機能です。

- [セルフホスト手順](https://video.lichuanyang.top/ja/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ja/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ja/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top