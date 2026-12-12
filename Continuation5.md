Continuation5.md — Resume at Step 6 / C5
Purpose: Paste this entire message as the first message in a new chat to resume exactly at Step 6 / Build Plan C5. Steps 1–5 (C1–C4) are complete and committed. Do not redo any of them.

1. Project identity (locked)
Field	Value
Project	ESS Enterprise Portal — "Employee Self-Service, Simplified"
Codename	ess
Author / sole developer	Azeem Ahmed
License	Proprietary — © 2026 Azeem Ahmed
Repo (local)	/home/itsupport/projects/ess
Repo (remote)	NOT YET CONNECTED (private GitHub ess-portal — later C step)
Branch	main
Version target	v0.1.0 (Phase 1 complete)
Spec	v3.0 FINAL — Steps 1–8 FROZEN · 32-step build plan
2. Environment (confirmed working)
Item	Value
OS	Linux Mint (Ubuntu 22.04-based)
User	itsupport (UID 1000, in docker group)
Project root	/home/itsupport/projects/ess
Docker / Compose	29.9.2 / v5.6.1
Python (host)	3.12.3 · Git 2.43.0, branch main
Stack	Django 5.1.4 · DRF 3.15.2 · PostgreSQL 16 (Docker) · Bootstrap 5 + HTMX + Alpine.js · nginx · gunicorn
3. Commit history (6 commits — do NOT redo)
text
fefaf03  c4-static-serving: reproducible collectstatic script (host-owned staticfiles)
1de5029  c4-base-templates: base.html + partials + static stubs + / route
8799993  c3-core-models: Department, Designation, Role, Permission, UserRole, RolePermission + admin
acb8c66  c2-user-model: add core app with custom User + Site models
e619380  c1-docker-skeleton: Docker + Django skeleton, healthcheck verified
9ea1011  chore: project skeleton (Step 2) - folders, gitignore, env template, docs stubs, README
HEAD = fefaf03.

4. Progress so far
Step 1 — README ✅
README.md 176 lines. Identity, philosophy, Phase 1 scope, folder structure, tech stack, security, licensing, roadmap.

Step 2 — Project skeleton ✅ (9ea1011)
33 dirs, 17 files, 300 insertions. .gitignore (catches .env), .env.example (1103 B, 28 vars, 38 lines — FROZEN, do not edit), 11 docs/ stubs, README, 3 .gitkeep.

Note: docs/*.md are empty 3-line stubs (67–70 B). The frozen 32-step plan is not on disk — confirmed during C4 scoping. Ask the user for the verbatim C-line.

Step 3 — C1: Docker + Django skeleton ✅ (e619380, 11 files, +285)
requirements.txt (Django 5.1.4, DRF 3.15.2, psycopg[binary] 3.2.3, gunicorn 23.0.0, python-dotenv 1.0.1, django-environ 0.11.2), Dockerfile (python:3.12-slim, non-root essuser, healthcheck /health/ 20 s), docker-compose.yml (db+web+nginx all healthchecked; web healthcheck overrides Dockerfile — keep both in sync), config/nginx/ess.conf, config/init.py, config/settings/{base,dev,prod}.py, config/urls.py, config/wsgi.py, manage.py.
.env (gitignored): POSTGRES_USER=ess_user, POSTGRES_DB=ess, DJANGO_SETTINGS_MODULE=config.settings.dev.

Step 4 — C2: core app + custom User ✅ (acb8c66, 8 files, +183)
core.User(AbstractUser) + core.Site. base.py +3: "core" in INSTALLED_APPS, AUTH_USER_MODEL = "core.User".

Site: code unique, name, is_active, soft-delete trio, soft_delete().

User: AbstractUser + site FK, employee_code unique nullable, soft-delete trio, soft_delete(by_user).

Step 5 — C3: RBAC + org foundation ✅ (8799993, 9 files, +828/−1)
6 models (all site-scoped, soft-delete, conditional-unique active):

Model	Key fields	Constraint
Department	site PROTECT, code, name, is_active	uniq active (site, code)
Designation	site, optional department SET_NULL, code, name, level	uniq active (site, code)
Role	code, name, description, is_system, is_active; soft_delete() refuses is_system	uniq active (site, code)
Permission	module, action, description, is_system; code property = module.action	uniq active (site, module, action)
UserRole	user CASCADE, role PROTECT, is_primary, assigned_by/at	uniq active (site, user, role)
RolePermission	role CASCADE, permission PROTECT, granted_by/at	uniq active (site, role, permission)
Files: 6 model files + core/models/__init__.py (exports 8) + core/admin.py (8 ModelAdmins, raw_id_fields, PermissionAdmin.code via @admin.display) + 0002_…py.		
Step 6 — C4: base templates + layout scaffolding ✅ (1de5029 + fefaf03)
Scope: README Foundation = "Docker, settings, PostgreSQL, first migration, base templates." C1–C3 did all but base templates → C4 = base templates + layout scaffolding (Continuation4 candidate (b)), no model change.
Deliverables:

templates/base.html (33 L) — Bootstrap 5 + HTMX + Alpine CDN; 6 blocks (html_lang, html_dir, title, extra_css, content, extra_js); 4 partial includes.

templates/partials/{nav,sidebar,messages,footer}.html (27 L total).

static/css/ess.css + static/js/ess.js (stubs).

config/urls.py 13→20 L — added render import, home() view, path("", home, name="home").

scripts/collectstatic.sh (11 L, chmod +x) — host mkdir -p staticfiles + ownership guard + collectstatic --noinput.
Two diagnoses (carry-forward):

Gunicorn does not hot-reload urls.py. /app bind mount = live file, but WSGI worker had stale URLconf → / 404 while check passed. Fix: docker compose restart web.

staticfiles/ was container-root-owned (root:root, C1). collectstatic as essuser → PermissionError. Fix: sudo chown -R itsupport:itsupport staticfiles; durable fix = scripts/collectstatic.sh. staticfiles are gitignored build artifacts — never commit.

5. Running stack state (at C4 close)
Container	Image	Status
ess_db	postgres:16-alpine	Up (healthy)
ess_web	ess-web	Up (healthy), gunicorn :8000 internal
ess_nginx	nginx:1.27-alpine	Up, host 0.0.0.0:8000 → :80
DB migrations: core 0001_initial [X] + 0002_department_… [X]. No 0003. contenttypes/auth/admin/sessions all [X], no real data.
Working tree: clean. Acceptance: check 0 · migprobe 0 · / 200 · /health/ 200 · /admin/ 302 · /static/css/ess.css 200 · /static/js/ess.js 200.

6. Frozen spec — critical reference
Data model — 25 tables.
Core (18): site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme.
Forms/workflow (3): form_definition, workflow_definition, backup_record.
Profile (7): employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity.

Done (8 of 18 core): site, user · department, designation, role, permission, user_role, role_permission.
Remaining core (10): user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme.

Seed data: Sites HO/FAC/WH/LAB · Roles super_admin, admin, hod, sr_manager, manager, supervisor, employee · Permissions module.action (e.g. profile.view_team).
Standard actions (documented, not enforced as choices): view_self, view_team, view_site, view_all, create, edit_own, edit_team, edit_all, accept, approve, reject, delete, export, import, configure.

Secret routes: /sys-console-x9 (SU, zero trace — only /var/log/ess-su.enc, AES-256, root SSH) · /sys-init-x9 (first SU + Admin + Permanent license) · CLI ess_license.py.
Licensing: Trial 7d (3 phones) / Monthly 30d (2 emails) / Permanent 365d (phone+email pair, renewable with SAME pair) · states not_activated→active→expired→locked (SU unlock only) · offline RSA-signed license.lic verified at startup.
Sessions: 15-min timeout, 60 s warning modal · max 2 concurrent · 3-attempt lockout.
Passwords: hybrid AES-256, decryptable only via SU secret URL.
Soft delete only — no hard deletes ever. site_id on every business table.
File limits: 5 MB max, PDF/JPG/PNG, max 10 docs per employee.
Module isolation: each modules/<name>/ only models/ views/ templates/ theme.json permissions.py module_config.py urls.py forms_engine_hooks.py. No cross-module imports.

7. Build roadmap (32 coding steps)
Phase	Steps	Description	Status
Foundation	C1–C5	Docker, settings, PostgreSQL, first migration, base templates	C1✅ C2✅ C3✅ C4✅ — C5 next
Core engine	C6–C14	Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing	not started
Admin Portal	C15–C24	All 22 admin screens	not started
Profile module	C25–C30	All 9 profile screens	not started
Polish	C31–C32	i18n pass, tests, docs, v0.1.0 tag	not started
Current position: Steps 1–5 complete (C1–C4). Next: Step 6 = Build Plan C5 (last Foundation step).

8. Step 6 (C5) — scope to confirm before starting
C5 is the last Foundation step. The README Foundation line is "Docker, settings, PostgreSQL, first migration, base templates." C1–C4 have delivered: Docker/compose/nginx, settings base/dev/prod, PostgreSQL, first migrations (0001+0002), and base templates + layout. C5's exact definition is not pinned in the summary — do not invent it.

Candidates (ask the user to confirm the exact C5 line from the frozen plan):

(a) settings hardening — dev/prod split refinement, logging config, ALLOWED_HOSTS/security headers, LOGGING dict.

(b) remaining Foundation glue — env validation, check --deploy readiness, healthchecks polish, static/media finalization (e.g. WhiteNoise or nginx media location).

(c) next core models batch — a subset of the remaining 10 core tables (likely setting, module_registry, module_theme, notification, notification_template — the non-licensing, non-audit ones).

(d) i18n scaffold — locale/{en,ur} + LocaleMiddleware + LANGUAGES (RTL toggle is Phase 1 scope).

The frozen 32-step plan is NOT on disk (docs/09-build-plan.md and docs/00-FINAL-HANDOUT.md are empty 3-line stubs — verified). Ask the user for the verbatim C5 line, or for an explicit "go with your recommendation" with the recommendation stated and justified (as was done for C4 = candidate b).

Do not start 6.1/C5 until the user confirms the C5 line.

9. Working rules (non-negotiable)
One sub-step at a time. After each, give the verify command block and stop. Wait for confirmation before the next. No auto-advance.

Short outputs only — current sub-step, not the whole plan.

nano for any file > ~15 lines. Full-file heredoc overwrite only when replacing a whole corrupted file — note it explicitly.

Plain ASCII only in pasted commands / heredocs. No emojis.

Diagnose before retrying. Inspect first; no blind retries.

No bundling of conditional branches — split into labeled sub-steps (6.1a, 6.1b, …) and wait between.

Verify blocks must be real commands, never # comments.

makemigrations --check --dry-run exit 0 is the green light before any model commit.

Split migrate: makemigrations → inspect file → verify → migrate → verify.

Never pipe docker compose build/up through tail/head.

Docker healthcheck: check both Dockerfile HEALTHCHECK and compose healthcheck: — compose wins.

Short summary + full summary on step completion.

Keep exit: echoes outside heredocs (learned in C4 6.2b).

Verify live behaviour with curl, not just manage.py check, when a running process must pick up a change (C4).

10. Lessons carried forward (all steps)
Step 2 dirs are namespace packages — startapp refuses; populate by hand, do not delete frozen artifacts.

AUTH_USER_MODEL change → immediately makemigrations, or every migrate fails.

Full-file heredoc can silently truncate settings — verify with git diff HEAD.

Container-generated files can be root-owned — chown before git add (migrations) and before collectstatic (volumes).

Compose crash-loop + health poll — app recovers on restart once migrations exist; health-wait loop, not rebuild.

.env.example is FROZEN — do not edit.

Site/User have no created_at/updated_at — probe _meta.get_fields() before admin list_display/list_filter/raw_id_fields. User has date_joined.

/app is a bind mount — a failed import after editing usually means "edit didn't save," not "container stale" (cat -A host vs container first).

nano save: Ctrl+O → Enter → Ctrl+X (skipping Enter = "saved nothing").

Model property (Permission.code) cannot go in list_display directly — use @admin.display.

Conditional-unique pattern: UniqueConstraint(fields=[...], condition=Q(is_deleted=False), name="uniq_..._active") on every soft-deletable business table with a natural key.

Gunicorn does not hot-reload urls.py — restart web after URLconf/settings edits (C4).

staticfiles/ must be host-owned before collectstatic — use scripts/collectstatic.sh; never commit artifacts (C4).

Verify live via curl, not just manage.py check, when a running process must pick up a change (C4).

11. The immediate next command (for the new chat)
Sub-step 6.1 — confirm C5 scope + first diagnostic (current state check)
The new chat should:

Present the C5 scope (one paragraph) — ask the user to confirm the exact C5 line from the frozen 32-step plan if not obvious (see §8 candidates a/b/c/d). Do not invent scope. The frozen plan is not on disk — ask.

Then issue the first diagnostic — read-only, changes nothing:

bash
cd /home/itsupport/projects/ess &&
echo "=== last 5 commits ===" &&
git log --oneline -5 &&
echo "" &&
echo "=== working tree status ===" &&
git status --short &&
echo "" &&
echo "=== core/models/ current ===" &&
ls -la core/models/ &&
echo "" &&
echo "=== core/migrations/ current ===" &&
ls -la core/migrations/ &&
echo "" &&
echo "=== core/admin.py registered models ===" &&
grep -nE "@admin.register" core/admin.py &&
echo "" &&
echo "=== templates + static + scripts ===" &&
ls -la templates/ templates/partials/ static/css/ static/js/ scripts/ 2>&1 &&
echo "" &&
echo "=== config/urls.py ===" &&
cat -A config/urls.py &&
echo "" &&
echo "=== config/settings/ sizes + key vars ===" &&
wc -l config/settings/base.py config/settings/dev.py config/settings/prod.py &&
grep -nE 'DEBUG|ALLOWED_HOSTS|LOGGING|LANGUAGES|LOCALE|MIDDLEWARE' config/settings/base.py config/settings/dev.py config/settings/prod.py &&
echo "" &&
echo "=== stack health ===" &&
docker compose ps &&
echo "" &&
echo "=== migrations in DB (core) ===" &&
docker compose exec -T web python manage.py showmigrations core 2>&1 &&
echo "" &&
echo "=== no-drift probe (expect: No changes detected, exit 0) ===" &&
docker compose exec -T web python manage.py makemigrations core --check --dry-run 2>&1 &&
echo "probe exit: $?" &&
echo "" &&
echo "=== live routes ===" &&
curl -s -o /dev/null -w "home   HTTP %{http_code}\n" http://localhost:8000/ &&
curl -s -o /dev/null -w "health HTTP %{http_code}\n" http://localhost:8000/health/ &&
curl -s -o /dev/null -w "admin  HTTP %{http_code}\n" http://localhost:8000/admin/ &&
curl -s -o /dev/null -w "css    HTTP %{http_code}\n" http://localhost:8000/static/css/ess.css &&
curl -s -o /dev/null -w "js     HTTP %{http_code}\n" http://localhost:8000/static/js/ess.js
Expected baseline: HEAD fefaf03 (6 commits total), clean tree, core/models/ = __init__.py + 8 model files, core/migrations/ = __init__.py + 0001 + 0002, admin registers 8 models, templates/base.html + 4 partials + css/js + scripts/collectstatic.sh present, config/urls.py 20 lines with home route, settings sizes 85/14/11, stack all healthy (db+web healthy, nginx Up), core [X] 0001 + 0002, no-drift probe exit 0, all five routes 200/200/302/200/200.

Stop after the diagnostic. The user will confirm the C5 line (a/b/c/d or verbatim), then issue 6.2 only per that scope.

END OF CONTINUATION5.md

