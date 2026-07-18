# Reference Suite

## Doc 1: Junior Onboarding Guide

Start with the product: Healthchecks monitors cron jobs and scheduled tasks through pings, then sends alerts when pings are late (`README.md:8-11`). Start with setup in `README.md:52-103`, then read settings (`hc/settings.py:92-169`), root URLs (`hc/urls.py:15-51`), API URLs (`hc/api/urls.py:34-81`), the `Check` model (`hc/api/models.py:184-215`), and the ping view (`hc/api/views.py:180-243`).

Day-one commands:

```sh
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
python manage.py test
```

Your first explanation target: "A cron job hits a ping URL; Django routes it to `ping`; `Check.ping()` updates status and creates a `Ping`; the dashboard reads checks and renders a table."

## Doc 2: Mid-Level Architecture Guide

Core contracts:

- Request routing: `hc/urls.py:15-51`, `hc/api/urls.py:34-81`, `hc/front/urls.py:42-64`.
- Domain state: `hc/api/models.py:184-215`, `hc/api/models.py:684-702`, `hc/api/models.py:985-997`.
- Browser UI: `hc/front/views.py:223-314`, `templates/front/checks.html:62-154`, `templates/front/checks_table.html:1-131`.
- API JSON: `hc/api/views.py:430-459`, `hc/api/models.py:431-483`.
- Team auth context: `hc/accounts/middleware.py:15-24`, `hc/accounts/models.py:435-517`.

When adding a feature, locate all contracts: route, view, validation, model/query, response/template/API, tests.

## Doc 3: Senior Ownership Guide

Ownership risks:

- Ping endpoint security depends on secret URLs and careful response minimalism (`hc/api/views.py:178-243`).
- Check status is time-sensitive; bugs can appear without writes if calculations are wrong (`hc/api/models.py:347-372`).
- Concurrency is explicit in ping mutation; preserve `transaction.atomic()` and `select_for_update()` (`hc/api/models.py:496-504`).
- Notification accuracy depends on flips, not just current status (`hc/api/models.py:648-658`).
- Integration dispatch is dynamic and provider-specific (`hc/api/models.py:1102-1138`).

Upgrade path: protect contracts with tests before refactors, especially `Check.ping()`, `Check.to_dict()`, dashboard query shape, and integration transport behavior.

## Doc 4: Code Review Guide

Review order:

1. Route: Does the URL expose the intended method and identity? See `hc/api/urls.py:34-81` and `hc/front/urls.py:42-64`.
2. Auth: Does the view use `login_required`, `require_POST`, `authorize`, or intentional `csrf_exempt`? See `hc/front/views.py:528-536`, `hc/api/views.py:178-180`, `hc/api/views.py:429-459`.
3. Validation: Is user/API input validated by forms or Pydantic? See `hc/front/forms.py:49-76`, `hc/api/views.py:430-434`.
4. Domain mutation: Is state changed in the model method that owns it? See `hc/api/models.py:485-565`.
5. Persistence: Are migrations needed for model fields? Start at `hc/api/models.py:184-215`.
6. Output: Is template/API output updated? See `templates/front/checks_table.html:63-129`, `hc/api/models.py:431-483`.
7. Tests: Does the change match existing test style? See `hc/test.py:24-73`.

## Doc 5: Debugging Guide

Most likely failure modes:

- Ping URL returns 404: inspect `hc/api/urls.py:75-78`, then lookup by `Check.code` or slug/ping key in `hc/api/views.py:187-191` and `hc/api/views.py:257-275`.
- Check shows wrong status: inspect `Check.get_status()` (`hc/api/models.py:347-372`) and recent `Check.ping()` transitions (`hc/api/models.py:509-541`).
- Dashboard row missing: inspect server filters in `hc/front/views.py:252-273`, then client filters in `static/js/checks.js:107-180`.
- Add check fails: inspect form validation (`hc/front/forms.py:49-76`) and view behavior (`hc/front/views.py:528-554`).
- Integration does not notify: inspect channel assignment (`hc/api/models.py:401-403`, `hc/api/models.py:1032-1034`) and transport dispatch (`hc/api/models.py:1102-1138`).

## Doc 6: Change Playbook

Safe end-to-end change:

1. Find route and view.
2. Find model fields and methods.
3. Find form or Pydantic validation.
4. Find template/API response.
5. Find tests with the same vocabulary.
6. Make the smallest change.
7. Add/adjust tests.
8. Run targeted tests, then broader tests.

Example add-check change path: `templates/front/add_check_modal.html:1-180` -> `hc/front/forms.py:49-76` -> `hc/front/views.py:528-554` -> `hc/api/models.py:184-215` -> `hc/front/tests/test_add_check.py:27-145`.

## Doc 7: Interview Walkthrough

Talking points:

- "The app is a Django monolith for cron monitoring. Cron jobs send pings; checks track schedule and status; channels deliver alerts."
- "The root URLconf delegates to accounts, API, front, payments, and integrations (`hc/urls.py:15-51`)."
- "The core hot path is `/ping/<uuid>` -> `ping()` -> `Check.ping()` -> `Ping` row and status update (`hc/api/views.py:180-243`, `hc/api/models.py:485-565`)."
- "The dashboard is server-rendered. `front.views.checks` prepares checks/channels/context, and templates render rows (`hc/front/views.py:223-314`, `templates/front/checks_table.html:63-129`)."
- "Senior concern: preserve concurrency, notification flips, and API contracts when changing check status behavior."

