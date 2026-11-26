# Agent Guidance

All specifications, implementation plans, task lists, and code changes MUST strictly adhere to the governing rules in `.specify/memory/constitution.md`:

1. **UI Architecture & Component Design**: Small, single-responsibility, pure presentation components decoupled from state/data-fetching; native browser APIs, semantic HTML, and lightweight CSS first (YAGNI); mobile-first responsive layouts using relative units and Flexbox/Grid.
2. **User Experience & Visual Consistency**: Centralized CSS custom properties / theme tokens only (no hardcoded hex, pixel spacing, or font sizes); explicit loading, empty, error, and success UI states (no blank screens); immediate visual feedback on all user actions.
3. **Accessibility (a11y)**: Semantic HTML (`<button>`, `<nav>`, `<main>`, `<label>`), full keyboard navigation with visible focus indicators, WCAG 2.1 AA contrast ratios, and descriptive `aria-label` or `alt` attributes on icons, inputs, and media.
4. **Code Quality & User-Centric Testing**: Strict static typing for all props, events, and state models; component and E2E tests focused on user-visible behavior rather than internal implementation details.

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->
