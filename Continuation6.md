Continuation6.md — Resume at Step 6 / C6 (or C5 continuation)
Purpose: Paste this entire message as the first message in a new chat to resume exactly where this session ended. Steps 1–6 (C1–C5) are complete and committed. Do not redo any of them.

Project identity (locked)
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
Environment (confirmed working)
Item	Value
OS	Linux Mint (Ubuntu 22.04-based)
User	itsupport (UID 1000, in docker group)
Project root	/home/itsupport/projects/ess
Docker / Compose	29.9.2 / v5.6.1
Python (host)	3.12.3
Git	2.43.0, branch main
Stack	Django 5.1.4 · DRF 3.15.2 · PostgreSQL 16 (Docker) · Bootstrap 5 + HTMX + Alpine.js · nginx 1.27 · gunicorn 23
Commit history (11 commits — do NOT redo)
text
25d5a7c c5-notification: Notification model + admin + migration 0007
756311f c5-notification-template: NotificationTemplate model + admin + migration 0006
0f97555 c5-module-theme: ModuleTheme model + admin + migration 0005
7acdf24 c5-module-registry: ModuleRegistry model + admin + migration 0004
4786115 c5-setting: Setting model + admin + migration 0003
fefaf03 c4-static-serving: reproducible collectstatic script (host-owned staticfiles)
1de5029 c4-base-templates: base.html + partials + static stubs + / route
8799993 c3-core-models: Department, Designation, Role, Permission, UserRole, RolePermission + admin
acb8c66 c2-user-model: add core app with custom User + Site models
e619380 c1-docker-skeleton: Docker + Django skeleton, healthcheck verified
9ea1011 chore: project skeleton (Step 2) - folders, gitignore, env template, docs stubs, README
HEAD = 25d5a7c. Working tree clean.

Progress so far
Step 1 — README ✅
README.md (176 lines). Identity, philosophy, Phase 1 scope, folder structure, tech stack, security/licensing, roadmap.

Step 2 — Project skeleton ✅ (9ea1011)
33 dirs, 17 files, 300 insertions. .gitignore (catches .env), .env.example (1103 B, 28 vars, 38 lines — FROZEN, do not edit), 11 docs/ stubs, README.md, 3 .gitkeep.

Note: docs/*.md are empty 3-line stubs. The frozen 32-step plan is NOT on disk — confirmed during C4 and C5 scoping. Ask the user for the verbatim C-line before starting any new C-step.

Step 3 — C1: Docker + Django skeleton ✅ (e619380, 11 files, +285)
requirements.txt, Dockerfile (python:3.12-slim, non-root essuser, healthcheck /health/ 20 s), docker-compose.yml (db+web+nginx all healthchecked; web healthcheck overrides Dockerfile — keep both in sync), config/nginx/ess.conf, config/init.py, config/settings/{base,dev,prod}.py, config/urls.py, config/wsgi.py, manage.py.
.env (gitignored): POSTGRES_USER=ess_user, POSTGRES_DB=ess, DJANGO_SETTINGS_MODULE=config.settings.dev.

Step 4 — C2: core app + custom User ✅ (acb8c66, 8 files, +183)
core.User(AbstractUser) + core.Site. base.py +3: "core" in INSTALLED_APPS, AUTH_USER_MODEL = "core.User".

Site: code (unique), name, is_active, soft-delete trio, soft_delete().

User: AbstractUser + site FK, employee_code (unique nullable), soft-delete trio, soft_delete(by_user).

Migration 0001_initial. Fresh DB was required (C1's auth.User migrations already existed).

Step 5 — C3: RBAC + org foundation ✅ (8799993, 9 files, +828/−1)
6 models (all site-scoped, soft-delete, conditional-unique active):

Model	Key fields	Constraint
Department	site PROTECT, code, name, is_active	uniq active (site, code)
Designation	site, optional department SET_NULL, code, name, level	uniq active (site, code)
Role	code, name, description, is_system, is_active; soft_delete() refuses is_system	uniq active (site, code)
Permission	module, action, description, is_system; code property = module.action	uniq active (site, module, action)
UserRole	user CASCADE, role PROTECT, is_primary, assigned_by/at	uniq active (site, user, role)
RolePermission	role CASCADE, permission PROTECT, granted_by/at	uniq active (site, role, permission)
6 model files + core/models/__init__.py (exports 8) + core/admin.py (new, 8 ModelAdmins, raw_id_fields on FKs, PermissionAdmin.code via @admin.display) + 0002_...py. Purely additive.

Step 6 — C4: base templates + layout scaffolding ✅ (1de5029 + fefaf03)
Scope = Continuation4 candidate (b), no model change.

templates/base.html (33 L) — Bootstrap 5 + HTMX + Alpine CDN; 6 blocks (html_lang, html_dir, title, extra_css, content, extra_js); 4 partial includes.

templates/partials/{nav,sidebar,messages,footer}.html (27 L total).

static/css/ess.css + static/js/ess.js (stubs).

config/urls.py 13→20 L — added render import, home() view, path("", home, name="home").

scripts/collectstatic.sh (11 L, chmod +x) — host mkdir -p staticfiles + ownership guard + collectstatic --noinput.

Diagnoses: gunicorn doesn't hot-reload urls.py → docker compose restart web; staticfiles/ was root-owned → sudo chown -R itsupport:itsupport staticfiles, durable fix via the script. staticfiles/ is gitignored, never committed.

Step 6 — C5: next core models batch ✅ (5 of 10 remaining core tables)
Scope: setting, module_registry, module_theme, notification_template, notification (non-licensing, non-audit core tables). Each done with the same 7-sub-step pattern: write model → export in __init__.py → register admin → makemigrations + inspect → migrate + verify → stage 4 files → commit.

#	Model	File	Migration	FK to	Constraint	Commit
1	Setting	setting.py	0003_setting	Site PROTECT	uniq_setting_active_site_key on (site, key)	4786115
2	ModuleRegistry	module_registry.py	0004_moduleregistry	Site PROTECT	uniq_module_registry_active_site_code on (site, code)	7acdf24
3	ModuleTheme	module_theme.py	0005_moduletheme	Site PROTECT, ModuleRegistry CASCADE	uniq_module_theme_active_site_module on (site, module)	0f97555
4	NotificationTemplate	notification_template.py	0006_notificationtemplate	Site PROTECT	uniq_notification_template_active_site_code on (site, code)	756311f
5	Notification	notification.py	0007_notification	Site PROTECT, User PROTECT, NotificationTemplate PROTECT (nullable)	none — index idx_notif_recipient_read on (recipient, is_read)	25d5a7c
Details:

Setting: site, key (128), value (Text), description (255), is_active; soft_delete().

ModuleRegistry: site, code (64), name (128), version (32), description (Text), is_enabled (db_index), is_core, config (JSONField); soft_delete() sets is_enabled=False.

ModuleTheme: site, module (FK CASCADE → ModuleRegistry), name (64), primary_color/secondary_color (16), logo_path (255), extra (JSONField), is_active; soft_delete().

NotificationTemplate: site, code (64), name (128), channel (choices in_app/email/sms, default in_app, db_index), subject (255), body (Text), is_active; soft_delete().

Notification: site, recipient (FK PROTECT → User via settings.AUTH_USER_MODEL), template (FK PROTECT nullable → NotificationTemplate), title (255), body (Text), is_read (db_index), read_at, soft-delete trio; mark_read(), soft_delete(); Meta ordering=["-id"], composite index idx_notif_recipient_read on (recipient, is_read).

Running stack state (at C5 close)
Container	Image	Status
ess_db	postgres:16-alpine	Up (healthy)
ess_web	ess-web	Up (healthy), gunicorn :8000 internal
ess_nginx	nginx:1.27-alpine	Up, host 0.0.0.0:8000 → :80
DB migrations in volume: contenttypes, auth, admin, sessions all [X]; core at 0001–0007 [X]. No 0008. No real data.

Working tree: clean. HEAD 25d5a7c.

Acceptance at close: check 0 · makemigrations --check --dry-run 0 · / 200 · /health/ 200 · /admin/ 302 · /static/css/ess.css 200 · /static/js/ess.js 200.

Frozen spec — critical reference
Data model (25 tables)
Core (18): site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, license, license_burn_list, license_permanent_pair (5 remaining), plus 13 done (site, user, department, designation, role, permission, user_role, role_permission, setting, module_registry, module_theme, notification_template, notification).

Forms/workflow (3): form_definition, workflow_definition, backup_record.

Profile (7): employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity.

Done: 13 of 18 core tables. Remaining: 15 tables (5 core + 3 forms/workflow + 7 profile).

Seed data
Sites: HO, FAC, WH, LAB.

Roles: super_admin, admin, hod, sr_manager, manager, supervisor, employee.

Permissions: module.action (e.g. profile.view_team, admin.users.create) — implemented as Permission.code property.

Standard actions (documented, not enforced as choices): view_self, view_team, view_site, view_all, create, edit_own, edit_team, edit_all, accept, approve, reject, delete, export, import, configure.

Security / secret routes
Super Admin: /sys-console-x9 (no menu, no trace — only /var/log/ess-su.enc, AES-256, root SSH only).

Init: /sys-init-x9 — creates first SU + Admin + Permanent license.

CLI equivalent: ess_license.py.

Licensing: Trial 7d (3 phones burned at activation) / Monthly 30d (2 emails burned) / Permanent 365d (phone+email pair, renewable with SAME pair). States: not_activated → active → expired → locked (SU unlock only). Offline-first: local RSA-signed license.lic verified at startup.

Sessions: 15-min timeout, 60 s warning modal · max 2 concurrent · 3-attempt lockout.

Passwords: hybrid AES-256, decryptable only via SU secret URL.

Soft delete only — no hard deletes ever.

site_id on every business table.

File limits: 5 MB max, PDF/JPG/PNG, max 10 docs per employee.

Module isolation: each modules/<name>/ contains only models/, views/, templates/, theme.json, permissions.py, module_config.py, urls.py, forms_engine_hooks.py. No cross-module imports.

Build roadmap (32 coding steps)
Phase	Steps	Description	Status
Foundation	C1–C5	Docker, settings, PostgreSQL, first migration, base templates	C1✅ C2✅ C3✅ C4✅ C5✅
Core engine	C6–C14	Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing	not started
Admin Portal	C15–C24	All 22 admin screens	not started
Profile module	C25–C30	All 9 profile screens	not started
Polish	C31–C32	i18n pass, tests, docs, v0.1.0 tag	not started
Current position: Steps 1–6 complete (C1–C5). Next: C6 (Core Engine) — or continue C5 with the remaining 5 core tables, depending on the user's frozen-plan call.

Step 6 (next) — scope to confirm before starting
The frozen 32-step plan is NOT on disk (docs/09-build-plan.md and docs/00-FINAL-HANDOUT.md are empty stubs — verified in C4 and C5). Do not invent the next C-line.

The two open options from C5 close-out:

Option A — continue C5 with the remaining 5 core tables: user_session, audit_log, license, license_burn_list, license_permanent_pair. Parent-first ordering matters: license before license_burn_list and license_permanent_pair (same lesson as ModuleRegistry → ModuleTheme). Recommended order if A: user_session → audit_log → license → license_burn_list → license_permanent_pair.

Option B — close C5 as the 5-model batch and move to C6 (Core Engine: auth, RBAC enforcement, audit, module registry, theming, form builder, workflow, licensing). The next model would then belong to C6, not C5. C6's exact definition is not pinned — ask the user for the verbatim C6 line from the frozen plan.

Option C — some other split (e.g. audit_log + user_session next, licensing later; or stop models here and do DRF baseline / auth endpoints).

Ask the user to confirm the exact C-line before issuing any sub-step. If the user says "go with your recommendation," state the recommendation and justify it (as was done for C4 = candidate b, and C5 = candidate c).

Expected shape, if the next step = more core models: same 7-sub-step pattern as C5 — create core/models/<name>.py via heredoc → export in core/models/__init__.py (nano) → register <Name>Admin in core/admin.py (nano) → makemigrations core + inspect → migrate core + verify → stage 4 files → commit as <cN>-<name>: <Name> model + admin + migration 000N.

Expected shape, if the next step = C6 Core Engine (auth/RBAC/audit/etc.): likely involves core/auth/, core/rbac/, core/audit/ subpackages, DRF baseline, or auth endpoints — scope must come from the user's frozen C6 line, not invented.

Working rules (non-negotiable — user preferences)
One sub-step at a time. After each sub-step, give the verify command block and stop. Wait for confirmation before the next sub-step. No auto-advance.

Short outputs only — just the current sub-step, not the whole plan.

Heredoc allowed for new files (model files, scripts, templates); nano still for admin.py and any existing file > ~40 lines (amended in C5, user-approved). Plain ASCII only in pasted commands.

Diagnose before retrying. On failure, inspect first; no blind retries.

No bundling of conditional branches — split into labeled sub-steps (6.1a, 6.1b, …) and wait between.

Verify blocks must be real commands, never # comments.

makemigrations --check --dry-run exit 0 is the green light before any model commit.

Split migrate: makemigrations → inspect file → verify → migrate → verify.

Never pipe docker compose build/up through tail/head.

Docker healthcheck: check both Dockerfile HEALTHCHECK and compose healthcheck: — compose wins.

Short summary + full summary on step completion.

Verify live behaviour with curl, not just manage.py check, when a running process must pick up a change.

Keep echo exit: outside heredocs.

Lessons carried forward (all steps)
Step 2 / C1–C2:

Step 2 skeleton dirs are namespace packages — startapp refuses; populate by hand, do not delete frozen artifacts.

Any AUTH_USER_MODEL change → immediately makemigrations, or every migrate fails with the lazy-reference error.

Full-file heredoc can silently truncate settings — verify with git diff HEAD.

Container-generated files can be root-owned — chown before git add (migrations) and before collectstatic.

Compose crash-loop + health poll: app recovers on restart once migrations exist — health-wait loop, not rebuild.

.env.example is FROZEN — do not edit.

Site/User have no created_at/updated_at — probe _meta.get_fields() before admin list_display/list_filter/raw_id_fields. User has date_joined.

/app is a bind mount — a failed import after editing usually means "edit didn't save," not "container stale" (cat -A host vs container first).

nano save: Ctrl+O → Enter → Ctrl+X (skipping Enter = "saved nothing").

Model property (Permission.code) cannot go in list_display directly — use @admin.display.

Conditional-unique pattern: UniqueConstraint(fields=[...], condition=Q(is_deleted=False), name="uniq_..._active") on every soft-deletable business table with a natural key.

C4:

Gunicorn does not hot-reload urls.py — restart web after URLconf/settings edits.

staticfiles/ must be host-owned before collectstatic — use scripts/collectstatic.sh; never commit artifacts.

Verify live via curl, not just manage.py check, when a running process must pick up a change.

C5:

A model file on disk that is not imported in core/models/__init__.py is invisible to makemigrations — makemigrations --check will falsely report "No changes detected" (exit 0). Always export the new model in __init__.py before trusting a no-drift probe; the honest signal is makemigrations core --dry-run (no --check) listing the new model.

grep -c returning 0 exits 1 and breaks && chains — use ; in verify blocks when a match count of 0 is an expected pass.

python -c inside the container without django.setup() raises AppRegistryNotReady — not a real error.

Index names ≤ 30 chars — Django's models.E034 rejects any explicit Meta.indexes name longer than 30 chars (PostgreSQL identifier limit). idx_notification_recipient_read (31) failed; idx_notif_recipient_read (24) passed. Check index name length before the makemigrations probe.

Admin import blocks: trailing comma matters — when appending to a multi-line from .models import (...) block, confirm the previous last item ends with a comma. A missing comma produces SyntaxError at the first token of the next line, and Django admin autodiscovery crashes at startup.

AUTH_USER_MODEL in migrations — Django serializes an FK to the swappable user as to=settings.AUTH_USER_MODEL, not to='core.user'. That's correct, not a bug.

Parent-before-child migration ordering — ModuleRegistry → ModuleTheme (CASCADE FK), NotificationTemplate → Notification (nullable PROTECT FK). Generate and apply the parent migration first, then generate the child.

\d <table> in psql is the fastest way to confirm index names, FK targets, nullability, and jsonb/timestamp types — use it in every migrate verify block.

The immediate next command (for the new chat)
The new chat should:

Confirm the next C-line with the user — ask whether C5 continues with the remaining 5 core tables (Option A), or C6 begins (Option B), or some other split (Option C). Do not invent scope. The frozen plan is not on disk.

If the user says "go with your recommendation," state the recommendation and justify it before issuing the next sub-step.

Then issue the first diagnostic only — read-only, changes nothing. Suggested diagnostic (adapt to the confirmed C-line):

bash
cd /home/itsupport/projects/ess &&
echo "=== last 6 commits ===" &&
git log --oneline -6 &&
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
echo "probe exit: $?" &&
echo "" &&
echo "=== live routes ===" &&
curl -s -o /dev/null -w "home HTTP %{http_code}\n" http://localhost:8000/ &&
curl -s -o /dev/null -w "health HTTP %{http_code}\n" http://localhost:8000/health/ &&
curl -s -o /dev/null -w "admin HTTP %{http_code}\n" http://localhost:8000/admin/ &&
curl -s -o /dev/null -w "css HTTP %{http_code}\n" http://localhost:8000/static/css/ess.css &&
curl -s -o /dev/null -w "js HTTP %{http_code}\n" http://localhost:8000/static/js/ess.js
Expected baseline at this point: HEAD 25d5a7c (11 commits total), clean tree, core/models/ = __init__.py + 13 model files (site, user, department, designation, role, permission, user_role, role_permission, setting, module_registry, module_theme, notification_template, notification), core/migrations/ = __init__.py + 0001 through 0007, core/admin.py registers 13 models, stack all healthy (db+web healthy, nginx Up), core at 0001–0007 [X], no-drift probe exit 0, all five routes 200/200/302/200/200.

Stop after the diagnostic. Wait for the user's confirmation of the C-line, then issue only the next single sub-step.

How to use this file in a new chat
Save this as Continuation6.md in the ESS-Linux GitHub repo (same place as Continuation5.md).

Open a new chat with the assistant.

Paste this entire message as the first message.

Add one line at the end:


Above is the continuation context for the ESS Enterprise Portal project. We are at Step 6 (C5 close / next C-step). Steps 1–6 are complete (9ea1011 + e619380 + acb8c66 + 8799993 + 1de5029 + fefaf03 + 4786115 + 7acdf24 + 0f97555 + 756311f + 25d5a7c). Please confirm the next C-line (C5 continuation or C6), then proceed with sub-step 6.1 only — the first diagnostic. One sub-step at a time, wait for my confirmation before moving on.

END OF CONTINUATION6.md
