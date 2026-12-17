# Team Calendar

[한국어 문서](README.ko.md) | **Application UI:** Korean

A lightweight internal web application for coordinating shared schedules, work items, and team TODOs. It combines a calendar, a drag-and-drop Kanban board, and a token-protected administration view in one FastAPI application.

![Team Calendar calendar and TODO dashboard](https://raw.githubusercontent.com/BaeDoge/backup/main/261217_images_and_trouble/share-calender/main.png)

## Features

### Calendar and collaboration
- Monthly and weekly calendar views
- Shared and personal events with categories for SR, CM, meetings, leave, and other items
- Environment, assignee, and ticket metadata for operational work
- Event comments and file attachments
- Natural-language date and time parsing for quick event registration

### Team TODO and Kanban
- Personal and shared TODOs with due dates, notes, assignees, and status
- Drag-and-drop workflow across To do, In progress, Blocked, Done, and Trash
- Per-assignee board columns, edit dialogs, and paginated views for long columns
- Completed-item history and soft-delete recovery

![Team Calendar Kanban board](https://raw.githubusercontent.com/BaeDoge/backup/main/261217_images_and_trouble/share-calender/main.png)

### Administration and operations
- Read-only browsing of users, events, TODOs, comments, attachments, and activity logs
- Soft deletion and supported restore operations
- Rotating application log files
- SQLite WAL mode, foreign-key enforcement, and basic schema migrations
- Administrator endpoints protected by a server-side `CALENDAR_ADMIN_TOKEN`

![Team Calendar administration view](https://raw.githubusercontent.com/BaeDoge/backup/main/261217_images_and_trouble/share-calender/admin.png)

## Architecture

![Team Calendar architecture](docs/diagrams/team-calendar-architecture.svg)

The browser loads the calendar, Kanban, and admin pages from FastAPI. Calendar and TODO APIs use the browser-generated user ID; admin APIs use a separate administrator token supplied in the `X-Admin-Token` request header. SQLite stores structured records and `data/uploads/` stores attachment files.

## Technology

| Area | Stack |
| --- | --- |
| Backend | Python 3.11+, FastAPI, Pydantic |
| Database | SQLite with WAL mode and foreign keys |
| Templates and UI | Server-rendered HTML, CSS, JavaScript |
| Runtime | uv, Uvicorn |
| File uploads | FastAPI multipart upload support |

## Requirements

- Python 3.11 or later
- uv

## Install and run

```bash
git clone https://github.com/BaeDoge/python-share-calender.git
cd python-share-calender
uv sync
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000.

To access the application from another machine on a trusted network, configure the bind host and firewall rules for your environment. Do not expose the service directly to the public internet without adding proper authentication, authorisation, HTTPS, and deployment hardening.

## Configure the administrator token

The administration page at `/admin` requires a token configured on the **server**. The application reads it from the `CALENDAR_ADMIN_TOKEN` environment variable. There is no default token and no administrator password is stored in the source code.

### Windows PowerShell

Set the token for the current terminal session before starting Uvicorn:

```powershell
$env:CALENDAR_ADMIN_TOKEN = "replace-with-a-long-random-secret"
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

To persist it for your Windows user, use `setx CALENDAR_ADMIN_TOKEN "replace-with-a-long-random-secret"`, then open a **new** terminal before starting the application.

### Windows Command Prompt

```bat
set CALENDAR_ADMIN_TOKEN=replace-with-a-long-random-secret
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### Linux / macOS

```bash
export CALENDAR_ADMIN_TOKEN="replace-with-a-long-random-secret"
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

For a hosted deployment, add `CALENDAR_ADMIN_TOKEN` in the hosting provider's server-side environment-variable settings and restart/redeploy the service. Never place this value in frontend JavaScript, a `NEXT_PUBLIC_*` variable, a committed configuration file, or a screenshot. Use a long, unique random value and rotate it if it may have been exposed.

After the server is running, open http://127.0.0.1:8000/admin and enter the token. The admin page keeps it in the current browser tab's session storage and sends it in the `X-Admin-Token` header.

## Using the Kanban page

1. Open the main calendar page at http://127.0.0.1:8000.
2. Register your display name when prompted. The browser stores a generated user ID in local storage.
3. Open **팀 칸반** from the navigation or visit http://127.0.0.1:8000/kanban in the same browser and origin.

The Kanban API requires the user ID created by the main calendar page. Opening the board in a new browser profile, private window, or a different host/port does not share that local storage entry; register the browser on the main page first. If the request fails, the board displays an actionable error instead of remaining on the loading placeholder.

## Data storage and backup

The default runtime data is stored under `data/`:

- `data/calendar.db`: SQLite database
- `data/uploads/`: uploaded attachment contents
- `logs/activity.log`: rotating application logs

Back up the database and uploads directory together. For a custom deployment, `CALENDAR_DATA_DIR` and `CALENDAR_LOG_DIR` can be used to move runtime storage outside the source checkout. Keep backups access-controlled because they may contain internal schedules and attachments.

## Security and intended use

This project is intended for a trusted internal environment, not as a general-purpose identity platform. User identification currently relies on a browser-generated identifier and connection IP logging rather than account-based authentication. The administrator token protects admin APIs but does not replace user authentication or per-user authorisation for the rest of the application.

Before a wider deployment, add proper authentication and role-based authorisation, HTTPS, secure secret management, rate limiting, retention policies, and tested backup/restore procedures.

## License

See the repository's LICENSE file, if present, for applicable terms.
