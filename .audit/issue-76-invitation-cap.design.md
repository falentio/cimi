# Design: cap pending invitations at five per organization (issue 76)

## Traced model (how)

createInvitation [1]
├── contract.createInvitation [1a]  .errors({UNAUTHORIZED,FORBIDDEN,NOT_FOUND,BAD_REQUEST}) successStatus 201
├── router.invitationRouter [1b]
│   └── service.create [1b1]
│       ├── reconcileOrganization [1b1a]
│       ├── assertOrganizationRole(admin) [1b1b]
│       ├── mintInvitationToken [1b1c]
│       └── repository.insert [1b1d]  <- today a plain INSERT; the cap belongs here
│           └── InvitationRepositoryDrizzle.insert [1b1d1]
│               └── db.insert(TInvitation).returning() [1b1d2]  <- no transaction, no count
└── TInvitation [1c]  status(pending|accepted|expired|revoked), expires_at
                      idx invitation_organization_status_idx(organization_id,status)

The cap is an invariant of creating a pending invitation. consume() and revoke() already
use this.db.transaction((tx)=>...) with synchronous better-sqlite3. insert() does not.

## Alternatives weighed (architect: 2 candidates + cross-judge)

| Shape | Verdict | Why |
|---|---|---|
| A. Widen repository.insert into an atomic capacity-checked command returning a discriminated union | CHOSEN | Cross-judge 5/5 on un-bypassable + atomicity. One entry point, no reachable raw path. |
| B. Keep raw insert + separate createWithinPendingLimit() + capacity module | rejected | Leaves a reachable raw insert, so <=5 is social (a guarding test), not structural. |
| Pending-counter column kept in sync on every transition | rejected | Second source of truth that must stay in sync with status. |
| DB trigger or CHECK | rejected | SQLite cannot express a per-group count cap declaratively; a trigger moves a rule into schema and hides the code. |
| Service-level count then insert | rejected | TOCTOU: two requests read 4, both insert -> 6. |
| In-process mutex | rejected | Redundant with the write lock; useless across processes. |

## Chosen shape (synthesis)

- repository.insert returns InsertResult = { status:'inserted'; invitation } | { status:'limit-reached' }
  (mirrors ConsumeResult / RevokeResult).
- repository.drizzle.insert: one this.db.transaction((tx)=>..., { behavior:'immediate' }) that counts
  pending+unexpired for the org and inserts in the same body. Count predicate:
  organization_id = ? AND status = 'pending' AND expires_at > input.createdAt.
- service.create maps 'limit-reached' -> ORPCError('INVITATION_LIMIT_REACHED').
- contract owns MAX_PENDING_INVITATIONS_PER_ORGANIZATION = 5 and the INVITATION_LIMIT_REACHED (409) code.

Graft from candidate B: { behavior: 'immediate' } so BEGIN takes the write lock up front and a
second writer blocks and then reads the committed count, instead of a DEFERRED upgrade that can
throw SQLITE_BUSY instead of a clean limit-reached.

Rejected graft: B's second public method, its raw bypass path, its bypass-guarding test, and its
public capacity module (the rule is one comparison; a module adds a layer without removing branches).

## Why concurrent creates converge to <= 5

1. count and insert share one transaction; a reject returns before INSERT, so it persists nothing.
2. better-sqlite3 is synchronous and the tx callback has no await, so in-process creates serialize;
   the 6th observes 5 and returns limit-reached.
3. BEGIN IMMEDIATE takes the write lock before the count SELECT, so across connections a second
   writer blocks on busy_timeout then reads the committed count.
4. slots free with no sweep: accepted/revoked have status != pending; a pending row past expires_at
   fails expires_at > now.
5. the token is minted before the check but discarded on limit-reached, so no usable token exists.
