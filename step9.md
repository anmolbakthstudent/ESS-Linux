ESS Enterprise Portal — Summary Handout (as of C6.14e)
Project identity
Field	Value
Project	ESS Enterprise Portal — "Employee Self-Service, Simplified"
Codename	ess
Author / sole developer	Azeem Ahmed
License	Proprietary — (c) 2026 Azeem Ahmed
Repo (local)	/home/itsupport/projects/ess
Branch	main
HEAD	95c4cfe c6-i18n-runtime (working tree has uncommitted C6.14 model+migration changes)
Version target	v0.1.0 (Phase 1 complete)
Spec	v3.0 FINAL — Steps 1–8 FROZEN (32-step plan, not on disk)
Environment
Item	Value
OS	Linux Mint (Ubuntu 22.04-based)
User	itsupport (UID 1000, in docker group)
Project root	/home/itsupport/projects/ess
Docker / Compose	29.9.2 / v5.6.1
Python (host)	3.12.3
Git	2.43.0, branch main
Stack	Django 5.1.4 · DRF 3.15.2 · PostgreSQL 16 (Docker) · Bootstrap 5 + HTMX + Alpine.js · nginx 1.27 · gunicorn 23
Containers	ess_db (healthy), ess_web (healthy, gunicorn :8000), ess_nginx (host 0.0.0.0:8000 → :80)
Migrations applied	contenttypes, auth, admin, sessions all [X]; core 0001–0014 all [X]
Live routes	/ 200, /health/ 200, /admin/ 302, /login/ 200, /static/css/ess.css 200, /static/js/ess.js 200
Commit history (current, 30 commits)
text
95c4cfe c6-i18n-runtime: per-user language preference + locale-switch view
8d2eaa2 c6-sites-runtime: request.site resolution middleware
d1d0387 c6-notifications-runtime: in-app notification delivery and read state
27f7cca c6-licensing-engine: license state machine, burn list, permanent pair helpers
9b6c0a1 c6-theming-runtime: ModuleTheme resolution + CSS vars injection
55a54b1 c6-module-registry-runtime: module enable/disable gating
9a318d3 c6-rbac-enforcement: RBAC permission checks, decorator, middleware
6386173 c6-audit-auth: audit wiring for login/logout/failure/lockout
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
What has been built — Phase 1 / C1–C5 (complete)
C1 — Docker + Django skeleton (e619380): requirements.txt, Dockerfile (python:3.12-slim, non-root essuser, healthcheck /health/ 20s), docker-compose.yml (db+web+nginx, all healthchecked; web healthcheck overrides Dockerfile), config/nginx/ess.conf, config/settings/{base,dev,prod}.py, config/urls.py, config/wsgi.py, manage.py. .env gitignored.

C2 — core app + custom User (acb8c66): core.User(AbstractUser) + core.Site. AUTH_USER_MODEL = "core.User". Site: code (unique), name, is_active, soft-delete trio, soft_delete(). User: AbstractUser + site FK (nullable), employee_code (unique nullable), soft-delete trio, soft_delete(by_user). Migration 0001.

C3 — RBAC + org foundation (8799993): 6 models, all site-scoped, soft-delete, conditional-unique active:

Department (site, code, name, is_active; uniq active (site, code))

Designation (site, optional department SET_NULL, code, name, level; uniq active (site, code))

Role (code, name, description, is_system, is_active; soft_delete() refuses is_system; uniq active (site, code))

Permission (module, action, description, is_system; code property = module.action; uniq active (site, module, action))

UserRole (user CASCADE, role PROTECT, is_primary, assigned_by/at; uniq active (site, user, role))

RolePermission (role CASCADE, permission PROTECT, granted_by/at; uniq active (site, role, permission))
Plus core/admin.py (8 ModelAdmins, raw_id_fields on FKs, PermissionAdmin.code via @admin.display), migration 0002.

C4 — base templates + layout scaffolding (1de5029 + fefaf03): templates/base.html (Bootstrap 5 + HTMX + Alpine CDN; 6 blocks: html_lang, html_dir, title, extra_css, content, extra_js; 4 partial includes), templates/partials/{nav,sidebar,messages,footer}.html, static/css/ess.css + static/js/ess.js stubs, config/urls.py home() route, scripts/collectstatic.sh.

C5 — core tables batch — 10 models, 10 commits, migrations 0003–0012:

#	Model	Migration	FK shape	Constraint / index
1	Setting	0003	Site PROTECT	uniq_setting_active_site_key on (site, key)
2	ModuleRegistry	0004	Site PROTECT	uniq_module_registry_active_site_code on (site, code)
3	ModuleTheme	0005	Site PROTECT, ModuleRegistry CASCADE	uniq_module_theme_active_site_module
4	NotificationTemplate	0006	Site PROTECT	uniq_notification_template_active_site_code
5	Notification	0007	Site PROTECT, User PROTECT, Template PROTECT (nullable)	index idx_notif_recipient_read
6	UserSession	0008	Site PROTECT, User CASCADE	index idx_usersession_user_active
7	AuditLog	0009	Site PROTECT, actor PROTECT (nullable)	indexes idx_auditlog_site_created, idx_auditlog_target; read-only admin; append-only (no soft_delete())
8	License	0010	Site PROTECT	uniq_license_active_site on (site) where active; index idx_license_site_state
9	LicenseBurnList	0011	Site PROTECT, License CASCADE	uniq_license_burn_identifier on (license, type, value) where active; index idx_license_burn_license
10	LicensePermanentPair	0012	Site PROTECT, License CASCADE	uniq_license_perm_pair on (license) where active
What has been built — C6 Core Engine (in progress)
C6.1 — auth settings constants (5234a62): 8 constants in config/settings/base.py — SESSION_COOKIE_AGE=900, ESS_SESSION_WARNING_SECONDS=60, ESS_SESSION_MAX_CONCURRENT=2, ESS_LOGIN_MAX_ATTEMPTS=3, LOGIN_URL="/login/", LOGIN_REDIRECT_URL="/", LOGOUT_REDIRECT_URL="/login/", ESS_LOGIN_LOCKOUT_MINUTES=15.

C6.2 — core/auth package marker (bfde4fe).

C6.3 — auth flow (77b0c17): EssLoginView(LoginView) + EssLogoutView(LogoutView) (next_page="auth:login"), core/auth/urls.py (app_name="auth"), templates/auth/login.html, config/urls.py mount, auth-aware templates/partials/nav.html.

C6.4 — session lifecycle (a3550ae): core/auth/signals.py — on_user_logged_in creates UserSession (skips if user.site_id is None), enforces ESS_SESSION_MAX_CONCURRENT by ending oldest active session + deleting its Django Session row; on_user_logged_out ends the matching UserSession. core/auth/middleware.py — SessionTimeoutMiddleware: for authenticated requests, looks up UserSession by session_key; expired → end_session + delete Django Session + logout + 302 to /login/?next=<encoded path>; else sliding window (last_activity_at, expires_at). Skip prefixes: /admin/, /health/, /static/, /media/, /login/, /logout/. core/apps.py ready() imports signals. MIDDLEWARE 8 → 9 entries (SessionTimeoutMiddleware at index 6).

C6.5 — 3-attempt lockout (de23fd7): User model gained failed_login_count + locked_until (migration 0013). core/auth/forms.py — EssAuthenticationForm.confirm_login_allowed() raises ValidationError code="locked" when locked_until > now. EssLoginView.form_invalid(): increments existing-user counter; at ESS_LOGIN_MAX_ATTEMPTS sets locked_until = now + ESS_LOGIN_LOCKOUT_MINUTES; does not extend an active lockout; unknown usernames touch nothing. on_user_logged_in resets failed_login_count=0 + locked_until=None.

C6.6 — audit wiring (6386173):

core/audit/__init__.py, core/audit/writer.py (record(action, module, site, actor=None, target_type="", target_id="", summary="", before=None, after=None, request=None) — skips site=None with warning; _client_ip prefers X-Forwarded-For; _user_agent truncated 512)

core/audit/receivers.py — on_audit_login (action="login", summary="login success"), on_audit_logout (action="logout"), both skip user.site_id None

core/apps.py ready() imports core.audit.receivers

core/auth/views.py form_invalid() audits failed login for existing users with a site (action="login", summary="login failed") + lockout trigger (action="update", summary="lockout triggered", after={failed_login_count, locked_until ISO}); also fixed EssLogoutView.next_page "login" → "auth:login" (pre-existing C6.3 NoReverseMatch exposed by the audit E2E)

Decisions honored: auth-events-only; lockout = action="update" on User row (no new choice, no migration); unknown-user failed logins skipped; site-less users skipped. No migration 0014 at this step.

C6.7 — RBAC enforcement (9a318d3):

core/rbac/__init__.py

core/rbac/permissions.py — get_user_permissions(user, site) + has_perm(user, site, module, action) + has_module_perm alias; resolution path UserRole → Role → RolePermission → Permission; honors is_deleted/is_active on all hops; superuser bypass; anonymous/site=None denied

core/rbac/decorators.py — @require_perm("module.action"): 403 for authenticated users lacking the perm, redirect to LOGIN_URL for anonymous, raises ValueError on malformed code

core/rbac/middleware.py — RbacPermissionCacheMiddleware attaches request.rbac_perm_cache = {}

config/settings/base.py — MIDDLEWARE 9 → 10 entries (RbacPermissionCacheMiddleware at index 7)

No migration.

C6.8 — module registry runtime (55a54b1):

core/module_registry/__init__.py

core/module_registry/registry.py — is_module_enabled(site, code) (core modules always enabled; missing/soft-deleted = disabled), get_enabled_modules(site) (Q(is_enabled=True) | Q(is_core=True)) — the core-module inclusion was caught by E2E and patched

core/module_registry/decorators.py — @require_module("code"): 404 when module missing/disabled for the user's site, redirect to LOGIN_URL for anonymous

No migration.

C6.9 — theming runtime (9b6c0a1):

core/theming/__init__.py

core/theming/theme.py — get_theme_for_site(site, module_code=None) → dict (primary_color, secondary_color, logo_path, name); resolution: module-scoped → site fallback (first by id) → DEFAULT_THEME (#0d6efd/#6c757d); inactive/soft-deleted rows ignored

core/theming/context_processors.py — ess_theme(request) injects theme + theme_css (:root { --ess-primary: ...; --ess-secondary: ...; })

config/settings/base.py — TEMPLATES context_processors 5 → 6 (ess_theme after i18n), additive +1 -0

templates/base.html — <style>{{ theme_css }}</style> in <head> after ess.css, additive +1 -0 (first overwrite dropped the trailing blank line → reverted and re-issued)

No migration.

C6.10 — licensing engine (27f7cca):

core/licensing/__init__.py

core/licensing/engine.py — 9 helpers:

get_active_license(site) / is_license_valid(site, now=None) (active + unexpired + unlocked)

burn_identifier() (idempotent) / seed_burn_list()

record_permanent_pair() (idempotent) / renew_permanent_pair() (delegates to model renew())

activate_license() / expire_license() / lock_license(reason) (delegate to model activate/expire/lock)

No migration. E2E hit IntegrityError: uniq_license_active_site — test-script ordering bug (created lic2 before soft-deleting lic), cleaned up, re-ran correctly. Lesson: partial-unique constraint means soft-delete the old license before creating a new one for the same site.

C6.11 — notifications runtime (d1d0387):

core/notifications/__init__.py

core/notifications/service.py — render_template(site, code, context=None) (active non-deleted template, str.format_map with graceful fallback, (None, None) when missing), notify(site, recipient, title, body, template=None), mark_read(notification) (idempotent, delegates to model), unread_count(user, site) / get_unread(user, site) (exclude soft-deleted)

No migration.

C6.12 — sites runtime (8d2eaa2):

core/sites/__init__.py

core/sites/middleware.py — SiteResolutionMiddleware sets request.site; resolution order: session site_code → X-Ess-Site header → authenticated user's site → None; only active, non-deleted sites resolve

config/settings/base.py — MIDDLEWARE 10 → 11 entries (SiteResolutionMiddleware at index 6, after AuthenticationMiddleware, before SessionTimeoutMiddleware), additive +1 -0

Closes the request.site gap the RBAC/module_registry/theming helpers probe via getattr(request, "site", None)

No migration.

C6.13 — i18n runtime (95c4cfe):

core/i18n/__init__.py

core/i18n/locale.py — get_user_language(user, site) / set_user_language(user, site, lang) over Setting (key user.<pk>.language), available_languages() from settings.LANGUAGES (en/ur), invalid codes rejected with ValueError

core/i18n/views.py — set_language_view (POST-only, CSRF-protected): validates, translation.activate(lang), persists per-user when authenticated + site, redirects back

core/i18n/urls.py — app_name = "i18n", set-language/

config/urls.py — mounted /i18n/ include, additive +1 -0

No migration. Live HTTP E2E: bad-lang 400, good ur 302, good en 302, GET 405. First POST attempt 403 (missing CSRF token — test harness issue, not code).

C6.14 — FormDefinition model + engine skeleton (IN PROGRESS — mid-step)
Done so far (uncommitted):

core/models/form_definition.py — new model FormDefinition (site PROTECT related_name="form_definitions", code 64, name 128, description Text, schema JSONField default dict, version PositiveInteger default 1, is_active db_index, soft-delete trio; soft_delete() sets is_deleted/deleted_at/is_active=False; Meta ordering ["site_id","code"], constraint uniq_formdef_active_site_code on (site, code) where is_deleted=False; __str__ = f"{site_id}:{code}:v{version}")

core/models/__init__.py — exported FormDefinition (import + __all__ entry, diff +2 -0)

core/migrations/0014_formdefinition.py — generated + inspected + applied (0014_formdefinition [X]); single CreateModel, dependency on 0013, conditional unique constraint present as partial index uniq_formdef_active_site_code; no-drift exit 0

NOT done yet (remaining sub-steps):

C6.14f — register FormDefinition in core/admin.py (ModelAdmin with raw_id_fields on site, list_display, list_filter, search_fields)

C6.14g — E2E: create/soft-delete/soft-deleted-code-reuse (partial-unique), version, schema JSON round-trip; cleanup

C6.14h — baseline assert + commit c6-form-definition (would be commit #31)

Working tree right now (uncommitted): ?? core/models/form_definition.py, M core/models/__init__.py, ?? core/migrations/0014_formdefinition.py. HEAD is still 95c4cfe.

Current DB state (after C6.14e)
AuditLog: 0 · UserSession: 4

Sites: 15 total, 0 active (TEST, TEST2, AUDT, RBACT, RBACT2, MODT, MODT2, THEMT, LICT, NOTT, SITEA, SITEB, SITEOFF, SITEDEL, I18NT — all soft-deleted)

Users: 11 total, 0 active (smoke, sess1, sess2, lock1, aud1, rbac1, mod1, not1, site1, i18n1, i18n2 — all soft-deleted)

Licenses / burns / pairs / notifications / templates / settings / module registry / module themes: all 0

New table core_formdefinition — 0 rows, 10 columns, partial-unique index, FK to core_site, version >= 0 check

What remains (roadmap)
Phase	Steps	Status
Foundation	C1–C5	done
Core engine	C6–C14	in progress — C6.1–C6.13 done; C6.14 mid-step (model+migration done, admin/E2E/commit pending); C6.15+ not yet scoped (frozen plan not on disk)
Admin Portal	C15–C24	not started — 22 admin screens
Profile module	C25–C30	not started — 9 profile screens
Polish	C31–C32	not started — i18n pass, tests, docs, v0.1.0 tag
Remaining data tables (per Continuation7.md): forms/workflow (3) — form_definition (just created), workflow_definition, backup_record; profile (7) — employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity. Of 28 spec tables: 19 done (form_definition now added), 9 remaining.

Remaining C6 areas (not yet scoped, frozen plan absent): workflow runtime (workflow/), form-builder engine (forms_engine/ — schema validation, render), plus the workflow_definition/backup_record models.

Immediate next steps:

C6.14f — core/admin.py add FormDefinitionAdmin (inspect core/admin.py first for the exact ModelAdmin pattern, then full-file heredoc edit, additive-only diff guard)

C6.14g — FormDefinition E2E (create, soft-delete, reuse soft-deleted code, version, schema JSON; cleanup)

C6.14h — baseline assert + commit c6-form-definition

Then scope C6.15 (recommendation: workflow_definition model + workflow engine skeleton, or backup_record model — whichever the user prefers; the frozen C-line would settle it)

Working rules (non-negotiable)
One sub-step at a time. After each sub-step, give the verify command block and stop. Wait for confirmation. No auto-advance.

Short outputs only — just the current sub-step, not the whole plan.

NO nano / NO manual edit. Always heredoc (cat > file <<'EOF') for new files AND full-file overwrites; cat >> file <<'EOF' for pure appends. Guard: git --no-pager diff must be additive-only; if anything else changed, revert and re-issue.

Plain ASCII only in pasted commands. Check: LC_ALL=C grep -nP '[^\x00-\x7F]' <file> — expect exit 1.

Diagnose before retrying. Inspect first. No blind retries.

No bundling of conditional branches — split into labeled sub-steps (6.6a, 6.6b, ...) and wait between.

Verify blocks must be real commands, never # comments.

makemigrations --check --dry-run exit 0 is the green light before any model commit.

Split migrate: makemigrations → inspect file → verify → migrate → verify.

Never pipe docker compose build/up through tail/head.

Docker healthcheck: check both Dockerfile HEALTHCHECK and compose healthcheck: — compose wins.

Verify live behaviour with curl, not just manage.py check, when a running process must pick up a change. Gunicorn does NOT hot-reload URLconf/settings/ready()/compiled templates — docker compose restart web + health poll first.

Keep echo exit: outside heredocs.

Use ; between independent greps — grep -c returning 0 exits 1 and breaks && chains.

Use git --no-pager diff — git diff opens a pager and blocks at (END).

Use set +H at the top of any block containing ! in passwords; single-quote password args in curl -d.

Short summary + full summary on step completion.

Lessons carried forward
Step 2 skeleton dirs are namespace packages — populate by hand (add __init__.py), do not delete frozen artifacts.

Any AUTH_USER_MODEL change → immediately makemigrations, or every migrate fails.

Full-file heredoc can silently truncate files (trailing blank line) — verify with git --no-pager diff (additive-only guard); re-issue if a removal sneaks in.

Container-generated files can be root-owned — chown before git add (migrations) and before collectstatic.

.env.example is FROZEN — do not edit.

Site/User have no created_at/updated_at — probe _meta.get_fields() before admin list_display/list_filter/raw_id_fields.

/app is a bind mount — a failed import after editing usually means "edit didn't save" first; and template/settings/URLconf changes need a web restart once gunicorn has compiled/loaded them.

Model property (Permission.code) cannot go in list_display directly — use @admin.display.

Conditional-unique pattern: UniqueConstraint(fields=[...], condition=Q(is_deleted=False), name="uniq_..._active") on every soft-deletable business table with a natural key.

Index/constraint names ≤ 30 chars — Django E034 rejects longer (PostgreSQL identifier limit). Check before makemigrations.

Admin import blocks: trailing comma matters — missing comma → SyntaxError at the next line.

AUTH_USER_MODEL in migrations: to=settings.AUTH_USER_MODEL is correct.

Parent-before-child migration ordering (ModuleRegistry → ModuleTheme, License → LicenseBurnList/LicensePermanentPair).

\d in psql is the fastest way to confirm index names, FK targets, nullability, jsonb/timestamp types.

Partial-unique constraints appear in pg_indexes / \d, NOT in pg_constraint contype='u' — expected, not a defect.

Django default= fields have no DB-level column_default on PostgreSQL after AddField.

all missing trailing comma → implicit string concatenation; always end __all__ entries with a comma.

grep -c returning 0 exits 1 → use ; between independent greps in && chains.

git diff opens a pager → use git --no-pager diff.

Bash history expansion (!) mangles double-quoted passwords → set +H + single-quoted password args.

Gunicorn does not hot-reload URLconf/settings/ready()/compiled templates → docker compose restart web + health poll before live E2E.

CSRF-protected POST endpoints need a cookie jar + csrfmiddlewaretoken + Referer in curl tests (403 ≠ code bug; 403 = missing token).

Partial-unique uniq_license_active_site means soft-delete the old License before creating a new one for the same site.

C6 E2E proofs already done (do not re-run)
C6.3h: login/logout flow, bad creds 200+error, good creds 302→/, authenticated nav shows username+Logout, soft-deleted user blocked.

C6.4f-retry: login 1/2/3 → 302, UserSession 1/2/3 rows, active count capped at 2 (oldest ended), timeout simulation → 302 to /login/?next=/, session row deleted, cleanup soft-deleted sess2+TEST2.

C6.5h: wrong ×3 → count 1/2/3, locked_until set at attempt 3, correct pw during lockout → 200 "Account locked" (not 302) counter stays 3, simulate expiry → correct pw 302→/ counter reset 0/NULL, lock1 soft-deleted.

C6.6 E2E: unknown-user → 0 rows; 2 fails → 2 rows; 3rd fail → +2 (fail + lockout); login success → 1 row; logout → 1 row (302 after auth:login fix); cleanup hard-deleted test audit rows, soft-deleted aud1/AUDT.

C6.7 E2E: positive grant, wrong-action deny, superuser bypass, anonymous deny, deactivated-permission deny, soft-deleted-role deny, wrong-site deny; test chain hard-deleted.

C6.8 E2E: enabled True, disabled False, core True, soft-deleted False, missing False, None-site False, get_enabled_modules returns ['mod_core','mod_on'] count 2, @require_module pass/404/302; cleanup.

C6.9 E2E: module-scoped / site-fallback / unknown-module / inactive-theme / defaults all pass; live /login/ renders <style>:root { --ess-primary: #0d6efd; --ess-secondary: #6c757d; }</style> after web restart.

C6.10 E2E: lookup → validity False→True→False→False → state not_activated→active→expired→locked with reason → burn list 3 + idempotent → permanent pair created + idempotent + renewal_count 0→1 + renewed_at set → cleanup.

C6.11 E2E: template render with/without context, missing/inactive/soft-deleted template → (None, None), notify with/without template FK, unread counts 2→1→0, mark_read sets is_read+read_at, idempotent, soft-deleted notifications excluded; cleanup.

C6.12 E2E: session wins, header wins over user site, user-site fallback, anon → None, inactive/deleted/invalid session codes fall back correctly; cleanup.

C6.13 E2E: in-process defaults/set/round-trip/isolation/invalid-rejected; live HTTP bad-lang 400, good ur 302, good en 302, GET 405; cleanup.

