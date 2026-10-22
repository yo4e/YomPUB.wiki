# 記法早見

[手引きの入口](https://github.com/yo4e/YomPUB/wiki) · [はじめての一冊](https://github.com/yo4e/YomPUB/wiki/Getting-Started) · [困ったとき](https://github.com/yo4e/YomPUB/wiki/Troubleshooting)

短い例を引くための早見です。**完全な条件と解釈は [規範案 0.1-draft.1](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md) が正本**です。本文の基底は CommonMark 0.31.2。GitHub の Markdown で使える拡張が、すべて使えるわけではありません。

## やりたいことから引く

| やりたいこと | 例・入口 | 正本 |
| --- | --- | --- |
| 本の名前・言語を指定 | ヘッダに `title: 本の名前`、`lang: ja` | [§2 ヘッダ](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) |
| 日本語を縦書きにする | `writing-mode: vertical-rl` と `direction: ltr` | [§2](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) |
| 章・節と目次を作る | `# 第一章`、`## 節` | [§4 見出し](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#4-headings-chapters-and-toc) |
| ルビを振る | `｜海《うみ》` | [§6 ルビ](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#6-ruby) |
| 短い語句の言語・方向を指定 | 下の「言語と文字方向」を参照 | [§7 言語範囲](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#7-isolated-languagedirection-text-run) |
| 表紙・挿絵を付ける | 下の「表紙と挿絵」を参照 | [§2](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) / [§5](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#5-links-and-images) |
| 別の章や Web ページへリンク | `[次の章](#h-3)`、`[参考](https://example.org/)` | [§4](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#4-headings-chapters-and-toc) / [§5](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#5-links-and-images) |
| 引用・箇条書き・強調・コード・改行 | 下の「本文の基本」を参照 | [§3 本文の基底と優先順位](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#3-commonmark-profile-and-precedence) |

## ヘッダと縦書き

ヘッダはファイル先頭の `---` から次の `---` まで。`key: value` の形で、一行に一項目を書きます。コロンの後は半角空白です。**YAML ではありません**。ヘッダ内の空行・コメント・複数行の値・重複キーはエラーになり、引用符はそのまま文字として残ります。

```text
---
yompub: 0.1-draft.1
title: 月の港
author: 書き手の名前
lang: ja
direction: ltr
writing-mode: vertical-rl
---
```

この枠はヘッダだけです。後ろに `# 第一章` と本文を続けてください。省略できる項目・選べる値・言語タグの詳しい条件は [仕様 §2](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml)を参照。

## 章・節・目次

```text
# 第一章

## 小さな約束

[第二章へ](#h-3)

# 第二章
```

この例では見出しは三つで、順に `h-1`・`h-2`・`h-3` です。目次は見出しから自動生成されます。最初は `#`、次に深くするときは一段ずつにします（`#` から `###` へ飛ばさない）。引用やリストの内側に見出しは置けません。

ID は章番号や見出しの文字列ではなく、**全見出しの登場順**です。前に見出しを増やしたら、内部リンクの番号も見直してください。[詳しくは §4](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#4-headings-chapters-and-toc)

## ルビと記号をそのまま書く方法

```text
｜美良《みら》は、｜海《うみ》を見た。
```

先頭は全角の `｜` です。半角の `|` を代わりには使えません。一組ごとに本文と読みを空にせず、同じ行に書きます。自動的な漢字検出や一文字ずつのルビ分配はありません。ルビ内はプレーンテキストで、Markdown を入れ子にはできません。

記号そのものを書く場合：

```text
\｜例\《れい\》
```

記法の説明として見せる場合は、コード（バッククォートで囲む）に入れても構いません。詳しい区切り・エスケープ・文字参照は [§6](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#6-ruby)、認識される場所は [§3](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#3-commonmark-profile-and-precedence)を参照。

## 言語と文字方向

```text
案内板には {{en|ltr|MOON PORT}} と書かれている。
```

形は `{{言語|方向|本文}}`。方向は `ltr`・`rtl`・`auto` です。これは周囲から方向を分離する短い語句で、本全体の縦横は変えません。RTL の文字列を手で逆順にしないでください。

一つの範囲は同じ行のプレーンテキストで、別の範囲・ルビ・Markdown の入れ子はできません。本文内の半角 `|`・`{`・`}` はエスケープ等が必要です。[境界は §7](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#7-isolated-languagedirection-text-run)、実例は [RTL サンプル](https://github.com/yo4e/YomPUB/blob/main/samples/rtl/book.md)へ。

## 表紙と挿絵

挿絵は本文に書きます。

```text
![月の下の港](assets/harbour.png)
```

表紙はヘッダ内に二行を一緒に足します。

```text
cover: assets/cover.png
cover-alt: 紺色の空に金色の月と白い港
```

先頭の挿絵が自動で表紙にはなりません。画像パスは本のフォルダからの相対パスで、実在する PNG・JPEG・WebP が必要です。空白を含む名前、`..`、URL、SVG は使えません。

alt（`![ここ]`）は画像の代わりとなる説明です。alt 内にはルビ・言語範囲・リンク・別画像を入れません。表紙の説明は空にできません。画像の title はキャプション機能ではありません。[パスと alt の全条件は §5](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#5-links-and-images)

## 本文の基本

本文の断片です。先頭のヘッダと章見出しは別途必要です。

```text
段落は空行で区切ります。

*強調* と **強い強調**。

> 引用の本文。

- 一つ目
- 二つ目

1. 手順の一つ目
2. 手順の二つ目

[参考サイト](https://example.org/)
```

通常の行末は強制改行ではありません。明示的に改行する場合は行末にバックスラッシュを一つ置きます（または CommonMark の行末半角空白二つ）。コードスパン・コードブロックではルビ等の記法は解釈されません。[基底の扱いと優先順位は §3](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#3-commonmark-profile-and-precedence)、[改行・コードの原稿例](https://github.com/yo4e/YomPUB/blob/main/samples/horizontal/book.md)も参照してください。

リンク先は `#h-N`、HTTP(S)、単純な `mailto:local@domain` に限られます。裸の URL は自動リンクになりません。相対文書リンク・`file:` 等や、存在しない見出しへのリンクはエラーです。[全条件は §5](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#5-links-and-images)

## 拡張記法を足す前に

脚注・パイプ表・数式・取り消し線・任意属性等は専用機能として扱われません。通常の CommonMark による文字・構造として残り、期待した拡張表示にはなりません。生の HTML はエラーです。任意の CSS/JavaScript、縦中横、圏点等もこの試作の機能としては案内できません。[§3](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#3-commonmark-profile-and-precedence) / [実装の既知制限](https://github.com/yo4e/YomPUB/blob/main/docs/VALIDATION.md#既知の制限)
