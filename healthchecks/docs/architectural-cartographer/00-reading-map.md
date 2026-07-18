# Reading Map

## Mental Model

Healthchecks is a Django monolith where a "check" is the monitored promise, a "ping" is evidence that the promise ran, and a "channel" is the route used to tell humans when the promise is broken. Browser pages are mostly Django templates, API clients use JSON endpoints, cron jobs hit ping URLs, and the database records status, history, projects, memberships, integrations, and notification state (`README.md:8-21`, `hc/api/models.py:184-215`, `hc/api/models.py:985-997`).

## Top Files To Read In Order

1. `README.md:8-21`
   - Why read now: it defines the product and stack.
   - Understand before reading: a cron job can report success by making an HTTP request.
   - Explain after reading: what problem the app solves in one sentence.

2. `manage.py:1-21`
   - Why read now: it is the local command entry point for Django.
   - Understand before reading: Django commands run with `DJANGO_SETTINGS_MODULE`.
   - Explain after reading: how `manage.py runserver`, `migrate`, and `test` find settings.

3. `hc/settings.py:92-169`
   - Why read now: it declares installed apps, middleware, URL root, and template directories.
   - Understand before reading: Django is configured by Python module variables.
   - Explain after reading: which apps and middleware participate in each request.

4. `hc/urls.py:15-51`
   - Why read now: it is the project switchboard.
   - Understand before reading: `include()` delegates matching to app-level URL modules.
   - Explain after reading: why integrations each get their own URL module.

5. `hc/api/urls.py:34-81`
   - Why read now: it maps public ping URLs and API versions.
   - Understand before reading: path converters capture UUIDs, slugs, and custom SHA values.
   - Explain after reading: the difference between `/ping/<uuid>` and `/api/v3/checks/`.

6. `hc/api/models.py:184-215`
   - Why read now: `Check` is the central domain object.
   - Understand before reading: a model field becomes a database column.
   - Explain after reading: which fields describe schedule, status, and ping history.

7. `hc/api/views.py:180-243`
   - Why read now: it is the raw cron-job heartbeat.
   - Understand before reading: this view is intentionally CSRF-exempt because cron jobs are not browser forms.
   - Explain after reading: how request facts become an action passed to `Check.ping()`.

8. `hc/api/models.py:485-565`
   - Why read now: it mutates the check and creates ping history.
   - Understand before reading: concurrent pings can arrive at the same time.
   - Explain after reading: why the transaction and row lock exist.

9. `hc/front/views.py:223-314`
   - Why read now: it builds the main dashboard page.
   - Understand before reading: Django views return rendered templates.
   - Explain after reading: where dashboard filters, sort order, hidden rows, and context come from.

10. `templates/front/checks_table.html:1-131`
    - Why read now: it shows what the user sees.
    - Understand before reading: template variables come from `ctx`.
    - Explain after reading: how status, ping URL, tags, integrations, and actions render.

11. `hc/front/forms.py:32-76`
    - Why read now: it validates add-check inputs.
    - Understand before reading: `clean_*` methods normalize form data.
    - Explain after reading: why `timeout` and `grace` become `timedelta` values.

12. `hc/test.py:24-73`
    - Why read now: tests encode the standard user/project world.
    - Understand before reading: Django test cases create isolated databases.
    - Explain after reading: what Alice, Bob, and Charlie represent.

## Three Most Important Data Flows

1. Cron ping flow: cron job -> `hc/api/urls.py:75-78` -> `hc/api/views.py:180-243` -> `Check.ping()` at `hc/api/models.py:485-565` -> `Ping` row at `hc/api/models.py:543-560` -> dashboard reads state at `hc/front/views.py:239-314`.

2. Add check flow: dashboard modal form at `templates/front/add_check_modal.html:1-180` -> `front.views.add_check` at `hc/front/views.py:528-554` -> `AddCheckForm` validation at `hc/front/forms.py:49-76` -> `Check` save and channel assignment at `hc/front/views.py:539-550`.

3. Notification/integration flow: status changes create flips in `Check.ping()` (`hc/api/models.py:531-535`) -> channels point at checks through many-to-many relation (`hc/api/models.py:985-997`) -> `Channel.notify()` dispatches through lazy transport lookup (`hc/api/models.py:1102-1138`).

## Pre-Reading Checklist

1. Can I define check, ping, channel, project, and flip?
2. Can I explain why cron monitoring needs grace time?
3. Do I know whether I am reading browser UI, JSON API, or background/management behavior?
4. Have I found the URL route before reading the view?
5. Have I found the model fields before reading the mutation?
6. Have I checked whether a function is request-facing or domain-facing?
7. Have I checked decorators like `login_required`, `require_POST`, `csrf_exempt`, and `authorize`?
8. Have I looked for tests that name the behavior?
9. Have I checked whether a template partial renders the final UI?
10. Can I name the database objects touched by the feature?

## Review And Architecture Red Flags

1. A new endpoint that bypasses CSRF or auth without a clear ping/API reason.
2. A status update that does not consider flips or downtime math.
3. A check mutation that does not think about concurrent pings.
4. A dashboard change that adds queries inside template loops.
5. A new API field that is not added consistently to `Check.to_dict()`.
6. A form change that accepts raw strings where a `timedelta`, cron expression, or timezone should be validated.
7. Integration code that raises permanent errors without updating channel error/disabled state.
8. A feature that works for project owners but ignores team read/write roles.
9. A migration changing hot tables without considering existing ping volume.
10. A test that builds custom fixtures instead of using the Alice/Bob/Charlie pattern when that pattern applies.

