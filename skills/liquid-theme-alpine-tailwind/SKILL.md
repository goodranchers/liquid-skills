---
name: liquid-theme-alpine-tailwind
description: "Alpine.js, Tailwind CSS 4, and Vite/TypeScript standards for Shopify Liquid themes. Covers Alpine component patterns, x-data/x-store reactivity, Tailwind utility-first styling with CSS variables, Vite build pipeline, and TypeScript source organization. Use when writing JS/TS/CSS in Liquid themes that use Alpine.js instead of Web Components and Tailwind instead of BEM stylesheet tags."
---

# Alpine.js + Tailwind CSS + Vite Standards for Shopify Liquid Themes

Alternative to [liquid-theme-standards](../liquid-theme-standards/SKILL.md) for themes that use Alpine.js for reactivity, Tailwind CSS for styling, and Vite + TypeScript for compilation. Both skills share core principles — this one differs in tooling patterns.

## Core Principles

1. **Progressive enhancement** — semantic HTML first, Tailwind second, Alpine third
2. **Utility-first CSS** — Tailwind classes over custom CSS; custom CSS only when Tailwind can't express it
3. **Compiled source** — TypeScript in `src/`, compiled by Vite to `assets/`; never edit compiled output
4. **Alpine for reactivity** — `x-data` for component state, `$store` for global state; no Web Components
5. **Defensive CSS** — handle edge cases gracefully

## Where Code Lives

### JavaScript / TypeScript

| Location | Language | Use For |
|----------|----------|---------|
| `src/stores/*.ts` | TypeScript | Alpine.js global stores (`$store.storeName`) |
| `src/utils/*.ts` | TypeScript | Shared utilities, API calls, helpers |
| `src/main.ts` | TypeScript | Entry point — registers Alpine, stores, plugins |
| `assets/*.js` | JavaScript | Horizon theme components (`@theme` imports), non-compiled JS |

**Critical rules:**
- `src/` files are compiled by Vite → output goes to `assets/main.js`
- Never manually edit files in `assets/` that Vite generates
- Use `@/` alias for `src/` imports, `@theme/` alias for `assets/` imports
- Horizon's built-in components (`Component`, `VariantPicker`, etc.) live in `assets/` and use `@theme` imports

### CSS

| Location | Processed By | Use For |
|----------|-------------|---------|
| `src/styles.css` | Vite + Tailwind | Entry point — imports theme tokens and Tailwind |
| `src/theme/*.css` | Tailwind `@theme` | Design tokens (colors, fonts, screens) |
| `{% style %}` | Liquid | Dynamic values from section/block settings |
| `assets/*.css` | None | Horizon framework styles (don't edit) |

**Critical:** Tailwind 4 uses `@theme` directive for design tokens, not `tailwind.config.js`:

```css
/* src/theme/colors.css */
@theme {
  --color-beef-400: #bd472a;
  --color-cream-200: #f6f6e8;
  --color-sage-800: #497b55;
}
```

```css
/* src/styles.css */
@import "tailwindcss";
@import "./theme/fonts.css";
@import "./theme/screens.css";
@import "./theme/colors.css";
```

### When to Use What

| Need | Use | Not |
|------|-----|-----|
| Layout, spacing, typography | Tailwind utility classes | Custom CSS |
| Dynamic values from Liquid settings | `{% style %}` with CSS variables | Tailwind arbitrary values |
| Design tokens (colors, fonts) | `@theme` in `src/theme/` | Hardcoded values |
| Component-scoped dynamic styles | Inline `style` attribute with CSS variables | `{% stylesheet %}` |
| Complex animations, container queries | Custom CSS in `{% stylesheet %}` or `assets/` | Tailwind only |

## Alpine.js Patterns

### Component State (`x-data`)

```html
<div x-data="{ open: false, loading: false }">
  <button @click="open = !open" :aria-expanded="open">
    Toggle
  </button>
  <div x-show="open" x-collapse x-cloak>
    Content
  </div>
</div>
```

### Global Stores (`$store`)

Define stores in TypeScript, register in `main.ts`:

```typescript
// src/stores/myStore.ts
export interface MyStoreState {
  count: number;
  items: Item[];
}

export function registerMyStore(Alpine: typeof import('alpinejs').default) {
  Alpine.store('myStore', {
    count: 0,
    items: [] as Item[],

    increment() {
      this.count++;
    },

    get isEmpty(): boolean {
      return this.items.length === 0;
    }
  } satisfies MyStoreState);
}
```

```typescript
// src/main.ts
import Alpine from 'alpinejs';
import { registerMyStore } from './stores/myStore';

registerMyStore(Alpine);
Alpine.start();
```

```html
<!-- In Liquid templates -->
<div x-data>
  <span x-text="$store.myStore.count"></span>
  <button @click="$store.myStore.increment()">Add</button>
</div>
```

### Alpine + Liquid Integration

Pass Liquid data to Alpine via `x-data` or data attributes:

```liquid
{%- comment -%} Do: pass Liquid data as JSON {%- endcomment -%}
<div x-data="{ product: {{ product | json }} }">
  <span x-text="product.title"></span>
</div>

{%- comment -%} Do: data attributes for simple values {%- endcomment -%}
<button
  x-data
  data-variant-id="{{ variant.id }}"
  @click="$store.cart.add($el.dataset.variantId)"
>
  Add to Cart
</button>

{%- comment -%} Don't: Liquid inside x-data expressions {%- endcomment -%}
<div x-data="{ price: {% if product.on_sale %}sale{% endif %} }">
  {%- comment -%} Fragile — Liquid runs server-side, Alpine runs client-side {%- endcomment -%}
</div>
```

### Alpine Directives Quick Reference

| Directive | Purpose | Example |
|-----------|---------|---------|
| `x-data` | Component state | `x-data="{ open: false }"` |
| `x-show` | Toggle visibility | `x-show="open"` |
| `x-if` | Conditional render (removes from DOM) | `<template x-if="show">` |
| `x-for` | Loop | `<template x-for="item in items">` |
| `x-text` | Set text content | `x-text="$store.cart.count"` |
| `x-html` | Set inner HTML (use sparingly) | `x-html="richContent"` |
| `x-bind` / `:` | Bind attributes | `:class="{ 'active': open }"` |
| `x-on` / `@` | Event listener | `@click="open = !open"` |
| `x-model` | Two-way binding | `x-model="searchQuery"` |
| `x-effect` | Reactive side effect | `x-effect="fetchResults(query)"` |
| `x-init` | Run on init | `x-init="$store.box.init()"` |
| `x-ref` | Element reference | `x-ref="input"` → `$refs.input` |
| `x-cloak` | Hide until Alpine inits | Pair with `[x-cloak] { display: none }` |
| `x-collapse` | Animate height (plugin) | `x-show="open" x-collapse` |
| `x-transition` | Enter/leave transitions | `x-show="open" x-transition` |

### Alpine Magic Properties

| Magic | Purpose |
|-------|---------|
| `$store` | Access global stores |
| `$refs` | Access `x-ref` elements |
| `$el` | Current element |
| `$watch` | Watch reactive property |
| `$nextTick` | Run after DOM update |
| `$dispatch` | Dispatch custom event |

## Tailwind CSS Patterns

### Utility-First Approach

```liquid
{%- comment -%} Do: Tailwind utilities {%- endcomment -%}
<div class="flex flex-col gap-4 p-6 bg-cream-200 rounded-lg">
  <h2 class="text-2xl font-bold text-night-700">{{ section.settings.heading }}</h2>
  <p class="text-base text-grayscale-coal-600">{{ section.settings.body }}</p>
</div>

{%- comment -%} Don't: custom CSS for what Tailwind handles {%- endcomment -%}
<div class="my-card">...</div>
<style>.my-card { display: flex; flex-direction: column; gap: 1rem; padding: 1.5rem; }</style>
```

### Dynamic Values from Liquid Settings

When section settings control styles, use CSS variables via `{% style %}`:

```liquid
{% style %}
  #shopify-section-{{ section.id }} {
    --section-padding: {{ section.settings.padding | default: 60 }}px;
    --section-bg: {{ section.settings.bg_color }};
  }
{% endstyle %}

<section
  class="py-[var(--section-padding)] bg-[var(--section-bg)]"
  id="shopify-section-{{ section.id }}"
>
  {{ section.settings.content }}
</section>
```

### Responsive Design

Mobile-first with Tailwind breakpoints:

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
  <!-- 1 col mobile, 2 col tablet, 4 col desktop -->
</div>
```

### Common Tailwind Patterns for Shopify

```html
<!-- Page-width container -->
<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">

<!-- Visually hidden (screen reader only) -->
<span class="sr-only">{{ 'accessibility.skip_to_content' | t }}</span>

<!-- Aspect ratio image container -->
<div class="relative aspect-[4/3] overflow-hidden">
  <img class="absolute inset-0 h-full w-full object-cover" ...>
</div>

<!-- Truncated text -->
<p class="line-clamp-2">{{ product.description }}</p>
```

### When Custom CSS is Appropriate

Use `{% stylesheet %}` or `assets/*.css` for:

1. **Container queries** — not yet in Tailwind core
2. **Complex animations** — `@keyframes`, multi-step transitions
3. **Print styles** — `@media print`
4. **Third-party overrides** — styles for embedded widgets
5. **Pseudo-element content** — `::before`, `::after` with generated content

```liquid
{% stylesheet %}
  /* Container query — can't do in Tailwind */
  .product-grid { container-type: inline-size; }
  @container (min-width: 400px) {
    .product-grid__item { flex-basis: 50%; }
  }
{% endstylesheet %}
```

## Vite + TypeScript

### Build Pipeline

```
src/main.ts ──→ Vite ──→ assets/main.js    (Alpine, stores, utils)
src/styles.css ──→ Vite ──→ assets/styles.css (Tailwind compiled)
```

### Path Aliases

```typescript
import { trackEvent } from "@/utils/analytics";     // → src/utils/analytics.ts
import { Component } from "@theme/component";         // → assets/component.js
```

- `@/` = `src/` — your TypeScript source
- `@theme/` = `assets/` — Horizon framework JS

### TypeScript Rules

| Rule | Do | Don't |
|------|-----|-------|
| Exports | Named exports | Default exports |
| Types | Explicit interfaces for public APIs | `any` |
| Async | `async`/`await` | `.then()` chains |
| Variables | `const` by default | `let` unless reassigning |
| Null checks | Optional chaining `?.` | Nested `if` null checks |
| Loops | `for...of` | `forEach` |
| DOM types | Assert after query: `as HTMLElement` | Untyped DOM access |

### Exposing Utils to Liquid/Alpine

When Liquid templates need to call TypeScript utilities:

```typescript
// src/main.ts — expose on window for Liquid access
import * as cartActions from '@/utils/cartActions';
window.cartActions = cartActions;
```

```html
<!-- In Liquid -->
<button @click="window.cartActions.openCart()">View Cart</button>
```

### Testing

```bash
npm run type-check    # TypeScript errors
npm run build         # Vite compilation
npx vitest            # Unit tests (src/utils/__tests__/)
```

## Defensive CSS (Same as liquid-theme-standards)

These apply regardless of Tailwind — add as utility classes or in custom CSS:

```css
.overflow-wrap-break { overflow-wrap: break-word; }
```

```html
<!-- Prevent flex shrink issues -->
<div class="min-w-0 flex-1">

<!-- Constrain images -->
<img class="max-w-full h-auto">

<!-- Prevent layout shift -->
<div class="aspect-[4/3] bg-gray-100">
```

## Progressive Enhancement

```liquid
{%- comment -%} Works without JS — uses native HTML {%- endcomment -%}
<details class="border rounded-lg">
  <summary class="p-4 cursor-pointer font-medium">
    {{ block.settings.heading }}
  </summary>
  <div class="p-4 pt-0">
    {{ block.settings.content }}
  </div>
</details>

{%- comment -%} Enhanced with Alpine — smooth animation {%- endcomment -%}
<div x-data="{ open: false }" class="border rounded-lg">
  <button
    @click="open = !open"
    :aria-expanded="open"
    class="w-full p-4 text-left font-medium"
  >
    {{ block.settings.heading }}
  </button>
  <div x-show="open" x-collapse x-cloak class="p-4 pt-0">
    {{ block.settings.content }}
  </div>
</div>
```

## Reduced Motion

```html
<!-- Tailwind handles this natively -->
<div class="transition-transform duration-200 motion-reduce:transition-none">
```

## References

- [Alpine.js patterns and examples](references/alpine-patterns.md)
- [Tailwind patterns and examples](references/tailwind-patterns.md)
