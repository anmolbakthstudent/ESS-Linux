ESS Enterprise Portal — Step 5 (C3) Handout
One-line overview
Step 5 / C3 added the RBAC + org foundation: 6 new core models (Department, Designation, Role, Permission, UserRole, RolePermission) with soft-delete + site-scoping + conditional-unique constraints, registered all 8 core models in a new core/admin.py, and applied migration 0002 — committed as 8799993. Core tables: 2 → 8 of 18.

What was done — 7 sub-steps
Sub-step	What	Result
5.1	Read-only diagnostic	Confirmed baseline: 3 commits (acb8c66 HEAD), clean tree, 0001 applied, stack healthy ✅
5.2	Department model	site FK, code, name, is_active, soft-delete trio; unique active (site, code) ✅
5.3	Designation model	site FK, optional department FK, code, name, level, is_active, soft-delete trio; unique active (site, code) ✅
5.4	Role model	site FK, code, name, description, is_system, is_active, soft-delete trio; soft_delete() refuses system roles ✅
5.5	Permission model	site FK, module, action, description, is_system, is_active, soft-delete trio; code property = module.action; unique active (site, module, action) ✅
5.6	UserRole + RolePermission through-tables	Explicit M2M with assignment/grant audit fields (assigned_by/granted_by, timestamps) + soft-delete trio ✅
5.7a	core/admin.py — register all 8 models	raw_id_fields on FKs, PermissionAdmin.code via @admin.display, check clean ✅
5.7b	makemigrations core → 0002_...py	6 CreateModel + 6 AddConstraint, purely additive, depends on 0001_initial, itsupport:itsupport ✅
5.7c	migrate + full verify	[X] 0001, [X] 0002, no-drift exit 0, /health/ 200, /admin/ 302→200, stack healthy ✅
5.8	Commit	9 files, +828/−1, 8799993, clean tree ✅
(5.7 was split into a/b/c per the no-bundling rule — admin → migration-file → apply+verify.)

Files changed (9, +828 / −1)
File	Lines	Purpose
core/models/department.py	72	Department model
core/models/designation.py	85	Designation model
core/models/role.py	85	Role model
core/models/permission.py	95	Permission model (module.action)
core/models/user_role.py	83	User↔Role through-table
core/models/role_permission.py	79	Role↔Permission through-table
core/models/__init__.py	17	Exports all 8 models
core/admin.py	149	Admin registration for all 8 models (new file)
core/migrations/0002_...py	164	6 CreateModel + 6 AddConstraint (new file)
Design decisions worth remembering
Site-scoped everywhere — every new table has a site FK (PROTECT), enforcing the multi-site rule from the frozen spec.

Soft-delete trio on every table — is_deleted / deleted_at / deleted_by; no hard deletes (project rule).

Conditional-unique active constraints — UniqueConstraint(condition=Q(is_deleted=False)) so a soft-deleted HR doesn't block recreating HR.

Permission.code is a property, not a column — always equals module.action, can't drift. Matches spec format admin.users.create exactly (dotted modules tested).

No choices on Permission.action — the 14 standard actions are documented, not enforced, so per-module custom actions don't need a migration.

is_system guard — Role.soft_delete() and Permission.soft_delete() raise on is_system=True (protects the 7 seed roles).

Explicit through-tables, not ManyToManyField(through=...) — gives assigned_by/granted_by/timestamps + soft-delete on the link, which the audit step will need.

Asymmetric on_delete — owner FK CASCADE, target FK PROTECT, site PROTECT. CASCADE only fires if something upstream truly vanishes (shouldn't happen with soft-delete).

raw_id_fields in admin on every User/Site/Role/Permission FK — keeps admin usable at enterprise scale.

Issues hit and fixed (carry-forward lessons)
Issue	Cause	Fix	Lesson
ImportError: Department (5.2)	nano save to __init__.py didn't take (Ctrl+O→Enter skipped)	Re-saved; /app confirmed bind mount so container mirrors host live	First move on failed import: cat -A host vs container — "didn't save" ≠ "stale container"
admin.E108 on SiteAdmin (5.7a)	Referenced created_at; Site has no created_at	Probed actual fields, removed it	Site/User lack created_at (unlike the 6 C3 models) — probe _meta.get_fields() before using a field in admin
showmigrations: command not found (5.7c)	I wrote the verify block as # comments; pasted literally	Re-issued with real docker compose exec ... manage.py showmigrations and curl	Verify blocks must be real commands, never comment-only
Verified end state
Branch main, HEAD 8799993, working tree clean

History: 8799993 (C3) → acb8c66 (C2) → e619380 (C1) → 9ea1011 (Step 2)

DB at 0002 — 6 new tables + 6 partial-unique indexes applied

makemigrations --check → No changes detected, exit 0 (model files = DB state)

showmigrations core → [X] 0001_initial, [X] 0002_...

/health/ → 200 {"status": "ok", "app": "ess"} · /admin/ → 302→login 200

Stack: ess_db healthy, ess_web healthy, ess_nginx Up (0.0.0.0:8000→80)

Remote: still unconnected · No tag yet (v0.1.0 is C31–C32)

Where this leaves the project
Before C3	After C3
Core tables	2 (site, user)	8 of 18
RBAC graph	none	Role/Permission + both through-tables
Org structure	none	Department/Designation
Admin	Site + User only	all 8 core models
Migration	0001	0002 (additive)
Remaining core tables (10): audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme, user_session — these belong to C4/C5 and C6–C14, not C3.

Next: Step 6 = C4. I will not start it without your go-ahead and the C4 line from your frozen 32-step plan (the summary pins C3 only). If C4 is the next batch of core tables, I'll propose the same sub-step split: one model per sub-step, admin in a later sub-step, one 0003 migration, commit at the end.
