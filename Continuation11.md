CONTINUATION SUMMARY — ESS Enterprise Portal (for next chat)
Project identity (locked)

Field	Value
Project	ESS Enterprise Portal — "Employee Self-Service, Simplified"
Author / sole developer	Azeem Ahmed
License	Proprietary © 2026 Azeem Ahmed
Local repo	/home/itsupport/projects/ess
Remote (continuation dump only, not real repo)	https://github.com/anmolbakthstudent/ESS-Linux
Branch	main
Spec	v3.0 FINAL — Steps 1–8 FROZEN; 32-step build plan NOT on disk
Core philosophy	"Build the machine first. Then plug in modules one by one."
Environment	Linux Mint (Ubuntu 22.04), user itsupport (UID 1000, docker group)
Docker / Compose	29.9.2 / v5.6.1 · Python 3.12.3 (host has python3, NOT python — use python3 for py_compile)
Stack	Django 5.1.4 · DRF 3.15.2 · PostgreSQL 16 (Docker) · Bootstrap 5 + HTMX + Alpine.js · nginx 1.27 · gunicorn 23
Editor	heredoc only — no nano / no manual edits
Current state — HEAD da5c1a9, 42 commits, working tree clean
Stack: ess_db healthy · ess_web healthy · ess_nginx Up. Routes: / 200 · /login/ 200 · /admin/ 302 · /health/ 200 · /portal/users/ 302 (anon) · /portal/users/<pk>/ 302 (anon). Migrations core 0001–0016 all [X], no-drift exit=0.

Commit history since C6 (the new work)

#	Commit	What it delivered
34	0cc90b5	c15-admin-portal-skeleton — modules/init.py, modules/admin_portal/{init,module_config,permissions,forms_engine_hooks}.py, theme.json, urls.py, views/{init,home,sites}.py, templates/admin_portal/{base,home,site_list}.html; mounts in config/settings/base.py (+1) and config/urls.py (+1). C15a–C15e collapsed into one commit.
35	a216f8a	c16-portal-site-list — site_list view (login-gated, Site.objects.filter(is_deleted=False).order_by("code")), site_list.html filled out
36	0912320	c17-portal-site-detail — site_detail view (get_object_or_404(Site, pk=pk, is_deleted=False)), site_detail.html (12 lines). Incomplete at commit — URL route and list link were missing.
37	e3922a2	c17b-portal-site-detail-wire — Added path("sites/<int:pk>/", ..., name="site_detail") to urls.py; wrapped site code cell in site_list.html with link
38	c855a8d	c18-portal-site-create-edit — views/sites.py gained site_create + site_edit (full-file rewrite, all 4 views intact); new forms.py (SiteForm: code, name, is_active); new site_form.html; site_list.html + "New site" link. Defects at commit: urls.py had duplicate site_create/site_edit lines; site_detail.html had no Edit link.
39	11f5e71	c18b-portal-site-urls-cleanup-edit-link — Partial; only site_list.html (+1 line) committed. urls.py dedupe and site_detail.html Edit link never landed (verify ran before edits → empty commit).
40	54cc316	c18c-portal-site-urls-dedupe-detail-edit-link — Cleanup complete: urls.py full-file overwrite to 5 patterns in correct order; site_detail.html line 11 now Edit | Back to sites. grep -c all four = 1; reverse check passes.
41	a04af0e	c19-portal-user-list — NEW. views/users.py (user_list, _active_qs() helper), templates/admin_portal/user_list.html, users/ route in urls.py, "Users" nav link in base.html. 4 files, 53 insertions.
42	da5c1a9	c20-portal-user-detail — NEW. views/users.py rewritten (user_list + _active_qs() + user_detail), templates/admin_portal/user_detail.html, users/<int:pk>/ route, username cell in user_list.html wrapped in detail link. 4 files, 39 insertions / 8 deletions.
modules/admin_portal/ current file map (all committed, clean)

text
modules/__init__.py (empty)
modules/admin_portal/__init__.py (empty)
modules/admin_portal/module_config.py          MODULE_NAME="admin_portal", MODULE_CODE="mod_admin_portal"
modules/admin_portal/permissions.py            docstring + PERMISSIONS={}
modules/admin_portal/forms_engine_hooks.py     docstring + HOOKS={}
modules/admin_portal/theme.json                {}
modules/admin_portal/forms.py                  SiteForm(code, name, is_active)
modules/admin_portal/models/__init__.py (empty)
modules/admin_portal/urls.py                   7 patterns, app_name="admin_portal"
modules/admin_portal/views/__init__.py (empty)
modules/admin_portal/views/home.py             home view (@login_required)
modules/admin_portal/views/sites.py            site_list, site_detail, site_create, site_edit (all @login_required)
modules/admin_portal/views/users.py            _active_qs(), user_list, user_detail (all @login_required) — NEW C19/C20
modules/admin_portal/templates/admin_portal/base.html        nav: Admin Portal | Sites | Users  — Users link NEW C19
modules/admin_portal/templates/admin_portal/home.html
modules/admin_portal/templates/admin_portal/site_list.html   (has "New site" link, code cell linked)
modules/admin_portal/templates/admin_portal/site_detail.html (has "Edit | Back to sites")
modules/admin_portal/templates/admin_portal/site_form.html   (create/edit form)
modules/admin_portal/templates/admin_portal/user_list.html   (username cell linked to detail) — NEW C19, patched C20
modules/admin_portal/templates/admin_portal/user_detail.html — NEW C20
modules/admin_portal/urls.py — exact current content (locked, 7 patterns)

python
"""URL configuration for the admin_portal module."""

from django.urls import path

from modules.admin_portal.views import home as home_views
from modules.admin_portal.views import sites as site_views
from modules.admin_portal.views import users as user_views

app_name = "admin_portal"

urlpatterns = [
    path("", home_views.home, name="home"),
    path("sites/", site_views.site_list, name="site_list"),
    path("sites/new/", site_views.site_create, name="site_create"),
    path("sites/<int:pk>/", site_views.site_detail, name="site_detail"),
    path("sites/<int:pk>/edit/", site_views.site_edit, name="site_edit"),
    path("users/", user_views.user_list, name="user_list"),
    path("users/<int:pk>/", user_views.user_detail, name="user_detail"),
]
config/urls.py mounts it as path("portal/", include("modules.admin_portal.urls")). All portal routes are login-gated → anon gets 302 to /login/.

modules/admin_portal/views/users.py — exact current content (locked)

python
"""Admin Portal: user list and detail views."""

from django.contrib.auth import get_user_model
from django.contrib.auth.decorators import login_required
from django.shortcuts import get_object_or_404, render

User = get_user_model()


def _active_qs():
    """Users queryset, excluding soft-deleted if the field exists."""
    qs = User.objects.all()
    if any(f.name == "is_deleted" for f in User._meta.get_fields()):
        qs = qs.filter(is_deleted=False)
    return qs


@login_required
def user_list(request):
    """Read-only list of users."""
    users = _active_qs().order_by("username")
    return render(request, "admin_portal/user_list.html", {"users": users})


@login_required
def user_detail(request, pk):
    """Show a single user."""
    user = get_object_or_404(_active_qs(), pk=pk)
    return render(request, "admin_portal/user_detail.html", {"u": user})
Note the template context key is u (not user) in user_detail.html.

Data model status (25/28 tables)

Core (18) — ALL DONE: site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, license, license_burn_list, license_permanent_pair, setting, module_registry, module_theme, notification_template, notification

Forms/workflow (3) — ALL DONE: form_definition, workflow_definition, backup_record

Profile (7) — NOT STARTED: employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

Where we are in the 32-step plan

Stage	Steps	Status
Core engine + Admin Portal shell	C15–C20	✅ DONE — 5 of 22 screens: home, site list, site detail, user list, user detail. Site CRUD complete (list/view/create/edit); User list+detail complete (no User create/edit yet)
Admin Portal — remaining screens	C21–C24	⏳ NEXT — start at C21
Profile module (9 screens)	C25–C30	⏳ not started
Polish, i18n, tests, docs, v0.1.0 tag	C31–C32	⏳ not started
Also not started: Super Admin secret console (/sys-console-x9, /sys-init-x9), ess_license.py CLI, licensing UI screens, i18n locale files (locale/en, locale/ur), real GitHub repo connection. docs/*.md were originally 3-line stubs; by this session they had real headings (# 00-FINAL-HANDOUT, # 01-project-charter) — side-change, not a blocker.

Working rules — NON-NEGOTIABLE

ONE SUB-STEP AT A TIME. Issue exactly one step; user pastes output; only then the next. Never bundle edit + verify + commit in one paste.

Heredoc only — no nano, no manual edit. New files: cat > file <<'EOF'. Full-file overwrite only when file is short, with git --no-pager diff additive-guard immediately after. Prefer full-file heredoc over stacked seds.

Plain ASCII only — LC_ALL=C grep -nP '[^\x00-\x7F]' file; echo "ascii_exit=$?" (expect exit=1). The middot · bit us once in C19 — use - in titles.

python3 for py_compile — host has no python.

Diagnose before retrying — inspect first, no blind retries. If commit says "nothing to commit", edits didn't land — re-run edit, don't re-run commit.

Gunicorn does NOT hot-reload URLconf/settings/templates → docker compose restart web + health poll before live checks.

Never pipe docker compose build/up through tail/head.

makemigrations --check --dry-run exit 0 is the green light before any model commit.

Do not invent C15+ scope — ask for verbatim C-line or "go with your recommendation".

set +H for blocks with ! in passwords; single-quote password args in curl; CSRF-protected POST curl needs cookie jar + csrfmiddlewaretoken + -e Referer.

Short outputs only — just the current sub-step, not the whole plan.

Use git --no-pager diff (not git diff — opens pager and blocks).

Use ; between independent greps (a grep -c returning 0 exits 1 and breaks &&).

Lessons from C15–C20

C15a–C15e collapsed into one commit — end state matches "C15 complete".

C17 was committed incomplete (view + template only; URL + list link missing) — fixed in c17b.

Stacked sed -i on urls.py duplicated routes — fixed by full-file heredoc overwrite (c18c). Never run both a "corrected" sed and the original.

Empty commit (c18b) = verify/commit ran before edits. Check git status --porcelain and the diff before assuming a commit worked.

c18b commit message is misleading (only site_list.html landed) — c18c is the real cleanup. History is not rewritten.

Site model has no created_at/updated_at — SiteForm fields are exactly code, name, is_active.

URL ordering matters — sites/new/ MUST come before sites/<int:pk>/. Verify with reverse('admin_portal:site_create').

NEW C19: ASCII check caught a U+00B7 middot in user_list.html title. Fixed with -.

NEW C19: git rev-list --count HEAD baseline was 40 at C19 start, not 39 — the summary header was off by one (its own table listed c18c as #40). At C20 start it was 41; now 42.

NEW C19/C20: showmigrations core | grep -c '[ ]' returns 16 (matches every line, because every line has a space). The correct unapplied check is grep -cF '[ ]' — returns 0. The summary's expected 0 was right; the command was wrong.

NEW C20: All 11 fixture users in this DB are is_deleted=True AND is_active=False. _active_qs() correctly filters them all out, so the list is empty and detail 404s on every existing row. To run an authenticated render check, flip both flags on a fixture (actor needs is_active=True for force_login to stick, is_deleted=False to appear in _active_qs(); target needs is_deleted=False), render, and restore both in a finally block — net-zero DB change. First C20 render attempt failed with 302/404 because only is_deleted was flipped; force_login silently rejects inactive users.

NEW C20: detail_has_back_link: True on a 404 page is a false positive — Django's default 404 page incidentally contains /portal/users/. Don't use that string as a render signal on error responses.

User model has an is_deleted field (confirmed via _meta.get_fields()). Soft-deleted user → 404 on detail, same as nonexistent pk; consistent with the Site pattern.

Site list excludes soft-deleted; User list excludes soft-deleted via _active_qs().

Baseline diagnostic to run first (read-only) before C21

bash
cd /home/itsupport/projects/ess

git rev-parse --short HEAD          # expect da5c1a9
git rev-list --count HEAD           # expect 42
git status --porcelain              # expect empty (clean)
docker compose exec -T web python manage.py showmigrations core | grep -c '[X]'      # expect 16
docker compose exec -T web python manage.py showmigrations core | grep -cF '[ ]'     # expect 0  (NOTE: -F, not bare '[ ]')
docker compose exec -T web python manage.py makemigrations --check --dry-run; echo "exit=$?"  # expect exit=0
docker compose ps --format 'table {{.Name}}\t{{.Status}}'                            # db/web healthy, nginx Up
for p in / /login/ /admin/ /health/ /portal/users/ /portal/users/1/; do printf '%s -> ' "$p"; curl -s -o /dev/null -w '%{http_code}\n' "http://localhost:8000$p"; done
# expect 200/200/302/200/302/302
If any value mismatches, stop and diagnose — do not proceed to C21.

Immediate next action — C21
Run the baseline diagnostic above; if it matches, proceed.
Ask the user for the verbatim C21 line OR confirm "go with your recommendation."

Standing recommendation for C21: User edit screen (/portal/users/<int:pk>/edit/) — mirror site_edit: a UserForm in forms.py for username, first_name, last_name, email, is_active (no password fields — separate concern), a user_edit view in views/users.py, a user_form.html (create/edit shared), an Edit link on user_detail.html next to Back to users, and the users/<int:pk>/edit/ route. Route order: users/<int:pk>/edit/ after users/<int:pk>/ is fine (no ambiguity — edit/ is a static suffix). If the user's 22-screen plan sequences differently, the verbatim C21 line wins.

Issue C21 only (one sub-step: view/url/template/form — NOT edit+verify+commit in one paste). Then stop and wait for the user's output.

PROMPT FOR NEXT CHAT (copy-paste this as the first message)
text
Resume ESS Enterprise Portal from C21. Read the continuation summary above.

HEAD = da5c1a9 (42 commits, c20-portal-user-detail), working tree clean, core migrations 0001-0016 all [X] (16), unapplied 0 (via grep -cF '[ ]'), no-drift exit 0, stack healthy, routes 200/200/302/200/302/302 (anon /portal/users/ and /portal/users/1/ both 302).

C15, C16, C17, C17b, C18, C18b, C18c, C19, C20 are all committed. Admin Portal has 5 of 22 screens done (home, site list, site detail, user list, user detail) with full Site CRUD (list/view/create/edit) and User list+detail wired and clean. No User create/edit yet.

First: run the baseline diagnostic in the summary (read-only) and confirm it matches. If it does not match, stop and diagnose - do not proceed.

Then: issue C21 only - go with your recommendation (User edit screen) unless I give you a verbatim C21 line. One sub-step at a time: issue only the C21 edit (form/view/url/template); wait for my pasted output; then verify; then commit. Do NOT bundle edit+verify+commit in a single paste.

Working rules bind: heredoc only, plain ASCII check (no middot - use hyphen), python3 (no python on host), git --no-pager diff additive-guard, full-file heredoc over stacked seds, restart web + health poll before live checks, do not invent scope.

Fixture note: all 11 users in this DB are is_deleted=True and is_active=False. For an authenticated render check, flip both flags on a fixture, render, restore both in finally - net-zero.
