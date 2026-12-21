ESS Enterprise Portal — Continuation Summary (C19 start)
Paste the block below as the first message of the next chat. It captures everything needed to resume at C19 without re-deriving state.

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
Environment
Linux Mint (Ubuntu 22.04), user itsupport (UID 1000, docker group)

Docker / Compose 29.9.2 / v5.6.1 · Python 3.12.3 (host has python3, NOT python — use python3 for py_compile)

Stack: Django 5.1.4 · DRF 3.15.2 · PostgreSQL 16 (Docker) · Bootstrap 5 + HTMX + Alpine.js · nginx 1.27 · gunicorn 23

Editor: heredoc only — no nano / no manual edits

Current state — HEAD 54cc316, 39 commits, working tree clean
Stack: ess_db healthy · ess_web healthy · ess_nginx Up. Routes: / 200 · /login/ 200 · /admin/ 302 · /health/ 200. Migrations core 0001–0016 all [X], no-drift exit 0.

Commit history since C6 (the new work)
#	Commit	Message	What it delivered
34	0cc90b5	c15-admin-portal-skeleton	modules/__init__.py, modules/admin_portal/{__init__,module_config,permissions,forms_engine_hooks}.py, theme.json, urls.py, views/{__init__,home,sites}.py, templates/admin_portal/{base,home,site_list}.html; mounts in config/settings/base.py (+1) and config/urls.py (+1). C15a–C15e collapsed into one commit.
35	a216f8a	c16-portal-site-list	site_list view (login-gated, Site.objects.filter(is_deleted=False).order_by("code")), site_list.html filled out
36	0912320	c17-portal-site-detail	site_detail view (get_object_or_404(Site, pk=pk, is_deleted=False)), site_detail.html (12 lines). Incomplete at commit — URL route and list link were missing.
37	e3922a2	c17b-portal-site-detail-wire	Added path("sites/<int:pk>/", ..., name="site_detail") to urls.py; wrapped site code cell in site_list.html with <a href="{% url 'admin_portal:site_detail' site.pk %}">
38	c855a8d	c18-portal-site-create-edit	views/sites.py gained site_create + site_edit (full-file rewrite, all 4 views intact); new forms.py (SiteForm: code, name, is_active); new site_form.html; site_list.html + "New site" link. Defects at commit: urls.py had duplicate site_create/site_edit lines (stacked seds ran twice, wrong order — edit before new); site_detail.html had no Edit link.
39	11f5e71	c18b-portal-site-urls-cleanup-edit-link	Partial — only site_list.html (+1 line) committed. The intended urls.py dedupe and site_detail.html Edit link never landed (verify ran before edits → empty commit).
40	54cc316	c18c-portal-site-urls-dedupe-detail-edit-link	Cleanup complete: urls.py full-file overwrite to 5 patterns in correct order (home, site_list, site_new BEFORE <int:pk>, site_detail, site_edit); site_detail.html line 11 now Edit | Back to sites. grep -c all four = 1; reverse check /portal/sites/new/ /portal/sites/1/edit/ passes.
modules/admin_portal/ current file map (all committed, clean)
text
modules/__init__.py                          (empty)
modules/admin_portal/__init__.py             (empty)
modules/admin_portal/module_config.py        MODULE_NAME="admin_portal", MODULE_CODE="mod_admin_portal"
modules/admin_portal/permissions.py          docstring + PERMISSIONS={}
modules/admin_portal/forms_engine_hooks.py   docstring + HOOKS={}
modules/admin_portal/theme.json              {}
modules/admin_portal/forms.py                SiteForm(code, name, is_active) — NEW in C18
modules/admin_portal/models/__init__.py      (empty)
modules/admin_portal/urls.py                 5 patterns, app_name="admin_portal"
modules/admin_portal/views/__init__.py       (empty)
modules/admin_portal/views/home.py           home view (@login_required)
modules/admin_portal/views/sites.py          site_list, site_detail, site_create, site_edit (all @login_required)
modules/admin_portal/templates/admin_portal/base.html
modules/admin_portal/templates/admin_portal/home.html
modules/admin_portal/templates/admin_portal/site_list.html    (has "New site" link, code cell linked)
modules/admin_portal/templates/admin_portal/site_detail.html  (has "Edit | Back to sites")
modules/admin_portal/templates/admin_portal/site_form.html    (create/edit form)
modules/admin_portal/urls.py — exact current content (locked)
python
"""URL configuration for the admin_portal module."""

from django.urls import path

from modules.admin_portal.views import home as home_views
from modules.admin_portal.views import sites as site_views

app_name = "admin_portal"

urlpatterns = [
    path("", home_views.home, name="home"),
    path("sites/", site_views.site_list, name="site_list"),
    path("sites/new/", site_views.site_create, name="site_create"),
    path("sites/<int:pk>/", site_views.site_detail, name="site_detail"),
    path("sites/<int:pk>/edit/", site_views.site_edit, name="site_edit"),
]
config/urls.py mounts it as path("portal/", include("modules.admin_portal.urls")). All portal routes are login-gated → anon gets 302 to /login/.

Data model status (25/28 tables)
Core (18) — ALL DONE: site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, license, license_burn_list, license_permanent_pair, setting, module_registry, module_theme, notification_template, notification

Forms/workflow (3) — ALL DONE: form_definition, workflow_definition, backup_record

Profile (7) — NOT STARTED: employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

Where we are in the 32-step plan
Stage	Steps	Status
Core engine + Admin Portal shell	C15–C18	✅ DONE (3 of 22 screens: home, site list, site detail; full Site CRUD: list/view/create/edit)
Admin Portal — remaining screens	C19–C24	⏳ NEXT — start at C19
Profile module (9 screens)	C25–C30	⏳ not started
Polish, i18n, tests, docs, v0.1.0 tag	C31–C32	⏳ not started
Also not started: Super Admin secret console (/sys-console-x9, /sys-init-x9), ess_license.py CLI, licensing UI screens, i18n locale files (locale/en, locale/ur), real GitHub repo connection. docs/*.md were originally 3-line stubs; by this session they had real headings (# 00-FINAL-HANDOUT, # 01-project-charter) — side-change, not a blocker.

Working rules — NON-NEGOTIABLE
ONE SUB-STEP AT A TIME. I issue exactly one step; user pastes output; only then the next. Never bundle edit + verify + commit in one paste — this caused the empty c18b commit and the duplicate urls.py lines.

Heredoc only — no nano, no manual edit. New files: cat > file <<'EOF'. Full-file overwrite: only when file is short and with a git --no-pager diff additive-guard immediately after. Prefer full-file heredoc over stacked sed -i for multi-line edits (stacked seds are what duplicated the URLs).

Plain ASCII only — LC_ALL=C grep -nP '[^\x00-\x7F]' <files>; echo "ascii_exit=$?" (expect exit=1).

python3 for py_compile — host has no python (compile_exit=127 if you use python).

Diagnose before retrying — inspect first, no blind retries. If commit says "nothing to commit", the edits didn't land — re-run the edit, don't re-run the commit.

Gunicorn does NOT hot-reload URLconf/settings/templates → docker compose restart web + health poll before live checks.

Never pipe docker compose build/up through tail/head.

makemigrations --check --dry-run exit 0 is the green light before any model commit.

Do not invent C15+ scope — ask for the verbatim C-line or "go with your recommendation". (User has been replying "go with your recommendation" — so a recommendation is expected, but phrase it as a proposal and issue only after they confirm, OR issue it as the recommended C-line per their standing go-ahead.)

set +H for blocks with ! in passwords; single-quote password args in curl; CSRF-protected POST curl needs cookie jar + csrfmiddlewaretoken + -e Referer.

Short outputs only — just the current sub-step, not the whole plan.

Use git --no-pager diff (not git diff — opens pager and blocks).

Use ; between independent greps (a grep -c returning 0 exits 1 and breaks &&).

Lessons from this session (C15–C18)
C15a–C15e collapsed into one c15-admin-portal-skeleton commit — end state matches "C15 complete"; no need to re-issue sub-steps.

C17 was committed incomplete — view + template only, URL + list link missing. Caught by inspecting the commit stat. Fixed in c17b.

Stacked sed -i on urls.py duplicated routes — the first wrong-order sed + the corrected sed both ran. Fix: full-file heredoc overwrite (c18c). Never run both a "corrected" sed and the original.

Empty commit (c18b) = verify/commit ran before edits. If git commit says "nothing to commit", the heredoc/sed didn't execute — check git status --porcelain and the git diff output before assuming the commit worked.

python not found on host → use python3 in verify blocks.

c18b commit message is misleading (only site_list.html landed) — c18c is the real cleanup. History is not rewritten.

Site model has no created_at/updated_at — SiteForm fields are exactly code, name, is_active. Exclude soft-delete fields from forms (soft delete is a separate concern).

URL ordering matters — sites/new/ MUST come before sites/<int:pk>/ or new gets parsed as a pk → 404. Always verify with reverse('admin_portal:site_create').

Target files for sed must be inspected first (cat -n) so the pattern matches — the C18f sed on site_detail.html silently missed and was only caught by grep -c.

Baseline diagnostic to run first (read-only) before C19
bash
cd /home/itsupport/projects/ess
git rev-parse --short HEAD          # expect 54cc316
git rev-list --count HEAD           # expect 39
git status --porcelain              # expect empty (clean)
docker compose exec -T web python manage.py showmigrations core | grep -c '\[X\]'   # expect 16
docker compose exec -T web python manage.py showmigrations core | grep -c '\[ \]'   # expect 0
docker compose exec -T web python manage.py makemigrations --check --dry-run; echo "exit=$?"   # expect exit=0
docker compose ps --format 'table {{.Name}}\t{{.Status}}'   # db/web healthy, nginx Up
for p in / /login/ /admin/ /health/; do printf '%s -> ' "$p"; curl -s -o /dev/null -w '%{http_code}\n' "http://localhost:8000$p"; done   # 200/200/302/200
If any value mismatches, stop and diagnose — do not proceed to C19.

Immediate next action — C19
Run the baseline diagnostic above; if it matches, proceed.

Ask the user for the verbatim C19 line OR confirm "go with your recommendation."

My standing recommendation for C19: User list screen (/portal/users/) — User is the other core entity every later module depends on; deliver a read-only list first (same pattern as C16 for sites), then detail/create/edit in C20+. If the user's 22-screen plan sequences differently, the verbatim C19 line wins.

Issue C19 only (one sub-step: view/url/template — NOT edit+verify+commit in one paste; split per the one-step rule). Then stop and wait for the user's output.

PROMPT FOR NEXT CHAT (copy-paste this as the first message)
Resume ESS Enterprise Portal from C19. Read the continuation summary above.
HEAD = 54cc316 (39 commits, c18c-portal-site-urls-dedupe-detail-edit-link), working tree clean, core migrations 0001–0016 all [X], no-drift exit 0, stack healthy, routes 200/200/302/200.
C15, C16, C17, C17b, C18, C18b, C18c are all committed. Admin Portal has 3 of 22 screens done (home, site list, site detail) with full Site CRUD (list/view/create/edit) wired and clean.
First: run the baseline diagnostic in the summary (read-only) and confirm it matches. If it does not match, stop and diagnose — do not proceed.
Then: issue C19 only — go with your recommendation (User list screen) unless I give you a verbatim C19 line.
One sub-step at a time: issue only the C19 edit (view/url/template); wait for my pasted output; then verify; then commit. Do NOT bundle edit+verify+commit in a single paste.
Working rules bind: heredoc only, plain ASCII check, python3 (no python on host), git --no-pager diff additive-guard, full-file heredoc over stacked seds, restart web + health poll before live checks, do not invent scope.

That's the handoff. State: clean at 54cc316, 39 commits, C18 fully closed, next is C19. No open defects. Process rule reinforced (one step at a time). Copy the prompt block at the bottom into the new chat to resume.
