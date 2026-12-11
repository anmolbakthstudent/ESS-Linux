ESS Enterprise Portal — Continuation Summary (to start Step 6 / C4)
Purpose: Paste this entire message as the first message in a new chat to resume exactly at Step 6 (Build Plan C4). Steps 1–5 are complete and committed. Do not redo any of them.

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
Git commits so far	9ea1011 (Step 2), e619380 (Step 3 / C1), acb8c66 (Step 4 / C2), 8799993 (Step 5 / C3)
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
Goal: core app + core.User (AbstractUser) — foundation for the core engine.

File	Lines	Purpose
config/settings/base.py	+3	"core" in INSTALLED_APPS; AUTH_USER_MODEL = "core.User"
core/__init__.py	0	Package marker
core/apps.py	12	CoreConfig, BigAutoField
core/migrations/__init__.py	0	Migrations package marker
core/migrations/0001_initial.py	67	Create Site + Create User
core/models/__init__.py	(4 → now 17)	Exports
core/models/site.py	37	Site — code (unique), name, is_active, soft-delete trio, soft_delete()
core/models/user.py	60	User(AbstractUser) + site FK, employee_code (unique, nullable), soft-delete trio, soft_delete(by_user)
Key events in Step 4:

startapp core refused — core/ already existed as a Step 2 namespace package. Populated by hand, did not delete frozen artifact.

core.User references "core.Site" as string FK → needed a minimal Site stub before makemigrations.

First base.py nano edit truncated the file; recovered from git HEAD, re-applied 3-line edit via full-file heredoc.

Fresh DB required (ess_pgdata wiped) because C1's auth.User migrations already existed.

ess_web crash-looped on ValueError: Dependency on app with no migrations: core → fixed by makemigrations core in a one-shot container before migrate.

chown root-owned 0001_initial.py → itsupport:itsupport.

Step 5 — Build Plan C3: next core models (RBAC + org foundation) ✅ (commit 8799993, 9 files, +828 / −1)
Scope confirmed as (a) next core models, built exploratory-first (Department → Designation) then extended to full RBAC graph. Sub-steps 5.1–5.8.

Models added (6, all site-scoped, all soft-delete):

Model	Key fields	Constraint
Department	site (PROTECT), code, name, is_active, soft-delete trio	unique active (site, code)
Designation	site, optional department (SET_NULL), code, name, level, is_active, soft-delete trio	unique active (site, code)
Role	site, code, name, description, is_system, is_active, soft-delete trio; soft_delete() refuses is_system=True	unique active (site, code)
Permission	site, module, action, description, is_system, is_active, soft-delete trio; code property = module.action; soft_delete() refuses is_system=True	unique active (site, module, action)
UserRole	site, user (CASCADE), role (PROTECT), is_primary, assigned_by, assigned_at, soft-delete trio	unique active (site, user, role)
RolePermission	site, role (CASCADE), permission (PROTECT), granted_by, granted_at, soft-delete trio	unique active (site, role, permission)
Files (9): 6 model files + core/models/__init__.py (exports 8) + core/admin.py (new, 8 ModelAdmins, raw_id_fields on FKs, PermissionAdmin.code via @admin.display) + core/migrations/0002_...py (6 CreateModel + 6 AddConstraint, purely additive, depends on 0001_initial, itsupport:itsupport).

Verified: check clean · showmigrations core [X] 0001+[X] 0002 · makemigrations --check → No changes detected exit 0 · /health/ 200 JSON · /admin/ 302→login 200 · db/web healthy, nginx Up · working tree clean · HEAD 8799993.

Key events in Step 5:

5.2 ImportError — nano save to __init__.py didn't take (Ctrl+O→Enter skipped). Diagnosed via host-vs-container cat -A: /app is a bind mount, so container mirrors host live — no rebuild needed, just a proper save.

5.7a admin.E108 — SiteAdmin.list_display referenced created_at, but Site has no created_at (only code/name/is_active + soft-delete trio). Probed actual Site/User fields, removed it, check clean. User also lacks created_at (only date_joined).

5.7c verify slip — I wrote the verify block as # comments; pasted lines (showmigrations core, /health/, /admin/) were interpreted as shell commands → command not found / No such file. The migrate itself succeeded (Applying core.0002_... OK). Re-issued with real docker compose exec ... manage.py showmigrations and curl forms — all green.

4. Running stack state (as of last commit)
Container	Image	Status
ess_db	postgres:16-alpine	healthy
ess_web	ess-web:latest	healthy, gunicorn on 8000 (internal)
ess_nginx	nginx:1.27-alpine	Up, host 0.0.0.0:8000→80
DB migrations in volume: contenttypes, auth, core, admin, sessions — all [X], no real data. core at 0002.

core/migrations/0001_initial.py and 0002_...py owned by itsupport:itsupport.

5. Frozen spec — critical details (reference)
Data model — 25 tables
Core (18): site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme

Forms/workflow (3): form_definition, workflow_definition, backup_record

Profile (7): employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

Done so far (8 of 18 core): site, user (Step 4) · department, designation, role, permission, user_role, role_permission (Step 5 / C3).
Not yet (10 core + all forms/workflow/profile): user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme; all 3 forms/workflow tables; all 7 profile tables.

Seed data
Sites: HO, FAC, WH, LAB

Roles: super_admin, admin, hod, sr_manager, manager, supervisor, employee

RBAC
Permission format: module.action (e.g. profile.view_team, admin.users.create) — implemented as Permission.code property.

Standard actions: view_self, view_team, view_site, view_all, create, edit_own, edit_team, edit_all, accept, approve, reject, delete, export, import, configure — documented, not enforced as choices.

Super Admin Secret URL
/sys-console-x9 (no menu, no trace)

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
Each modules/<name>/ contains only: models/, views/, templates/, theme.json, permissions.py, module_config.py, urls.py, forms_engine_hooks.py. No cross-module imports.

Other rules
Soft delete only — no hard deletes ever

File limits: 5 MB max, PDF/JPG/PNG, max 10 docs per employee

Passwords: hybrid AES-256, decryptable only via SU secret URL

Multi-site: site_id on every business table

6. Build roadmap (32 coding steps)
Phase	Steps	Description
Foundation	C1–C5	Docker, settings, PostgreSQL, first migration, base templates
Core engine	C6–C14	Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing
Admin Portal	C15–C24	All 22 admin screens
Profile module	C25–C30	All 9 profile screens
Polish	C31–C32	i18n pass, tests, docs, v0.1.0 tag
Current position: Steps 1–5 complete (C1 + C2 + C3 done). Next: Step 6 = Build Plan C4.

7. Step 6 (C4) — scope to confirm before starting
Per the frozen 32-step plan, C4 continues the Foundation phase (C1–C5). C1 = Docker/settings; C2 = core app + User; C3 = 6 RBAC/org models. C4 is the next foundational layer — the summary does not pin C4's exact definition (only C3 was pinned). Candidates:

(a) Next batch of core tables — likely audit_log, notification, notification_template, setting, module_registry, module_theme, user_session (7 of the remaining 10 core tables), or a subset.

(b) Base templates + layout scaffolding (foundation phase explicitly mentions "base templates").

(c) DRF baseline config + auth endpoints (moved later than C3's original (b) option).

(d) Logging / settings hardening (dev vs prod split refinement).

Confirm the exact C4 line with the user before sub-step 6.1. Do not invent scope. The user has the frozen 32-step plan; ask for the C4 definition if unclear.

Expected shape, if C4 = (a) next core models:

Create core/models/{audit_log,notification,notification_template,setting,...}.py — one model per file, matching the 18-core-table spec.

Add to core/models/__init__.py exports.

Create/extend core/admin.py registrations.

makemigrations core → 0003_... (additive on existing DB, no fresh DB required) + migrate.

Verify: check, showmigrations core all [X], makemigrations --check exit 0, /health/ 200, /admin/ 200.

Commit as c4-....

Expected shape, if C4 = (b) base templates:

Create core/templates/base.html + partials (nav, sidebar, messages, footer), core/static/ if needed.

Update config/settings/base.py TEMPLATES/STATICFILES_DIRS if not already correct.

A minimal / view + config/urls.py route so the base template renders and can be curl-verified.

No migration. Verify: check, / 200 with expected HTML, /health/ 200, /admin/ 200.

Commit as c4-....

8. Working rules (non-negotiable — user preferences)
One sub-step at a time. After each sub-step, give the verify command and stop. Wait for confirmation before the next sub-step. No auto-advance.

Wait for confirmation — do not proceed without explicit go-ahead.

Short outputs only — just the current sub-step, not the whole plan.

Every sub-step ends with a verify command block for the user to paste output back.

nano, not heredoc, for any file > ~15 lines. (Exception: full-file heredoc overwrite is allowed when replacing a whole file that was corrupted — note it explicitly.)

No emojis in shell heredocs — plain ASCII only in pasted commands.

Diagnose before retrying. On failure, inspect first; don't blindly retry.

No bundling of conditional branches. If a step has "if X do A, if Y do B," split into labeled sub-steps (5.1a, 5.1b, …) and wait between them.

Never pipe docker compose build/up through tail/head — hides progress and exit codes.

Docker healthcheck: check both Dockerfile HEALTHCHECK and docker-compose.yml service healthcheck:. Compose override wins. docker compose config shows the resolved merged config.

sed delimiter: if content contains |, use # or @.

Short summary + full summary on step completion — give both.

Verify blocks must be real commands, not # comments — comment-only lines get pasted and executed literally (learned in 5.7c).

9. Lessons carried forward (Step 4 + Step 5)
From Step 4:

Step 2 skeleton dirs are namespace packages — startapp will refuse; populate by hand, do not delete frozen artifacts.

Any AUTH_USER_MODEL change must be immediately followed by makemigrations, or every migrate fails with the lazy-reference error.

Full-file heredoc overwrite is safer than multi-insert nano for settings files — one mistaken save can silently truncate ~40 lines.

Container-generated files can be root-owned; chown before git add.

Compose crash-loop + health poll: app recovers on next restart once migrations exist — health-wait loop is the right tool, not a rebuild.

.env.example is a frozen Step 2 artifact — do not edit it.

config/settings/base.py is verified against git HEAD + 3 lines; any further edit must be verified by git diff HEAD.

From Step 5 (new):

Site and User have no created_at/updated_at (unlike the 6 C3 models). User has date_joined from AbstractUser. Probe _meta.get_fields() before putting a field in admin list_display/list_filter/raw_id_fields.

/app is a bind mount (.:/app) — host edits are live. A failed import after editing almost always means "edit didn't save," not "container stale." First move: cat -A host vs cat -A container.

nano save: always Ctrl+O → Enter (confirms filename) → Ctrl+X. Skipping Enter is the most common "saved nothing" path.

Admin: a model property (like Permission.code) cannot go in list_display directly — use an @admin.display method.

makemigrations --check --dry-run exit 0 / "No changes detected" is the green light that model files = DB state. Run it before every commit that touches models.

Split migrate steps: makemigrations (writes file, inspect it) → verify → migrate → verify. Don't bundle. Editing an unapplied migration is safe; editing an applied one is not.

Conditional-unique pattern: UniqueConstraint(fields=[...], condition=Q(is_deleted=False), name="uniq_..._active") — lets soft-deleted rows free the key for reuse. Use on every soft-deletable business table with a natural key.

10. How to use this file in a new chat
Save this as Continuation4.md (or similar) in the ESS-Linux GitHub repo (same place as Continuation3.md).

Open a new chat with the assistant.

Paste this entire message as the first message.

Add one line at the end:

Above is the continuation context for the ESS Enterprise Portal project. We are at Step 6 (Build Plan C4). Steps 1–5 are complete (9ea1011 + e619380 + acb8c66 + 8799993). Please confirm the C4 scope (one paragraph), then proceed with sub-step 6.1 only — the first diagnostic. One sub-step at a time, wait for my confirmation before moving on.

11. The immediate next command (for the new chat)
Sub-step 6.1 — confirm C4 scope + first diagnostic (current state check)
The new chat should:

Present the C4 scope (one paragraph) — ask the user to confirm the exact C4 line from the frozen 32-step plan if not obvious (see §7 candidates a/b/c/d).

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
echo "=== stack health ===" &&
docker compose ps &&
echo "" &&
echo "=== migrations in DB (core) ===" &&
docker compose exec -T web python manage.py showmigrations core 2>&1 &&
echo "" &&
echo "=== no-drift probe (expect: No changes detected, exit 0) ===" &&
docker compose exec -T web python manage.py makemigrations core --check --dry-run 2>&1 &&
echo "probe exit: $?"
Expected: 4 commits (8799993 HEAD), clean tree, core/models/ = __init__.py + 8 model files, core/migrations/ = __init__.py + 0001_initial.py + 0002_...py, core/admin.py registers 8 models, stack all healthy, core [X] 0001 + [X] 0002, no-drift probe exit 0.

Then 6.2+ proceed one sub-step at a time per C4's confirmed scope.

END OF CONTINUATION SUMMARY.

