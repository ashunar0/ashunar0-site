# 記事を置く手順

`src/content/posts/` に記事を置くときの決まり。置き場所・frontmatter・記法・公開の手順だけを書く。文章の書き方は扱わない。

## 置き場所と frontmatter

- `src/content/posts/<slug>.md` に置く。**ファイル名がそのまま URL になる**
  - slug は英小文字とハイフン。日本語にすると URL がパーセントエンコードされて共有時に読めない
  - 拡張子は `.md`。`.mdx` だと `<https://...>` の autolink が JSX と解釈されてビルドが落ちる
  - 公開後に slug を変えない。X が掴んだカードは剥がせないので、変えると壊れたリンクが残る
- 画像は `src/content/posts/media/` に置き、`![alt](./media/xxx.png "キャプション")` で参照する。title を付けるとキャプションになる
- **`draft: true` を必ず付ける**。公開判断は本人がする。`false` にするのは明示的に指示されたときだけ

```yaml
---
title: 日本語のタイトル
description: 何が書いてあるかを2〜4文で示す
pubDate: YYYY-MM-DD
tags: [記事ごとに考える]
draft: true
---
```

- `title` は OG 画像の文字に、`description` は X や Slack のカードの説明文にもなる
- `tags` は毎回内容から考える。既存記事に同じ概念のタグがあれば表記を揃える（`設計` と `アーキテクチャ` を混ぜない）。既存のタグは `grep -h '^tags:' src/content/posts/*.md` で見られる
- `pubDate` は並び順のノブとして使っている。同じ日付が 2 本あると並びが不定になるので、そのときは 1 日ずらす
- `updatedDate` は任意

## 本文の記法

- 段落に URL を単独で置くとリンクカードになる。流れを切りたくない場所では `[テキスト](url)` にする
- コードブロックの AA 図は揃えに関わる部分を全部 ASCII にし、日本語は行末にだけ置く。罫線は `+---+` と `|`。本番の等幅フォントで日本語が 2 倍幅にならず崩れる
- 参考リンクは本文末の `## 参考` に置き、URL は貼る前に到達確認する

## 公開

- main への push が本番デプロイになる（GitHub Actions）。`draft: true` のままなら push しても本番には出ない
- `pubDate` が未来の記事は、その日の定時ビルド（毎朝 09:05 JST）まで本番に出ない（予約公開）
- 公開したら本番 URL が 200 を返すか確かめてから共有する

  ```bash
  curl -s -o /dev/null -w "%{http_code}\n" "https://ashunar0.dev/posts/<slug>/?cb=$RANDOM"
  ```
