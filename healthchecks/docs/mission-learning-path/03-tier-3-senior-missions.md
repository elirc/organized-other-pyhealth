# Tier 3: Senior Missions

### Mission 18: Reverse-Engineer the Architecture Decisions

**Tier:** Senior
**Time Estimate:** 60 minutes
**Goal:** Infer why this app is a Django monolith with server-rendered UI and dynamic integrations.
**The Concept:** Architecture is a set of tradeoffs, like choosing one operations desk instead of separate desks for alerts, dashboard, billing, and integrations.
**Design Intent Before You Read the Code:** The app centralizes domain logic in models and uses templates for UI. Poor analysis would demand a SPA or microservices without proving value.
**Find It In The Code:** Open `hc/urls.py:15-51`, `hc/api/models.py:485-565`, `hc/front/views.py:223-314`, `templates/front/checks_table.html:1-131`.

```python
path(prefix, include("hc.api.urls"))   # Machine-facing API in same project.
path(prefix, include("hc.front.urls")) # Human-facing UI in same project.

def ping(...):                         # Model method centralizes state transition.
    with transaction.atomic():
        ...
```

**The Aha Moment:** The monolith keeps the core check/ping invariant close to every surface that needs it.
**Socratic Checkpoint:** 1. What does the monolith simplify? 2. What does it make harder? 3. Why put ping mutation on the model? 4. Why server-render the dashboard? 5. What would force extraction?

How to self-grade: Strong answers mention data consistency, deployment simplicity, template coupling, integration growth, and hot-path scaling.
**Connects To:** Mission 21 and Mission 24.

### Mission 19: Find the Bugs Before They Happen

**Tier:** Senior
**Time Estimate:** 55 minutes
**Goal:** Identify likely regressions in ping, dashboard, and add-check flows.
**The Concept:** A senior engineer watches for broken promises: late alerts, silent checks, leaked data, and slow dashboards.
**Design Intent Before You Read the Code:** Look for invariants. Poor changes break invariants without failing obvious tests.
**Find It In The Code:** Open `hc/api/models.py:496-565`, `hc/front/views.py:239-314`, `hc/front/forms.py:49-76`.

```python
self = Check.objects.select_for_update().get(id=self.id)  # Invariant: serial ping updates.
check.assign_all_channels()                               # Invariant: new checks notify.
CronValidator()(self.cleaned_data["schedule"])            # Invariant: schedules are valid.
```

**The Aha Moment:** Bugs usually attack invariants, not lines of code.
**Socratic Checkpoint:** 1. What breaks without row locking? 2. What breaks without channel assignment? 3. What breaks without cron validation? 4. What breaks without project filtering? 5. What breaks without `Ping` creation?

How to self-grade: Strong answers name user-visible symptoms and tests for each invariant.
**Connects To:** Mission 20 and Mission 23.

### Mission 20: The Bug Injection Challenge

**Tier:** Senior
**Time Estimate:** 45 minutes
**Goal:** Design tests for realistic bugs without modifying production code.
**The Concept:** Inject the symptom in your head first; the test should catch it if someone later creates it.
**Design Intent Before You Read the Code:** Tests should describe user-visible failure. Poor tests assert implementation details only.
**Find It In The Code:** Open `hc/api/tests/test_ping.py:22-536`, `hc/front/tests/test_add_check.py:27-145`, and `hc/test.py:24-73`.

```python
self.client.login(username="alice@example.org", password="password")  # Standard fixture.
r = self.client.post(self.url, self._payload())                       # Exercise behavior.
self.assertEqual(r.status_code, 302)                                  # Assert outcome.
```

**The Aha Moment:** A good bug test reads like the incident report that would have happened.
**Socratic Checkpoint:** 1. What symptom would a user report? 2. What setup reproduces it? 3. Which route triggers it? 4. What observable result proves it? 5. Which existing test style should you copy?

How to self-grade: Strong answers produce a test title, route, setup, assertion, and fixture source.
**Connects To:** Mission 23.

### Mission 21: Performance X-Ray

**Tier:** Senior
**Time Estimate:** 60 minutes
**Goal:** Audit likely hot paths for query and latency risk.
**The Concept:** A monitoring dashboard should not become the thing that needs monitoring.
**Design Intent Before You Read the Code:** Ping path must be fast and consistent; dashboard path must avoid N+1; storage path must avoid long DB transactions.
**Find It In The Code:** Open `hc/api/models.py:496-565`, `hc/front/views.py:239-242`, `templates/front/checks_table.html:91-98`, and `hc/api/models.py:455-474`.

```python
with transaction.atomic():
    self = Check.objects.select_for_update().get(id=self.id)  # Keep critical section tight.

if ping.object_size:
    put_object(self.code, ping.n, body)  # S3 upload happens after transaction.

checks = list(q.prefetch_related("channel_set"))  # Template loop protection.
```

**The Aha Moment:** Performance work here is mostly about keeping hot paths short and query counts predictable.
**Socratic Checkpoint:** 1. What is the hottest endpoint? 2. What operation is outside the transaction? 3. Which template loop needs prefetch? 4. Why manually build API URLs? 5. What metric would you watch?

How to self-grade: Strong answers cite all four ranges and propose measuring ping latency, DB lock waits, dashboard query count, and API list time.
**Connects To:** Mission 22 and Story 10.

### Mission 22: The Security Audit

**Tier:** Senior
**Time Estimate:** 60 minutes
**Goal:** Audit auth, CSRF, secret URLs, and remote-user header risk.
**The Concept:** The ping URL is a key; the dashboard login is a badge; remote-user headers are a side door that must be guarded by the building.
**Design Intent Before You Read the Code:** Public ping endpoints should reveal little; browser mutations should require login, POST, and CSRF; proxy auth must trust only sanitized headers.
**Find It In The Code:** Open `hc/api/views.py:178-243`, `hc/front/views.py:528-536`, `templates/front/add_check_modal.html:1-4`, `hc/accounts/middleware.py:27-81`.

```python
@csrf_exempt
@never_cache
def ping(...):                   # Public-by-secret URL, minimal response.

@require_POST
@login_required
def add_check(...):              # Browser mutation requires authenticated POST.

email = request.META.get(settings.REMOTE_USER_HEADER)  # Trust only behind safe proxy.
```

**The Aha Moment:** Security posture differs by surface: cron endpoint, browser form, API client, and reverse-proxy auth.
**Socratic Checkpoint:** 1. Why is ping CSRF-exempt? 2. What is the ping secret? 3. Why does add-check need CSRF? 4. What proxy mistake is dangerous? 5. Which response should not expose private data?

How to self-grade: Strong answers distinguish unauthenticated ping identity from authenticated dashboard identity.
**Connects To:** Story 8 and Story 10.

### Mission 23: Write the Test That Doesn't Exist

**Tier:** Senior
**Time Estimate:** 70 minutes
**Goal:** Design a runnable regression test for a risky behavior.
**The Concept:** A missing test is an unmonitored check inside the codebase.
**Design Intent Before You Read the Code:** Pick behavior with user impact and a clear expected result. Poor tests duplicate implementation without protecting the contract.
**Find It In The Code:** Open `hc/test.py:24-73`, `hc/front/views.py:633-657`, and `hc/front/tests/test_add_check.py:27-145`.

```python
class SomeBehaviorTestCase(BaseTestCase):     # Reuse standard users/projects.
    def test_user_visible_contract(self):
        self.client.login(username="alice@example.org", password="password")
        r = self.client.post(url, payload)
        self.assertEqual(r.status_code, 302)  # Assert external behavior first.
```

**The Aha Moment:** Start from user-visible contract, then assert the minimum internal state that proves it.
**Socratic Checkpoint:** 1. What behavior is risky? 2. What fixture do you need? 3. What URL triggers it? 4. What response proves user behavior? 5. What DB assertion proves state?

How to self-grade: Strong answers include a test method name, setup, action, response assertion, and state assertion.
**Connects To:** Story 6 through Story 10.

### Mission 24: The Git History Tells a Story

**Tier:** Senior
**Time Estimate:** 40 minutes
**Goal:** Infer system evolution from plausible commits and current code.
**The Concept:** Code history is downtime history for architecture: each change records a past pain or new requirement.
**Design Intent Before You Read the Code:** Use current code to infer why decisions exist. Poor analysis treats comments as decoration.
**Find It In The Code:** Open `hc/api/models.py:496-504`, `hc/api/models.py:562-565`, `hc/api/views.py:247-275`, `hc/front/views.py:239-242`, `hc/accounts/middleware.py:27-81`.

```python
# Acquire a lock. Without locking, on MariaDB, concurrent pings can lead to a deadlock
self = Check.objects.select_for_update().get(id=self.id)

# Upload ping body to S3 outside the DB transaction
put_object(self.code, ping.n, body)
```

**The Aha Moment:** Comments and safeguards are fossils of real operational constraints.
**Socratic Checkpoint:** 1. What incident might row locking prevent? 2. Why move S3 upload out of transaction? 3. Why add slug URLs? 4. Why add dashboard prefetch? 5. Why support remote-user headers?

How to self-grade: Strong answers connect each current code detail to a plausible production or self-hosting need.
**Connects To:** The reference artifacts and future ownership work.

