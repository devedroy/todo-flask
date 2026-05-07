# Implementation Plan — Phase 1: Core CRUD

Task groups are ordered by feature slice. Complete each group before moving to the next.

---

## Group 1 — Scaffold & Persistence

1. Create `app.py` with a minimal Flask app and `db.init_app()` call
2. Create `models.py` with the `Todo` model (`id`, `title`, `done`, `created_at`)
3. Create `todos.db` via `db.create_all()` in an app context (or a `flask shell` command)
4. Add `static/style.css` (empty file, ready for Group 4)
5. Add `static/main.js` (empty file, ready later)
6. Add `templates/` directory with a placeholder `index.html`

**Checkpoint:** `python app.py` starts without errors; `todos.db` is created on disk.

---

## Group 2 — Create a Task

7. Add `POST /add` route that reads `title` from the form, validates it is non-empty, inserts a `Todo`, and redirects to `/`
8. Add the add-task form to `index.html` (single text input + submit button)

**Checkpoint:** Submit the form → task row appears in `todos.db`.

---

## Group 3 — Read / List Tasks

9. Add `GET /` route that queries all todos ordered by `created_at DESC` and passes them to the template
10. Render the task list in `index.html` (loop over todos, show title and done state)

**Checkpoint:** Tasks added in Group 2 appear on the page after refresh.

---

## Group 4 — Toggle Done

11. Add `POST /toggle/<id>` route that flips `todo.done` and redirects to `/`
12. Add a toggle button/checkbox to each task row in the template
13. Style done tasks visually (e.g., `text-decoration: line-through`)

**Checkpoint:** Clicking toggle changes the task's appearance; state persists on refresh.

---

## Group 5 — Delete a Task

14. Add `POST /delete/<id>` route that deletes the record and redirects to `/`
15. Add a delete button to each task row in the template

**Checkpoint:** Clicking delete removes the task from the page and the DB.

---

## Group 6 — Layout & CSS

16. Write `static/style.css`: page layout, form styles, task list, done/active states, basic readability
17. Link the stylesheet in `index.html`
18. Verify the page is usable on a normal browser window (no responsiveness required yet)

**Checkpoint:** The page looks clean and readable without relying on browser defaults.
