# nanojson - ドキュメント

最終更新：2026-12-06

> [README](./README.ja.md) に戻る

## 前提条件

- ES2022（クラスのプライベートフィールド `#field`）をサポートするブラウザ（Chrome 90+、Firefox 90+、Safari 15+、Edge 90+ など）
- ブラウザ専用：`window`、`document`、`FileReader`、`fetch`、`confirm()` に依存し、Node.js と SSR はサポートしません
- Node.js 14+（ソースからビルドする場合のみ）

## インストール

### npm

```bash
npm install @pardnchiu/nanojson
```

### CDN（UMD）

```html
<script src="https://cdn.jsdelivr.net/npm/@pardnchiu/nanojson@1.2.3/dist/NanoJSON.js" defer></script>
```

読み込み後はグローバルの `window.JSONEditor` からアクセスします。

### ES Module

```javascript
import { JSONEditor } from "https://cdn.jsdelivr.net/npm/@pardnchiu/nanojson@1.2.3/dist/NanoJSON.esm.js";
```

### ソースからビルド

```bash
git clone https://github.com/pardnchiu/NanoJSON.git
cd NanoJSON
npm install
npm run build:once
```

`dist/NanoJSON.js`（UMD）、`dist/NanoJSON.esm.js`（ESM）、`dist/NanoJSON.debug.js`（非圧縮）が生成されます。`npm run sass:library` は `src/sass/` のスタイルを `dist/NanoJSON.css` にコンパイルします。

## 使い方

### 基本：既存の要素にマウント

```html
<div id="editor" style="position: relative; height: 480px"></div>

<script src="https://cdn.jsdelivr.net/npm/@pardnchiu/nanojson@1.2.3/dist/NanoJSON.js"></script>
<script>
  const editor = new JSONEditor({
    id: "editor",
    json: { name: "NanoJSON", version: "1.2.3" },
  });
</script>
```

`fill` のデフォルトは `true` で、エディターはコンテナいっぱいに絶対配置されるため、コンテナには position と高さを指定してください。内容の高さに合わせてレイアウトしたい場合は `fill: false` を設定します。

スタイルは構築時に自動で注入され、デフォルトでは `https://cdn.jsdelivr.net/npm/@pardnchiu/nanojson@1.1.7/dist/NanoJSON.css` から読み込まれます。別のバージョンや独自のスタイルシートを使う場合は `css` を渡します。

### 基本：`id` を指定しない場合

`id` を指定しないと、エディターは新しい `<section class="pd-json-editor">` を作成しますが、ページには追加しません。`editor.body` はデータ読み込み後に初めて設定されるため、フックの中で追加してください：

```javascript
const editor = new JSONEditor({
  json: { name: "NanoJSON" },
  fill: false,
  when: {
    rendered: () => document.querySelector("#host").appendChild(editor.body),
  },
});
```

### 応用：URL から読み込みエラーを処理する

`getJSON()` は HTTP ステータスが 2xx 以外だと resolve されないため、初期化は読み込み中のまま止まり、どのフックも発火しません。本番環境では自分でデータを取得し、ステータスを確認してからオブジェクトを渡してください：

```javascript
async function mountFromURL(url) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), 10_000);

  try {
    const res = await fetch(url, { signal: controller.signal });
    if (!res.ok) {
      throw new Error(`HTTP ${res.status}`);
    }
    const data = await res.json();

    // ルートレベルの配列は配列として書き戻せないため、ラップする
    const json = Array.isArray(data) ? { items: data } : data;

    return new JSONEditor({ id: "editor", json });
  } catch (err) {
    console.error(`Failed to load: ${err.message}`);
    return new JSONEditor({ id: "editor", json: {} });
  } finally {
    clearTimeout(timer);
  }
}

mountFromURL("https://cdn.jsdelivr.net/npm/@pardnchiu/nanojson@1.2.3/package.json");
```

### 応用：フックで検証と同期を行う

`before*` フックでキャンセルするには `false` を**同期的に**返す必要があります。Promise を返した場合（`async` 関数など）は、常に処理が続行されます。`beforeUpdate` から `false` を返しても `updated` がスキップされるだけで、編集内容はすでにノードに書き込まれており、元に戻りません。

```javascript
const STORAGE_KEY = "nanojson-draft";

function loadDraft() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY) ?? "{}");
  } catch {
    return {};
  }
}

const editor = new JSONEditor({
  id: "editor",
  title: "Draft",
  json: loadDraft(),
  confirmKeyRemove: false,
  button: { import: true, export: true, reset: false },
  when: {
    beforeUpdate: () => {
      // ルートノードに空の key があるあいだは今回の同期をスキップする
      return editor.children.every((node) => node.key !== "");
    },
    updated: () => {
      try {
        localStorage.setItem(STORAGE_KEY, editor.json);
      } catch (err) {
        console.error(`Failed to save: ${err.message}`);
      }
    },
  },
});
```

連続した入力では、入力が止まってから 300ms 後に `beforeUpdate` / `updated` が 1 回だけ発火します。

### 応用：プログラムによる制御

```javascript
const editor = new JSONEditor({
  id: "editor",
  readonly: true,
  json: { mode: "view" },
  when: {
    rendered: async () => {
      await editor.import({ mode: "edit", tags: ["json"] });

      document.querySelector("#unlock").onclick = () => editor.enable();
      document.querySelector("#save").onclick = () => editor.export();
    },
  },
});
```

### 既知の制限

| ケース | 実際の動作 | 推奨 |
|---|---|---|
| ルートレベルの配列（例：`[1, 2]`） | `editor.json` は `"{}"` を返し、`export()` は要素が 1 つの場合のみ `{"0": ...}` を書き出す | 先にオブジェクトでラップする（例：`{ items: [...] }`） |
| 配列の要素が `null`（例：`[null]`） | 空の object ノードになり、キーの下にある場合その要素は `{}` として書き戻される | 渡す前に空文字列に変換するか、その要素を削除する |
| `when.beforeDestroy` / `when.destroyed` | 現在これらを発火させる公開 API はない | これらのフックに依存しない |
| グローバルな副作用 | ライブラリは DOM ビルダーとして `String.prototype` に `_` メソッドを定義する | ページ上の他のコードが同じプロパティを使わないようにする |

## API リファレンス

### エクスポート

| ビルド | 取得方法 |
|---|---|
| UMD（`dist/NanoJSON.js`） | グローバルの `window.JSONEditor` |
| ES Module（`dist/NanoJSON.esm.js`） | `import { JSONEditor } from ".../NanoJSON.esm.js"` |

`JSONEditorNode` と `Lifecycle` はエクスポートされず、ノードには `editor.children` からのみアクセスできます。

### `new JSONEditor(config)`

`config` がオブジェクトでない場合は `Failed to load config.` をログに出力し、使用できないインスタンスを返します。

| パラメーター | 型 | デフォルト | 説明 |
|---|---|---|---|
| `id` | `string` | — | マウント先要素の id。内容は置き換えられる。省略するとページに追加されない `<section>` を作成する |
| `title` | `string` | `""` | `<header>` に表示されるタイトル |
| `description` | `string` | `""` | 説明。`title` と `description` がどちらも空の場合、`<header>` は表示されない |
| `fill` | `boolean` | `true` | `data-fill` を設定する。`true` ではエディターがコンテナいっぱいに絶対配置される |
| `readonly` | `boolean` | `false` | 読み取り専用モードで開始する |
| `collapsed` | `boolean` | `true` | 初期データ、`import()`、`insert()` から作成されたノードの初期折りたたみ状態 |
| `confirmKeyRemove` | `boolean` | `true` | ノード削除前に `confirm()` を表示するかどうか。適用範囲は `collapsed` と同じ |
| `css` | `string` | v1.1.7 CDN スタイルシート | 独自スタイルシートのパス。空または文字列以外の値ではデフォルトが使われる |
| `file` | `File \| string` | — | 初期データソース |
| `json` | `object` | — | 初期データ |
| `path` | `string` | — | URL ソース。`file ?? json ?? path` のうち最初の `null` でないものが使われ、なければ `{}` にフォールバックする |
| `button.import` | `boolean` | `true` | Open ボタンを表示する |
| `button.export` | `boolean` | `true` | Download ボタンを表示する |
| `button.reset` | `boolean` | `true` | Reset ボタンを表示する |
| `when` | `object` | `{}` | ライフサイクルフック。下記を参照 |

ノード内で手動で追加された子（子追加ボタン、または `object` / `array` への切り替え時に自動追加される子）には `collapsed` と `confirmKeyRemove` は適用されません。常に展開された状態で開始し、確認なしで削除されます。

### インスタンスプロパティ

`body`、`editor`、`children` はデータ読み込み後に設定されるため、コンストラクターが返った時点では利用できません。

| メンバー | 型 | 説明 |
|---|---|---|
| `json` | `getter → string` | 現在のデータを 4 スペースのインデントでシリアライズする。key のないルートノードはスキップする |
| `type` | `getter → string` | ルートの型。常に `"object"` |
| `children` | `JSONEditorNode[]` | ルートレベルのノード |
| `body` | `HTMLElement` | エディターのルート要素（`pd-json-editor` クラス付き） |
| `editor` | `HTMLElement` | ノードのコンテナ `<section>` |

### インスタンスメソッド

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `import(data)` | `Promise<void>` | オブジェクト、`File`、URL 文字列からデータを置き換えて再レンダリングする。初回レンダリング完了後は更新フックを発火する |
| `export()` | `void` | `NanoJSON-{timestamp}.json` をダウンロードする。ルートノードが 1 つだけの場合は key がなくても書き出す |
| `reset()` | `void` | `import({})` と同等。ノードは残らない |
| `enable()` | `void` | 読み取り専用モードを解除する |
| `disable()` | `void` | 読み取り専用モードに入る。折りたたみボタンは影響を受けない |
| `render(isUpdate = false)` | `void` | すべてのルートノードを再レンダリングする。`isUpdate` が `true` で初回レンダリングが完了していれば更新フックを発火する |
| `insert()` | `void` | 空のルートレベル string ノードを末尾に追加する。更新フックは発火しない |

### `JSONEditorNode`

| プロパティ | 型 | 説明 |
|---|---|---|
| `id` | `string` | ランダムな 64 文字の文字列。`key-{id}` や `value-{id}` などの DOM id に使われる |
| `key` | `string` | key 名。配列の要素では `""` |
| `type` | `string` | `"string"` / `"number"` / `"boolean"` / `"object"` / `"array"`。`"null"` はインポート時にのみ生じる |
| `value` | `string` | 生の値（コンテナ以外の型） |
| `parent` | `JSONEditor \| JSONEditorNode` | 親ノード |
| `children` | `JSONEditorNode[]` | 子ノード |
| `collapsed` | `boolean` | 現在の折りたたみ状態 |
| `json` | `getter` | このノードの JavaScript の値を再帰的に返す。`number` は `Number()` を通し、`boolean` は `"true"` と比較する |

| メソッド | 説明 |
|---|---|
| `render()` | このノードの DOM を作成して返す |
| `addChild()` | 空の子を末尾に追加し、更新フックを発火する |
| `updateChild()` | このノードの DOM を再構築し、更新フックを発火する |
| `setCollapsed()` | 折りたたみ状態を切り替えて DOM を再構築する。更新フックは発火しない |

### ライフサイクルフック（`when`）

| フック | 発火タイミング | `false` を返してキャンセル |
|---|---|---|
| `beforeRender` | 初回レンダリングの前 | 可 |
| `rendered` | 初回レンダリングの後 | 不可 |
| `beforeUpdate` | 300ms のデバウンス後、`updated` の前 | 可（`updated` をスキップ、編集済みの値は保持） |
| `updated` | 更新の後 | 不可 |
| `beforeDestroy` | 破棄の前（現在は発火しない） | 可 |
| `destroyed` | 破棄の後（現在は発火しない） | 不可 |

更新フックを発火させる操作：key や value の編集、型の切り替え、子の追加・削除、初回レンダリング後の `import()` / `reset()`。

### 型の推定と切り替え

| インポートされた値 | 推定される型 |
|---|---|
| 配列 | `array` |
| オブジェクト、または配列要素の `null` | `object` |
| `boolean` | `boolean` |
| `number` | `number` |
| オブジェクトの値の `null` | `null`。編集するまで `null` として書き戻され、ドロップダウンには `string` と表示される |
| それ以外 | `string` |

| 切り替え先 | 既存の値への影響 |
|---|---|
| `object` / `array` | `value` をクリアする。子がなければ 1 つ追加する |
| `number` | 既存の文字列に `parseFloat` を実行し、失敗時はクリアする。`children` は保持する |
| `string` / `boolean` | `value` と `children` の両方をクリアする |

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
