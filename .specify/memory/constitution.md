<!--
Sync Impact Report
- Version change: template (unversioned) → 1.0.0
- Modified principles:
  - [PRINCIPLE_1_NAME] → I. UI Architecture & Component Design
  - [PRINCIPLE_2_NAME] → II. User Experience & Visual Consistency
  - [PRINCIPLE_3_NAME] → III. Accessibility (a11y) (NON-NEGOTIABLE)
  - [PRINCIPLE_4_NAME] → IV. Code Quality & User-Centric Testing
- Added sections:
  - Frontend Standards & Technical Constraints
  - Specification, Planning & Task Workflow Gates
- Removed sections:
  - [PRINCIPLE_5_NAME] placeholder slot (consolidated into the 4 mandated core principles)
- Templates requiring updates:
  - ✅ updated: .specify/templates/plan-template.md
  - ✅ updated: .specify/templates/spec-template.md
  - ✅ updated: .specify/templates/tasks-template.md
  - ✅ updated: AGENTS.md
- Follow-up TODOs: None
-->

# Tech Mids Website Constitution

## Core Principles

### I. UI Architecture & Component Design

- **Component Modularity**: The user interface MUST be decomposed into small,
  single-responsibility, reusable UI components. Presentation components MUST remain
  pure and strictly decoupled from data-fetching, side effects, or state management logic.
- **Simplicity First (YAGNI)**: Implementations MUST use native browser APIs, semantic
  HTML, and lightweight CSS before introducing heavy external UI component libraries or
  complex state managers. Every third-party UI or state library MUST be justified in the
  implementation plan's `Complexity Tracking` table.
- **Responsive Mobile-First Layout**: Every view MUST render cleanly across mobile,
  tablet, and desktop viewports using relative units (`rem`, `em`, `%`, viewport units)
  and modern CSS layout primitives (Flexbox and CSS Grid).

*Rationale*: Pure, modular components paired with native web primitives keep bundle sizes
minimal, isolate rendering from business state, and ensure predictable responsiveness
across all form factors without premature abstraction.

### II. User Experience & Visual Consistency

- **Design Tokens Only**: Components MUST NOT hardcode magic hex colors, pixel spacing,
  arbitrary font sizes, or ad-hoc z-indices/shadows. All visual styling MUST consume
  centralized CSS custom properties or theme tokens.
- **Explicit UI States**: Every interactive or asynchronous view MUST explicitly design
  for and render loading, empty, error, and success states. Users MUST NEVER encounter an
  unhandled blank screen or silent failure.
- **Instant Feedback**: All user actions—including button clicks, form submissions, and
  toggles—MUST provide immediate visual feedback (e.g., disabled states, busy spinners,
  active press states, or optimistic updates).

*Rationale*: Centralized tokens enforce visual consistency and enable effortless theming,
while explicit state coverage and immediate interaction feedback eliminate user confusion
during asynchronous operations.

### III. Accessibility (a11y) (NON-NEGOTIABLE)

- **Semantic HTML & Keyboard Navigation**: Views MUST use semantic HTML elements
  (`<button>`, `<nav>`, `<main>`, `<label>`, `<section>`, etc.) rather than generic
  `<div>` or `<span>` wrappers for structural landmarks and interactive controls. Every
  interactive control MUST be operable via keyboard alone with visible focus indicators.
- **ARIA & Contrast**: All UI surfaces MUST satisfy WCAG 2.1 AA color contrast ratios
  (minimum 4.5:1 for normal text and 3:1 for large text and UI components). All icons,
  form inputs, and media elements MUST carry descriptive `aria-label`, associated
  `<label>`, or `alt` attributes (or `aria-hidden="true"` when strictly decorative).

*Rationale*: Accessibility is a non-negotiable baseline requirement that guarantees equal
access for keyboard and assistive-technology users while improving markup semantics and
automated testability.

### IV. Code Quality & User-Centric Testing

- **Strict Typing**: Strict static typing MUST be enforced across all component props,
  emitted events, data contracts, and state models. Unconstrained `any` types or silent
  type assertions MUST NOT be merged without documented justification.
- **User-Centric Testing**: Automated test suites MUST prioritize component and
  end-to-end tests that verify user-visible behavior—rendering, pointer/keyboard
  interactions, form validation, accessible roles/labels, and UI state transitions—over
  internal implementation details or private component state.

*Rationale*: Strict types catch interface mismatches at compile time, while user-centric
tests validate real workflows and survive internal refactors without brittle false alarms.

## Frontend Standards & Technical Constraints

- **Package & Module Standard**: Repository dependencies MUST be managed with `pnpm` and
  authored as native ES modules (`"type": "module"`).
- **Token Architecture**: Design tokens (color palette, semantic surface/text tokens,
  spacing scale, typography scale, border radii, breakpoints, and focus rings) MUST be
  defined in a centralized stylesheet or theme module before feature components consume
  them.
- **Dependency Discipline**: Adding any runtime UI framework plugin, CSS-in-JS runtime,
  animation library, or global state library requires demonstrating why native HTML/CSS
  and standard component composition are insufficient.

## Specification, Planning & Task Workflow Gates

Every subsequent feature specification (`spec.md`), technical plan (`plan.md`), and task
list (`tasks.md`) MUST enforce all Core Principles through explicit workflow gates:

- **Specification Gate (`/speckit-specify`)**: Every UI feature specification MUST define
  responsive mobile/tablet/desktop expectations, explicit loading/empty/error/success UI
  states, immediate action feedback behaviors, and keyboard/ARIA accessibility criteria.
- **Planning Gate (`/speckit-plan`)**: Every implementation plan MUST pass the
  `Constitution Check` prior to Phase 0 research and again after Phase 1 design,
  confirming pure presentation boundaries, YAGNI dependency choices, centralized token
  usage, WCAG AA compliance, and strict static typing.
- **Task List Gate (`/speckit-tasks`)**: Every generated task list MUST include tasks for
  centralized design tokens and strict type definitions (when new tokens or models are
  introduced), decoupled pure presentation components, all four explicit UI states,
  semantic/ARIA markup, and user-centric component or E2E verification.

## Governance

This Constitution is the foundational governing authority for the Tech Mids Website
project and supersedes conflicting conventions across specifications, implementation
plans, task lists, and pull requests.

- **Amendment Procedure**: Any proposed amendment MUST document the rationale, evaluate
  downstream impacts on active specs and `.specify/templates/*.md` artifacts, and update
  the Constitution and affected templates in the same change set.
- **Versioning Policy**: This document follows Semantic Versioning (`MAJOR.MINOR.PATCH`):
  - `MAJOR`: Backward-incompatible principle removals or governance redefinitions.
  - `MINOR`: Addition of a new principle or section, or materially expanded mandatory
    guidance.
  - `PATCH`: Wording clarifications, formatting refinements, or non-semantic fixes.
- **Compliance Review**: Every specification, technical plan, task breakdown, `/speckit-analyze`
  audit, and code review MUST verify compliance against Principles I–IV. Unjustified
  violations block approval; justified exceptions MUST be recorded in the feature plan's
  `Complexity Tracking` table. Runtime agent guidance is maintained in `AGENTS.md`.

**Version**: 1.0.0 | **Ratified**: 2026-11-26 | **Last Amended**: 2026-11-26
