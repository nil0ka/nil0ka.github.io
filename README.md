# nil0ka.github.io

Jekyll + GitHub Pages で構築した個人サイトです。

## 記事の追加方法

`_posts/` ディレクトリに `YYYY-MM-DD-title.md` の形式でファイルを作成します。

```yaml
---
layout: post
title: "記事タイトル"
date: 2025-11-04 12:00:00 +0900
categories: diary
---

本文をここに書く
```

## ローカルで確認する場合

```bash
bundle install
bundle exec jekyll serve
```

http://localhost:4000 で確認できます。
