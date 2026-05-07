# Roadmap

Each phase is a shippable increment. Complete phase N before starting phase N+1.

---

## Phase 1 — Core CRUD

**Goal:** A working todo list, end to end.

- [ ] Project scaffold: Flask app, SQLite DB, folder structure
- [ ] Data model: `Todo` with `id`, `title`, `done`, `created_at`
- [ ] Create a task (form submit → POST → redirect)
- [ ] Read all tasks (GET `/` → render list)
- [ ] Mark a task done / undone (toggle)
- [ ] Delete a task
- [ ] Basic HTML layout and CSS (readable, not fancy)

**Done when:** You can add, complete, and delete tasks, and they survive a server restart.

---

## Phase 2 — Polish & UX

**Goal:** Make it pleasant to use daily.

- [ ] Separate views for active vs. completed tasks
- [ ] Edit a task title inline
- [ ] Empty-state message when no tasks exist
- [ ] Keyboard shortcut to focus the add-task input
- [ ] Visual feedback on actions (CSS transitions, focus states)

---

## Phase 3 — Organization

**Goal:** Handle more than a handful of tasks gracefully.

- [ ] Due dates (optional field)
- [ ] Sort / filter (by date, by status)
- [ ] Simple categories or tags

---

## Phase 4 — Quality & Hardening

**Goal:** Code you're proud of.

- [ ] Input validation and error messages
- [ ] Basic tests (pytest) for model logic and routes
- [ ] Graceful 404 / 500 error pages
- [ ] README with setup instructions
