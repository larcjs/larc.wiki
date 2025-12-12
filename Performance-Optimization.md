# Performance Optimization Guide

Optimize your LARC applications for maximum performance with these best practices, benchmarks, and optimization techniques.

---

## Bundle Size Overview

### Package Sizes

| Package | Minified | Gzipped | Use Case |
|---------|----------|---------|----------|
| **@larcjs/core-lite** | 9 KB | ~3 KB | Most applications |
| @larcjs/core | 40 KB | ~12 KB | Full featured |
| @larcjs/core-routing | 8 KB | ~3 KB | Message routing add-on |
| @larcjs/core-debug | 3 KB | ~1 KB | Development only |
| @larcjs/ui | 396 KB | ~110 KB | Full component library |

### Comparison with Frameworks

```
React (140KB)     ████████████████████████████████████████
Vue (90KB)        █████████████████████████
@larcjs/core (40) ████████████
@larcjs/core-lite ███  (9KB) ← Start here!
```

**LARC Core Lite is 94% smaller than React!**

---

## Optimization Strategies

### 1. Start with Core Lite

```bash
# Best for most apps
npm install @larcjs/core-lite

# Only add what you need
npm install @larcjs/core-routing  # If routing needed
npm install @larcjs/core-debug    # Dev only
```

### 2. Lazy Load Debug Tools

```javascript
import '@larcjs/core-lite';

// Only load debug in development
if (process.env.NODE_ENV === 'development') {
  await import('@larcjs/core-debug');
  window.pan.debug.enableTracing();
}
```

### 3. Progressive Component Loading

LARC automatically uses IntersectionObserver to load components as they enter the viewport:

```javascript
// Configure autoloader for aggressive lazy loading
window.panAutoload = {
  rootMargin: 200, // Load components 200px before viewport
  // Default is 600px
};
```

### 4. Tree-Shake Components

Only import what you use:

```javascript
// GOOD: Import specific components
import '@larcjs/ui/pan-card.js';
import '@larcjs/ui/pan-button.js';

// AVOID: Import entire library
import '@larcjs/ui'; // Loads all 57 components
```

---

## Message Performance

### Benchmarks

- **Message throughput:** 300,000+ messages/second
- **First load:** <50ms (core)
- **Per component autoload:** <5ms
- **Retained message lookup:** O(1)

### Optimizing Message Flow

#### Batch Messages

```javascript
// SLOW: Many individual messages
for (const item of items) {
  client.publish({ topic: 'item.update', data: item });
}

// FAST: Batch into single message
client.publish({
  topic: 'items.batch-update',
  data: items
});
```

#### Debounce Frequent Updates

```html
<pan-computed-state
  sources="input.value"
  output="search.results"
  debounce="300">  <!-- Wait 300ms before computing -->
  <script>
    async (value) => await searchAPI(value)
  </script>
</pan-computed-state>
```

#### Use Retained Messages Wisely

```javascript
// Good: Retain state that components need on connect
client.publish({
  topic: 'user.profile',
  data: userProfile,
  retain: true  // Late subscribers get current value
});

// Avoid: Retaining transient events
client.publish({
  topic: 'button.clicked',
  data: { timestamp: Date.now() },
  retain: true  // Don't retain - waste of memory
});
```

---

## Rendering Performance

### Virtual Scrolling

For large lists, use virtualized rendering:

```html
<pan-data-table
  resource="users"
  virtual-scroll="true"
  row-height="48"
  buffer-rows="10">
</pan-data-table>
```

### Efficient Re-renders

```javascript
class MyComponent extends HTMLElement {
  // Cache DOM references
  connectedCallback() {
    this.titleEl = this.querySelector('.title');
    this.contentEl = this.querySelector('.content');
  }

  // Update only what changed
  update(data) {
    if (data.title !== this._title) {
      this.titleEl.textContent = data.title;
      this._title = data.title;
    }
    if (data.content !== this._content) {
      this.contentEl.innerHTML = data.content;
      this._content = data.content;
    }
  }
}
```

### Shadow DOM Performance

```javascript
// Use adoptedStyleSheets for better performance (when supported)
class MyComponent extends HTMLElement {
  static styles = new CSSStyleSheet();

  constructor() {
    super();
    this.attachShadow({ mode: 'open' });

    if ('adoptedStyleSheets' in Document.prototype) {
      this.shadowRoot.adoptedStyleSheets = [MyComponent.styles];
    } else {
      // Fallback for Safari
      const style = document.createElement('style');
      style.textContent = cssText;
      this.shadowRoot.appendChild(style);
    }
  }
}

// Initialize styles once
MyComponent.styles.replaceSync(`
  :host { display: block; }
  /* ... */
`);
```

---

## Memory Optimization

### Cleanup Subscriptions

```javascript
class MyComponent extends HTMLElement {
  connectedCallback() {
    this.subscriptions = [];

    this.subscriptions.push(
      client.subscribe('topic1', this.handler1),
      client.subscribe('topic2', this.handler2)
    );
  }

  disconnectedCallback() {
    // Clean up ALL subscriptions
    this.subscriptions.forEach(unsub => unsub());
    this.subscriptions = [];
  }
}
```

### Use AbortController

```javascript
class MyComponent extends HTMLElement {
  connectedCallback() {
    this.abortController = new AbortController();

    client.subscribe('topic', handler, {
      signal: this.abortController.signal
    });
  }

  disconnectedCallback() {
    // Abort all subscriptions at once
    this.abortController.abort();
  }
}
```

### Avoid Memory Leaks

```javascript
// BAD: DOM references in messages
client.publish({
  topic: 'data',
  data: { element: document.querySelector('#el') }
});

// GOOD: Only serializable data
client.publish({
  topic: 'data',
  data: { elementId: 'el' }
});
```

---

## Network Optimization

### CDN Best Practices

```html
<!-- Pin specific versions -->
<script type="module" src="https://unpkg.com/@larcjs/core-lite@2.0.0/src/pan.js"></script>

<!-- Use jsDelivr for better caching -->
<script type="module" src="https://cdn.jsdelivr.net/npm/@larcjs/core-lite@2.0.0/src/pan.js"></script>
```

### Preload Critical Resources

```html
<head>
  <link rel="modulepreload" href="/core/pan.mjs">
  <link rel="modulepreload" href="/components/my-critical-component.mjs">
</head>
```

### HTTP/2 Server Push

Configure your server to push critical resources:

```
Link: </core/pan.mjs>; rel=preload; as=script
Link: </core/pan-client.mjs>; rel=preload; as=script
```

---

## Production Checklist

### Build Optimization

```bash
# Use esbuild for fast builds
npx esbuild src/app.mjs \
  --bundle \
  --minify \
  --tree-shaking=true \
  --format=esm \
  --outfile=dist/app.min.js
```

### Monitoring Performance

```javascript
// Measure bus performance
const stats = await getBusStats();
console.log({
  messagesPublished: stats.published,
  messagesDelivered: stats.delivered,
  retainedCount: stats.retained,
  activeSubscriptions: stats.subscriptions
});
```

### Lighthouse Audit

Target scores:
- **Performance:** >90
- **First Contentful Paint:** <1.5s
- **Time to Interactive:** <3s
- **Total Blocking Time:** <200ms

---

## Common Performance Issues

### Symptom: Slow Initial Load

**Causes:**
- Loading full @larcjs/core instead of core-lite
- Loading all components upfront
- Blocking scripts

**Solutions:**
```html
<!-- Use core-lite -->
<script type="module" src="@larcjs/core-lite"></script>

<!-- Defer non-critical scripts -->
<script type="module" src="analytics.mjs" defer></script>
```

### Symptom: Memory Growing

**Causes:**
- Uncleared subscriptions
- Large retained message store
- DOM references in messages

**Solutions:**
- Always unsubscribe in disconnectedCallback
- Limit retained messages: `<pan-bus max-retained="100">`
- Only publish serializable data

### Symptom: Sluggish UI

**Causes:**
- Too many DOM updates
- Synchronous message handlers
- Large message payloads

**Solutions:**
- Batch DOM updates with requestAnimationFrame
- Use async handlers for heavy operations
- Paginate large data

---

## See Also

- [[Quick-Start-Guide]] - Getting started
- [[API-Reference]] - Full API documentation
- [[Troubleshooting]] - Common issues
- [[Browser-Compatibility]] - Browser support
