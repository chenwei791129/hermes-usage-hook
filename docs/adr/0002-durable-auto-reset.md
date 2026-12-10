# Treat auto reset as an opt-in durable transaction

Retrospectively recorded from existing implementation and historical design.

Reset-credit consumption is irreversible. Require explicit standing authorization
and a weekly-remaining threshold, and let pre-request and post-response hooks
share one coordinator, cross-process lock, and persisted operation identifiers.
Recheck eligibility inside the lock for a new operation, select the earliest
expiring usable credit, and persist the request UUID and credit ID before POST.
Ambiguous retries reconcile the same logical operation instead of creating a new
one. Pending reconciliation must not require depletion again: the first request
may already have restored quota.

A footer-only trigger misses turns rejected before a successful response. An
in-memory flag or transport-generated UUID cannot survive uncertain POST outcomes
and restarts. The extra state machine and synchronous latency are accepted to
avoid duplicate consumption. Persist successful terminal state, a notice when a
session is available, and a success deadline of the invocation's earlier clock
snapshot plus five minutes atomically. HTTP work consumes part of that interval;
it is not five full minutes after success returns. The cooldown prevents stale
usage from triggering another consume while it lasts.
If the initial usage GET fails and the coordinator acquires the lock, it can
shorten the cooldown to one minute. A notice is an at-most-once delivery attempt:
it can expire or be replaced and is never injected into the model prompt.

The current threshold is explicitly `1..99`, not the historical initial `0..99`:
zero can wait until Hermes blocks the turn before either hook runs, and 100 would
qualify immediately after restoration. 5h exhaustion alone is not authorization.
These safeguards do not provide account binding: independently resolved
credentials can change between requests, and Hermes can reject a turn before a
hook runs. Neither limitation is fixed by this retrospective decision.

Historical sources:
- [Coordinator and transaction design](https://github.com/chenwei791129/hermes-usage-hook/blob/f76d291233c7d2ed0f237ebafeb4911142ca7a89/openspec/changes/archive/2026-09-04-add-codex-auto-reset/design.md)
- [Threshold correction and host-boundary limitations](https://github.com/chenwei791129/hermes-usage-hook/blob/f76d291233c7d2ed0f237ebafeb4911142ca7a89/openspec/changes/archive/2026-09-04-fix-exhausted-codex-credential-selection/design.md)

Current contract: [auto reset](../behavior.md#auto-reset).
