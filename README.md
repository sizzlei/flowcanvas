# FlowCanvas

브라우저에서 바로 여는 다이어그램 에디터입니다. 도형을 끌어다 놓고 선으로 이은 뒤, 요청이 어떤 순서로 흘러가는지 **흐름선 애니메이션**으로 재생하고 GIF로 내보낼 수 있습니다.

설치도, 서버도, 외부 의존성도 없습니다. 순수 HTML/CSS/JavaScript라서 오프라인에서도 그대로 동작합니다.

**[▶ 에디터 열기](https://sizzlei.github.io/flowcanvas/)** · [소개 및 가이드](https://sizzlei.github.io/flowcanvas/about.html) · [사용자 가이드(GUIDE.md)](./GUIDE.md)

![FlowCanvas 예시 다이어그램 — 흐름선을 따라 빛이 순서대로 흐릅니다](./assets/preview.svg)

## 빠른 시작

1. [에디터](https://sizzlei.github.io/flowcanvas/)를 엽니다.
2. 왼쪽 위 **도형 아이콘을 캔버스로 드래그**해 노드를 놓습니다.
3. 노드에 마우스를 올리면 나오는 **초록 점**을 다른 노드로 드래그해 연결합니다.
4. 노드나 흐름선을 **더블클릭**(또는 선택 후 `Enter`)해 이름을 붙입니다.
5. **☰ 메뉴**에서 YAML로 저장하거나 PNG·GIF로 내보냅니다.

기능별 자세한 사용법은 [GUIDE.md](./GUIDE.md)에 있고, 에디터의 ☰ 메뉴 → 사용자 가이드에서도 같은 내용을 볼 수 있습니다.

## 기능

### 그리기

- **도형 8종** — 둥근 사각형, 사각형, 스타디움, 마름모, 원, 육각형, 원통(DB), 서브루틴
- **선택** — 클릭, `Shift`+클릭 다중 선택, 빈 곳 드래그로 영역 선택
- **편집** — 복제(`Ctrl/⌘+D`), 복사·붙여넣기, 정렬·균등분배, 20px 격자 스냅, 방향키 이동
- **스타일** — 채움 색, 테두리 색·스타일, 긴 라벨 자동 줄바꿈
- **실행취소/다시실행**과 상황별 **우클릭 메뉴**

### 흐름선

- **연결** — 노드·그룹·컨테이너 사이 모든 조합으로 연결
- **모양** — 실선/점선/굵게, 끝 모양은 화살표/없음/원/X/양방향
- **라우팅** — 곡선/직선 전환, 흐름선별 직각(ㄱ자) 연결, 선 위를 드래그해 만드는 핀포인트(꺾임점), `Shift` 드래그로 45°/90° 각도 잠금
- **자동 분리** — 같은 두 노드 사이의 여러 흐름선은 겹치지 않게 벌려서 그림
- **애니메이션** — 흐름선에 순서 번호를 주면 번호대로 빛이 흐름(같은 번호는 동시 재생)
- **태그** — 흐름선을 태그로 묶어 원하는 것만 표시

### 구성 요소

- **컨테이너** — 노드를 담는 크기 조절 박스. AWS Cloud, Region, VPC, Availability Zone, Public/Private subnet, Security group 프리셋 제공
- **그룹** — 선택한 노드를 제목 있는 박스로 묶어 함께 이동
- **메모** — 색상 스티커 노트, 폭 조절 시 문구 자동 정렬
- **보드 탭** — 여러 다이어그램을 탭으로 나눠 관리

### 아이콘과 이미지

- **AWS 아키텍처 아이콘 836종** 내장, 분류별 탐색과 한글 검색(예: `스토리지`, `데이터베이스`)
- 직접 가진 SVG/PNG 가져오기, 이미지 붙여넣기·드래그&드롭

### 내보내기

| 형식 | 용도 |
| --- | --- |
| PNG | 문서·위키에 넣는 정적 이미지 |
| 애니메이션 GIF | 어디서나 재생되는 흐름 애니메이션(무한 반복) |
| 애니메이션 WebM | 고화질 영상(반복 횟수 지정) |
| YAML | 다시 열어 편집할 수 있는 프로젝트 파일 |

### 그 외

- 다크/라이트 배경 전환(라벨 글씨 색 자동 대비)
- 태블릿 터치 조작(한 손가락 조작, 두 손가락 이동·확대, 길게 눌러 메뉴)

## 단축키

| 동작 | 단축키 |
| --- | --- |
| 실행취소 | `Ctrl/⌘ + Z` |
| 다시실행 | `Ctrl/⌘ + Shift + Z` 또는 `Ctrl/⌘ + Y` |
| 선택 삭제 | `Delete` / `Backspace` |
| 곡선/직선 전환 | `Ctrl/⌘ + E` |
| 화면 맞춤 | `F` |
| 파일 저장 | `Ctrl/⌘ + S` |
| 파일 열기 | `Ctrl/⌘ + O` |
| 선택 해제 | `Esc` |
| 이름·라벨 편집 | `Enter` 또는 더블클릭 |
| 복제 | `Ctrl/⌘ + D` |
| 복사 / 붙여넣기 | `Ctrl/⌘ + C` / `Ctrl/⌘ + V` |
| 미세 이동 / 크게 이동 | 방향키 / `Shift` + 방향키 |
| 화면 이동 | `Space` + 드래그 |

실행취소부터 선택 해제까지 위 8개는 ☰ 메뉴 → 단축키 설정에서 바꿀 수 있습니다.

## 저장과 공유

FlowCanvas는 서버가 없는 클라이언트 앱입니다. 작업 내용은 각자의 브라우저에만 저장됩니다.

- **자동 저장** — 변경할 때마다 모든 보드가 브라우저 `localStorage`에 저장되어 다시 열면 복원됩니다.
- **파일** — ☰ 메뉴 → 저장으로 현재 보드를 `.yaml`로 내보내고, 열기로 새 탭에 불러옵니다. 예전 `.json` 파일도 열립니다. Chrome·Edge에서는 저장 위치를 고르는 대화상자가 열리고, 그 외 브라우저는 다운로드 폴더에 저장됩니다.
- **공유** — YAML 파일을 전달하면 상대가 그대로 열어 편집할 수 있습니다. 브라우저 데이터를 지우면 자동 저장본도 사라지므로, 보관할 작업은 파일로 저장해 두세요.

| `localStorage` 키 | 내용 |
| --- | --- |
| `flowcanvas.workspace` | 모든 보드와 현재 탭 |
| `flowcanvas.icons` | 가져온 내 아이콘 |
| `flowcanvas.settings` | 단축키 설정 등 |
| `flowcanvas.diagram` | 예전 단일 보드 저장본(첫 실행 시 자동 이전) |

## 직접 실행·배포하기

빌드 과정이 없는 정적 사이트입니다.

```bash
git clone https://github.com/sizzlei/flowcanvas.git
# flowcanvas/index.html 을 브라우저로 엽니다
```

자체 호스팅하려면 파일을 정적 웹 서버에 그대로 올리면 됩니다. GitHub Pages라면 레포를 포크한 뒤 **Settings → Pages → Deploy from a branch**에서 `main` / `/ (root)`를 지정하세요.

## Confluence 연동

`confluence-forge/`에 Confluence Cloud용 Forge 매크로가 들어 있습니다. 페이지 본문에는 다이어그램 이미지가 보이고, 매크로를 편집하면 전체 에디터가 열립니다. 다이어그램은 페이지 첨부파일(YAML + PNG)로 저장됩니다.

설치와 배포 방법은 [confluence-forge/README.md](./confluence-forge/README.md)를 참고하세요. 이 래퍼는 아직 실제 Forge 환경에서 검증되지 않았으므로, 첫 배포 때 해당 문서의 확인 항목을 점검해야 합니다.

## 프로젝트 구조

```
flowcanvas/
├── index.html          # 에디터 (툴바, 캔버스, 모달)
├── about.html          # 소개 및 가이드 페이지
├── styles.css          # 스타일 (:root의 CSS 변수로 테마 관리)
├── app.js              # 에디터 로직 — 상단 주석에 섹션 지도
├── gif.js              # GIF 인코더
├── guide.js            # 인앱 가이드 데이터 (GUIDE.md에서 생성)
├── aws-icons.js        # AWS 아이콘 번들 (icon/에서 생성)
├── GUIDE.md            # 사용자 가이드 원본
├── assets/             # README·소개 페이지용 이미지
├── icon/               # AWS 아이콘 원본 SVG
├── tools/              # guide.js · aws-icons.js 생성 스크립트
└── confluence-forge/   # Confluence Cloud용 Forge 매크로 (선택)
```

## 개발

에디터 자체는 의존성이 없어 `app.js`·`styles.css`를 고치고 새로고침하면 됩니다. 생성 파일 두 개만 Node.js 스크립트로 다시 만듭니다.

| 무엇을 고쳤나 | 실행할 명령 | 갱신되는 파일 |
| --- | --- | --- |
| `GUIDE.md` | `node tools/build-guide.mjs` | `guide.js` (인앱 가이드와 소개 페이지의 가이드 섹션) |
| `icon/` 아래 SVG·PNG | `node tools/build-aws-icons.mjs` | `aws-icons.js` |

`guide.js`와 `aws-icons.js`는 직접 수정하지 마세요.

## 라이선스

소스 코드는 [MIT License](./LICENSE)로 배포됩니다. 이슈와 풀 리퀘스트를 환영합니다.

`icon/`과 `aws-icons.js`에 포함된 AWS 아키텍처 아이콘은 Amazon Web Services의 자산이며 MIT 라이선스 대상이 아닙니다. 사용 조건은 [AWS 아키텍처 아이콘 안내](https://aws.amazon.com/architecture/icons/)를 따릅니다.
