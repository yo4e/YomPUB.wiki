# よむパブの手引き

テキストエディタで書いた `book.md` を、横書き・縦書き・ルビ付きで読むための日本語ガイドです。

| やりたいこと | 読むページ |
| --- | --- |
| 最小の原稿を作って開く | [はじめての一冊](https://github.com/yo4e/YomPUB/wiki/Getting-Started) |
| ルビ・縦書き・見出し・画像などを引く | [記法早見](https://github.com/yo4e/YomPUB/wiki/Syntax) |
| 読み込めない・表示が違う・警告が出る | [困ったとき](https://github.com/yo4e/YomPUB/wiki/Troubleshooting) |

まず雰囲気を見たい方は、[ブラウザの試用版](https://yo4e.github.io/YomPUB/)で「月の港」を選んでください。インストールせず、原稿と表示を見比べられます。

## この手引きの読み方

現在は **Core 0.1.0-draft.1 の実験段階**です。原稿に書く版は `yompub: 0.1-draft.1`。将来の書式互換性はまだ約束されていません。

この Wiki は使い方と短い例への入口です。**書式の正本は [規範案 0.1-draft.1](https://github.com/yo4e/YomPUB/blob/main/docs/spec/0.1-draft.1.md)** とし、完全な仕様の翻訳や別仕様は置きません。細かな境界・優先順位は各ページから該当節へ進んでください。旧設計案に異なる記法があっても、この試作では現在の規範案を参照します。

## 原稿の見本

- [月の港（日本語縦書き）](https://github.com/yo4e/YomPUB/blob/main/samples/vertical/book.md)：ルビ、表紙、挿絵、記号のエスケープ。
- [The Small Harbour（横書き）](https://github.com/yo4e/YomPUB/blob/main/samples/horizontal/book.md)：章節、引用、リスト、リンク、明示改行。表紙なし。
- [ضوء الميناء（RTL混在）](https://github.com/yo4e/YomPUB/blob/main/samples/rtl/book.md)：アラビア語の中の英語・ヘブライ語・数字・URL。母語話者による校閲済み教材ではありません。
- [三冊の確認観点](https://github.com/yo4e/YomPUB/blob/main/samples/README.md)。画像も使う場合は各サンプルのフォルダ全体が必要です。

## 現在の範囲

使える入口は、単一の `book.md` とローカル画像を読む試用ビューア、原稿の構文解析、CLI 検証です。本文編集は外部のテキストエディタで行います。

EPUB/PDF 出力、ZIP の読込・書出し、統合エディタ、脚注・表・数式・キャプション等の拡張は、この試作の機能として案内していません。[既知制限と未検証の範囲](https://github.com/yo4e/YomPUB/blob/main/docs/VALIDATION.md#既知の制限)を確認してください。

この Wiki の対象は「原稿を書き、読み、記法を引く」手引きです。別予定の **埋め込み利用の最小実証**は本作業に含めず、埋め込み機能が完成・検証済みとも扱いません。

## 根拠と更新

2026-10-22 に [main の c7dd13e](https://github.com/yo4e/YomPUB/tree/c7dd13efbb2351d89b3c67442ef49add2a65fb5e) の README、規範案、三冊のサンプル、parser・画像検証・CLI・ビューア実装を照合しました。各ページの参照リンクは、原則として更新される main を指します。仕様や実装の変更時は、正本を先に確認して手引きの例と案内を見直します。

- [README（起動方法・実装の入口）](https://github.com/yo4e/YomPUB#readme)
- [検証記録と制限](https://github.com/yo4e/YomPUB/blob/main/docs/VALIDATION.md)
- [今後の検証ゲート](https://github.com/yo4e/YomPUB/blob/main/ROADMAP.md)
