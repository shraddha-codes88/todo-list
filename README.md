# Todo List App

A clean, responsive todo list app built with HTML, CSS, and JavaScript. Tasks are saved automatically in browser local storage.

## Features

- Add new tasks
- Mark tasks as active or completed
- Delete individual tasks
- Filter tasks by All, Active, or Completed
- Clear all completed tasks
- Automatically persist tasks between visits
- Responsive desktop and mobile layout

## Run Locally

The app requires no dependencies or build step.

1. Clone or download this repository.
2. Open `index.html` in a web browser.

Alternatively, serve the project with a local HTTP server:

```powershell
python -m http.server 4173
```

Then visit `http://localhost:4173`.

## Project Files

- `index.html` - Page structure and app markup
- `styles.css` - Layout, theme, and responsive styles
- `script.js` - Task creation, filtering, persistence, and interactions

## Data Storage

Tasks are stored under the `todos` key in browser local storage. Clearing browser site data removes the saved tasks.
