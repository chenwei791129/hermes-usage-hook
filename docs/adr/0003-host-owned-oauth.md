# Leave OAuth lifecycle with the host, distinguish exhaustion from invalidity

Retrospectively recorded from existing implementation and historical design.

Hermes owns its OAuth refresh lifecycle; the plugin reads access tokens as-is and
does not refresh, rotate, or write the credential store. A second refresher can
race single-use token rotation and break the host's login. Accept missing usage
on an expired token rather than competing with the host.

The current plugin still reads credential files directly. This decision is not a
claim that Hermes-managed public request/secret APIs have been adopted, nor a
recommendation to bypass their account-selection limitations. That migration
remains separate work.

In the existing pool selector, reject dead or tokenless records, but only demote
exhausted records while healthy candidates exist. An inference-quota cooldown
does not itself invalidate the sign-in for usage/reset-credit queries. Excluding
every exhausted row would make the plugin's recovery path unreachable precisely
when it is needed. Conversely, ignoring cooldown entirely can prefer a depleted
account over the healthy account Hermes rotated to; two-tier ranking balances
these cases without claiming exact account continuity.

If a non-empty pool yields no candidate, report the selection failure without
exposing credentials. Falling back to a stale flat credential could show a
different account; reporting a missing token would misidentify the problem.
This selector does not clear host cooldowns or prevent host-level pre-hook vetoes.

Historical source:
- [Credential selection trade-offs](https://github.com/chenwei791129/hermes-usage-hook/blob/f76d291233c7d2ed0f237ebafeb4911142ca7a89/openspec/changes/archive/2026-09-04-fix-exhausted-codex-credential-selection/design.md)

Current contract: [Codex credentials](../behavior.md#codex) and
[known limits](../behavior.md#known-limits-and-verification-status).
