# Components

The project currently defines UI elements within `index.html`. While there are no reusable JavaScript components, the following UI elements are present and considered the public surface for end-users:

## Welcome Header
- Selector: `h1`
- Purpose: Displays the app title.
- Text: "Welcome to Project Assist"

### Usage
Included directly in `index.html`. Customize the text by editing the contents of the `<h1>` tag.

```38:41:/workspace/index.html
  <h1>Welcome to Project Assist</h1>
  <button onclick="alert('Task Manager feature coming soon!')">Open Task Manager</button>
  <button onclick="alert('Notes feature coming soon!')">View Notes</button>
```

## Buttons
Three buttons trigger placeholder alerts and represent future features:

### Task Manager Button
- Selector: `button:nth-of-type(1)`
- Label: "Open Task Manager"
- Action: `onclick="alert('Task Manager feature coming soon!')"`

### Notes Button
- Selector: `button:nth-of-type(2)`
- Label: "View Notes"
- Action: `onclick="alert('Notes feature coming soon!')"`

### About Button
- Selector: `button:nth-of-type(3)`
- Label: "About"
- Action: `onclick="alert('Project Assist v1.0 — Created by You!')"`

### Usage
Buttons are inline in `index.html`. Modify labels and actions directly on the `<button>` elements.
