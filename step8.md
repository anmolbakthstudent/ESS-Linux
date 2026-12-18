OVERVIEW SUMMARY — ESS Enterprise Portal (as of HEAD de23fd7)
Position: Step 6 (C5) closed; C6 (Core Engine) in progress — C6.1, C6.2, C6.3, C6.4, C6.5 complete. C6.6 (audit wiring) is designed and confirmed pending your answers, no files written yet.

Item	Value
HEAD	de23fd7 — c6-login-lockout: 3-attempt lockout with 15-min window
Commits	21 total
Working tree	clean
Core tables	18 of 18 (C5 complete)
Migrations	0001–0013 all applied [X]
Core models	18 model files + __init__.py (18/18 exports)
Admin registrations	18 models
Stack	db healthy, web healthy, nginx Up
Routes	/ 200, /health/ 200, /admin/ 302, /login/ 200
No-drift probe	exit 0
Auth flow	live: login/logout, session lifecycle, timeout, concurrent limit, 3-attempt lockout
Audit wiring	not started — AuditLog rows = 0
DB users/sites	4 users + 2 sites, all soft-deleted (test artifacts), 4 UserSession rows (inactive)
Frozen-spec data model progress: Core 18/18 ✅ · Forms/workflow 0/3 · Profile 0/7 → 18 of 28 tables (spec's "25" figure is internally inconsistent with its own 18+3+7 breakdown).

Next: C6.6 (audit wiring) — 8 decisions proposed, two open questions (audit auth events only + lockout as action="update"; skip unknown-user audit). Then C6.7+ (module registry runtime, theming, form builder, workflow, licensing engine), then C15–C24 Admin Portal, C25–C30 Profile, C31–C32 polish.

FULL SUMMARY — everything completed
Steps 1–5 (C1–C4) — prior sessions, 11 commits, do not redo
Step	Scope	Commit(s)
1	README (176 L)	—
2	Project skeleton (33 dirs, 17 files, .gitignore, .env.example frozen, 11 docs stubs)	9ea1011
3 / C1	Docker + Django skeleton (requirements, Dockerfile, compose db+web+nginx, settings base/dev/prod, urls, wsgi, manage)	e619380
4 / C2	core app + custom User + Site, migration 0001, AUTH_USER_MODEL	acb8c66
5 / C3	RBAC + org: Department, Designation, Role, Permission, UserRole, RolePermission — 6 models + admin + migration 0002	8799993
6 / C4	base.html + 4 partials, static stubs, / route, collectstatic.sh	1de5029, fefaf03
C5 — core tables batch, 10 models, 10 commits
#	Model	Migration	Commit
1	Setting	0003	4786115
2	ModuleRegistry	0004	7acdf24
3	ModuleTheme	0005	0f97555
4	NotificationTemplate	0006	756311f
5	Notification	0007	25d5a7c
6	UserSession	0008	79c4a38
7	AuditLog	0009	ec6a1e1
8	License	0010	2eae575
9	LicenseBurnList	0011	7db72c2
10	LicensePermanentPair	0012	a5ea051
Patterns held: site-scoped PROTECT, soft-delete trio, conditional-unique active (Q(is_deleted=False)), index names ≤ 30 chars, to=settings.AUTH_USER_MODEL, admin SoftDeleteAdmin + raw_id_fields, 7-sub-step cycle (model → export → admin → makemigrations → inspect → migrate → \d verify → curl → stage 4 → commit).

C6 — Core Engine (this session), 5 C-steps, 5 commits
Sub-step	Scope	Files	Commit
C6.1	Auth settings constants (15-min timeout, 60 s warning, max 2 concurrent, 3-attempt lockout, LOGIN_* URLs)	config/settings/base.py +14	5234a62
C6.2	core/auth/ package marker	core/auth/__init__.py	bfde4fe
C6.3	Auth flow: EssLoginView/EssLogoutView, /login/ /logout/ URLs, login template, auth-aware nav	5 files	77b0c17
C6.4	Session lifecycle: user_logged_in/user_logged_out signals (create/end UserSession, max-2 concurrent → end oldest), SessionTimeoutMiddleware (sliding window, expiry → logout + 302), ready() wiring, middleware registration	4 files	a3550ae
C6.5	3-attempt lockout: User.failed_login_count + locked_until (migration 0013), EssAuthenticationForm (locked check), form_invalid records failures (existing users only, no extension during window), signal resets on success, ESS_LOGIN_LOCKOUT_MINUTES=15	6 files	de23fd7
C6 E2E proofs (live curl, cookie jars)
C6.3h: anonymous / 200 → /login/ 200 (CSRF 64) → bad creds 200+error → good creds 302 → / → authenticated home shows nav username + Logout form, no Login link → /logout/ POST 302 → /login/ → soft-deleted user blocked (200+error, not 302)

C6.4f-retry: login #1/#2/#3 → 302, UserSession rows 1/2/3, active count capped at 2 (oldest ended on 3rd login); set expires_at past → next request 302 to /login/?next=/, session row deleted, active drops to 1; cleanup soft-deleted sess2 + TEST2

C6.5h: wrong ×3 → count 1/2/3, locked_until set at attempt 3; correct password during lockout → 200 "Account locked" (not 302), counter stays 3; simulate expiry → correct password 302 → /, counter reset 0/NULL; lock1 soft-deleted

Lessons recorded this session (beyond Continuation6)
Em-dash in heredoc docstring → non-ASCII; ASCII-only grep exits 0 and fails the rule. Plain hyphen only. od -c confirms.

grep -c returning 0 exits 1 and breaks && chains — use ; between independent greps (re-confirmed twice; the "3d failure" and the "navbar-text 0" were both this artifact + a stale temp file, not app bugs).

__all__ missing trailing comma → implicit string concatenation, AST count wrong (17 vs 18). concatenated: none probe is the definitive check; always end entries with a comma.

git diff opens a pager (less) → (END) — press q; use git --no-pager diff in command blocks.

Bash history expansion (!) mangles double-quoted passwords in curl -d → set +H at top of block + single-quote password args.

Django default= fields have no DB-level column_default on PostgreSQL — existing rows get the value via the migration, new rows via ORM; normal.

Partial-unique constraints appear in pg_indexes / \d, not pg_constraint contype='u'.

FK conname truncation at 63 chars is a PostgreSQL display artifact, not a defect.

Full-file heredoc on existing files (user.py, views.py, signals.py) — the git --no-pager diff must be additive-only; that is the guard (C1 truncation lesson).

Gunicorn does not hot-reload URLconf/settings/ready() — docker compose restart web + health poll before live E2E.

Name-length discipline: uniq_license_permanent_pair_active (35) would E034 → shortened to uniq_license_perm_pair (22); uniq_license_burn_identifier is 28 (safe); audit index 25, license index 22, burn index 24.

C6.6 design (confirmed pending 2 answers — no files written)
Design: core/audit/__init__.py → core/audit/writer.py (record(action, module, site, actor=None, target_type="", target_id="", summary="", before=None, after=None, request=None)) → core/audit/receivers.py (user_logged_in/user_logged_out) → core/apps.py ready() imports it → EssLoginView.form_invalid calls record() for failed login (existing + unknown) and lockout trigger → restart + E2E → commit c6-audit-auth.

Recommended decisions: auth events only; unknown-user failure → actor=None, target_id=username; skip audit when site is None (same as C6.4 option a); lockout trigger as action="update" on user (after={"failed_login_count": n, "locked_until": iso}) — no new ACTION_CHOICES, no migration; failed-login/lockout audit fires from form_invalid (direct record() call), not a signal.

Open questions: (1) confirm auth-events-only + lockout-as-update (vs adding a lockout action choice + migration 0014); (2) confirm skipping unknown-user audit rows (no site to attribute; no "system" site exists).

Current DB state
4 users (smoke, sess1, sess2, lock1) — all soft-deleted; 2 sites (TEST, TEST2) — both soft-deleted; 4 UserSession rows (all inactive); 2 Django Session rows; 0 AuditLog rows. No hard deletes anywhere.

Stopping here
No file written for C6.6. Answer the two C6.6 design questions (or "all recommended") and I will issue C6.6b (core/audit/__init__.py), then continue one sub-step at a time per the working rules.

