# LARC Troubleshooting Guide

Comprehensive troubleshooting guide for LARC. This guide provides practical solutions to common issues, debugging techniques, and step-by-step diagnostic workflows.

---

## Quick Reference: Common Issues

| Problem | Quick Fix | Section |
|---------|-----------|---------|
| Component not loading | Check `data-module` attribute, verify path | [Components Not Loading](#components-not-loading) |
| Messages not received | Wait for `bus.ready()`, check topic pattern | [Messages Not Delivered](#messages-not-being-delivered) |
| Bus not ready | Ensure autoloader is loaded | [Bus Not Ready](#bus-not-ready-errors) |
| CDN 404 error | Pin CDN version, check URL format | [CDN Issues](#cors-and-cdn-issues) |
| CSP blocking scripts | Add CDN to `script-src` directive | [CSP Violations](#csp-violations) |
| Retained messages not working | Use `{ retained: true }` in subscribe options | [Retained Messages](#retained-messages-not-delivered) |
| Memory growing | Unsubscribe when done, avoid circular refs | [Memory Leaks](#memory-leaks) |
| Request timeout | Verify responder is subscribed, increase timeout | [Request Timeout](#request-timeout) |

## Emergency Checklist

If LARC isn't working at all, check these in order:

1. [ ] Are browser DevTools showing any console errors?
2. [ ] Is the browser modern enough? (Chrome 90+, Firefox 88+, Safari 14+)
3. [ ] Are module scripts loading? (Check Network tab)
4. [ ] Is CSP blocking resources?
5. [ ] Is CDN accessible? (Try loading URL directly)

---

## Components Not Loading

### Component Not Defined

**Problem:** Custom element appears but doesn't render. Console shows: `Uncaught DOMException: Failed to execute 'define' on 'CustomElementRegistry'`

**Common Causes:**

#### Component File Not Found

```html
<!-- Wrong: File doesn't exist -->
<my-component></my-component>
<!-- Autoloader looks for: ./components/my-component.mjs -->
```

**Solution:**
```bash
# Verify file exists
ls ./components/my-component.mjs

# Or specify explicit path
<my-component data-module="/path/to/component.mjs"></my-component>
```

#### Component Not Exported Properly

```javascript
// WRONG: No export
class MyComponent extends HTMLElement {
  // ...
}
customElements.define('my-component', MyComponent);

// CORRECT: Export as default
class MyComponent extends HTMLElement {
  // ...
}
export default MyComponent;
```

#### Naming Mismatch

```javascript
// WRONG: Tag name doesn't match class
<my-widget></my-widget>
// File: my-component.mjs (name doesn't match tag)

// CORRECT: Match tag name to filename
<my-widget></my-widget>
// File: my-widget.mjs
```

**Debugging Steps:**

1. **Check console for errors**
2. **Verify autoloader saw the element**
   ```javascript
   const el = document.querySelector('my-component');
   console.log('Is custom tag:', el.tagName.includes('-'));
   console.log('Is defined:', customElements.get(el.localName));
   ```
3. **Check Network tab** - Look for 404 errors on `.mjs` files

### Module Import Errors

**Problem:** `Uncaught SyntaxError: Cannot use import statement outside a module`

**Solutions:**

```html
<!-- WRONG -->
<script src="./pan.mjs"></script>

<!-- CORRECT -->
<script type="module" src="./pan.mjs"></script>
```

```javascript
// WRONG: Relative import without extension
import { PanClient } from './pan-client';

// CORRECT: Include extension
import { PanClient } from './pan-client.mjs';
```

### Dynamic Components Not Loading

**Problem:** Components added via JavaScript don't auto-load

**Solution:**
```javascript
const container = document.querySelector('#app');
container.innerHTML = '<my-component></my-component>';

// Trigger autoloader
window.panAutoload.observeTree(container);

// OR manually load
const el = container.querySelector('my-component');
await window.panAutoload.maybeLoadFor(el);
```

---

## Messages Not Being Delivered

### Subscriber Not Receiving Messages

**Debugging Steps:**

#### Verify Bus is Ready

```javascript
// WRONG: Publish before bus ready
const client = new PanClient();
client.publish({ topic: 'test', data: {} }); // May be lost

// CORRECT: Wait for ready
const client = new PanClient();
await client.ready();
client.publish({ topic: 'test', data: {} });
```

#### Check Topic Matching

```javascript
// Debug topic matching
const topic = 'users.item.updated';
const pattern = 'users.*';

// Check if pattern matches
console.log('Matches:', PanClient.matches(topic, pattern));
// false - pattern only matches one segment

// Fix: Use correct pattern
const correctPattern = 'users.item.*';
console.log('Matches:', PanClient.matches(topic, correctPattern)); // true
```

#### Verify Subscription

```javascript
// Add debug logging to subscription
client.subscribe('users.*', (msg) => {
  console.log('Received message:', msg.topic, msg.data);
});

// Test with direct publish
client.publish({ topic: 'users.test', data: { test: true } });
```

### Retained Messages Not Delivered

**Problem:** Subscriber doesn't receive retained messages on subscribe

**Solution:**
```javascript
// WRONG: Missing retained option
client.subscribe('app.state', handler);

// CORRECT: Request retained messages
client.subscribe('app.state', handler, { retained: true });
```

### Request Timeout

**Problem:** `client.request()` times out

**Causes:**
1. No responder subscribed
2. Responder takes too long
3. Topic mismatch

**Solutions:**

```javascript
// 1. Verify responder exists
client.subscribe('users.get', (msg) => {
  console.log('Responder received:', msg);
  // Make sure to reply!
  client.publish({
    topic: msg.replyTo,
    data: { user: {} },
    correlationId: msg.correlationId
  });
});

// 2. Increase timeout
const response = await client.request('users.get', { id: 1 }, {
  timeoutMs: 10000 // 10 seconds
});

// 3. Add error handling
try {
  const response = await client.request('users.get', { id: 1 });
} catch (err) {
  if (err.message === 'PAN request timeout') {
    console.error('No responder or too slow');
  }
}
```

---

## Bus Not Ready Errors

### Bus Not Present

**Problem:** `Cannot read properties of undefined` when using PanClient

**Solution:**
```javascript
// Always wait for ready
const client = new PanClient();
await client.ready();

// Then use client
client.publish({ topic: 'test', data: {} });
```

### Race Condition on Load

**Problem:** Components initialize before bus is ready

**Solution:**
```javascript
class MyComponent extends HTMLElement {
  async connectedCallback() {
    // Always wait for bus
    await this.client.ready();

    // Now safe to use
    this.client.subscribe('topic', this.handler);
  }
}
```

---

## CORS and CDN Issues

### CDN Resources Not Loading

**Problem:** 404 or CORS errors loading from CDN

**Solutions:**

```html
<!-- Pin specific version -->
<script type="module" src="https://unpkg.com/@larcjs/core@2.0.0/src/pan.mjs"></script>

<!-- Verify URL format -->
<!-- Check: https://unpkg.com/@larcjs/core@2.0.0/ to see available files -->
```

### CORS Errors

**Problem:** `Access-Control-Allow-Origin` errors

**Solutions:**

1. **Use CDN that supports CORS** (unpkg.com, jsdelivr.com)
2. **Host files on same origin**
3. **Configure server CORS headers**

---

## CSP Violations

### Scripts Blocked by CSP

**Problem:** `Refused to load the script` error

**Solution:**
```html
<meta http-equiv="Content-Security-Policy"
      content="script-src 'self' https://unpkg.com https://cdn.jsdelivr.net;">
```

### Inline Event Handlers Blocked

**Problem:** `onclick` attributes blocked by CSP

**Solution:**
```javascript
// Instead of onclick attribute, use addEventListener
element.addEventListener('click', handler);
```

---

## Memory Leaks

### Unsubscribed Listeners

**Problem:** Memory grows over time

**Symptoms:**
- Browser slows down
- DevTools Memory shows growth
- Multiple subscriptions for same component

**Solution:**
```javascript
class MyComponent extends HTMLElement {
  connectedCallback() {
    // Save unsubscribe function
    this.unsubscribe = client.subscribe('topic', handler);
  }

  disconnectedCallback() {
    // Clean up!
    this.unsubscribe?.();
  }
}
```

### Circular References in Messages

**Problem:** Memory not being garbage collected

**Solution:**
```javascript
// WRONG: Reference to DOM in message
client.publish({
  topic: 'test',
  data: { element: document.body } // DOM reference
});

// CORRECT: Only serializable data
client.publish({
  topic: 'test',
  data: { elementId: 'body' }
});
```

---

## Debugging Tools

### Enable Debug Mode

```html
<pan-bus debug="true"></pan-bus>
```

### Use Pan Inspector

```html
<pan-inspector></pan-inspector>
```

### Check Bus Statistics

```javascript
// Get bus stats
document.dispatchEvent(new CustomEvent('pan:sys.stats', {
  bubbles: true,
  composed: true
}));

// Listen for response
document.addEventListener('pan:deliver', (e) => {
  if (e.detail.topic === 'pan:sys.stats') {
    console.log('Bus stats:', e.detail.data);
  }
});
```

### Common Debug Commands

```javascript
// Check if bus is ready
console.log('Bus ready:', !!window.panAutoload);

// Check autoloader config
console.log('Config:', window.panAutoload?.config);

// List all custom elements
document.querySelectorAll(':not(:defined)').forEach(el => {
  console.log('Undefined:', el.tagName);
});

// Test topic matching
console.log(PanClient.matches('users.item.1', 'users.*')); // false
console.log(PanClient.matches('users.item.1', 'users.item.*')); // true
```

---

## Browser-Specific Issues

### Safari

- **BroadcastChannel:** Requires iOS 15.4+, macOS 12.3+
- **Constructable Stylesheets:** Requires iOS 16.4+, macOS 13.3+
- **OPFS:** Not yet supported (use IndexedDB fallback)

### Firefox

- **Web Components:** Full support in Firefox 88+
- **ES Modules:** Full support

### Chrome

- Generally best support for all features

---

## Development vs Production Issues

### Works in Dev, Fails in Prod

**Common Causes:**

1. **Bundler issues**
   ```javascript
   // Check bundler preserves ES modules
   // Verify import paths are correct after bundling
   ```

2. **CDN vs local paths**
   ```javascript
   // Development
   window.panAutoload = { baseUrl: '/src/' };

   // Production
   window.panAutoload = { baseUrl: 'https://cdn.example.com/' };
   ```

3. **CSP differences**
   - Development may have relaxed CSP
   - Production may block inline scripts/CDN

---

## Getting Help

### Before Asking for Help

1. Check this troubleshooting guide
2. Search [GitHub Issues](https://github.com/larcjs/core/issues)
3. Check browser console for errors
4. Prepare minimal reproduction

### Creating a Bug Report

Include:
- Browser name and version
- OS and version
- Console errors (full text)
- Network tab errors
- Steps to reproduce
- Minimal code example

### Resources

- [[FAQ]] - Frequently asked questions
- [[API-Reference]] - Full API documentation
- [[Browser-Compatibility]] - Browser support details
- [GitHub Issues](https://github.com/larcjs/core/issues) - Report bugs
- [GitHub Discussions](https://github.com/larcjs/core/discussions) - Ask questions
