# Project Assist - API Documentation

## Table of Contents
1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [HTML Components](#html-components)
4. [JavaScript APIs](#javascript-apis)
5. [CSS Styling API](#css-styling-api)
6. [Usage Examples](#usage-examples)
7. [Customization Guide](#customization-guide)
8. [Browser Compatibility](#browser-compatibility)

---

## Overview

**Project Assist** is a simple web dashboard designed for Outlook integration. It provides a clean, modern interface with a dark theme and placeholder functionality for task management, notes, and project information.

### Features
- Modern dark-themed UI
- Responsive design
- Interactive button components
- Extensible architecture for future features

---

## Project Structure

```
ProjectAssistWeb/
├── index.html          # Main application file
└── README.md          # Project description
```

---

## HTML Components

### Document Structure

The application uses a standard HTML5 document structure with embedded CSS and JavaScript.

#### `<head>` Section

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Project Assist</title>
```

**Components:**
- **charset**: UTF-8 encoding for international character support
- **viewport**: Ensures proper responsive behavior on mobile devices
- **title**: Page title displayed in browser tab

---

### Main Content Components

#### 1. Page Title Component

```html
<h1>Welcome to Project Assist</h1>
```

**Description:** Main heading that welcomes users to the application.

**Properties:**
- **Tag:** `<h1>`
- **Text Content:** "Welcome to Project Assist"
- **Styling:** Uses `#9cdcfe` color with 30px bottom margin

---

#### 2. Task Manager Button

```html
<button onclick="alert('Task Manager feature coming soon!')">Open Task Manager</button>
```

**Description:** Interactive button that will open the task management feature (currently shows placeholder alert).

**Properties:**
- **Tag:** `<button>`
- **Event Handler:** `onclick`
- **Label:** "Open Task Manager"
- **Current Behavior:** Displays alert message

**Future Implementation:**
```javascript
// Replace onclick attribute with:
onclick="openTaskManager()"

// Then implement:
function openTaskManager() {
  // Navigate to task manager view
  // or open task manager modal
}
```

---

#### 3. Notes Button

```html
<button onclick="alert('Notes feature coming soon!')">View Notes</button>
```

**Description:** Interactive button that will display user notes (currently shows placeholder alert).

**Properties:**
- **Tag:** `<button>`
- **Event Handler:** `onclick`
- **Label:** "View Notes"
- **Current Behavior:** Displays alert message

**Future Implementation:**
```javascript
// Replace onclick attribute with:
onclick="openNotes()"

// Then implement:
function openNotes() {
  // Navigate to notes view
  // or open notes modal
}
```

---

#### 4. About Button

```html
<button onclick="alert('Project Assist v1.0 — Created by You!')">About</button>
```

**Description:** Interactive button that displays application information.

**Properties:**
- **Tag:** `<button>`
- **Event Handler:** `onclick`
- **Label:** "About"
- **Current Behavior:** Displays version and creator information

**Future Implementation:**
```javascript
// Replace onclick attribute with:
onclick="showAbout()"

// Then implement:
function showAbout() {
  // Show detailed about modal with:
  // - Version information
  // - Credits
  // - License
  // - Contact information
}
```

---

## JavaScript APIs

### Current Event Handlers

The application currently uses inline JavaScript event handlers. Below are the documented behaviors:

#### `alert(message)` Function

**Native JavaScript function used for user notifications.**

**Syntax:**
```javascript
alert(message)
```

**Parameters:**
- `message` (string): The message to display in the alert dialog

**Usage in Project:**
1. Task Manager notification
2. Notes notification
3. About information display

---

### Recommended JavaScript API Structure

For future development, implement these functions:

#### `openTaskManager()`

**Purpose:** Opens the task management interface.

**Syntax:**
```javascript
function openTaskManager() {
  // Implementation
}
```

**Example Implementation:**
```javascript
function openTaskManager() {
  // Option 1: Navigate to new page
  window.location.href = 'tasks.html';
  
  // Option 2: Show modal
  const modal = document.createElement('div');
  modal.className = 'task-modal';
  modal.innerHTML = `
    <div class="modal-content">
      <h2>Task Manager</h2>
      <div id="task-list"></div>
      <button onclick="closeModal()">Close</button>
    </div>
  `;
  document.body.appendChild(modal);
}
```

**Returns:** `void`

---

#### `openNotes()`

**Purpose:** Opens the notes interface.

**Syntax:**
```javascript
function openNotes() {
  // Implementation
}
```

**Example Implementation:**
```javascript
function openNotes() {
  // Fetch and display user notes
  fetch('/api/notes')
    .then(response => response.json())
    .then(notes => {
      displayNotes(notes);
    })
    .catch(error => {
      console.error('Error loading notes:', error);
      alert('Unable to load notes');
    });
}

function displayNotes(notes) {
  // Create and show notes interface
  const notesContainer = document.createElement('div');
  notesContainer.className = 'notes-container';
  notesContainer.innerHTML = notes.map(note => `
    <div class="note">
      <h3>${note.title}</h3>
      <p>${note.content}</p>
    </div>
  `).join('');
  document.body.appendChild(notesContainer);
}
```

**Returns:** `void`

---

#### `showAbout()`

**Purpose:** Displays detailed application information.

**Syntax:**
```javascript
function showAbout() {
  // Implementation
}
```

**Example Implementation:**
```javascript
function showAbout() {
  const aboutInfo = {
    version: '1.0',
    created: 'You',
    description: 'Simple web dashboard for Outlook integration',
    license: 'MIT',
    repository: 'github.com/youruser/ProjectAssistWeb'
  };
  
  const aboutHTML = `
    <div class="about-modal">
      <h2>About Project Assist</h2>
      <p><strong>Version:</strong> ${aboutInfo.version}</p>
      <p><strong>Created by:</strong> ${aboutInfo.created}</p>
      <p><strong>Description:</strong> ${aboutInfo.description}</p>
      <p><strong>License:</strong> ${aboutInfo.license}</p>
      <button onclick="closeAbout()">Close</button>
    </div>
  `;
  
  document.body.insertAdjacentHTML('beforeend', aboutHTML);
}
```

**Returns:** `void`

---

## CSS Styling API

### Global Styles

#### Body Styles

**Selector:** `body`

**Properties:**
```css
font-family: Segoe UI, sans-serif;
background-color: #1e1e1e;
color: white;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
height: 100vh;
```

**Description:** Creates a centered, full-viewport dark-themed layout.

**Usage:**
- Applies to entire page
- Centers all content vertically and horizontally
- Sets default font and color scheme

---

#### Heading Styles

**Selector:** `h1`

**Properties:**
```css
margin-bottom: 30px;
color: #9cdcfe;
```

**Description:** Styles the main heading with light blue color and spacing.

**Color Value:** `#9cdcfe` (Light cyan-blue)

**Customization Example:**
```css
h1 {
  margin-bottom: 30px;
  color: #9cdcfe;
  font-size: 2.5rem;          /* Adjust size */
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);  /* Add shadow */
  letter-spacing: 1px;        /* Adjust spacing */
}
```

---

#### Button Styles

**Selector:** `button`

**Properties:**
```css
background-color: #0078d7;
border: none;
color: white;
padding: 12px 20px;
margin: 10px;
border-radius: 8px;
cursor: pointer;
font-size: 14px;
```

**Description:** Creates modern, rounded buttons with Microsoft blue color.

**Color Scheme:**
- Default: `#0078d7` (Microsoft Blue)
- Hover: `#005a9e` (Darker blue)

**States:**
- **Default:** Blue background with white text
- **Hover:** Darker blue background (`:hover`)

**Customization Example:**
```css
/* Create button variants */
button.primary {
  background-color: #0078d7;
}

button.secondary {
  background-color: #6c757d;
}

button.success {
  background-color: #28a745;
}

button.danger {
  background-color: #dc3545;
}

/* Add transitions */
button {
  transition: all 0.3s ease;
  transform: scale(1);
}

button:hover {
  transform: scale(1.05);
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}
```

---

#### Button Hover State

**Selector:** `button:hover`

**Properties:**
```css
background-color: #005a9e;
```

**Description:** Darkens button color on mouse hover for visual feedback.

---

## Usage Examples

### Basic Setup

1. **Clone or download the project:**
```bash
git clone <repository-url>
cd ProjectAssistWeb
```

2. **Open in browser:**
```bash
# Option 1: Double-click index.html
# Option 2: Use a local server
python -m http.server 8000
# Then navigate to http://localhost:8000
```

---

### Extending the Application

#### Adding a New Button

```html
<!-- Add this in the body section, after existing buttons -->
<button onclick="newFeature()">New Feature</button>
```

```javascript
// Add this in a <script> tag before </body>
function newFeature() {
  console.log('New feature activated');
  // Your implementation here
}
```

---

#### Creating a Modal Dialog

```javascript
function createModal(title, content) {
  const modal = document.createElement('div');
  modal.style.cssText = `
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.8);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
  `;
  
  modal.innerHTML = `
    <div style="
      background-color: #2d2d2d;
      padding: 30px;
      border-radius: 10px;
      max-width: 500px;
      color: white;
    ">
      <h2>${title}</h2>
      <div>${content}</div>
      <button onclick="this.closest('div').parentElement.remove()">Close</button>
    </div>
  `;
  
  document.body.appendChild(modal);
}

// Usage
createModal('My Modal', '<p>This is a modal dialog!</p>');
```

---

#### Integrating with Outlook API

```javascript
// Example: Fetching Outlook emails
async function fetchOutlookEmails() {
  try {
    const response = await fetch('https://graph.microsoft.com/v1.0/me/messages', {
      headers: {
        'Authorization': 'Bearer YOUR_ACCESS_TOKEN'
      }
    });
    
    const data = await response.json();
    displayEmails(data.value);
  } catch (error) {
    console.error('Error fetching emails:', error);
    alert('Unable to fetch emails');
  }
}

function displayEmails(emails) {
  const emailList = emails.map(email => `
    <div class="email-item">
      <strong>${email.subject}</strong>
      <p>From: ${email.from.emailAddress.address}</p>
      <p>${email.bodyPreview}</p>
    </div>
  `).join('');
  
  createModal('Outlook Emails', emailList);
}
```

---

#### Adding Local Storage Support

```javascript
// Save data
function saveToStorage(key, data) {
  localStorage.setItem(key, JSON.stringify(data));
}

// Load data
function loadFromStorage(key) {
  const data = localStorage.getItem(key);
  return data ? JSON.parse(data) : null;
}

// Example: Save and load tasks
function saveTasks(tasks) {
  saveToStorage('tasks', tasks);
}

function loadTasks() {
  return loadFromStorage('tasks') || [];
}

// Usage
const tasks = [
  { id: 1, title: 'Complete documentation', done: false },
  { id: 2, title: 'Add new features', done: false }
];
saveTasks(tasks);

const loadedTasks = loadTasks();
console.log(loadedTasks);
```

---

## Customization Guide

### Changing the Color Scheme

#### Light Theme Example

```css
body {
  background-color: #ffffff;  /* White background */
  color: #333333;             /* Dark text */
}

h1 {
  color: #0078d7;             /* Blue heading */
}

button {
  background-color: #0078d7;
  color: white;
}

button:hover {
  background-color: #005a9e;
}
```

---

#### Custom Brand Colors

```css
:root {
  --primary-color: #6a1b9a;      /* Purple */
  --primary-hover: #4a148c;
  --background: #1a1a2e;
  --text-color: #eaeaea;
  --heading-color: #bb86fc;
}

body {
  background-color: var(--background);
  color: var(--text-color);
}

h1 {
  color: var(--heading-color);
}

button {
  background-color: var(--primary-color);
}

button:hover {
  background-color: var(--primary-hover);
}
```

---

### Responsive Design Enhancements

```css
/* Add media queries for mobile devices */
@media (max-width: 768px) {
  body {
    padding: 20px;
  }
  
  h1 {
    font-size: 1.5rem;
    text-align: center;
  }
  
  button {
    width: 100%;
    margin: 5px 0;
  }
}

/* Tablet styles */
@media (min-width: 769px) and (max-width: 1024px) {
  button {
    width: 45%;
    display: inline-block;
  }
}
```

---

### Adding Icons

```html
<!-- Add Font Awesome in <head> -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">

<!-- Update buttons with icons -->
<button onclick="alert('Task Manager feature coming soon!')">
  <i class="fas fa-tasks"></i> Open Task Manager
</button>
<button onclick="alert('Notes feature coming soon!')">
  <i class="fas fa-sticky-note"></i> View Notes
</button>
<button onclick="alert('Project Assist v1.0 — Created by You!')">
  <i class="fas fa-info-circle"></i> About
</button>
```

```css
/* Style icons */
button i {
  margin-right: 8px;
}
```

---

## Browser Compatibility

### Supported Browsers

| Browser | Minimum Version | Status |
|---------|----------------|---------|
| Chrome  | 90+            | ✅ Full Support |
| Firefox | 88+            | ✅ Full Support |
| Safari  | 14+            | ✅ Full Support |
| Edge    | 90+            | ✅ Full Support |
| Opera   | 76+            | ✅ Full Support |

### Features Used

- **CSS Flexbox**: Supported in all modern browsers
- **HTML5**: Standard compliance
- **ES5 JavaScript**: Universal compatibility
- **CSS3 (border-radius, hover)**: Widely supported

### Fallbacks

For older browsers, consider:

```html
<!-- Add in <head> for IE compatibility -->
<!--[if lt IE 9]>
<script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
<![endif]-->
```

```css
/* CSS fallback for older browsers */
button {
  background-color: #0078d7;
  border-radius: 8px;
  -webkit-border-radius: 8px;  /* Safari older versions */
  -moz-border-radius: 8px;     /* Firefox older versions */
}
```

---

## API Integration Examples

### Microsoft Graph API (Outlook)

```javascript
// Initialize MSAL (Microsoft Authentication Library)
const msalConfig = {
  auth: {
    clientId: "YOUR_CLIENT_ID",
    authority: "https://login.microsoftonline.com/common",
    redirectUri: window.location.origin
  }
};

const msalInstance = new msal.PublicClientApplication(msalConfig);

// Login
async function loginToOutlook() {
  try {
    const loginResponse = await msalInstance.loginPopup({
      scopes: ["user.read", "mail.read"]
    });
    console.log("Login successful:", loginResponse);
    return loginResponse;
  } catch (error) {
    console.error("Login failed:", error);
  }
}

// Get emails
async function getEmails() {
  const account = msalInstance.getAllAccounts()[0];
  const tokenResponse = await msalInstance.acquireTokenSilent({
    scopes: ["mail.read"],
    account: account
  });
  
  const response = await fetch('https://graph.microsoft.com/v1.0/me/messages', {
    headers: {
      'Authorization': `Bearer ${tokenResponse.accessToken}`
    }
  });
  
  const data = await response.json();
  return data.value;
}
```

---

## Performance Optimization

### Best Practices

1. **Minimize Reflows:**
```javascript
// Bad: Multiple reflows
for (let i = 0; i < items.length; i++) {
  document.body.appendChild(createButton(items[i]));
}

// Good: Single reflow
const fragment = document.createDocumentFragment();
for (let i = 0; i < items.length; i++) {
  fragment.appendChild(createButton(items[i]));
}
document.body.appendChild(fragment);
```

2. **Event Delegation:**
```javascript
// Instead of adding listeners to each button
document.body.addEventListener('click', function(e) {
  if (e.target.matches('button[data-action="task"]')) {
    openTaskManager();
  } else if (e.target.matches('button[data-action="notes"]')) {
    openNotes();
  }
});
```

3. **CSS Optimization:**
```css
/* Use transform for animations (GPU accelerated) */
button {
  transition: transform 0.3s ease;
}

button:hover {
  transform: scale(1.05);  /* Better than changing width/height */
}
```

---

## Security Considerations

### Input Validation

```javascript
function sanitizeInput(input) {
  const div = document.createElement('div');
  div.textContent = input;
  return div.innerHTML;
}

// Usage
function displayUserContent(content) {
  const sanitized = sanitizeInput(content);
  document.getElementById('content').innerHTML = sanitized;
}
```

### Content Security Policy

Add to `<head>`:
```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';">
```

---

## Testing Guide

### Unit Testing with Jest

```javascript
// test.js
describe('Project Assist Functions', () => {
  test('openTaskManager should create modal', () => {
    document.body.innerHTML = '<div id="app"></div>';
    openTaskManager();
    expect(document.querySelector('.task-modal')).toBeTruthy();
  });
  
  test('sanitizeInput should escape HTML', () => {
    const input = '<script>alert("xss")</script>';
    const output = sanitizeInput(input);
    expect(output).not.toContain('<script>');
  });
});
```

### Manual Testing Checklist

- [ ] All buttons respond to clicks
- [ ] Alert messages display correctly
- [ ] Page renders correctly on mobile devices
- [ ] Page renders correctly on desktop browsers
- [ ] Hover effects work on all buttons
- [ ] Page is accessible via keyboard navigation

---

## Accessibility (a11y)

### ARIA Labels

```html
<button onclick="alert('Task Manager feature coming soon!')" 
        aria-label="Open Task Manager - Feature coming soon">
  Open Task Manager
</button>
```

### Keyboard Navigation

```javascript
// Add keyboard support
document.addEventListener('keydown', function(e) {
  if (e.key === 'Enter' || e.key === ' ') {
    if (e.target.matches('button')) {
      e.target.click();
    }
  }
});
```

### Screen Reader Support

```html
<!-- Add skip to content link -->
<a href="#main-content" class="skip-link">Skip to main content</a>

<main id="main-content">
  <h1>Welcome to Project Assist</h1>
  <!-- Content -->
</main>
```

---

## Version History

### v1.0 (Current)
- Initial release
- Basic dashboard interface
- Three placeholder buttons (Tasks, Notes, About)
- Dark theme UI
- Responsive layout foundation

### Planned Features (v1.1)
- Task management functionality
- Notes system
- Outlook integration
- User authentication
- Data persistence

---

## Support & Contributing

### Getting Help
- Check this documentation first
- Review the code comments
- Create an issue in the repository

### Contributing
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## License

This project is available for use under the MIT License.

---

## Contact

For questions or support, please contact the project maintainer.

---

**Last Updated:** 2025-10-17
**Documentation Version:** 1.0.0
