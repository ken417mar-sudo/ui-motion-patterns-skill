---
name: ui-motion-patterns
description: Apply lightweight, reusable CSS/JavaScript UI motion patterns to web interfaces. Use when adding or refining interaction animations for landing pages, dashboards, static HTML, React/Vue apps, or design-to-code work, especially for tab transitions, modal open/close, card hover/resize, button state swaps, notification badges, menu/dropdown reveal, page panel transitions, number/text/icon swaps, and `prefers-reduced-motion` safe motion.
---

# UI Motion Patterns

## Core Rule

Use motion as product feedback, not decoration. Keep animations short, transform/opacity based, reversible, and scoped to the component being changed.

Do not copy third-party snippets from unlicensed inspiration repos. Recreate the pattern with original CSS/JS, project naming conventions, and the existing visual system.

## Workflow

1. Inspect existing CSS/JS structure before editing.
2. Identify the interaction type: tab/page switch, modal, dropdown, card, button state, badge, text/icon/number swap.
3. Choose the smallest pattern from `references/patterns.md`.
4. Integrate using the project’s class names and design tokens.
5. Add `@media (prefers-reduced-motion: reduce)` handling.
6. Verify both opening and closing states, keyboard/escape behavior when relevant, and no layout shift.

## Motion Defaults

- Use `transform`, `opacity`, and `filter` when possible.
- Avoid animating `height`, `left`, `top`, `width`, or box shadows unless the visual requirement justifies it.
- Prefer durations:
  - Micro feedback: `120ms-180ms`
  - Buttons/cards/tabs: `180ms-240ms`
  - Modals/panels/pages: `220ms-320ms`
- Prefer easing:
  - Standard: `cubic-bezier(0.22, 1, 0.36, 1)`
  - Fast close: `cubic-bezier(0.4, 0, 1, 1)`
  - Gentle open: `cubic-bezier(0.16, 1, 0.3, 1)`

## Integration Guidance

For static HTML pages, add CSS classes and small vanilla JS state toggles. Do not introduce a build step or animation dependency for simple motion.

For React/Vue apps, keep animation state local to the component. Use existing libraries only when the app already depends on them or the interaction is complex enough to justify it.

For design-matching work, preserve Figma dimensions, color, radius, typography, and layout first. Motion should not change the resting screenshot.

## What To Load

Read `references/patterns.md` when choosing or implementing a pattern. It contains compact original recipes for common UI transitions.
