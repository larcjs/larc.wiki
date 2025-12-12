# Browser Compatibility Guide

Comprehensive browser compatibility information for LARC, including feature support, polyfill recommendations, and graceful degradation strategies.

---

## Quick Reference

### Minimum Browser Versions

| Browser | Minimum Version | Released | Market Share |
|---------|----------------|----------|--------------|
| **Chrome** | 90+ | April 2021 | ~65% |
| **Edge** | 90+ | April 2021 | ~5% |
| **Firefox** | 88+ | April 2021 | ~3% |
| **Safari** | 14+ | September 2020 | ~20% |
| **Opera** | 76+ | April 2021 | ~2% |
| **Samsung Internet** | 15+ | April 2021 | ~3% |

**Total Coverage:** ~98% of global browser usage

### Mobile Browser Support

| Browser | Minimum Version | Notes |
|---------|----------------|-------|
| **Chrome Mobile** | 90+ | Full support |
| **Safari iOS** | 14+ | Full support |
| **Samsung Internet** | 15+ | Full support |
| **Firefox Mobile** | 88+ | Full support |

---

## Core Feature Support

These features are **required** for LARC to function. All supported browsers include these features.

| Feature | Chrome | Firefox | Safari | Edge | Notes |
|---------|--------|---------|--------|------|-------|
| **Custom Elements v1** | 67+ | 63+ | 10.1+ | 79+ | Native support |
| **Shadow DOM v1** | 53+ | 63+ | 10+ | 79+ | Native support |
| **ES Modules** | 61+ | 60+ | 10.1+ | 16+ | Native support |
| **CustomEvent** | 15+ | 11+ | 6+ | 12+ | Native support |
| **Promise** | 32+ | 29+ | 8+ | 12+ | Native support |
| **Async/Await** | 55+ | 52+ | 10.1+ | 15+ | Native support |
| **IntersectionObserver** | 51+ | 55+ | 12.1+ | 15+ | Used for auto-loading |
| **MutationObserver** | 26+ | 14+ | 6+ | 12+ | Used for component discovery |

---

## Optional Features

These features enhance functionality but are **not required**. Components gracefully degrade if unavailable.

### Origin Private File System (OPFS)

**Used by:** `<pan-files>`, file manager components

| Browser | Support | Notes |
|---------|---------|-------|
| **Chrome** | 102+ | Full support (April 2022) |
| **Edge** | 102+ | Full support |
| **Firefox** | 111+ | Full support (March 2023) |
| **Safari** | Not yet | Available in Technology Preview |

**Fallback:** IndexedDB or localStorage

---

### BroadcastChannel API

**Used by:** Cross-tab message mirroring

| Browser | Support | Notes |
|---------|---------|-------|
| **Chrome** | 54+ | Full support |
| **Edge** | 79+ | Full support |
| **Firefox** | 38+ | Full support |
| **Safari** | 15.4+ | Added April 2022 |

**Safari Note:** Requires iOS 15.4+, macOS 12.3+

**Fallback:** localStorage events

---

### Constructable Stylesheets

**Used by:** Dynamic theme injection

| Browser | Support | Notes |
|---------|---------|-------|
| **Chrome** | 73+ | Full support |
| **Edge** | 79+ | Full support |
| **Firefox** | 101+ | Full support (May 2022) |
| **Safari** | 16.4+ | Added March 2023 |

**Fallback:** `<style>` tag injection

---

### ResizeObserver

**Used by:** Responsive components, virtual scrolling

| Browser | Support |
|---------|---------|
| **Chrome** | 64+ |
| **Edge** | 79+ |
| **Firefox** | 69+ |
| **Safari** | 13.1+ |

**Status:** Well-supported, polyfill available

---

## Polyfill Recommendations

### Strategy 1: Selective Polyfills (Recommended)

Only load polyfills for browsers that need them:

```html
<script>
  // Check for essential features
  if (!('customElements' in window) ||
      !('attachShadow' in Element.prototype)) {
    // Load webcomponents polyfill
    document.write('<script src="https://unpkg.com/@webcomponents/webcomponentsjs@2.8.0/webcomponents-loader.js"><\/script>');
  }

  // Check for optional features
  if (typeof BroadcastChannel === 'undefined') {
    document.write('<script src="https://unpkg.com/broadcast-channel@4.20.2/dist/bundle.js"><\/script>');
  }

  if (typeof ResizeObserver === 'undefined') {
    document.write('<script src="https://unpkg.com/resize-observer-polyfill@1.5.1/dist/ResizeObserver.js"><\/script>');
  }
</script>

<!-- Load LARC after polyfills -->
<script type="module" src="https://unpkg.com/@larcjs/core/pan.js"></script>
```

### Strategy 2: Polyfill.io (CDN-based)

Automatically serve only needed polyfills:

```html
<script crossorigin="anonymous"
        src="https://polyfill.io/v3/polyfill.min.js?features=CustomEvent,IntersectionObserver,ResizeObserver,BroadcastChannel">
</script>
```

---

## Feature Detection

```javascript
const Features = {
  hasCoreFeatuers() {
    return (
      'customElements' in window &&
      'attachShadow' in Element.prototype &&
      'Promise' in window &&
      'IntersectionObserver' in window &&
      'MutationObserver' in window
    );
  },

  has: {
    customElements: () => 'customElements' in window,
    shadowDOM: () => 'attachShadow' in Element.prototype,
    esModules: () => 'noModule' in document.createElement('script'),
    opfs: () => 'storage' in navigator && 'getDirectory' in navigator.storage,
    broadcastChannel: () => typeof BroadcastChannel !== 'undefined',
    resizeObserver: () => typeof ResizeObserver !== 'undefined',
    constructableStylesheets: () => 'adoptedStyleSheets' in Document.prototype
  },

  getReport() {
    return {
      core: this.hasCoreFeatuers(),
      optional: {
        opfs: this.has.opfs(),
        broadcastChannel: this.has.broadcastChannel(),
        resizeObserver: this.has.resizeObserver(),
        constructableStylesheets: this.has.constructableStylesheets()
      }
    };
  }
};

// Check before initializing
if (!Features.hasCoreFeatuers()) {
  console.error('Browser does not support core features');
  showBrowserUpgradeMessage();
} else {
  initializeApp();
}
```

---

## Graceful Degradation

### Progressive Enhancement Pattern

```javascript
class PanDataTable extends HTMLElement {
  connectedCallback() {
    // Basic table always works
    this.renderBasicTable();

    // Enhance if IntersectionObserver available
    if (typeof IntersectionObserver !== 'undefined') {
      this.enableVirtualScrolling();
    }

    // Enhance if ResizeObserver available
    if (typeof ResizeObserver !== 'undefined') {
      this.enableResponsiveColumns();
    }
  }
}
```

### Feature Flags Pattern

```html
<pan-data-table
  resource="users"
  virtual-scroll="auto"
  responsive="auto">
</pan-data-table>
```

---

## Mobile Browser Considerations

### iOS Safari Quirks

1. **OPFS Not Available** - Use IndexedDB fallback
2. **100vh Issue** - Use `100dvh` (dynamic viewport height)

```css
.full-height {
  height: 100vh;
  height: 100dvh; /* Safari 15.4+ */
}
```

### Android Chrome

- Full support for all features
- Excellent Web Components support
- OPFS available on Android 11+

---

## Testing Matrix

### Recommended Testing Strategy

**Tier 1 (Critical) - Test Every Release:**
- Chrome 90+ (Desktop + Android)
- Safari 14+ (Desktop + iOS)
- Firefox 88+ (Desktop)

**Tier 2 (Important) - Test Major Releases:**
- Edge 90+ (Desktop)
- Samsung Internet 15+ (Mobile)

**Tier 3 (Optional) - Test Quarterly:**
- Older versions (within 2 years)
- Less common browsers

---

## Compatibility Checklist

### Before Launch

- [ ] Test on Chrome 90+
- [ ] Test on Firefox 88+
- [ ] Test on Safari 14+
- [ ] Test on mobile (iOS Safari, Chrome Android)
- [ ] Verify polyfills load correctly
- [ ] Check feature detection works
- [ ] Test fallback behaviors
- [ ] Test on slow connections (throttled)

### Production Checklist

- [ ] Polyfills loaded conditionally (not always)
- [ ] Feature detection implemented
- [ ] Graceful degradation in place
- [ ] User-facing error messages clear
- [ ] Documentation includes browser requirements

---

## Legacy Browser Support

### IE11 (Not Recommended)

IE11 is **not officially supported**. Display an upgrade message instead:

```html
<!--[if IE]>
<div class="browser-upgrade-notice">
  <h2>Browser Update Required</h2>
  <p>This application requires a modern browser. Please upgrade to:</p>
  <ul>
    <li>Chrome 90+</li>
    <li>Firefox 88+</li>
    <li>Edge 90+</li>
    <li>Safari 14+</li>
  </ul>
</div>
<![endif]-->
```

---

## Resources

### Compatibility Databases

- [Can I Use](https://caniuse.com) - Web feature compatibility
- [MDN Browser Compatibility](https://developer.mozilla.org/en-US/docs/Web/API) - API support
- [Web Platform Tests](https://wpt.fyi) - Standards compliance

### Polyfill Libraries

- [Polyfill.io](https://polyfill.io) - CDN-based polyfills
- [webcomponents.js](https://github.com/webcomponents/polyfills) - Web Components polyfills
- [broadcast-channel](https://github.com/pubkey/broadcast-channel) - BroadcastChannel polyfill

### Testing Tools

- [Playwright](https://playwright.dev) - Cross-browser testing
- [BrowserStack](https://browserstack.com) - Real device testing

---

## See Also

- [[Quick-Start-Guide]] - Getting started
- [[Troubleshooting]] - Common issues
- [[FAQ]] - Frequently asked questions
