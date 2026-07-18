# Mission 25: Write the Docs That Don't Exist

## Doc 1: Junior Onboarding Checklist

- Read product definition in `README.md:8-21`.
- Run setup from `README.md:52-103`.
- Open route map: `hc/urls.py:15-51`.
- Trace one ping: `hc/api/urls.py:75-78`, `hc/api/views.py:180-243`, `hc/api/models.py:485-565`.
- Trace one dashboard page: `hc/front/views.py:223-314`, `templates/front/checks_table.html:63-129`.
- First PR checklist: route known, auth known, form/API validation known, model owner known, template/API output known, test added.
- Questions to ask: Which project owns this object? Is this browser, API, cron, or integration behavior? What user-visible symptom proves it works?

## Doc 2: Architecture Guide For New Engineers

Navigate by feature path, not folder curiosity:

1. Start at URLconf (`hc/urls.py:15-51`).
2. Open app URLconf (`hc/front/urls.py:42-64` or `hc/api/urls.py:49-81`).
3. Read the view.
4. Read the form or Pydantic spec.
5. Read the model method.
6. Read the template or JSON builder.
7. Read tests.

Core paths: ping (`hc/api/views.py:180-243`), check mutation (`hc/api/models.py:485-565`), dashboard (`hc/front/views.py:223-314`), add check (`hc/front/views.py:528-554`), notifications (`hc/api/models.py:1102-1138`).

## Doc 3: Code Review Checklist

- Route and method: verify in URLconf.
- Auth and CSRF: verify decorators.
- Input validation: verify form or Pydantic validation.
- Project boundary: verify project-scoped query.
- Domain invariant: verify model method owns mutation.
- Side effects: verify channel assignment, flips, notifications, or counters.
- Output contract: verify template/API response.
- Tests: verify a behavior test using existing fixture style.

## Doc 4: Debugging Playbook

- Ping 404: check `hc/api/urls.py:75-78`, then `hc/api/views.py:187-191` or `hc/api/views.py:257-275`.
- Wrong status: check `hc/api/models.py:347-372` and `hc/api/models.py:509-541`.
- Add check bad request: check `hc/front/forms.py:49-76`.
- Dashboard missing row: check `hc/front/views.py:252-273` and `static/js/checks.js:107-180`.
- Integration silent: check `hc/api/models.py:401-403`, `hc/api/models.py:1032-1034`, and `hc/api/models.py:1102-1138`.

## Doc 5: Change Playbook

Branch -> implement -> test -> review -> merge:

1. Create branch named for user-visible change.
2. Identify path through route, view, validation, model, output, tests.
3. Implement smallest cohesive change.
4. Add focused tests.
5. Run targeted tests, then broader test command.
6. Review with security/performance checklist.
7. Update docs if behavior or setup changes.

## Doc 6: Senior Ownership Notes

Monitor:

- Ping latency and error rate on `hc/api/views.py:180-243`.
- DB lock waits around `hc/api/models.py:496-504`.
- Dashboard query count around `hc/front/views.py:239-242`.
- Notification provider failures around `hc/api/models.py:1116-1138`.

Improve:

- Contract tests for `Check.to_dict()` (`hc/api/models.py:431-483`).
- Query-count tests for dashboard.
- Security docs around ping URLs and remote-user headers.

Leave alone unless measured:

- Manual API URL construction (`hc/api/models.py:455-474`).
- Server-rendered dashboard structure.

## Doc 7: Interview Walkthrough

Practice answer:

"I worked through a Django cron monitoring app. The core object is `Check`, which stores schedule, grace, status, and ping history fields (`hc/api/models.py:184-215`). Cron jobs hit `/ping/<uuid>`, routed by `hc/api/urls.py:75-78` to `hc/api/views.py:180-243`. The view parses request facts and calls `Check.ping()`, which locks the row, updates status, increments count, creates a `Ping`, and stores large bodies outside the transaction if needed (`hc/api/models.py:485-565`). The dashboard is server-rendered: `front.views.checks` builds context and `checks_table.html` renders each row (`hc/front/views.py:223-314`, `templates/front/checks_table.html:63-129`). The major engineering risks are concurrency, notification flip correctness, secret ping URLs, and dashboard query growth."

