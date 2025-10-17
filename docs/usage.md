# Usage & Examples

## Run locally
Open `index.html` directly in your browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

No server is required.

## Example: Migrate inline handlers to module
1. Add `id` attributes to buttons in `index.html`:
```html
<button id="btn-task">Open Task Manager</button>
<button id="btn-notes">View Notes</button>
<button id="btn-about">About</button>
```
2. Remove inline `onclick` attributes.
3. Create `app.js` with exported functions (see `docs/api.md`).
4. Import and run `init()` from `index.html` using `type="module"`.

## Example: Styling extraction
Create `styles.css` and move the styles from `<style>` into it, then link:
```html
<link rel="stylesheet" href="styles.css">
```
