最終更新：2026-12-06

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

***

<p align="center">
<strong>A LIGHTWEIGHT VISUAL JSON EDITOR BUILT WITH PURE JAVASCRIPT</strong>
</p>

<p align="center">
<a href="https://www.npmjs.com/package/@pardnchiu/nanojson"><img src="https://img.shields.io/npm/v/@pardnchiu/nanojson?include_prereleases&style=for-the-badge" alt="npm"></a>
<a href="https://www.jsdelivr.com/package/npm/@pardnchiu/nanojson"><img src="https://img.shields.io/jsdelivr/npm/hm/@pardnchiu/nanojson?include_prereleases&style=for-the-badge" alt="Downloads"></a>
<a href="https://www.npmjs.com/package/@pardnchiu/nanojson"><img src="https://img.shields.io/npm/l/@pardnchiu/nanojson?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://nanojson.pardn.io/ja/">ドキュメント</a>
</p>

***

> ツリー編集、ノードごとの型切り替え、ライフサイクルフックを備えた、依存関係ゼロの素の JavaScript 製ビジュアル JSON エディター

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `npm install @pardnchiu/nanojson` · [ドキュメント](./doc.ja.md)

- **依存関係ゼロのツリー編集** — 純粋な JavaScript とネイティブ DOM API で構築されたビジュアル JSON ツリーエディターで、フロントエンドフレームワークなしで任意のページに埋め込めます。
- **ノードごとの型切り替え** — 各ノードは string / number / boolean / object / array をその場で切り替えられ、ツリー全体ではなく自身のサブツリーだけを再構築します。
- **キャンセル可能なライフサイクルフック** — `beforeRender` から `false` を返すと初回レンダリングを止められ、`beforeUpdate` から返すと `updated` をスキップします（編集済みの値は保持されます）。連続した入力は 300ms のデバウンスで 1 回の更新にまとめられます。
- **3 種類のデータソースと組み込みファイル操作** — 初期データは JavaScript オブジェクト、File オブジェクト、URL から読み込め、Open・Download・Reset ボタンを標準で備えています。
- **実行時の読み取り専用切り替え** — `enable()` / `disable()` でいつでも読み取り専用モードを切り替えられ、読み取り専用中もノードの展開と折りたたみは行えます。

## アーキテクチャ

> [アーキテクチャ全体](./architecture.ja.md)

```mermaid
graph TB
    A[ソース: Object / File / URL] --> B[getJSON]
    B --> C[JSONEditor]
    C --> D[JSONEditorNode ツリー]
    D --> E[DOM レンダラー]
    C --> F[ライフサイクルフック]
    D --> F
    C --> G[json / export 出力]
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) のもとで公開されています。

## Author

Just [open an issue](https://github.com/pardnchiu/NanoJSON/issues/new) to share an idea.

<a href="https://github.com/pardnchiu/NanoJSON/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnchiu/NanoJSON&cache_bust=2026-10-04" alt="nanojson contributors" />
</a>

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
