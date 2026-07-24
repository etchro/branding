# branding

Shared, framework-agnostic CSS for consistent branding across `etchro` projects.

## Agent integration

Load the package in the document head. Place project-specific CSS after it so intentional local overrides win.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/etchro/branding/index.css">
```

Use the package directly in React, Svelte, Astro, or plain HTML. Do not copy its declarations into the consuming project.

## Theme behavior

Theme selection follows the device color scheme by default. To force a theme, set one of these attributes on the root element:

```html
<html data-theme="light">
<html data-theme="dark">
```

Remove `data-theme` to restore automatic selection.

## Tokens

Reference these custom properties instead of hardcoding their current values.

| Token | Controls |
| --- | --- |
| `--color-scheme` | Automatic or forced native control theme |
| `--color-bg` | Page, control, and inverse text background |
| `--color-text` | Primary text and dark surfaces |
| `--color-accent` | Links, editorial details, and subtle section emphasis |
| `--color-primary` | Buttons, focus rings, and primary controls |
| `--color-primary-shadow` | Distinct neutral shadow beneath primary controls |
| `--font-body` | Figtree stack for body and interface text |
| `--font-mono` | Figtree stack for code |
| `--space-unit` | Base spacing rhythm; derive spacing with `calc()` |
| `--radius` | Shared corner shape |
| `--max-width` | Maximum content measure |
| `--dur` | Interaction duration |
| `--ease` | Interaction easing curve |

The color tokens use `light-dark()`. Light mode uses charcoal accents and black primary controls; dark mode reverses that hierarchy with gray accents and near-white primary controls. Individual sites may override the tokens when they need additional color. Figtree is loaded by `index.css` and inherited by page text and form controls.

## Components and behavior

- Bare `textarea` elements auto-grow from `3.5lh` to `20lh` where `field-sizing: content` is supported, then scroll.
- Add `.brand-textarea` for branded textarea padding, border, radius, and focus treatment.
- Native buttons receive the branded interaction automatically. Add `.brand-button` to links that should look and behave like buttons.
- Add `.brand-section` only to large sections that should receive the subtle hover, focus-within, and URL-target glow.
- Use `.brand-status` with `data-status="empty"` or `data-status="error"` for concise product states.
- Use `.brand-skeleton` for shape-matched loading placeholders and include readable status text with `.brand-visually-hidden`.
- Pair `aria-invalid="true"` controls with `.brand-field-message` for inline validation.
- Add `.brand-skip-link` as the first focusable element when a page needs keyboard navigation past repeated chrome.
- Links shift color or opacity. Text inputs, selects, and branded textareas strengthen their borders on hover and use the shared focus ring.
- Reduced-motion preferences suppress decorative movement.

```html
<section class="brand-section">
  <h2>Contact</h2>
  <textarea class="brand-textarea"></textarea>
  <button type="submit">Send</button>
</section>
```

## Agent rules

- Treat the package tokens as the source of truth.
- Use `var(...)`, `calc()`, and `color-mix()`; do not introduce duplicate brand colors, spacing, radii, fonts, or motion values.
- Keep Figtree as the inherited typeface for all page text.
- Preserve short, specific-property transitions. Never use `transition: all` or large entrance animations.
- Use `transform` and `opacity` for movement, and honor `prefers-reduced-motion`.
- Keep integrations framework-agnostic and avoid JavaScript replacements for behavior already supplied by the package.
- Prefer low-specificity project overrides loaded after `index.css` when a local exception is necessary.
- Specificity contract: every state rule (hover, active, disabled) in this package is capped at 0-1-0 via `:where()`. A single-class rule in a project sheet loaded after `index.css` therefore overrides any branded state per-property — no `!important` or state-by-state pinning needed to opt a custom control out of the raised-button treatment.
