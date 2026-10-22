# 困ったとき

[手引きの入口](https://github.com/yo4e/YomPUB/wiki) · [はじめての一冊](https://github.com/yo4e/YomPUB/wiki/Getting-Started) · [記法早見](https://github.com/yo4e/YomPUB/wiki/Syntax)

まず画面のエラーコードと説明を確認します。読み込みに失敗した場合、直前に読めていた本が残ることがあります。表示中の本が、新しい原稿へ切り替わったとは限りません。修正・保存してから同じファイル／フォルダを開き直し、タイトルと「原稿と解析結果を確認」の原稿を見比べてください。

## エラーから探す

コードは現在の参照実装のものです。正本の条件はリンク先で確認できます。本文内のエラーは常に正確な行・文字位置が付くわけではありません。

| コード・症状 | 確かめること・直し方 |
| --- | --- |
| `HEADER` / `HEADER_REQUIRED` / `HEADER_DUPLICATE` | 先頭行と閉じ行を `---` にする。必須三項目を入れ、`key: value` のコロン後を半角空白にする。ヘッダ内の空行や重複キーを除く。[§2](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) |
| `VERSION` | 原稿の版は `yompub: 0.1-draft.1`。[§2](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) |
| `LANG` / `DIRECTION` / `WRITING_MODE` | 日本語なら `lang: ja`。日本語縦書きの例は `direction: ltr` と `writing-mode: vertical-rl`。言語と方向・縦横を混同しない。[§2](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) |
| `HEADING` | 最初の見出しを `# 第一章` 等にする。見出しを空にせず、深さを飛ばさず、引用やリストの外へ出す。[§4](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#4-headings-chapters-and-toc) |
| `RUBY` | 全角の `｜本文《読み》` を同じ行に書く。本文・読みを空にしない。文字としての記号はエスケープする。[§6](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#6-ruby) |
| `SPAN` | `{{en\|ltr\|text}}` の形・区切り・言語・方向を確認。改行や入れ子を避け、本文中の区切り記号をエスケープする。[§7](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#7-isolated-languagedirection-text-run) |
| `COVER` / `ALT` | `cover` と空でない `cover-alt` を一緒に書く。画像 alt にルビ・言語範囲・リンク等を入れない。[§2](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) / [§5](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#5-links-and-images) |
| `LINK` / `LINK_TARGET` | 許可されたリンク先か、`#h-N` が実在するかを確認。見出し追加後は通し番号が変わる。[§4–5](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#4-headings-chapters-and-toc) |
| `ASSET_PATH` / `MISSING_FILE` / `IO` | `book.md` が直下にある本のフォルダを選ぶ。画像も一緒に置き、パスと名前（大文字小文字を含む）を一致させる。空白・`..`・外部 URL 等を使わない。[§5](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#5-links-and-images) |
| `ASSET_TYPE` / `IMAGE` | 拡張子を変えるだけでは画像形式は変わらない。PNG/JPEG/WebP として書き出し直し、ビューアでも表示を確認する。CLI が成功しても完全な画像デコードの確認にはならない。[§5](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#5-links-and-images) |
| `ASSET_SYMLINK` / `FILE` | CLI は画像のシンボリックリンクを拒否する。本のフォルダ内へ実ファイルをコピーする。[実装の制限](https://github.com/yo4e/YomPUB/blob/main/docs/VALIDATION.md#既知の制限) |
| `HTML` | 生の HTML を取り除き、本文として見せたいならエスケープかコード表記にする。HTML を削除して黙って続行する実装ではない。[§3](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#3-commonmark-profile-and-precedence) |
| `UTF8` / `UNICODE` | UTF-8 のプレーンテキストで保存する。禁止制御文字等を確認する。[§1](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#1-source-and-scope) |
| `LIMIT` | 下の「大きな原稿・画像」を参照。[§9](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#9-failure-support-and-rendering-contract) |
| `UNKNOWN_FIELD`（警告） | 未知のヘッダ項目は警告され、Core の意味に反映されない。誤字なら修正する。新機能が有効になる仕組みではない。[§2](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#2-header-not-yaml) |

## 読み込み・表示・保存のつまずき

**画像だけ出ない／原稿だけでは開けない**：画像付きの本は「本のフォルダを開く」で選びます。「book.mdのみ」は画像のない本向けです。フォルダ選択に対応するブラウザが必要です。

**編集したのに変わらない**：外部エディタで保存してから開き直します。専用エディタや原稿の自動監視はありません。読み込みを中断した場合も、もう一度開き直せます。

**縦書きの続きが見えない**：本文の領域を左右にスクロールします。文字サイズや配色も変更できます。字形・句読点・ルビの詰め方はブラウザとフォントに依存します。文字が重なる場合は日本語フォントの有無も確認し、[検証記録](https://github.com/yo4e/YomPUB/blob/main/docs/VALIDATION.md)を参照してください。専用の出版組版品質を保証する段階ではありません。

**保存した原稿を渡したら画像が消えた**：「原稿を保存」は画像を含みません。元の本のフォルダ全体を渡します。JSON 保存も EPUB/PDF/ZIP 出力ではありません。

**表・脚注・取り消し線が期待どおりにならない**：これらの拡張は未対応です。生 HTML での回避も使えません。[記法の対応範囲](https://github.com/yo4e/YomPUB/wiki/Syntax#拡張記法を足す前に)へ。

**アプリを直接開くと動かない**：公開 HTTPS の [試用版](https://yo4e.github.io/YomPUB/)か、[README のローカルサーバー手順](https://github.com/yo4e/YomPUB#まず触る)を使います。`dist/index.html` の `file://` 直接起動には対応しません。

## 大きな原稿・画像

現在の参照実装には、原稿 2 MiB、画像一点 10 MiB、参照画像合計 40 MiB、選択フォルダ 2,000 ファイル、構文の深さ 120 未満という制限があります。超過時は `LIMIT` で停止します。これはこの実装の制限で、Core の文法上限ではありません。不要なファイルを本のフォルダから外す、画像を書き出し直す等で収めてください。[正本 §9](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md#9-failure-support-and-rendering-contract)

## CLI で確認したいとき

開発環境の導入は [README](https://github.com/yo4e/YomPUB#まず触る)に従い、リポジトリ直下で実行します。

```sh
npm run validate -- /path/to/my-book/book.md
```

成功は終了コード 0、原稿／ファイルのエラーは 1、コマンドの使い方エラーは 2。警告・エラーは標準エラー出力へ出ます。CLI は画像の実在・パス・署名までを検査するので、最終的にはビューアで画像も確認してください。[CLI 実装](https://github.com/yo4e/YomPUB/blob/main/src/cli.mjs)

解決しない場合は [Issues](https://github.com/yo4e/YomPUB/issues)で、利用環境、エラーコード、再現手順、公開してよい最小の原稿を添えて報告できます。未検証の環境と既知制限は [検証記録](https://github.com/yo4e/YomPUB/blob/main/docs/VALIDATION.md#未実施の検証と次の課題)で確認できます。
