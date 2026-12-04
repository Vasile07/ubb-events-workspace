# T95 - Language selector across authenticated app

<!-- Do NOT rename, remove or reorder the section headings below. -->

## Metadata

- **Task ID:** T95
- **Type:** workflow
- **Owner:** 
- **Requirement(s):** 
- **Use case(s):** 
- **Workflow:** localization
- **Drive doc / ADR:** 
- **Repo(s):** frontend
- **Branch:** T95-authenticated-language-selector
- **PR link(s):** 
- **Tests:** `repos/ubb-events-frontend/cypress/e2e/language-selector.cy.ts`; `npm run build`; full Cypress suite.

## Description

Expose the language selector throughout the authenticated app, not only login/registration. Offer English, Romanian, Hungarian, German; English is default. Show flags with accessible language names; do not rely on flags alone.

## Acceptance criteria

<!-- Proposed detailed criteria based on the validated task list; refine in planning. -->

- [ ] Selector available in authenticated shell
- [ ] Selector is also available on registration alongside the existing login selector
- [ ] four languages available and English default
- [ ] flags plus names/accessibility labels
- [ ] preference persists across navigation/reload as agreed
- [ ] keyboard/screen-reader operable.

## Context

- **Relevant code:** `repos/ubb-events-frontend/src/shared/ui/AppShell.tsx` (authenticated app shell); `repos/ubb-events-frontend/src/App.tsx` (authenticated route composition); `repos/ubb-events-frontend/src/shared/ui/LayoutComponents.tsx` (`AuthLayout` shared by `LoginPage.tsx` and `RegisterPage.tsx`). The frontend currently has no language selector, localization package, or locale implementation.
- **Related completed tasks:** None found in `changes/completed/` for language, translation, or localization.
- **Constraints / assumptions:** Frontend-only workflow; `context/project-context.md` gives React but no frontend test framework for component/unit tests. Cypress is the configured end-to-end test runner. T96 separately covers translating application screens, so T95 is scoped to selector and preference behavior. User confirmed the language preference should persist in `localStorage` across reloads. In the canonical Figma file, `Design System` contains the Language Selector variants (`162:1096`, `162:1215`, `162:1216`, `162:1217`); `Navbar` (`3:30`) places it before the notification button and profile. `Student Screens` Login (`13:10`) shows it in the auth-page top-right, while Create account (`13:62`) has no selector instance; user clarified registration should also show it, likely through the shared auth page container. The frontend source does not yet include the selector on any screen.

## Plan

### Approach

Add one shared React language preference layer and selector component so the same four-option control is rendered by the authenticated `AppShell` and the shared `AuthLayout` used by login and registration. Store a validated locale code in `localStorage`, initialize to English when absent or invalid, and expose the current value/update action through context so navigation and reload preserve the choice. Keep this task focused on selecting and presenting the locale; screen-string translation remains T96. Match the Figma selector variants and placement, while using real buttons/menu semantics, visible language names, flags, and accessible labels.

The shared context is preferred over duplicating storage/listener logic in each header. A native select is a possible accessibility baseline, but the Figma control is a compact trigger with a language menu, so the plan uses a keyboard-operable button/menu with equivalent semantics.

### Steps

1. **UI/state:** Define the supported locale model (`en`, `ro`, `hu`, `de`), storage key, validation/defaulting rules, and a provider/hook that reads from `localStorage`, updates it on selection, and keeps consumers synchronized.
2. **UI:** Build the reusable Language Selector with the Figma flag/code presentation for English, Romanian, Hungarian, and German; expose visible names and localized/English accessible labels, `aria-expanded`, menu roles, focus management, Escape/outside-close behavior, and arrow/Home/End/Enter keyboard operation.
3. **UI:** Wrap the application with the preference provider, render the selector in `AuthLayout` so login and registration share it, and render it in `AppShell` immediately before the notification button/profile link in every authenticated route.
4. **UI styling:** Add only the component/layout styles needed to match the design system and existing responsive header/auth layout; preserve the current screen copy and route behavior for T96.
5. **Verification:** Add Cypress coverage first, run it to capture behavioral red failures, then implement until green and run the affected frontend checks.

### Files to create / modify

- `repos/ubb-events-frontend/src/shared/i18n/LanguagePreference.tsx` (or the project’s established shared-lib location): locale types, localStorage-backed provider/hook, and invalid-value fallback.
- `repos/ubb-events-frontend/src/shared/ui/LanguageSelector.tsx`: reusable selector/menu component and accessible language labels.
- `repos/ubb-events-frontend/src/main.tsx`: mount the preference provider around the routed app.
- `repos/ubb-events-frontend/src/shared/ui/LayoutComponents.tsx`: add the selector to the shared authentication container.
- `repos/ubb-events-frontend/src/shared/ui/AppShell.tsx`: add the selector before notifications/profile.
- `repos/ubb-events-frontend/src/styles/global.css`: selector, menu, focus, and placement styles.
- Existing Cypress spec location under `repos/ubb-events-frontend/cypress/` (or the repository’s configured Cypress location): end-to-end coverage for auth and authenticated shell.

### Tests to write

- **Authenticated shell:** an authenticated route renders one selector before notification/profile, and it remains present while navigating between authenticated routes.
- **Registration/auth container:** the selector is present on both login and registration because both render `AuthLayout`.
- **Four languages/default:** a fresh browser context shows English by default; opening the selector exposes exactly EN/RO/HU/DE with flags and visible names; selecting each option updates the trigger.
- **Persistence:** selecting Romanian, navigating, reloading, and returning to the shell/auth page keeps Romanian; an invalid stored value falls back to English.
- **Accessibility/keyboard:** the trigger has an accessible name, menu/options have readable labels beyond flags, Tab reaches the control, Enter/Space opens it, arrows/Home/End move through options, Enter selects, and Escape closes/restores focus.

### Risks / open questions

- The current codebase has no localization runtime, so this task will persist and expose the selected locale without translating existing copy; T96 must consume the shared preference when translations are implemented.
- Emoji flags render differently by platform. Use them as visual cues alongside text and accessible names; do not make flag glyphs the only language identifier.
- `localStorage` can be unavailable or throw in restricted browser contexts. The provider should fail soft to in-memory English/default behavior while keeping the selector usable.
- Cypress end-to-end specs live in `repos/ubb-events-frontend/cypress/e2e/`.

## Test log

### Red (tests written, expected to fail)

- **Tests:** `cypress/e2e/language-selector.cy.ts` (four Cypress scenarios covering auth screens, authenticated shell placement, four locales/default, persistence, invalid storage, and keyboard operation).
- **Result:** `CYPRESS_CACHE_FOLDER=C:\\Users\\irimi\\AppData\\Local\\Cypress\\Cache npm run cypress:run -- --config baseUrl=http://127.0.0.1:5173 --spec cypress/e2e/language-selector.cy.ts` — 0 passing, 4 failing. All four failed with `Expected to find element: [data-testid=language-selector], but never found it`.
- **Failure reason:** The tests compile and reach the existing login, registration, and authenticated shell, but the planned selector is absent. This is a behavioral failure caused by the missing functionality, not a setup or assertion failure.

### Green (after implementation)

- **Result:** Focused command `CYPRESS_CACHE_FOLDER=C:\\Users\\irimi\\AppData\\Local\\Cypress\\Cache npm run cypress:run -- --config baseUrl=http://127.0.0.1:5173 --spec cypress/e2e/language-selector.cy.ts` passed 4/4. `npm run build` passed (`tsc -b` and Vite production build).
- **Full suite of the affected repo:** Full Cypress run passed 214/217 tests. Three failures outside the T95 spec remained: one in `error-pages.cy.ts` (unknown organization fallback) and two in `organizations-list.cy.ts` (visibility assertions). T95's focused spec passed within the full run.

## Human Corrections

| # | Phase (plan / implementation) | What was wrong | What was changed or rejected | Why |
|---|-------------------------------|----------------|------------------------------|-----|
| 1 | implementation | `LanguagePreference` and `LanguageSelector` were written on the same lines. | Reformatted both files so the code is laid out across separate lines. | The user requested the files be reformatted. |

## Design decisions, alternatives, limitations

- **Decisions:** Added a shared `LanguagePreferenceProvider` with validated `localStorage` persistence and English fallback. The reusable selector is mounted in `AuthLayout` and `AppShell`, with visible language names, flags, menu semantics, focus management, and keyboard navigation. Existing screen copy remains unchanged for T96.
- **Alternatives considered:** A native `<select>` would provide baseline accessibility automatically, but the Figma control is a compact trigger/menu, so the implementation uses an accessible button/menu pattern. Duplicating storage state in each header was avoided by sharing one provider.
- **Limitations:** This task stores and exposes the selected locale but does not translate application strings. Emoji flags can render differently by platform; names and codes remain visible and accessible.

## Status

- [x] Task read and context gathered
- [x] Plan written
- [x] **Gate 1:** plan approved by user
- [x] Tests written and confirmed failing (red)
- [x] Implementation done, tests passing (green)
- [x] Implementation reviewed by user
- [x] **Gate 2:** approved for commit and push
- [x] Committed and pushed
- [ ] PR created
- [ ] PR reviewed
- [ ] **Gate 3:** merged by user
- [ ] Metadata complete (traceability)
- [ ] Moved to `changes/completed/`

