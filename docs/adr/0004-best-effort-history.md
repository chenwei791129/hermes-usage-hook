# Keep history best-effort, separate from transaction durability

Retrospectively recorded from existing implementation and historical design.

Append a privacy-minimized success event after the coordinator persists its
terminal state and one-shot notice, still inside its lock. Keep the history
append-only and query it through the host's in-session command. It is a convenience
record, not a durable transaction ledger: a crash or disk failure may lose an
event without changing reset success, notice delivery, or pending recovery.

Reject a durable outbox and per-reply drain. An earlier attempt made that extra
durability machinery a source of footer suppression and lock contention, while
losing an occasional low-frequency history row is acceptable. Never retry or
backfill a failed append. Hash the request ID for event deduplication, omit raw
request/credit/session/account identifiers, and log only a static append warning.
This stricter history schema does not remove the raw request/credit IDs needed
in private pending transaction state.

Validate records when building them, but read leniently in append order without
the coordinator lock. Invalid lines can be skipped; a partially appended final
line may become visible on the next query. Request owner-only permissions
best-effort rather than permanently disabling history on non-POSIX filesystems.

State, locks, notices, and history share the official profile-safe home resolver.
An environment-only state path plus an injected query workaround hid profile
divergence; unifying plugin-owned paths removes that split. User credential
files are a different responsibility and are not covered by this path decision.

Historical sources:
- [History trade-offs and rejected outbox](https://github.com/chenwei791129/hermes-usage-hook/blob/f76d291233c7d2ed0f237ebafeb4911142ca7a89/openspec/changes/archive/2026-07-16-add-autoreset-success-log/design.md)
- [Unify plugin-owned home resolution](https://github.com/chenwei791129/hermes-usage-hook/blob/f76d291233c7d2ed0f237ebafeb4911142ca7a89/openspec/changes/archive/2026-07-16-unify-profile-safe-home/design.md)

Current contract: [state/notices](../behavior.md#state-and-one-shot-notices) and
[permanent history](../behavior.md#permanent-reset-history).
