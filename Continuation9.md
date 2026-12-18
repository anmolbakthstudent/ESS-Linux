Continuation9.md — Resume at C15a (Admin Portal skeleton)
Paste this entire message as the first message in a new chat to resume exactly where this session ended.

Project identity (locked)
Field	Value
Project	ESS Enterprise Portal — "Employee Self-Service, Simplified"
Codename	ess
Author / sole developer	Azeem Ahmed
License	Proprietary — (c) 2026 Azeem Ahmed
Repo (local)	/home/itsupport/projects/ess
Repo (remote)	https://github.com/anmolbakthstudent/ESS-Linux (continuation dump only — not the real repo)
Branch	main
Version target	v0.1.0 (Phase 1 complete)
Spec	v3.0 FINAL — Steps 1–8 FROZEN; 32-step build plan NOT on disk (docs/*.md are 3-line stubs)
Environment (confirmed working)
Item	Value
OS	Linux Mint (Ubuntu 22.04-based)
User	itsupport (UID 1000, in docker group)
Project root	/home/itsupport/projects/ess
Docker / Compose	29.9.2 / v5.6.1
Python (host)	3.12.3
Git	2.43.0, branch main
Stack	Django 5.1.4 - DRF 3.15.2 - PostgreSQL 16 (Docker) - Bootstrap 5 + HTMX + Alpine.js - nginx 1.27 - gunicorn 23
Commit history (33 commits — do NOT redo)
Latest first:

text
93c62cf c6-forms-engine: schema validator + HTML renderer for FormDefinition
425644f c6-backup-record: BackupRecord model + migration + admin
dfadc7e c6-workflow-definition: WorkflowDefinition model + migration + admin
158f0d5 c6-form-definition: FormDefinition model + migration + admin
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
HEAD = 93c62cf, 33 commits, working tree clean.

Migrations (all applied)
core 0001_initial through 0016_backuprecord — all [X]. makemigrations --check --dry-run exit 0.

Current state
Item	Value
HEAD	93c62cf
Commits	33
Working tree	clean
Migrations	core 0001–0016 all [X]
No-drift	exit 0
Stack	db/web/nginx all healthy
core_formdefinition	0 rows
core_workflowdefinition	0 rows
core_backuprecord	0 rows
smoke superuser	is_active=False (temp password E2eSmoke!2026#ess, unused/inactive)
modules/ tree	does not exist yet
docs/*.md	all 3-line stubs ("Placeholder — paste frozen Step content here")
What landed this session (C6.14f–C6.17d)
C6.14 — FormDefinition (completed)
C6.14a–e (pre-existing): model, core/models/__init__.py export, migration 0014_formdefinition applied, core_formdefinition table (10 cols, uniq_formdef_active_site_code partial-unique).

C6.14f: FormDefinitionAdmin in core/admin.py — list_display=(site, code, name, version, is_active, is_deleted), list_filter=(is_active, is_deleted, site), search_fields=(code, name, description), raw_id_fields=(site,), readonly_fields=(deleted_at,), ordering=(site_id, code).

C6.14g: E2E — admin login 302→/admin/, list 200, add 200, form fields present; model-level create/dup-blocked/soft-delete/reuse/cleanup.

C6.14h: commit 158f0d5.

C6.15 — WorkflowDefinition (new, proposed scope)
C6.15a: core/models/workflow_definition.py — site FK PROTECT, code(64), name(128), description, definition JSONField(default=dict), version, is_active, soft-delete trio.

C6.15b: exported from core/models/__init__.py (+2 lines).

C6.15c/d: migration 0015_workflowdefinition generated, inspected, applied; no-drift exit 0; table shape verified via \d (10 cols, uniq_wfdef_active_site_code partial-unique, FK, CHECK (version >= 0)); 0 rows.

C6.15e/f: WorkflowDefinitionAdmin in core/admin.py (same shape as FormDefinitionAdmin).

C6.15g: E2E — admin HTTP (login/list/add 200) + model-level (create, dup-active blocked, soft-delete trio, reuse v2, active count 1, cleanup).

C6.15h: commit dfadc7e.

C6.16 — BackupRecord (new, proposed scope)
C6.16a: core/models/backup_record.py — same pattern, payload JSONField instead of definition.

C6.16b: exported from core/models/__init__.py (+2 lines).

C6.16c/d: migration 0016_backuprecord applied; no-drift exit 0; table shape verified; 0 rows.

C6.16e/f: BackupRecordAdmin in core/admin.py.

C6.16g: E2E — admin HTTP + model-level, all passed.

C6.16h: commit 425644f.

C6.17 — forms_engine (new, proposed scope)
C6.17a: core/forms_engine/__init__.py (ASCII-only docstring) + validator.py — validate_schema() with 7 known field types (text, textarea, number, date, email, select, checkbox), structural checks (non-dict, missing/non-list fields, non-dict field, missing/empty/duplicate name, unknown type, wrong layout/validation types).

C6.17b: renderer.py — render_schema() renders all 7 types to HTML, escapes via django.utils.html.escape, returns "" on invalid schema.

C6.17c: E2E — 3 valid + 10 invalid validation cases correct; 8 render assertions True; 3 invalid-schema render cases → "".

C6.17d: commit 93c62cf.

C6 is CLOSED
All items named in Continuation8.md's "Remaining C6 areas" are done: workflow_definition, backup_record, core/forms_engine/. core/ contains: audit, auth, forms_engine, i18n, licensing, migrations, models, module_registry, notifications, rbac, sites, theming, workflow.

README roadmap (the only phase-level reference on disk)
Phase	Steps	Description
Foundation	C1–C5	Docker, settings, PostgreSQL, first migration, base templates — done
Core engine	C6–C14	Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing — done (landed as C6.1–C6.17; the "C6–C14" label is stale numbering)
Admin Portal	C15–C24	All 22 admin screens — next
Profile module	C25–C30	All 9 profile screens
Polish	C31–C32	i18n pass, tests, docs, v0.1.0 tag
No per-step C15 C-line exists anywhere (repo, disk, Continuation8.md). The C15 scope below was proposed by the assistant and approved by the user.

README strict module rule (verbatim)
Each modules/<name>/ contains ONLY:

text
models/
views/
templates/
theme.json
permissions.py
module_config.py
urls.py
forms_engine_hooks.py
No cross-module imports. (core.* imports are allowed — core is not a module.)

Approved C15 scope — Admin Portal skeleton (v2)
modules/admin_portal/ must contain only the strict-rule layout, plus __init__.py at root.

Files for C15a (this sub-step, stubs only — no views, no templates, no URLs mounted, no migrations):

File	Content
modules/__init__.py	Package marker (empty)
modules/admin_portal/__init__.py	Package marker (empty)
modules/admin_portal/models/__init__.py	Empty package marker
modules/admin_portal/views/__init__.py	Empty package marker
modules/admin_portal/permissions.py	Stub — docstring + PERMISSIONS = {} placeholder
modules/admin_portal/module_config.py	Stub — MODULE_NAME = "admin_portal", MODULE_CODE = "mod_admin_portal"
modules/admin_portal/theme.json	{}
modules/admin_portal/forms_engine_hooks.py	Stub — docstring + HOOKS = {}
Sub-steps after C15a (one at a time, stop after each):

C15a — package skeleton (the 8 stub files above). Verify: ASCII (LC_ALL=C grep -nP '[^\x00-\x7F]' exit 1 on each file), python3 -c "import ast; ..." syntax OK on each .py, docker compose exec -T web python manage.py check exit 0, makemigrations --check --dry-run exit 0, git status --short shows ?? modules/ only.

C15b — views/home.py + views/sites.py + urls.py (app_name="admin_portal"). Verify same as C15a.

C15c — templates/admin_portal/base.html + home.html + site_list.html. Verify: ASCII, manage.py shell get_template() loads all three.

C15d — config/urls.py mount (path("portal/", include("modules.admin_portal.urls"))) + docker compose restart web + health poll + curl live checks (/portal/ 302 anon, /portal/sites/ 302 anon, /admin/ 302, /login/ 200). If auth needed: temporarily reactivate smoke (set is_active=True, temp password E2eSmoke!2026#ess), run checks, revert smoke.is_active=False.

C15e — commit c15-admin-portal-skeleton.

Immediate next command (for the new chat)
The new chat should:

Read this file as authoritative state.

Confirm baseline (read-only diagnostic below).

Issue C15a only — create the 8 stub files in modules/admin_portal/ per the approved scope above, then run the verify block and STOP.

Wait for user confirmation before C15b.

Suggested baseline diagnostic (read-only)
bash
cd /home/itsupport/projects/ess && \
echo "=== HEAD + count ===" && \
git --no-pager log -1 --oneline && \
git --no-pager rev-list --count HEAD && \
echo "=== working tree (expect clean) ===" && \
git status --short && \
echo "=== migrations core (expect 0001-0016 [X]) ===" && \
docker compose exec -T web python manage.py showmigrations core 2>&1 && \
echo "=== no-drift probe (expect exit 0) ===" && \
docker compose exec -T web python manage.py makemigrations --check --dry-run 2>&1 ; echo "probe_exit=$?" && \
echo "=== modules/ exists? (expect absent) ===" && \
ls -la modules 2>&1 ; echo "modules_ls_exit=$?" && \
echo "=== stack health ===" && \
docker compose ps && \
echo "=== live routes ===" && \
for u in / /login/ /admin/; do printf '%s -> ' "$u"; curl -s -o /dev/null -w '%{http_code}\n' "http://localhost:8000$u"; done
Expected baseline: HEAD 93c62cf, 33 commits, working tree clean, core 0001–0016 [X], no-drift exit 0, modules/ absent, stack all healthy, routes / 200, /login/ 200, /admin/ 302.

C15a exact command block (do NOT run until baseline confirmed and user says "approve c15 skeleton v2")
bash
cd /home/itsupport/projects/ess && \
mkdir -p modules/admin_portal/models modules/admin_portal/views && \
cat > modules/__init__.py <<'EOF'
EOF
cat > modules/admin_portal/__init__.py <<'EOF'
EOF
cat > modules/admin_portal/models/__init__.py <<'EOF'
EOF
cat > modules/admin_portal/views/__init__.py <<'EOF'
EOF
cat > modules/admin_portal/permissions.py <<'EOF'
"""Permission code constants for the admin_portal module."""

PERMISSIONS = {}
EOF
cat > modules/admin_portal/module_config.py <<'EOF'
"""Module registry config for the admin_portal module."""

MODULE_NAME = "admin_portal"
MODULE_CODE = "mod_admin_portal"
EOF
cat > modules/admin_portal/theme.json <<'EOF'
{}
EOF
cat > modules/admin_portal/forms_engine_hooks.py <<'EOF'
"""Forms-engine hook stubs for the admin_portal module."""

HOOKS = {}
EOF
echo "=== files created ===" && \
find modules -type f | sort && \
echo "=== ascii check (expect exit 1) ===" && \
LC_ALL=C grep -rnP '[^\x00-\x7F]' modules/ ; echo "ascii_exit=$?" && \
echo "=== syntax check ===" && \
for f in $(find modules -name '*.py'); do python3 -c "import ast; ast.parse(open('$f').read())" && echo "OK $f"; done && \
echo "=== django check ===" && \
docker compose exec -T web python manage.py check 2>&1 ; echo "check_exit=$?" && \
echo "=== no-drift ===" && \
docker compose exec -T web python manage.py makemigrations --check --dry-run 2>&1 ; echo "drift_exit=$?" && \
echo "=== status ===" && \
git status --short
Verify expectations for C15a:

find modules -type f — 8 files exactly as listed above

ascii_exit=1

all python3 syntax checks OK

check_exit=0

drift_exit=0

git status --short → ?? modules/

STOP after C15a verify. Do not proceed to C15b.

Working rules (non-negotiable — user preferences)
One sub-step at a time. After each sub-step, give the verify command block and stop. Wait for confirmation before the next sub-step. No auto-advance.

Short outputs only — just the current sub-step, not the whole plan.

NO nano / NO manual edit. Always use heredoc (cat > file <<'EOF') for new files AND full-file overwrites of existing files. For pure appends use cat >> file <<'EOF'. Guard for existing-file overwrites: git --no-pager diff must be additive-only; if anything else changed, revert and re-issue.

Plain ASCII only in pasted commands (no em-dash, no smart quotes). Check with LC_ALL=C grep -nP '[^\x00-\x7F]' — expect exit 1.

Diagnose before retrying. On failure, inspect first; no blind retries.

No bundling of conditional branches — split into labeled sub-steps (C15a, C15b, ...) and wait between.

Verify blocks must be real commands, never # comments.

makemigrations --check --dry-run exit 0 is the green light before any model commit.

Split migrate: makemigrations → inspect file → verify → migrate → verify.

Never pipe docker compose build/up through tail/head.

Docker healthcheck: check both Dockerfile HEALTHCHECK and compose healthcheck: — compose wins.

Verify live behaviour with curl, not just manage.py check, when a running process must pick up a change. Gunicorn does NOT hot-reload URLconf/settings/ready()/compiled templates — docker compose restart web + health poll first.

Keep echo exit: outside heredocs.

Use ; between independent greps in && chains — grep -c returning 0 exits 1 and breaks the chain.

Use git --no-pager diff — git diff opens a pager and blocks at (END).

Use set +H at the top of any block containing ! in passwords; single-quote password args in curl -d.

CSRF-protected POST endpoints in curl tests need cookie jar + csrfmiddlewaretoken + -e Referer header (403 = missing token, not a code bug).

Short summary + full summary on step completion.

Do not invent C15+ scope — if you have no C-line, ask the user for the verbatim C-line or "go with your recommendation".

Lessons carried forward
Step 2 skeleton dirs are namespace packages — startapp refuses; populate by hand (add __init__.py), do not delete frozen artifacts.

Any AUTH_USER_MODEL change → immediately makemigrations, or every migrate fails.

Full-file heredoc can silently truncate existing files — verify with git --no-pager diff (additive-only guard). A C6.14f full-file heredoc once truncated core/admin.py at line 59 and left list_display = ( unclosed — recovery was cp /tmp/admin.py.c614f.bak core/admin.py, and the fix was to use pure additive ops (sed insert + cat >>) instead of full-file overwrite. Prefer additive ops (sed insert, cat >>) over full-file overwrite whenever possible.

Container-generated files can be root-owned — chown before git add (migrations) and before collectstatic.

.env.example is FROZEN — do not edit.

Site/User have no created_at/updated_at — probe _meta.get_fields() before admin list_display/list_filter/raw_id_fields. User has date_joined.

/app is a bind mount — a failed import after editing usually means "edit didn't save" first.

Model property (Permission.code) cannot go in list_display directly — use @admin.display.

Conditional-unique pattern: UniqueConstraint(fields=[...], condition=Q(is_deleted=False), name="uniq_..._active") on every soft-deletable business table with a natural key.

Index/constraint names ≤ 30 chars — Django E034 rejects longer (PostgreSQL identifier limit). Check before makemigrations.

Admin import blocks: trailing comma matters — missing comma produces SyntaxError at the next line.

AUTH_USER_MODEL in migrations: to=settings.AUTH_USER_MODEL is correct, not a bug.

Parent-before-child migration ordering.

\d in psql is the fastest way to confirm index names, FK targets, nullability, jsonb/timestamp types — use in every migrate verify block.

Partial-unique constraints appear in pg_indexes / \d, NOT in pg_constraint contype='u' — expected, not a defect.

Django default= fields have no DB-level column_default on PostgreSQL after AddField — existing rows get the value via the migration, new rows via ORM.

all missing trailing comma → implicit string concatenation. Always end entries with a comma.

grep -c returning 0 exits 1 → use ; between independent greps in && chains.

git diff opens a pager → use git --no-pager diff.

Bash history expansion (!) mangles double-quoted passwords → set +H + single-quote password args.

Gunicorn does not hot-reload URLconf/settings/ready()/compiled templates → docker compose restart web + health poll before live E2E.

CSRF-protected POST endpoints need cookie jar + csrfmiddlewaretoken + Referer in curl tests (403 = missing token, not code bug).

Partial-unique uniq_license_active_site means soft-delete the old License before creating a new one for the same site.

Non-ASCII in heredoc docstrings — the — em-dash slipped into core/forms_engine/__init__.py once; caught by LC_ALL=C grep -nP '[^\x00-\x7F]', fixed by rewriting with hyphen -. Always run the ASCII check after every heredoc that contains prose.

core/admin.py line 2 has a pre-existing em-dash in the module docstring (core.admin — Django admin registrations…) — the ASCII check on core/admin.py returns exit 0 because of it. That is not a defect from us; ignore it.

smoke superuser is is_active=False in the DB, matches Continuation8.md's documented "0 active". Its password hash was rotated to E2eSmoke!2026#ess during C6.14g/C6.15g/C6.16g E2Es and NOT restored (snapshots at /tmp/smoke_snapshot_before.json, /tmp/smoke_snapshot_c615g.json, /tmp/smoke_snapshot_c616g.json record only pwd_prefix, not the full hash). Reactivate temporarily for any E2E that needs a superuser login, then revert to is_active=False.

Continuation8.md is stale — it says HEAD 95c4cfe / 30 commits / C6.14 mid-step. Reality (as of this file): HEAD 93c62cf / 33 commits / C6.14–C6.17 complete. This Continuation9.md supersedes Continuation8.md.

docs/*.md are 3-line stubs ("Placeholder — paste frozen Step content here"). The frozen 32-step plan is NOT on disk. Continuation files are the only source of state.

README roadmap "Core engine C6–C14" is stale numbering — the core engine actually landed as C6.1–C6.17 in commit history. There are no C7–C14 commits (verified via git log | grep -iE '\bc(7|8|9|1[0-4])\b' → empty). Do not try to resume C7–C14.

modules/ tree does not exist yet — C15a creates it.

C6 E2E proofs already done (do not re-run)
C6.3h: login/logout flow, bad creds 200+error, good creds 302→/, authenticated nav shows username+Logout, soft-deleted user blocked.

C6.4f-retry: login 1/2/3 → 302, UserSession 1/2/3 rows, active count capped at 2 (oldest ended), timeout simulation → 302 to /login/?next=/, session row deleted, cleanup.

C6.5h: wrong x3 → count 1/2/3, locked_until set at attempt 3, correct pw during lockout → 200 "Account locked", simulate expiry → correct pw 302→/, counter reset.

C6.6 E2E: unknown-user → 0 rows; 2 fails → 2 rows; 3rd fail → +2 (fail + lockout); login success → 1 row; logout → 1 row.

C6.7 E2E: positive/wrong-action/superuser/anon/deactivated-perm/soft-deleted-role/wrong-site.

C6.8 E2E: enabled/disabled/core/soft-deleted/missing/None-site; get_enabled_modules returns ['mod_core','mod_on']; @require_module pass/404/302.

C6.9 E2E: module-scoped/site-fallback/unknown-module/inactive-theme/defaults; live /login/ renders <style>:root { --ess-primary: #0d6efd; --ess-secondary: #6c757d; }</style> after web restart.

C6.10 E2E: license lookup → validity F→T→F→F → not_activated→active→expired→locked with reason → burn list 3 + idempotent → permanent pair + renewal_count 0→1.

C6.11 E2E: template render with/without context, missing/inactive/soft-deleted → (None,None), notify, unread 2→1→0, mark_read.

C6.12 E2E: session wins, header wins, user-site fallback, anon None, inactive/deleted/invalid session codes fall back.

C6.13 E2E: in-process defaults/set/round-trip/isolation/invalid; live HTTP bad-lang 400, good ur 302, good en 302, GET 405.

C6.14g: FormDefinition — admin login 302→/admin/, list 200, add 200; model create, dup-active blocked, soft-delete, reuse, active count 1, cleanup.

C6.15g: WorkflowDefinition — same pattern, all passed.

C6.16g: BackupRecord — same pattern, all passed.

C6.17c: forms_engine — 3 valid + 10 invalid validation cases correct; 8 render assertions True; 3 invalid-schema render cases → "".

DB side effects to know about
smoke superuser: is_active=False, temp password E2eSmoke!2026#ess (unusable until reactivated).

Site id=3 code=AUDT exists (used as FK target for C6.15g / C6.16g E2Es — cleanup deleted the tagged WorkflowDefinition/BackupRecord rows, site was pre-existing).

core_formdefinition, core_workflowdefinition, core_backuprecord — all 0 rows.

No AuditLog/UserSession/Notification rows created that persist as defects — E2E cleanup ran on each step.

How to proceed in the new chat
First message from the user will be: approve c15 skeleton v2

Your first action:

Run the baseline diagnostic block above.

Confirm it matches the expected baseline (HEAD 93c62cf, 33 commits, clean tree, 0001–0016 [X], drift 0, modules/ absent, stack healthy, routes 200/200/302).

Issue the C15a command block above.

Run the C15a verify block.

STOP. Wait for user confirmation before C15b.

If the baseline does not match, stop and diagnose — do not proceed to C15a.

After C15 is fully committed (C15e)
The next C-line will be C16 (second Admin Portal screen — likely another screen from the 22). Ask the user for the verbatim C16 C-line, or "go with your recommendation" for a proposed scope. Do not invent C16+ scope unilaterally.

END OF Continuation9.md
