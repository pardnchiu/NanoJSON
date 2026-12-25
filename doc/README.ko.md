최종 업데이트: 2026-12-06

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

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
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://nanojson.pardn.io/ko/">문서</a>
</p>

***

> 트리 편집, 노드별 타입 전환, 라이프사이클 훅을 갖춘 의존성 없는 순수 JavaScript 비주얼 JSON 편집기

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `npm install @pardnchiu/nanojson` · [문서](./doc.ko.md)

- **의존성 없는 트리 편집** — 순수 JavaScript와 네이티브 DOM API로 만든 비주얼 JSON 트리 편집기로, 프론트엔드 프레임워크 없이 어떤 페이지에도 삽입할 수 있습니다.
- **노드별 타입 전환** — 각 노드는 string / number / boolean / object / array 사이를 즉시 전환하며, 트리 전체가 아니라 자신의 하위 트리만 다시 구성합니다.
- **취소 가능한 라이프사이클 훅** — `beforeRender`에서 `false`를 반환하면 첫 렌더링을 막고, `beforeUpdate`에서 반환하면 `updated`를 건너뜁니다(편집한 값은 유지됩니다). 연속 입력은 300ms 디바운스를 거쳐 한 번의 업데이트로 합쳐집니다.
- **세 가지 데이터 소스와 내장 파일 동작** — 초기 데이터는 JavaScript 객체, File 객체, URL에서 가져오며, Open, Download, Reset 버튼이 내장되어 있습니다.
- **런타임 읽기 전용 전환** — `enable()` / `disable()`로 언제든 읽기 전용 모드를 전환할 수 있으며, 읽기 전용 상태에서도 노드를 펼치고 접을 수 있습니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    A[소스: Object / File / URL] --> B[getJSON]
    B --> C[JSONEditor]
    C --> D[JSONEditorNode 트리]
    D --> E[DOM 렌더러]
    C --> F[라이프사이클 훅]
    D --> F
    C --> G[json / export 출력]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)에 따라 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnchiu/NanoJSON/issues/new) to share an idea.

<a href="https://github.com/pardnchiu/NanoJSON/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnchiu/NanoJSON&cache_bust=2026-10-04" alt="nanojson contributors" />
</a>

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
