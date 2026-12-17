# Implementation brief: cap pending invitations at five per organization (issue 76)

Work in the worktree: /home/kevin/Repositories/cimi/.worktrees/issue-76-invitation-cap
Branch: feat/issue-76-invitation-cap (already checked out). Do NOT commit; leave changes in the working tree.

Read /home/kevin/Repositories/cimi/.audit/issue-76-invitation-cap.design.md first. The design is settled; implement exactly it.

## Slice 1 — contract (do first; everything else compiles against it)

1. packages/contract/src/contract/invitation/schema.ts
   Add near the top (after imports):
     export const MAX_PENDING_INVITATIONS_PER_ORGANIZATION = 5
2. packages/contract/src/index.ts
   Add a named re-export of MAX_PENDING_INVITATIONS_PER_ORGANIZATION from './contract/invitation/schema.ts'.
   (schema.ts barrel already does 'export * from ./contract/invitation/schema.ts', so it flows automatically.)
3. packages/contract/src/schema/errors.ts — add to ERROR_CATALOG, right after INVITATION_CONSUMED:
     INVITATION_LIMIT_REACHED: {
       code: 'INVITATION_LIMIT_REACHED',
       status: 409,
       message: 'The organization has reached its limit of pending invitations.',
     },
4. packages/contract/src/contract/invitation/command/create.ts
   Add INVITATION_LIMIT_REACHED: {} to the .errors({...}) map.
5. packages/contract/src/contract/errorDeclarations.test.ts
   - Add INVITATION_LIMIT_REACHED: 409 to the statuses map (after INVITATION_CONSUMED).
   - Add 'INVITATION_LIMIT_REACHED' to expectedErrors['invitation.createInvitation'] catalog(...).
   - The two counts of 76 stay 76 (no new procedure, no route change).

## Slice 2 — repository (atomic cap at the persistence boundary)

apps/api/src/resources/invitation/repository.ts
  - Change the interface method:
      insert(input: InvitationRepository.CreateInput): Promise<InvitationRepository.InsertResult>
  - Add to the namespace:
      export type InsertResult =
        | { status: 'inserted'; invitation: InvitationRecord }
        | { status: 'limit-reached' }

apps/api/src/resources/invitation/repository.drizzle.ts
  - Rewrite insert() to run one transaction (config { behavior: 'immediate' }) that:
      * counts rows where organizationId = input.organizationId AND status = 'pending' AND expiresAt > input.createdAt
      * returns { status: 'limit-reached' } when count >= MAX_PENDING_INVITATIONS_PER_ORGANIZATION
      * otherwise inserts (same values as today) and returns { status: 'inserted', invitation: toRecord(row) }
  - Use .all() inside the sync tx (matching consume/revoke), import count and gt from 'drizzle-orm',
    and import MAX_PENDING_INVITATIONS_PER_ORGANIZATION from '@cimi/contract'.
  - input.createdAt is the request instant used as the count's now.

## Slice 3 — service

apps/api/src/resources/invitation/service.ts
  - In create(): inspect the insert result:
      const result = await this.repository.insert({...})
      if (result.status === 'limit-reached') throw new ORPCError('INVITATION_LIMIT_REACHED')
      return { invitation: toPublicInvitation(result.invitation), token }
    Keep the try/catch isConstraintError -> CONFLICT wrapper exactly as is around it.

## Slice 4 — tests (update existing + add new; per-method files only)

Banned file names: never service.test.ts or repository.drizzle.test.ts (resourceTestLayout.test.ts fails).

Update every existing caller of repository.insert that consumes the return:
  - repository.drizzle.insert.test.ts: repo.insert(...) now returns InsertResult; assert result.status === 'inserted'
    and read result.invitation.
  - service.create.test.ts and service.reissue.test.ts: repository.insert.mockImplementation must now resolve
    { status: 'inserted', invitation: {...} }.
  - Seeders that ignore the return (consume/findMany/revoke/acceptRealRepo/acceptGaps tests) still compile; leave them.

New tests (each a new file in apps/api/src/resources/invitation/testing/):
  - repository.drizzle.insertLimit.test.ts (describe('InvitationRepositoryDrizzle.insertLimit')):
      * rejects the sixth pending invitation for one organization (status 'limit-reached'; exactly 5 rows persisted)
      * allows a sixth after one is revoked
      * allows a sixth after one is consumed/accepted
      * allows a sixth after one is expired (seed a pending row with expires_at in the past)
      * counts independently per organization (org_1 full, org_2 still inserts)
      * concurrent creates: Promise.all of 10 inserts -> exactly 5 'inserted' and 5 'limit-reached', DB has 5 pending
    Use createMigratedTestDb from '@cimi/db/testing', closeDb in finally, seed a user+org+owner membership like the
    existing repository.drizzle.*.test.ts files. Use MAX_PENDING_INVITATIONS_PER_ORGANIZATION from '@cimi/contract'.
  - service.createLimit.test.ts (describe('InvitationService.createLimit')):
      * maps repository { status: 'limit-reached' } to ORPCError code 'INVITATION_LIMIT_REACHED'
      * the rejected create returns no token (the thrown error carries no invitation/token)
    Use createInvitationFixture(); set repository.insert.mockResolvedValue({ status: 'limit-reached' }).

## Slice 5 — web

apps/web/app/utils/error-message.ts
  - Add INVITATION_LIMIT_REACHED: 'errors.INVITATION_LIMIT_REACHED' to contractErrorMessageKeys
    (the satisfies Record<ContractErrorCode, string> forces this).
apps/web/i18n/locales/en.json — add to errors:
  "INVITATION_LIMIT_REACHED": "This organization already has the maximum of five pending invitations. Revoke one or wait for one to expire."
apps/web/i18n/locales/fr.json — add to errors:
  "INVITATION_LIMIT_REACHED": "Cette organisation a déjà atteint le maximum de cinq invitations en attente. Révoquez-en une ou attendez son expiration."
  (locale-validation.test.ts asserts the errors key set equals Object.keys(ERROR_CATALOG), so both must match exactly.)

apps/web/app/components/features/organization-settings/OrganizationInvitationsPanel.vue
  - Import MAX_PENDING_INVITATIONS_PER_ORGANIZATION from '@cimi/contract'.
  - Explain the limit in the panel: show pending count against the cap, e.g. a muted line 'N of 5 pending invitations'
    and a description sentence stating the organization can have at most five pending invitations.
  - Disable the Create invitation button when pendingInvitations.length >= MAX_PENDING_INVITATIONS_PER_ORGANIZATION
    and show the cap explanation. Keep the button disabled while isMutating as today.
  - The API error renders through the existing snapshot.error Alert in OrganizationMembersPanel.vue (localizeError).
    Verify the INVITATION_LIMIT_REACHED copy renders there; do not add a second error surface.
  - Do not add a component-mount test (no @vue/test-utils is installed).

## Slice 6 — spec

docs/specs/organization-site-governance/invitation/SPECS.md
  - Section 5 C1: add the cap behavior (reject the sixth pending invitation, 409 INVITATION_LIMIT_REACHED,
    no row and no token) and add INVITATION_LIMIT_REACHED (409) to C1 Errors.
  - Section 6 Business Rules: add a row for the cap (enforcement: repository insert transaction; affected: C1).
  - Section 10 Error Code Catalog: add the INVITATION_LIMIT_REACHED row.
  - Keep the doc's existing table formatting and prose voice.

## Rules
- Comments: no narrating comments. An assertion string is the only doc. A comment survives only for a
  non-obvious why the code cannot show.
- Preserve acceptance and revocation semantics exactly.
- Do not add a DB migration (no schema change; the existing indexes serve the count).
- Do not reformat untouched lines.
- Run narrow checks as you go: vp test on each new/updated file, vp check --fix on touched files.
  Run pnpm/vp scripts in sequence, never in parallel.
- Report back: files changed, the exact commands you ran and their outcomes, and any deviation from this brief.
