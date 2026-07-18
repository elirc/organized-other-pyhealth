# Mid-Level Engineer Guide

## Architecture Diagram

```text
Cron job / API client
    |
    | HTTP ping or JSON API
    v
hc/urls.py -> hc/api/urls.py
    |
    v
hc/api/views.py
    |
    | parses request, validates API auth/spec
    v
hc/api/models.py
    |
    | Check, Ping, Channel, Flip, Notification
    v
Database and optional S3 body storage
    |
    +--> templates/front/* through hc/front/views.py
    |
    +--> integration transports through Channel.notify()
```

The browser side is server-rendered Django plus page-specific JavaScript, not a SPA. `front.views.checks` renders `front/checks.html`, which includes `front/checks_table.html` (`hc/front/views.py:291-314`, `templates/front/checks.html:139-154`, `templates/front/checks_table.html:1-131`).

## Python Type And Contract Deep Dive

The main contracts are not TypeScript types; they are Python type hints, Django model fields, form fields, Pydantic specs, and JSON dictionary builders.

- Model contract: `Check` declares persistent fields for name, slug, tags, UUID code, project, schedule, timeout, grace, last ping/start, alert timing, and status (`hc/api/models.py:184-215`).
- JSON contract: `Check.to_dict()` maps a check into API response fields and changes output based on `readonly` and API version (`hc/api/models.py:431-483`).
- Request contract: `create_check` validates `request.json` with Pydantic `Spec.model_validate(..., strict=True)` before touching the model (`hc/api/views.py:430-450`).
- Form contract: `AddCheckForm` accepts strings/integers and converts/validates them into domain values (`hc/front/forms.py:49-76`).
- Template context contract: the dashboard expects keys like `checks`, `channels`, `hidden_checks`, `ambiguous`, `show_last_duration`, and `profile_tz` (`hc/front/views.py:291-312`, `templates/front/checks_table.html:1-131`).

Annotated API response contract (`hc/api/models.py:431-483`):

```python
def to_dict(self, *, readonly=False, v=3):
    result = {
        "name": self.name,                         # Public API field.
        "status": self.get_status(with_started=v == 1),  # Computed, not just stored.
        "last_ping": isostring(self.last_ping),    # Datetime normalized for JSON.
        "badge_url": f"{settings.SITE_ROOT}/b/2/{self.badge_key}.svg",
    }
    if readonly:
        result["unique_key"] = self.unique_key     # Read-only identity.
    else:
        result["uuid"] = str(self.code)            # Write-capable identity.
        result["ping_url"] = settings.PING_ENDPOINT + str(self.code)
        result["channels"] = self.channels_str()
    if self.kind == "simple":
        result["timeout"] = int(self.timeout.total_seconds())
    elif self.kind in ("cron", "oncalendar"):
        result["schedule"] = self.schedule
        result["tz"] = self.tz
    return result
```

## State Management Deep Dive

Important state: check lifecycle status.

- Persisted status lives on `Check.status` (`hc/api/models.py:215`).
- Time-derived display status comes from `Check.get_status()` (`hc/api/models.py:347-372`).
- A ping updates `last_ping`, `last_start`, `last_duration`, `status`, `alert_after`, `n_pings`, and `has_confirmation_link` inside one transaction (`hc/api/models.py:496-541`).
- A dashboard row displays `check.cached_status`, ping URL, schedule, grace, and last ping from the model/template contract (`templates/front/checks_table.html:63-120`).

Why this matters: the app is like an airport arrivals board. The persisted `status` is the last official event, but the displayed status also depends on the clock. A flight can become late without anyone writing a new row at that exact second; a check can enter grace/down based on `last_ping`, schedule, and grace.

## API Contract Map

- Ping by UUID: `hc/api/urls.py:75-76` -> `hc/api/views.py:180-243`.
- Ping by slug: `hc/api/urls.py:77-78` -> `hc/api/views.py:247-275`.
- List/create checks: `hc/api/urls.py:49` -> `hc/api/views.py:453-459`.
- Get/update/delete single check: `hc/api/urls.py:50` -> `hc/api/views.py:528-537`.
- Pause/resume check: `hc/api/urls.py:52-53` -> `hc/api/views.py:540-584`.
- List channels: `hc/api/urls.py:67` -> `hc/api/views.py:462-468`.
- Status/metrics: `hc/api/urls.py:69-70` -> `hc/api/views.py:847-900`.

## Component Interaction Map

There are no React components or custom hooks. The equivalent units are:

- Django view: `front.views.checks` prepares data (`hc/front/views.py:223-314`).
- Django template: `front/checks.html` controls page layout and includes fragments (`templates/front/checks.html:62-154`).
- Template partial: `front/checks_table.html` renders repeated rows (`templates/front/checks_table.html:63-131`).
- JavaScript behavior: `static/js/checks.js` binds click handlers, AJAX, and client filters (`static/js/checks.js:1-180`).
- Form: `front.forms.AddCheckForm` validates POST data (`hc/front/forms.py:49-76`).

If this were React, `checks_table.html` would likely be a `ChecksTable` component, `checks.js` would become hooks/state handlers, and the view would become an API endpoint. Its absence keeps first paint simple but makes rich client interactions spread across templates and jQuery.

## Full-Stack Feature Trace: Add A Check

1. User opens dashboard. `front.views.checks` loads checks and channels and passes `num_available`, `project`, and `rw` to the template (`hc/front/views.py:291-314`).
2. Template shows "Add Check" only when `rw` is true and disables it when no slots are available (`templates/front/checks.html:139-148`).
3. Modal form posts to `hc-add-check` with CSRF token and fields for name, slug, tags, kind, schedule, timezone, period, and grace (`templates/front/add_check_modal.html:1-180`).
4. URL route points to `views.add_check` (`hc/front/urls.py:42-45`).
5. `add_check` requires POST and login, then checks write access with `_get_rw_project_for_user()` (`hc/front/views.py:528-536`).
6. `AddCheckForm` validates kind, timeouts, timezone, cron, and OnCalendar schedule (`hc/front/forms.py:49-76`).
7. The view copies cleaned values onto a new `Check`, saves it, assigns all project channels, and redirects back to dashboard while preserving query string (`hc/front/views.py:539-554`).
8. The dashboard reloads, and `checks_table.html` renders the new row (`templates/front/checks_table.html:63-129`).

## Diff Reading Exercise

Hypothetical change: "Add a color label to each check."

Review sequence:

1. Model: Does `Check` need a new field and migration, or can color derive from tags/status? Start at `hc/api/models.py:184-215`.
2. Form: If user-editable, does `NameTagsForm` or `AddCheckForm` validate allowed values? Check `hc/front/forms.py:32-76`.
3. View: Does `add_check` and `update_name` copy the cleaned value? Check `hc/front/views.py:528-568`.
4. Template: Is the value escaped and rendered in row markup? Check `templates/front/checks_table.html:63-80`.
5. API: Should `Check.to_dict()` include it? Check `hc/api/models.py:431-483`.
6. Tests: Is there a dashboard or API test proving persistence and display? Compare `hc/front/tests/test_add_check.py:27-82` and `hc/api/tests/test_create_check.py:32-113`.

## Non-Obvious Patterns

- Status is both stored and computed. `status` stores durable lifecycle states, while `get_status()` computes time-dependent display states (`hc/api/models.py:347-372`).
- Flip records are not only for alerts; they are also downtime-statistics inputs (`hc/api/models.py:648-658`).
- `Check.ping()` stores bodies over 100 bytes in S3 only if configured, and performs the upload outside the DB transaction (`hc/api/models.py:554-565`).
- API URLs are manually constructed inside `to_dict()` for performance when returning many checks (`hc/api/models.py:455-474`).
- Integration transports are lazy-imported when first used (`hc/api/models.py:1102-1114`).

## Mid-Level Socratic Checkpoint

1. Why does `Check.ping()` use a transaction and row lock?
2. Which values in the dashboard are computed at render time rather than stored?
3. What would break if `AddCheckForm.clean_schedule()` accepted any string?
4. How does the API decide between create and update when creating a check?
5. Why is `Check.to_dict()` a contract boundary?
6. Where would you add a new dashboard filter?
7. Where would you add a new API field?
8. Why are flips important even when no alert should be sent?

How to self-grade:

- Strong answers cite `hc/api/models.py:496-565`, `hc/api/models.py:347-372`, `hc/front/forms.py:62-76`, `hc/api/views.py:436-450`, `hc/api/models.py:431-483`, `static/js/checks.js:107-180`, and `hc/api/models.py:648-658`.
- Medium answers name the right files but miss the reason behind one pattern.
- Weak answers suggest editing templates or models without following the request path.

