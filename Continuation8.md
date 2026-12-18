Continuation8.md — Resume at C6.14f (FormDefinition admin)
Paste this entire message as the first message in a new chat to resume exactly where this session ended.

Project identity (locked)
Field	Value
Project	ESS Enterprise Portal — "Employee Self-Service, Simplified"
Codename	ess
Author / sole developer	Azeem Ahmed
License	Proprietary — (c) 2026 Azeem Ahmed
Repo (local)	/home/itsupport/projects/ess
Repo (remote)	NOT YET CONNECTED (private GitHub ess-portal — later C step)
Branch	main
Version target	v0.1.0 (Phase 1 complete)
Spec	v3.0 FINAL — Steps 1–8 FROZEN - 32-step build plan (not on disk)
Environment (confirmed working)
Item	Value
OS	Linux Mint (Ubuntu 22.04-based)
User	itsupport (UID 1000, in docker group)
Project root	/home/itsupport/projects/ess
Docker / Compose	29.9.2 / v5.6.1
Python (host)	3.12.3
Git	2.43.0, branch main
Stack	Django 5.1.4 - DRF 3.15.2 - PostgreSQL 16 (Docker) - Bootstrap 5 + HTMX + Alpine.js - nginx 1.27 - gunicorn 23
Commit history (30 commits — do NOT redo)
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
HEAD = 95c4cfe (30 commits). Working tree is NOT clean — C6.14 is mid-step:

?? core/models/form_definition.py (new)

M core/models/__init__.py (FormDefinition exported, +2 -0)

?? core/migrations/0014_formdefinition.py (new, already applied to DB)

Migrations 0001–0014 all applied. core_formdefinition table exists with 0 rows. makemigrations --check --dry-run exit 0.

Progress so far
Step 1 — README (done). Step 2 — Project skeleton (done, 9ea1011; docs/*.md are empty 3-line stubs; frozen 32-step plan NOT on disk — ask user for verbatim C-line or "go with your recommendation"). C1–C5 complete (Docker skeleton, User+Site, RBAC+org 6 models, base templates, 10 C5 tables migrations 0003–0012).

C6 Core Engine — C6.1 through C6.13 complete and committed:

Step	Commit	What landed
C6.1	5234a62	8 auth/session constants in settings (SESSION_COOKIE_AGE=900, ESS_SESSION_WARNING_SECONDS=60, ESS_SESSION_MAX_CONCURRENT=2, ESS_LOGIN_MAX_ATTEMPTS=3, LOGIN_URL, LOGIN_REDIRECT_URL, LOGOUT_REDIRECT_URL, ESS_LOGIN_LOCKOUT_MINUTES=15)
C6.2	bfde4fe	core/auth/init.py package marker
C6.3	77b0c17	EssLoginView/EssLogoutView, core/auth/urls.py (app_name="auth"), templates/auth/login.html, config/urls.py mount, auth-aware nav.html
C6.4	a3550ae	core/auth/signals.py (login creates UserSession, concurrent limit 2 ends oldest + deletes Django Session; logout ends session), core/auth/middleware.py SessionTimeoutMiddleware (sliding window, 302 /login/?next=), apps.py ready() imports signals, MIDDLEWARE 9 entries
C6.5	de23fd7	User.failed_login_count + locked_until (migration 0013), core/auth/forms.py EssAuthenticationForm (locked ValidationError), EssLoginView.form_invalid increments/locks, on_user_logged_in resets
C6.6	6386173	core/audit/{init,writer,receivers}.py; record() skips site=None; login/logout receivers; form_invalid audits failed login + lockout (action="update", after={failed_login_count, locked_until}); unknown-user skipped; also fixed EssLogoutView.next_page "login"→"auth:login"
C6.7	9a318d3	core/rbac/{init,permissions,decorators,middleware}.py; get_user_permissions + has_perm (is_deleted/is_active honored, superuser bypass, anon denied); @require_perm; RbacPermissionCacheMiddleware; MIDDLEWARE 10 entries
C6.8	55a54b1	core/module_registry/{init,registry,decorators}.py; is_module_enabled (core always enabled), get_enabled_modules (Q(is_enabled=True)|Q(is_core=True)); @require_module → 404
C6.9	9b6c0a1	core/theming/{init,theme,context_processors}.py; get_theme_for_site (module→site→DEFAULT_THEME); ess_theme injects theme + theme_css; TEMPLATES context_processors 6 entries; templates/base.html <style>{{ theme_css }}</style>
C6.10	27f7cca	core/licensing/{init,engine}.py; get_active_license, is_license_valid, burn_identifier, seed_burn_list, record_permanent_pair, renew_permanent_pair, activate_license, expire_license, lock_license
C6.11	d1d0387	core/notifications/{init,service}.py; render_template, notify, mark_read, unread_count, get_unread
C6.12	8d2eaa2	core/sites/{init,middleware}.py; SiteResolutionMiddleware sets request.site (session site_code → X-Ess-Site header → user.site → None); MIDDLEWARE 11 entries (index 6 after AuthenticationMiddleware)
C6.13	95c4cfe	core/i18n/{init,locale,views,urls}.py; get/set_user_language over Setting key user.<pk>.language; set_language_view POST-only CSRF-protected; /i18n/ mounted in config/urls.py
C6.14 — FormDefinition model (IN PROGRESS — mid-step, uncommitted)
Done (uncommitted):

core/models/form_definition.py — FormDefinition model: site FK PROTECT related_name="form_definitions", code CharField(64), name CharField(128), description TextField, schema JSONField(default=dict), version PositiveIntegerField(default=1), is_active db_index, soft-delete trio (is_deleted, deleted_at); soft_delete() sets is_deleted/deleted_at/is_active=False; Meta ordering ["site_id", "code"], constraint uniq_formdef_active_site_code on (site, code) condition Q(is_deleted=False); __str__ = f"{self.site_id}:{self.code}:v{self.version}"

core/models/__init__.py — FormDefinition exported (import line 19 + __all__ entry line 40), diff +2 -0

core/migrations/0014_formdefinition.py — generated, inspected, applied (0014_formdefinition [X]); single CreateModel; dependency 0013; conditional unique constraint appears as partial index uniq_formdef_active_site_code (UNIQUE, btree (site_id, code) WHERE NOT is_deleted); FK core_formdefinition_site_id_c9555653_fk_core_site_id DEFERRABLE INITIALLY DEFERRED; CHECK version >= 0; indexes on is_active/is_deleted/site_id; no-drift exit 0

Remaining sub-steps:

C6.14f — register FormDefinition in core/admin.py (inspect current admin first; add FormDefinitionAdmin with raw_id_fields on site, list_display, list_filter, search_fields; full-file heredoc overwrite, additive-only diff guard)

C6.14g — FormDefinition E2E (create, soft-delete, reuse soft-deleted code via partial-unique, version, schema JSON round-trip; cleanup)

C6.14h — baseline assert + commit c6-form-definition (would be commit #31)

Running stack state
Container	Image	Status
ess_db	postgres:16-alpine	Up (healthy)
ess_web	ess-web	Up (healthy), gunicorn :8000 internal
ess_nginx	nginx:1.27-alpine	Up, host 0.0.0.0:8000 -> :80
DB state: AuditLog 0 / UserSession 4 / sites 15 total 0 active (all soft-deleted) / users 11 total 0 active (all soft-deleted) / licenses, burns, pairs, notifications, templates, settings, module registry, module themes all 0 / core_formdefinition 0 rows. No real data.

Live routes acceptance: / 200, /health/ 200, /admin/ 302, /login/ 200, /static/css/ess.css 200, /static/js/ess.js 200.

The immediate next command (for the new chat)
The new chat should:

Read this file as authoritative state.

Confirm baseline with the diagnostic block below (HEAD 95c4cfe, 30 commits, working tree shows the 3 C6.14 files, 0014 [X], no-drift exit 0, routes healthy).

Issue C6.14f only — core/admin.py register FormDefinitionAdmin (inspect admin first, then full-file heredoc, additive-only diff guard) + verify block, then STOP and wait.

Suggested first diagnostic (read-only, changes nothing):

bash
cd /home/itsupport/projects/ess && echo "=== HEAD ===" && git --no-pager log --oneline -6 && echo "" && echo "=== working tree (expect 3 C6.14 files) ===" && git status --short && echo "" && echo "=== migrations core (expect 0001-0014 [X]) ===" && docker compose exec -T web python manage.py showmigrations core 2>&1 && echo "" && echo "=== no-drift probe (expect exit 0) ===" && docker compose exec -T web python manage.py makemigrations core --check --dry-run 2>&1 ; echo "probe exit: $?" && echo "" && echo "=== formdefinition table (expect 0 rows, 10 columns) ===" && docker compose exec -T db psql -U ess_user -d ess -c "\d core_formdefinition" 2>&1 && docker compose exec -T web python manage.py shell -c "from core.models import FormDefinition; print('FormDefinition rows:', FormDefinition.objects.count())" 2>&1 && echo "" && echo "=== stack health ===" && docker compose ps && echo "" && echo "=== live routes ===" && curl -s -o /dev/null -w "home HTTP %{http_code}\n" http://localhost:8000/ && curl -s -o /dev/null -w "health HTTP %{http_code}\n" http://localhost:8000/health/ && curl -s -o /dev/null -w "admin HTTP %{http_code}\n" http://localhost:8000/admin/ && curl -s -o /dev/null -w "login HTTP %{http_code}\n" http://localhost:8000/login/ && echo "" && echo "=== core/admin.py tail (for C6.14f) ===" && tail -60 core/admin.py
Expected baseline: HEAD 95c4cfe (30 commits), working tree M core/models/__init__.py + ?? core/models/form_definition.py + ?? core/migrations/0014_formdefinition.py, core 0001–0014 [X], no-drift exit 0, core_formdefinition 0 rows with 10 columns + partial-unique index, stack all healthy, routes 200/200/302/200.

Working rules (non-negotiable — user preferences)
One sub-step at a time. After each sub-step, give the verify command block and stop. Wait for confirmation before the next sub-step. No auto-advance.

Short outputs only — just the current sub-step, not the whole plan.

NO nano / NO manual edit. Always use heredoc (cat > file <<'EOF') for new files AND full-file overwrites of existing files. For pure appends use cat >> file <<'EOF'. Guard for existing-file overwrites: git --no-pager diff must be additive-only; if anything else changed, revert and re-issue.

Plain ASCII only in pasted commands (no em-dash, no smart quotes). Check with LC_ALL=C grep -nP '[^\x00-\x7F]' <file> — expect exit 1.

Diagnose before retrying. On failure, inspect first; no blind retries.

No bundling of conditional branches — split into labeled sub-steps (6.14a, 6.14b, ...) and wait between.

Verify blocks must be real commands, never # comments.

makemigrations --check --dry-run exit 0 is the green light before any model commit.

Split migrate: makemigrations -> inspect file -> verify -> migrate -> verify.

Never pipe docker compose build/up through tail/head.

Docker healthcheck: check both Dockerfile HEALTHCHECK and compose healthcheck: — compose wins.

Verify live behaviour with curl, not just manage.py check, when a running process must pick up a change. Gunicorn does NOT hot-reload URLconf/settings/ready()/compiled templates — docker compose restart web + health poll first.

Keep echo exit: outside heredocs.

Use ; between independent greps in && chains — grep -c returning 0 exits 1 and breaks the chain.

Use git --no-pager diff in command blocks — git diff opens a pager and blocks at (END).

Use set +H at top of any block with ! in passwords; single-quote password args in curl -d.

CSRF-protected POST endpoints in curl tests need a cookie jar + csrfmiddlewaretoken + -e Referer header (403 = missing token, not a code bug).

Short summary + full summary on step completion.

Lessons carried forward (all steps)
Step 2 skeleton dirs are namespace packages — startapp refuses; populate by hand (add __init__.py), do not delete frozen artifacts.

Any AUTH_USER_MODEL change -> immediately makemigrations, or every migrate fails.

Full-file heredoc can silently truncate settings/existing files — verify with git --no-pager diff (additive-only guard); re-issue if a removal sneaks in (e.g. trailing blank line dropped from templates/base.html in C6.9).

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

Partial-unique constraints appear in pg_indexes / \d, NOT in pg_constraint contype='u' — expected, not a defect.

Django default= fields have no DB-level column_default on PostgreSQL after AddField — existing rows get the value via the migration, new rows via ORM.

__all__ missing trailing comma -> implicit string concatenation. Always end entries with a comma.

grep -c returning 0 exits 1 -> use ; between independent greps in && chains.

git diff opens a pager -> use git --no-pager diff.

Bash history expansion (!) mangles double-quoted passwords -> set +H + single-quote password args.

Gunicorn does not hot-reload URLconf/settings/ready()/compiled templates -> docker compose restart web + health poll before live E2E.

CSRF-protected POST endpoints need cookie jar + csrfmiddlewaretoken + Referer in curl tests (403 = missing token, not code bug).

Partial-unique uniq_license_active_site means soft-delete the old License before creating a new one for the same site.

C6.14b/c: FormDefinition model + __init__ export + migration 0014 applied — do NOT redo; only admin registration (C6.14f), E2E (C6.14g), commit (C6.14h) remain.

C6 E2E proofs already done (do not re-run)
C6.3h: login/logout flow, bad creds 200+error, good creds 302->/, authenticated nav shows username+Logout, soft-deleted user blocked.

C6.4f-retry: login 1/2/3 -> 302, UserSession 1/2/3 rows, active count capped at 2 (oldest ended), timeout simulation -> 302 to /login/?next=/, session row deleted, cleanup soft-deleted sess2+TEST2.

C6.5h: wrong x3 -> count 1/2/3, locked_until set at attempt 3, correct pw during lockout -> 200 "Account locked" counter stays 3, simulate expiry -> correct pw 302->/ counter reset 0/NULL, lock1 soft-deleted.

C6.6 E2E: unknown-user -> 0 rows; 2 fails -> 2 rows; 3rd fail -> +2 (fail + lockout); login success -> 1 row; logout -> 1 row (302 after auth:login fix); cleanup.

C6.7 E2E: positive/wrong-action/superuser/anon/deactivated-perm/soft-deleted-role/wrong-site; test chain hard-deleted.

C6.8 E2E: enabled/disabled/core/soft-deleted/missing/None-site; get_enabled_modules returns ['mod_core','mod_on'] count 2; @require_module pass/404/302; cleanup.

C6.9 E2E: module-scoped/site-fallback/unknown-module/inactive-theme/defaults; live /login/ renders <style>:root { --ess-primary: #0d6efd; --ess-secondary: #6c757d; }</style> after web restart.

C6.10 E2E: lookup -> validity F->T->F->F -> not_activated->active->expired->locked with reason -> burn list 3 + idempotent -> permanent pair created + idempotent + renewal_count 0->1 + renewed_at -> cleanup.

C6.11 E2E: template render with/without context, missing/inactive/soft-deleted template -> (None,None), notify, unread 2->1->0, mark_read, soft-deleted excluded; cleanup.

C6.12 E2E: session wins, header wins, user-site fallback, anon None, inactive/deleted/invalid session codes fall back; cleanup.

C6.13 E2E: in-process defaults/set/round-trip/isolation/invalid; live HTTP bad-lang 400, good ur 302, good en 302, GET 405; cleanup.

Remaining C6 areas (not yet scoped — frozen plan absent)
After C6.14 (FormDefinition): workflow_definition model + workflow runtime (core/workflow/), backup_record model, form-builder engine (core/forms_engine/ — schema validation/render), then C6 closes.

Then: C15–C24 Admin Portal (22 screens), C25–C30 Profile (9 screens), C31–C32 polish + v0.1.0. Per Continuation7.md, 9 of 28 spec tables remain: workflow_definition, backup_record (2 forms/workflow) + employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity (7 profile).

END OF Continuation8.md

</｜｜DSML｜｜ parameter>
</｜｜DSML｜｜ invoke>
</｜｜DSML｜｜ calls>
