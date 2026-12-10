# Behavior reference

This is the current behavior contract for Hermes Usage Hook. It describes the
existing implementation, not a migration to newer Hermes credential APIs.
[CONTEXT](../CONTEXT.md) defines the vocabulary; the [ADR index](../AGENTS.md#文件分工)
record the architectural trade-offs. See [README](../README.md) for installation
and [after-install](../plugin/after-install.md) for operator setup.

## Provider dispatch and usage

`plugin/usage.py` evaluates an ordered registry, Codex first, using the reply's
`model` case-insensitively. Only the first matched provider is fetched.

| Provider | Matching model name |
| --- | --- |
| Codex | Contains `codex`, or starts with `gpt-`, `o1`, `o3`, or `o4` |
| MiniMax | Contains `minimax` or `abab` |
| None | Missing model or no match: no usage request |

`get_usage_for_model(model)` returns `None` for an unmatched model. A matched
provider returns normalized usage with `provider`, `plan_type`, and `windows`.
Each window contains `used_percent`, `remaining_percent`, and `reset_in_min`;
Codex also carries `reset_at`, `credits_balance`, and `reset_credits_available`.
Provider exceptions propagate to the hook's best-effort boundary.

### Summary rendering

`format_summary()` consumes normalized data only. It renders non-empty `5h`
then `weekly` windows, one line per available window. Weekly alone is a valid
fallback. Without either, the result is `<provider> usage: windows unavailable`.
Other window labels are not displayed.

```text
Codex 5h | used 42%, left 58% (resets in 2h17m) | plan pro | reset credits 3
Codex weekly | used 10%, left 90% (resets in 6d4h)
```

A truthy `plan_type` adds `| plan <plan_type>` to the first displayed window.
A non-null `reset_credits_available` adds `| reset credits <count>` to that same
line, including a count of zero. Neither suffix is added to the no-window message.
A missing/null reset time omits the resets clause. Every window formats whole
minutes the same way:

| Minutes | Format | Examples |
| --- | --- | --- |
| Under 60 | Minutes | `0m`, `45m` |
| 60–1439 | Hours and minutes | `1h0m`, `2h17m` |
| 1440 or more | Days and remaining whole hours; omit zero hours | `6d`, `6d4h` |

## Credentials and provider normalization

Credentials are not plugin configuration and must not be copied into plugin
settings, coordinator state, or history. Both providers make synchronous requests
with a 30-second HTTP timeout. Codex's ChatGPT backend APIs are internal and may
change without notice.

### Codex

The plugin reads credentials as-is; it never refreshes, rotates, or writes them.
If `HERMES_HOME` is set and its `auth.json` exists, that file wins. Otherwise it
reads `$CODEX_HOME/auth.json`, defaulting to `~/.codex/auth.json`. This is an
existing env-based credential lookup, not the profile-safe resolver for
plugin-owned files described below. Hermes owns token freshness while hosted;
an expired/rejected token makes usage unavailable. The endpoint requires ChatGPT
OAuth; an API-key-only store is not a supported sign-in for usage.

Within the selected JSON store, precedence is:

1. A mapping at `providers.openai-codex`, returned unchanged.
2. A non-empty list at `credential_pool.openai-codex`, selecting one row and
   projecting `access_token`, `refresh_token`, and `account_id` into `tokens`.
3. The flat Codex CLI record, returned unchanged when no preceding layout applies.

A declared pool value that is not a list raises an error. A non-empty pool with
no selectable row raises `RuntimeError` naming pool selection and the number of
records; it does not fall through to a stale flat record. That diagnostic must
not contain credentials, credential/account identifiers, fingerprints, or email.
An absent/empty pool permits the flat fallback.

Pool selection rejects non-mappings, empty/non-string access tokens, and `dead`
rows. It prefers rows outside an `exhausted` cooldown, then ascending `priority`;
only when that tier is empty may cooling rows be selected by the same priority.
Equal keys retain file order. A cooldown requires `last_status == exhausted` and
a finite, non-boolean numeric `last_error_reset_at` in the future. Missing, null,
boolean, non-numeric, or non-finite priorities become 100. See
[the OAuth decision](adr/0003-host-owned-oauth.md) for why exhaustion is not exclusion.

Usage is fetched from `https://chatgpt.com/backend-api/wham/usage`. Primary and
secondary windows are labeled by `limit_window_seconds`: 18000 becomes `5h`,
604800 becomes `weekly`, and an unknown duration keeps a `<seconds>s` label.
Weekly is never inferred from position. Remaining percentage is clamped to
`0..100`; reset minutes are rounded from the epoch difference and clamped at
zero. Missing reset timestamps yield no reset duration. Plan, credit balance,
and reset-credit count come from the corresponding response fields.

Reset-credit list and consume use the same base's `rate-limit-reset-credits`
and `rate-limit-reset-credits/consume` endpoints. The transport sends a single
request, requires an object JSON result, and does not retry a POST or generate
identifiers. `consume_rate_limit_reset_credit()` forwards the supplied
`redeem_request_id` and optional `credit_id`. Each call independently resolves
credentials: this is **not** a durable account-binding interface.

### MiniMax

The existing path uses a trimmed, non-empty `MINIMAX_API_KEY` environment value,
then the first matching assignment in `$HERMES_HOME/.env` (default
`~/.hermes/.env`). Blank environment values fall through. The minimal parser
strips surrounding matching single/double quotes and whitespace; missing or
unreadable files yield no token. With no token the fetcher raises, and the hook
omits its usage. This has not yet migrated to `agent.secret_scope.get_secret()`.

`GET https://www.minimax.io/v1/token_plan/remains` uses bearer authentication.
`_normalize(raw)` rejects non-zero/missing `base_resp.status_code` and a missing
`model_remains` entry named `general`. It returns provider `MiniMax`, no plan,
and both `5h` and `weekly` windows. Remaining percentages use
`current_interval_remaining_percent` and `current_weekly_remaining_percent`;
used is `100 - remaining`; reset minutes are `round(remains_time / 60000)` and
`round(weekly_remains_time / 60000)`. Missing numeric fields default to zero.

## Hooks and footer

`plugin/__init__.py` re-exports `register(ctx)` using package-relative imports.
Registration wires exactly two synchronous hooks, with no network requests or
filesystem mutation during registration:

- `pre_llm_call`: run the opt-in coordinator before a model request, return
  `None`, and never inject model context. Disabled or invalid auto reset makes
  no usage, credit-list, or consume calls here.
- `transform_llm_output`: fetch the reply provider's usage, pass that snapshot to
  the coordinator, use refreshed usage after a successful reset when available,
  and append the summary and any matching one-shot notice.

There is no fixed-destination notifier, gateway `agent:end` hook, session-end
hook, or background poller. Delivery uses Hermes's normal reply channel without
platform credentials. Synchronous handlers match the host's direct return-value
contract. Streaming can deliver the body before the transform; the footer may
not appear. This migration does not change that limitation.

An empty reply returns `None`, allowing later transformers to run. Whole-reply intentional-silence markers
(`[SILENT]`, `SILENT`, `NO_REPLY`, `NO REPLY`) remain unchanged and fetch no usage;
matching accepts case/whitespace normalization and supported edge punctuation,
not substantive prose containing a marker. A non-empty unchanged silence marker
also stops later Hermes transformers from adding content.

Otherwise the hook appends `\n\n───\n` followed by model, usage, then notice lines.
With no footer lines, the hook returns `None` rather than the original string,
allowing later transformers to run. Unknown/missing providers and failed fetches
leave the reply unchanged by default; usage failures write `[hermes-usage-hook] skipped:` to stderr. Auto-reset or
notice failures must not suppress or replace the model reply or claim success.

### Optional model line

`plugins.entries.hermes-usage-hook.footer.show_model` defaults off and is read
through Hermes `load_config()` on each transform that passes the empty-reply and
silence-marker early returns; those early returns neither read config nor warn.
There is no environment override or manifest setting. Only YAML boolean `true` enables it; `false`, an
absent/null setting or parent, or an unavailable host module disables it quietly.
Non-mapping parents, a non-null non-boolean value, or a config-load exception
disable it with one best-effort `[hermes-usage-hook]` stderr line naming the key
(or load failure). This does not disable usage or notices.

When enabled, a non-blank string model produces `Model <stripped model>`, with
the model otherwise verbatim, above usage and notice lines. Missing/non-string/
blank models produce no model line. Without usage, a valid model line still
produces a model-only footer, but no coordinator call or auto-reset notice.
Disabled model display preserves the original usage-only footer bytes.

Hermes accepts the first non-empty transform result. Enabling this option for an
unknown provider therefore also prevents later transform plugins from running.

## Auto reset

### Configuration and authorization

Auto reset is disabled by default. Enabling it is standing authorization for
irreversible reset-credit consumption, not merely permission to report quota.
Canonical configuration lives under `plugins.entries.hermes-usage-hook.auto_reset`:

| Setting | Accepted value |
| --- | --- |
| `enabled` | YAML boolean; default `false` |
| `threshold` | Explicit integer `1..99` when enabled, meaning weekly remaining percentage |

Overrides are `CODEX_ENABLE_AUTORESET` and `CODEX_AUTORESET_THRESHOLD`:
explicit environment value → plugin config → defaults. Boolean env values accept
trimmed, case-insensitive `1/true/yes/on` and `0/false/no/off`. Threshold env values
must be decimal integer strings in range. Invalid values selected by precedence
fail closed instead of falling through, including empty values and boolean
thresholds. An overridden lower-precedence value is not validated: for example,
env threshold `5` overrides plugin threshold `0` without disabling consumption.
Absent configuration stays quietly disabled with an inert threshold of zero;
enabling without an explicit threshold is invalid. Explicit zero in the selected
threshold disables auto reset and emits one best-effort warning per config load,
including `threshold`, `1..99`, and `/usage reset` guidance for a frozen credential.
100 is invalid because freshly restored quota would immediately qualify again.

Hermes `load_config()` is consulted at hook invocation time, so config edits need
no reinstall. Process environment changes require process reload/restart.
These are the plugin's own schema, not a generic Hermes plugin-config UI or
credentials. No runtime settings or `requires_env` belong in `plugin.yaml`.

### Eligibility and transaction

Only Codex models with a real normalized `weekly.remaining_percent` qualify;
missing, invalid, or out-of-range weekly values fail closed. A new operation
requires positive integer `reset_credits_available` and
`weekly remaining <= threshold`. 5h exhaustion alone never authorizes reset,
though consuming a credit can restore both account windows.

Both hooks share one coordinator, state, lock, and policy. The coordinator checks
usage, acquires a cross-process lock, reloads state, and re-fetches live usage
inside the lock before authorizing a new consume. The detailed credit response
must independently have a positive integer `available_count`. It then chooses an
`available` row with a non-empty ID and earliest valid timezone-aware expiry;
null expiry sorts last. Invalid expiries are skipped. Positive usage summary count
without a positive detail count and usable row sends no consume request.

Before POST it atomically persists a pending UUID `redeem_request_id`, `credit_id`,
timestamps, status, and before snapshots. Transport exceptions with uncertain
outcome retain these identifiers for retry across invocations/restarts; do not
generate replacements. An existing pending attempt is reconciled without
requiring depleted quota again, since its first POST may already have reset it.
Persisted identifiers do not bind an account: see limitations below.

| Outcome | State/policy |
| --- | --- |
| `reset`, `already_redeemed` with successful local terminal write | Refresh usage best-effort; in one coordinator-locked atomic write, clear pending, save session notice when possible, and set an initial five-minute success cooldown |
| Backend success but local terminal write fails | Return `error`; previously persisted pending IDs survive, no success notice is delivered, and a later invocation reconciles the same IDs even if quota is restored |
| `nothing_to_reset`, `no_credit` | Non-success terminal result; clear pending, five-minute cooldown, no success claim |
| Deterministic auth/validation failure | Clear pending, five-minute cooldown |
| Ambiguous consume exception | Keep pending identifiers, retry after one minute |
| Unrecognized code reaching the `unknown` branch | Keep pending, five-minute cooldown before reconciliation |
| Malformed code causing an exception (for example a list/object) | Outer boundary returns `error`; persisted pending survives but no new retry deadline is guaranteed |
| Usage/credit-list retrieval exception | One-minute transient cooldown, preserve pending |
| Lock contention | Return busy, no consume |

All one-/five-minute deadlines above are computed from an earlier clock snapshot
for the invocation, before lock acquisition and subsequent HTTP work, not from
when the response arrives or the terminal write completes. Network time consumes
part of the interval; a slow operation can leave little or no wait after return.

If the initial usage fetch, in-lock usage recheck, or credit listing fails, the
coordinator attempts one `[hermes-usage-hook]` diagnostic naming the step and
exception before handling the cooldown. For the initial fetch, it does this
before trying the lock, even if the lock turns out to be busy. Other coordinator
errors are not necessarily logged.

Cooldowns limit POSTs, not all GETs. If the initial usage GET fails and the
coordinator acquires the lock, it replaces the global `cooldown_until` with
`now + 60 seconds`, leaving `pending.retry_after` unchanged. This can shorten the
five-minute success cooldown while the backend still reports stale quota.

Diagnostics must not expose bearer/refresh tokens, account/user IDs, or full
backend bodies. Keep them out of exception messages: retrieval diagnostics
include exception text and cannot be relied on to redact it.

### State and one-shot notices

Plugin-owned paths use one resolver: explicitly injected home →
`hermes_constants.get_hermes_home()` → `HERMES_HOME` (default `~/.hermes`, expanded)
only when the `hermes_constants` module itself is absent. Other import/resolver
errors propagate to the caller's failure boundary, not an env fallback. History
reads and writes use the same home; the query needs no coordinator-home workaround.
This does not change provider credential-file or installer home resolution.

Under `<home>/state/hermes-usage-hook/`:

- `autoreset.json`: coordinator pending, cooldown, and success fallback notice;
  temp-file/replace writes, owner-only permissions where supported.
- `autoreset.lock/`: coordinator cross-process lock. Stale locks older than
  120 seconds may be reclaimed using an identity check and reclaim guard;
  contention or reclaim failure stays fail closed.
- `autoreset-notices.json` and `autoreset-notices.lock/`: separately locked notice
  queue, drained by footer without overwriting pending consume state.

Unreadable/non-JSON state, a non-object root, or an unsupported version raises
`CorruptStateError` and aborts that invocation; moving it to a quarantine file is
best-effort. Not every invalid field triggers quarantine: a parseable version-1
record whose pending entry lacks the required status/request/credit ID is treated
as having no pending operation, so a new operation can be authorized. This is an
existing recovery limit, not a guarantee that every damaged pending record is
retained or stops consumption.

State contains transaction identifiers, session-keyed notices, and non-sensitive
control/audit values, never bearer/refresh tokens, raw account/user IDs, or full
backend bodies. Do not confuse raw pending request/credit IDs with the hashed
permanent-history schema.

Notices are at-most-once attempts, not guaranteed delivery. Persistence requires
a non-empty session ID; a new notice replaces the old notice for that session,
and notices older than 24 hours are pruned. A footer with no session can display
its own successful result directly when no notice was persisted; preflight has
no such direct delivery path. No notice is injected into prompts. Complete
snapshots render:

```text
Codex auto reset | weekly 0% → 100% | reset credits 3 → 2
```

If post-reset usage is unavailable, the notice says reset accepted/already
redeemed with usage refresh unavailable rather than inventing new quota values.

## Permanent reset history

Successful logical resets (`reset` or `already_redeemed`) attempt one append to
`<home>/logs/hermes-usage-hook-autoreset.jsonl`, inside the coordinator lock after
success state/notice persistence. A failure leaves outcome and notice unchanged
and logs a static warning without exception/backend detail. No outbox, retry,
backfill, rotation, pruning, truncation, rewrite, or deletion is performed. Parent
directories are created and file mode `0600` is requested best-effort.

The flat event has exactly seven write-side fields:

| Field | Value |
| --- | --- |
| `event_id` | `sha256:` followed by 64 lowercase hex characters, hashing the redeem request ID |
| `observed_at` | RFC 3339 UTC timestamp ending in `Z` |
| `backend_status` | `reset` or `already_redeemed` |
| `weekly_before`, `weekly_after` | Finite numeric `0..100`, otherwise null |
| `credits_before`, `credits_after` | Non-negative integer, otherwise null |

Boolean/string/invalid snapshot values degrade to null. Raw request, credit,
session, turn, user, and account identifiers are excluded. Existing event hashes
are scanned before append to prevent duplicate logical-reset records.

`register(ctx)` additionally registers `/usagehook` when `register_command` is
available; otherwise it warns and still registers both hooks. The command reads
without the coordinator lock. Invalid JSON/UTF-8 or invalid event ID/timestamp
lines are silently skipped, never echoed or logged. Reading is deliberately
lenient: it does not enforce the write-side exact schema; append order, not
observation timestamp, determines ordering. Missing/unreadable history yields
no events. An incomplete concurrent final line can be missed until a later query.

`/usagehook history [N]` is case-sensitive and whitespace-tokenized; N is an ASCII
decimal integer `1..100`, default 5. Newest N events are displayed oldest-to-newest
within that selection, under `Codex auto-reset history (last <k>)`. A row looks like:

```text
2026-07-14 09:12 UTC | reset | weekly 4% → 100% | credits 3 → 2
```

Times render in UTC to minute precision; missing snapshots render `?`, and unknown
string or missing statuses render `?`. An unrenderable value, such as a list/object
status, can instead make the entire query return the unavailable message.
Invalid arguments return `Usage: /usagehook history [N]`;
no valid events return `No Codex auto-reset history yet.`; handler exceptions
return `Codex auto-reset history is unavailable.` without propagating.

## Installation and deployment

Only `plugin/` is shipped, including `plugin.yaml`, package entry point,
providers, hooks, and `after-install.md`. Tests, development metadata, docs, and
Git metadata stay outside it. Manifest name is `hermes-usage-hook`, kind is
`standalone`, and `provides_hooks` contains exactly `transform_llm_output` and
`pre_llm_call`; version, description, and author are declared. Discovery and
explicit enablement are both required. Modules resolve within that directory,
not an external `~/.hermes/lib`. Restart Hermes after installing/enabling.

### Installer

`install.py` is a PEP 723 script with Python >=3.10 and only `pyyaml` as its
runtime dependency; download/extraction use the standard library, not httpx.
`uv run install.py` defaults to install; `remove` uninstalls. Source selection:

| Install source | Meaning |
| --- | --- |
| Default | Latest GitHub release source tarball |
| `--version TAG` | Specific release, trying tag with/without leading `v` |
| `--ref BRANCH_OR_SHA` | Branch/tag/commit source tarball, bypassing Releases API |
| `--local [PATH]` | Existing local plugin directory; default is adjacent `plugin/` |

For source selection, either omit the subcommand or put all source flags and
`--repo` **after** an explicit `install`. Source flags are mutually exclusive
within that parser. Flags before `install` can be overwritten by its defaults;
splitting them across the two parsers can also bypass mutual exclusion. For
example, `--version TAG install` selects latest, not the requested release.

Release/ref modes find `plugin/` in the extracted tree. Explicitly handled
release lookup, HTTP/URL, and missing-plugin errors provide `--local` guidance;
this does not cover every JSON parse error or interrupted read. Paths/links
identified as escaping the extraction directory by the tarball precheck are
refused with a specific error, not necessarily that guidance. This precheck is
not a general extraction-safety guarantee: on Python 3.10/3.11 the subsequent
extraction does not use the standard library's `data` filter.
`--repo OWNER/NAME` overrides the source repository for install
only (default `chenwei791129/hermes-usage-hook`). Remote raw-URL execution requires
no adjacent files except when relying on the default `--local` path; remote local
installs need an explicit existing path. Remove always uses the fixed plugin name
and reads version only from the installed directory.

Both modes accept `--hermes-home PATH` (then `HERMES_HOME`, then `~/.hermes`),
`--no-enable` (do not modify config), `--dry-run` (no download/write/delete), and
`-v`/`--verbose` (diagnostics). Install replaces only
`<home>/plugins/hermes-usage-hook/`, unlinks prior symlinks rather than deleting
their targets, and idempotently adds the name to `config.yaml`'s `plugins.enabled`.
Other valid config keys/values are preserved, not YAML comments/formatting;
config writes are atomic, not the entire directory-replacement installation.

Remove deletes that directory/symlink and disables the name unless `--no-enable`.
Without a version guard, absent installs/entries are no-ops. Put the guard
**after** the subcommand and use a **non-empty** TAG: `remove --version TAG` checks
the installed `plugin.yaml` version, ignoring one leading `v`. An empty string
(for example an unset shell variable passed as `"$TAG"`) skips the guard entirely.
With a non-empty guard, a missing install, unknown version, or mismatch
fails without deletion; a mismatch reports both versions. `--version TAG remove`
loses the guard to the subparser's default. Install-only
`--repo`, `--local`, and `--ref` are rejected after `remove`, but the top-level
parser may accept them before it. Start removal commands with `remove` directly:
a bare `--local remove` can consume `remove` as its optional path argument and
instead select default install mode.

Manual installation likewise copies/symlinks only `plugin/`, replaces an old
installation rather than nesting directories, then enables the plugin. The
installer copies but does not render `after-install.md`; Hermes's own CLI renders
it, whereas the dashboard does not. README/after-install supply OAuth and MiniMax
setup, opt-in irreversible consumption authorization, and streaming cautions.

### Hermes-managed installation caveats

The dashboard does not render the post-install notice. Codex usage still requires
ChatGPT OAuth; auto reset is off by default, enabling it authorizes irreversible
credit consumption, and streaming may prevent footer delivery. Follow the linked
[setup notes](../plugin/after-install.md) before enabling optional features.

Use `chenwei791129/hermes-usage-hook/plugin`, or the equivalent GitHub URL ending
in `/tree/main/plugin` or `.git#plugin`. The tree-URL branch segment is ignored
in this installation path; it selects the default branch's latest commit, not
the latest release. Use this repo's installer to choose a release/branch/tag.

The observed Hermes 0.19.0 behavior for an identifier without `/plugin` was to
copy the whole repository and load nested `plugin/plugin.yaml` as a category
namespace, under a nested registry key. The dashboard did not flag that mistake.
Remove such an installation and reinstall explicitly with `/plugin`; the
subdirectory-update fix does not repair nested whole-repository installs.

Subdirectory installs lose `.git`. Upstream issue
[65314](https://github.com/NousResearch/hermes-agent/issues/65314) was closed by
[PR 118838](https://github.com/NousResearch/hermes-agent/pull/118838), shipped in
v0.21.5: update re-installs from recorded `source` metadata. Older hosts require
remove/reinstall. README records confirmation in v0.22.5 source/regression tests,
not an end-to-end test with this plugin. Hermes `--ref` custom-source pins require
explicit reinstall and accept a full commit SHA, unlike this installer's ref
option. Catalog-managed pins have a separate reviewed update flow. The earlier
record tracked [PR 65337](https://github.com/NousResearch/hermes-agent/pull/65337)
for automatic single-subdirectory detection; its current status was not rechecked
in this migration. Revalidate whole-repository warnings if that behavior changes.

## Development and release

The repository-root `pyproject.toml` is development-only, Python >=3.10,
`[tool.uv] package = false`, fixed project version `0.0.0`. It is never shipped.
Runtime dependencies are pinned to the host baseline used by this project:
`httpx==0.28.1`, `pyyaml==6.0.3`; this is not a claim of fresh compatibility testing
against every Hermes release. PEP 735 dev tools are pytest, ruff, and ty. Ruff
keeps default rule selection with target `py310`; pytest collects `tests/`, with
import-path setup owned by `tests/conftest.py`, not pytest `pythonpath` config.
Current plugin imports are package-relative, not historical plugin-path injection.

```bash
uv sync
uv run pytest
uv run ruff check .
uv run ty check
uv lock --check
```

Standalone provider scripts print normalized JSON and a summary, require real
credentials, and must not be run as automated offline validation.

`.github/workflows/release-please.yml` runs on pushes to main with contents/PR
write permissions, serializes release runs without cancelling them, and delegates
to `chenwei791129/.github/.github/workflows/release-please.yml@main`. Conventional
Commits drive release PRs, CHANGELOG, tags, and GitHub Releases; this is not PyPI
publication. The shared workflow implementation is external, not copied here.
`release-please-config.json` uses package `.` and `release-type: simple`.
`.release-please-manifest.json` is the release version source; the only extra-file
target is `plugin/plugin.yaml`, whose YAML updater needs no version-line anchor.
Development project and uv virtual workspace versions stay `0.0.0` across releases.
Do not add pyproject/uv.lock to release targets or rewrite published release tags.

## Known limits and verification status

- No runtime changes were made by this documentation migration. Hermes public
  secret/request APIs have not replaced the providers' direct credential reads.
- Usage, credit listing, and consume resolve credentials independently. The
  coordinator preserves operation IDs, **not account identity** across requests
  or restarts.
- If Hermes rejects an exhausted credential before entering the agent loop, no
  plugin hook can recover it. This plugin also does not clear Hermes's persisted
  pool cooldown after a successful consume. Exhausted-row fallback alone does
  not guarantee end-to-end service recovery; use the host's `/usage reset` path
  when manual recovery is needed.
- Two live checks remain unverified: installation and discovery with both
  providers, and a successful reset confirmed in `/usagehook history` and the footer.
- Streaming and dashboard behavior depend on host versions and delivery settings.
  Installation claims retain their observed/source-tested versions above. No
  live credential, deployment, or credit-consuming test is part of this migration.

### Corrections to historical descriptions

This reference follows current code/tests where old documents drifted: weekly-only
summary fallback and first-displayed-line suffixes; `--ref` install support;
package-relative imports; fixed development metadata versus evolving release
versions; and shared release-workflow delegation rather than an inline action.
The historical initial release value `0.1.0` is not a permanent version constraint.
