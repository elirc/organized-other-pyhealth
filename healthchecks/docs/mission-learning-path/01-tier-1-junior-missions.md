# Tier 1: Junior Missions

### Mission 1: The App's Heartbeat

**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Trace one cron ping from URL to database mutation.
**The Concept:** A ping is like a scheduled train checking in at the station. If the train reports on time, the board stays green; if it reports failure or stops reporting, the board changes.
**Design Intent Before You Read the Code:** `hc/api/urls.py` owns public ping routes, `hc/api/views.py` owns request parsing, and `hc/api/models.py` owns check mutation. If implemented poorly, duplicate or concurrent pings could corrupt status.
**Find It In The Code:** Open `hc/api/urls.py:75-78`, `hc/api/views.py:180-243`, and `hc/api/models.py:485-565`.

```python
path("ping/<uuid:code>", views.ping)      # UUID ping URL enters here.
path("ping/<uuid:code>/", include(uuid_urls))  # /fail, /start, /log variants delegate.
```

```python
@csrf_exempt                              # Cron jobs are not browser forms.
@never_cache                              # A ping should always reach the app.
def ping(request, code, check=None, action="success", exitstatus=None):
    check = Check.objects.get(code=code)  # URL identity selects the monitored job.
    body = request.body[: settings.PING_BODY_LIMIT]  # Store only bounded evidence.
    if exitstatus is not None and exitstatus > 0:
        action = "fail"                   # Shell exit code becomes domain action.
    check.ping(remote_addr, scheme, method, ua, body, action, rid, exitstatus)
```

```python
with transaction.atomic():                # Check update and Ping creation stay together.
    self = Check.objects.select_for_update().get(id=self.id)  # Lock hot row.
    self.last_ping = frozen_now            # Successful/failure pings update latest evidence.
    self.n_pings = models.F("n_pings") + 1 # Count atomically in the database.
    ping = Ping(owner=self)                # History row records this request.
    ping.save()
```

**The Aha Moment:** The view decides what happened, but the model owns how a check changes.
**Socratic Checkpoint:** 1. Why is this view CSRF-exempt? 2. Why is `never_cache` used? 3. What turns an exit status into failure? 4. Where is the database lock? 5. Which object stores the history row?

How to self-grade: Strong answers cite `hc/api/views.py:178-243` and `hc/api/models.py:496-560`, and explain cron clients, freshness, exit status, concurrency, and `Ping`.
**Connects To:** Mission 7 and Mission 14, because data must later appear in UI and full-stack traces.

### Mission 2: The Folder Mental Map

**Tier:** Junior
**Time Estimate:** 25 minutes
**Goal:** Build a mental map of the repo's major zones.
**The Concept:** Think of the app as a monitoring operations center: `api` receives signals, `front` shows the board, `accounts` decides who can enter, and `integrations` send alerts.
**Design Intent Before You Read the Code:** Root URLs include each app; settings configure installed apps, middleware, templates, and database. If the map is wrong, you will edit the wrong layer.
**Find It In The Code:** Open `hc/settings.py:92-169`, `hc/urls.py:15-51`, and `README.md:18-21`.

```python
INSTALLED_APPS = (...)                    # Django app registry.
MIDDLEWARE = [...]                        # Request passes through these layers.
ROOT_URLCONF = "hc.urls"                  # Root route table.
TEMPLATES = [{"DIRS": [BASE_DIR / "templates"], ...}]  # Server-rendered UI location.
```

```python
path(prefix, include("hc.accounts.urls")) # Users, projects, auth.
path(prefix, include("hc.api.urls"))      # Pings and JSON API.
path(prefix, include("hc.front.urls"))    # Browser dashboard and docs.
path(prefix, include("hc.integrations.zulip.urls"))  # Provider-specific routes.
```

**The Aha Moment:** Django apps are not random folders; each owns a product boundary.
**Socratic Checkpoint:** 1. Which app owns pings? 2. Which app owns dashboard pages? 3. Where are templates loaded from? 4. Where are integrations included? 5. Which file would you open first for a new URL?

How to self-grade: Strong answers cite `hc/urls.py:15-51` and `hc/settings.py:92-169`, and describe ownership, not just filenames.
**Connects To:** Mission 4 and Mission 5, because views and routes are easier after the map.

### Mission 3: Python Types and Django Models Are Contracts

**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Understand how model fields and typed dictionaries define behavior.
**The Concept:** A check is a service-level promise written as database fields: how often the job should report, how long to wait, and what the board currently says.
**Design Intent Before You Read the Code:** `Check` fields are the source of truth; `to_dict()` is the API shape. If fields and response contracts drift, clients break.
**Find It In The Code:** Open `hc/api/models.py:109-145`, `hc/api/models.py:184-215`, and `hc/api/models.py:431-483`.

```python
class Check(models.Model):
    timeout = models.DurationField(default=DEFAULT_TIMEOUT)  # Expected interval.
    grace = models.DurationField(default=DEFAULT_GRACE)      # Extra wait before alerting.
    last_ping = models.DateTimeField(null=True, blank=True)  # Latest evidence.
    status = models.CharField(max_length=6, choices=STATUSES, default="new")
```

```python
def to_dict(self, *, readonly=False, v=3):
    result = {"name": self.name, "status": self.get_status(...)}
    if readonly:
        result["unique_key"] = self.unique_key  # Safer read-only identifier.
    else:
        result["uuid"] = str(self.code)         # Full write-capable identifier.
```

**The Aha Moment:** Model fields define storage; dictionary builders define what other systems are allowed to know.
**Socratic Checkpoint:** 1. Which fields are schedule-related? 2. Which fields track history? 3. Why is `uuid` omitted in readonly mode? 4. Why is `status` computed? 5. What would an API client rely on?

How to self-grade: Strong answers cite `hc/api/models.py:184-215` and `hc/api/models.py:431-483`, and distinguish storage from API contract.
**Connects To:** Mission 12 and Mission 17.

### Mission 4: Your First Django View

**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Read the dashboard view from request to rendered template.
**The Concept:** A view is the dispatcher in the control room: gather the board data, apply filters, and hand it to the display.
**Design Intent Before You Read the Code:** The view owns authorization lookup, query shaping, filtering, and context. If it is sloppy, the dashboard becomes slow or leaks project data.
**Find It In The Code:** Open `hc/front/views.py:223-314`.

```python
@login_required
def checks(request, code):
    project, rw = _get_project_for_user(request, code)  # Authz boundary.
    q = Check.objects.filter(project=project)           # Never show another project.
    q = q.select_related("project")                     # Query performance.
    checks = list(q.prefetch_related("channel_set"))     # Avoid channel N+1.
    selected_tags = set(request.GET.getlist("tag", []))  # URL-driven filters.
    ctx = {"checks": checks, "rw": rw, "hidden_checks": hidden_checks}
    return render(request, "front/checks.html", ctx)     # Template gets final context.
```

**The Aha Moment:** A good Django view is less about HTML and more about shaping the correct context safely.
**Socratic Checkpoint:** 1. Why require login? 2. Why filter by project? 3. Why prefetch channels? 4. What query params change display? 5. Which template receives the context?

How to self-grade: Strong answers cite `hc/front/views.py:223-314` and mention auth, project boundary, query performance, filters, and template context.
**Connects To:** Mission 8 and Mission 9.

### Mission 5: Your First Django URL Route

**Tier:** Junior
**Time Estimate:** 20 minutes
**Goal:** Follow a browser route and an API route.
**The Concept:** URLconf is the skeleton: every feature hangs from a named path.
**Design Intent Before You Read the Code:** Routes should be specific, named when templates redirect to them, and grouped by app. Poor routing makes features hard to find.
**Find It In The Code:** Open `hc/front/urls.py:42-64`, `hc/api/urls.py:49-81`, and `hc/urls.py:15-51`.

```python
path("checks/", views.checks, name="hc-checks")          # Browser dashboard route.
path("checks/add/", views.add_check, name="hc-add-check") # Browser create route.
path("api/v3/", include(api_urls))                       # Versioned API route group.
```

**The Aha Moment:** Route grouping tells you whether a feature is human-facing, machine-facing, or provider-specific.
**Socratic Checkpoint:** 1. Which route adds a check? 2. Which route lists API checks? 3. Why include the same `api_urls` for v1/v2/v3? 4. Which route renders docs? 5. Where are integration routes included?

How to self-grade: Strong answers cite the three URL files and identify browser/API/integration boundaries.
**Connects To:** Mission 12 and Mission 14.

### Mission 6: Forms and Templates Are User Contracts

**Tier:** Junior
**Time Estimate:** 40 minutes
**Goal:** Trace add-check input from template to validated form.
**The Concept:** The form is a customs desk for user input: it checks passports before anything enters the domain.
**Design Intent Before You Read the Code:** The template names fields; the form validates and normalizes; the view copies only cleaned data. If any part drifts, users submit data that the server rejects or misreads.
**Find It In The Code:** Open `templates/front/add_check_modal.html:1-180`, `hc/front/forms.py:49-76`, and `hc/front/views.py:535-548`.

```django
<input type="hidden" name="timeout" value="86400" />  {# Browser sends seconds. #}
<input type="radio" name="kind" value="cron">         {# Server validates choices. #}
<input id="add-check-schedule" name="schedule" />     {# Same field supports schedule kinds. #}
```

```python
class AddCheckForm(NameTagsForm):
    timeout = forms.IntegerField(min_value=60, max_value=31536000)
    def clean_timeout(self):
        return td(seconds=self.cleaned_data["timeout"])  # Convert to domain type.
    def clean_schedule(self):
        if kind == "cron":
            CronValidator()(self.cleaned_data["schedule"])  # Validate cron syntax.
```

**The Aha Moment:** Templates collect strings; forms turn strings into safe domain values.
**Socratic Checkpoint:** 1. Which fields are hidden? 2. Why is `kind` a choice? 3. What does `clean_timeout()` return? 4. Where is cron syntax validated? 5. Why should the view use `cleaned_data`?

How to self-grade: Strong answers cite all three files and explain template name -> form field -> cleaned value -> model field.
**Connects To:** Mission 11 and Mission 15.

### Mission 7: Following Data Into the App

**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Follow ping data into stored history.
**The Concept:** A ping is a receipt. The check state changes, and the receipt is filed for audit.
**Design Intent Before You Read the Code:** The system must retain enough request evidence without storing unbounded data. Poor design would lose debugging context or overload storage.
**Find It In The Code:** Open `hc/api/views.py:196-237` and `hc/api/models.py:537-560`.

```python
remote_addr = headers.get("HTTP_X_FORWARDED_FOR", headers["REMOTE_ADDR"])
method = headers["REQUEST_METHOD"]
ua = headers.get("HTTP_USER_AGENT", "")
body = request.body[: settings.PING_BODY_LIMIT]  # Evidence is capped.
check.ping(remote_addr, scheme, method, ua, body, action, rid, exitstatus)
```

```python
ping = Ping(owner=self)
ping.remote_addr = remote_addr       # Where it came from.
ping.method = method                 # How it arrived.
ping.ua = ua[:200]                   # Bound user-agent storage.
ping.body_raw = body                 # Store body unless S3 path is used.
```

**The Aha Moment:** A status update and an audit event are created together.
**Socratic Checkpoint:** 1. Which headers are read? 2. Why truncate body? 3. Why truncate user agent? 4. Where is run ID stored? 5. What test would prove this?

How to self-grade: Strong answers cite `hc/api/views.py:196-237`, `hc/api/models.py:537-560`, and ping tests such as `hc/api/tests/test_ping.py:94-110`.
**Connects To:** Mission 14 and Mission 19.

### Mission 8: Navigation Is the URLconf's Skeleton

**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Connect template links and redirects to named routes.
**The Concept:** Navigation is a map of doors. A named URL is a label on the door so templates do not hard-code hallways.
**Design Intent Before You Read the Code:** Templates and redirects should use route names so URLs can change safely. If names are wrong, forms and links break.
**Find It In The Code:** Open `templates/front/add_check_modal.html:1-4`, `templates/front/checks_table.html:121-128`, and `hc/front/urls.py:42-64`.

```django
action="{% url 'hc-add-check' project.code %}"  {# Template resolves route name. #}
href="{% url 'hc-details' check.code %}"        {# Row action links to details route. #}
```

```python
path("checks/add/", views.add_check, name="hc-add-check")
path("checks/<uuid:code>/details/", views.details, name="hc-details")
```

**The Aha Moment:** Named routes are the contract between templates and views.
**Socratic Checkpoint:** 1. Which route handles add-check POST? 2. Which route handles details? 3. Why include project code in one and check code in the other? 4. What breaks if a route name changes? 5. Where would you search for route usage?

How to self-grade: Strong answers cite both templates and `hc/front/urls.py`, and explain object identity in URLs.
**Connects To:** Mission 12 and Mission 15.

