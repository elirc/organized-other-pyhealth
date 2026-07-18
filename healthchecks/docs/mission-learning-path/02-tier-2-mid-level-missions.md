# Tier 2: Mid-Level Missions

### Mission 9: State Has a Home and a Reason

**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Explain where check status lives and why it is also computed.
**The Concept:** The dashboard is like a live departures board: stored state is the last official event, computed state accounts for time passing.
**Design Intent Before You Read the Code:** `Check.status` stores durable state, while `get_status()` calculates time-sensitive display state. Poor design would require a background write every second.
**Find It In The Code:** Open `hc/api/models.py:208-215` and `hc/api/models.py:347-372`.

```python
status = models.CharField(max_length=6, choices=STATUSES, default="new")  # Stored state.

def get_status(self, *, with_started=False):
    if self.last_start and frozen_now >= self.last_start + self.grace:
        return "down"              # Time can turn running into down.
    if self.status in ("new", "paused", "down"):
        return self.status         # Some states are durable.
    if frozen_now >= grace_start:
        return "grace"             # Late but not down yet.
```

**The Aha Moment:** Not all visible state must be stored.
**Socratic Checkpoint:** 1. Why store `status` at all? 2. Why compute grace? 3. What fields does computation depend on? 4. Which template displays computed status? 5. What can go stale?

How to self-grade: Strong answers cite `hc/api/models.py:347-372` and `templates/front/checks_table.html:63-67`.
**Connects To:** Mission 18 and Mission 21.

### Mission 10: The Reusable Helper, Manager, and Middleware Ecosystem

**Tier:** Mid-Level
**Time Estimate:** 40 minutes
**Goal:** Identify reusable infrastructure around requests and projects.
**The Concept:** Middleware is the badge scanner at the office entrance: once it recognizes you, downstream rooms can use your identity.
**Design Intent Before You Read the Code:** Middleware attaches `request.profile`; project helpers enforce access. If duplicated, permission bugs spread.
**Find It In The Code:** Open `hc/accounts/middleware.py:15-24`, `hc/accounts/models.py:193-199`, and `hc/front/views.py:223-226`.

```python
class TeamAccessMiddleware:
    def __call__(self, request):
        if not request.user.is_authenticated:
            return self.get_response(request)
        setattr(request, "profile", Profile.objects.for_user(request.user))  # Shared context.
```

```python
@login_required
def checks(request, code):
    _refresh_last_active_date(request)
    project, rw = _get_project_for_user(request, code)  # Access decision reused here.
```

**The Aha Moment:** Request helpers prevent every view from rediscovering the same user/project truth.
**Socratic Checkpoint:** 1. When is `request.profile` absent? 2. Which middleware sets it? 3. Why does the dashboard need `rw`? 4. Where would a team access bug appear? 5. How would you test it?

How to self-grade: Strong answers cite middleware, front view, and team tests such as `hc/accounts/tests/test_team_access_middleware.py:9-80`.
**Connects To:** Mission 13 and Mission 22.

### Mission 11: Side Effects Are Promises to the System

**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Understand side effects when creating checks and sending notifications.
**The Concept:** A new check joining a project should inherit the project's alert routes, like a new monitored server being added to all active paging policies.
**Design Intent Before You Read the Code:** Creating a check should save the check and connect existing channels. Sending a notification should record attempt state. Poor design would create silent checks.
**Find It In The Code:** Open `hc/front/views.py:539-550`, `hc/api/models.py:401-403`, `hc/api/models.py:1116-1138`.

```python
check = Check(project=project)
check.save()                    # Persist the monitored job.
check.assign_all_channels()     # Side effect: attach existing notification routes.
```

```python
def assign_all_channels(self):
    channels = Channel.objects.filter(project=self.project)
    self.channel_set.set(channels)  # New check inherits project integrations.
```

```python
def notify(self, flip, is_test=False):
    n = Notification(channel=self)
    n.error = "Sending"
    n.save()                       # Record attempt before provider call.
    self.transport.notify(flip, notification=n)
```

**The Aha Moment:** Side effects are part of the feature contract, not afterthoughts.
**Socratic Checkpoint:** 1. Why assign channels on create? 2. What happens if assignment is skipped? 3. Why save notification before sending? 4. What catches transport errors? 5. Where should tests assert side effects?

How to self-grade: Strong answers cite all three code ranges and explain user-visible alert consequences.
**Connects To:** Mission 14 and Mission 19.

### Mission 12: The Full API Contract

**Tier:** Mid-Level
**Time Estimate:** 50 minutes
**Goal:** Trace list/create/get/update/delete API shapes.
**The Concept:** The API is a shipping label. If fields or status codes change, clients deliver packages to the wrong dock.
**Design Intent Before You Read the Code:** API views validate auth/specs, select project-scoped objects, and return `Check.to_dict()`. Poor design leaks checks or breaks clients.
**Find It In The Code:** Open `hc/api/urls.py:49-68`, `hc/api/views.py:430-459`, `hc/api/views.py:490-537`, and `hc/api/models.py:431-483`.

```python
def checks(request):
    if request.method == "POST":
        return create_check(request)  # Same collection URL creates.
    return get_checks(request)        # GET lists.
```

```python
def create_check(request):
    spec = Spec.model_validate(request.json, strict=True)  # Validate client payload.
    check = _lookup(request.project, spec)                 # Create or update by spec.
    _update(check, spec, request.v)
    return JsonResponse(check.to_dict(v=request.v), status=201 if created else 200)
```

**The Aha Moment:** API behavior is shared by routes, validators, model serializers, and status codes.
**Socratic Checkpoint:** 1. Which URL lists checks? 2. Which method creates? 3. What validates JSON? 4. What function shapes response? 5. Why pass API version into `to_dict()`?

How to self-grade: Strong answers cite `hc/api/urls.py:49-68`, `hc/api/views.py:430-459`, and `hc/api/models.py:431-483`.
**Connects To:** Mission 15 and Mission 17.

### Mission 13: The Middleware and Auth Chain

**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Explain request auth context from middleware to protected view.
**The Concept:** Auth is layered like a building: Django identifies the person, app middleware loads their profile, and views decide which room they can enter.
**Design Intent Before You Read the Code:** Middleware must run after Django authentication; views must still check project access. Poor design trusts identity without authorization.
**Find It In The Code:** Open `hc/settings.py:139-152`, `hc/accounts/middleware.py:15-24`, and `hc/front/views.py:223-226`.

```python
MIDDLEWARE = [
    "django.contrib.auth.middleware.AuthenticationMiddleware",  # Establish request.user.
    "hc.accounts.middleware.TeamAccessMiddleware",             # Add request.profile.
]
```

```python
@login_required
def checks(request, code):
    project, rw = _get_project_for_user(request, code)  # Authorization still happens.
```

**The Aha Moment:** Authentication says who you are; authorization says what project you can touch.
**Socratic Checkpoint:** 1. Which middleware sets `request.user`? 2. Which sets `request.profile`? 3. Why is `login_required` still needed? 4. What does `rw` mean? 5. What test user lacks access?

How to self-grade: Strong answers connect middleware order, view decorator, project lookup, and Charlie fixture in `hc/test.py:61-71`.
**Connects To:** Mission 22.

### Mission 14: End-to-End Feature Trace

**Tier:** Mid-Level
**Time Estimate:** 60 minutes
**Goal:** Trace "add a check, ping it, see it on dashboard."
**The Concept:** This is the full monitoring loop: define a promise, receive evidence, show current truth.
**Design Intent Before You Read the Code:** Browser creation, API ping, model mutation, and template rendering must agree. Poor design creates checks that cannot be pinged or shown.
**Find It In The Code:** Open `templates/front/add_check_modal.html:1-180`, `hc/front/views.py:528-554`, `hc/api/views.py:180-243`, `hc/api/models.py:485-565`, `hc/front/views.py:223-314`, `templates/front/checks_table.html:63-129`.

```python
# Create
form = forms.AddCheckForm(request.POST)  # Validate user intent.
check.save()
check.assign_all_channels()

# Ping
check.ping(remote_addr, scheme, method, ua, body, action, rid, exitstatus)

# Display
return render(request, "front/checks.html", ctx)
```

**The Aha Moment:** A feature is not one file; it is a path through contracts.
**Socratic Checkpoint:** 1. Where does creation start? 2. Where is the check saved? 3. Where does ping enter? 4. Where is status changed? 5. Where is the row rendered?

How to self-grade: Strong answers can narrate the exact line ranges above without skipping validation or templates.
**Connects To:** Mission 18 and Mission 23.

### Mission 15: Read the Diff Like an Engineer

**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Practice reviewing a realistic feature diff.
**The Concept:** A diff is a proposed new route through the system. Your job is to check every bridge it crosses.
**Design Intent Before You Read the Code:** A good review follows route, auth, validation, mutation, output, tests. Poor review focuses on style and misses behavior.
**Find It In The Code:** Use the add-check path: `templates/front/add_check_modal.html:1-180`, `hc/front/forms.py:49-76`, `hc/front/views.py:528-554`, `hc/front/tests/test_add_check.py:27-145`.

```python
form = forms.AddCheckForm(request.POST)  # Review validation before mutation.
if not form.is_valid():
    return HttpResponseBadRequest()
check.timeout = form.cleaned_data["timeout"]  # Review type conversion.
```

**The Aha Moment:** Review follows ownership boundaries, not the order files appear in the diff.
**Socratic Checkpoint:** 1. What route is affected? 2. What validation changed? 3. What model state changed? 4. What template output changed? 5. Which tests must change?

How to self-grade: Strong answers name at least one test file and one contract boundary.
**Connects To:** Mission 19 and Mission 23.

### Mission 16: Composition Over Inheritance

**Tier:** Mid-Level
**Time Estimate:** 35 minutes
**Goal:** See how integrations are composed through channels and transports.
**The Concept:** A channel is a plug socket; each transport is a different adapter.
**Design Intent Before You Read the Code:** `Channel` owns provider kind and value; transport classes deliver provider-specific behavior. Poor design would hard-code every provider into alert logic.
**Find It In The Code:** Open `hc/api/models.py:47-85`, `hc/api/models.py:985-997`, and `hc/api/models.py:1102-1138`.

```python
TRANSPORTS = {"email": ("Email", "hc.api.transports.EmailTransport"), ...}
kind = models.CharField(max_length=20, choices=CHANNEL_KINDS)  # Provider kind.

@property
def transport(self):
    label, cls = TRANSPORTS[self.kind]
    if isinstance(cls, str):
        cls = getattr(import_module(modulename), classname)  # Lazy adapter load.
    return cls(self)
```

**The Aha Moment:** Provider behavior is composed at runtime from channel kind plus transport class.
**Socratic Checkpoint:** 1. Where are providers registered? 2. What field chooses provider? 3. Why lazy import? 4. Where does notify call provider code? 5. What file pattern adds a new integration?

How to self-grade: Strong answers cite `hc/api/models.py:47-85`, `hc/api/models.py:1102-1138`, and `CONTRIBUTING.md:31-62`.
**Connects To:** Mission 18 and Story 10.

### Mission 17: Django's Hidden Work

**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Identify framework work hidden behind simple lines.
**The Concept:** Django is the control tower: one line may trigger routing, validation, SQL, template rendering, or session writes.
**Design Intent Before You Read the Code:** Know which simple calls are expensive or policy-heavy. Poor design hides work in loops.
**Find It In The Code:** Open `hc/front/views.py:239-242`, `templates/front/checks_table.html:91-98`, `hc/api/models.py:241-257`, and `hc/api/models.py:1102-1114`.

```python
checks = list(q.prefetch_related("channel_set"))  # Prevent hidden queries in template loop.
{{ check.channel_set.all|length }}                # Looks simple, can query if not prefetched.

if self.project_id and self.project.show_slugs:   # Accessing project can trigger SQL.
    return settings.PING_ENDPOINT + key + "/" + self.slug
```

**The Aha Moment:** Senior Django reading means spotting invisible SQL and framework side effects.
**Socratic Checkpoint:** 1. Which template expression needs prefetch? 2. Which property may read project? 3. What does `render()` do? 4. What does `get_object_or_404()` do? 5. Why use manual URL strings in API output?

How to self-grade: Strong answers explain hidden SQL and cite `hc/api/models.py:455-474` for manual URL optimization.
**Connects To:** Mission 21.

