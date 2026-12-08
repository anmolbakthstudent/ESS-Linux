ESS Enterprise Portal — Continuation Summary (to start Step 5)
Purpose: Paste this entire message as the first message in a new chat to resume exactly at Step 5 (Build Plan C3). Steps 1–4 are complete and committed. Do not redo any of them.

1. Project identity (locked)
Field	Value
Project	ESS Enterprise Portal
Codename	ess
Author / sole developer	Azeem Ahmed
License	Proprietary — © 2026 Azeem Ahmed
Repo (local)	/home/itsupport/projects/ess
Repo (remote)	NOT YET CONNECTED (private GitHub ess-portal — to be added in a later C step)
Branch	main
Version target	v0.1.0 (Phase 1 complete)
Spec version	3.0 FINAL — Steps 1–8 FROZEN
2. Environment (confirmed working)
Item	Value
OS	Linux Mint (Ubuntu 22.04-based)
User	itsupport (UID 1000, in docker group)
Project root	/home/itsupport/projects/ess
Docker	29.9.2 ✅
Docker Compose	v5.6.1 ✅
Python (host)	3.12.3 ✅
Git	2.43.0, branch main
Git commits so far	9ea1011 (Step 2), e619380 (Step 3), acb8c66 (Step 4 / C2)
3. Progress so far
Step 1 — README ✅
README.md 176 lines / 5194 bytes. Project identity, philosophy, Phase 1 scope, folder structure, tech stack, security, licensing, roadmap.

Step 2 — Project skeleton ✅ (commit 9ea1011)
33 directories, 17 files committed, 300 insertions. .gitignore (457 B, catches .env at line 19), .env.example (1103 B, 28 vars, 38 lines — frozen artifact, do not edit), 11 docs/ stubs, README.md, 3 .gitkeep files.

Step 3 — Build Plan C1: Docker + Django skeleton ✅ (commit e619380, 11 files, 285 insertions)
Files: requirements.txt, Dockerfile, docker-compose.yml, config/nginx/ess.conf, config/__init__.py, config/settings/{base,dev,prod}.py, config/urls.py, config/wsgi.py, manage.py.

requirements.txt: Django 5.1.4, DRF 3.15.2, psycopg[binary] 3.2.3, gunicorn 23.0.0, python-dotenv 1.0.1, django-environ 0.11.2

Dockerfile: python:3.12-slim, non-root essuser, healthcheck /health/ (20 s start_period)

docker-compose.yml: db (postgres:16-alpine) + web (ess-web, gunicorn 8000 internal) + nginx (nginx:1.27-alpine, host 0.0.0.0:8000→80), all healthchecked. Note: web service has a healthcheck: block that overrides the Dockerfile — both must stay in sync (/health/, 20 s).

.env (gitignored, NOT committed): 38 lines, 28 vars. Real DJANGO_SECRET_KEY + POSTGRES_PASSWORD. POSTGRES_USER=ess_user, POSTGRES_DB=ess, POSTGRES_HOST=db, POSTGRES_PORT=5432, DJANGO_SETTINGS_MODULE=config.settings.dev.

Verified: manage.py check clean · admin static present · /admin/login/ 200 · /health/ 200 JSON · db/web healthy, nginx Up · nginx -t ok · working tree clean.

Step 4 — Build Plan C2: first Django app + custom User model ✅ (commit acb8c66, 8 files, +183 insertions)
Goal: core app + core.User (AbstractUser) — foundation for the whole core engine.

File	Lines	Purpose
config/settings/base.py	+3	"core" in INSTALLED_APPS; AUTH_USER_MODEL = "core.User"; blank line (clean 3-line diff vs HEAD)
core/__init__.py	0	Package marker (fixes Step 2 namespace-package conflict)
core/apps.py	12	CoreConfig, default_auto_field = BigAutoField, no-op ready() stub
core/migrations/__init__.py	0	Migrations package marker
core/migrations/0001_initial.py	67	Create Site + Create User
core/models/__init__.py	4	Exports Site, User
core/models/site.py	37	Site — code (unique), name, is_active, soft-delete trio, soft_delete()
core/models/user.py	60	User(AbstractUser) + site FK, employee_code (unique, nullable), soft-delete trio, soft_delete(by_user)
Key events during Step 4:

startapp core refused — core/ already existed as a Step 2 namespace package (10 empty subdirs, no __init__.py). Did not delete the frozen artifact; populated it by hand.

core.User references "core.Site" as string FK → needed a minimal Site stub before makemigrations.

First base.py nano edit truncated the file (lost TEMPLATES, DATABASES, i18n, static/media, DEFAULT_AUTO_FIELD). Recovered from git HEAD, re-applied 3-line edit via full-file heredoc.

Fresh DB required (C1's auth.User migrations already existed): ess_pgdata wiped (docker compose down -v), recreated. ess_web crash-looped on ValueError: Dependency on app with no migrations: core. Fixed by running makemigrations core in a one-shot container before migrate.

migrate applied clean, order: contenttypes → auth → core → admin → sessions, all OK.

chown the root-owned 0001_initial.py → itsupport:itsupport. ess_web recovered to healthy on next restart.

Verified: manage.py check clean · showmigrations core → [X] 0001_initial (auth all 12 [X]) · /health/ 200 {"status": "ok", "app": "ess"} · /admin/login/ 200 · db healthy / web healthy / nginx Up · working tree clean.

4. Running stack state (as of last commit)
ess_db — postgres:16-alpine, healthy, fresh volume created Step 4

ess_web — ess-web:latest, healthy, gunicorn on 8000 (internal)

ess_nginx — nginx:1.27-alpine, Up, host 0.0.0.0:8000→80

DB migrations in volume: contenttypes, auth, core, admin, sessions — all [X], no real data.

core/migrations/0001_initial.py owned by itsupport:itsupport.

5. Frozen spec — critical details (reference)
Data model — 25 tables
Core (18): site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme

Forms/workflow (3): form_definition, workflow_definition, backup_record

Profile (7): employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

Done so far: site, user. Not yet: everything else.

Seed data
Sites: HO, FAC, WH, LAB

Roles: super_admin, admin, hod, sr_manager, manager, supervisor, employee

RBAC
Permission format: module.action (e.g. profile.view_team, admin.users.create)

Standard actions: view_self, view_team, view_site, view_all, create, edit_own, edit_team, edit_all, accept, approve, reject, delete, export, import, configure

Super Admin
Secret URL /sys-console-x9 (no menu, no trace)

Init URL /sys-init-x9 — creates first SU + Admin + Permanent license

Only trace: /var/log/ess-su.enc (AES-256, root SSH only)

Always works even when system fully locked

CLI equivalent: ess_license.py

Licensing
Trial 7d (3 phones burned at activation) / Monthly 30d (2 emails burned) / Permanent 365d (phone+email pair, renewable with SAME pair)

States: not_activated → active → expired → locked (SU unlock only)

Offline-first: local RSA-signed license.lic verified at startup

Sessions
15-min timeout, 60 s warning modal · Max 2 concurrent · 3-attempt lockout

Module isolation
Each modules/<x>/ contains only: models/, views/, templates/, theme.json, permissions.py, module_config.py, urls.py, forms_engine_hooks.py. No cross-module imports.

Other rules
Soft delete only — no hard deletes ever

File limits: 5 MB max, PDF/JPG/PNG, max 10 docs per employee

Passwords: hybrid AES-256, decryptable only via SU secret URL

Multi-site: site_id on every business table

Build roadmap (32 coding steps)
Phase	Steps	Description
Foundation	C1–C5	Docker, settings, PostgreSQL, first migration, base templates
Core engine	C6–C14	Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing
Admin Portal	C15–C24	All 22 admin screens
Profile module	C25–C30	All 9 profile screens
Polish	C31–C32	i18n pass, tests, docs, v0.1.0 tag
Current position: Steps 1–4 complete (C1 + C2 done). Next: Step 5 = Build Plan C3.

6. Step 5 (C3) — scope to confirm before starting
Per the frozen 32-step plan, C3 continues the Foundation phase (C1–C5). C1 = Docker/settings skeleton; C2 = core app + custom User. C3 is the next foundational layer — expected to be one of:

(a) Next core model tables (Department / Designation / Role / Permission scaffolding), or

(b) DRF baseline config + auth endpoints, or

(c) Logging / settings hardening (dev vs prod split refinement)

Confirm the exact C3 line with the user before sub-step 5.1. Do not invent scope. The user has the frozen 32-step plan; ask for the C3 definition if unclear.

Expected shape, if C3 = (a) next core models:

Create core/models/{department,designation,role,permission,...}.py — one model per file, matching the 18-core-table spec.

Add to core/models/__init__.py exports.

makemigrations core (new migration, e.g. 0002_...) + migrate — no fresh DB required (additive migration on existing DB).

Update core/admin.py (does not yet exist — create it) to register the new models.

Verify: check, showmigrations core all [X], /health/ 200, /admin/ 200.

Commit as c3-....

7. Working rules (non-negotiable — user preferences)
One sub-step at a time. After each sub-step, give the verify command and stop. Wait for confirmation before the next sub-step. No auto-advance.

Wait for confirmation — do not proceed without explicit go-ahead.

Short outputs only — just the current sub-step, not the whole plan.

Every sub-step ends with a verify command block for the user to paste output back.

nano, not heredoc, for any file > ~15 lines. (Exception used in Step 4: full-file heredoc overwrite for settings recovery — this is allowed when replacing a whole file that was corrupted; note it explicitly.)

No emojis in shell heredocs — plain ASCII only in pasted commands.

Diagnose before retrying. On failure, inspect first; don't blindly retry.

No bundling of conditional branches. If a step has "if X do A, if Y do B," split into labeled sub-steps (5.1a, 5.1b, …) and wait between them.

Never pipe docker compose build/up through tail/head — hides progress and exit codes.

Docker healthcheck: check both Dockerfile HEALTHCHECK and docker-compose.yml service healthcheck:. Compose override wins. docker compose config shows the resolved merged config.

sed delimiter: if content contains |, use # or @.

Short summary + full summary on step completion — give both.

Lessons from Step 4 (carry forward)
Step 2 skeleton dirs are namespace packages — startapp will refuse; populate by hand, do not delete frozen artifacts.

Any AUTH_USER_MODEL change must be immediately followed by makemigrations <app>, or every migrate (including container boot-migrate) fails with the lazy-reference error.

Full-file heredoc overwrite is safer than multi-insert nano for settings files — one mistaken save can silently truncate ~40 lines.

Container-generated files are root-owned; chown before git add.

Compose crash-loop + health poll: the app recovers on its own next restart once migrations exist — the health-wait loop is the right tool, not a rebuild.

.env.example is a frozen Step 2 artifact — do not edit it.

config/settings/base.py is verified against git HEAD + 3 lines; any further edit must be verified by git diff HEAD.

8. How to use this file in a new chat
Upload this file to GitHub (e.g. Continuation3.md in the ESS-Linux repo).

Open a new chat with the assistant.

Paste this entire message as the first message.

Add one line at the end:

Above is the continuation context for the ESS Enterprise Portal project. We are at Step 5 (Build Plan C3). Steps 1–4 are complete (9ea1011 + e619380 + acb8c66). Please confirm the C3 scope (one paragraph), then proceed with sub-step 5.1 only — the first diagnostic. One sub-step at a time, wait for my confirmation before moving on.

9. The immediate next command (for the new chat)
Sub-step 5.1 — confirm C3 scope + first diagnostic (current state check)

The new chat should:

Present the C3 scope (one paragraph) — ask the user to confirm the exact C3 line from the frozen 32-step plan if not obvious.

Then issue the first diagnostic — read-only, changes nothing:

bash
cd /home/itsupport/projects/ess && \
echo "=== last 5 commits ===" && \
git log --oneline -5 && \
echo "" && \
echo "=== working tree status ===" && \
git status --short && \
echo "" && \
echo "=== core/models/ current ===" && \
ls -la core/models/ && \
echo "" && \
echo "=== core/migrations/ current ===" && \
ls -la core/migrations/ && \
echo "" && \
echo "=== current INSTALLED_APPS + AUTH_USER_MODEL ===" && \
grep -nE 'INSTALLED_APPS|AUTH_USER_MODEL' -A 10 config/settings/base.py | head -20 && \
echo "" && \
echo "=== stack health ===" && \
docker compose ps && \
echo "" && \
echo "=== migrations in DB ===" && \
docker compose exec -T web python manage.py showmigrations core 2>&1
Expected: 3 commits (acb8c66 HEAD), clean tree, core/models/ = __init__.py+site.py+user.py, core/migrations/ = __init__.py+0001_initial.py, core in INSTALLED_APPS + AUTH_USER_MODEL = "core.User", stack all healthy, core [X] 0001_initial.

Then 5.2+ proceed one sub-step at a time per C3's confirmed scope.

END OF CONTINUATION SUMMARY.
