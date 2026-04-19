# Todo App

A simple, reactive todo app built with React (via CDN) in a single `index.html` file. No build step required.

## Live Demo

<!-- Replace this after you deploy to GitHub Pages -->
**Live link:** `https://<your-username>.github.io/<your-repo-name>/`

**Repo link:** `https://github.com/<your-username>/<your-repo-name>`

## Features

| # | Feature | Implementation |
|---|---------|----------------|
| 1 | View todos | List renders directly from the `todos` state array |
| 2 | Add todos | Button `onClick` **and** Enter key; input clears after add |
| 3 | Edit todos | Dedicated edit input appears only while editing (no `prompt`/`alert`, no `contenteditable`, not reusing the add input) |
| 4 | Complete todos | Checkbox toggles `completed` field on the todo object |
| 5 | Delete todos | Delete button removes the object from the array |
| 6 | Remaining count | Derived from `todos.filter(t => !t.completed).length` — reactive |
| 7 | Clear completed | "Clear completed todos" button removes all `completed: true` items |
| 8 | Single source of truth | Everything is an array of `{ id, text, completed }` objects |

## How to Run Locally

Just open `index.html` in any modern browser. That's it.

```bash
# Or serve it with any static server, e.g.:
python3 -m http.server 8000
# then visit http://localhost:8000
```

## How to Host on GitHub Pages

1. Create a new repository on GitHub (e.g., `todo-app`).
2. Place `index.html` in the **root** of the repo.
3. Commit and push:

   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial commit: todo app"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo-name>.git
   git push -u origin main
   ```

4. On GitHub, go to **Settings → Pages**.
5. Under **Source**, select **Deploy from a branch**.
6. Choose the `main` branch and the `/ (root)` folder, then click **Save**.
7. Wait ~1 minute — your site will be live at:
   `https://<your-username>.github.io/<your-repo-name>/`

## File Structure

```
/
├── index.html   # The entire app (React via CDN + inline styles)
└── README.md    # This file
```

## Tech Used

- React 18 (via unpkg CDN)
- Babel Standalone (for in-browser JSX)
- Plain CSS (no framework)
