---

description: "Task list template for feature implementation"
---

# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Per Constitution Principle IV (User-Centric Testing), prioritize component and end-to-end tests that verify user-visible behavior (rendering, pointer/keyboard interactions, form validation, accessible queries, and loading/empty/error/success UI states) over internal implementation details.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story while strictly upholding the Tech Mids Website Constitution.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single frontend project**: `src/components/`, `src/pages/`, `src/state/`, `src/styles/`, `src/types/`, `tests/components/`, `tests/e2e/` at repository root
- **Web app**: `backend/src/`, `frontend/src/`
- Paths shown below assume a single frontend project — adjust based on `plan.md` structure

<!--
  ============================================================================
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.

  The /speckit-tasks command MUST replace these with actual tasks based on:
  - User stories from spec.md (with their priorities P1, P2, P3...)
  - Feature requirements and Constitution Check gates from plan.md
  - Entities and strict static type models from data-model.md
  - Contracts/interfaces from contracts/

  Every story MUST enforce:
  1. Pure, modular single-responsibility UI components decoupled from state/data
     + mobile-first responsive Flexbox/Grid layouts with relative units
  2. Centralized CSS variables/theme tokens only + explicit loading, empty,
     error, and success UI states + instant visual action feedback
  3. Semantic HTML (<button>, <nav>, <main>, <label>), keyboard navigation with
     visible focus indicators, WCAG AA contrast, and aria-label/alt attributes
  4. Strict static typing + user-centric component and E2E behavior tests

  DO NOT keep these sample tasks in the generated tasks.md file.
  ============================================================================
-->

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization, strict typing, and test runner configuration

- [ ] T001 Create frontend project directory structure per implementation plan
- [ ] T002 Initialize `pnpm` project dependencies with strict TypeScript configuration (`tsconfig.json`)
- [ ] T003 [P] Configure linting, formatting, and user-centric component/E2E testing tools

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core design tokens, strict shared types, and semantic shell that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [ ] T004 Define centralized CSS custom properties / theme tokens (colors with WCAG AA contrast, relative spacing/typography scales, breakpoints, focus rings) in `src/styles/tokens.css`
- [ ] T005 [P] Create shared strict TypeScript models, prop contracts, and UI state types (`idle | loading | empty | error | success`) in `src/types/index.ts`
- [ ] T006 [P] Build reusable pure feedback primitives (loading indicator, empty state, error banner, accessible button with busy/disabled state) in `src/components/ui/`
- [ ] T007 Implement mobile-first semantic page shell (`<header>`, `<nav>`, `<main>`, `<footer>`) with keyboard skip-link and visible focus styles in `src/components/layout/`

**Checkpoint**: Foundation ready — user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - [Title] (Priority: P1) 🎯 MVP

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own across mobile/desktop, keyboard, and UI states]

### User-Centric Tests for User Story 1

> **NOTE: Write user-visible behavior tests FIRST and ensure they FAIL before implementation**

- [ ] T008 [P] [US1] Component test verifying rendering, loading/empty/error/success states, instant click/submit feedback, and accessible labels/keyboard focus in `tests/components/[ComponentName].test.tsx`
- [ ] T009 [P] [US1] End-to-end user journey and mobile/desktop viewport test in `tests/e2e/[story1].spec.ts`

### Implementation for User Story 1

- [ ] T010 [P] [US1] Define strict TypeScript props, event payloads, and state models for Story 1 in `src/types/[story1].ts`
- [ ] T011 [P] [US1] Build pure, single-responsibility presentation component(s) using semantic HTML, `aria-label`/`alt` attributes, and centralized CSS tokens in `src/components/[feature]/[ComponentName].tsx`
- [ ] T012 [US1] Implement decoupled state/data logic handling loading, empty, error, and success transitions in `src/state/[story1].ts` (depends on T010)
- [ ] T013 [US1] Compose Story 1 view with mobile-first Flexbox/Grid responsive layout and instant user action feedback in `src/pages/[Story1Page].tsx` (depends on T011, T012)

**Checkpoint**: At this point, User Story 1 should be fully functional, accessible, responsive, and independently testable

---

## Phase 4: User Story 2 - [Title] (Priority: P2)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### User-Centric Tests for User Story 2

- [ ] T014 [P] [US2] Component behavior, form validation, and keyboard interaction test in `tests/components/[Component2].test.tsx`
- [ ] T015 [P] [US2] End-to-end user journey test in `tests/e2e/[story2].spec.ts`

### Implementation for User Story 2

- [ ] T016 [P] [US2] Define strict TypeScript interfaces and event types in `src/types/[story2].ts`
- [ ] T017 [P] [US2] Build pure presentation component(s) with token-based mobile-first styling and explicit UI states in `src/components/[feature]/[Component2].tsx`
- [ ] T018 [US2] Implement decoupled state/validation logic in `src/state/[story2].ts`
- [ ] T019 [US2] Wire Story 2 into page view with immediate feedback and keyboard focus management in `src/pages/[Story2Page].tsx`

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - [Title] (Priority: P3)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### User-Centric Tests for User Story 3

- [ ] T020 [P] [US3] Component behavior and UI state transition test in `tests/components/[Component3].test.tsx`
- [ ] T021 [P] [US3] End-to-end user journey test in `tests/e2e/[story3].spec.ts`

### Implementation for User Story 3

- [ ] T022 [P] [US3] Define strict TypeScript models and prop types in `src/types/[story3].ts`
- [ ] T023 [P] [US3] Build pure presentation component(s) using design tokens and semantic HTML in `src/components/[feature]/[Component3].tsx`
- [ ] T024 [US3] Implement decoupled state/data logic and view integration in `src/pages/[Story3Page].tsx`

**Checkpoint**: All user stories should now be independently functional

---

[Add more user story phases as needed, following the same pattern]

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Constitution compliance verification and cross-story refinements

- [ ] TXXX [P] Audit styles to verify zero hardcoded hex values, pixel spacing, or font sizes outside centralized design tokens
- [ ] TXXX [P] Verify WCAG 2.1 AA color contrast, semantic HTML landmarks, `aria-label`/`alt` coverage, and full keyboard navigation across mobile, tablet, and desktop viewports
- [ ] TXXX Verify strict static type-check (`tsc --noEmit`) and full user-centric component/E2E test suite pass
- [ ] TXXX Run `quickstart.md` validation and bundle simplicity review

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion — BLOCKS all user stories (establishes design tokens, shared strict types, and semantic layout shell)
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) — No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) — May reuse pure UI primitives but remains independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) — May integrate with US1/US2 but remains independently testable

### Within Each User Story

- User-centric tests MUST be written first and FAIL before implementation
- Strict TypeScript prop/state contracts before state and view wiring
- Pure presentation components and decoupled state modules can be built in parallel once types are defined
- Explicit loading, empty, error, and success states plus instant feedback verified before closing the story

### Parallel Opportunities

- All Setup tasks marked `[P]` can run in parallel
- All Foundational tasks marked `[P]` can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- Component and E2E behavior tests marked `[P]` can run in parallel
- Pure presentation components in separate files marked `[P]` can be developed in parallel

---

## Parallel Example: User Story 1

```bash
# Launch user-centric behavior tests for User Story 1 together:
Task: "Component test in tests/components/[ComponentName].test.tsx"
Task: "End-to-end user journey test in tests/e2e/[story1].spec.ts"

# Launch strict types and pure UI component work in parallel:
Task: "Define strict TypeScript props and state models in src/types/[story1].ts"
Task: "Build pure presentation component in src/components/[feature]/[ComponentName].tsx"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (design tokens, strict shared types, semantic layout)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Verify User Story 1 independently across mobile/tablet/desktop viewports, keyboard navigation, and loading/empty/error/success states
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Token, type, and a11y foundation ready
2. Add User Story 1 → Test user-visible behavior independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test user-visible behavior independently → Deploy/Demo
4. Add User Story 3 → Test user-visible behavior independently → Deploy/Demo
5. Each story adds value without breaking previous stories

---

## Notes

- `[P]` tasks = different files, no dependencies
- `[Story]` label maps task to specific user story for traceability
- Keep presentation components pure and decoupled from data-fetching/state logic
- Never hardcode colors, pixel spacing, or font sizes — always consume centralized tokens
- Verify user-centric tests fail before implementing
- Commit after each task or logical group
