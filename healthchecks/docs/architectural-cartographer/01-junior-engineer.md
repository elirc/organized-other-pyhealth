# Junior Engineer Guide

## Setup And Run

The README documents development setup: install system packages, create a virtualenv, install `requirements.txt` and `requirements-dev.txt`, run migrations, and create a superuser (`README.md:52-103`). Dependencies pin Django 6.0.5, cronsim, psycopg, pydantic, whitenoise, and test/type tooling (`requirements.txt:1-13`, `requirements-dev.txt:1-9`). Settings default to SQLite at `BASE_DIR / "hc.sqlite"` if no database engine env var is set (`hc/settings.py:208-211`).

Typical local flow:

```sh
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
python manage.py test
```

Environment setup exists and is mostly complete in `README.md:52-103`; database engine overrides and local settings are handled in `hc/settings.py:208-243` and `hc/settings.py:431`.

## Folder Orientation

- `hc/`: Django project and apps. The project settings live in `hc/settings.py`, project URLs in `hc/urls.py`, and WSGI entry in `hc/wsgi.py`.
- `hc/api/`: core monitoring domain. It contains `Check`, `Ping`, `Channel`, API views, ping endpoints, tests, and management commands.
- `hc/front/`: server-rendered dashboard and docs pages. Views build template context; templates under `templates/front/` render UI.
- `hc/accounts/`: users, profiles, projects, team access, login/signup, 2FA, and middleware.
- `hc/integrations/`: one folder per notification provider, each with views, URLs, transport, templates, static assets, and tests.
- `templates/`: Django templates. `templates/front/checks.html` includes `templates/front/checks_table.html`.
- `static/`: CSS and JavaScript assets. Dashboard behavior lives in files like `static/js/checks.js`.
- `docker/`: container and deployment helpers.

One level deeper:

- `hc/api/models.py`: domain state and notification dispatch (`hc/api/models.py:184-215`, `hc/api/models.py:985-997`).
- `hc/api/views.py`: ping and JSON API request handlers (`hc/api/views.py:180-243`, `hc/api/views.py:430-459`).
- `hc/api/tests/`: behavior tests for pings, checks, metrics, status, and alerts.
- `templates/front/`: dashboard pages and fragments (`templates/front/checks.html:62-154`, `templates/front/checks_table.html:63-131`).
- `static/js/`: small page-specific scripts; `checks.js` handles dashboard modals, AJAX, and filtering (`static/js/checks.js:1-180`).
- `hc/front/forms.py`: validation for check names, tags, schedules, timeouts, and channel URLs (`hc/front/forms.py:32-127`).

## Entry Points With Annotated Code

Project URL switchboard (`hc/urls.py:15-21`):

```python
urlpatterns = [
    path(f"{prefix}admin/login/", accounts_views.login),  # Admin login reuses the app login view.
    path(f"{prefix}admin/", admin.site.urls),             # Django admin remains available.
    path(prefix, include("hc.accounts.urls")),            # Account/profile/project routes.
    path(prefix, include("hc.api.urls")),                 # Ping URLs and JSON API routes.
    path(prefix, include("hc.front.urls")),               # Server-rendered product pages.
    path(prefix, include("hc.payments.urls")),            # Billing/subscription routes.
]  # More integration URL modules are included below these lines.
```

Ping view (`hc/api/views.py:178-243`):

```python
@csrf_exempt                     # Cron clients do not have browser CSRF tokens.
@never_cache                     # Ping responses should not be cached by intermediaries.
def ping(request, code, check=None, action="success", exitstatus=None):
    if check is None:            # Slug-based pings can pass a preloaded Check.
        check = Check.objects.get(code=code)

    remote_addr = headers.get("HTTP_X_FORWARDED_FOR", headers["REMOTE_ADDR"])
    remote_addr = remote_addr.split(",")[0]  # Trust the first forwarded IP.

    body = request.body[: settings.PING_BODY_LIMIT]  # Bound stored body size.

    if exitstatus is not None and exitstatus > 0:
        action = "fail"          # Shell-style nonzero exit means failed job.

    check.ping(remote_addr, scheme, method, ua, body, action, rid, exitstatus)
    return HttpResponse("OK")    # The cron job only needs a simple acknowledgement.
```

Dashboard view (`hc/front/views.py:223-314`):

```python
@login_required
def checks(request, code):
    project, rw = _get_project_for_user(request, code)  # Authz decides read/write access.

    q = Check.objects.filter(project=project)
    q = q.select_related("project")                     # Avoid extra project queries.
    checks = list(q.prefetch_related("channel_set"))     # Avoid per-row channel queries.

    tags_counts, num_down = _tags_counts(checks)         # Dashboard summary data.
    selected_tags = set(request.GET.getlist("tag", []))  # URL query drives filters.

    ctx = {
        "checks": checks,                                # Template renders these rows.
        "channels": channels,
        "hidden_checks": hidden_checks,
        "num_visible": len(checks) - len(hidden_checks),
    }
    return render(request, "front/checks.html", ctx)
```

## Python And Django Patterns

- Models define persistent domain state. `Check` fields include schedule, timeout, grace, last ping/start, status, and alert timing (`hc/api/models.py:184-215`).
- Views accept a request and return `HttpResponse` or `JsonResponse`. API views include `ping`, `checks`, `create_check`, `pause`, and `resume` (`hc/api/views.py:180-243`, `hc/api/views.py:430-459`, `hc/api/views.py:540-584`).
- Forms validate browser input before model mutation. `AddCheckForm` converts seconds into `timedelta` and validates cron/OnCalendar schedules (`hc/front/forms.py:49-76`).
- Templates render context from views. The dashboard template includes a table partial and add-check modal (`templates/front/checks.html:139-154`, `templates/front/checks.html:160-190`).
- Middleware can attach request attributes. `TeamAccessMiddleware` attaches `request.profile` for authenticated users (`hc/accounts/middleware.py:15-24`).
- Type hints clarify contracts. `ProjectStatus` and `PingAnnotations` are `TypedDict` classes in front views (`hc/front/views.py:362-384`, `hc/front/views.py:887-900`), and API dictionaries are typed in `hc/api/models.py:109-145` and `hc/api/models.py:671-681`.

## Three View/Template Anatomies

Add check form template (`templates/front/add_check_modal.html:1-76`):

```django
<form method="post" action="{% url 'hc-add-check' project.code %}">
    {% csrf_token %}                    {# Browser form must include CSRF. #}
    <input type="hidden" name="timeout" value="86400" />
    <input type="hidden" name="grace" value="3600" />
    <input id="add-check-name" name="name" maxlength="100" />
    <input id="add-check-slug" name="slug" pattern="[a-z0-9_\-]+" />
    <input id="add-check-tags" name="tags" maxlength="500" />
    <input type="radio" name="kind" value="simple" checked>
</form>
```

Add check view (`hc/front/views.py:528-554`):

```python
@require_POST
@login_required
def add_check(request, code):
    project = _get_rw_project_for_user(request, code)  # Only writers can add checks.
    form = forms.AddCheckForm(request.POST)            # Validate browser data.
    if not form.is_valid():
        return HttpResponseBadRequest()

    check = Check(project=project)                     # Create domain object.
    check.name = form.cleaned_data["name"]
    check.timeout = form.cleaned_data["timeout"]       # Already converted to timedelta.
    check.save()
    check.assign_all_channels()                        # New checks inherit integrations.
    return redirect(url)
```

Dashboard table (`templates/front/checks_table.html:63-129`):

```django
{% for check in checks %}
<tr id="{{ check.code }}" class="checks-row">
    <span class="status ic-{{ check.cached_status }}"></span>  {# Time-aware status. #}
    <div>{{ check.name|default:"unnamed"|break_underscore }}</div>
    <span class="my-checks-url">{{ check.url|format_ping_endpoint }}</span>
    <div class="timeout-grace" data-kind="{{ check.kind }}">
        {{ check.grace|hc_duration }}                  {# User-facing grace display. #}
    </div>
    <a href="{% url 'hc-details' check.code %}" class="btn">...</a>
</tr>
{% endfor %}
```

## Three Backend Anatomies

Check model (`hc/api/models.py:184-215`):

```python
class Check(models.Model):
    name = models.CharField(max_length=100, blank=True)  # Human label.
    code = models.UUIDField(default=uuid.uuid4, unique=True)  # Secret ping URL identity.
    project = models.ForeignKey(Project, models.CASCADE) # Ownership and team boundary.
    timeout = models.DurationField(default=DEFAULT_TIMEOUT)
    grace = models.DurationField(default=DEFAULT_GRACE)
    last_ping = models.DateTimeField(null=True, blank=True)
    alert_after = models.DateTimeField(null=True, blank=True, editable=False)
    status = models.CharField(max_length=6, choices=STATUSES, default="new")
```

Check status calculation (`hc/api/models.py:347-372`):

```python
def get_status(self, *, with_started=False):
    frozen_now = now()                         # Status is time-dependent.
    if self.last_start:
        if frozen_now >= self.last_start + self.grace:
            return "down"                      # A running job exceeded grace.
        elif with_started:
            return "started"
    if self.status in ("new", "paused", "down"):
        return self.status                     # Stored status wins for these states.
    grace_start = self.get_grace_start(with_started=False)
    if frozen_now >= grace_start + self.grace:
        return "down"
    if frozen_now >= grace_start:
        return "grace"
    return "up"
```

Channel notification dispatch (`hc/api/models.py:1102-1138`):

```python
@property
def transport(self):
    if self.kind not in TRANSPORTS:
        raise NotImplementedError(...)
    label, cls = TRANSPORTS[self.kind]
    if isinstance(cls, str):                   # Lazy import keeps startup lighter.
        modulename, classname = cls.rsplit(".", maxsplit=1)
        cls = getattr(import_module(modulename), classname)
        TRANSPORTS[self.kind] = (label, cls)   # Cache the resolved class.
    return cls(self)

def notify(self, flip, is_test=False):
    if self.transport.is_noop(flip.new_status):
        return "no-op"
    self.transport.notify(flip, notification=n) # Provider-specific send happens here.
```

## Domain Glossary

- Check: the monitored job contract; stores schedule, status, and ping URL identity (`hc/api/models.py:184-215`).
- Ping: a received event from a job; stores timestamp, kind, method, IP, body, run ID, and exit status (`hc/api/models.py:684-702`).
- Channel: an integration destination such as email, Slack, SMS, webhook, or other provider (`hc/api/models.py:985-997`).
- Flip: a status transition used for notification and downtime calculations (`hc/api/models.py:648-658`, `hc/api/models.py:1322-1346`).
- Grace: extra time after a missed expected ping before treating the check as down (`hc/api/models.py:193-195`, `hc/api/models.py:365-370`).
- Project: the ownership/team boundary for checks and channels (`hc/accounts/models.py:435-517`).
- Ping key and slug: project-level slug URL scheme for readable ping URLs (`hc/api/views.py:247-275`, `hc/api/models.py:241-257`).
- Transport: provider-specific code that delivers a notification (`hc/api/models.py:1102-1114`).

## Junior Socratic Checkpoint

1. Which file receives `/ping/<uuid>`?
2. Which method actually changes a check after a ping?
3. Why does the add-check browser form use CSRF but the ping endpoint does not?
4. Where are cron schedule strings validated?
5. What fields decide whether a check is "up", "grace", or "down"?
6. Which template renders each dashboard row?
7. Why do tests create Alice, Bob, and Charlie?

How to self-grade:

- Strong answers cite routes (`hc/api/urls.py:75-78`), ping view (`hc/api/views.py:180-243`), mutation (`hc/api/models.py:485-565`), form validation (`hc/front/forms.py:49-76`), dashboard rendering (`templates/front/checks_table.html:63-129`), and fixtures (`hc/test.py:24-73`).
- Medium answers describe the flow but miss one or two file anchors.
- Weak answers stay at "Django handles it" without naming the code owners.

