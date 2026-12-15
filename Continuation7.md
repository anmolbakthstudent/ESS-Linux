Continuation7.md
markdown
# Continuation7.md — Resume at C6.6 (Audit Wiring)

Purpose: Paste this entire message as the first message in a new chat to resume
exactly where this session ended. Steps 1–6 (C1–C5) and C6.1–C6.5 are complete
and committed. Do not redo any of them.

## Project identity (locked)

| Field | Value |
|---|---|
| Project | ESS Enterprise Portal — "Employee Self-Service, Simplified" |
| Codename | ess |
| Author / sole developer | Azeem Ahmed |
| License | Proprietary — (c) 2026 Azeem Ahmed |
| Repo (local) | /home/itsupport/projects/ess |
| Repo (remote) | NOT YET CONNECTED (private GitHub ess-portal — later C step) |
| Branch | main |
| Version target | v0.1.0 (Phase 1 complete) |
| Spec | v3.0 FINAL — Steps 1–8 FROZEN - 32-step build plan |

## Environment (confirmed working)

| Item | Value |
|---|---|
| OS | Linux Mint (Ubuntu 22.04-based) |
| User | itsupport (UID 1000, in docker group) |
| Project root | /home/itsupport/projects/ess |
| Docker / Compose | 29.9.2 / v5.6.1 |
| Python (host) | 3.12.3 |
| Git | 2.43.0, branch main |
| Stack | Django 5.1.4 - DRF 3.15.2 - PostgreSQL 16 (Docker) - Bootstrap 5 + HTMX + Alpine.js - nginx 1.27 - gunicorn 23 |

## Commit history (21 commits — do NOT redo)

text
de23fd7 c6-login-lockout: 3-attempt lockout with 15-min window
a3550ae c6-session-lifecycle: login signals, timeout middleware, concurrent limit
77b0c17 c6-auth-flow: login/logout views, urls, template, nav
bfde4fe c6-auth-package: core/auth subpackage marker
5234a62 c6-auth-settings: auth/session constants
a5ea051 c5-license-permanent-pair: LicensePermanentPair model + admin + migration 0012
7db72c2 c5-license-burn-list: LicenseBurnList model + admin + migration 0011
2eae575 c5-license: License model + admin + migration 0010
ec6a1e1 c5-audit-log: AuditLog model + admin + migration 0009
79c4a38 c5-user-session: UserSession model + admin + migration 0008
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
HEAD = de23fd7. Working tree clean.

Progress so far
Step 1 — README (done)
README.md (176 lines). Identity, philosophy, Phase 1 scope, folder structure, tech stack, security/licensing, roadmap.

Step 2 — Project skeleton (done, 9ea1011)
33 dirs, 17 files, 300 insertions. .gitignore (catches .env), .env.example (FROZEN, do not edit), 11 docs/ stubs, README.md, 3 .gitkeep.

NOTE: docs/*.md are empty 3-line stubs. The frozen 32-step plan is NOT on disk — confirmed in C4, C5, C6. Ask the user for the verbatim C-line before starting any new C-step, or proceed on a justified recommendation if the user says "go with your recommendation".

NOTE: core/ contains 11 empty frozen Step-2 subpackage dirs — audit/, auth/, forms_engine/, i18n/, licensing/, module_registry/, notifications/, rbac/, sites/, theming/, workflow/. Do NOT delete. Populate by adding init.py as each is used (done for core/auth/ in C6.2).

Step 3 — C1: Docker + Django skeleton (done, e619380)
requirements.txt, Dockerfile (python:3.12-slim, non-root essuser, healthcheck /health/ 20s), docker-compose.yml (db+web+nginx all healthchecked; web healthcheck overrides Dockerfile — keep both in sync), config/nginx/ess.conf, config/init.py, config/settings/{base,dev,prod}.py, config/urls.py, config/wsgi.py, manage.py. .env (gitignored): POSTGRES_USER=ess_user, POSTGRES_DB=ess, DJANGO_SETTINGS_MODULE=config.settings.dev.

Step 4 — C2: core app + custom User (done, acb8c66)
core.User(AbstractUser) + core.Site. base.py +3: "core" in INSTALLED_APPS, AUTH_USER_MODEL = "core.User".
Site: code (unique), name, is_active, soft-delete trio, soft_delete().
User: AbstractUser + site FK (nullable), employee_code (unique nullable), soft-delete trio, soft_delete(by_user).
Migration 0001_initial. Fresh DB was required.

Step 5 — C3: RBAC + org foundation (done, 8799993)
6 models (all site-scoped, soft-delete, conditional-unique active):

Model	Key fields	Constraint
Department	site PROTECT, code, name, is_active	uniq active (site, code)
Designation	site, optional department SET_NULL, code, name, level	uniq active (site, code)
Role	code, name, description, is_system, is_active; soft_delete() refuses is_system	uniq active (site, code)
Permission	module, action, description, is_system; code property = module.action	uniq active (site, module, action)
UserRole	user CASCADE, role PROTECT, is_primary, assigned_by/at	uniq active (site, user, role)
RolePermission	role CASCADE, permission PROTECT, granted_by/at	uniq active (site, role, permission)
6 model files + core/models/init.py + core/admin.py (8 ModelAdmins, raw_id_fields on FKs, PermissionAdmin.code via @admin.display) + 0002_...py.

Step 6 — C4: base templates + layout scaffolding (done, 1de5029 + fefaf03)
templates/base.html (33 L) — Bootstrap 5 + HTMX + Alpine CDN; 6 blocks (html_lang, html_dir, title, extra_css, content, extra_js); 4 partial includes.
templates/partials/{nav,sidebar,messages,footer}.html.
static/css/ess.css + static/js/ess.js (stubs).
config/urls.py 13->20 L — render import, home() view, path("", home, name="home").
scripts/collectstatic.sh (11 L, chmod +x).

Step 6 — C5: core tables batch — 10 models (done, 10 commits)
#	Model	Migration	FK shape	Constraint/index	Commit
1	Setting	0003	Site PROTECT	uniq_setting_active_site_key on (site, key)	4786115
2	ModuleRegistry	0004	Site PROTECT	uniq_module_registry_active_site_code on (site, code)	7acdf24
3	ModuleTheme	0005	Site PROTECT, ModuleRegistry CASCADE	uniq_module_theme_active_site_module	0f97555
4	NotificationTemplate	0006	Site PROTECT	uniq_notification_template_active_site_code	756311f
5	Notification	0007	Site PROTECT, User PROTECT, Template PROTECT (nullable)	index idx_notif_recipient_read	25d5a7c
6	UserSession	0008	Site PROTECT, User CASCADE	index idx_usersession_user_active	79c4a38
7	AuditLog	0009	Site PROTECT, actor PROTECT (nullable)	indexes idx_auditlog_site_created, idx_auditlog_target	ec6a1e1
8	License	0010	Site PROTECT	uniq_license_active_site on (site) where active; index idx_license_site_state	2eae575
9	LicenseBurnList	0011	Site PROTECT, License CASCADE	uniq_license_burn_identifier on (license, type, value) where active; index idx_license_burn_license	7db72c2
10	LicensePermanentPair	0012	Site PROTECT, License CASCADE	uniq_license_perm_pair on (license) where active	a5ea051
Details:

Setting: site, key (128), value (Text), description (255), is_active; soft_delete().

ModuleRegistry: site, code (64), name (128), version (32), description (Text), is_enabled (db_index), is_core, config (JSONField); soft_delete() sets is_enabled=False.

ModuleTheme: site, module (FK CASCADE -> ModuleRegistry), name (64), primary_color/secondary_color (16), logo_path (255), extra (JSONField), is_active; soft_delete().

NotificationTemplate: site, code (64), name (128), channel (choices in_app/email/sms, default in_app, db_index), subject (255), body (Text), is_active; soft_delete().

Notification: site, recipient (FK PROTECT -> User via settings.AUTH_USER_MODEL), template (FK PROTECT nullable -> NotificationTemplate), title (255), body (Text), is_read (db_index), read_at, soft-delete trio; mark_read(), soft_delete(); Meta ordering=["-id"], composite index idx_notif_recipient_read on (recipient, is_read).

UserSession: site PROTECT, user CASCADE (to=settings.AUTH_USER_MODEL), session_key (64, unique, db_index), ip_address (GenericIPAddressField nullable), user_agent (512), login_at (default=timezone.now, db_index), last_activity_at (nullable), expires_at (db_index), logout_at (nullable), is_active (db_index), failed_attempts (PositiveSmallInteger default 0), soft-delete trio; touch(), end_session(), soft_delete(); Meta ordering=["-login_at"], index idx_usersession_user_active on (user, is_active).

AuditLog: site PROTECT, actor PROTECT nullable (to=settings.AUTH_USER_MODEL), action (choices create/update/delete/login/logout, 32, db_index), module (64, db_index), target_type (64), target_id (64), summary (255), before/after (JSONField nullable), ip_address, user_agent (512), created_at (auto_now_add, db_index), soft-delete trio; Meta ordering=["-created_at", "-id"], indexes idx_auditlog_site_created on (site, created_at), idx_auditlog_target on (target_type, target_id); no soft_delete() method (append-only); admin is read-only (has_add/change/delete_permission -> False).

License: site PROTECT, license_type (choices trial/monthly/permanent, db_index), state (choices not_activated/active/expired/locked, db_index), license_key (128, unique, db_index), signature (TextField), issued_at/activated_at/expires_at(db_index)/locked_at (nullable), locked_reason (255), max_days (PositiveInteger default 0), payload (JSONField default dict), soft-delete trio; activate(), expire(), lock(reason), soft_delete(); Meta ordering=["-issued_at", "-id"], constraints uniq_license_active_site on (site) where is_deleted=False, index idx_license_site_state on (site, state).

LicenseBurnList: license FK CASCADE, site PROTECT, identifier_type (choices phone/email, db_index), identifier_value (255), burned_at (default=timezone.now, db_index), note (255), soft-delete trio; soft_delete(); Meta ordering=["-burned_at", "-id"], constraint uniq_license_burn_identifier on (license, identifier_type, identifier_value) where is_deleted=False, index idx_license_burn_license on (license, identifier_type).

LicensePermanentPair: license FK CASCADE, site PROTECT, phone (64), email (EmailField 255), paired_at (default=timezone.now, db_index), renewed_at (nullable), renewal_count (PositiveInteger default 0), soft-delete trio; renew(), soft_delete(); Meta ordering=["-paired_at", "-id"], constraint uniq_license_perm_pair on (license) where is_deleted=False; no custom index.

Step 6 — C6: Core Engine (IN PROGRESS — C6.1 to C6.5 done, C6.6 designed)
C6.1 — auth settings constants (done, 5234a62)
config/settings/base.py +14 lines (appended at end, lines 89–104):
text
SESSION_COOKIE_AGE = 900 # 15-min idle timeout
ESS_SESSION_WARNING_SECONDS = 60 # 60 s warning modal
ESS_SESSION_MAX_CONCURRENT = 2 # max 2 concurrent sessions
ESS_LOGIN_MAX_ATTEMPTS = 3 # 3-attempt lockout
LOGIN_URL = "/login/"
LOGIN_REDIRECT_URL = "/"
LOGOUT_REDIRECT_URL = "/login/"
ESS_LOGIN_LOCKOUT_MINUTES = 15 # added in C6.5

text

**C6.2 — core/auth/ package marker (done, bfde4fe)**
`core/auth/__init__.py` (5 L, ASCII-only, docstring). Turns the empty frozen `core/auth/` dir into a real Python package.

**C6.3 — auth flow (done, 77b0c17)**

- `core/auth/views.py` (21 L): `EssLoginView(LoginView)` — template `auth/login.html`, `redirect_authenticated_user=True`; `EssLogoutView(LogoutView)` — `next_page="login"` (POST-only in Django 5).
- `core/auth/urls.py` (16 L): `app_name="auth"`, `path("login/", ..., name="login")`, `path("logout/", ..., name="logout")`.
- `templates/auth/login.html` (49 L): extends `base.html`, uses `content` block, posts to `{% url 'auth:login' %}`, CSRF token, hidden `next`, username/password fields, field + non-field error rendering.
- `config/urls.py` (22 L): `path("", include("core.auth.urls"))` mounted (after `docker compose restart web`).
- `templates/partials/nav.html` (21 L): auth-aware — if `user.is_authenticated` shows `{{ user.username }}` + Logout POST form, else Login link.

**C6.4 — session lifecycle (done, a3550ae)**

- `core/auth/signals.py` (93 L originally, 103 L after C6.5): `@receiver(user_logged_in) on_user_logged_in` — creates a `UserSession` row (skips if `user.site_id is None` with a warning), enforces `ESS_SESSION_MAX_CONCURRENT` by ending the oldest active `UserSession` row + deleting its Django `Session` row; `@receiver(user_logged_out) on_user_logged_out` — ends the matching `UserSession` (`update(is_active=False, logout_at=now)`). `_client_ip(request)` helper reads `X-Forwarded-For` else `REMOTE_ADDR`.
- `core/auth/middleware.py` (86 L): `SessionTimeoutMiddleware` — for authenticated requests: looks up `UserSession` by `session_key`; if missing (pre-C6.4 session) or user unauthenticated -> pass through; if `expires_at < now` -> `us.end_session()` + delete Django `Session` row + `logout(request)` + 302 to `/login/?next=<encoded path>`; else -> sliding window: `last_activity_at=now`, `expires_at=now+SESSION_COOKIE_AGE`, `save(update_fields=...)`. Skip prefixes: `/admin/`, `/health/`, `/static/`, `/media/`, `/login/`, `/logout/`.
- `core/apps.py`: `CoreConfig.ready()` imports `core.auth.signals` (so `@receiver` decorators connect when the app loads).
- `config/settings/base.py`: `MIDDLEWARE` now 9 entries — `core.auth.middleware.SessionTimeoutMiddleware` at index 6 (after `AuthenticationMiddleware`, before `MessageMiddleware`).

**C6.5 — 3-attempt lockout (done, de23fd7)**

- `core/models/user.py` (66 L): added `failed_login_count = PositiveSmallIntegerField(default=0)` and `locked_until = DateTimeField(null=True, blank=True)` between `employee_code` and the soft-delete block. Docstring updated to mention the two fields.
- `core/migrations/0013_user_failed_login_count_user_locked_until.py`: two `AddField` ops on `model_name='user'`, dependency on `0012_licensepermanentpair`. Applied — DB verified: `failed_login_count smallint NOT NULL`, `locked_until timestamptz NULL`, `CHECK (failed_login_count >= 0)`, existing rows got 0/NULL.
- `core/auth/forms.py` (24 L): `EssAuthenticationForm(AuthenticationForm)` — `confirm_login_allowed(self, user)` calls `super()` then raises `ValidationError("Account locked due to too many failed login attempts. Try again later.", code="locked")` when `user.locked_until and user.locked_until > timezone.now()`. Surfaces as non-field error in the login template's existing red alert.
- `core/auth/views.py` (57 L): `EssLoginView.authentication_form = EssAuthenticationForm`; `form_invalid(self, form)` — reads `username = form.data.get("username")`, looks up `User.objects.filter(username=username).first()`; **only existing users** are incremented; if not already locked (`not (user.locked_until and user.locked_until > now)`): `failed_login_count += 1`; if `>= ESS_LOGIN_MAX_ATTEMPTS`: `locked_until = now + timedelta(minutes=ESS_LOGIN_LOCKOUT_MINUTES)`; saves `update_fields=["failed_login_count", "locked_until"]`. No extension during an active lockout. Unknown usernames touch nothing.
- `core/auth/signals.py` (103 L): `on_user_logged_in` resets `failed_login_count=0` and `locked_until=None` on successful authentication (before the site check — user-level).
- `config/settings/base.py`: `ESS_LOGIN_LOCKOUT_MINUTES = 15` appended at line 104.

**C6.6 — audit wiring (DESIGNED, NOT STARTED — this is where the next session begins)**

## Current position

Steps 1–6 (C1–C5) complete. **C6.1–C6.5 complete and committed. C6.6 is designed and confirmed pending two answers — NO FILES WRITTEN YET.**

### C6.6 design (confirmed pending 2 answers)

Goal: record auth events into `AuditLog` — login success, logout, login failure (existing + unknown user), lockout trigger. No RBAC/CRUD events yet.

Recommended decisions (all "recommended" unless overridden):

1. Writer lives in `core/audit/writer.py` with a single `record(...)` function.
2. Signature: `record(action, module, site, actor=None, target_type="", target_id="", summary="", before=None, after=None, request=None)` — `ip_address`/`user_agent` extracted from `request` if given.
3. Audit auth events only in C6.6.
4. Unknown-user failed login -> `actor=None`, `target_type="user"`, `target_id=username`, `summary="login failed: unknown user"`.
5. `user.site is None` -> skip the audit row (log a warning) — same as C6.4 option (a).
6. Unknown-user failed login -> skip the audit row (no site to attribute; no "system" site exists).
7. Lockout trigger -> `action="update"` on `target_type="user"`, `target_id=str(user.pk)`, `summary="lockout triggered"`, `after={"failed_login_count": n, "locked_until": iso}` — no new `ACTION_CHOICES` entry, no migration.
8. New `core/audit/receivers.py` — `@receiver(user_logged_in)` for login success, `@receiver(user_logged_out)` for logout; wired from `core/apps.py ready()` after the auth signals import. Failed-login + lockout audit fires from `EssLoginView.form_invalid` (direct `record()` call, not a signal).

Files, in order (one sub-step each, verify-and-stop between):

| Sub-step | File | Action |
|---|---|---|
| C6.6b | `core/audit/__init__.py` | New — package marker |
| C6.6c | `core/audit/writer.py` | New — `record(...)` function |
| C6.6d | `core/audit/receivers.py` | New — login/logout receivers calling `record()` |
| C6.6e | `core/apps.py` | Edit — `ready()` imports `core.audit.receivers` |
| C6.6f | `core/auth/views.py` | Edit — `form_invalid` calls `record()` for failed login (existing + unknown) and lockout trigger |
| C6.6g | — | Restart web + E2E (login success -> 1 AuditLog row; logout -> 1 row; 2 failed logins -> 2 rows; 3rd -> failure row + lockout row; unknown-user failure -> 1 row actor=None; site-less user -> no row; cleanup) |
| C6.6h | — | Commit `c6-audit-auth: audit wiring for login/logout/failure/lockout` |

**Two open questions for the user before C6.6b:**

1. Confirm auth-events-only + lockout as `action="update"` (vs adding a `lockout` action choice + migration 0014).
2. Confirm skipping unknown-user audit rows (no site to attribute; no "system" site exists).

## Running stack state (at this session close)

| Container | Image | Status |
|---|---|---|
| ess_db | postgres:16-alpine | Up (healthy) |
| ess_web | ess-web | Up (healthy), gunicorn :8000 internal |
| ess_nginx | nginx:1.27-alpine | Up, host 0.0.0.0:8000 -> :80 |

DB migrations in volume: contenttypes, auth, admin, sessions all [X]; **core at 0001–0013 [X]**. No 0014. No real data — 4 users (`smoke`, `sess1`, `sess2`, `lock1`) all soft-deleted, 2 sites (`TEST`, `TEST2`) both soft-deleted, 4 `UserSession` rows all inactive, 2 Django `Session` rows, 0 `AuditLog` rows.

Working tree: clean. HEAD de23fd7.

Acceptance at close: check 0 - makemigrations --check --dry-run 0 - / 200 - /health/ 200 - /admin/ 302 - /login/ 200 - /static/css/ess.css 200 - /static/js/ess.js 200.

## Frozen spec — critical reference

### Data model (25 tables — spec lists 18 core + 3 forms/workflow + 7 profile = 28; the "25" figure is internally inconsistent)

Core (18) — ALL DONE in C5:
site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, license, license_burn_list, license_permanent_pair, setting, module_registry, module_theme, notification_template, notification.

Forms/workflow (3) — NOT STARTED: form_definition, workflow_definition, backup_record.

Profile (7) — NOT STARTED: employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity.

Done: 18 of 18 core tables. Remaining: 10 tables (3 forms/workflow + 7 profile).

### Seed data

Sites: HO, FAC, WH, LAB.
Roles: super_admin, admin, hod, sr_manager, manager, supervisor, employee.
Permissions: module.action (e.g. profile.view_team, admin.users.create) — implemented as Permission.code property.
Standard actions (documented, not enforced as choices): view_self, view_team, view_site, view_all, create, edit_own, edit_team, edit_all, accept, approve, reject, delete, export, import, configure.

### Security / secret routes

- Super Admin: /sys-console-x9 (no menu, no trace — only /var/log/ess-su.enc, AES-256, root SSH only).
- Init: /sys-init-x9 — creates first SU + Admin + Permanent license.
- CLI equivalent: ess_license.py.
- Licensing: Trial 7d (3 phones burned at activation) / Monthly 30d (2 emails burned) / Permanent 365d (phone+email pair, renewable with SAME pair). States: not_activated -> active -> expired -> locked (SU unlock only). Offline-first: local RSA-signed license.lic verified at startup.
- Sessions: 15-min timeout, 60 s warning modal - max 2 concurrent - 3-attempt lockout.
- Passwords: hybrid AES-256, decryptable only via SU secret URL.
- Soft delete only — no hard deletes ever.
- site_id on every business table.
- File limits: 5 MB max, PDF/JPG/PNG, max 10 docs per employee.
- Module isolation: each modules/<name>/ contains only models/, views/, templates/, theme.json, permissions.py, module_config.py, urls.py, forms_engine_hooks.py. No cross-module imports.

### Build roadmap (32 coding steps)

| Phase | Steps | Description | Status |
|---|---|---|---|
| Foundation | C1–C5 | Docker, settings, PostgreSQL, first migration, base templates | C1 done C2 done C3 done C4 done C5 done |
| Core engine | C6–C14 | Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing | IN PROGRESS (C6.1–C6.5 done; C6.6 designed) |
| Admin Portal | C15–C24 | All 22 admin screens | not started |
| Profile module | C25–C30 | All 9 profile screens | not started |
| Polish | C31–C32 | i18n pass, tests, docs, v0.1.0 tag | not started |

Current position: Steps 1–6 complete (C1–C5). **C6 Core Engine in progress — C6.1 auth settings, C6.2 auth package, C6.3 auth flow, C6.4 session lifecycle, C6.5 login lockout all committed. Next: C6.6 audit wiring (designed, 2 open questions).**

## The immediate next command (for the new chat)

The new chat should:

1. Read this file as authoritative state.
2. Confirm HEAD de23fd7, clean tree, core 0001–0013 [X] with the diagnostic block below.
3. Ask the user to answer the two C6.6 open questions (or "all recommended").
4. Then issue **C6.6b** only — `core/audit/__init__.py` (package marker, 5-line heredoc + verify block), then stop and wait.

Suggested first diagnostic (read-only, changes nothing):

bash
cd /home/itsupport/projects/ess &&
echo "=== last 6 commits ===" &&
git --no-pager log --oneline -6 &&
echo "" &&
echo "=== working tree status ===" &&
git status --short &&
echo "" &&
echo "=== core/audit/ (expect empty frozen dir) ===" &&
ls -la core/audit/ &&
echo "" &&
echo "=== core/ dirs (all 11 frozen subpackages) ===" &&
ls -d core/*/ &&
echo "" &&
echo "=== settings: MIDDLEWARE + auth constants ===" &&
sed -n '/^MIDDLEWARE = \[/,/^\]/p' config/settings/base.py &&
grep -nE 'SESSION_COOKIE_AGE|ESS_|LOGIN_URL|LOGIN_REDIRECT_URL|LOGOUT_REDIRECT_URL' config/settings/base.py &&
echo "" &&
echo "=== migrations in DB (core) ===" &&
docker compose exec -T web python manage.py showmigrations core 2>&1 &&
echo "" &&
echo "=== no-drift probe (expect: No changes detected, exit 0) ===" &&
docker compose exec -T web python manage.py makemigrations core --check --dry-run 2>&1 &&
echo "probe exit: $?" &&
echo "" &&
echo "=== AuditLog row count (expect 0) ===" &&
docker compose exec -T web python manage.py shell -c "from core.models import AuditLog, UserSession, User, Site; print('AuditLog:', AuditLog.objects.count(), '| UserSession:', UserSession.objects.count(), '| users:', User.objects.count(), '| sites:', Site.objects.count())" 2>&1 &&
echo "" &&
echo "=== stack health ===" &&
docker compose ps &&
echo "" &&
echo "=== live routes ===" &&
curl -s -o /dev/null -w "home HTTP %{http_code}\n" http://localhost:8000/ &&
curl -s -o /dev/null -w "health HTTP %{http_code}\n" http://localhost:8000/health/ &&
curl -s -o /dev/null -w "admin HTTP %{http_code}\n" http://localhost:8000/admin/ &&
curl -s -o /dev/null -w "login HTTP %{http_code}\n" http://localhost:8000/login/
Expected baseline: HEAD de23fd7 (21 commits), clean tree, core/audit/ empty, 11 frozen core subdirs, MIDDLEWARE 9 entries (SessionTimeoutMiddleware at index 6), 8 auth constants, core 0001–0013 [X], no-drift exit 0, AuditLog 0 / UserSession 4 / users 4 / sites 2, stack all healthy, routes 200/200/302/200.

Working rules (non-negotiable — user preferences)
One sub-step at a time. After each sub-step, give the verify command block and stop. Wait for confirmation before the next sub-step. No auto-advance.

Short outputs only — just the current sub-step, not the whole plan.

NO nano / NO manual edit — user preference locked in C6.5. Always use heredoc (cat > file <<'EOF') for both new files and full-file overwrites of existing files. For pure appends use cat >> file <<'EOF'. The guard for existing-file overwrites: git --no-pager diff must be additive-only; if anything else changed, revert and re-issue.

Plain ASCII only in pasted commands (no em-dash, no smart quotes). Check with LC_ALL=C grep -nP '[^\x00-\x7F]' <file> — expect exit 1.

Diagnose before retrying. On failure, inspect first; no blind retries.

No bundling of conditional branches — split into labeled sub-steps (6.1a, 6.1b, ...) and wait between.

Verify blocks must be real commands, never # comments.

makemigrations --check --dry-run exit 0 is the green light before any model commit.

Split migrate: makemigrations -> inspect file -> verify -> migrate -> verify.

Never pipe docker compose build/up through tail/head.

Docker healthcheck: check both Dockerfile HEALTHCHECK and compose healthcheck: — compose wins.

Verify live behaviour with curl, not just manage.py check, when a running process must pick up a change (gunicorn does NOT hot-reload URLconf/settings/ready() — docker compose restart web + health poll).

Keep echo exit: outside heredocs.

Use ; between independent greps in verify blocks — grep -c returning 0 exits 1 and breaks && chains.

Use git --no-pager diff in command blocks — git diff opens a pager and blocks at (END).

Use set +H at top of any block with ! in passwords; single-quote password args in curl -d.

Short summary + full summary on step completion.

Lessons carried forward (all steps)
Step 2 skeleton dirs are namespace packages — startapp refuses; populate by hand (add __init__.py), do not delete frozen artifacts.

Any AUTH_USER_MODEL change -> immediately makemigrations, or every migrate fails.

Full-file heredoc can silently truncate settings/existing files — verify with git --no-pager diff (additive-only guard).

Container-generated files can be root-owned — chown before git add (migrations) and before collectstatic.

Compose crash-loop + health poll: app recovers on restart once migrations exist.

.env.example is FROZEN — do not edit.

Site/User have no created_at/updated_at — probe _meta.get_fields() before admin list_display/list_filter/raw_id_fields. User has date_joined.

/app is a bind mount — a failed import after editing usually means "edit didn't save" first.

Model property (Permission.code) cannot go in list_display directly — use @admin.display.

Conditional-unique pattern: UniqueConstraint(fields=[...], condition=Q(is_deleted=False), name="uniq_..._active") on every soft-deletable business table with a natural key.

Index/constraint names <= 30 chars — Django E034 rejects longer (PostgreSQL identifier limit). Check before makemigrations.

Admin import blocks: trailing comma matters — missing comma produces SyntaxError at the next line.

AUTH_USER_MODEL in migrations: to=settings.AUTH_USER_MODEL is correct, not a bug.

Parent-before-child migration ordering (ModuleRegistry -> ModuleTheme, License -> LicenseBurnList/LicensePermanentPair).

\d in psql is the fastest way to confirm index names, FK targets, nullability, jsonb/timestamp types — use in every migrate verify block.

Partial-unique constraints appear in pg_indexes / \d, NOT in pg_constraint contype='u'.

FK conname truncation at 63 chars is a PostgreSQL display artifact, not a defect.

Django default= fields have no DB-level column_default on PostgreSQL after AddField — existing rows get the value via the migration, new rows via ORM.

__all__ missing trailing comma -> implicit string concatenation, AST count wrong. Always end entries with a comma; check with a concatenated: none AST probe.

grep -c returning 0 exits 1 -> use ; between independent greps in && chains.

git diff opens a pager -> use git --no-pager diff.

Bash history expansion (!) mangles double-quoted passwords -> set +H + single-quote password args.

Gunicorn does not hot-reload URLconf/settings/ready() -> docker compose restart web + health poll before live E2E.

C6 E2E proofs already done (do not re-run)
C6.3h: login/logout flow, bad creds 200+error, good creds 302->/ , authenticated nav shows username+Logout, soft-deleted user blocked.

C6.4f-retry: login 1/2/3 -> 302, UserSession 1/2/3 rows, active count capped at 2 (oldest ended), timeout simulation -> 302 to /login/?next=/, session row deleted, cleanup soft-deleted sess2+TEST2.

C6.5h: wrong x3 -> count 1/2/3, locked_until set at attempt 3, correct pw during lockout -> 200 "Account locked" (not 302) counter stays 3, simulate expiry -> correct pw 302->/ counter reset 0/NULL, lock1 soft-deleted.

C6 remaining (after C6.6)
C6.7+ still to be scoped from the frozen plan (not on disk — ask the user for the verbatim C-line or use "go with your recommendation"):

module registry runtime (enable/disable gating using ModuleRegistry)

theming runtime (ModuleTheme -> CSS vars)

form builder (forms_engine/)

workflow (workflow/)

licensing engine (licensing/ — RSA-signed license.lic, states, burn lists, permanent pair)

RBAC enforcement (rbac/ — middleware/decorators using the 6 RBAC models)

notifications runtime (notifications/)

i18n (i18n/)

sites runtime (sites/)

Then C15–C24 Admin Portal (22 screens), C25–C30 Profile (9 screens), C31–C32 polish + v0.1.0.

END OF CONTINUATION7.md

text

**Key changes from Continuation6 to Continuation7:**
- HEAD moved from `25d5a7c` (11 commits) to `de23fd7` (21 commits)
- C5 completed — all 10 core tables done, 18/18 core data layer complete
- C6.1–C6.5 complete (5 commits): auth settings, package, flow, session lifecycle, lockout
- C6.6 audit wiring designed, 2 open questions
- **New working rule:** NO nano / NO manual edit — heredoc only (user preference locked in C6.5)
- **New lessons:** em-dash ASCII check, `__all__` comma, `grep -c` + `;`, `git --no-pager`, `!` history expansion (`set +H` + single-quote passwords), Django `column_default` behavior, partial-unique in `pg_indexes`, full-file heredoc additive-only diff guard
- DB state recorded: 4 soft-deleted users, 2 soft-deleted sites, 4 inactive UserSessions, 0 AuditLog rows
- C6 E2E proofs recorded so they are not re-run

**Save this as `Continuation7.md` in the ESS-Linux GitHub repo (same place as Continuation6.md).** Open a new chat, paste this entire message, add one line at the end:

> Above is the continuation context for the ESS Enterprise Portal project. We are at C6.6 (audit wiring) — C6.1–C6.5 complete, HEAD de23fd7, clean tree. Please confirm the baseline with the first diagnostic, then ask me the two C6.6 open questions (auth-events-only + lockout-as-update; skip unknown-user audit) and issue C6.6b only. One sub-step at a time, wait for my confirmation before moving on. NO nano — heredoc only.
