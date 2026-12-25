# nanojson - アーキテクチャ

最終更新：2026-12-06

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    A[ソース: Object / File / URL] --> B[getJSON]
    B --> C[JSONEditor]
    C -->|jsonToChildren| D[JSONEditorNode ツリー]
    D --> E[DOM レンダラー]
    E --> F[createElement: String.prototype._]
    C --> G[Lifecycle]
    D --> G
    E --> G
    C --> H[json getter / export ダウンロード]
    D --> H
```

## モジュール：JSONEditor

ルートコントローラーです。設定とスタイルを読み込み、データをノードツリーに変換し、DOM をマウントして、公開のインポート・エクスポート・読み取り専用メソッドを提供します。

```mermaid
graph TB
    subgraph JSONEditor
        CTOR[constructor] --> CSS[loadCSS]
        CTOR --> INIT[#init async]
        INIT --> LC[Lifecycle を作成]
        INIT --> LOAD[getJSON: file ?? json ?? path]
        LOAD --> J2C[#jsonToChildren]
        INIT --> MOUNT[マウント: id の要素または新しい section]
        MOUNT --> FOOT[footer: Add / Open / Download / Reset]
        INIT --> RENDER[render]
        IMPORT[import] --> LOAD
        IMPORT --> RENDER
        RESET[reset] --> IMPORT
        INSERT[insert] --> RENDER
        JSON[json getter]
        EXPORT[export]
        RO[enable / disable]
    end
    Config[config] --> CTOR
    J2C --> Node[JSONEditorNode]
    RENDER --> Node
    RENDER -->|isUpdate かつ初期化済み| Life[Lifecycle.update]
```

## モジュール：JSONEditorNode

再帰的なノードです。key / type / value / children を保持し、自身の DOM を構築してキャッシュし、自身のサブツリーだけを差し替えます。

```mermaid
graph TB
    subgraph JSONEditorNode
        R[render] --> C[#create]
        C --> DOM[#dom キャッシュ]
        UC[updateChild] --> C
        UC --> U[#update]
        SC[setCollapsed] --> C
        AC[addChild] --> ADD[#add]
        ADD --> U
        REM[#remove] --> U
        J[json getter] --> JS[#json 再帰]
    end
    C --> Col[buttonToCollapseNode]
    C --> Key[keyInput]
    C --> Type[typeSelect]
    C --> Val[valueInput]
    C --> Sub[buttonToAddSubNode]
    U --> Life[Lifecycle.update]
    Col --> SC
    Sub --> ADD
    Type --> UC
```

## モジュール：DOM レンダラー

`src/function/` にあるステートレスな関数群で、1 つのノードの各コントロールを構築します。

```mermaid
graph LR
    subgraph Renderers
        CE[createElement: String.prototype._]
        KI[keyInput: key の textarea / 配列インデックス]
        TS[typeSelect: 型のドロップダウン]
        VI[valueInput: textarea / boolean ドロップダウン]
        BC[buttonToCollapseNode: 折りたたみボタン]
        BA[buttonToAddSubNode: 子コンテナと追加ボタン]
        RK[randomKey: 64 文字の id]
        GT[getType: 型の推定]
    end
    KI --> CE
    TS --> CE
    VI --> CE
    BC --> CE
    BA --> CE
    KI -->|input| Life[Lifecycle.update]
    VI -->|input / change| Life
    TS -->|change| Node[node.updateChild]
```

## モジュール：Lifecycle

6 つのフックを管理します。`before*` フックは同期的に `false` を返すとキャンセルし、更新は 300ms のデバウンスでまとめられます。

```mermaid
classDiagram
    class Lifecycle {
        -beforeRenderCallback
        -renderedCallback
        -beforeUpdateCallback
        -updatedCallback
        -beforeDestroyCallback
        -destroyedCallback
        -updateTimer
        +render(cb)
        +update(cb)
        +destroy(cb)
    }
    class JSONEditor {
        +children
        +body
        +editor
        +json
        +type
        +import(data)
        +export()
        +reset()
        +enable()
        +disable()
        +render(isUpdate)
        +insert()
    }
    class JSONEditorNode {
        +id
        +key
        +type
        +value
        +parent
        +children
        +collapsed
        +json
        +render()
        +addChild()
        +updateChild()
        +setCollapsed()
    }
    JSONEditor "1" *-- "1" Lifecycle
    JSONEditor "1" o-- "*" JSONEditorNode
    JSONEditorNode "1" o-- "*" JSONEditorNode
    JSONEditorNode --> Lifecycle
```

## データフロー

### 初期化

```mermaid
sequenceDiagram
    participant App as アプリケーション
    participant E as JSONEditor
    participant G as getJSON
    participant N as JSONEditorNode
    participant L as Lifecycle
    App->>E: new JSONEditor(config)
    E->>E: loadCSS(css)
    E-->>App: インスタンスを返す（body はまだ未設定）
    E->>L: Lifecycle(when) を作成
    E->>G: getJSON(file ?? json ?? path)
    G-->>E: データ（失敗時は {}、HTTP が 2xx 以外だと resolve されない）
    E->>N: #jsonToChildren がノードツリーを構築
    E->>E: DOM をマウント、ノードがなければ insert()
    E->>L: render(callback)
    L->>App: beforeRender()
    L->>E: callback: render() と読み取り専用の適用
    E->>N: render() が DOM を構築
    L->>App: rendered()
```

### 編集による更新

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant V as valueInput / keyInput
    participant N as JSONEditorNode
    participant L as Lifecycle
    participant App as アプリケーション
    U->>V: 入力
    V->>N: key / value を更新
    V->>L: update()
    L->>L: clearTimeout して 300ms タイマーを再始動
    U->>V: 入力を続ける
    V->>L: update()
    L->>L: タイマーを再始動
    Note over L: 入力停止から 300ms 後
    L->>App: beforeUpdate()
    L->>App: updated()
    App->>App: editor.json を読み取る
```

## 状態遷移

### 更新のデバウンス

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Pending: update()
    Pending --> Pending: update()（300ms を再始動）
    Pending --> BeforeUpdate: タイマー満了
    BeforeUpdate --> Idle: false を返す
    BeforeUpdate --> Updated: それ以外の戻り値
    Updated --> Idle: updated()
```

### ノードの型切り替え

```mermaid
stateDiagram-v2
    state "string / boolean" as Scalar
    state "number" as Number
    state "object / array" as Container
    [*] --> Scalar
    Scalar --> Scalar: value と children をクリア
    Scalar --> Number: parseFloat、失敗時はクリア
    Scalar --> Container: value をクリア、子がなければ 1 つ追加
    Number --> Scalar: value と children をクリア
    Number --> Container: value をクリア、既存の子を保持するか 1 つ追加
    Container --> Container: children を保持
    Container --> Number: children を保持
    Container --> Scalar: value と children をクリア
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
