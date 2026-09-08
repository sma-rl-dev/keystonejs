# keystonejs — Seed & Reset Documentation (DEPLOY-SMA seed source)

App: KeystoneJS `@keystone-6/core` 8.1.0, upstream example `examples/usecase-roles`
(commit 01b795e185a2c2194376694096bf1e540d057446), dev mode, single express port.
URL: http://localhost:8111 (Admin UI at `/`, GraphQL at `/api/graphql`).
Session cookie: `keystonejs-session`. Identity field: `User.name` (login is by
name, not email).

## Commands

```bash
./tester-env reset    # docker compose down -v (wipes DB volume; image preserved)
./tester-env deploy   # build from source, start, wait for /signin, verify admin login
./tester-env seed     # deterministic dataset via admin GraphQL session
./tester-env verify   # exit 0 only when all seeded-state checks hold
```

Full deterministic recreate: `./tester-env reset && ./tester-env deploy && ./tester-env seed`

## Credentials

| Identity (User.name) | Password   | Role        |
|----------------------|------------|-------------|
| `admin`              | `Admin123!`| Admin Role  |
| `Priya Nair`         | `Priya123!`| Manager     |
| `Marcus Webb`        | `Marcus123!`| Contributor |
| `Elena Sato`         | `Elena123!`| Viewer      |

The admin user + Admin Role are created by `onConnect` in
`examples/usecase-roles/keystone.ts` at boot (password pinned there; upstream
generated a random one). The other three users and roles are created by
`./tester-env seed`.

## Seeded entities (stable counts/names)

Roles (7 permission checkboxes: canCreateTodos, canManageAllTodos,
canSeeOtherPeople, canEditOtherPeople, canManagePeople, canManageRoles,
canUseAdminUI):

| Role        | Flags true                                        |
|-------------|---------------------------------------------------|
| Admin Role  | all 7                                             |
| Manager     | canCreateTodos, canManageAllTodos, canSeeOtherPeople, canUseAdminUI |
| Contributor | canCreateTodos, canUseAdminUI                     |
| Viewer      | canUseAdminUI                                     |

Counts: **4 roles, 4 users, 10 todos**.

Todos (label → assignee; extras):

1. Checkout API fix → Marcus Webb
2. Q2 Launch Plan review → Priya Nair (complete)
3. Design review: onboarding flow → Elena Sato
4. Migrate billing service to PostgreSQL 17 → Priya Nair
5. Fix flaky checkout e2e test in CI → Marcus Webb
6. Draft customer survey for beta feedback → Elena Sato
7. Update dependency matrix and security audit → admin
8. Prepare release notes for v2.4.0 → admin (private)
9. Instrument checkout funnel with usage metrics → Marcus Webb (complete)
10. Quarterly infrastructure cost review and right-sizing proposal for compute,
    storage, and CDN usage across all regional deployments → Priya Nair (long
    label, 140 chars)

Task counts: Priya 3, Marcus 3, Elena 2, admin 2. Completed: 2. Private: 1.

Edge-case note: a truly unassigned todo is impossible through the API — the
schema's `assignedTo` create-hook force-assigns the creator when `assignedTo`
is omitted. Long-label / private / complete todos are the realistic edge cases.

Timestamps: the schema has no date fields; nothing time-dependent is seeded.

## Determinism

- Seed creates fixed names/passwords/flags/labels only; no random content.
- `seed` is idempotent-safe: if any data beyond the onConnect admin exists
  (`users > 1 || todos > 0`), it prints "Seed data already present" and exits 0
  without duplicating. Intended flow is reset → deploy → seed.
- Reset (`docker compose down -v`) wipes the SQLite volume, so the
  browser-created "Smoke test todo" from the smoke gate does not survive;
  `verify` asserts its absence.
- Proven: two full `reset && deploy && seed && verify` cycles both verified
  clean; re-running `seed` on the seeded DB exited 0 with no changes.

## Verify assertions (GraphQL, admin session unless noted)

- User count = 4; names = {admin, Elena Sato, Marcus Webb, Priya Nair}
- Role count = 4; names = {Admin Role, Contributor, Manager, Viewer}
- Todos visible to admin = 10; no "Smoke test todo"; spot-check labels present
  (incl. the 140-char long-label todo)
- Role permission-flag tuples: Admin Role all true; Contributor
  `true,false,false,false,false,false,true`; Manager
  `true,true,true,false,false,false,true`; Viewer
  `false,false,false,false,false,false,true`
- Per-user task counts: admin 2, Priya 3, Marcus 3, Elena 2
- Restricted-view oracle (Marcus Webb session): sees exactly his 3 todos
  ("Checkout API fix", "Fix flaky checkout e2e test in CI",
  "Instrument checkout funnel with usage metrics")

## Browser-visible assertion surface (for DEPLOY-SMA)

- `/` after login as admin shows the Todo list with 10 rows and columns label,
  isComplete, assignedTo (listView initialColumns).
- Users list shows 4 rows (name, role, tasks); Roles list shows 4 rows.
- Role item views render the 7 permission checkboxes with the distinct on/off
  combos above (permission-checkbox-oracle).
- Signed in as Marcus Webb, the Todo list shows exactly 3 rows — a
  browser-visible restricted-permission assertion.

Manifest: `tester-env-seed.json` (requirement ids: admin-user, contributor-role,
manager-role, viewer-role, assigned-todos, permission-checkbox-oracle,
todo-edge-cases, deterministic-counts).
