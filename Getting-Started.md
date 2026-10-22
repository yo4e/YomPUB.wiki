# はじめての一冊

[手引きの入口](https://github.com/yo4e/YomPUB/wiki) · [記法早見](https://github.com/yo4e/YomPUB/wiki/Syntax) · [困ったとき](https://github.com/yo4e/YomPUB/wiki/Troubleshooting)

画像も開発環境も使わず、最小の原稿から始めます。対象は Core 0.1.0-draft.1。書式の正本は [規範案](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md)です。

## 1. book.md を作る

テキストエディタで次をコピーし、**UTF-8 のプレーンテキスト**で `book.md` として保存します。コード枠の囲み（バッククォート）はファイルに含めません。最初の行を `---` にしてください。

```text
---
yompub: 0.1-draft.1
title: はじめての本
lang: ja
---

# 第一章

ここから、わたしの本を始めます。
```

これで画像のない横書きの本になります。必須の書誌項目は `yompub`・`title`・`lang`。本文には少なくとも一つの章見出し（`# 見出し`）が必要です。書誌タイトルだけでは章や目次は作られません。

[ヘッダの条件（仕様 §2）](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) / [章と目次（§4）](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#4-headings-chapters-and-toc)

## 2. ブラウザで開く

1. [試用版](https://yo4e.github.io/YomPUB/)を開きます。
2. 「book.mdのみ」で保存したファイルを選びます。
3. タイトル「はじめての本」、目次「第一章」、本文を確認します。
4. 「原稿と解析結果を確認」を開き、読み込んだ原稿を見比べます。

原稿と画像はブラウザ内で処理され、アップロードされません。アプリと既存サンプルは GitHub Pages から配信されます。[配信範囲の説明](https://github.com/yo4e/YomPUB/blob/main/docs/PAGES.md)

## 3. 縦書き・ルビを試す

ヘッダを閉じる二つ目の `---` の**前**に、次の二行を足します。

```text
direction: ltr
writing-mode: vertical-rl
```

本文に `｜海《うみ》を見に行く。` と書き、エディタで保存してください。同じ「book.mdのみ」からファイルを開き直すと確認できます。縦書きの本文は左右にスクロールします。日本語縦書きでも `direction: ltr` を使います。

## 4. 画像を足すとき

画像を使う場合は、本ごとのフォルダにまとめます。

```text
my-book/
├── book.md
└── assets/
    └── sea.png
```

実際の PNG ファイルを `assets/sea.png` に置き、本文に次を足します。

```text
![夕方の海と小さな船](assets/sea.png)
```

今度は「**本のフォルダを開く**」で、`book.md` が直下にある `my-book` を選びます。「book.mdのみ」では参照画像を読み込めません。画像は PNG・JPEG・WebP に対応し、外部 URL や SVG は使えません。表紙を付ける場合は [記法早見](https://github.com/yo4e/YomPUB/wiki/Syntax#表紙と挿絵)へ。

## 保存・編集・受け渡し

- ビューア内に本文エディタはありません。外部エディタで編集・保存し、ファイルまたはフォルダを開き直します。
- 「原稿を保存」は `book.md` の保存です。画像は同梱されません。相手へ渡すときは本のフォルダ全体をコピーしてください。
- 「意味モデル（JSON）を保存」は解析結果の確認用です。EPUB/PDF や、元のバイト列をそのまま再現する原稿ではありません。

手元でアプリを起動したい場合は [README の起動手順](https://github.com/yo4e/YomPUB#まず触る)へ（Node.js 22 以上・Git が必要）。`dist/index.html` を直接開く方式には対応していません。
