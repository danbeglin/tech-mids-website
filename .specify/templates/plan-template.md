# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [e.g., TypeScript 5.x (strict mode), HTML5, CSS3 or NEEDS CLARIFICATION]

**Primary Dependencies**: [e.g., Minimal UI runtime, native browser APIs, CSS custom properties — justify external UI/state libraries per YAGNI or NEEDS CLARIFICATION]

**Storage**: [if applicable, e.g., Browser localStorage/sessionStorage, REST/GraphQL API, static assets, or N/A]

**Testing**: [e.g., Vitest + Testing Library, Playwright E2E (user-centric behavior tests) or NEEDS CLARIFICATION]

**Target Platform**: [e.g., Modern evergreen browsers across mobile, tablet, and desktop viewports]

**Project Type**: [e.g., frontend-web-app / static-web-site / design-system or NEEDS CLARIFICATION]

**Performance Goals**: [domain-specific, e.g., 60 fps interactions, minimal JS bundle, fast Core Web Vitals or NEEDS CLARIFICATION]

**Constraints**: [e.g., WCAG 2.1 AA contrast & keyboard navigation, centralized design tokens only, mobile-first Flexbox/Grid layout]

**Scale/Scope**: [domain-specific, e.g., number of views, reusable pure UI components, interactive flows or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [ ] **I. UI Architecture & Component Design**: Presentation components are small, single-responsibility, pure, and decoupled from data-fetching/state; native browser APIs and semantic HTML are used first (YAGNI); layouts are mobile-first using relative units and Flexbox/Grid.
- [ ] **II. User Experience & Visual Consistency**: All colors, spacing, and typography reference centralized CSS variables/theme tokens (zero hardcoded magic values); loading, empty, error, and success states are explicitly designed; every user action provides instant visual feedback.
- [ ] **III. Accessibility (a11y) (NON-NEGOTIABLE)**: Semantic HTML landmarks/controls (`<button>`, `<nav>`, `<main>`, `<label>`) are used; full keyboard navigation and visible focus rings are specified; WCAG 2.1 AA contrast ratios and descriptive `aria-label`/`alt` attributes are enforced.
- [ ] **IV. Code Quality & User-Centric Testing**: Strict static typing covers all component props, events, and state models; planned component and E2E tests verify user-visible behavior rather than internal implementation details.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Single frontend project (DEFAULT)
src/
├── components/          # Pure, reusable single-responsibility UI components
├── pages/               # View containers / route-level composition
├── state/               # Decoupled state & data-fetching logic (if needed)
├── styles/              # Centralized CSS custom properties / theme tokens
└── types/               # Strict static type definitions for props, events & models

tests/
├── components/          # User-centric component behavior tests
└── e2e/                 # End-to-end user journey, responsive & a11y tests

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
