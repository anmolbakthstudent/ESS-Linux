ESS Enterprise Portal — Continuation Summary (to start Step 4)
Purpose: Paste this entire message into a new chat to resume exactly at Step 4 (Build Plan C2). Steps 1–3 are complete and committed. Do not redo any of them.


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
pip	24.0 ✅
venv	available ✅
Git	2.43.0, branch main
Git commits so far	9ea1011 (Step 2), e619380 (Step 3)
3. Progress so far
Step 1 — README ✅
README.md 176 lines / 5194 bytes. Project identity, philosophy, Phase 1 scope, folder structure, tech stack, security, licensing, roadmap.

Step 2 — Project skeleton ✅ (commit 9ea1011)
33 directories, 17 files committed, 300 insertions. Folder tree matches frozen spec. .gitignore (457 B, catches .env at line 19), .env.example (1103 B, 28 vars, 38 lines), 11 docs/ stubs, README.md, 3 .gitkeep files.

Step 3 — Build Plan C1: Docker + Django skeleton ✅ (commit e619380, 11 files, 285 insertions)
Files committed:

File	Lines	Bytes	Purpose
requirements.txt	9	222	Django 5.1.4, DRF 3.15.2, psycopg[binary] 3.2.3, gunicorn 23.0.0, python-dotenv 1.0.1, django-environ 0.11.2
Dockerfile	28	755	python:3.12-slim, non-root essuser, gunicorn, healthcheck /health/
docker-compose.yml	69	1609+	db (postgres:16-alpine) + web (gunicorn + migrate-on-boot) + nginx
config/nginx/ess.conf	31	622	Proxy to web:8000, static/media aliases
config/__init__.py	0	0	Package marker
config/settings/base.py	~70	~2552	Shared settings, DJANGO_* env vars, postgres, i18n EN/UR, Asia/Karachi
config/settings/dev.py	14	370	DEBUG=True, ALLOWED_HOSTS=*, console email, INFO logging
config/settings/prod.py	10	417	DEBUG=False, secure cookie defaults, X-Frame DENY
config/urls.py	11	319	/admin/ + /health/ → {"status":"ok","app":"ess"}
config/wsgi.py	6	211	WSGI entrypoint, dev settings default
manage.py	21	607	Executable (100755 in git), standard Django script
.env (gitignored, NOT committed): 38 lines, 28 vars. Real DJANGO_SECRET_KEY (50-char token_urlsafe) and POSTGRES_PASSWORD (24-char token_urlsafe). POSTGRES_USER=ess_user, POSTGRES_DB=ess, POSTGRES_HOST=db, POSTGRES_PORT=5432. DJANGO_SETTINGS_MODULE=config.settings.dev.

Verified (all ✅):

manage.py check → no issues

showmigrations → all [X] (admin 3, auth 12, contenttypes 2, sessions 1)

Admin static (css, img, js) present in container

/admin/login/ → 200

/health/ → 200 with correct JSON body

docker compose ps → db healthy, web healthy, nginx Up

nginx -t → syntax ok, test successful

Working tree clean, .env not in git, base.py.bak removed pre-commit

Running stack state (as of last commit):

ess_db — postgres:16-alpine, healthy

ess_web — ess-web:latest, healthy, gunicorn on 8000 (internal)

ess_nginx — nginx:1.27-alpine, Up, host 0.0.0.0:8000→80

Issues fixed during Step 3 (lessons for Step 4+):

.env.example ↔ base.py key mismatch → harmonized on DJANGO_* prefix (Option X: patched base.py, left .env.example untouched).

Docker created config/nginx/ess.conf as a directory on first up (bind-mount footgun when source file is missing) → sudo rm -rf config/nginx, recreated as real file via nano.

Main loop — web stuck unhealthy: docker-compose.yml service-level healthcheck: was overriding the Dockerfile HEALTHCHECK. Patched /+40s → /health/+20s in the compose file. --no-cache rebuild did not help because compose override wins regardless. Diagnostic: docker compose config shows the resolved merged config — always check that, not just the individual files.

Stray config/settings/base.py.bak → removed before commit.

sed delimiter collision (| inside || exit 1) → reran with # delimiter.

4. Frozen spec — critical details (reference)
Data model — 25 tables
Core (18): site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme

Forms/workflow (3): form_definition, workflow_definition, backup_record

Profile (7): employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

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
15-min timeout, 60 s warning modal

Max 2 concurrent

3-attempt lockout

Module isolation
Each modules/<name>/ contains only: models/, views/, templates/, theme.json, permissions.py, module_config.py, urls.py, forms_engine_hooks.py. No cross-module imports.

Other rules
Soft delete only — no hard deletes ever

File limits: 5 MB max, PDF/JPG/PNG, max 10 docs per employee

Passwords: hybrid AES-256, decryptable only via SU secret URL

Multi-site: site_id on every business table

5. Build roadmap (32 coding steps)
Phase	Steps	Description
Foundation	C1–C5	Docker, settings, PostgreSQL, first migration, base templates
Core engine	C6–C14	Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing
Admin Portal	C15–C24	All 22 admin screens
Profile module	C25–C30	All 9 profile screens
Polish	C31–C32	i18n pass, tests, docs, v0.1.0 tag
Current position: Steps 1–3 complete (C1 done). Next: Step 4 = Build Plan C2.

6. Step 4 (C2) — scope to confirm before starting
Per the frozen 32-step plan, C2 should be the first Django app + custom User model — the foundation the entire core engine hangs off. Expected content (to be confirmed with the user before sub-step 4.1):

Create the core app skeleton (core/apps.py, core/models/__init__.py, core/__init__.py)

Define the custom User model (AbstractUser subclass, site FK, employee_code, soft-delete fields, etc.) — replaces Django's default auth.User

Set AUTH_USER_MODEL = "core.User" in config/settings/base.py before first migrate

Add core to INSTALLED_APPS

makemigrations core + migrate

Verify: python manage.py check, showmigrations core all [X], DB table created, admin still loads

Commit as c2-user-model (or similar)

⚠️ CRITICAL: Because we already ran the default auth.User migration in C1, adding a custom User model requires a fresh database (drop the ess_pgdata volume) OR careful migration surgery. The clean path is docker compose down -v && docker compose up -d after the AUTH_USER_MODEL change but before the first migrate of C2. The user must confirm this before 4.1 — it wipes the dev DB (no data to lose, just migrations).

7. Working rules (user preferences — must follow)
One sub-step at a time — user replies after each, no auto-advance (unless user says "auto move" — but the default is wait).

Wait for confirmation — do not proceed to next sub-step without explicit go-ahead.

Short outputs — give only the current sub-step, not the whole plan.

Verify command always — every sub-step ends with a command block for user to paste output back.

nano not heredoc — for files > ~15 lines, use nano, never cat <<EOF.

No emojis in shell heredocs — plain ASCII only in pasted commands.

Diagnose before retrying — on failure, stop and inspect before any second attempt.

No bundling of conditional branches — give one command, one expected output, one verify. If a step has "if X do A, if Y do B," split it into labeled sub-steps (4.1a, 4.1b, …) and wait between them.

Never pipe docker compose build/up through tail/head — it hides progress and can mask exit codes.

When a Docker healthcheck doesn't match what you think it should be — check BOTH the Dockerfile HEALTHCHECK and docker-compose.yml service healthcheck:. Compose override wins. Use docker compose config to see the resolved config.

sed delimiter — if content contains |, use # or @ as the delimiter.

Short summary + full summary — user wants both formats on step completion.

8. How to use this file in a new chat
Open a new chat with the assistant. Paste this entire message as the first message. Then add one line at the end:

Above is the continuation context for the ESS Enterprise Portal project. We are at Step 4 (Build Plan C2) — first Django app + custom User model. Steps 1–3 are complete (9ea1011 + e619380). Please confirm the Step 4 scope (especially the fresh-DB requirement for adding a custom User model after C1's migrations), then proceed with sub-step 4.1 only. One sub-step at a time, wait for my confirmation before moving on.

9. The immediate next command (for the new chat)
Sub-step 4.1 — confirm scope + fresh-DB decision for custom User model

The new chat should first present the C2 scope (custom User in core.User), then ask the user to confirm:

bash
# Verify the current DB state — this is what we're about to reset
cd /home/itsupport/projects/ess && echo "=== Current migrations ===" && docker compose exec -T web python manage.py showmigrations 2>&1 | head -30 && echo "" && echo "=== DB tables count ===" && docker compose exec -T db psql -U ess_user -d ess -c "\dt" 2>&1 | tail -5 && echo "" && echo "=== Volume size (data we'd lose — should be tiny, just migrations) ===" && docker volume inspect ess_ess_pgdata --format '{{.Mountpoint}}' 2>&1 && sudo du -sh $(docker volume inspect ess_ess_pgdata --format '{{.Mountpoint}}') 2>&1
Paste that output. If DB is empty of real data (expected — only Django's built-in tables exist), we proceed to 4.2 (create core app), then 4.3 (AUTH_USER_MODEL), then 4.4 (docker compose down -v), then 4.5 (up -d + makemigrations + migrate), then 4.6 (verify + commit as c2-user-model).

END OF CONTINUATION SUMMARY.
