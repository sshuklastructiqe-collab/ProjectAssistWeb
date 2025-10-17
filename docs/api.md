# Public APIs

The current codebase exposes no JavaScript modules or public functions. All interactivity is performed via inline `onclick` handlers in `index.html`.

This document proposes a minimal public API to enable growth without frameworks.

## Proposed Module: `app.js`
### Exports
- `init()` — Initializes UI event handlers
- `showTaskManager()` — Opens the Task Manager view/modal
- `showNotes()` — Opens the Notes view
- `showAbout()` — Shows About banner with version

### Example Implementation
```html
<!-- index.html -->
<script type="module">
  import { init } from './app.js';
  init();
</script>
```

```js
// app.js
export function init() {
  document.getElementById('btn-task').addEventListener('click', showTaskManager);
  document.getElementById('btn-notes').addEventListener('click', showNotes);
  document.getElementById('btn-about').addEventListener('click', showAbout);
}

export function showTaskManager() {
  alert('Task Manager feature coming soon!');
}

export function showNotes() {
  alert('Notes feature coming soon!');
}

export function showAbout() {
  alert('Project Assist v1.0 — Created by You!');
}
```

### Usage Notes
- Prefer `addEventListener` over inline `onclick` to keep HTML declarative
- Use semantic `id` attributes for query selection
- Keep the API surface small and cohesive
