# Removing the `user` Role

| | |
|---|---|
| **Status** | 📝 Discussion / proposal — no code changed |
| **Scope** | Admin authentication, user management, API role checks |
| **Question** | Can the `user` role be removed, and is defaulting new accounts to `editor` safe? |
| **Short answer** | Safe for the current data, but defaulting to `editor` weakens least privilege |

---

## 1. Current state

### Database

```
admin:  2
editor: 1
user:   0
```

There are no accounts with `role = "user"`, so removing the role requires no
data migration **right now**.

### Account creation

Public registration is closed. `/api/auth/register` requires an authenticated
admin:

```ts
requireRole(payload, "admin");
```

Only admins can create accounts, and they currently choose the role in the
users form.

### Schema

`User.role` is a plain string, not a database enum:

```prisma
role String @default("user") // admin | editor | user
```

This matters: deleting the value from `prisma/schema.prisma` alone does not
enforce anything at the database level. The real restrictions live in Zod
validators, TypeScript types, middleware, UI options, and tests.

---

## 2. What an editor can actually do

### Allowed

- Access `/dashboard`
- Create and edit destinations, categories, venues, themes, experiences,
  articles, portfolios, and open positions
- Upload images
- Change publish status — including publishing content to the public site
- View inquiries and submissions (which contain PII)
- Update inquiry and submission status
- Edit venue/theme/portfolio galleries

### Not allowed

- Delete content
- Manage users
- Access admin-only endpoints such as user creation and content deletion

So `editor` is not a read-only role. Defaulting to it grants real publishing and
data-access rights immediately.

---

## 3. Is defaulting new users to `editor` safe?

**For this database:** yes, because there are no `user` accounts and only admins
can create accounts.

**For security posture:** it is a downgrade from the current model. Today:

- `user` = account exists but cannot enter the dashboard.
- `editor` = can enter the dashboard and publish content.

Removing `user` and defaulting to `editor` means every new account is
immediately a trusted content manager. That is fine for a small, vetted team but
risky if admins create accounts casually or if accounts are ever created by a
less-controlled process.

---

## 4. Recommended approaches

### Option A — require explicit role (recommended)

- Remove `user` from the role list.
- Keep only `admin` and `editor`.
- **No default role** on creation; the admin must choose.
- Best balance of simplicity and least privilege.

### Option B — default to `editor` with a clear warning

- Remove `user`.
- Default new accounts to `editor`.
- The create form should explicitly state:
  “This account can edit and publish content.”
- Acceptable if all accounts are trusted staff.

### Option C — replace `user` with a no-access role

- e.g. `viewer` or `inactive`.
- Keeps the “account exists but has no dashboard access” state.
- Useful if accounts are pre-created before access is granted.

**Recommendation:** Option A. It removes the unused role without silently
granting privileges.

---

## 5. Code impact if `user` is fully removed

`User.role` is a string, so no database enum migration is required. But the
following must change together:

| Area | File / place |
|---|---|
| Prisma default/comment | `prisma/schema.prisma` |
| Shared type | `src/types/index.ts` (`Role`) |
| Server validation | `src/utils/validators.ts` (`userRoleEnum`) |
| Client form validation | `src/utils/form-validators.ts` |
| User create/edit form | `src/app/(admin)/dashboard/users/[id]/page.tsx` |
| Users stat cards | `src/app/(admin)/dashboard/users/page.tsx` |
| Role filter and counts | `src/app/api/users/filters/route.ts`, users page |
| Seed docs | `docs/task.md`, README if mentioned |
| Security smoke test | role matrix currently includes `admin/editor/user` |

### Data considerations

- Current DB has no `user` rows — nothing to migrate.
- Other environments may have them. Check before deploying:
  ```sql
  SELECT role, count(*) FROM users GROUP BY role;
  ```
- Decide explicitly whether those accounts should be promoted to `editor` or
  deleted. Do not leave invalid role values in the table.

### Auth behavior

- `middleware.ts` already only allows `admin` and `editor` into `/dashboard`.
- `requireRole` in API routes uses string roles; removing `user` from validators
  prevents new values but does not retroactively change existing rows.
- Existing `user` JWTs are already denied dashboard access; after removal they
  should be migrated or deleted.

### Optional hardening

Because `role` is a free string, consider a database `CHECK` constraint or a
real Prisma enum after the role set is final. That prevents values like
`"superadmin"` or typos from entering the table through future scripts.

---

## 6. Suggested migration plan (when approved)

1. Confirm no production/staging accounts use `role = "user"`.
2. Decide the new default policy:
   - no default (role required), or
   - default `editor` with explicit UI warning.
3. Update Prisma schema default/comment.
4. Update `Role`, validators, forms, filters, stat cards, and tests.
5. Update seed/admin docs and the smoke-test role matrix.
6. Run `tsc`, ESLint, production build, and the security smoke test.
7. Verify:
   - admin can still log in and manage users,
   - editor can still edit/publish but cannot delete,
   - login with a removed role is rejected,
   - the Users page shows only the remaining role cards and filters.

---

## 7. Open decisions

1. Remove `user` with **no default**, or default to `editor`?
2. Should existing `user` accounts in other environments be promoted or deleted?
3. Add a database constraint/enum for roles, or keep the string + Zod?
4. Should the editor role remain able to publish directly, or require admin
   approval?
5. Does the team need a future read-only/viewer account type?

---

## 8. Recommendation

- **Remove the unused `user` role** — it is safe for the current data.
- **Do not silently make `editor` the default.**
- Make role selection explicit on account creation.
- Keep the existing admin/editor permissions unchanged.
- Update all role lists and tests in one change so schema, UI, and API agree.
