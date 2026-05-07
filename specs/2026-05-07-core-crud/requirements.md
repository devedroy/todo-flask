# Requirements — Phase 1: Core CRUD

## Scope

Build a working todo list from scratch. A user can add tasks, see them listed, mark them done, and delete them. All data persists across server restarts.

## Data Model

Single table: `todo`

| Column       | Type     | Notes                        |
|-------------|----------|------------------------------|
| `id`         | INTEGER  | Primary key, auto-increment  |
| `title`      | TEXT     | Required, non-empty          |
| `done`       | BOOLEAN  | Defaults to false            |
| `created_at` | DATETIME | Set on insert, not editable  |

**Locked decisions:**
- Title is the only user-facing field — no priority, no due date, no tags (those are later phases)
- Schema changes in later phases will use migrations, not rewrites

## Functional Requirements

1. **Add a task** — A form with a single text input submits via POST. Empty titles are rejected. After submit, redirect to `/`.
2. **List tasks** — `GET /` renders all tasks, newest first. Pending and done tasks are shown together.
3. **Toggle done** — A POST to `/toggle/<id>` flips the `done` flag and redirects to `/`.
4. **Delete a task** — A POST to `/delete/<id>` removes the record and redirects to `/`.

## Out of Scope for This Phase

- User authentication
- Inline editing of task titles
- Filtering / sorting UI
- Due dates, priorities, or categories
- Automated tests (Phase 4)

## References

- `specs/mission.md` — single user, fast capture, nothing gets lost
- `specs/tech-stack.md` — Flask + SQLite + Jinja2 + vanilla CSS/JS
