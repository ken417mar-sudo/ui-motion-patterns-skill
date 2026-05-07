# UI Motion Pattern Recipes

These are original recipes inspired by common interaction patterns. Adapt names, selectors, durations, and tokens to the target project.

## 1. Tab Indicator

Use for segmented controls and navigation tabs when the active background should glide instead of repainting abruptly.

```css
.motion-tabs {
  position: relative;
  display: inline-flex;
}
.motion-tab-indicator {
  position: absolute;
  inset-block: 4px;
  left: 0;
  width: var(--motion-tab-width, 0px);
  border-radius: 999px;
  background: var(--color-brand);
  transform: translateX(var(--motion-tab-x, 0px));
  transition:
    transform 220ms cubic-bezier(0.22, 1, 0.36, 1),
    width 220ms cubic-bezier(0.22, 1, 0.36, 1);
  pointer-events: none;
}
@media (prefers-reduced-motion: reduce) {
  .motion-tab-indicator { transition: none !important; }
}
```

JS pattern:

```js
function syncTabIndicator(tabsRoot, activeTab) {
  tabsRoot.style.setProperty('--motion-tab-x', activeTab.offsetLeft + 'px');
  tabsRoot.style.setProperty('--motion-tab-width', activeTab.offsetWidth + 'px');
}
```

## 2. Page/Panel Switch

Use for switching main panels without changing layout. Keep inactive panels out of flow only after animation if necessary.

```css
.motion-panel {
  opacity: 0;
  transform: translateY(10px);
  filter: blur(4px);
  transition:
    opacity 220ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 220ms cubic-bezier(0.22, 1, 0.36, 1),
    filter 220ms cubic-bezier(0.22, 1, 0.36, 1);
}
.motion-panel.is-active {
  opacity: 1;
  transform: translateY(0);
  filter: blur(0);
}
@media (prefers-reduced-motion: reduce) {
  .motion-panel { transition: none !important; transform: none !important; filter: none !important; }
}
```

## 3. Modal Open/Close

Use a three-state flow if the modal must animate out before becoming hidden: closed -> open -> closing -> closed.

```css
.motion-modal-overlay {
  opacity: 0;
  pointer-events: none;
  transition: opacity 180ms cubic-bezier(0.22, 1, 0.36, 1);
}
.motion-modal {
  opacity: 0;
  transform: translateY(8px) scale(.96);
  transition:
    opacity 220ms cubic-bezier(0.16, 1, 0.3, 1),
    transform 220ms cubic-bezier(0.16, 1, 0.3, 1);
}
.motion-modal-overlay.is-open,
.motion-modal-overlay.is-closing {
  pointer-events: auto;
}
.motion-modal-overlay.is-open { opacity: 1; }
.motion-modal-overlay.is-open .motion-modal {
  opacity: 1;
  transform: translateY(0) scale(1);
}
.motion-modal-overlay.is-closing {
  opacity: 0;
  transition-duration: 140ms;
}
.motion-modal-overlay.is-closing .motion-modal {
  opacity: 0;
  transform: translateY(6px) scale(.98);
  transition-duration: 140ms;
}
@media (prefers-reduced-motion: reduce) {
  .motion-modal-overlay, .motion-modal { transition: none !important; transform: none !important; }
}
```

## 4. Button Text Swap

Use when a command changes labels, such as `部署中` -> `打开`.

```css
.motion-text-swap {
  display: inline-grid;
  place-items: center;
}
.motion-text-swap > span {
  grid-area: 1 / 1;
  transition:
    opacity 160ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 160ms cubic-bezier(0.22, 1, 0.36, 1),
    filter 160ms cubic-bezier(0.22, 1, 0.36, 1);
}
.motion-text-swap > span[aria-hidden="true"] {
  opacity: 0;
  transform: translateY(6px);
  filter: blur(3px);
}
```

## 5. Card Hover Lift

Use sparingly on repeated cards. Keep movement small so dense layouts do not feel jumpy.

```css
.motion-card {
  transition:
    transform 180ms cubic-bezier(0.22, 1, 0.36, 1),
    box-shadow 180ms cubic-bezier(0.22, 1, 0.36, 1),
    border-color 180ms ease;
  will-change: transform;
}
.motion-card:hover {
  transform: translateY(-2px);
}
@media (prefers-reduced-motion: reduce) {
  .motion-card { transition: none !important; transform: none !important; }
}
```

## 6. Icon Swap

Use for toggles and status icons.

```css
.motion-icon-stack {
  position: relative;
  display: inline-grid;
  place-items: center;
}
.motion-icon {
  grid-area: 1 / 1;
  transition:
    opacity 180ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 180ms cubic-bezier(0.22, 1, 0.36, 1),
    filter 180ms cubic-bezier(0.22, 1, 0.36, 1);
}
.motion-icon.is-hidden {
  opacity: 0;
  transform: scale(.72);
  filter: blur(4px);
}
```

## 7. Notification Badge Pop

Use for small status dots or counts. Avoid using it for large elements.

```css
@keyframes motion-badge-pop {
  from { transform: translate(8px, -8px) scale(.4); opacity: 0; filter: blur(3px); }
  to { transform: translate(0, 0) scale(1); opacity: 1; filter: blur(0); }
}
.motion-badge.is-entering {
  animation: motion-badge-pop 260ms cubic-bezier(0.16, 1, 0.3, 1) both;
}
@media (prefers-reduced-motion: reduce) {
  .motion-badge.is-entering { animation: none !important; }
}
```

## Review Checklist

- Resting UI matches design before and after animation.
- No layout shift occurs during hover, open, close, or tab switch.
- Closing animation runs, or instant close is intentional.
- Motion is disabled under `prefers-reduced-motion: reduce`.
- Timers are cleared or state cannot race under repeated clicks.
