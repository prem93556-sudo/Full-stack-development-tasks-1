# Quick Notes

A lightweight full-stack note-taking web app for capturing short notes quickly and saving them persistently in a local SQLite database.

![Screenshot](screenshot.png)

## Built with
Python, Flask, SQLite, HTML, CSS, JavaScript (fetch)

## Run it on your computer
Requirements: Python 3.10 or newer.

Windows (PowerShell):
```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```
macOS / Linux:
```
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```
Open http://127.0.0.1:5000

## API
| Method | Path | What it does |
|---|---|---|
| GET | `/notes` | All notes, newest first (`200 OK`) |
| POST | `/notes` | Save a note: `{"text": "..."}` (`201 Created`, or `400` on invalid/empty/over-1000-char input) |

**Timestamp note:** SQLite `CURRENT_TIMESTAMP` stores timestamps in UTC (`YYYY-MM-DD HH:MM:SS`). The frontend displays each `created_at` value directly as returned by the API without converting it in the browser.

## How the Save flow works
1. Clicking **Save** triggers the form `submit` listener in `static/app.js`, which calls `event.preventDefault()` so the browser does not reload the page.
2. `app.js` disables the Save button and sends a `POST /notes` request with `fetch()` and a JSON body `{"text": "..."}`.
3. `app.py` validates that the body is a JSON object with a non-empty string `text` (after `.strip()`) of at most 1000 characters, returning `400` with `{"error": "..."}` if invalid.
4. Valid notes are inserted into `notes.db` using a parameterised `?` query, committed, and read back by `lastrowid` so Flask can return `201 Created` with `{id, text, created_at}`.
5. On a `201` reply, `app.js` clears the textarea, shows `"Saved"`, and calls `GET /notes` to rebuild the list safely via `textContent` (newest first). On `400` or network errors, `app.js` displays the error message instead.
6. Because notes are stored in the `notes.db` file next to `app.py`, restarting the server preserves every saved note.

## How I tested it
Start the server, then run `python check_notes.py` in another terminal. Then stop and restart the server and run `python check_notes.py --after-restart`.

```text
PASS  GET /notes answers 200 with a JSON list
PASS  POST /notes with empty text is refused with 400
PASS  POST /notes with only spaces is refused with 400
PASS  POST /notes with no text field is refused with 400
PASS  POST /notes with a number instead of text is refused with 400
PASS  POST /notes with a body that is not JSON is refused with 400
PASS  POST /notes with text is accepted (200 or 201)
PASS  POST /notes replies 201 with the saved note (api_contract.md)
PASS  both new notes are in GET /notes
PASS  newest first: the second note comes before the first
PASS  every note has id, text and created_at

7 passed, 0 failed
```

After restarting the server (`python check_notes.py --after-restart`):
```text
PASS  GET /notes answers 200 with a list
PASS  the note saved before the restart is still there

2 passed, 0 failed
```

## Project structure
```
app.py            Flask server, SQLite setup, and API routes
requirements.txt  Python dependencies (Flask)
static/           index.html, app.js, style.css
notes.db          SQLite database file (created automatically on startup)
```

## What I learned
- Validating JSON payloads cleanly on the backend and returning consistent `400` error objects so the frontend can display helpful messages.
- Using parameterised SQLite queries (`?`) and file-backed paths (`Path(__file__).with_name("notes.db")`) so data persists safely across server restarts.
- Updating the DOM with `fetch()` and `textContent` instead of `innerHTML` to avoid page reloads and prevent XSS.

## Credits
- Starter template, API contract, SQLite guide, and checker script provided by VirtualWorks (Task 1: Quick Note Application).
