# Usage & Examples

## Running Locally
Open `index.html` in a browser.

## Modifying the UI
- Change the header text in `index.html` line 38.
- Update button labels or actions on lines 39–41.

```38:43:/workspace/index.html
  <h1>Welcome to Project Assist</h1>
  <button onclick="alert('Task Manager feature coming soon!')">Open Task Manager</button>
  <button onclick="alert('Notes feature coming soon!')">View Notes</button>
  <button onclick="alert('Project Assist v1.0 — Created by You!')">About</button>
```

## Future JavaScript Modules
When modules are added under `src/`, import and use them like:

```javascript
import { openTaskManager } from './src/taskManager.js';

document.querySelector('#taskBtn').addEventListener('click', openTaskManager);
```
