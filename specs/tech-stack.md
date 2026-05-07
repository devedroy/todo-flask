# Tech Stack

## Backend

- **Flask** (Python) — lightweight web framework serving both the API and HTML pages
- **SQLite** — single-file database; no server needed, fits perfectly for a personal app
- **SQLAlchemy** (or raw sqlite3) — database access layer

## Frontend

- **HTML** — server-rendered templates via Jinja2
- **CSS** — plain CSS, no framework; kept minimal and readable
- **JavaScript** — vanilla JS only, for lightweight interactivity (e.g., inline editing, optimistic UI)

## Project Layout

```
TodoApp/
├── app.py              # Flask application entry point
├── models.py           # Data models / DB schema
├── templates/          # Jinja2 HTML templates
│   └── index.html
├── static/
│   ├── style.css
│   └── main.js
├── todos.db            # SQLite database (generated at runtime)
└── specs/              # This constitution
```

## Rationale

No build tools, no package bundler, no frontend framework. The stack is intentionally minimal — easy to run, easy to read, and fast to ship. A single `python app.py` starts everything.
