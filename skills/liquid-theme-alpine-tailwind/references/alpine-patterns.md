# Alpine.js Patterns for Shopify Liquid Themes

## Store Registration Pattern

All stores follow this structure — TypeScript interface, factory function, registration in `main.ts`:

```typescript
// src/stores/cartStore.ts

export interface CartStoreState {
  open: boolean;
  itemCount: number;
  loading: boolean;
}

export function registerCartStore(Alpine: typeof import('alpinejs').default) {
  Alpine.store('cart', {
    open: false,
    itemCount: 0,
    loading: false,

    toggle() {
      this.open = !this.open;
    },

    async add(variantId: string, quantity: number = 1) {
      this.loading = true;

      try {
        const formData = new FormData();
        formData.append('id', variantId);
        formData.append('quantity', String(quantity));

        const response = await fetch('/cart/add.js', {
          method: 'POST',
          body: formData,
        });

        if (!response.ok) throw new Error(`HTTP ${response.status}`);

        const item = await response.json();
        this.itemCount += quantity;

        document.dispatchEvent(new CustomEvent('cart:item-added', {
          detail: item,
        }));
      } catch (error) {
        console.error('Add to cart failed:', error);
      } finally {
        this.loading = false;
      }
    },

    get isEmpty(): boolean {
      return this.itemCount === 0;
    },
  } satisfies CartStoreState);
}
```

```typescript
// src/main.ts
import Alpine from 'alpinejs';
import collapse from '@alpinejs/collapse';
import { registerCartStore } from './stores/cartStore';

Alpine.plugin(collapse);
registerCartStore(Alpine);
Alpine.start();
```

## Event Communication

### Alpine ↔ Custom Events

Alpine components communicate via custom DOM events:

```html
<!-- Dispatching from Alpine -->
<button @click="$dispatch('cart:open')">Open Cart</button>

<!-- Listening in Alpine -->
<div x-data="{ open: false }" @cart:open.window="open = true">
  <div x-show="open" x-collapse>Cart contents</div>
</div>
```

### TypeScript ↔ Alpine

TypeScript utilities dispatch events that Alpine listens to:

```typescript
// src/utils/cartActions.ts
export function openCart(): void {
  document.dispatchEvent(new CustomEvent('gr-cart:open'));
}
```

```html
<!-- Alpine listens on window -->
<div x-data="{ open: false }" @gr-cart:open.window="open = true">
```

### Event Naming Convention

- `cart:open`, `cart:close`, `cart:updated` — cart events
- `variant:selected`, `variant:unavailable` — product events
- `gr-cart:open` — namespaced for custom components (avoid collisions with Horizon)

## Form Handling

```html
<form
  x-data="{
    email: '',
    submitting: false,
    success: false,
    error: ''
  }"
  @submit.prevent="
    submitting = true;
    error = '';
    try {
      const res = await fetch('/contact', {
        method: 'POST',
        body: new FormData($el)
      });
      if (!res.ok) throw new Error('Failed');
      success = true;
    } catch (e) {
      error = 'Something went wrong. Please try again.';
    } finally {
      submitting = false;
    }
  "
>
  <input type="email" x-model="email" required class="border rounded px-3 py-2 w-full">
  <button type="submit" :disabled="submitting" class="bg-beef-400 text-white px-4 py-2 rounded">
    <span x-show="!submitting">Subscribe</span>
    <span x-show="submitting" x-cloak>Sending...</span>
  </button>
  <p x-show="error" x-text="error" class="text-red-600 text-sm mt-2" x-cloak></p>
  <p x-show="success" class="text-sage-800 text-sm mt-2" x-cloak>Thanks for subscribing!</p>
</form>
```

## Watching Reactive Data

```html
<div
  x-data="{ query: '' }"
  x-init="
    $watch('query', (value) => {
      if (value.length >= 3) {
        // Debounced search
        clearTimeout($el._timeout);
        $el._timeout = setTimeout(() => fetchResults(value), 300);
      }
    })
  "
>
  <input x-model="query" type="search" placeholder="Search products...">
</div>
```

## Lifecycle & Initialization

```html
<!-- x-init runs once when component initializes -->
<div
  x-data="{ loaded: false }"
  x-init="
    await $store.customBox.init();
    loaded = true;
  "
>
  <template x-if="!loaded">
    <div class="animate-pulse bg-gray-200 h-48 rounded"></div>
  </template>
  <template x-if="loaded">
    <div>Content loaded</div>
  </template>
</div>
```

## Scoping Pitfalls

```html
<!-- WRONG: Alpine can't see variables from Liquid for loops in nested x-data -->
{% for product in collection.products %}
  <div x-data="{ selected: false }">
    <!-- This works — Liquid renders before Alpine -->
    <span>{{ product.title }}</span>
    <!-- This works — data attribute bridge -->
    <button data-id="{{ product.id }}" @click="$store.cart.add($el.dataset.id)">
      Add
    </button>
  </div>
{% endfor %}

<!-- WRONG: trying to use Alpine variable from parent in nested x-data -->
<div x-data="{ parentVal: 'hello' }">
  <div x-data="{ childVal: parentVal }">
    <!-- parentVal is NOT accessible here — each x-data creates isolated scope -->
  </div>
</div>

<!-- RIGHT: pass via $store or x-bind -->
<div x-data="{ parentVal: 'hello' }">
  <div x-data="{ childVal: '' }" x-init="childVal = $el.closest('[x-data]').__x.$data.parentVal">
    <!-- Or better: use a global store instead of nesting -->
  </div>
</div>
```

## Plugin Usage

### Collapse (Smooth Height Animation)

```html
<!-- Requires @alpinejs/collapse plugin registered in main.ts -->
<div x-show="open" x-collapse>
  <!-- Content smoothly animates height -->
</div>

<!-- With duration -->
<div x-show="open" x-collapse.duration.300ms>
```

### Transitions

```html
<!-- Simple fade -->
<div x-show="open" x-transition>

<!-- Customized -->
<div
  x-show="open"
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 -translate-y-2"
  x-transition:enter-end="opacity-100 translate-y-0"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 translate-y-0"
  x-transition:leave-end="opacity-0 -translate-y-2"
>
```

## Horizon Component + Alpine Coexistence

Horizon uses its own `Component` class (Web Component-based) for product cards, slideshows, etc. Alpine coexists:

```javascript
// assets/my-component.js — Horizon pattern
import { Component } from "@theme/component";

export class MyComponent extends Component {
  connectedCallback() {
    super.connectedCallback();
    // Horizon lifecycle
  }
}
customElements.define('my-component', MyComponent);
```

```html
<!-- Alpine and Horizon can coexist on the same page -->
<!-- Horizon handles: product cards, slideshows, variant pickers -->
<!-- Alpine handles: custom flows, global state, drawers, forms -->
<my-component>
  <div x-data @click="$store.cart.add(variantId)">
    <!-- Alpine inside a Horizon component is fine -->
  </div>
</my-component>
```

**Rule of thumb:** Use Horizon's `Component` class for things Horizon already provides. Use Alpine for custom features Horizon doesn't cover.
