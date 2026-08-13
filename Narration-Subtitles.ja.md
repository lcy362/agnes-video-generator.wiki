> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# ナレーションと字幕：AI動画に音声を追加する方法

トーキングヘッドモードにはTTS音声と口元の同期が標準搭載。通常のテキスト→動画ではナレーションと字幕を自分で追加する必要があります。

始めたばかりのころ、こんな疑問はありませんか。「AIが生成する動画にナレーションは付いてくるの？」「字幕は自分で付けるの？」答えは使う生成モード次第です。トーキングヘッドモードでは、音声と口元の同期をモデル内部で自動生成します。一方、通常のテキスト→動画は映像のみで、ナレーションも字幕も付きません。このガイドでは両方のケースと、字幕をどこで追加するかを説明します。

> 📖 **Official page:** [ナレーションと字幕：AI動画に音声を追加する方法](https://video.lichuanyang.top/ja/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/guides/narration-subtitles

## トーキングヘッドモード：参考画像1枚でナレーション付きのプレゼンター動画を生成

トーキングヘッドモードは、デジタル人形の参考画像を1枚指定するだけで、1人が話す動画を生成します。ナレーションは内蔵TTSが自動生成し、口元の同期もモデル内部で処理されるため、別途音声を録音したり手動で合わせたりする必要はありません。なお、複数人のシーンや高度なモーションライブラリはHeyGen、Synthesia、D-IDなどの外部プラットフォームで提供されており、本サイトのトーキングヘッドモードには含まれません。

> 💡 ヒント：デジタル人形の画像1枚と内蔵TTSだけで完結します。追加の音声ツールは不要です。

## 通常のテキスト→動画：デフォルトではナレーションなし

テキストプロンプトを動画にするだけで、画面内に誰も話していない場合は、自動音声も字幕も生成されません。純粋な映像のみが出力されるため、ナレーションと字幕は編集ツール側で自分で処理します。生成制限にもご注意ください：1クリップあたり最長15〜20秒、解像度720p、レート制限は毎分16リクエストです。

## 字幕はどうやって追加する？

通常のテキスト→動画には字幕が付いていません。CapCutやPremiereなどの編集ツールで書き出し後に字幕を焼き込みましょう。最初から字幕が欲しい場合は、トーキングヘッドモードに切り替えてください。このモードの動画にはナレーションと同期した字幕が付いています。

## デモで試してみる

オンラインのDemoとStudioの両方にトーキングヘッドの入り口があり、/api-docsで完全なAPIも公開されています。今すぐ1枚の画像からナレーション付きのプレゼンター動画を生成しましょう。

- [Demoを試す](https://video.lichuanyang.top/ja/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ja/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top