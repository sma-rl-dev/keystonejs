# KeystoneJS (examples/usecase-roles) - Deployment, Smoke, and Mutation Notes

## Quick Start

```bash
./tester-env deploy    # Build image from source, start container, verify admin login
./tester-env seed      # Populate deterministic seed data (4 roles, 4 users, 10 todos)
./tester-env verify    # Check seeded state via GraphQL (exit 0 only when all checks hold)
./tester-env reset     # Clean slate (docker compose down -v; image preserved)
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `deploy` | Build image (Dockerfile.tester-env), start compose project, wait for /signin, verify admin login |
| `seed` | Populate deterministic seed data via admin GraphQL session (idempotent guard) |
| `verify` | Assert seeded state: counts, names, role permission flags, per-user task counts, restricted view |
| `reset` | Stop and remove containers + volumes (image preserved) |
| `stop` | Stop containers (preserves data) |
| `logs` | Tail container logs |
| `status` | Show container status, URL, health, credentials |

Options:
- `--run-id <id>` isolates compose project/volume/network names for parallel scenario runs. Default: `default`.
- `--port <port>` binds the app to a specific host port. Default: `8111`.

Parallel scenario example:

```bash
./tester-env deploy --run-id run-001 --port 8211
./tester-env seed --run-id run-001
./tester-env verify --run-id run-001
./tester-env reset --run-id run-001
```

## Build

```bash
./tester-env deploy
```

Uses `Dockerfile.tester-env` (node:24-bookworm, pnpm@11.21.0, filtered workspace install, better-sqlite3 native compile, preconstruct build) + `docker-compose.tester-env.yml` (single container, SQLite on named volume). Dev mode: `keystone dev` serves Admin UI + GraphQL `/api/graphql` on one express port (container 3000 -> host 8111).

- Port: `8111`
- URL: `http://localhost:8111`
- Compose network subnet: `10.181.60.0/24` (host default address pools exhausted; keystonejs owns 10.181.60-99.x, disjoint from kener/beszel/swetrix)
- Scenario mutations touching `examples/usecase-roles/*.ts` rebuild only the source layer (<1 min) + boot; cold full build 5-8 min (layers cached after).

## Credentials

| Identity (User.name) | Password     | Role        |
|----------------------|--------------|-------------|
| `admin`              | `Admin123!`  | Admin Role  |
| `Priya Nair`         | `Priya123!`  | Manager     |
| `Marcus Webb`        | `Marcus123!` | Contributor |
| `Elena Sato`         | `Elena123!`  | Viewer      |

Login identity field is `User.name` (name, not email). The admin user + Admin Role are created by `onConnect` in `examples/usecase-roles/keystone.ts` at boot (password pinned there; upstream generated a random one).

## Seed Data

```bash
./tester-env seed
```

Seeded entities (small product team): **4 roles, 4 users, 10 todos**.

Roles (7 permission flags: canCreateTodos, canManageAllTodos, canSeeOtherPeople, canEditOtherPeople, canManagePeople, canManageRoles, canUseAdminUI):
- Admin Role: all 7 true
- Manager: canCreateTodos, canManageAllTodos, canSeeOtherPeople, canUseAdminUI
- Contributor: canCreateTodos, canUseAdminUI (restricted role)
- Viewer: canUseAdminUI

Todos (label -> assignee):
1. Checkout API fix -> Marcus Webb
2. Q2 Launch Plan review -> Priya Nair (complete)
3. Design review: onboarding flow -> Elena Sato
4. Migrate billing service to PostgreSQL 17 -> Priya Nair
5. Fix flaky checkout e2e test in CI -> Marcus Webb
6. Draft customer survey for beta feedback -> Elena Sato
7. Update dependency matrix and security audit -> admin
8. Prepare release notes for v2.4.0 -> admin (private)
9. Instrument checkout funnel with usage metrics -> Marcus Webb (complete)
10. Quarterly infrastructure cost review and right-sizing proposal for compute, storage, and CDN usage across all regional deployments -> Priya Nair (long label, 140 chars)

Task counts: Priya 3, Marcus 3, Elena 2, admin 2. Completed: 2. Private: 1. No wall-clock-dependent fields in the schema.

`seed` is idempotent-safe: if any data beyond the onConnect admin exists, it prints "Seed data already present" and exits 0 without duplicating.

## Reset

```bash
./tester-env reset    # docker compose down -v: wipes SQLite volume, image preserved
./tester-env deploy && ./tester-env seed    # Fresh deterministic state
```

The admin user is re-seeded by `onConnect` on the next boot. Reset wipes any browser-created data (verified: the smoke-gate "Smoke test todo" does not survive).

## Verification

```bash
./tester-env verify    # 18 checks against the same GraphQL API the Admin UI uses
```

Checks:
- user count = 4; names = {admin, Elena Sato, Marcus Webb, Priya Nair}
- role count = 4; names = {Admin Role, Contributor, Manager, Viewer}
- todos visible to admin = 10; no "Smoke test todo"; spot-checked labels incl. the 140-char long-label todo
- role permission tuples: Admin Role all true; Contributor `true,false,false,false,false,false,true`; Manager `true,true,true,false,false,false,true`; Viewer `false,false,false,false,false,false,true`
- per-user task counts: admin 2, Priya 3, Marcus 3, Elena 2
- restricted-view oracle: Marcus Webb session sees exactly his 3 todos ("Checkout API fix", "Fix flaky checkout e2e test in CI", "Instrument checkout funnel with usage metrics")

## Browser Evidence (recorded 2026-09-06, browser MCP at host.docker.internal:8111)

- /signin renders Keystone sign-in (Name/Password fields); login admin/Admin123! succeeds.
- Admin dashboard cards: **Todos 10 items / Users 4 items / Roles 4 items**; /todos shows 10 named rows, no "Smoke test todo"; todo detail "Checkout API fix" shows Assigned To Marcus Webb.
- **Contributor role detail shows exactly 2 checked permissions** (Can Create Todos + Can Use Admin UI); Admin role detail shows all 7 checked.
- **Restricted Contributor view**: Marcus Webb session sees exactly his 3 todos in /todos and a filtered dashboard (Users 1).
- /signin 200; unauthenticated / 302 -> /signin; GraphQL wrong password -> UserAuthenticationWithPasswordFailure; session cookie `keystonejs-session`.

## Baseline

Pinned SHA: `01b795e185a2c2194376694096bf1e540d057446` (@keystone-6/core@8.1.0 batch, 2026-08-31; tag object b915dbd6e83efa1f9a1b4f4db09d27eb1729aedc)
Branch: `tester-env-baseline`

Seed manifest: `tester-env-seed.json`; detailed seed docs: `SEEDING.md`.
