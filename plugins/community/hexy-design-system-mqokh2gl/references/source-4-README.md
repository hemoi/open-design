# Hexy App UI Kit

이 UI kit은 Hexy source evidence를 바탕으로 구성한 실행 가능한 모바일 WebView 예시입니다. 정적 이미지가 아니라 React, ReactDOM, Babel standalone으로 컴포넌트를 직접 로드하고 `App` 컴포넌트가 실제 화면을 조합합니다.

## Structure

- `index.html`: 실행형 브라우저 entry. `../../colors_and_type.css`를 로드하고, React/ReactDOM/Babel, 각 JSX 컴포넌트를 순서대로 불러온 뒤 `window.App`을 렌더링합니다.
- `components/App.jsx`: 앱 쉘 조합, 만남 선택 상태, 메시지 전송 상태를 관리합니다.
- `components/Sidebar.jsx`: preview/review용 섹션 네비게이션입니다.
- `components/AssistantsList.jsx`: 소스의 만남 리스트/상대 선택 rail을 앱 kit에 맞춘 컴포넌트입니다.
- `components/ChatArea.jsx`: 채팅방 본문 영역입니다.
- `components/MessageBubble.jsx`: 내 메시지와 상대 메시지 버블을 구분합니다.
- `components/InputBar.jsx`: 고정 하단 composer, 입력, Enter 전송, disabled 상태를 다룹니다.

## Component Files

| File | Role | Source basis |
| --- | --- | --- |
| `components/App.jsx` | 전체 앱 쉘, 상태, 선택된 만남, 메시지 전송 | `src/App.tsx`, `ChatRoom.tsx` |
| `components/Sidebar.jsx` | reviewer용 키트 네비게이션 | package review workflow |
| `components/AssistantsList.jsx` | 만남/상대 선택 rail | `HomePlaceholder`, meeting list, ChatRoom metadata |
| `components/ChatArea.jsx` | 스크롤되는 채팅 영역 | `src/pages/Chat/ChatRoom.tsx` |
| `components/MessageBubble.jsx` | 내/상대 버블과 avatar slot | `ChatRoom.tsx` bubble styles |
| `components/InputBar.jsx` | fixed composer and send action | `ChatRoom.tsx` composer |

## Usage Workflow

1. `index.html`을 열어 모바일 WebView 표면을 확인합니다.
2. 새 artifact를 만들 때 먼저 `../../colors_and_type.css`의 토큰을 유지합니다.
3. 채팅/만남/폼 화면은 `App.jsx`의 state 구조와 컴포넌트 역할을 따라 분리합니다.
4. 원본 구현 확인이 필요하면 `source_examples/src/pages/Chat/ChatRoom.tsx`, `source_examples/src/components/ui/Card.TicketCard.tsx`, `source_examples/src/components/navigation.FloatingMenuBar.tsx`를 먼저 확인합니다.

Use this kit to compose new Hexy prototypes: copy the component roles, import `../../colors_and_type.css`, and build product screens from the source-backed chat, rail, composer, and ticket patterns.

## Reuse Workflow

새 Hexy 화면을 만들 때는 이 kit을 화면 구조의 기준으로 사용하세요. `App.jsx`처럼 상태를 상위에서 관리하고, list rail, chat area, message bubble, input bar를 역할별 컴포넌트로 분리합니다. 색상과 타입은 `../../colors_and_type.css`에서 가져오고, 프로필/온보딩 이미지가 필요하면 root `assets/`에 보존된 PNG를 참조합니다. 제품 UI 안에는 preview 전용 섹션 선택기나 디자인 설정 패널을 넣지 않습니다.

## Design Notes

- 앱 표면은 430px 이하 모바일 캔버스에 맞춥니다.
- 상단 status/app bar, 만남 rail, 채팅 영역, composer, floating bottom nav가 하나의 실제 product flow처럼 보여야 합니다.
- 메시지 전송은 실제로 동작합니다. 정적 채팅 mock으로 대체하지 마세요.
- Floating nav는 제품 네비게이션입니다. 디자인 설정이나 preview selector로 쓰지 마세요.
- 색상은 `#264A50` key, `#ECF4F5` soft key, white surface, grey app chrome을 유지합니다.

Colors, typography, spacing, radius, and interaction states come from `colors_and_type.css` and the captured source layout.

## Source Basis

- Chat shell and composer: `context/github/mod-o-hexy/files/src/pages/Chat/ChatRoom.tsx`
- Floating nav: `context/github/mod-o-hexy/files/src/components/navigation/FloatingMenuBar.tsx`
- Ticket module: `context/github/mod-o-hexy/files/src/components/ui/Card/TicketCard.tsx`
- App route/product scope: `context/github/mod-o-hexy/files/src/App.tsx`
- Tokens: `context/github/mod-o-hexy/files/src/styles/globals.css`
