# hito-horobe-articles

[hito-horobe.net](https://hito-horobe.net) の記事コンテンツリポジトリです。このリポジトリへの `main` push が [hito-horobe.net](https://github.com/hitohorobe/hito-horobe.net) のビルドをトリガーします。

## ディレクトリ構成

```
articles/
  <slug>/
    index.mdx      # frontmatter + MDX本文
    images/         # この記事で使う画像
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

## 公開の流れ

1. `articles/<slug>/` を作成し、`index.mdx` と `images/` を用意する
2. `main` ブランチにpush(直接pushでもPR mergeでも可)
3. GitHub Actions (`.github/workflows/notify-build.yml`) がNetlifyのBuild Hookを呼び出し、サイトが自動的に再ビルドされる

### 事前準備

- Netlifyのサイト設定 → **Build & deploy → Build hooks** でBuild Hook URLを発行する
- このリポジトリの **Settings → Secrets and variables → Actions → Repository secrets** に `NETLIFY_BUILD_HOOK_URL` として登録する(ワークフローに `environment:` を指定していないため、Environment secretsではなくRepository secretsを使う)
