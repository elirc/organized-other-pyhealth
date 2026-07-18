# User Stories

## Story 1: Clarify Grace Time Copy

**Difficulty:** Easy
**Estimated Time:** 1 hour
**Skills You'll Practice:** template editing, domain language, manual UI verification
**The Story:** As a new Healthchecks user, I want clearer help text for Grace Time so that I understand when alerts are sent.

**Acceptance Criteria:**
- [ ] The add-check modal explains that Grace Time starts after a missed expected ping or a start signal.
- [ ] Existing form field names remain unchanged.
- [ ] The copy still fits in the modal on desktop and mobile widths.

**Files You'll Likely Touch:**
- `templates/front/add_check_modal.html` - contains Grace Time label and help text (`templates/front/add_check_modal.html:157-175`).

**High-Level Implementation Plan:**
1. Edit `templates/front/add_check_modal.html` near the Grace Time help block.
2. Keep the `name`, `id`, and class attributes unchanged.
3. Load the dashboard and open Add Check to verify the text.

**Tips:**
- Do not rename `add-check-grace`; JavaScript and forms expect that field pattern.
- The server receives hidden `grace` seconds, not the visible unit controls (`templates/front/add_check_modal.html:5-6`).
- Keep language consistent with `Check.grace` as a duration field (`hc/api/models.py:193-195`).

**What Could Go Wrong:**
- Changing `name` attributes breaks `AddCheckForm`.
- Long copy wraps awkwardly in the modal.

**Stretch Goal:**
Add similarly clear wording for Period without changing form behavior.

**Connects To:**
Story 2, because both build confidence in template-only changes.

## Story 2: Add Empty-State Guidance For No Checks

**Difficulty:** Easy
**Estimated Time:** 1.5 hours
**Skills You'll Practice:** Django templates, conditional rendering, dashboard UX
**The Story:** As a first-time user, I want the empty checks page to tell me what a check is so that I know what to create first.

**Acceptance Criteria:**
- [ ] When a project has no checks, the page includes one sentence defining a check.
- [ ] The existing Add Check action remains available for read/write users.
- [ ] Read-only users do not see write actions they should not have.

**Files You'll Likely Touch:**
- `templates/front/checks.html` - handles the `checks` conditional and empty-state area (`templates/front/checks.html:62-160`).
- `hc/front/views.py` - supplies `rw`, `num_available`, and project context (`hc/front/views.py:291-314`).

**High-Level Implementation Plan:**
1. Inspect the `{% if checks %}` / `{% else %}` area in `templates/front/checks.html`.
2. Add copy only in the empty-state branch.
3. Preserve the existing `rw` behavior for the Add Check button.
4. Verify with a project that has zero checks.

**Tips:**
- The view already passes `rw`; do not add a new permission variable.
- Keep domain wording aligned with README: pings come from cron jobs and scheduled tasks (`README.md:8-11`).
- Avoid adding logic in JavaScript for this story.

**What Could Go Wrong:**
- Putting copy inside the wrong branch shows it even when checks exist.
- Ignoring `rw` could show creation UI to read-only team members.

**Stretch Goal:**
Include a link to the docs page for monitoring cron jobs.

**Connects To:**
Story 3, because it also changes visible dashboard metadata.

## Story 3: Show Check Kind More Clearly In Rows

**Difficulty:** Easy
**Estimated Time:** 2 hours
**Skills You'll Practice:** template conditionals, model field reading, visual verification
**The Story:** As a dashboard user, I want each row to make the schedule type obvious so that I can distinguish simple, cron, and OnCalendar checks quickly.

**Acceptance Criteria:**
- [ ] Simple checks display a small "simple" label near the Period/Grace area.
- [ ] Cron checks display a small "cron" label.
- [ ] OnCalendar checks display a small "oncalendar" label.
- [ ] No database or view changes are required.

**Files You'll Likely Touch:**
- `templates/front/checks_table.html` - renders each check row and has access to `check.kind` (`templates/front/checks_table.html:100-116`).
- `static/css/checks_table.css` - likely place for small row label styling if needed.

**High-Level Implementation Plan:**
1. Add a small label inside the `timeout-grace` cell in `templates/front/checks_table.html`.
2. Use `{{ check.kind }}` or explicit conditionals for display.
3. Add minimal CSS only if existing styles are insufficient.
4. Verify rows for simple and cron checks.

**Tips:**
- `check.kind` is already in the model (`hc/api/models.py:192-196`).
- The template already branches on `check.kind` for period display (`templates/front/checks_table.html:107-112`).
- Keep the label compact because this cell is already dense.

**What Could Go Wrong:**
- Adding too much text makes the table cramped.
- Styling only desktop may look poor on narrow screens where the column is hidden.

**Stretch Goal:**
Add a tooltip that briefly explains each schedule kind.

**Connects To:**
Story 4, because it prepares you to show more existing data in the dashboard.

## Story 4: Add A Dashboard "Has Logs" Indicator

**Difficulty:** Medium
**Estimated Time:** 3 hours
**Skills You'll Practice:** template logic, model fields, UI scanability, testing existing data
**The Story:** As an operator, I want checks with attached ping bodies/logs to stand out so that I can quickly inspect debugging evidence.

**Acceptance Criteria:**
- [ ] A row indicates when the latest ping has a stored body or object body.
- [ ] The indicator links to the existing ping details flow.
- [ ] Rows with no ping body do not show the indicator.

**Files You'll Likely Touch:**
- `hc/front/views.py` - dashboard query/context owner (`hc/front/views.py:223-314`).
- `templates/front/checks_table.html` - row rendering (`templates/front/checks_table.html:63-129`).
- `templates/front/last_ping_cell.html` - existing last-ping display helper.
- `static/css/checks_table.css` - optional styling.

**High-Level Implementation Plan:**
1. Inspect how last ping is currently rendered through `last_ping_cell.html`.
2. Determine whether existing `Check` fields expose enough information; if not, annotate checks in the view carefully.
3. Render a compact indicator in `checks_table.html` or `last_ping_cell.html`.
4. Link or trigger the same ping details behavior used by `.last-ping` in `static/js/checks.js:53-65`.

**Tips:**
- `ping_details` knows how to load and parse ping bodies (`hc/front/views.py:731-789`).
- Ping body storage may be raw DB bytes or S3 object, depending on size/settings (`hc/api/models.py:554-565`).
- Watch for query count if you inspect latest pings for every row.

**What Could Go Wrong:**
- Adding per-row latest-ping queries can slow the dashboard.
- Linking directly to a body download may bypass the friendlier details modal.

**Stretch Goal:**
Show different indicators for HTTP body versus email ping body.

**Connects To:**
Story 5, because both add dashboard features from existing data.

## Story 5: Add A Team Role Badge In Project Menu

**Difficulty:** Medium
**Estimated Time:** 3 hours
**Skills You'll Practice:** auth context, templates, project membership, view context
**The Story:** As a team member, I want the project menu to show my role so that I know whether I can make changes.

**Acceptance Criteria:**
- [ ] Project owners see "owner" for their own projects.
- [ ] Regular team members see their member role.
- [ ] Read-only members see a read-only label.
- [ ] Labels do not expose other users' private data.

**Files You'll Likely Touch:**
- `hc/front/views.py` - `projects_menu` builds project menu context (`hc/front/views.py:424-440`).
- `templates/front/projects_menu.html` - renders project menu items.
- `hc/accounts/models.py` - project/member relationship source (`hc/accounts/models.py:435-517`, `hc/accounts/models.py:589-615`).
- `hc/accounts/tests/test_project.py` or `hc/front/tests/test_projects_menu.py` - likely test home.

**High-Level Implementation Plan:**
1. Read `projects_menu` and the template it renders.
2. Identify how ownership and memberships are represented by `Project` and `Member`.
3. Add role information to the context with minimal extra queries.
4. Render a small label beside each project name.
5. Add tests for Alice owner and Bob member from `BaseTestCase`.

**Tips:**
- `BaseTestCase` already creates Alice, Bob, Charlie, and Bob's membership (`hc/test.py:24-73`).
- Use existing role constants on `Member` rather than string guessing.
- Keep authorization separate from display; this story only labels role.

**What Could Go Wrong:**
- Querying membership per project can create N+1 queries.
- Showing labels based only on current user ownership misses team memberships.

**Stretch Goal:**
Add a tooltip explaining what each role can do.

**Connects To:**
Story 6, because role-aware UI prepares you for permission-sensitive routes.

## Story 6: Add A "Pause Until Tomorrow" Browser Action

**Difficulty:** Medium
**Estimated Time:** 5 hours
**Skills You'll Practice:** URL routing, view mutation, form/button wiring, status semantics, tests
**The Story:** As an operator doing maintenance, I want to pause a check until tomorrow so that planned downtime does not page the team overnight.

**Acceptance Criteria:**
- [ ] A read/write user can trigger "pause until tomorrow" from check details.
- [ ] The check enters paused status.
- [ ] The action records a status flip consistently with existing pause behavior.
- [ ] Read-only users cannot trigger it.
- [ ] A test covers the route and state change.

**Files You'll Likely Touch:**
- `hc/front/urls.py` - add a route under check URLs (`hc/front/urls.py:8-28`).
- `hc/front/views.py` - existing pause/resume behavior (`hc/front/views.py:811-830`).
- `templates/front/details.html` - likely place for check detail actions.
- `hc/front/tests/` - add or extend pause/details tests.

**High-Level Implementation Plan:**
1. Read existing `pause` view and route.
2. Add a new named route under `check_urls`.
3. Implement a POST-only, login-required view that uses `_get_rw_check_for_user`.
4. Reuse `create_flip("paused", mark_as_processed=True)` and status field updates from existing pause logic.
5. Add UI button in details page.
6. Add tests for owner success and read-only denial.

**Tips:**
- Existing pause clears `last_start`, sets `alert_after` to `None`, saves, and updates nag dates (`hc/front/views.py:820-830`).
- If "until tomorrow" needs automatic resume, pause alone is not enough; scope carefully.
- Start with the current pause behavior before adding scheduling.

**What Could Go Wrong:**
- A GET route could allow accidental state changes.
- Forgetting `update_next_nag_dates()` can leave nag state stale.
- Implementing true automatic resume requires a background command or alert path integration.

**Stretch Goal:**
Store a resume timestamp and add a management command to resume expired maintenance pauses.

**Connects To:**
Story 8, because maintenance windows become a full-stack persistence feature.

## Story 7: Add API Support For Filtering Checks By Status

**Difficulty:** Medium
**Estimated Time:** 5 hours
**Skills You'll Practice:** API contracts, query parameters, JSON output, tests
**The Story:** As an API client, I want to list checks by status so that automation can focus on failing or paused checks.

**Acceptance Criteria:**
- [ ] `GET /api/v3/checks/?status=down` returns only checks whose current status is down.
- [ ] Invalid status values return a clear 400 response.
- [ ] Existing unfiltered behavior remains unchanged.
- [ ] Tests cover valid, invalid, and unfiltered cases.

**Files You'll Likely Touch:**
- `hc/api/views.py` - check listing logic and API response (`hc/api/views.py:390-426`, `hc/api/views.py:453-459`).
- `hc/api/models.py` - current status calculation (`hc/api/models.py:347-372`).
- `hc/api/tests/test_list_checks.py` - likely API list tests.
- `templates/docs/api.md` or versioned docs if public API docs are updated.

**High-Level Implementation Plan:**
1. Find `get_checks` in `hc/api/views.py`.
2. Parse `status` from query string.
3. Validate against allowed statuses, including computed values like `grace` if supported.
4. Filter after computing `check.get_status()` if database fields are insufficient.
5. Add tests using project API key style from existing API tests.
6. Update API docs if this is a public contract.

**Tips:**
- `get_status()` can return computed states, so raw DB filtering may be wrong for `grace`.
- `Check.to_dict()` already returns status (`hc/api/models.py:431-483`).
- Be explicit about whether `started` is supported in API v1 compatibility.

**What Could Go Wrong:**
- Filtering only `Check.status` misses computed grace/down states.
- Large projects could suffer if all filtering is done in Python.
- Invalid statuses returning empty lists may hide client bugs.

**Stretch Goal:**
Support multiple statuses with repeated query params.

**Connects To:**
Story 9, because API filtering teaches careful contract extension.

## Story 8: Add Maintenance Windows

**Difficulty:** Hard
**Estimated Time:** 10 hours
**Skills You'll Practice:** model design, migrations, forms, views, templates, status semantics, tests
**The Story:** As a project owner, I want to schedule maintenance windows for checks so that expected downtime does not generate alerts.

**Acceptance Criteria:**
- [ ] A read/write user can add a maintenance window with start and end times.
- [ ] During a maintenance window, affected checks do not send down alerts.
- [ ] The dashboard clearly shows that a check is in maintenance.
- [ ] Maintenance windows are project-scoped and cannot be edited by unauthorized users.
- [ ] Tests cover create, permission denial, active window display, and alert suppression behavior.

**Files You'll Likely Touch:**
- `hc/api/models.py` - add model or fields related to checks/projects and alert decisions.
- `hc/front/forms.py` - validate start/end times.
- `hc/front/views.py` - create/list/delete maintenance windows and dashboard context.
- `hc/front/urls.py` - add routes.
- `templates/front/details.html` or a new template partial - UI for windows.
- `hc/api/management/commands/sendalerts.py` - likely alert suppression point.
- `hc/front/tests/` and `hc/api/tests/` - behavior coverage.

**High-Level Implementation Plan:**
1. Find alert sending logic and where flips are processed.
2. Design a `MaintenanceWindow` model scoped to project or check.
3. Add migration.
4. Add form validation for start before end and timezone handling.
5. Add POST routes/views for create/delete.
6. Surface active maintenance state on dashboard/details.
7. Modify alert processing to skip or mark windows deliberately.
8. Add tests at UI and alert-processing layers.

**Tips:**
- Status flips are used for downtime math and alerts (`hc/api/models.py:648-658`), so do not simply hide down status.
- Existing pause behavior shows how to avoid notifications while preserving state (`hc/front/views.py:811-830`).
- Timezone handling already appears in schedule forms and views (`hc/front/forms.py:102-123`, `hc/front/views.py:670-709`).

**What Could Go Wrong:**
- Suppressing flips could break downtime statistics.
- Using naive datetimes can create timezone bugs.
- Project-level windows may unintentionally suppress too many checks.

**Stretch Goal:**
Allow recurring maintenance windows for weekly deployments.

**Connects To:**
Story 9, because maintenance changes should be visible through the API too.

## Story 9: Expose Recent Downtime Summary In The API

**Difficulty:** Hard
**Estimated Time:** 8 hours
**Skills You'll Practice:** API design, model methods, datetime logic, tests, documentation
**The Story:** As an API client, I want recent downtime summary data for a check so that I can build external reliability dashboards.

**Acceptance Criteria:**
- [ ] `GET /api/v3/checks/<uuid>` includes recent downtime summary when requested by query parameter.
- [ ] The response includes count and duration for a documented period.
- [ ] Existing default response shape remains unchanged unless the query parameter is present.
- [ ] Tests cover no downtime, some downtime, and unauthorized project access.
- [ ] API docs describe the new query parameter and response fields.

**Files You'll Likely Touch:**
- `hc/api/views.py` - single check response handling (`hc/api/views.py:471-537`).
- `hc/api/models.py` - downtime calculations (`hc/api/models.py:608-647`).
- `hc/api/tests/test_get_check.py` - likely response tests.
- `templates/docs/api.md` or versioned API docs.

**High-Level Implementation Plan:**
1. Read `get_check` and `single` API handling.
2. Read `Check.downtimes()` and `downtimes_by_boundary()`.
3. Add an opt-in query parameter such as `include=recent_downtime`.
4. Extend response after `to_dict()` without changing default output.
5. Add tests for response shape and project access.
6. Update docs.

**Tips:**
- Downtime math uses flips and boundaries, not just current status (`hc/api/models.py:608-647`).
- Keep default API output stable; clients may depend on exact fields.
- Reuse existing date helpers rather than inventing new boundary math.

**What Could Go Wrong:**
- Adding downtime by default could slow API list/single calls.
- Misinterpreting flips can double-count downtime.
- Returning raw timedeltas is not JSON-friendly.

**Stretch Goal:**
Support `period=week` and `period=month`.

**Connects To:**
Story 10, because downtime summaries raise caching and performance questions.

## Story 10: Add Cached Project Reliability Summary

**Difficulty:** Expert
**Estimated Time:** 16+ hours
**Skills You'll Practice:** architecture, caching, performance, data modeling, invalidation, API/UI design, tests
**The Story:** As a project owner, I want a fast project-level reliability summary so that I can see overall health without opening every check.

**Acceptance Criteria:**
- [ ] The dashboard shows project-level counts for up, grace, down, paused, and new checks.
- [ ] The summary loads quickly for projects with many checks.
- [ ] The summary is available through an authenticated API endpoint.
- [ ] Cache invalidation or recomputation is clearly designed and tested.
- [ ] Tests cover status changes after pings, pause/resume, and stale-cache prevention.
- [ ] Documentation explains the summary's definition and freshness.

**Files You'll Likely Touch:**
- `hc/front/views.py` - dashboard context and summary display (`hc/front/views.py:223-314`).
- `templates/front/checks.html` - summary placement (`templates/front/checks.html:62-154`).
- `hc/api/models.py` - status calculation and possible summary helpers (`hc/api/models.py:347-372`, `hc/api/models.py:485-565`).
- `hc/api/views.py` - new authenticated summary endpoint.
- `hc/api/urls.py` - API route registration (`hc/api/urls.py:49-81`).
- `hc/api/tests/` and `hc/front/tests/` - behavior and performance tests.
- Possibly `hc/accounts/models.py` if project-level cached fields live on `Project`.

**High-Level Implementation Plan:**
1. Define summary semantics: whether computed status uses `get_status()` and whether `started` is separate.
2. Start with a non-cached helper that computes counts correctly from project checks.
3. Add dashboard display using the helper.
4. Add an API endpoint behind existing API auth decorators.
5. Measure cost for many checks.
6. Design caching: project fields, cache backend, or materialized helper table.
7. Define invalidation points: `Check.ping()`, pause/resume, schedule update, create/delete.
8. Add tests for correctness first, then stale-cache prevention.
9. Document freshness guarantees.

**Tips:**
- `get_status()` is computed and time-sensitive, so cached summaries can become stale without writes (`hc/api/models.py:347-372`).
- `Check.ping()` is a central invalidation point for ping-driven changes (`hc/api/models.py:485-565`).
- Pause/resume paths exist in both browser and API surfaces (`hc/front/views.py:811-830`, `hc/api/views.py:540-584`).
- Dashboard already computes `num_down` and tag counts in memory (`hc/front/views.py:244-245`).

**What Could Go Wrong:**
- Caching computed time-based status can be wrong even when no ping arrives.
- Recomputing on every request may be too slow for large projects.
- Invalidation spread across browser views, API views, and model methods can miss a path.

**Stretch Goal:**
Expose reliability summary as a Prometheus-friendly metric.

**Connects To:**
This is the capstone: it combines model semantics, API design, dashboard UI, performance, caching, and ownership judgment.

