> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# 手動モードの使い方

生成のチェックポイントで一時停止し、成果物を確認・修正してから続行 — 自動は気軽な生成、手動は精密な出力。

Agnes Video Generator に手動モードが追加されました：デフォルトの自動モードはパイプライン全体を一気に実行し、「アイデアから気軽に生成」に最適です。手動モードは選択したチェックポイントで一時停止し、中間成果物を確認・修正・再生成してから続行できます。明確な出力目標がある創作に最適で、より強い外部 AI や他のツールで出力を強化することもできます。

> 📖 **Official page:** [手動モードの使い方](https://video.lichuanyang.top/ja/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/guides/manual-mode

## 自動モード vs 手動モード

両モードは同じパイプラインを共有し、途中で確認するかどうかだけが違います：

### 自動モード — vibe video generating

アイデアを入力するとパイプラインが一気に実行されます：絵コンテ → 参照画像 → 動画クリップ → ナレーション → 字幕 → 完成動画。操作不要です。

- アイデアから気軽に生成（vibe video generating）に最適
- 操作コストゼロ、ワンクリックで出画
- 結果にランダム性があり、アイデア探索に向く

### 手動モード — precise output

チェックポイントで一時停止し、各段階の成果物を確認・修正してから続行。絵コンテの調整、ナレーションの推敲、字幕の修正、クリップの精修、さらには成果物をより強い外部 AI やツールに渡して処理してから戻すことも可能。

- 明確な出力目標がある作品に最適
- すべての段階でプレビュー・修正・再生成が可能
- より強い外部 AI / ffmpeg / PIL などのツールと連携

## 手動モードはどこで一時停止するか

一時停止するポイントはタスクの種類によって異なります：クリエイティブ長動画（creative）は細かいチェックポイントをサポートし、成果物を生成する各段階で一時停止できます；原稿・詩・デジタル人形など他のタイプは通常のチェックポイントを使用します。タスク作成時に一時停止したいポイントを選択できます：

### 細かいチェックポイント（クリエイティブ長動画）

- **画像分析 image_analysis** — 参照画像とエンドフレーム画像を分析
- **ストーリー story** — 物語の筋書きを生成
- **スクリプト script** — 絵コンテ脚本とナレーションを生成
- **キャラ参照画像 character_ref** — キャラクター参照画像を生成
- **エンドフレームプロンプト end_frame_prompts** — 各シーンのエンドフレームプロンプトを生成
- **エンドフレーム画像 end_frame_gen** — エンドフレーム画像を事前生成
- **動画クリップ videos** — 各シーンの動画クリップをプレビューして精修
- **ナレーション audio** — ナレーションを試聴し、必要ならテキストを推敲してから再合成
- **字幕 subtitle** — 字幕のタイミングと改行を確認
- **合成 final** — 最終合成された完成動画を確認

### 通常のチェックポイント（原稿 / 詩 / デジタル人形）

- **絵コンテ scenes** — 脚本・映像描写・ナレーション文を確認または最適化
- **参照画像 references** — キャラクター参照画像を確認（デジタル人形）
- **動画クリップ videos** — 各シーンの動画クリップをプレビューして精修
- **ナレーション audio** — ナレーションを試聴し、必要ならテキストを推敲してから再合成
- **字幕 subtitle** — 字幕のタイミングと改行を確認
- **合成 final** — 最終合成された完成動画を確認

## 成果物の処理方法（4 通り）

チェックポイントで一時停止したら、次のいずれかで現在の成果物を処理できます：

- **🤖 AI が修正** — 修正要求（例：「シーン2をもっと映画的に」）を入力すると、モデルが直接修正し、diff を確認して適用。
- **✏️ 自分で修正** — 成果物のパスをコピーし、ローカルで直接編集（JSON / 字幕 / 画像 / 動画）し、「修正済み、続行」をクリック。
- **🤝 外部 Agent** — 協作用プロンプトをより強いローカル Agent（TraeCode / CodeBuddy CLI など）に渡して処理し、結果を戻して続行。
- **💻 オンライン編集** — テキスト系の成果物（脚本 / ナレーション / 字幕）をページ内エディタで直接編集し、いつでも原文と比較して保存して続行。

## 影響のあるステップだけ再実行

成果物を修正すると、成果物レベルの依存グラフに従って正確に再実行：ナレーション変更 → 音声/字幕/完成動画のみ再実行；映像描写変更 → 参照画像/動画/完成動画のみ再実行。影響のない成果物はそのまま保持されます。

## 実行中にいつでも切り替え

自動タスクはワンクリックで手動に切り替え（次の安全なポイントで一時停止）、手動タスクの一時停止中は自動に戻せます（一時停止点をクリアして即座に完了まで実行）。

## どう選ぶ？自動か手動か

正解はなく、自分に合う方を選びましょう：

- 手早く出画・アイデア探索 → 自動モードで気軽に生成
- 明確な画面/スタイル/ナレーションの期待 → 手動モードで段階的に微調整
- モデルのデフォルト以上の出力 → 手動モード + より強い外部 AI やツール

## デフォルトの一時停止ポイント

タスク作成時にタスクの種類に応じてデフォルトの一時停止ポイントが自動設定されます（追加・削除可能、チェックしないものは自動で通過）：

- クリエイティブ長動画：ストーリー、スクリプト、キャラ参照画像、動画クリップ、字幕
- 原稿 / 詩：絵コンテ、動画クリップ、字幕
- デジタル人形：絵コンテ、動画クリップ

## 手動モードをサポートしないケース

文生動画（単一ショット）と簡単な画像タイプは手動モードをサポートしません（完了後に成果物リストのみ表示）。

## 自分の Skills を再利用する

手動モードで作業するほど、プロンプトやスクリプト、ワークフローは繰り返しになります。それらを再利用可能な Skills にまとめれば、どんな AI Agent やツールでも自分の処理フローと習慣を活かせます。

Flint —— 同じ作者によるローカル優先のオープンソース AI Skills マネージャー —— は、symlink/コピーで Skills を一元管理・タグ付け・重複排除し、任意の Agent やプロジェクトディレクトリに展開します。ファイルはあなたのもの、決してロックされません。

- [GitHub で Flint を見る](https://github.com/lcy362/flint)

## 創作を始める

オンライン Demo は自動モードを使用。手動モードはデスクトップ版の機能で、ダウンロード後、タスク作成時に「手動」を選ぶとチェックポイントの一時停止を体験できます。

- [オンライン Demo へ](https://video.lichuanyang.top/ja/demo)
- [デスクトップ版をダウンロード](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/ja/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top