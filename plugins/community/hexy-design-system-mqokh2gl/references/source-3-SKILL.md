---
name: hexy-design-system
description: Use the source-backed Hexy mobile WebView design system extracted from mod-o/hexy for Korean matching, signup, meeting, and chat product UI.
user-invocable: true
---

# Hexy Design System Skill

## What is inside

This package contains the reusable Open Design system for Hexy:

- `README.md` for package overview, source evidence, preview manifest, and reuse workflow.
- `DESIGN.md` for canonical product, visual, layout, component, motion, voice, and anti-pattern rules.
- `colors_and_type.css` for source-backed tokens and reusable component utility classes.
- `preview/` for focused review cards.
- `ui_kits/app/` for a runnable React/Babel mobile app kit.
- `source_examples/` for original source-backed component patterns.
- `assets/`, `build/`, and `fonts/` for preserved source assets when available. The current package preserves profile and onboarding PNG files under `assets/`; `build/` and `fonts/` currently contain provenance notes because no runtime build icons or font files were captured.
- `context/github/mod-o-hexy.md` and `context/github/mod-o-hexy/files/` for the intake evidence snapshots.

## Source context

The design system is based on `https://github.com/mod-o/hexy.git`, read via local `git-clone` through the bounded GitHub intake command. The source frontend is a React/Vite mobile WebView app with signup, AI-style onboarding, verification, login, meeting scheduling, meeting list, chat, review, and app bridge surfaces.

Important source evidence:

- `context/github/mod-o-hexy/files/src/styles/globals.css`
- `context/github/mod-o-hexy/files/guide/HEXY_STYLE_GUIDE.md`
- `context/github/mod-o-hexy/files/guide/HEXY_REACT_COMPONENTS.md`
- `context/github/mod-o-hexy/files/src/App.tsx`
- `context/github/mod-o-hexy/files/src/pages/Chat/ChatRoom.tsx`
- `context/github/mod-o-hexy/files/src/components/ui/Card/TicketCard.tsx`
- `context/github/mod-o-hexy/files/src/components/navigation/FloatingMenuBar.tsx`
- `context/github/mod-o-hexy/files/src/components/forms/FormStyles.css`

## When to use this skill

Use this skill when creating or reviewing Hexy-branded or Hexy-adjacent product UI, especially:

- Korean mobile WebView app screens.
- Chat-style signup or onboarding flows.
- Profile, screening, verification, schedule, location, meeting, and review surfaces.
- Matching ticket cards and meeting list states.
- Pre-meeting chat, composer, and safe-area mobile shells.
- Design-system previews or UI kits that should preserve the Hexy source visual language.

Do not use this skill for unrelated desktop dashboards, generic SaaS marketing, or broad visual experiments unless the user explicitly wants Hexy visual adaptation.

## How to use

1. Read `README.md` for source context and the exact preview manifest.
2. Read `DESIGN.md` for the canonical rules and anti-patterns.
3. Load `colors_and_type.css` before writing any artifact CSS.
4. Inspect the focused cards under `preview/` to confirm colors, type, spacing, components, chat/tickets, and brand asset provenance.
5. For product screens, open `ui_kits/app/index.html` and `ui_kits/app/components/` before composing new UI.
6. When implementation detail matters, inspect `source_examples/` first, then the original snapshots under `context/github/mod-o-hexy/files/`.
7. Check `assets/`, `build/`, and `fonts/` for preserved source files. Use `assets/*.png` when a profile or onboarding visual is appropriate. If `build/` or `fonts/` only contain README notes, do not invent runtime icons or local font files.

## Design system highlights

- Mobile-first WebView contract: app content is capped at about 430px and centered on neutral grey chrome.
- Primary visual identity: deep teal `#264A50`, soft teal `#ECF4F5`, white surfaces, restrained grey text and borders.
- Typography: Pretendard with Korean-friendly compact type scale; 14px body and 18-24px mobile headings are the main working range.
- Interaction model: one-question-at-a-time onboarding, real form controls, selected chips, disabled states, key CTAs, bottom sheets, progress indicators, chat bubbles, and meeting ticket cards.
- Motion: small fade/slide entrances, 150-200ms control transitions, 300ms pill navigation indicator, reduced-motion support.
- Voice: Korean, direct, reassuring, and lightly conversational; privacy-sensitive topics should stay calm and non-playful.
