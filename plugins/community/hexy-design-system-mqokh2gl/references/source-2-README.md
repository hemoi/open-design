# Hexy Design System Package

이 패키지는 `https://github.com/mod-o/hexy.git` 저장소에서 추출한 Hexy 모바일 WebView 디자인 시스템입니다. Open Design의 다른 프로젝트에서 Hexy 스타일의 화면, 프로토타입, 리뷰 카드, 앱 키트를 만들 때 재사용할 수 있도록 문서, 토큰, preview 카드, 원본 컴포넌트 예시, 실행형 UI kit을 함께 제공합니다.

## Product Overview

Hexy는 한국어 기반 모바일 매칭 서비스 프론트엔드입니다. 캡처된 React/Vite 앱은 회원가입, AI 스타일 온보딩, 심사/검증, 로그인, 만남 일정 선택, 지역 선택, 만남 리스트, 만남 전 채팅, 후기 작성, 앱 WebView 브릿지 연동을 포함합니다.

Hexy is a mobile WebView app and matching service. The source product includes signup, onboarding, verification, meeting scheduling, location selection, meeting list, chat, review, login, and app bridge flows, so this package preserves a real product surface rather than a generic generated theme.

## Product Context

핵심 UI 표면은 다음 evidence에서 확인했습니다.

- 제품 라우트와 기능 범위: `context/github/mod-o-hexy/files/src/App.tsx`
- 모바일 WebView/앱 브릿지: `context/github/mod-o-hexy/files/guide/app_integration_spec.md`
- 디자인 토큰과 컴포넌트 규칙: `context/github/mod-o-hexy/files/guide/HEXY_STYLE_GUIDE.md`
- React 컴포넌트 인터페이스: `context/github/mod-o-hexy/files/guide/HEXY_REACT_COMPONENTS.md`
- 회원가입 질문/채팅형 온보딩 카피: `context/github/mod-o-hexy/files/guide/signup_questions.md`
- 채팅방 UI: `context/github/mod-o-hexy/files/src/pages/Chat/ChatRoom.tsx`
- 매칭 티켓 UI: `context/github/mod-o-hexy/files/src/components/ui/Card/TicketCard.tsx`
- 플로팅 하단 네비게이션: `context/github/mod-o-hexy/files/src/components/navigation/FloatingMenuBar.tsx`

소스가 증명하는 제품 능력은 민감한 프로필 정보 수집, 조건 기반 가입 플로우, 심사 상태, 일정/지역 기반 만남 조율, 매칭 티켓, 채팅 가능 시점 제어, 앱 토큰 브릿지입니다. 따라서 이 디자인 시스템은 신뢰감 있는 딥 틸 컬러, 430px 모바일 앱 캔버스, Pretendard 기반 한국어 타이포그래피, 선택형 폼, 채팅 버블, 티켓 카드, 바텀 시트, 고정 하단 CTA를 중심으로 구성됩니다.

## Primary UI Surfaces

- Mobile WebView shell with safe-area app bar and fixed bottom regions.
- Chat-style signup and AI onboarding screens with system/user bubbles.
- Verification, simsa, login, and auth-complete flows.
- Meeting schedule and location selection surfaces.
- Home meeting list with ticket-shaped meeting cards.
- Pre-meeting chat room with partner profile, meeting metadata, composer, and close-state messaging.
- Floating bottom navigation for `일정잡기` and `만남 리스트`.

## Core Capabilities

- Collect structured profile answers across basic info, appearance, education, family, job, assets, location, and personality.
- Persist and resume app authentication through a Flutter WebView bridge.
- Show review/screening state and route approved users into meeting flows.
- Select schedules and preferred meeting regions.
- Represent meeting state as pending, confirmed, completed, cancelled, or failed.
- Gate chat availability around meeting date and let users send messages in a mobile composer.
- Reuse source-backed buttons, fields, progress, bottom sheets, floating nav, chat bubbles, and ticket cards.

## Source Repository

- Repository: `https://github.com/mod-o/hexy.git`
- Intake method: local `git-clone`
- Evidence note: `context/github/mod-o-hexy.md`
- Snapshot root: `context/github/mod-o-hexy/files/`

소스 intake는 지정된 `github-design-context` 절차로 실행되었고, 결과 스냅샷을 근거로 이 패키지를 작성했습니다. GitHub URL 텍스트만으로 색상이나 컴포넌트를 추정하지 않았습니다.

## Package Contents

- `DESIGN.md`: Hexy 디자인 시스템의 canonical rules 문서.
- `colors_and_type.css`: 재사용 가능한 색상, OKLCH alias, 타입, spacing, radius, shadow, 컴포넌트 유틸리티 토큰.
- `SKILL.md`: 미래 에이전트가 이 디자인 시스템을 호출하고 적용할 때 읽는 skill entry.
- `preview/`: 리뷰 가능한 focused HTML cards.
- `ui_kits/app/`: 실행 가능한 React/Babel 기반 앱 UI kit.
- `source_examples/`: 소스 스냅샷에서 복사한 고신호 원본 컴포넌트 예시.
- `assets/`: 소스 이미지 자산 보존 영역. 현재 `hexy_profile.png`, `intro_1.png`, `intro_2.png`, `intro_3.png`, `partner_profile.png`를 보존했습니다.
- `build/`: 런타임/installer 아이콘 보존 영역. 현재 evidence에는 `context/.../files/build/...` 자산이 없어서 placeholder 기록만 둡니다.
- `fonts/`: 폰트 파일 보존 영역. 현재 evidence에는 폰트 파일이 없으며 `colors_and_type.css`는 Pretendard web import와 fallback stack을 사용합니다.

## Preview Manifest

아래 목록은 실제 생성된 `preview/*.html` 카드와 reviewer가 확인할 지점입니다. 파일을 추가/삭제할 때 이 manifest도 반드시 동기화하세요.

| Path | Inspect | Demonstrates |
| --- | --- | --- |
| `preview/colors-primary.html` | Hexy primary, neutral, semantic palette가 source token과 일치하는지 확인 | `--color-key`, `--color-key-bg`, text, border, error, pending/success roles |
| `preview/colors-theme-light.html` | 라이트 테마의 모바일 앱 표면과 선택 상태 확인 | light root tokens, option selected state, key CTA |
| `preview/colors-theme-dark.html` | source dark token의 대비와 dark surface 적용 확인 | `[data-theme="dark"]`, dark key, dark surface, dark border |
| `preview/typography-specimens.html` | Pretendard type scale, 한국어 문장 길이, label/micro hierarchy 확인 | `colors_and_type.css` typography tokens, source style guide type scale |
| `preview/spacing-tokens.html` | 4/8/16/26/40 spacing scale와 430px app rhythm 확인 | spacing tokens, app max width, safe-area aware density |
| `preview/spacing-radius.html` | 3/5/8/10/20/999 radius 사용 범위 확인 | inputs, buttons, sheets, chat bubbles, pill nav |
| `preview/spacing-shadows.html` | 티켓/채팅/플로팅 nav/modal shadow가 과하지 않은지 확인 | `--shadow-card`, `--shadow-chat`, `--shadow-floating`, `--shadow-modal` |
| `preview/components-buttons.html` | 버튼 계층, disabled, binary CTA, small utility button 확인 | BottomNavBtn, HexyDefaultButton, BinaryBottomNavBtn, HexaSmallButton patterns |
| `preview/components-inputs.html` | border input, line input, option chip, selected summary, progress pattern 확인 | FormStyles, Input.css, ProgressIndicator.css evidence |
| `preview/components-chat-and-tickets.html` | 채팅방, composer, 매칭 티켓, status/action stub 확인 | ChatRoom, TicketCard, meeting/date/location/partner modules |
| `preview/brand-assets.html` | 보존된 profile/intro/partner PNG가 실제로 로드되는지 확인 | `assets/hexy_profile.png`, `assets/intro_1.png`, `assets/intro_2.png`, `assets/intro_3.png`, `assets/partner_profile.png`, plus build/font provenance |

## Reuse Workflow

1. 먼저 `DESIGN.md`를 읽어 Hexy의 제품 맥락, layout contract, component rules, anti-patterns를 확인합니다.
2. `colors_and_type.css`를 artifact의 첫 style import 또는 번들 CSS에 연결합니다.
3. 필요한 화면 유형에 맞는 preview card를 열어 토큰과 컴포넌트 사용 예를 확인합니다.
4. 앱 표면을 만들 때 `ui_kits/app/index.html`과 `ui_kits/app/components/`를 참고해 실제 역할 기반 컴포넌트 구조를 유지합니다.
5. 원본 구현 판단이 필요하면 `source_examples/`를 먼저 보고, 그 다음 `context/github/mod-o-hexy/files/` 스냅샷을 확인합니다.
6. 새 산출물은 430px 모바일 WebView contract, safe-area padding, Pretendard, 딥 틸 key action, 실제 입력/선택/채팅 동작을 유지해야 합니다.

## Asset and Font Provenance

Source에서 참조되는 이미지 자산을 확인해 `context/github/mod-o-hexy/files/src/assets/`와 root `assets/`에 byte-for-byte로 보존했습니다.

- `assets/hexy_profile.png` - 1024x1024 profile/app visual asset.
- `assets/intro_1.png` - onboarding/intro visual.
- `assets/intro_2.png` - onboarding/intro visual.
- `assets/intro_3.png` - onboarding/intro visual.
- `assets/partner_profile.png` - chat partner fallback image referenced by `ChatRoom.tsx`.
- `build/README.md` - runtime build asset 부재와 향후 보존 contract.
- `fonts/README.md` - Pretendard source declaration과 향후 font-file binding 지침.

Intake snapshot에는 별도 app icon, tray icon, installer icon, wordmark, font binary가 포함되지 않았습니다. 향후 repository snapshot에 `build/icon.png`, `build/logo.png`, `fonts/*.woff2` 같은 파일이 추가되면 byte-for-byte로 보존하고, `preview/brand-assets.html`, `README.md`, `SKILL.md`, `colors_and_type.css`를 함께 갱신하세요.

## Source Examples

`source_examples/`에는 다음 고신호 예시가 보존되어 있습니다.

- `source_examples/src/pages/Chat/ChatRoom.tsx`
- `source_examples/src/components/ui/Layout/DefaultAppBar.tsx`
- `source_examples/src/components/forms/BasicInfoForm.tsx`
- `source_examples/src/components/forms/AppearanceForm.tsx`
- `source_examples/src/components/forms/AssetForm.tsx`
- `source_examples/src/components/forms/EducationForm.tsx`
- `source_examples/src/pages/AiOnboardingChat/AiOnboardingChat.tsx`
- `source_examples/src/components/ui/Card.TicketCard.tsx`
- `source_examples/src/components/navigation.FloatingMenuBar.tsx`
- `source_examples/src/components/navigation.FloatingMenuBar.css`
- `source_examples/src/components/ProgressIndicator.tsx`
- `source_examples/src/components/ProgressIndicator.css`
- `source_examples/src/components/ui.Button.css`
- `source_examples/src/components/ui.Input.css`

These are intentionally substantive source copies, not filename stubs.
