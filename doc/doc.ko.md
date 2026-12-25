# nanojson - 문서

최종 업데이트: 2026-12-06

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- ES2022(클래스 private 필드 `#field`)를 지원하는 브라우저(Chrome 90+, Firefox 90+, Safari 15+, Edge 90+ 등)
- 브라우저 전용: `window`, `document`, `FileReader`, `fetch`, `confirm()`에 의존하며 Node.js와 SSR은 지원하지 않습니다
- Node.js 14+(소스에서 빌드할 때만 필요)

## 설치

### npm

```bash
npm install @pardnchiu/nanojson
```

### CDN (UMD)

```html
<script src="https://cdn.jsdelivr.net/npm/@pardnchiu/nanojson@1.2.3/dist/NanoJSON.js" defer></script>
```

로드한 뒤 전역 `window.JSONEditor`로 접근합니다.

### ES Module

```javascript
import { JSONEditor } from "https://cdn.jsdelivr.net/npm/@pardnchiu/nanojson@1.2.3/dist/NanoJSON.esm.js";
```

### 소스에서 빌드

```bash
git clone https://github.com/pardnchiu/NanoJSON.git
cd NanoJSON
npm install
npm run build:once
```

`dist/NanoJSON.js`(UMD), `dist/NanoJSON.esm.js`(ESM), `dist/NanoJSON.debug.js`(비압축)가 생성됩니다. `npm run sass:library`는 `src/sass/`의 스타일을 `dist/NanoJSON.css`로 컴파일합니다.

## 사용법

### 기본: 기존 요소에 마운트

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

`fill`의 기본값은 `true`이므로 편집기는 컨테이너를 가득 채우도록 절대 위치로 배치됩니다. 컨테이너에 position과 높이를 지정하세요. 내용 높이에 맞춰 배치하려면 `fill: false`를 설정합니다.

스타일은 생성 시 자동으로 주입되며, 기본적으로 `https://cdn.jsdelivr.net/npm/@pardnchiu/nanojson@1.1.7/dist/NanoJSON.css`에서 불러옵니다. 다른 버전이나 사용자 정의 스타일시트를 쓰려면 `css`를 전달합니다.

### 기본: `id` 없이 사용

`id`가 없으면 편집기는 새 `<section class="pd-json-editor">`를 만들지만 페이지에 붙이지는 않습니다. `editor.body`는 데이터 로드가 끝난 뒤에야 할당되므로 훅 안에서 붙이세요:

```javascript
const editor = new JSONEditor({
  json: { name: "NanoJSON" },
  fill: false,
  when: {
    rendered: () => document.querySelector("#host").appendChild(editor.body),
  },
});
```

### 고급: URL에서 불러오고 오류 처리하기

`getJSON()`은 HTTP 상태가 2xx가 아니면 resolve되지 않으므로 초기화가 로딩 단계에서 멈추고 어떤 훅도 실행되지 않습니다. 프로덕션에서는 데이터를 직접 가져와 상태를 확인한 뒤 객체를 전달하세요:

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

    // 루트 레벨 배열은 배열로 다시 기록할 수 없으므로 감싼다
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

### 고급: 훅으로 검증과 동기화하기

`before*` 훅으로 취소하려면 `false`를 **동기적으로** 반환해야 합니다. Promise를 반환하면(`async` 함수 등) 동작은 항상 그대로 진행됩니다. `beforeUpdate`에서 `false`를 반환하면 `updated`만 건너뛰며, 편집 내용은 이미 노드에 기록되어 되돌려지지 않습니다.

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
      // 루트 노드 중 key가 비어 있는 것이 있으면 이번 동기화를 건너뛴다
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

연속 입력 시 `beforeUpdate` / `updated`는 입력이 멈추고 300ms 뒤에 한 번만 실행됩니다.

### 고급: 프로그래밍 방식 제어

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

### 알려진 제한 사항

| 경우 | 실제 동작 | 권장 사항 |
|---|---|---|
| 루트 레벨 배열(예: `[1, 2]`) | `editor.json`은 `"{}"`를 반환하고, `export()`는 요소가 하나일 때만 `{"0": ...}`를 기록 | 먼저 객체로 감싸기(예: `{ items: [...] }`) |
| 배열 항목이 `null`(예: `[null]`) | 빈 object 노드가 되며, 키 아래에 있으면 해당 항목은 `{}`로 다시 기록됨 | 전달하기 전에 빈 문자열로 바꾸거나 해당 항목을 제거 |
| `when.beforeDestroy` / `when.destroyed` | 현재 이를 실행하는 공개 API가 없음 | 이 훅에 의존하지 않기 |
| 전역 부작용 | 라이브러리가 DOM 빌더로 `String.prototype`에 `_` 메서드를 정의 | 페이지의 다른 코드가 같은 속성을 쓰지 않도록 하기 |

## API 레퍼런스

### 내보내기

| 빌드 | 가져오는 방법 |
|---|---|
| UMD (`dist/NanoJSON.js`) | 전역 `window.JSONEditor` |
| ES Module (`dist/NanoJSON.esm.js`) | `import { JSONEditor } from ".../NanoJSON.esm.js"` |

`JSONEditorNode`와 `Lifecycle`은 내보내지 않으며, 노드는 `editor.children`을 통해서만 접근할 수 있습니다.

### `new JSONEditor(config)`

`config`가 객체가 아니면 `Failed to load config.`를 로그에 남기고 사용할 수 없는 인스턴스를 반환합니다.

| 매개변수 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `id` | `string` | — | 마운트할 요소의 id로, 내용이 교체됨. 생략하면 페이지에 붙지 않은 `<section>`을 생성 |
| `title` | `string` | `""` | `<header>`에 표시되는 제목 |
| `description` | `string` | `""` | 설명. `title`과 `description`이 모두 비어 있으면 `<header>`를 렌더링하지 않음 |
| `fill` | `boolean` | `true` | `data-fill`을 설정. `true`이면 편집기가 컨테이너를 가득 채우도록 절대 위치로 배치됨 |
| `readonly` | `boolean` | `false` | 읽기 전용 모드로 시작 |
| `collapsed` | `boolean` | `true` | 초기 데이터, `import()`, `insert()`로 생성된 노드의 초기 접힘 상태 |
| `confirmKeyRemove` | `boolean` | `true` | 노드를 삭제하기 전에 `confirm()`을 표시할지 여부. 적용 범위는 `collapsed`와 같음 |
| `css` | `string` | v1.1.7 CDN 스타일시트 | 사용자 정의 스타일시트 경로. 비어 있거나 문자열이 아닌 값이면 기본값을 사용 |
| `file` | `File \| string` | — | 초기 데이터 소스 |
| `json` | `object` | — | 초기 데이터 |
| `path` | `string` | — | URL 소스. `file ?? json ?? path` 중 처음으로 `null`이 아닌 값을 사용하고, 없으면 `{}`로 대체 |
| `button.import` | `boolean` | `true` | Open 버튼 표시 |
| `button.export` | `boolean` | `true` | Download 버튼 표시 |
| `button.reset` | `boolean` | `true` | Reset 버튼 표시 |
| `when` | `object` | `{}` | 라이프사이클 훅, 아래 참조 |

노드 안에서 수동으로 추가한 자식(자식 추가 버튼, 또는 `object` / `array`로 전환할 때 자동으로 추가되는 자식)에는 `collapsed`와 `confirmKeyRemove`가 적용되지 않습니다. 항상 펼쳐진 상태로 시작하며 확인 없이 삭제됩니다.

### 인스턴스 속성

`body`, `editor`, `children`은 데이터 로드 후에 할당되므로 생성자가 반환된 시점에는 사용할 수 없습니다.

| 멤버 | 타입 | 설명 |
|---|---|---|
| `json` | `getter → string` | 현재 데이터를 4칸 들여쓰기로 직렬화하며, key가 없는 루트 노드는 건너뜀 |
| `type` | `getter → string` | 루트 타입, 항상 `"object"` |
| `children` | `JSONEditorNode[]` | 루트 레벨 노드 |
| `body` | `HTMLElement` | 편집기 루트 요소(`pd-json-editor` 클래스 포함) |
| `editor` | `HTMLElement` | 노드 컨테이너 `<section>` |

### 인스턴스 메서드

| 메서드 | 반환값 | 설명 |
|---|---|---|
| `import(data)` | `Promise<void>` | 객체, `File`, URL 문자열로 데이터를 교체하고 다시 렌더링. 첫 렌더링이 끝난 뒤에는 업데이트 훅을 실행 |
| `export()` | `void` | `NanoJSON-{timestamp}.json`을 다운로드. 루트 노드가 하나뿐이면 key가 없어도 기록 |
| `reset()` | `void` | `import({})`와 동일하며 노드가 남지 않음 |
| `enable()` | `void` | 읽기 전용 모드 해제 |
| `disable()` | `void` | 읽기 전용 모드 진입. 접기 버튼은 영향을 받지 않음 |
| `render(isUpdate = false)` | `void` | 모든 루트 노드를 다시 렌더링. `isUpdate`가 `true`이고 첫 렌더링이 끝났으면 업데이트 훅을 실행 |
| `insert()` | `void` | 빈 루트 레벨 string 노드를 끝에 추가하며 업데이트 훅은 실행하지 않음 |

### `JSONEditorNode`

| 속성 | 타입 | 설명 |
|---|---|---|
| `id` | `string` | 무작위 64자 문자열로, `key-{id}`, `value-{id}` 같은 DOM id에 사용 |
| `key` | `string` | key 이름. 배열 항목은 `""` |
| `type` | `string` | `"string"` / `"number"` / `"boolean"` / `"object"` / `"array"`. `"null"`은 가져오기에서만 생김 |
| `value` | `string` | 원시 값(컨테이너가 아닌 타입) |
| `parent` | `JSONEditor \| JSONEditorNode` | 부모 노드 |
| `children` | `JSONEditorNode[]` | 자식 노드 |
| `collapsed` | `boolean` | 현재 접힘 상태 |
| `json` | `getter` | 이 노드의 JavaScript 값을 재귀적으로 반환. `number`는 `Number()`를 거치고, `boolean`은 `"true"`와 비교 |

| 메서드 | 설명 |
|---|---|
| `render()` | 이 노드의 DOM을 생성해 반환 |
| `addChild()` | 빈 자식을 끝에 추가하고 업데이트 훅을 실행 |
| `updateChild()` | 이 노드의 DOM을 다시 구성하고 업데이트 훅을 실행 |
| `setCollapsed()` | 접힘 상태를 전환하고 DOM을 다시 구성하며 업데이트 훅은 실행하지 않음 |

### 라이프사이클 훅 (`when`)

| 훅 | 실행 시점 | `false` 반환으로 취소 |
|---|---|---|
| `beforeRender` | 첫 렌더링 전 | 예 |
| `rendered` | 첫 렌더링 후 | 아니요 |
| `beforeUpdate` | 300ms 디바운스 후, `updated` 전 | 예(`updated`를 건너뜀, 편집한 값은 유지) |
| `updated` | 업데이트 후 | 아니요 |
| `beforeDestroy` | 파기 전(현재 실행되지 않음) | 예 |
| `destroyed` | 파기 후(현재 실행되지 않음) | 아니요 |

업데이트 훅을 실행하는 동작: key나 value 편집, 타입 전환, 자식 추가 또는 삭제, 첫 렌더링 이후의 `import()` / `reset()`.

### 타입 추론과 전환

| 가져온 값 | 추론된 타입 |
|---|---|
| 배열 | `array` |
| 객체, 또는 배열 항목의 `null` | `object` |
| `boolean` | `boolean` |
| `number` | `number` |
| 객체 값의 `null` | `null`. 편집하기 전까지 `null`로 다시 기록되고, 드롭다운에는 `string`으로 표시됨 |
| 그 외 | `string` |

| 전환 대상 | 기존 값에 대한 영향 |
|---|---|
| `object` / `array` | `value`를 비움. 자식이 없으면 하나 추가 |
| `number` | 기존 문자열에 `parseFloat`를 실행하고 실패하면 비움. `children`은 유지 |
| `string` / `boolean` | `value`와 `children`을 모두 비움 |

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
