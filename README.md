ESS Enterprise Portal — README.md (Linux Mint Build)
Here's the README.md for the project root, adapted for Linux Mint first (instead of Win11-first). Save this as README.md in ~/projects/ess/.

markdown
# ESS Enterprise Portal

> **Employee Self-Service, Simplified**

Version: 3.0 (Phase 1)
Status: 🚧 In Development — Step 9 (Build Plan) Approved → Coding Started
Target OS (primary): **Linux Mint**
Backend: Django 5.x + DRF
Database: PostgreSQL 16 (Docker)
Frontend: Django Templates + Bootstrap 5 + HTMX + Alpine.js
License: Proprietary — © 2026 Azeem Ahmed. All rights reserved.

---

## 📌 What This Project Is

A modular, offline-first **Employee Self-Service (ESS) Enterprise Portal** built for a
multi-site organization (~250–300 users across HO, Factory, WH, Lab).

**Core philosophy:**
> Build the machine first. Then plug in modules one by one.

The "machine" = Core engine + Admin Portal.
First module = Profile.
Future modules (Leave, Attendance, Payroll, etc.) are added via Admin UI — **no code change required**.

---

## 🎯 Phase 1 Scope (Locked)

✅ **In scope:**
- Core engine (auth, RBAC, audit, licensing, module registry, theming, form builder, workflow)
- Admin Portal (22 screens)
- Profile module (9 screens)
- English + Urdu (full RTL toggle)
- Offline-first licensing (Trial / Monthly / Permanent)
- Secret Super Admin console (`/sys-console-x9`, zero trace)

❌ **Out of scope (Phase 2):**
- Leave, Attendance, Payroll, Company/Support modules
- Mobile app, Cloud sync, Biometric/GPS
- Email/SMS notifications, 2FA, Dark mode

---

## 🐧 Linux Mint Build Target (Primary)

We are building **Linux Mint first**, then portability to Win11 and Cloud later.

| Item | Value |
|------|-------|
| Dev OS | Linux Mint 21.x / 22.x (Ubuntu 22.04 base) |
| Python | 3.12 |
| Docker | Docker Engine + Docker Compose v2 |
| Editor | VSCode |
| Project root | `~/projects/ess` |
| Host disk encryption | LUKS (recommended for at-rest media) |

> Win11 parity is preserved via Docker. Nothing in the code depends on the host OS.

---

## 📁 Folder Structure
~/projects/ess
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
├── docs/ ← all design docs (Steps 1–9 frozen)
│ ├── 00-FINAL-HANDOUT.md
│ ├── 01-project-charter.md
│ ├── 02-requirements.md
│ ├── 03-data-model.md
│ ├── 04-rbac-matrix.md
│ ├── 05-super-admin-spec.md
│ ├── 06-module-registry-spec.md
│ ├── 07-theming-formbuilder-workflow.md
│ ├── 08-licensing-engine-spec.md
│ ├── 09-build-plan.md
│ └── 99-phase2-backlog.md
├── config/
│ ├── settings/{base,dev,prod}.py
│ ├── urls.py
│ └── wsgi.py
├── core/
│ ├── auth/ rbac/ sites/ theming/
│ ├── forms_engine/ workflow/ licensing/
│ ├── module_registry/ audit/ i18n/ notifications/
├── modules/
│ ├── admin_portal/ (Phase 1)
│ ├── profile/ (Phase 1)
│ └── leave/ attendance/ payroll/ company_support/ (Phase 2 stubs)
├── static/ templates/ media/ backups/ logs/
└── locale/{en,ur}/

text

**Strict module rule:** each `modules/<name>/` contains ONLY:
`models/`, `views/`, `templates/`, `theme.json`, `permissions.py`,
`module_config.py`, `urls.py`, `forms_engine_hooks.py`.
**No cross-module imports.**

---

## 🚀 Prerequisites (Linux Mint)

Install these once on the host:

```bash
# System packages
sudo apt update
sudo apt install -y python3.12 python3.12-venv python3-pip git curl \
                    build-essential libpq-dev

# Docker Engine + Compose plugin
sudo apt install -y docker.io docker-compose-plugin
sudo usermod -aG docker $USER   # log out & back in after this

# Verify
docker --version
docker compose version
python3.12 --version
git --version
⚙️ First-Time Setup
bash
# 1. Clone / create project
cd ~/projects
git clone git@github.com:<you>/ess-portal.git ess
cd ess

# 2. Create env file from template
cp .env.example .env
# → edit .env: set DJANGO_SECRET_KEY, POSTGRES_PASSWORD, etc.

# 3. Build & start containers
docker compose build
docker compose up -d

# 4. Run first migrations
docker compose exec web python manage.py migrate

# 5. Create Super Admin (one-time)
#    Opens the secret init route: /sys-init-x9
docker compose exec web python manage.py createsuperuser
App will be available at: http://localhost:8000

🧱 Tech Stack (Locked)
Layer	Choice
Backend	Django 5.x + Django REST Framework
Database	PostgreSQL 16 (Docker container)
Frontend	Django Templates + Bootstrap 5 + HTMX + Alpine.js
i18n	Django i18n — English native + Urdu full toggle (RTL)
Auth	Django auth + custom RBAC
Workflow	Custom reusable approval engine
Containers	Docker Compose (web, db, nginx)
Version control	Git + private GitHub (ess-portal)
🔐 Security & Licensing (Highlights)
Passwords: hybrid AES-256; decryptable only via Super Admin secret URL

Session timeout: 15 min (with 60s warning modal)

Lockout: 3 failed attempts → Admin unlock

Max concurrent sessions: 2

Super Admin: reachable only at /sys-console-x9; zero trace in DB/UI/logs (only /var/log/ess-su.enc, AES-256, root SSH)

License types: Trial 7d (3 phones) / Monthly 30d (2 emails) / Permanent 365d (phone+email pair, renewable)

Offline-first: local signed license.lic (RSA-verified at startup)

🧪 Testing
bash
# Unit + integration
docker compose exec web python manage.py test

# Coverage (Phase 1 targets: 70% core, 50% modules)
docker compose exec web coverage run manage.py test
docker compose exec web coverage report
🗺️ Build Roadmap (Step 9 — 32 Coding Steps)
Phase	Steps	Description
Foundation	C1–C5	Docker, settings, PostgreSQL, first migration, base templates
Core engine	C6–C14	Auth, RBAC, audit, module registry, theming, form builder, workflow, licensing
Admin Portal	C15–C24	All 22 admin screens
Profile module	C25–C30	All 9 profile screens
Polish	C31–C32	i18n pass, tests, docs, v0.1.0 tag
Current status: ✅ Step 9 approved — starting at C1 (Docker + skeleton).

📚 Documentation
All frozen design docs live in docs/:

00-FINAL-HANDOUT.md — consolidated Steps 1–8

09-build-plan.md — the 32 coding steps (current reference)

User/Admin/Deployment/Licensing guides are produced in C31–C32.

📝 License
Proprietary. © 2026 Azeem Ahmed. No use, copy, or distribution without written permission.
License is non-transferable. No warranty (personal project).

👤 Author
Sole developer: Azeem Ahmed
Project codename: ess
Repository: private GitHub ess-portal

text

---

## ✅ Step 1 of our build is done

You now have the **README.md** for the Linux Mint build. Nothing else has been created yet — I'm respecting the *"one step at a time"* rule.

**Next step (say "go" when ready):**
> **Step 2 — Create the actual project skeleton on disk** (`~/projects/ess/` folder tree, `.gitignore`, `.env.example`, empty `docs/` placeholders) — still *no code*, just structure, so we can verify the layout before touching Docker or Django.

Shall I proceed to Step 2?

