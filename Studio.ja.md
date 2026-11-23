> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Studio.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Studio) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Studio.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Studio.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Studio.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Studio.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Studio.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Studio.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Studio.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Studio.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Studio.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Studio.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fa)

# 「AIで無料オンライン動画生成」とは？

AIは無料でオンラインで短いビデオを生成します。ソフトウェアをダウンロードしたり、編集したりする必要がなく、ブラウザにテキストのアイデア（ストーリー、製品紹介、口頭放送スクリプトなど）を直接入力すると、AIは自動的にシーンの分割を完了し、段ごとにビデオを生成し、最後にローカルで完全な短いビデオにつなぎ合わせます。FreeShortVideo Studio（無料ショートビデオワークショップ）はこのタイプの製品の代表である：完全に無料で、純粋なウェブページで実行され、AI脚本家はクリエイティブを自動的に2~5つのシーンに分解し、各シーンは独立して5秒のクリップを生成し、最後にブラウザでローカルでffmpeg.wasmを使用して統一解像度でスプライシングしてエクスポートし、全過程でGPUを使わず、クレジットカードを縛る必要がない。

> 📖 **Official page:** [「AIで無料オンライン動画生成」とは？](https://video.lichuanyang.top/ja/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/studio

## 無料でショート動画を3ステップで生成

1. **アイデアを入力**

動画のテーマを一文で入力します。例：「都会で居場所を失った子猫が温かい家庭を見つける物語」。具体的なほどシーンがつながります。
2. **AIが分割・生成**

AIがアイデアを2〜5シーンに自動分割し、各シーンをテキストから動画生成（agnes-video-2.5-flash）で生成。1クリップ約3〜5分、16:9・9:16・1:1対応。
3. **結合してダウンロード**

全シーン完了後、解像度を統一してブラウザ内で結合し、最終的なショート動画をワンクリックでダウンロード。

## ここで無料ショート動画を生成するメリット

- **完全無料** — 無料のAgnes APIキーがあればOK。サブスクなし、クレジットカードなし、隠れた費用なし。
- **複数シーンの物語** — AI脚本家がアイデアを2〜5シーンに分割し、つながりのあるショート動画を制作。
- **インストール不要・GPU不要** — ブラウザだけで完結。生成はクラウドで行われ、ローカルには何もインストール不要で高性能GPUも不要。
- **途中再開とタスク管理** — プロジェクトと進捗はブラウザに保存。中断してもいつでも再開できます。
- **自動リトライ** — 送信失敗時は線形バックオフで自動リトライ、ポーリングも自動復旧し、各シーンの成功率を最大化。
- **縦型に最適** — 9:16の縦型出力に対応し、TikTok・YouTube Shorts・Instagram Reelsなどのプラットフォームに最適。

## Web版とローカル版（free-short-videoパッケージ）の比較

| 項目 | FreeShortVideo Studio（Web版） | free-short-video（npm / Dockerローカル版） |
| --- | --- | --- |
| セットアップ | 不要 — ブラウザで開くだけ | npm一行またはDockerで導入 |
| 実行場所 | クラウド生成＋ブラウザで結合 | 自前のマシンでセルフホスト |
| AIナレーションと字幕 | v1では未対応（予定） | Edge-TTSナレーションと字幕内蔵 |
| 向いている人 | セットアップ不要で始めたい方 | 開発者・セルフホスト派 |
| 費用 | 無料（無料Agnesキーを利用） | 無料・オープンソース（MIT） |

## 同じ製品ファミリー：ローカル版 free-short-video

FreeShortVideo Studioはfree-short-video製品ファミリーのWeb版です。ローカル版はnpmパッケージ／Dockerイメージとして提供され、AIナレーションと字幕を内蔵、セルフホスト派の開発者やクリエイターに最適です。両バージョンは同じ無料のAgnes AIモデルを共有し、補完し合う完全無料の関係です。

## よくある質問：AIで無料オンライン動画生成

**FreeShortVideo Studioは本当に無料ですか？**

はい、完全無料です。フロントエンドに無料のAgnes APIキーを追加するだけでOK（ブラウザ内にのみ保存）。支払いもクレジットカードも不要です。

**ソフトのインストールは必要ですか？**

いいえ。純粋なWebツールなので、PCやスマホのブラウザで開くだけ。生成はクラウド、結合はブラウザ内で行われます。

**生成される動画の長さは？**

AIがアイデアを2〜5シーンに分割し、各シーンで5秒のクリップを生成。完成動画は約10〜25秒で、SNSに最適です。

**生成にかかる時間は？**

シーン分割は約10〜20秒、各クリップの生成は約3〜5分。シーンは毎分1本ずつ順次送信され、完了後自動で結合されます。

**縦型（9:16）動画に対応していますか？**

対応しています。16:9横型、9:16縦型、1:1正方形を選択可能。9:16はTikTok、YouTube Shorts、Instagram Reelsなどに最適です。

**ページを閉じるとタスクは消えますか？**

いいえ。タスク一覧と進捗はブラウザのlocalStorageに保存され、ページを開き直せば中断した場所から再開できます。

**生成した動画は商用利用できますか？**

使用するAgnes APIキーの利用規約によります。商用利用前にキーの権限範囲をご確認ください。

**ローカル版のfree-short-videoとは何が違いますか？**

Web版はセットアップ不要ですぐ使えます。ローカル版（npm / Docker）はAIナレーションと字幕が付き、セルフホスト向け。両者とも同じ無料のAgnes AIモデルを使います。

## Official Resources

- Official page: https://video.lichuanyang.top/ja/studio
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top