# Architectural Cartographer Journal

## First-Pass Mental Model

Healthchecks is a Django 6.0 application for cron and scheduled-task monitoring. A scheduled job sends a ping to an HTTP endpoint; the app records a `Ping`, updates a `Check`, and later alerting/integration code uses status transitions to notify users. The README states the domain plainly: the app listens for HTTP requests and email messages from cron jobs and scheduled tasks, and sends alerts when pings do not arrive on time (`README.md:8-11`). The stack is Python 3.12+, Django 6.0, and PostgreSQL/MySQL/MariaDB, with local SQLite fallback in settings (`README.md:18-21`, `hc/settings.py:208-211`).

## Important Discoveries

- `hc/urls.py` is the project-level switchboard: it includes accounts, API, front, payments, and many integration URL modules (`hc/urls.py:15-51`).
- The central domain model is `Check`: it stores schedule, grace, status, last ping/start timestamps, and alert timing (`hc/api/models.py:184-215`).
- `Check.ping()` is the heartbeat mutation path. It locks the check row, updates status and counters, creates a `Ping`, and optionally stores large bodies in S3 (`hc/api/models.py:485-565`).
- `hc/api/views.py:180-243` is the raw ping endpoint. It parses IP, method, user agent, request body, exit status, filters, and run ID before calling `check.ping()`.
- The authenticated dashboard is server-rendered by `front.views.checks`, which loads checks/channels, applies filters, builds context, and renders `templates/front/checks.html` (`hc/front/views.py:223-314`).
- The dashboard table is a template partial, not a React component. Rows render status icons, ping URLs, integrations, schedule, and last ping (`templates/front/checks_table.html:1-131`).
- JavaScript is used as progressive behavior around server-rendered pages. For example, `static/js/checks.js` opens modals, toggles integrations with AJAX, and filters rows client-side (`static/js/checks.js:1-180`).
- API v1/v2/v3 routes reuse the same URL list (`hc/api/urls.py:49-81`), and Pydantic validates API specs before model updates (`hc/api/views.py:430-450`).
- Team context is attached by middleware after Django authentication: `TeamAccessMiddleware` adds `request.profile` for authenticated users (`hc/accounts/middleware.py:15-24`).
- The common test base builds Alice, Bob, Charlie, projects, profiles, and team membership fixtures (`hc/test.py:24-73`).

## Why These Files Were Chosen As Teaching Anchors

- `hc/api/models.py` shows the domain truth: checks, pings, channels, flips, notifications, and transport lookup.
- `hc/api/views.py` shows machine-facing contracts: ping endpoints, JSON APIs, CORS, CSRF exemption, authorization, and versioned responses.
- `hc/front/views.py` shows human-facing workflows: dashboard, add check, update schedule, ping details, pause/resume.
- `templates/front/checks.html` and `templates/front/checks_table.html` show how view context becomes visible product behavior.
- `hc/front/forms.py` shows validation boundaries for user-entered schedule, grace time, tags, URLs, and filters.
- `hc/accounts/middleware.py` and `hc/accounts/models.py` show auth/team context.
- `hc/test.py` and focused test files show the expected behavior vocabulary.

## Where A Junior Might Get Confused

- There is no React app. The "components" are Django templates, template fragments, forms, and small JavaScript files (`templates/front/checks_table.html:1-131`, `static/js/checks.js:1-180`).
- A view does not always contain all business logic. For pings, the view parses request facts, then `Check.ping()` performs the core mutation (`hc/api/views.py:180-243`, `hc/api/models.py:485-565`).
- `cached_status` can differ from the persisted `status` because status can be calculated from time, grace, and last start (`hc/api/models.py:343-372`).
- `n_pings` is assigned with `models.F("n_pings") + 1`, so the in-memory value requires care after save (`hc/api/models.py:537-544`).

## Where A Mid-Level Engineer Should Slow Down

- Concurrency matters. `Check.ping()` uses `transaction.atomic()` and `select_for_update()` before mutating check state (`hc/api/models.py:496-504`).
- The dashboard optimizes query shape with `select_related()` and `prefetch_related()` before sorting and rendering (`hc/front/views.py:239-242`).
- API read/write permissions are decorator-based and version-aware; do not add endpoints without understanding `authorize`, `authorize_read`, and `request.v` usage (`hc/api/views.py:429-450`, `hc/api/views.py:471-477`).
- Updating a schedule can create a processed flip to preserve downtime math without sending a notification (`hc/front/views.py:633-657`).

## Where A Senior Engineer Should Be Skeptical

- Hot paths build JSON dictionaries manually for speed (`hc/api/models.py:455-474`). That is good for performance, but it means schema drift is easy.
- Large view functions mix authorization lookup, form validation, domain mutation, and redirect decisions (`hc/front/views.py:528-667`).
- The ping endpoint accepts cross-origin requests and bypasses CSRF by design (`hc/api/views.py:178-180`, `hc/api/views.py:239-243`). That is acceptable for ping URLs but demands careful URL secrecy and rate-limit thinking.
- Integration dispatch is dynamic and cached in `TRANSPORTS` (`hc/api/models.py:1102-1114`). That keeps imports lazy but makes discovery and static analysis harder.

## How To Use Checkpoints

Treat each checkpoint like a mini incident review. A strong answer names the file, line range, object that owns the behavior, and the next file to inspect. For example: "A successful ping enters at `hc/api/views.py:180-243`, mutates in `hc/api/models.py:485-565`, and becomes visible in the checks table through `hc/front/views.py:239-314` and `templates/front/checks_table.html:63-129`."

