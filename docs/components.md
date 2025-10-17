# Components

This project currently includes a single static HTML page (`index.html`) with three interactive elements (buttons). While there is no component system or framework, we treat each button as a conceptual component to facilitate future evolution.

## Button: Task Manager
- Selector: `button:nth-of-type(1)`
- Behavior: `onclick` triggers `alert('Task Manager feature coming soon!')`
- Purpose: Placeholder for a future task management view

### Example: Replace alert with modal
```html
<!-- Add near </body> -->
<div id="task-modal" hidden>
  <div class="modal">
    <h2>Task Manager</h2>
    <p>Coming soon</p>
    <button id="close-task">Close</button>
  </div>
</div>
<script>
  const modal = document.getElementById('task-modal');
  const closeBtn = document.getElementById('close-task');
  document.querySelector('button:nth-of-type(1)').onclick = () => { modal.hidden = false; };
  closeBtn.onclick = () => { modal.hidden = true; };
</script>
```

## Button: Notes
- Selector: `button:nth-of-type(2)`
- Behavior: `onclick` triggers `alert('Notes feature coming soon!')`
- Purpose: Placeholder for a future notes view

### Example: Navigate to a notes section
```html
<section id="notes" hidden>
  <h2>Notes</h2>
  <textarea rows="6" cols="40" placeholder="Type here..."></textarea>
</section>
<script>
  const notesSection = document.getElementById('notes');
  document.querySelector('button:nth-of-type(2)').onclick = () => {
    notesSection.hidden = false;
  };
</script>
```

## Button: About
- Selector: `button:nth-of-type(3)`
- Behavior: `onclick` triggers `alert('Project Assist v1.0 — Created by You!')`
- Purpose: Shows basic version/about info

### Example: Replace alert with an inline banner
```html
<div id="about" hidden class="banner">Project Assist v1.0 — Created by You!</div>
<script>
  const aboutBanner = document.getElementById('about');
  document.querySelector('button:nth-of-type(3)').onclick = () => {
    aboutBanner.hidden = false;
  };
</script>
```

## Styling
All styles are inline within `index.html`'s `<style>` tag. For scalable projects, consider extracting to `styles.css`.
