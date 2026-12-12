ESS Enterprise Portal — Handout (Steps 1–5 / C1–C4)
Purpose: Consolidated overview + full detail of everything completed through C4. Paste into a new chat to resume at C5. Companion to Continuation4.md (project identity, spec, frozen rules) — this handout covers the build history; Continuation4 covers the locked spec.

PART A — OVERVIEW SUMMARY (one page)
Project identity (unchanged)
Field	Value
Project	ESS Enterprise Portal — "Employee Self-Service, Simplified"
Codename	ess · Version target v0.1.0 (Phase 1)
Author	Azeem Ahmed (sole developer) · Proprietary
Repo (local)	/home/itsupport/projects/ess
Remote	NOT connected (private GitHub ess-portal — later C-step)
Branch	main
Spec	v3.0 FINAL — Steps 1–8 frozen, 32-step build plan
Stack	Django 5.1.4 + DRF 3.15.2 · PostgreSQL 16 (Docker) · Django Templates + Bootstrap 5 + HTMX + Alpine.js · nginx · gunicorn
Env	Linux Mint (Ubuntu 22.04 base) · Python 3.12 · Docker 29.9.2 · Compose v5.6.1 · Git 2.43.0
Build roadmap — where we are
Phase	Steps	Status
Foundation	C1–C5	C1 ✅ C2 ✅ C3 ✅ C4 ✅ — C5 next
Core engine	C6–C14	not started
Admin Portal	C15–C24	not started
Profile module	C25–C30	not started
Polish	C31–C32	not started
Commit history (6 commits, main)
text
fefaf03  c4-static-serving: reproducible collectstatic script (host-owned staticfiles)
1de5029  c4-base-templates: base.html + partials + static stubs + / route
8799993  c3-core-models: Department, Designation, Role, Permission, UserRole, RolePermission + admin
acb8c66  c2-user-model: add core app with custom User + Site models
e619380  c1-docker-skeleton: Docker + Django skeleton, healthcheck verified
9ea1011  chore: project skeleton (Step 2) - folders, gitignore, env template, docs stubs, README
Current stack state (verified at C4 close)
Container	Image	Status
ess_db	postgres:16-alpine	Up (healthy)
ess_web	ess-web	Up (healthy), gunicorn :8000 internal
ess_nginx	nginx:1.27-alpine	Up, host 0.0.0.0:8000 → :80
Migrations: core 0001_initial [X], 0002_department_… [X]. No 0003 — C4 added no models.
Working tree: clean. Acceptance: check 0 · migprobe 0 · / 200 · /health/ 200 · /admin/ 302 · /static/css/ess.css 200 · /static/js/ess.js 200.

Models built so far (8 of 18 core tables)
site · user (AbstractUser + site FK) · department · designation · role · permission · user_role · role_permission — all site-scoped, all soft-delete, conditional-unique active constraints, registered in admin.

What C4 delivered (in one sentence)
Base templates + layout scaffolding: templates/base.html (Bootstrap 5 + HTMX + Alpine CDN, 6 blocks, 4 partial includes), 4 partials (nav/sidebar/messages/footer), 2 static stubs (css/js), a minimal / route rendering base.html, and a reproducible scripts/collectstatic.sh — no migration, core stays at 0002.

Current position
At the C4 → C5 boundary. C5 is the last Foundation step (then C6 opens Core engine). Not started — awaiting user's C5 line or explicit go.

PART B — FULL DETAILS (per step)
Step 1 — README ✅
README.md (176 lines / 5194 B). Identity, philosophy, Phase 1 scope, folder structure, tech stack, security, licensing, roadmap.

Step 2 — Project skeleton ✅ (commit 9ea1011)
33 directories, 17 files, 300 insertions. .gitignore (457 B — catches .env at line 19), .env.example (1103 B, 28 vars, 38 lines — frozen artifact, do not edit), 11 docs/ stubs, README.md, 3 .gitkeep.

Note: the docs/ files (00-FINAL-HANDOUT.md, 09-build-plan.md, etc.) are empty 3-line stubs (67–70 B) — the frozen plan lives only in offline material, not on disk. Confirmed during C4 scoping.

Step 3 — Build Plan C1: Docker + Django skeleton ✅ (commit e619380, 11 files, +285)
Files: requirements.txt (Django 5.1.4, DRF 3.15.2, psycopg[binary] 3.2.3, gunicorn 23.0.0, python-dotenv 1.0.1, django-environ 0.11.2), Dockerfile (python:3.12-slim, non-root essuser, healthcheck /health/), docker-compose.yml (db + web + nginx, all healthchecked; web service healthcheck overrides Dockerfile — both must stay in sync /health/, 20 s), config/nginx/ess.conf, config/init.py, config/settings/{base,dev,prod}.py, config/urls.py, config/wsgi.py, manage.py.
.env (gitignored, NOT committed): 38 lines, 28 vars; POSTGRES_USER=ess_user, POSTGRES_DB=ess, DJANGO_SETTINGS_MODULE=config.settings.dev.
Verified: check clean · /admin/login/ 200 · /health/ 200 JSON · db/web healthy, nginx Up · nginx -t ok · tree clean.

Step 4 — Build Plan C2: first app + custom User ✅ (commit acb8c66, 8 files, +183)
core app + core.User(AbstractUser) + core.Site. base.py +3 lines: "core" in INSTALLED_APPS; AUTH_USER_MODEL = "core.User".
Models: Site (code unique, name, is_active, soft-delete trio, soft_delete()); User (AbstractUser + site FK, employee_code unique nullable, soft-delete trio, soft_delete(by_user)).
Key events: startapp core refused (Step 2 namespace package) → populated by hand; core.User → "core.Site" string FK needed a Site stub; first base.py nano truncated → recovered from git HEAD; fresh DB required (ess_pgdata wiped — C1's auth.User migrations already existed); ess_web crash-loop Dependency on app with no migrations: core → makemigrations core in one-shot container; chown root-owned 0001_initial.py.
Verified: 0001 applied · /health/ 200 · /admin/login/ 200.

Step 5 — Build Plan C3: RBAC + org foundation ✅ (commit 8799993, 9 files, +828/−1)
Models (6, all site-scoped, soft-delete, conditional-unique active):

Model	Key fields	Constraint
Department	site PROTECT, code, name, is_active	uniq active (site, code)
Designation	site, optional department SET_NULL, code, name, level	uniq active (site, code)
Role	code, name, description, is_system, is_active; soft_delete() refuses is_system	uniq active (site, code)
Permission	module, action, description, is_system; code property = module.action	uniq active (site, module, action)
UserRole	user CASCADE, role PROTECT, is_primary, assigned_by/at	uniq active (site, user, role)
RolePermission	role CASCADE, permission PROTECT, granted_by/at	uniq active (site, role, permission)
Files: 6 model files + core/models/__init__.py (exports 8) + core/admin.py (8 ModelAdmins, raw_id_fields on FKs, PermissionAdmin.code via @admin.display) + 0002_…py (6 CreateModel + 6 AddConstraint, additive, itsupport:itsupport).		
Key events: 5.2 ImportError — nano save didn't take (Ctrl+O→Enter skipped), /app bind mount confirmed live via cat -A host vs container; 5.7a admin.E108 — SiteAdmin.list_display referenced non-existent created_at (Site/User have no created_at; User has date_joined); 5.7c verify slip — verify block written as # comments → pasted as shell commands → command not found; re-issued with real docker compose exec forms.		
Verified: check clean · 0001+0002 [X] · migprobe exit 0 · /health/ 200 · /admin/ 302.		
Step 6 — Build Plan C4: base templates + layout scaffolding ✅ (commits 1de5029 + fefaf03)
Scope decision: README Foundation line = "Docker, settings, PostgreSQL, first migration, base templates." C1–C3 delivered all but base templates → C4 = base templates + layout scaffolding (Continuation4 candidate (b)), no model change. Confirmed via Option C after the frozen plan (docs/09-build-plan.md, docs/00-FINAL-HANDOUT.md) was found to be empty stubs.

Sub-steps:

Sub-step	Deliverable	Result
6.1	Baseline diagnostic (read-only)	4 commits, clean, 0002 applied, no drift ✅
6.2 pre	Template/static/urls inspection	TEMPLATES.DIRS=[BASE_DIR/"templates"], APP_DIRS True, STATICFILES_DIRS=[BASE_DIR/"static"], core in INSTALLED_APPS ✅
6.2a	templates/base.html (33 L)	6 blocks (html_lang, html_dir, title, extra_css, content, extra_js), 4 includes, pure ASCII, check clean ✅
6.2b	4 partials (nav/sidebar/messages/footer, 27 L)	5 template-load OK, exit 0 ✅
6.2c	static/css/ess.css + static/js/ess.js	findstatic resolves both, exit 0 ✅
6.2d	/ view + route (config/urls.py 13→20 L)	diff surgical, check clean — but / → 404 ← diagnosed
6.2d-fix	docker compose restart web	/ → 200 ✅
6.2e	commit 1de5029 (8 files, +76)	9/11 green; static 404 ← diagnosed
6.2f	collectstatic	PermissionError /app/staticfiles/js ← diagnosed
6.2f-fix	sudo chown -R itsupport:itsupport staticfiles	165 files copied, css/js → 200 ✅
6.2g	scripts/collectstatic.sh + commit fefaf03 (1 file, +11)	12/12 acceptance green ✅
Files committed: templates/base.html, templates/partials/{nav,sidebar,messages,footer}.html, static/css/ess.css, static/js/ess.js, config/urls.py (+home view, path("", …)), scripts/collectstatic.sh.

Two diagnoses (carry-forward lessons):

Gunicorn does not hot-reload urls.py. /app is a bind mount (live file) but the WSGI worker imported the old URLconf at boot. manage.py check (fresh process) passed while live / 404'd. Fix: docker compose restart web after any urls.py/settings change that must take effect in the running worker.

staticfiles/ was container-root-owned (root:root, created at C1). collectstatic runs as essuser (UID 1000) → PermissionError. Fix: host chown -R itsupport:itsupport staticfiles; durable fix = scripts/collectstatic.sh which mkdir -p staticfiles on the host (inherits itsupport) and guards on ownership before collecting. staticfiles are build artifacts, gitignored — never commit them.

Two verify-block slips (no code defect): 6.2b heredoc swallowed the echo "exit: $?" line (reported Python print, not shell exit — templates did load); 6.2d's first / curl exposed worker-staleness after check had already passed. Lesson: keep exit: echoes outside heredocs; after a running-process change, verify via live curl, not just manage.py check.

C4 close state:

text
HEAD      fefaf03  c4-static-serving
Parent    1de5029  c4-base-templates
Parent    8799993  c3-core-models
Migrations core: 0001 [X], 0002 [X]  (no 0003)
Stack: db healthy · web healthy · nginx Up
Acceptance: check 0 · migprobe 0 · / 200 · /health/ 200 · /admin/ 302 · css 200 · js 200
PART C — Spec quick-reference (unchanged; for C5+)
Done: 8 of 18 core tables — site, user · department, designation, role, permission, user_role, role_permission.
Remaining core (10): user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme. Plus 3 forms/workflow + 7 profile tables (later phases).
Seed: Sites HO/FAC/WH/LAB · Roles super_admin, admin, hod, sr_manager, manager, supervisor, employee · Permissions module.action.
Rules: soft delete only, no hard deletes · site_id on every business table · conditional-unique active pattern on natural keys · file limits 5 MB / PDF-JPG-PNG / 10 docs · passwords hybrid AES-256 (SU-only decrypt) · 15-min session + 2 concurrent + 3-attempt lockout.
Secret routes: /sys-console-x9 (SU, zero trace, only /var/log/ess-su.enc), /sys-init-x9 (first SU+Admin+Permanent license).
Licensing: Trial 7d (3 phones) / Monthly 30d (2 emails) / Permanent 365d (phone+email pair) · states not_activated→active→expired→locked · offline RSA-signed license.lic.
Module isolation: each modules/<name>/ only models/ views/ templates/ theme.json permissions.py module_config.py urls.py forms_engine_hooks.py. No cross-module imports.

PART D — Working rules (non-negotiable)
One sub-step at a time · verify block after each · stop and wait for confirmation · no auto-advance · short outputs (current sub-step only) · nano for files >~15 lines (full-file heredoc only when replacing a whole corrupted file — note it) · plain ASCII in pasted commands · no #-comment-only verify blocks (real commands only) · makemigrations --check --dry-run exit 0 before any model commit · split migrate: makemigrations → inspect → verify → migrate → verify · diagnose before retry · no bundling of conditional branches (label 6.xa/6.xb, wait between) · never pipe docker compose build/up through tail/head · short + full summary on step completion.

Lessons carried forward (all steps):

Step 2 dirs are namespace packages — startapp refuses; populate by hand.

AUTH_USER_MODEL change → immediately makemigrations, or every migrate fails.

Full-file heredoc can silently truncate settings — verify with git diff HEAD.

Container-generated files can be root-owned — chown before git add (migrations) and before collectstatic (volumes).

Compose crash-loop + health poll — the app recovers on restart once migrations exist; health-wait loop, not rebuild.

.env.example is frozen — do not edit.

Site/User have no created_at/updated_at — probe _meta.get_fields() before admin list_display/list_filter/raw_id_fields.

/app is a bind mount — a failed import after editing usually means "edit didn't save," not "container stale" (cat -A host vs container first).

nano save: Ctrl+O → Enter → Ctrl+X (skipping Enter = most common "saved nothing").

Model property (Permission.code) cannot go in list_display directly — use @admin.display.

Gunicorn does not hot-reload urls.py — restart web after URLconf/settings edits (C4).

staticfiles/ must be host-owned before collectstatic — use scripts/collectstatic.sh; never commit artifacts (C4).

Verify live behaviour with curl, not just manage.py check, when a running process must pick up a change (C4).

Next: C5 (last Foundation step). On your word only — supply the verbatim C5 line or say "go with your recommendation." Nothing further until then.

