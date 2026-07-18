# Senior Engineer Guide

## Architectural Critique

- Scalability: 4/5. Hot API responses avoid repeated `reverse()` calls (`hc/api/models.py:455-474`), ping mutation is transactional (`hc/api/models.py:496-504`), and dashboard prefetches channels (`hc/front/views.py:239-242`). Risk remains in large dashboard pages and complex monolithic views.
- Python/Django discipline: 4/5. Type hints, `TypedDict`, forms, models, decorators, and tests are used consistently (`hc/front/views.py:362-384`, `hc/front/forms.py:49-76`, `hc/test.py:24-73`). Some views are long and combine responsibilities.
- Separation of concerns: 3/5. Core ping mutation is correctly on `Check`, not the view (`hc/api/views.py:237`, `hc/api/models.py:485-565`). Browser workflows still mix access checks, validation, mutation, and redirect logic (`hc/front/views.py:528-667`).
- Testability: 4/5. Shared test fixtures make behavior tests easy (`hc/test.py:24-73`), and ping tests cover many edge cases (`hc/api/tests/test_ping.py:22-536`). Some template/JS behavior is harder to test.
- Maintainability: 3/5. Integration folder pattern is clear (`CONTRIBUTING.md:31-62`), but many provider modules and manual API dictionaries require discipline.
- Security posture: 4/5. Browser mutating views use `login_required`, `require_POST`, and CSRF (`hc/front/views.py:528-536`, `templates/front/add_check_modal.html:1-4`). Ping endpoints are intentionally CSRF-exempt and public-by-secret URL (`hc/api/views.py:178-243`).
- Performance: 4/5. Query prefetching, manual URL construction, row locks, and outside-transaction S3 upload show performance awareness (`hc/front/views.py:239-242`, `hc/api/models.py:455-474`, `hc/api/models.py:562-565`).

## Performance Audit

Finding 1: Template row loops can become expensive when channels/checks grow. `checks_table.html` calls `check.channel_set.all` inside each row (`templates/front/checks_table.html:91-98`). The view prefetches `channel_set`, which prevents the worst N+1 behavior (`hc/front/views.py:239-242`), but reviewers should protect that prefetch.

Safer pattern:

```python
q = Check.objects.filter(project=project)
checks = list(q.select_related("project").prefetch_related("channel_set"))
# Keep prefetch with any future dashboard query changes.
```

Finding 2: `ping_details` documents its own non-obvious queries (`hc/front/views.py:735-737`). If this page becomes hot, preloading `owner` or changing `Ping.get_body()` may be warranted.

Corrected direction:

```python
q = Ping.objects.filter(owner=check).select_related("owner")
# This matches the comment about ping.get_body() reading self.owner.code.
```

Finding 3: API list endpoints manually construct URLs for speed (`hc/api/models.py:455-474`). A future refactor to serializers should benchmark before replacing this.

## Security Audit

Finding 1: Ping URLs are bearer secrets. `ping` is CSRF-exempt and allows cross-origin access (`hc/api/views.py:178-180`, `hc/api/views.py:239-243`). That is expected for cron clients, but any new ping-like endpoint must avoid leaking ping URLs in referrers, logs, or templates.

Safer review rule:

```python
@csrf_exempt
@never_cache
def ping(...):
    # Accept unauthenticated callers only because the UUID/slug URL is the secret.
    # Never add user-specific data to this response.
```

Finding 2: Browser mutations should remain POST-only and login-protected. `add_check` does this correctly (`hc/front/views.py:528-536`).

Safer pattern:

```python
@require_POST
@login_required
def mutate_something(request, code):
    obj = _get_rw_project_for_user(request, code)
    form = SomeForm(request.POST)
    if not form.is_valid():
        return HttpResponseBadRequest()
```

Finding 3: Remote-user header auth must be deployed carefully. `CustomHeaderMiddleware` trusts `settings.REMOTE_USER_HEADER`, logs out mismatched users, lowercases email, and authenticates by header (`hc/accounts/middleware.py:27-81`). This is safe only when the reverse proxy strips untrusted inbound headers.

## Python/Django Discipline Review

- Good: models own domain transitions (`hc/api/models.py:485-565`).
- Good: forms convert user input to domain types (`hc/front/forms.py:56-76`).
- Good: middleware attaches request-level profile once (`hc/accounts/middleware.py:15-24`).
- Watch: some view functions are large and may hide several policies in one place (`hc/front/views.py:528-667`).
- Watch: manual dictionaries can drift across API versions (`hc/api/models.py:431-483`).

## Custom Abstractions Inventory

- `Check.get_status()`, `Check.ping()`, `Check.create_flip()`: domain lifecycle (`hc/api/models.py:347-372`, `hc/api/models.py:485-565`, `hc/api/models.py:648-658`).
- `Channel.transport` and `Channel.notify()`: integration abstraction (`hc/api/models.py:1102-1138`).
- `TeamAccessMiddleware`: request profile attachment (`hc/accounts/middleware.py:15-24`).
- `AddCheckForm`, `CronForm`, `OnCalendarForm`: schedule validation (`hc/front/forms.py:49-123`).
- `BaseTestCase`: shared test world (`hc/test.py:24-73`).

## Testing Assessment And Runnable Test

Risky behavior: dashboard update of schedule can flip a check down without sending an alert, preserving downtime history (`hc/front/views.py:633-657`). Existing tests should be checked before adding more, but this is the shape of a focused test:

```python
from datetime import timedelta as td

from django.utils.timezone import now

from hc.api.models import Check
from hc.test import BaseTestCase


class UpdateTimeoutFlipTestCase(BaseTestCase):
    def test_overdue_schedule_update_records_processed_flip(self):
        check = Check.objects.create(project=self.project, status="up", last_ping=now() - td(days=3))
        self.client.login(username="alice@example.org", password="password")

        url = f"/checks/{check.code}/timeout/"
        r = self.client.post(url, {"kind": "simple", "timeout": "60", "grace": "60"})

        self.assertEqual(r.status_code, 302)
        check.refresh_from_db()
        self.assertEqual(check.status, "down")
        self.assertEqual(check.flip_set.latest("created").new_status, "down")
        self.assertTrue(check.flip_set.latest("created").processed)
```

## Bug Injection Exercise

1. Symptom: A user adds a cron check, but it silently behaves like a simple check. Test scenario: POST `kind=cron` with a valid cron schedule, then assert `check.kind == "cron"` and `schedule` persisted. Relevant code: `hc/front/forms.py:62-76`, `hc/front/views.py:539-548`.
2. Symptom: Pings with long user agents break database writes. Test scenario: send a 300-character user agent and assert stored UA length is 200. Relevant code: `hc/api/models.py:552-553`, `hc/api/tests/test_ping.py:94-110`.
3. Symptom: A paused check still goes up when pinged. Test scenario: set `manual_resume=True`, status paused, ping, and assert action is ignored. Relevant code: `hc/api/models.py:506-507`, `hc/api/tests/test_ping.py:339-354`.
4. Symptom: Slug ping auto-creates duplicate ambiguous checks. Test scenario: create duplicate slugs and assert slug ping returns 409. Relevant code: `hc/api/views.py:247-275`.
5. Symptom: Dashboard filters show rows the server initially hid. Test scenario: server render with tag filter, then client filter should preserve selected tags. Relevant code: `hc/front/views.py:252-273`, `static/js/checks.js:107-180`.

## Git History Learning Exercise

1. `Add row locking around Check.ping`: implies production saw or anticipated concurrent ping races; inspect `hc/api/models.py:496-504`.
2. `Move large ping body upload outside DB transaction`: implies S3 latency affected transaction duration; inspect `hc/api/models.py:562-565`.
3. `Add slug ping URLs`: implies user demand for stable readable URLs; inspect `hc/api/views.py:247-275`.
4. `Prefetch channels on checks dashboard`: implies template loop query growth; inspect `hc/front/views.py:239-242`.
5. `Support remote user header auth`: implies self-hosted deployments with proxy-provided identity; inspect `hc/accounts/middleware.py:27-81`.

## If I Owned This Codebase

1. Extract dashboard query/context builder from `front.views.checks`. Effort: medium. Impact: medium. Reduces view complexity around `hc/front/views.py:223-314`.
2. Add schema snapshot tests for `Check.to_dict()` across API versions. Effort: small. Impact: high. Protects `hc/api/models.py:431-483`.
3. Add performance regression tests or assertions for dashboard query count. Effort: medium. Impact: medium. Protects `hc/front/views.py:239-242`.
4. Build a short integration scaffolding checklist in repo docs. Effort: small. Impact: medium. Extends `CONTRIBUTING.md:31-62`.
5. Clarify security documentation for ping URL secrecy and reverse proxy header auth. Effort: small. Impact: high. Anchors `hc/api/views.py:178-243` and `hc/accounts/middleware.py:27-81`.

