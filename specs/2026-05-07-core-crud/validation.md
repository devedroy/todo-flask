# Validation — Phase 1: Core CRUD

## Merge Criteria

This phase is done when every item in the smoke test checklist below passes manually. No automated tests are required at this stage (those land in Phase 4).

---

## Smoke Test Checklist

### Setup
- [ ] `python app.py` starts with no errors or warnings
- [ ] Navigating to `http://localhost:5000` loads the page without errors

### Create
- [ ] Typing a title and submitting the form adds the task to the list
- [ ] Submitting an empty form does NOT add a task (validation rejects it)
- [ ] After submit, the page redirects back to `/` (no duplicate submit on refresh)

### Read
- [ ] All existing tasks appear on the page
- [ ] Tasks are ordered newest first

### Toggle
- [ ] Clicking the done button on a pending task marks it done (visual change)
- [ ] Clicking it again marks it pending again
- [ ] The done state is reflected correctly after a manual page refresh

### Delete
- [ ] Clicking delete removes the task from the list
- [ ] The task does not reappear after a page refresh

### Persistence
- [ ] Stop the server (`Ctrl-C`) and restart it with `python app.py`
- [ ] All tasks (and their done state) are still present after restart

---

## What Does NOT Need to Pass

- No responsive/mobile layout check
- No cross-browser testing
- No performance benchmarks
- No automated pytest suite (Phase 4)

---

## How to Record Completion

Check off every box above. Once all pass, the branch is ready to merge into `main`.
