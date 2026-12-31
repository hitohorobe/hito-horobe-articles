# hito-horobe-articles

[hito-horobe.net](https://hito-horobe.net) の記事コンテンツリポジトリです。このリポジトリへの `main` push が [hito-horobe.net](https://github.com/hitohorobe/hito-horobe.net) のビルドをトリガーします。

## ディレクトリ構成

```
articles/
  <slug>/
    index.mdx      # frontmatter + MDX本文
    images/         # この記事で使う画像
link-previews/      # リンクカードの表示内容(自動生成。記事と一緒にコミットする)
```

`<slug>` はそのままURL(`https://hito-horobe.net/articles/<slug>/`)になります。半角英数字とハイフンのみを推奨します。

## frontmatter

```yaml
---
title: 記事タイトル
slug: article-slug          # ディレクトリ名と一致させる
leadText: 一覧・OGPに使うリード文
category: カテゴリ名
tags:
  - タグ1
  - タグ2
publishedAt: 2024-01-01
updatedAt: 2024-01-02
thumbnail:
  src: ./images/thumbnail.jpg
  alt: サムネイルの代替テキスト
---
```

## 本文

Markdown / MDXで記述します。画像は同じ記事ディレクトリの `images/` に置き、相対パスで参照してください。

```md
![altテキスト](./images/fig-001.jpg "画像のキャプション")
```

- `alt` は代替テキスト
- `"..."` の部分(タイトル属性)は**キャプション**として扱われ、サイト側で `<figure><figcaption>` に変換されます。キャプション不要な場合は省略できます。
- 画像をリンクにしたい場合は `[![alt](./images/fig-001.jpg "caption")](https://example.com)` のように書けます。

## URL埋め込み(リンクカード)

段落にURLだけを単独で貼ると、note.comのようにOGP情報(タイトル・説明・サムネイル画像)を使ったリンクカードとして表示されます。

```md
https://example.com/some-article
```

文章中に埋め込むリンク(`本文中の[こちら](https://example.com)のような文章`)は対象外で、通常のテキストリンクのまま表示されます。カード化されるのは「その段落がリンクだけで構成されている」場合のみです。

リンクのtitle属性で表示形式を指定できます(画像キャプションと同じ書き方です):

| 書き方 | 結果 |
| --- | --- |
| `https://example.com/some-article` | 大型カード(画像を中央に大きく配置。デフォルト) |
| `[テキスト](https://example.com/some-article "small")` | 小型カード(右側に小さいサムネイル) |
| `[テキスト](https://example.com/some-article "plain")` | カード化せず、通常のテキストリンクのまま |

### 取得結果の保存(`link-previews/`)

カードのタイトルや画像は、プレビュー時に取得されて `link-previews/` にJSONで保存されます。本番のビルドサーバーからは取得できないサイト(楽天・ツクモなど)があるため、**新しいリンクを貼ったら一度プレビューで表示し、増えたJSONも記事と一緒にコミットしてください**。

内容を取り直したいときは、該当するJSONを削除してから再度プレビューします(ファイル名はURLのハッシュなので、URLで検索すると見つかります)。

## 執筆中のプレビュー

このリポジトリ単体にはスタイルが無いため、[hito-horobe.net](https://github.com/hitohorobe/hito-horobe.net)リポジトリのdevサーバーを使ってプレビューします。

1. `hito-horobe.net`をこのリポジトリと兄弟ディレクトリとしてclone
2. `hito-horobe.net/.env` に以下を設定
   ```
   CONTENT_LOCAL_PATH=../hito-horobe-articles
   ```
3. `hito-horobe.net`側で `npm run dev`
4. このリポジトリ側でMDXファイルを編集・保存すると、コミット前でもブラウザが自動的にホットリロードされる

## 公開の流れ

1. `articles/<slug>/` を作成し、`index.mdx` と `images/` を用意する
2. `main` ブランチにpush(直接pushでもPR mergeでも可)
3. GitHub Actions (`.github/workflows/notify-build.yml`) がNetlifyのBuild Hookを呼び出し、サイトが自動的に再ビルドされる

### 事前準備

- Netlifyのサイト設定 → **Build & deploy → Build hooks** でBuild Hook URLを発行する
- このリポジトリの **Settings → Secrets and variables → Actions → Repository secrets** に `NETLIFY_BUILD_HOOK_URL` として登録する(ワークフローに `environment:` を指定していないため、Environment secretsではなくRepository secretsを使う)
