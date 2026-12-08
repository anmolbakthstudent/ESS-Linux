ESS Enterprise Portal — Overview Handout
Project: ESS Enterprise Portal · Codename: ess
Repo (local): /home/itsupport/projects/ess · Branch: main · Remote: not connected yet
Author / Sole Developer: Azeem Ahmed · License: Proprietary — © 2026 Azeem Ahmed
Version target: v0.1.0 (Phase 1 complete) · Spec: v3.0 FINAL (Steps 1–8 frozen)

What it is: A multi-site enterprise portal built with Django 5.1 + DRF + PostgreSQL 16, fully Dockerized (db + web + nginx), offline-first licensing, EN/UR i18n, Asia/Karachi.

Frozen spec essentials:

Data model: 25 tables — Core (18), Forms/Workflow (3), Profile (7).

Sites: HO, FAC, WH, LAB.

Roles: super_admin, admin, hod, sr_manager, manager, supervisor, employee.

RBAC format: module.action (e.g. profile.view_team, admin.users.create).

Licensing: Trial 7d / Monthly 30d / Permanent 365d; states not_activated → active → expired → locked.

Sessions: 15-min timeout, 60 s warning, max 2 concurrent, 3-attempt lockout.

Hard rules: soft-delete only (no hard deletes), site_id on every business table, no cross-module imports, file limits 5 MB / PDF-JPG-PNG / max 10 docs per employee.

Super-admin: secret URL /sys-console-x9, init /sys-init-x9, trace only /var/log/ess-su.enc.

Build roadmap (32 steps): Foundation C1–C5 · Core engine C6–C14 · Admin Portal C15–C24 · Profile C25–C30 · Polish C31–C32.

Full Details Summary — Step 4 (C2)
Goal: first Django app + custom User model — the foundation the whole core engine hangs off. Status: COMPLETE.

Commit: acb8c66 c2-user-model: add core app with custom User + Site models — 8 files, +183 insertions, working tree clean.

Files created / changed in C2
File	Lines	Purpose
config/settings/base.py	+3	"core" in INSTALLED_APPS, AUTH_USER_MODEL = "core.User", blank line — clean diff vs HEAD
core/__init__.py	0	Package marker (fixes namespace-package conflict)
core/apps.py	12	CoreConfig, default_auto_field = BigAutoField, no-op ready() stub
core/migrations/__init__.py	0	Migrations package marker
core/migrations/0001_initial.py	67	Create Site + Create User
core/models/__init__.py	4	Exports Site, User
core/models/site.py	37	Site — code (unique), name, is_active, soft-delete trio, soft_delete()
core/models/user.py	60	User(AbstractUser) + site FK, employee_code (unique, nullable), soft-delete trio, soft_delete(by_user)
What was done (sub-step by sub-step)
4.1 — DB state diagnostic. Confirmed only 10 built-in Django tables, no real data. 47M volume = Postgres cluster overhead, not application data. Wipe approved by you.

4.2 — core app creation. startapp core refused — core/ already existed as a Step 2 namespace package (10 empty subdirs, no __init__.py). Decision: do not delete the frozen artifact; populate it by hand. Created __init__.py, models/__init__.py, migrations/__init__.py, and apps.py.

4.3 — Models. user.py (AbstractUser + site FK + employee_code + soft-delete + soft_delete()), site.py (minimal Site stub so the string FK "core.Site" resolves), models/__init__.py exports both.

4.4 — base.py edits. First nano edit truncated the file (lost TEMPLATES, DATABASES, i18n, static/media, DEFAULT_AUTO_FIELD). Caught by diff-vs-HEAD. Recovered from git HEAD, re-applied the 3-line edit via a full-file heredoc. Final diff: exactly 3 added lines, zero deletions.

4.5 — Fresh DB. docker compose down -v (volume wiped), up -d. ess_web crash-looped: ValueError: Dependency on app with no migrations: core.

4.6 — Migrations + verify + commit.

makemigrations core (one-shot container) → 0001_initial.py (Site + User).

migrate applied clean, order: contenttypes → auth → core → admin → sessions, all OK.

chown the root-owned migration file → itsupport:itsupport.

ess_web recovered to healthy on next restart.

Staged 7 files + base.py, committed acb8c66, deleted the .pre-c2-user recovery backup.

Verification (all green)
manage.py check → no issues (0 silenced)

showmigrations core → [X] 0001_initial; auth all 12 [X]

/health/ → 200, body {"status": "ok", "app": "ess"}

/admin/login/ → 200

docker compose ps → db healthy / web healthy / nginx Up

git status → working tree clean

Lessons carried forward
Step 2 skeleton dirs are namespace packages — startapp will refuse; populate by hand, do not delete frozen artifacts.

AUTH_USER_MODEL change must be immediately followed by makemigrations <app>, or every migrate (including container boot-migrate) fails with the lazy-reference error.

Full-file heredoc overwrite is safer than multi-insert nano for settings files — one mistaken save can silently truncate ~40 lines.

Container-generated files are root-owned; chown before git add.

Compose crash-loop + health poll: the app recovers on its own next restart once migrations exist — the health-wait loop is the right tool, not a rebuild.

Next Step
Step 5 — Build Plan C3 (not started, awaiting your go-ahead).

Continues the Foundation phase (C1–C5).

Scope to be confirmed with you first (one paragraph, per working rules) before sub-step 5.1 begins — likely next settings-layer hardening, DRF baseline, or the next Core model tables (Department / Designation / Role scaffolding), depending on the C3 line in the frozen 32-step plan.

Will follow the same protocol: one sub-step at a time, verify command each sub-step, fresh-DB decision flagged explicitly if a migration-affecting change lands, commit as c3-....

Say the word and I'll open Step 5 with the C3 scope to confirm + sub-step 5.1 only.
