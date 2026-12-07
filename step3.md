Step 3 (Build Plan C1) — Detailed Summary
Purpose of Step 3
Step 3 was the first step where the project went from "folders and files on disk" (Step 2) to "a running system." Goal: a Docker-based stack (web + db + nginx) running a minimal Django application, all containers healthy, committed to git. This is the foundation everything else (Steps 4–32) will build on.

What was built — file by file
1. requirements.txt (9 lines, 222 bytes)
Python dependencies pinned for reproducibility:

Django==5.1.4 — web framework

djangorestframework==3.15.2 — API layer (used heavily from C3 onward)

psycopg[binary]==3.2.3 — PostgreSQL driver (binary wheel = no compile on install)

gunicorn==23.0.0 — production WSGI server (used inside the container; Django's dev server is not used)

python-dotenv==1.0.1 — .env loader (used indirectly)

django-environ==0.11.2 — settings reader from env vars

2. Dockerfile (28 lines, 755 bytes)
The ess-web image:

Base: python:3.12-slim (matches host Python 3.12.3)

Env hygiene: PYTHONDONTWRITEBYTECODE, PYTHONUNBUFFERED, PIP_NO_CACHE_DIR, PIP_DISABLE_PIP_VERSION_CHECK

System deps: build-essential, libpq-dev, curl (curl needed for healthcheck)

WORKDIR /app, copy requirements.txt, pip install, then COPY . .

Non-root user essuser (UID 1000) → USER essuser

EXPOSE 8000

HEALTHCHECK on /health/ (20 s start period)

CMD: gunicorn, 3 workers, 60 s timeout, bind 0.0.0.0:8000

3. docker-compose.yml (69 lines, 1609 bytes)
Three services on a shared ess_net bridge network:

db — postgres:16-alpine

Env from .env: POSTGRES_DB/USER/PASSWORD

Named volume ess_pgdata → /var/lib/postgresql/data (persists across rebuilds)

Healthcheck: pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB} (10 s interval)

web — built from Dockerfile

Runs python manage.py migrate --noinput && gunicorn config.wsgi:application ... on startup

Binds .:/app (live code mount for dev), plus ./media and ./staticfiles

depends_on: db with condition: service_healthy (won't start until Postgres responds)

Healthcheck: curl -fsS http://localhost:8000/health/ (20 s start, 30 s interval)

nginx — nginx:1.27-alpine

Listens on host 8000:80 (the only externally exposed port; web/db stay internal)

Mounts config/nginx/ess.conf, ./staticfiles, ./media read-only

depends_on: web

4. config/nginx/ess.conf (31 lines, 622 bytes)
upstream ess_web { server web:8000; } — proxies to the compose service

/static/ and /media/ → aliased to /app/staticfiles/ and /app/media/, 7-day expiry

/ → proxy to ess_web with Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto headers

client_max_body_size 10M (headroom above the 5 MB file limit from spec)

5. config/settings/base.py (~70 lines, 2552 bytes)
Shared settings for dev + prod:

BASE_DIR, env = environ.Env(...), read_env(.env)

Reads DJANGO_SECRET_KEY, DJANGO_DEBUG, DJANGO_ALLOWED_HOSTS (prefixed, see issue #1)

INSTALLED_APPS: django.contrib.{admin, auth, contenttypes, sessions, messages, staticfiles} + rest_framework

MIDDLEWARE: standard stack + LocaleMiddleware (needed for i18n)

TEMPLATES with DIRS = [BASE_DIR / "templates"]

DATABASES → postgres driver, host default db (compose service name), port 5432, POSTGRES_* env

i18n: LANGUAGE_CODE = "en", LANGUAGES = [en, ur], LOCALE_PATHS = [BASE_DIR / "locale"]

USE_TZ = True, TIME_ZONE = "Asia/Karachi"

STATIC_ROOT = BASE_DIR/staticfiles, STATICFILES_DIRS = [BASE_DIR/static]

MEDIA_ROOT = BASE_DIR/media

6. config/settings/dev.py (14 lines, 370 bytes)
from .base import *

DEBUG = True, ALLOWED_HOSTS = ["*"] (dev only)

Console email backend

Logging to stdout at INFO level (so docker compose logs shows everything)

7. config/settings/prod.py (10 lines, 417 bytes)
from .base import *

DEBUG = False, ALLOWED_HOSTS from env (no default)

SECURE_CONTENT_TYPE_NOSNIFF, SECURE_BROWSER_XSS_FILTER, X_FRAME_OPTIONS = "DENY"

SESSION_COOKIE_SECURE, CSRF_COOKIE_SECURE = env-driven, default True

8. config/urls.py (11 lines, 319 bytes)
/admin/ — Django admin

/health/ — returns JsonResponse({"status": "ok", "app": "ess"}) — no DB access, so it works even before migrations complete. This is what the Docker HEALTHCHECK probes.

9. config/wsgi.py (6 lines, 211 bytes)
Standard WSGI entrypoint; DJANGO_SETTINGS_MODULE defaults to config.settings.dev.

10. manage.py (21 lines, 607 bytes, executable 100755)
Standard Django management script. Executable bit preserved in git — required for ./manage.py inside the container.

11. config/__init__.py (0 bytes)
Marks config as a Python package so config.settings.dev imports work.

.env (gitignored, not committed)
Created by cp .env.example .env then sed-replacing two lines

Real DJANGO_SECRET_KEY (50-char token_urlsafe) and POSTGRES_PASSWORD (24-char token_urlsafe)

Everything else inherits .env.example defaults (28 vars total, 38 lines)

.gitignore:19 catches it — confirmed not staged, not committed

What we verified (the sign-off)
Check	Command	Result
Django system check	manage.py check	System check identified no issues (0 silenced).
Migrations applied	manage.py showmigrations	all [X] — admin (3), auth (12), contenttypes (2), sessions (1)
Admin static present	ls /usr/local/.../admin/static/admin/	css, img, js
Admin login reachable	curl /admin/login/	200
Health endpoint	curl /health/	200 + correct JSON body
Container states	docker compose ps	db healthy, web healthy, nginx Up
nginx config	nginx -t	syntax ok, test successful
Web healthcheck spec	docker inspect .Config.Healthcheck	/health/, StartPeriod 20s
Working tree	git status --short	clean (post-commit)
Issues hit and how they were resolved
Issue 1 — .env.example ↔ base.py key mismatch
.env.example (written in Step 2.4) used DJANGO_SECRET_KEY, DJANGO_DEBUG, DJANGO_ALLOWED_HOSTS. base.py (written fresh in 3.5) read SECRET_KEY, DEBUG, ALLOWED_HOSTS — no DJANGO_ prefix. If we'd copied .env.example as-is, the app would have silently used defaults (dev-insecure-change-me, DEBUG=False) instead of the real env file.
Fix (Option X): patched the 3 lines in base.py with sed to read the prefixed names. .env.example (the frozen Step 2.4 artifact) left untouched.

Issue 2 — Docker created config/nginx/ess.conf as a directory
First docker compose up was called when config/nginx/ess.conf did not exist. Docker's bind mount, when the source doesn't exist, creates a directory at that path (root-owned, because Docker daemon is root). nginx then failed with not a directory: Are you trying to mount a directory onto a file.
Fix: sudo rm -rf config/nginx to clear the root-owned tree, recreate config/nginx/ as itsupport, nano ess.conf as a real file. Root cause: 3.4's compose referenced a config file that 3.4 never authored. Fixed by authoring it in 3.8b.

Issue 3 — web container stuck unhealthy (the main loop)
Multiple symptoms and multiple misleading fixes:

First, the Dockerfile healthcheck pointed at / (404), not /health/. Patched Dockerfile via sed (3.9a) — grep confirmed correct.

Rebuilt with docker compose up -d --build web (3.9b) — seemed to succeed.

Container still unhealthy, spec showing / + 40 s.

--force-recreate web — still old spec.

docker compose rm -sf web && docker compose up -d web — still old spec.

docker compose build --no-cache web (5 minutes, full rebuild) — succeeded, image ID 776e3be2…. Container still showed / + 40 s.

Diagnosed with docker inspect on both image and container: image's healthcheck was /health/ + 20 s (correct), container's was / + 40 s (stale). Since image ID matched, this is logically impossible unless Compose is injecting the healthcheck.

docker compose config revealed the truth: docker-compose.yml itself had a healthcheck: block for web with curl ... / + 40 s. This service-level block overrides the Dockerfile's HEALTHCHECK — Compose precedence rule. The compose file was authored in 3.4, when I copied the pattern from the Dockerfile's then-current state.

Fix: patched docker-compose.yml to /health/ + 20 s. First sed failed due to delimiter collision (| inside || exit 1); reran with # delimiter. Verified with grep. Recreated container with docker rm -f ess_web && docker compose up -d --no-deps web. Health turned "healthy" within 55 s.

Lesson learned: when a Docker healthcheck doesn't match what you think it should be, check both Dockerfile HEALTHCHECK and docker-compose.yml service healthcheck:. The latter wins.

Issue 4 — Stray config/settings/base.py.bak
Created as a backup during the 3.7 sed patch, never deleted. Showed up in git add -A --dry-run. Removed before commit. Not committed.

Issue 5 — sed delimiter collision
sed -i 's|...|...|' where the content contains || — sed cut the pattern at the first inner |. Reran with # as delimiter. Rule for future: if the content contains |, use # or @ as sed delimiter.

Build/process learnings applied
docker compose build | tail hides live progress — I used it in my initial 3.8 command. Build took ~15 min cold and the user had no visibility. Subsequent builds ran unpiped.

Never bundle conditional branches in a single command block — the user explicitly corrected me on this after the 3.8a message. All later sub-steps gave one command, one expected output, one verify.

Diagnose before retrying — after the third failed healthcheck fix, I stopped retrying and ran a 5-part inspection (A/B/C/D/E in 3.9 diagnostic) that revealed the compose override. That was the productive move.

--no-cache rebuild is the nuclear option — worth knowing, but it was not the fix this time; the compose override defeated it. The fix was reading docker compose config, which shows the resolved config — Compose's merged view, not the individual files.

Commit
Hash: e619380

Message: c1-docker-skeleton: Docker + Django skeleton, healthcheck verified

Files: 11 changed, 285 insertions, 0 deletions

Branch: main (on top of 9ea1011 from Step 2)

Post-commit git status --short: empty (clean tree)

manage.py mode in git: 100755 (executable preserved)

.env in git: no — correctly gitignored and absent from the commit

.bak in git: no — removed pre-commit

What Step 3 did NOT do (deliberately)
No custom User model — that's Step 4 (C2)

No core app registered in INSTALLED_APPS — core engine (audit, rbac, licensing, etc.) comes in C3+

No admin or modules apps — the app skeleton is deferred

No seed data (sites, roles) — deferred to core engine build

No authentication, RBAC, sessions, licensing — all deferred

No collectstatic yet — no custom static files to collect

No production compose override, no CI — deferred

Step 3 = pure plumbing. A Django skeleton boots, talks to Postgres, serves through nginx, and reports healthy. That's it, and that's correct for C1.

Status: ✅ Complete, clean tree, e619380 on main.

Stopping here. Reply "proceed Step 4" when ready, and I'll start with 4.1 only, after confirming Step 4's scope (likely: custom User model in core/auth/ + AUTH_USER_MODEL + first app migration) against the frozen 32-step plan.

