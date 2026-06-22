# Hexy Design System

> Category: Custom
> Surface: mobile web / WebView
> Source: `https://github.com/mod-o/hexy.git`
> Evidence: `context/github/mod-o-hexy.md` and `context/github/mod-o-hexy/files/`

Hexy is a Korean mobile-first matchmaking product. The captured React/Vite
frontend includes signup, AI-style onboarding, verification, review, meeting
scheduling, meeting list, and pre-meeting chat surfaces. This design system
extracts the visual and interaction rules from the local git-clone evidence and
turns them into reusable Open Design package assets.

## Product Context and Source Evidence

The source app is a mobile WebView product rather than a broad desktop web app.
`src/App.tsx` routes include `/signup`, `/meeting`, `/home`, `/simsa`,
`/chat`, `/meeting/review`, `/verification`, `/login`, `/ai-intro`, and
`/ai-chat`. The app bridge guide documents Flutter WebView token exchange and
user-info events, so screens should be designed as app surfaces with safe-area
handling and native-shell constraints.

Primary evidence files:

- Product routes: `context/github/mod-o-hexy/files/src/App.tsx`
- App/WebView protocol: `context/github/mod-o-hexy/files/guide/app_integration_spec.md`
- Tokens and style guide: `context/github/mod-o-hexy/files/src/styles/globals.css`, `context/github/mod-o-hexy/files/guide/HEXY_STYLE_GUIDE.md`
- Component interfaces: `context/github/mod-o-hexy/files/guide/HEXY_REACT_COMPONENTS.md`
- Signup questions and Korean copy: `context/github/mod-o-hexy/files/guide/signup_questions.md`
- Chat surface: `context/github/mod-o-hexy/files/src/pages/Chat/ChatRoom.tsx`
- Ticket card: `context/github/mod-o-hexy/files/src/components/ui/Card/TicketCard.tsx`
- Floating navigation: `context/github/mod-o-hexy/files/src/components/navigation/FloatingMenuBar.tsx`
- Preserved image assets: `assets/hexy_profile.png`, `assets/intro_1.png`, `assets/intro_2.png`, `assets/intro_3.png`, `assets/partner_profile.png`

## 1. Visual Theme & Atmosphere

Hexy should feel calm, screened, and personal rather than loud or social-feed
like. The product handles private profile, finance, education, family, location,
verification, matching, and chat data, so the interface uses a restrained deep
teal key color, soft grey app chrome, white surfaces, compact Korean typography,
and mobile WebView safe-area spacing.

The default frame is a phone-sized web app centered on a neutral grey body,
with the product root capped around 430px. Screens should read as real app UI:
top app bars, step progress, chat bubbles, option chips, ticket cards, floating
bottom navigation, bottom sheets, and fixed bottom CTAs.

## 2. Color

Source-backed colors come from `src/styles/globals.css`,
`guide/HEXY_STYLE_GUIDE.md`, form styles, chat surfaces, ticket cards, and
navigation CSS.

### Core Tokens

| Token | Hex | OKLCH | Use |
| --- | --- | --- | --- |
| `--color-key` | `#264A50` | `oklch(38.5% 0.043 209.4)` | Primary action, selected state, user chat bubble, progress current/completed |
| `--color-key-bg` | `#ECF4F5` | `oklch(96.1% 0.009 205.9)` | Soft key background, selected chips, info pills |
| `--color-background` | `#FBFBFB` | `oklch(98.8% 0 89.9)` | Product page background |
| `--color-surface` | `#FFFFFF` | `oklch(100% 0 89.9)` | Cards, chat header, sheets, form controls |
| `--color-text-primary` | `#464646` | `oklch(39.4% 0 89.9)` | Main copy |
| `--color-text-secondary` | `#878787` | `oklch(62.3% 0 89.9)` | Labels, helper copy, inactive icon text |
| `--color-text-disabled` | `#9F9F9F` | approximate neutral | Disabled text and inactive CTA |
| `--color-border` | `#CACACA` | `oklch(83.9% 0 89.9)` | Default box border |
| `--color-grey-bg` | `#F6F6F6` | `oklch(97.3% 0 89.9)` | Safe-area chrome, inputs, secondary chips |
| `--color-error` | `#FF958E` | `oklch(78.0% 0.129 24.5)` | Errors and destructive validation |

### Dark Theme

The source defines a dark mode as a recommended token set. Use it for dark
preview, modal, or native-shell variants, not as the main product default.

| Token | Hex | Use |
| --- | --- | --- |
| `--color-key` | `#3D7A84` | Dark primary action |
| `--color-key-bg` | `#1A2E32` | Dark selected background |
| `--color-background` | `#121212` | Dark page background |
| `--color-surface` | `#1E1E1E` | Dark card/sheet surface |
| `--color-text-primary` | `#E1E1E1` | Dark main text |
| `--color-border` | `#3A3A3A` | Dark border |
| `--color-error` | `#FF8A80` | Dark error |

### Status Colors

Ticket card source defines these status roles:

- Confirmed: `#264A50`, background `rgba(38,74,80,0.06)`.
- Pending: `#B07000`, accent `#E6A817`, background `rgba(176,112,0,0.08)`.
- Completed/cancelled/failed: neutral greys with low-contrast backgrounds.
- Success hints in forms may use `#4caf50`, `#e8f5e9`, `#2e7d32`.

## 3. Typography

Primary family is:

```css
font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

No source font file was captured, so package consumers should either provide a
local Pretendard file under `fonts/` or keep the web import in
`colors_and_type.css`.

### Type Scale

| Role | Size | Weight | Line Height | Evidence/use |
| --- | ---: | ---: | ---: | --- |
| Display large | 50px | 900 | 1.2 | Large display specimen from style guide |
| Title large | 25px | 700 | 1.3 | Major title/body emphasis |
| Form title | 24px | 600 | 146% | Signup form header |
| Title medium | 20px | 500 | 1.3 | App bar and main question |
| App bar title | 18px | 600 | 1.3 | `DefaultAppBar` |
| Body medium | 14px | 400 | 1.5 / 146% | Default body, option text, chat |
| Label | 12px | 500-700 | 1.1-1.5 | chips, helper labels, metadata |
| Micro | 10px | 700-800 | 1.1 | ticket status, uppercase labels |

Keep Korean copy compact, conversational, and direct. Use body text at 14px for
mobile content and avoid shrinking functional labels below 11px.

## 4. Spacing

Use the source spacing scale as the base:

- `--spacing-xs: 4px`
- `--spacing-sm: 8px`
- `--spacing-md: 16px`
- `--spacing-lg: 26px`
- `--spacing-xl: 40px`

Important layout constants:

- Product root: `max-width: 430px`, centered on neutral grey body.
- Top app bar: 56px high, 16px horizontal padding.
- Default form section rhythm: 24px top container padding, 32px section gaps.
- Form controls: 12px/16px internal padding, 8px radius.
- Main bottom CTA: 52px height, 34px side margin, 30px bottom padding.
- Floating bottom menu: bottom `40px + env(safe-area-inset-bottom)`, 278px max width.
- Bottom sheet: 20px top/side padding, 40px bottom padding, 80vh max height.

## 5. Layout & Composition

Hexy is mobile-first. Default responsive behavior should preserve the 430px app
contract on desktop instead of expanding all screens into a wide dashboard.
When a desktop preview is needed, show the centered phone app with surrounding
review context; do not stretch mobile patterns across the full viewport.

Core composition patterns:

- White top app bar with centered title and 48px side affordance zones.
- Scrollable middle content with safe-area padding applied per screen.
- Fixed bottom action or composer, with keyboard-visible variants where needed.
- Chat-like signup pages: assistant/user bubbles, typing indicators, option
  grids, and short direct prompts.
- Meeting list cards as ticket-shaped modules with status, destination, date,
  partner, and a right-side action stub.
- Floating pill navigation for the two primary post-login destinations:
  `일정잡기` and `만남 리스트`.

## 6. Components

### Buttons

- `BottomNavBtn`: 52px high, key fill, 10px radius, white text, 16px/500,
  full width minus 68px. Disabled state uses `--color-btn-inactive`.
- `HexyDefaultButton`: full-width key fill for confirmations.
- `HexyDefaultWhiteButton`: white fill, 1px inactive border, 5px radius; hover
  shifts border/text to key color.
- `BinaryBottomNavBtn`: two equal 52px actions with 10px gap; left usually
  white/key outline, right key fill.
- `HexaSmallButton`: 24px high, 3px radius, 12px text for inline utilities.
- `HXTextButton` and `HXUnderlinedTextButton`: low-emphasis secondary actions.

### Inputs and Forms

- Border text field: 0.7px inactive border, 3px radius, 13px text, key focus.
- Line text field: underline only, 18px/500 value text, valid/error helper
  states.
- Option buttons: 8px radius, white surface, 1px grey border; selected state is
  key border plus `#e8f0f1` background and key text.
- Checkbox: 20px square with 4px radius; checked state uses `#EBF2F2` and
  `#3F5F66`.
- Form pages should include stateful selection, validation, character counters,
  and explicit selected summaries when appropriate.

### Navigation and App Shell

- `DefaultAppBar`: 56px white bar, 16px side padding, 18px/600 centered title,
  24px back button.
- `FloatingMenuBar`: translucent deep teal track, white pill indicator,
  blur/backdrop, 300ms custom ease indicator transition.
- `ProgressIndicator`: 24px circles with 2px connectors, key-filled current and
  completed steps.

### Chat and Matching

- User bubbles: key fill, white text, 20px/20px/4px/20px radius.
- Partner bubbles: white fill, dark text, subtle shadow, 20px/20px/20px/4px
  radius, optional 30px avatar.
- Chat composer: white bottom bar, grey 20px-radius input, key send action.
- Ticket cards: white surface, low shadow, perforated mask/notches, top status
  bar, uppercase status label, right action stub, pressed scale feedback.

### Bottom Sheets and Modals

- Overlay: dark translucent scrim.
- Sheet: white, top corners 20px, 65x5 handle, centered 20px/700 title,
  scrollable content, selected rows in key color.

## 7. Motion & Interaction

Default transitions in source range from 150ms to 300ms. Use:

- Buttons: `150ms ease` for color and opacity.
- Form option hover/selected: `200ms ease`.
- Floating nav indicator: `300ms cubic-bezier(0.22, 0.74, 0.24, 1)`.
- Ticket entrance: `400ms cubic-bezier(0.16, 1, 0.3, 1)`.
- Chat bubble/form entrance: slide up 10px with fade, 400ms.
- Respect `prefers-reduced-motion` for navigation and repeated decorative motion.

Interactive surfaces should be real controls: editable inputs, selectable
options, send buttons, tabs/navigation, sheets, progress states, and disabled
states. Do not ship static screenshots of forms or chat.

## 8. Voice & Brand

Hexy copy is Korean, direct, lightly conversational, and reassuring. Signup and
chat prompts ask one personal question at a time and answer in the user's voice.
Functional labels are short: `저장하기`, `확인`, `취소`, `전송`, `신고하기`,
`만남 리스트`, `일정잡기`.

Use warmth through wording and pacing, not decorative graphics. The product
handles sensitive profile and screening data, so avoid exaggerated claims or
playful copy around verification, assets, income, or family background.

## 9. Anti-patterns

- Do not use generic purple gradients, beige AI canvases, emoji icon grids, or
  decorative illustration scenes.
- Do not stretch the mobile app into a wide desktop layout.
- Do not invent logos, icons, metrics, testimonials, or matching success rates.
- Do not replace source-backed Pretendard typography with display novelty fonts.
- Do not remove safe-area handling from app bars, composers, floating nav, or
  fixed bottom CTAs.
- Do not show design-process controls, theme knobs, viewport selectors, or
  generated metadata inside product artifacts.
- Do not use anonymous card grids when the source has concrete modules:
  signup chat, option choices, progress indicator, ticket card, chat room,
  bottom sheet, and floating navigation.

## Provenance

Formalized by Open Design from candidate c0aab541-53ad-43e6-bc8c-518c81085426.
