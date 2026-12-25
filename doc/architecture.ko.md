# nanojson - 아키텍처

최종 업데이트: 2026-12-06

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    A[소스: Object / File / URL] --> B[getJSON]
    B --> C[JSONEditor]
    C -->|jsonToChildren| D[JSONEditorNode 트리]
    D --> E[DOM 렌더러]
    E --> F[createElement: String.prototype._]
    C --> G[Lifecycle]
    D --> G
    E --> G
    C --> H[json getter / export 다운로드]
    D --> H
```

## 모듈: JSONEditor

루트 컨트롤러입니다. 설정과 스타일을 불러오고, 데이터를 노드 트리로 변환하고, DOM을 마운트하며, 공개 가져오기·내보내기·읽기 전용 메서드를 제공합니다.

```mermaid
graph TB
    subgraph JSONEditor
        CTOR[constructor] --> CSS[loadCSS]
        CTOR --> INIT[#init async]
        INIT --> LC[Lifecycle 생성]
        INIT --> LOAD[getJSON: file ?? json ?? path]
        LOAD --> J2C[#jsonToChildren]
        INIT --> MOUNT[마운트: id 요소 또는 새 section]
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
    RENDER -->|isUpdate이고 초기화 완료| Life[Lifecycle.update]
```

## 모듈: JSONEditorNode

재귀적인 노드입니다. key / type / value / children을 보유하고, 자신의 DOM을 만들어 캐시하며, 자신의 하위 트리만 교체합니다.

```mermaid
graph TB
    subgraph JSONEditorNode
        R[render] --> C[#create]
        C --> DOM[#dom 캐시]
        UC[updateChild] --> C
        UC --> U[#update]
        SC[setCollapsed] --> C
        AC[addChild] --> ADD[#add]
        ADD --> U
        REM[#remove] --> U
        J[json getter] --> JS[#json 재귀]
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

## 모듈: DOM 렌더러

`src/function/`에 있는 상태 없는 함수들로, 단일 노드의 각 컨트롤을 만듭니다.

```mermaid
graph LR
    subgraph Renderers
        CE[createElement: String.prototype._]
        KI[keyInput: key textarea / 배열 인덱스]
        TS[typeSelect: 타입 드롭다운]
        VI[valueInput: textarea / boolean 드롭다운]
        BC[buttonToCollapseNode: 접기 버튼]
        BA[buttonToAddSubNode: 자식 컨테이너와 추가 버튼]
        RK[randomKey: 64자 id]
        GT[getType: 타입 추론]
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

## 모듈: Lifecycle

6개의 훅을 관리합니다. `before*` 훅은 동기적으로 `false`를 반환하면 취소되며, 업데이트는 300ms 디바운스로 병합됩니다.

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

## 데이터 흐름

### 초기화

```mermaid
sequenceDiagram
    participant App as 애플리케이션
    participant E as JSONEditor
    participant G as getJSON
    participant N as JSONEditorNode
    participant L as Lifecycle
    App->>E: new JSONEditor(config)
    E->>E: loadCSS(css)
    E-->>App: 인스턴스 반환 (body는 아직 할당되지 않음)
    E->>L: Lifecycle(when) 생성
    E->>G: getJSON(file ?? json ?? path)
    G-->>E: 데이터 (실패 시 {}, HTTP가 2xx가 아니면 resolve되지 않음)
    E->>N: #jsonToChildren이 노드 트리를 구성
    E->>E: DOM 마운트, 노드가 없으면 insert()
    E->>L: render(callback)
    L->>App: beforeRender()
    L->>E: callback: render()와 읽기 전용 적용
    E->>N: render()가 DOM을 구성
    L->>App: rendered()
```

### 편집 업데이트

```mermaid
sequenceDiagram
    participant U as 사용자
    participant V as valueInput / keyInput
    participant N as JSONEditorNode
    participant L as Lifecycle
    participant App as 애플리케이션
    U->>V: 입력
    V->>N: key / value 업데이트
    V->>L: update()
    L->>L: clearTimeout 후 300ms 타이머 재시작
    U->>V: 계속 입력
    V->>L: update()
    L->>L: 타이머 재시작
    Note over L: 입력이 멈추고 300ms 후
    L->>App: beforeUpdate()
    L->>App: updated()
    App->>App: editor.json 읽기
```

## 상태 머신

### 업데이트 디바운스

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Pending: update()
    Pending --> Pending: update() (300ms 재시작)
    Pending --> BeforeUpdate: 타이머 만료
    BeforeUpdate --> Idle: false 반환
    BeforeUpdate --> Updated: 그 외 반환값
    Updated --> Idle: updated()
```

### 노드 타입 전환

```mermaid
stateDiagram-v2
    state "string / boolean" as Scalar
    state "number" as Number
    state "object / array" as Container
    [*] --> Scalar
    Scalar --> Scalar: value와 children 비우기
    Scalar --> Number: parseFloat, 실패 시 비우기
    Scalar --> Container: value 비우기, 자식이 없으면 하나 추가
    Number --> Scalar: value와 children 비우기
    Number --> Container: value 비우기, 기존 자식 유지 또는 하나 추가
    Container --> Container: children 유지
    Container --> Number: children 유지
    Container --> Scalar: value와 children 비우기
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
