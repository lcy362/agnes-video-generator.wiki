> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fa)

> ⚠️ **このページは移動しました。公式サイトはこの内容を以下の場所で公開しています：** [Agnes AI動画モデル概要](https://video.lichuanyang.top/ja/api-docs)。对应 wiki 页面：[[API-Docs.ja]]。
> 🔗 **New official page:** https://video.lichuanyang.top/ja/api-docs

# Agnes AI動画モデル概要

Agnes ビデオ モデルのすべての機能を一度に見る: コア機能からバージョンの進化まで、この記事で十分です

## Agnesとは？

Agnesは一連の無料でオープンなビデオ生成AIモデルで、文生ビデオ（Text-to-Video）、図生ビデオ（Image-to-Video）などの多様なモードをサポートしている。モデルはクラウド上で推論され、ユーザーは高性能グラフィックスカードを使わずにプロレベルのAIビデオを手に入れることができる。Agnesはオープンソースコミュニティによって駆動され、継続的に反復され、v1の基礎的な文生ビデオから、v3の複雑なシーンの叙事と多言語のナレーションまで、能力の境界はずっと外に広がっている。

## コア機能

- **テキスト動画生成（Text-to-Video）** — テキスト説明を入力すると動画を自動生成。中英対応、長さ3-30秒、解像度720p-1080p、スタイル制御可能。
- **画像動画生成（Image-to-Video）** — 画像を開始フレームとしてアップロード、内容とスタイルに基づき動画生成。製品デモやロゴアニメーションに最適。
- **AIナレーション（TTS）** — 多言語ナレーションを自動合成。22言語以上対応、自然な音声で追加費用なし。
- **自動字幕** — ナレーションに基づき時間軸字幕を自動生成。SRTエクスポート対応。

## モデルバージョン

| バージョン | リリース日 | 主な改善点 | ステータス |
| --- | --- | --- | --- |
| Agnes v1 | 2024 Q1 | 基本的なテキスト動画生成、3-10秒、固定スタイル | アーカイブ済み |
| Agnes v2 | 2024 Q3 | 画像動画生成の追加、マルチスタイル対応、解像度選択可能 | 利用可能 |
| Agnes v3 | 2025 Q1 | 複雑なシーンナレーション、多言語TTS、自動字幕、30秒まで拡張 | 推奨 |

## アクセス方法

Agnesモデルを呼び出す3つの方法：

- REST APIを直接使用——最も柔軟、開発者のアプリ統合に最適
- Agnes Video Generatorを使用——ノーコードGUI、ワンクリック生成
- Agnes Cloud Platform経由——オンラインWebインターフェース、登録後すぐに使用可能

## Official Resources

- Official page: https://video.lichuanyang.top/ja/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top