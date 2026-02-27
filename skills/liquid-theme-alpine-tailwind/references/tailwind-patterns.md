# Tailwind CSS Patterns for Shopify Liquid Themes

## Tailwind 4 Setup

Tailwind 4 uses CSS-native configuration via `@theme` — no `tailwind.config.js`:

```css
/* src/styles.css — entry point */
@import "tailwindcss";
@import "./theme/fonts.css";
@import "./theme/screens.css";
@import "./theme/colors.css";
```

```css
/* src/theme/colors.css */
@theme {
  --color-beef-400: #bd472a;
  --color-cream-200: #f6f6e8;
  --color-sage-800: #497b55;
  --color-night-700: #001b2b;
}
```

These become Tailwind classes automatically: `bg-beef-400`, `text-cream-200`, `border-sage-800`.

## Responsive Design (Mobile-First)

```html
<!-- Mobile: stack, Tablet: 2 columns, Desktop: 4 columns -->
<div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-4">

<!-- Mobile: full width, Desktop: side by side -->
<div class="flex flex-col lg:flex-row lg:items-center lg:gap-8">

<!-- Hide on mobile, show on desktop -->
<div class="hidden lg:block">Desktop nav</div>
<div class="lg:hidden">Mobile nav</div>
```

### Breakpoints

| Prefix | Min Width | Use For |
|--------|-----------|---------|
| (none) | 0px | Mobile base |
| `sm:` | 640px | Large phones |
| `md:` | 768px | Tablets |
| `lg:` | 1024px | Desktop |
| `xl:` | 1280px | Wide desktop |
| `2xl:` | 1536px | Ultra-wide |

## Common Component Patterns

### Product Card

```html
<article class="group relative flex flex-col gap-3">
  <div class="relative aspect-square overflow-hidden rounded-lg bg-gray-100">
    {{ product.featured_image | image_url: width: 600 | image_tag:
      class: 'h-full w-full object-cover transition-transform duration-300 group-hover:scale-105 motion-reduce:transition-none',
      loading: 'lazy',
      alt: product.featured_image.alt | escape
    }}
    {% if product.compare_at_price > product.price %}
      <span class="absolute top-2 left-2 rounded-full bg-beef-400 px-2 py-1 text-xs font-bold text-white">
        Sale
      </span>
    {% endif %}
  </div>
  <div class="flex flex-col gap-1">
    <h3 class="text-sm font-medium text-night-700">
      <a href="{{ product.url }}" class="after:absolute after:inset-0">
        {{ product.title }}
      </a>
    </h3>
    <p class="text-sm text-grayscale-coal-600">{{ product.price | money }}</p>
  </div>
</article>
```

### Section with Configurable Padding

```liquid
{% style %}
  #shopify-section-{{ section.id }} {
    --section-py: {{ section.settings.padding_top }}px;
    --section-pb: {{ section.settings.padding_bottom }}px;
  }
{% endstyle %}

<section class="pt-[var(--section-py)] pb-[var(--section-pb)]">
  <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
    {% if section.settings.heading != blank %}
      <h2 class="mb-8 text-center text-3xl font-bold text-night-700">
        {{ section.settings.heading }}
      </h2>
    {% endif %}
    <div class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-{{ section.settings.columns | default: 3 }}">
      {% for block in section.blocks %}
        {% render 'block-card', block: block %}
      {% endfor %}
    </div>
  </div>
</section>
```

### Modal / Drawer

```html
<div
  x-data="{ open: false }"
  @keydown.escape.window="open = false"
>
  <button @click="open = true" class="rounded bg-beef-400 px-4 py-2 text-white">
    Open
  </button>

  <!-- Backdrop -->
  <div
    x-show="open"
    x-transition:enter="transition-opacity duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition-opacity duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    @click="open = false"
    class="fixed inset-0 z-40 bg-black/50"
    x-cloak
  ></div>

  <!-- Drawer -->
  <div
    x-show="open"
    x-transition:enter="transition-transform duration-300 ease-out"
    x-transition:enter-start="translate-x-full"
    x-transition:enter-end="translate-x-0"
    x-transition:leave="transition-transform duration-200 ease-in"
    x-transition:leave-start="translate-x-0"
    x-transition:leave-end="translate-x-full"
    class="fixed inset-y-0 right-0 z-50 w-full max-w-md bg-white shadow-xl"
    x-cloak
  >
    <div class="flex h-full flex-col">
      <div class="flex items-center justify-between border-b p-4">
        <h2 class="text-lg font-bold">Drawer Title</h2>
        <button @click="open = false" class="p-2" aria-label="Close">
          &times;
        </button>
      </div>
      <div class="flex-1 overflow-y-auto p-4">
        Content
      </div>
    </div>
  </div>
</div>
```

### Button Variants

```html
<!-- Primary -->
<button class="rounded-full bg-beef-400 px-6 py-3 text-sm font-bold text-white transition-colors hover:bg-beef-500 disabled:opacity-50">

<!-- Secondary / Outline -->
<button class="rounded-full border-2 border-night-700 px-6 py-3 text-sm font-bold text-night-700 transition-colors hover:bg-night-700 hover:text-white">

<!-- Ghost -->
<button class="rounded px-4 py-2 text-sm font-medium text-beef-400 underline-offset-2 hover:underline">
```

### Loading States

```html
<button
  :disabled="loading"
  class="relative rounded bg-beef-400 px-6 py-3 text-white disabled:opacity-50"
>
  <span :class="{ 'invisible': loading }">Add to Cart</span>
  <span
    x-show="loading"
    class="absolute inset-0 flex items-center justify-center"
    x-cloak
  >
    <svg class="h-5 w-5 animate-spin" viewBox="0 0 24 24" fill="none">
      <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
      <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"></path>
    </svg>
  </span>
</button>
```

## Tailwind + Liquid Conditionals

```liquid
{%- liquid
  assign bg_class = 'bg-white'
  if section.settings.dark_mode
    assign bg_class = 'bg-night-700'
  endif

  assign text_class = 'text-night-700'
  if section.settings.dark_mode
    assign text_class = 'text-white'
  endif
-%}

<section class="{{ bg_class }} {{ text_class }} py-16">
  <h2 class="text-3xl font-bold">{{ section.settings.heading }}</h2>
</section>
```

**Important:** Don't construct class names dynamically with Liquid string concatenation — Tailwind's purge won't find them:

```liquid
{%- comment -%} DON'T: Tailwind can't detect dynamically constructed classes {%- endcomment -%}
{%- assign cols = 'grid-cols-' | append: section.settings.columns -%}
<div class="{{ cols }}">

{%- comment -%} DO: use complete class names that Tailwind can detect {%- endcomment -%}
{%- case section.settings.columns -%}
  {%- when 2 -%}{%- assign cols = 'grid-cols-2' -%}
  {%- when 3 -%}{%- assign cols = 'grid-cols-3' -%}
  {%- when 4 -%}{%- assign cols = 'grid-cols-4' -%}
{%- endcase -%}
<div class="{{ cols }}">
```

## Utility Combinations Worth Knowing

```html
<!-- Clickable card (link covers entire card) -->
<a href="..." class="after:absolute after:inset-0">Title</a>
<!-- Parent needs: class="relative" -->

<!-- Truncate to N lines -->
<p class="line-clamp-3">Long text...</p>

<!-- Scrollable container with hidden scrollbar -->
<div class="overflow-x-auto scrollbar-hide">

<!-- Sticky header -->
<header class="sticky top-0 z-30 bg-white/95 backdrop-blur">

<!-- Focus ring (keyboard only) -->
<button class="focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-beef-400">

<!-- Screen reader only text -->
<span class="sr-only">Close menu</span>

<!-- Dark overlay -->
<div class="bg-black/50">
```

## Performance

- Tailwind's JIT compiler only generates CSS for classes actually used
- Keep `src/styles.css` as the single entry point — Vite tree-shakes unused styles
- Avoid `@apply` in custom CSS — it defeats the purpose of utility-first and bloats output
- Use `will-change-transform` sparingly and only during animations
