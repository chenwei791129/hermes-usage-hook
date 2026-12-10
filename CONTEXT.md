# Usage Reporting and Auto Reset

This context distinguishes account-usage reporting from automatic quota recovery.

## Language

**Usage footer**:
The account-usage summary attached to an assistant reply. It reports quota consumption and remaining capacity; it is not the usage of that individual reply.

**Auto reset**:
The opt-in recovery process that consumes a reset credit when the account's weekly remaining quota meets the configured threshold. Usage checks performed to decide or confirm a reset belong to auto reset, not merely to footer reporting.

**Reset credit**:
An entitlement consumed to reset an account's quota windows. Consuming one is irreversible and distinct from refreshing a sign-in credential.

**Quota window**:
An account-level allowance measured over a provider-defined period, such as Codex's 5h or weekly window. It is not the token consumption of a single conversation.
_Avoid_: Session usage when referring to account quota

**Weekly remaining**:
The percentage of the account's weekly allowance still available. It is distinct from weekly used percentage and from remaining capacity in another quota window.

**Credential pool**:
A collection of provider sign-ins from which an account credential can be selected. Pool membership does not mean every sign-in is currently usable for inference.

**Exhausted credential**:
A sign-in whose inference quota is depleted or cooling down, not necessarily an invalid sign-in. It is distinct from a dead credential, which has been invalidated.

**Logical reset**:
One reset-credit redemption operation, including any retries that reconcile its outcome. A retry confirmed as already redeemed belongs to the same logical reset, not a second consumption.

**Pending reset**:
A logical reset whose final outcome has not yet been confirmed. It differs from a new eligibility evaluation, since consumption may already have occurred.

**One-shot notice**:
A reset outcome message awaiting delivery in a matching reply footer. It is distinct from the permanent reset history.

**Reset history**:
A best-effort record of successful logical resets for later inspection. It is not an authoritative transaction ledger or a substitute for pending reset state.
