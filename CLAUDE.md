# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page TODO application built with vanilla HTML, CSS, and JavaScript. The entire application is contained in a single `index.html` file for simplicity and ease of deployment.

## Running the Application

```bash
open index.html
```

Or simply open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge).

## Architecture

### Single-File Structure
- All HTML, CSS, and JavaScript are contained in `index.html`
- No build process or dependencies required
- No server needed - runs entirely in the browser

### Key Components

**TodoApp Class** (`index.html:150+`)
- Main application controller
- Manages state and DOM manipulation
- Handles all user interactions

**Data Storage**
- Uses browser's `localStorage` for persistence
- Data structure: Array of todo objects with `id`, `text`, `completed`, `createdAt` properties
- Key: `'todos'`

**UI Features**
- Input field and add button for creating todos
- Filter buttons (all/active/completed)
- Checkbox for toggling completion status
- Delete button for each todo item
- Real-time statistics display

### State Management
- In-memory array (`this.todos`) as single source of truth
- Automatic localStorage sync on every state change
- Filter state (`this.currentFilter`) controls which todos are displayed

## Modifying the Application

### Adding New Features

When adding features, maintain the single-file structure unless complexity requires separation.

**CSS Styles** (`index.html:8-145`)
- Uses CSS custom properties for consistent theming
- All animations and transitions defined here
- Responsive design with flexbox

**JavaScript Logic** (`index.html:150-290`)
- TodoApp class encapsulates all functionality
- Use `saveTodos()` after any state modifications
- Call `render()` to update the UI

### Common Modifications

**Changing Colors:**
- Modify gradient in `body` styles (line ~19)
- Update button gradient (line ~56)
- Adjust accent color for checkboxes (line ~135)

**Adding Todo Properties:**
1. Update todo object structure in `addTodo()` method
2. Modify `render()` method to display new properties
3. Ensure `saveTodos()` persists the changes

**Adding New Filters:**
1. Add button in HTML filter-container
2. Add case in `getFilteredTodos()` method
3. Update filter button event listeners

## Data Persistence

The application automatically saves to localStorage on every change. No manual save action required.

**Storage format:**
```javascript
[
  {
    id: 1234567890,
    text: "Task description",
    completed: false,
    createdAt: "2026-01-04T..."
  }
]
```

To clear all data: Open browser DevTools Console and run `localStorage.removeItem('todos')`
