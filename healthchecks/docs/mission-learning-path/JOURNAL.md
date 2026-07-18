# Mission Learning Path Journal

## Mission Design Rationale

The missions are ordered from product heartbeat to ownership. The first tier teaches "where am I?" skills: routes, models, views, templates, forms, and tests. The second tier teaches "how does this flow work?" skills: state ownership, side effects, middleware, contracts, and diffs. The senior tier teaches "what could go wrong?" skills: architecture decisions, bugs, performance, security, missing tests, and system evolution.

## Why Missions Are Ordered This Way

The app's core domain begins with the ping/check relationship: the README defines pings and checks (`README.md:8-11`), routes expose ping URLs (`hc/api/urls.py:75-78`), the ping view parses requests (`hc/api/views.py:180-243`), and `Check.ping()` mutates state (`hc/api/models.py:485-565`). Once that heartbeat is understood, the dashboard, forms, API contracts, integrations, and tests become easier to place.

## Code Paths Chosen

- Heartbeat: `hc/api/urls.py:75-78`, `hc/api/views.py:180-243`, `hc/api/models.py:485-565`.
- Dashboard: `hc/front/views.py:223-314`, `templates/front/checks.html:62-154`, `templates/front/checks_table.html:1-131`, `static/js/checks.js:1-180`.
- Add check: `templates/front/add_check_modal.html:1-180`, `hc/front/forms.py:49-76`, `hc/front/views.py:528-554`.
- API contract: `hc/api/views.py:430-459`, `hc/api/models.py:431-483`.
- Auth/team context: `hc/accounts/middleware.py:15-24`, `hc/test.py:24-73`.
- Integrations: `hc/api/models.py:985-997`, `hc/api/models.py:1102-1138`, `CONTRIBUTING.md:31-62`.

## Skill By Tier

- Junior: locate owners, read request flow, understand Django templates/forms/models.
- Mid-Level: trace contracts, side effects, middleware, API versioning, and diffs.
- Senior: critique architecture, identify failure modes, protect hot paths, write missing tests.

## What A Senior Engineer Would Do Differently

At each checkpoint, a senior would ask "what invariant is this code protecting?" For example, `transaction.atomic()` and `select_for_update()` protect ping consistency (`hc/api/models.py:496-504`), while flips protect both notifications and downtime math (`hc/api/models.py:648-658`). Senior reading is not just comprehension; it is risk modeling.

