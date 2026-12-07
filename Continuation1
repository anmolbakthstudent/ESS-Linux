ESS Enterprise Portal — Continuation File
Purpose: Copy-paste this entire document into a new chat when the current one hits its limit. It gives the assistant full context to resume from exactly where we stopped.

📋 SECTION 1 — PROJECT IDENTITY
Field	Value
Project name	ESS Enterprise Portal
Codename	ess
Tagline	"Employee Self-Service, Simplified"
Author / Sole developer	Azeem Ahmed
License	Proprietary — © 2026 Azeem Ahmed. Non-transferable. No warranty.
Repo	Private GitHub ess-portal (not yet connected to remote)
Version target	v0.1.0 (Phase 1 complete)
Current spec version	3.0 FINAL — Steps 1–8 FROZEN
📋 SECTION 2 — PROJECT SUMMARY
A modular, offline-first Employee Self-Service web portal for a multi-site organization (~250–300 users across HO, Factory, WH, Lab).

Core philosophy: "Build the machine first. Then plug in modules one by one."

The "machine" = Core engine + Admin Portal. First module = Profile. Future modules (Leave, Attendance, Payroll, etc.) plugged in via Admin UI — no code change required.

Tech Stack (Locked)
Layer	Choice
Backend	Django 5.x + Django REST Framework
Database	PostgreSQL 16 (Docker)
Frontend	Django Templates + Bootstrap 5 + HTMX + Alpine.js
i18n	Django i18n — English native + Urdu full toggle (RTL)
Auth	Django auth + custom RBAC
Workflow	Custom reusable approval engine
Containers	Docker Compose (web, db, nginx)
Dev OS	Linux Mint (primary) → Win11 → Cloud
Python	3.12
Project root	~/projects/ess
Git	main branch, private GitHub ess-portal
Phase 1 Scope (Locked)
✅ Core engine + Admin Portal (22 screens) + Profile module (9 screens) + EN/UR i18n + offline-first licensing + Secret Super Admin console.

❌ Out of scope (Phase 2): Leave, Attendance, Payroll, Company/Support, Mobile, Cloud sync, Biometric/GPS, Email/SMS, 2FA, Dark mode.

Key Architecture Rules
Multi-site: HO, FAC, WH, LAB — site_id on every business table

RBAC: 7 system roles (SU, Admin, HOD, Sr.Mgr, Mgr, Sup, Emp) + custom; per-site scoping

Super Admin: secret URL /sys-console-x9, zero trace in DB/UI/logs (only /var/log/ess-su.enc, AES-256, root SSH)

Passwords: hybrid AES-256; decryptable only via SU secret URL

Sessions: 15-min timeout, 60s warning modal, max 2 concurrent, 3-attempt lockout

Licensing: Trial 7d (3 phones) / Monthly 30d (2 emails) / Permanent 365d (phone+email pair, renewable) — offline-first, RSA-signed license.lic

Module isolation: each modules/<name>/ contains ONLY models/, views/, templates/, theme.json, permissions.py, module_config.py, urls.py, forms_engine_hooks.py. No cross-module imports.

Soft delete only — no hard deletes ever

File limits: 5 MB max, PDF/JPG/PNG, max 10 docs per employee

📋 SECTION 3 — PROGRESS SO FAR
✅ Step 1 — README.md (COMPLETE)
Root README.md created — 176 lines, 5194 bytes. Covers project identity, philosophy, Phase 1 scope, folder structure, tech stack, security, licensing, build roadmap, author = Azeem Ahmed.

⚠️ Important lesson learned: Long heredoc pastes into the terminal fail repeatedly (corrupt mid-line, truncate, get stuck in > continuation mode). Always use nano README.md (or any editor) for files > ~15 lines. Never use large heredoc blocks.

✅ Step 2 — Project Skeleton (COMPLETE — commit 9ea1011)
33 directories, 17 files committed, 300 insertions.

Sub-steps all verified:

Sub-step	What was done
2.1	Created full folder tree (33 dirs) matching frozen spec
2.2	Verified with tree -L 3 -a -I '.git' → 33 dirs, 0 files ✅
2.3	Created .gitignore (457 bytes) + 3 .gitkeep files
2.4	Created .env.example (1103 bytes, 28 variables)
2.5	Created 11 docs/ placeholder stubs
2.6	Created README.md (176 lines) — via nano, not heredoc
2.7	Full layout verified — all counts matched
2.8	Git init on main + first commit 9ea1011 — working tree clean ✅
⚠️ Issue resolved in 2.8: media/.gitkeep and backups/.gitkeep were being ignored by .gitignore rules media/ and backups/. Fix: git add -f backups/.gitkeep media/.gitkeep. Both now tracked. Remember this if .gitignore is ever recreated — needs proper !media/.gitkeep ordering OR git add -f.

Current Disk State
text
~/projects/ess/                    (branch: main, commit: 9ea1011)
├── .env.example                   (1103 bytes)
├── .gitignore                     (457 bytes)
├── README.md                      (5194 bytes, 176 lines)
├── backups/.gitkeep
├── logs/.gitkeep
├── media/.gitkeep
├── docs/                          (11 .md placeholders, 67–85 bytes each)
│   ├── 00-FINAL-HANDOUT.md
│   ├── 01-project-charter.md
│   ├── 02-requirements.md
│   ├── 03-data-model.md
│   ├── 04-rbac-matrix.md
│   ├── 05-super-admin-spec.md
│   ├── 06-module-registry-spec.md
│   ├── 07-theming-formbuilder-workflow.md
│   ├── 08-licensing-engine-spec.md
│   ├── 09-build-plan.md
│   └── 99-phase2-backlog.md
├── config/settings/               (empty)
├── core/                          (11 empty subdirs: audit, auth, forms_engine, i18n, licensing, module_registry, notifications, rbac, sites, theming, workflow)
├── modules/                       (6 empty subdirs: admin_portal, attendance, company_support, leave, payroll, profile)
├── static/                        (empty)
├── templates/                     (empty)
└── locale/{en,ur}/LC_MESSAGES/    (empty)
Nothing runs yet. No Docker, no Django, no Python files. Structure only, committed.

📋 SECTION 4 — FROZEN SPEC REFERENCE (Critical Details)
Data Model — 25 tables
Core (18): site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme + form_definition, workflow_definition, backup_record

Profile (7): employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

Seed data: Sites = HO, FAC, WH, LAB. Roles = super_admin, admin, hod, sr_manager, manager, supervisor, employee.

RBAC — Key Permissions Format
module.action — e.g. profile.view_team, admin.users.create, admin.license.manage

Standard actions: view_self, view_team, view_site, view_all, create, edit_own, edit_team, edit_all, accept, approve, reject, delete, export, import, configure

Super Admin Spec
Reachable only via secret URL /sys-console-x9 (no menu, no trace)

Init one-time URL /sys-init-x9 creates first SU + Admin + Permanent license

Zero trace in DB, UI, audit logs, notifications

Only trace: /var/log/ess-su.enc (AES-256 encrypted, root SSH only)

Powers: unlock accounts, unburn license identifiers, change pair, extend license, impersonate, view passwords, toggle online/offline, system health

Always works even when system fully locked

CLI tool ess_license.py provides same powers via terminal

Module Registry
module_config.py declares: NAME, VERSION, MENU_POSITION, PERMISSIONS, DEFAULT_THEME, TABLES

States: not_installed → installed → enabled ↔ disabled
Uninstall preserves data. Startup scan + manual "Scan" button.

Theme Engine
Per-module theme.json with: primary_color, secondary_color, background_color, text_color, font_family, font_size, logo_path, sidebar_style, layout, border_radius, button_style

Admin edits per-module only. Live preview. Reset to default. Global fallback.

Form Builder
18 field types: text, textarea, number, decimal, date, time, datetime, dropdown, multi_select, radio, checkbox, file, image, email, phone, cnic, iban, section_break

Per field: label/placeholder/help EN+UR, required, validation, conditional
Per form: drag-drop, preview, version history, rollback

Workflow Engine
steps_json:

json
{"steps": [
  {"order": 1, "role": "supervisor", "action": "accept", "escalation_days": 2},
  {"order": 2, "role": "manager", "action": "approve", "escalation_days": 3},
  {"order": 3, "role": "hod", "action": "approve", "skip_if": "days < 2"}
]}
Reusable across modules, per-module per-site chains, delegation + escalation supported.

Licensing Engine
text
not_activated → active → expired → locked (SU unlock only)
Trial: 7d, 3 different phones (each used once, burned at activation)

Monthly: 30d, 2 different emails (each used once, burned at activation)

Permanent: 365d, phone+email pair (locked to installation, renewable with SAME pair)

Offline-first: local RSA-signed license.lic (verified at startup)

SU toggle: can switch to online mode (cloud phase)

📋 SECTION 5 — BUILD ROADMAP (32 coding steps)
Phase	Steps	Description
Foundation	C1–C5	Docker, settings, PostgreSQL, first migration, base templates
Core engine	C6–C14	Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing
Admin Portal	C15–C24	All 22 admin screens
Profile module	C25–C30	All 9 profile screens
Polish	C31–C32	i18n pass, tests, docs, v0.1.0 tag
⏳ Current position: Step 3 = Build Plan C1 — Docker + Django skeleton
Next sub-step to execute: 3.1 — Verify Docker installation

The plan for Step 3 (C1) is:

3.1 Verify Docker installed + itsupport user can run docker without sudo

3.2 Create requirements.txt

3.3 Create Dockerfile

3.4 Create docker-compose.yml (web + db + nginx)

3.5 Create config/settings/{base,dev,prod}.py stubs

3.6 Create manage.py stub

3.7 Copy .env.example → .env + fill real values

3.8 docker compose build + docker compose up -d

3.9 Verify Django "hello" responds at http://localhost:8000

3.10 Commit as c1-docker-skeleton

📋 SECTION 6 — COMMUNICATION RULES (User preferences)
One step at a time — User replies after each sub-step before moving on. No bundling.

Wait for confirmation — Do not proceed to next sub-step automatically.

Short outputs — Provide only the current sub-step, not the whole plan.

Verification commands — Always include a verify command for the user to paste output back.

nano not heredoc — For any file > ~15 lines, use nano, not cat <<EOF.

No emojis in shell heredocs — they can break pastes. Plain ASCII only.

Diagnose failures first — If a step fails, stop and diagnose before retrying.

Small summary + full summary — User asked for "short summary of project+step1, full summary of step2" format. Keep that pattern.

📋 SECTION 7 — ENVIRONMENT DETAILS (User's actual system)
Item	Value
OS	Linux Mint (Ubuntu 22.04-based)
User	itsupport
Home	/home/itsupport
Project root	/home/itsupport/projects/ess
Git version	2.43.0
Git author	Azeem Ahmed (email to be set)
Git branch	main
Git remote	NOT YET CONNECTED (private GitHub ess-portal to be added in C1)
Docker	NOT YET VERIFIED — this is the next step (3.1)
Python	3.12 (to be verified in 3.1)
Editor	VSCode (nano available for terminal edits)
📋 SECTION 8 — HOW TO USE THIS FILE IN A NEW CHAT
Open a new chat with the assistant.

Paste this entire document as the first message.

Add one line at the end:

text
"Above is the continuation context for the ESS Enterprise Portal project.
We are at Step 3 (Build Plan C1) — Docker + Django skeleton.
We finished 3.0 (skeleton committed at 9ea1011).
Please proceed with sub-step 3.1 only — verify Docker installation.
One step at a time, wait for my confirmation before moving on."
The assistant will resume exactly from Step 3.1 — Verify Docker installation.

📋 SECTION 9 — THE IMMEDIATE NEXT COMMAND (for the new chat)
Sub-step 3.1 — Verify Docker is installed and itsupport user can run docker without sudo

The command block the new chat should give you:

bash
echo "=== Docker version ==="
docker --version
echo ""
echo "=== Docker Compose version ==="
docker compose version
echo ""
echo "=== Can itsupport run docker without sudo? ==="
docker ps 2>&1
echo ""
echo "=== Docker daemon status ==="
systemctl is-active docker
echo ""
echo "=== Is itsupport in docker group? ==="
groups | grep docker
echo ""
echo "=== Python version ==="
python3 --version
python3.12 --version 2>&1
Paste that output into the new chat — the assistant will diagnose and proceed to 3.2 accordingly.

✅ END OF CONTINUATION FILE
Save this as: docs/CONTINUATION.md in your project (for your own reference).

When pasting to new chat: copy everything from Section 1 through Section 9, plus the closing instruction line from Section 8.
