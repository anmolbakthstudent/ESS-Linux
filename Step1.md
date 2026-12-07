Step 1 — Create the Project Skeleton on Disk
No code yet. This step only creates the folder structure, .gitignore, .env.example, and placeholder docs so we can verify the layout before touching Docker or Django.

All commands are for Linux Mint, run in your terminal.

2.1 Create the root + folder tree
bash
# 1. Go to projects dir (create if missing)
mkdir -p ~/projects
cd ~/projects

# 2. Create the project root
mkdir -p ess
cd ess

# 3. Create the full folder tree
mkdir -p docs

mkdir -p config/settings

mkdir -p core/auth core/rbac core/sites core/theming \
         core/forms_engine core/workflow core/licensing \
         core/module_registry core/audit core/i18n core/notifications

mkdir -p modules/admin_portal modules/profile \
         modules/leave modules/attendance modules/payroll modules/company_support

mkdir -p static templates media backups logs
mkdir -p locale/en/LC_MESSAGES locale/ur/LC_MESSAGES

echo "✅ Folder tree created"
2.2 Verify the tree
bash
cd ~/projects/ess
tree -L 3 -a -I '.git'
Expected output (roughly):

text
.
├── backups/
├── config/
│   └── settings/
├── core/
│   ├── audit/
│   ├── auth/
│   ├── forms_engine/
│   ├── i18n/
│   ├── licensing/
│   ├── module_registry/
│   ├── notifications/
│   ├── rbac/
│   ├── sites/
│   ├── theming/
│   └── workflow/
├── docs/
├── locale/
│   ├── en/LC_MESSAGES/
│   └── ur/LC_MESSAGES/
├── logs/
├── media/
├── modules/
│   ├── admin_portal/
│   ├── attendance/
│   ├── company_support/
│   ├── leave/
│   ├── payroll/
│   └── profile/
├── static/
└── templates/
If tree isn't installed: sudo apt install -y tree.

2.3 Create .gitignore
bash
cat > .gitignore <<'EOF'
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
venv/
.venv/
env/
ENV/

# Django
*.log
local_settings.py
db.sqlite3
db.sqlite3-journal

# Env & secrets
.env
.env.*
!.env.example
*.pem
*.key

# Docker volumes / runtime
media/
backups/
logs/*
!logs/.gitkeep

# Static collected
staticfiles/

# IDE / OS
.vscode/
.idea/
*.swp
.DS_Store
Thumbs.db

# Coverage / tests
.coverage
htmlcov/
.pytest_cache/

# License runtime (never commit)
license.lic
*.lic
EOF

# keep the logs/ dir tracked but empty
touch logs/.gitkeep
touch media/.gitkeep
touch backups/.gitkeep

echo "✅ .gitignore + keep files created"
2.4 Create .env.example
bash
cat > .env.example <<'EOF'
# ─────────────────────────────────────────────
# ESS Enterprise Portal — Environment Template
# Copy to .env and fill real values. NEVER commit .env
# ─────────────────────────────────────────────

# Django
DJANGO_SECRET_KEY=change-me-to-a-long-random-string
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
DJANGO_SETTINGS_MODULE=config.settings.dev

# PostgreSQL (matches docker-compose service)
POSTGRES_DB=ess
POSTGRES_USER=ess_user
POSTGRES_PASSWORD=change-me-db-password
POSTGRES_HOST=db
POSTGRES_PORT=5432

# Super Admin (secret console)
SU_CONSOLE_PATH=/sys-console-x9
SU_INIT_PATH=/sys-init-x9
SU_AES_KEY_FILE=/root/.ess/su.key

# Licensing
LICENSE_FILE=/app/media/license.lic
LICENSE_RSA_PUBLIC_KEY=/app/config/license_pub.pem

# i18n
DEFAULT_LANGUAGE=en
ENABLE_URDU=True

# Sessions
SESSION_TIMEOUT_MINUTES=15
SESSION_MAX_CONCURRENT=2

# Media
MEDIA_MAX_FILE_MB=5
MEDIA_ALLOWED_EXT=pdf,jpg,jpeg,png
EOF

echo "✅ .env.example created"
.env itself is not created yet — we'll copy it in the Docker step (C1 of the build plan). This keeps secrets out until you're ready.

2.5 Create placeholder docs
Create the frozen design docs as empty stubs so docs/ matches the README. You can paste the real content from the Step 1–8 handout later.

bash
cd ~/projects/ess/docs

for f in 00-FINAL-HANDOUT.md \
         01-project-charter.md \
         02-requirements.md \
         03-data-model.md \
         04-rbac-matrix.md \
         05-super-admin-spec.md \
         06-module-registry-spec.md \
         07-theming-formbuilder-workflow.md \
         08-licensing-engine-spec.md \
         09-build-plan.md \
         99-phase2-backlog.md ; do
  if [ ! -f "$f" ]; then
    printf "# %s\n\n> Placeholder — paste frozen Step content here.\n" "${f%.md}" > "$f"
  fi
done

echo "✅ docs/ placeholders created"
ls -1
2.6 Create the README.md
Paste the README from Step 1 into the project root:

bash
cd ~/projects/ess
# Open in editor and paste the README content from Step 1
nano README.md
Or, if you prefer to write it directly:

bash
cat > README.md <<'EOF'
# ESS Enterprise Portal

> **Employee Self-Service, Simplified**

Version: 3.0 (Phase 1)
Status: 🚧 In Development — Step 9 (Build Plan) Approved → Coding Started
Target OS (primary): **Linux Mint**
Backend: Django 5.x + DRF
Database: PostgreSQL 16 (Docker)
Frontend: Django Templates + Bootstrap 5 + HTMX + Alpine.js
License: Proprietary — © 2026 [Your Name]. All rights reserved.

(See full README content from Step 1 — replace this stub.)
EOF
Recommended: paste the full README from Step 1 rather than this stub.

2.7 Sanity check — final layout
bash
cd ~/projects/ess
echo "=== Root files ==="
ls -la
echo
echo "=== Docs ==="
ls -1 docs/
echo
echo "=== Core ==="
ls -1 core/
echo
echo "=== Modules ==="
ls -1 modules/
echo
echo "=== Locale ==="
find locale -type d
You should see:

Root: README.md, .gitignore, .env.example, docs/, config/, core/, modules/, static/, templates/, media/, backups/, logs/, locale/

docs/: 11 .md files (00–09 + 99)

core/: 11 subfolders (auth, rbac, sites, theming, forms_engine, workflow, licensing, module_registry, audit, i18n, notifications)

modules/: 6 subfolders (admin_portal, profile, leave, attendance, payroll, company_support)

locale/: en/LC_MESSAGES, ur/LC_MESSAGES

2.8 (Optional) Initialize Git now
The design docs say Git + private GitHub ess-portal. You can init the repo now (commit later at C1):

bash
cd ~/projects/ess
git init -b main
git add .
git commit -m "chore: project skeleton (Step 2) — folders, gitignore, env template, docs stubs"
Do NOT add the GitHub remote yet — that happens at C1 when Docker + settings exist.

✅ Step 2 — Done
What you now have:

Full Linux Mint folder tree matching the frozen spec

.gitignore that protects secrets, media, logs, license files

.env.example template with every variable the build will need

11 placeholder docs ready for the frozen Step 1–8 content

README at root (paste full content from Step 1)

Nothing executable yet — no Docker, no Django, no code. Structure only. ✅

▶️ Next step (say "go" when ready)
Step 3 — Docker + Django skeleton (Build Plan C1)

Create docker-compose.yml (web + db + nginx)

Create requirements.txt (Django 5, DRF, psycopg, etc.)

Create Dockerfile

Create config/settings/{base,dev,prod}.py stubs

Create manage.py stub

docker compose build → docker compose up -d → verify "hello" from Django

First commit tagged c1-docker-skeleton

This is the first step that runs code. Want me to proceed?

