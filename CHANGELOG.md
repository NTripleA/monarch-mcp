# Changelog

## Unreleased

### Correctness backports

- POSIX stdio now exits on SIGINT or SIGTERM even with a partial request and an open pipe. Adapted upstream shutdown handling through `e820cf4` for SDK 1. Four subprocess tests cover both signals, large fragmented UTF-8 input, and EOF including /dev/null.

- Spending summaries fetch and aggregate every transaction page, fixing the silent 1,000-row cutoff without retaining the whole history in memory. Summaries, financial overviews, and spending patterns exclude transfers from income and expenses and report `transfers_excluded`.
- Month/year inputs such as `2024-02`, `January 2024`, and `last year` now span the full period when used as both date bounds. A missing end date still defaults to today. Summary responses report the resolved ISO dates.
- Forecasts select up to three recent complete months chronologically, excluding the current month, a partial first month, and a truncated page's oldest month. Category expense averages count only expense transactions. Analysis requests send ISO date strings, reject nonpositive lookbacks, and expose partial API failures and transaction-sample truncation.
- Transaction creation, single/bulk updates, split replacement, budget updates, and manual-account creation now validate Monarch's mutation response before reporting success. Confirmed errors raise a scrubbed rejection; missing or malformed confirmations raise `WriteOutcomeUnknownError` with create/update-specific advice to check before retrying. Existing response shapes remain intact, including per-item bulk failures.
- Zero-budget unsets accept an explicit `budgetItem: null` without errors; a missing payload or record remains outcome-unknown. Split removal accepts `splitTransactions: null` as an empty list. The zero-budget response is covered offline but has not been verified live.
- All three spending analysis tools use the same account-name fallback: `displayName`, then `name`, then `Unknown`.
- Amounts reject NaN and infinity. Transaction updates also reject zero, which the pinned client silently omits; a bad bulk item still rejects the entire batch before any write. Zero remains valid for creation, balances, budgets, and split legs.
- Adapted from upstream `b9de388`, `c5c632b`, `c8bb3de`, `e7e006a`, `f0a25a0`, and the response validation in `d312f3f`. Retains MCP SDK 1, the existing client pin, all 26 tools, HTTP/session-only access, browser authentication, private logging, the write gate, and strict rule validation.
- Added 133 offline regression cases and corrected older mock responses to match the pinned client's GraphQL envelopes. Local checks: 635 passed, 11 live-account tests skipped, 4 existing warnings on Python 3.13.5; lint, formatting, and type checks pass.

### Transaction rules

- new `get_transaction_rules`, `preview_transaction_rule`, and `create_transaction_rule` tools (26 tools total). Rules can match on merchant name, original statement text, or amount (optionally narrowed to accounts or current categories) and set a category, rename the merchant, or hide from reports. Update, delete, and reordering are not supported yet.
- `get_transaction_rules` returns rules in full, including criteria and actions this server can't create (owners, goals, splits, tags), so rules made in the Monarch app show up faithfully.
- `create_transaction_rule` is a write tool (gated by `MONARCH_ENABLE_WRITES`). It never applies a rule to past transactions unless `apply_to_existing_transactions=True`, and it reports success from Monarch's response alone. Reading the new rule back is best-effort. An ambiguous failure tells the client to check `get_transaction_rules` before retrying.
- `gql` is now a direct dependency (unchanged at 4.0.0).

### Remote deployment over Streamable HTTP

- new `--transport http` mode (or `MONARCH_TRANSPORT=http`): stateless Streamable HTTP on `/mcp` plus a minimal `GET /healthz`, always-on Host/Origin (DNS-rebinding) validation driven by `MONARCH_ALLOWED_HOSTS`, and a request-body cap. stdio is unchanged and remains the default.
- Docker image (arm64-ready, non-root uid 10001, read-only root filesystem) plus `compose.yaml` and a Raspberry Pi + Cloudflare Access runbook in `deploy/README.md`.
- `server.py --provision-session` creates a session file on your own machine for copying to a remote server.

### Safety

- `MONARCH_ENABLE_WRITES` kill switch (default off over HTTP, on for stdio). Disabled write tools are hidden from `tools/list` and refused on direct calls. `authenticate_browser_session` is stdio-only.
- a saved session is now tried before any credentials are required, so a server can run with nothing but `session.pickle`. Session-only servers never delete the session or retry logins, and they pick up a freshly copied session without a restart.
- session files are written atomically with mode 0600 and read with a restricted unpickler. Writable-by-others files, symlinks, and unexpected contents are refused.
- logs no longer contain tool arguments, IDs, merchants, amounts, notes, search text, or exception messages, and credentials are scrubbed from error text returned to clients.
- write tools reject unknown argument names. `update_transactions_bulk` validates the whole batch first (strict types, no duplicate IDs, at most `MONARCH_MAX_BULK_UPDATES`, default 25). Writes never auto-retry after a timeout or dropped connection; the error says the change may already have been applied.
- tool annotations mark record-replacing tools as destructive.
- new read-only `monarch_auth_status` tool (23 tools total).

### Fixes

- `refresh_accounts` now passes the account IDs the library requires. `create_manual_account` now matches the library's signature (`account_sub_type` is required).
- dates in transaction updates are sent as ISO strings; the GraphQL transport could not serialize `date` objects.
- the published wheel now includes `browser_auth.py`.

## 2026-06-30

### Transaction splitting (0.4.0)

- added two new tools — `get_transaction_splits` and `update_transaction_splits` — bringing the total to 21. Splits are full-replace: passing an empty list clears all splits on a transaction.
- both return typed Pydantic models / structured output like the rest of the tools.
- thanks to [@caseypugh](https://github.com/caseypugh) for building this ([#13](https://github.com/jamiew/monarch-mcp/pull/13)) — welcome aboard as a committer! 💛

### Session directory fix

- the session dir now resolves to an absolute, writable path, fixing startup in environments where the relative path wasn't writable. Also [@caseypugh](https://github.com/caseypugh) ([#12](https://github.com/jamiew/monarch-mcp/pull/12)).

### Dependencies refreshed and fork pin bumped

- bumped the lockfile to latest compatible: mcp 1.28, structlog 26 (drops py3.8/3.9, we require >=3.10), cryptography 49, starlette 1.3, plus patch/minor across the tree. No security advisories.
- bumped the `monarchmoneycommunity` git pin to dev HEAD (1.4.0) — additive only: cookie-auth fallback for when token login hits Cloudflare, and a new `upload_receipt_to_inbox` method.
- refreshed CLAUDE.md's upstream fork-landscape analysis: our pin now equals dev HEAD, the parent is still abandoned, and `keithah/monarchmoney-enhanced` has gone stale — so the posture is cherry-pick (rules engine / insights / goals) rather than switch dependencies.

## 2026-05-28

### Fix broken `uvx` install (0.3.2)

- fixed the published console-script entry point: it pointed at the async `main()`, so `uvx monarch-mcp-jamiew` launched a coroutine that was never awaited and the server never started. Added a synchronous `run()` wrapper. (0.3.0/0.3.1 on PyPI were unusable via `uvx`.)
- floored `monarchmoneycommunity>=1.3.2` since the dev-only git pin isn't carried in the published wheel.
- rewrote the README install section to be `uvx`-first with per-client steps (Claude Desktop, Claude Code, Codex, others, from-source).

### MCP 2025 protocol features: structured output, titles, resource templates, completions, progress

- every tool now returns a typed Pydantic model, so FastMCP advertises an `outputSchema` and emits machine-readable structured content alongside a text fallback for older clients.
- added human-friendly `title`s to all tools, resources, and prompts.
- added parameterized resource templates: `accounts://{account_id}/holdings` and `accounts://{account_id}/history`.
- added argument completions for the prompt `category` and resource-template `account_id`, backed by live Monarch data.
- the batch tools (complete overview, spending patterns) now report progress via an injected Context.
- fixed `get_account_holdings` to pass the required `account_id` — the no-arg version was a latent bug.
- unwrap dict-shaped API responses for `get_accounts`, `get_transaction_categories`, and the autocompletion helpers: the real client returns `{"accounts": [...]}` / `{"categories": [...]}`, so the new structured tools were reporting empty lists on otherwise-successful calls. `get_institutions` now passes its full `{credentials, accounts, subscription}` payload through.

### Dependencies refreshed and mypy 2.x adopted

- bumped the lockfile to latest compatible across the board (pydantic 2.13, cryptography 48, starlette 1.2, rich 15, mcp 1.27, monarchmoneycommunity 1.3.2).
- raised the mypy floor to 2.1 and narrowed two `type: ignore` comments it flagged as redundant.

### track_usage decorator preserves tool signatures

- typed the analytics decorator with `ParamSpec`/`TypeVar` instead of `Any`, so every decorated tool keeps its real signature under mypy.

### Test suite order-independence and full success/failure coverage

- added a shared `conftest.py` with an autouse fixture that gives each test a clean authenticated baseline, fixing latent order-dependence (test files now pass in isolation, not just as part of the full run).
- added a coverage matrix so every tool and resource has at least one success and one failure test, including the previously-untested `get_budgets`, `get_cashflow`, `get_transaction_categories`, `get_spending_summary`, and `refresh_accounts`.

## 2026-03-02

### MCP Registry and PyPI publishing

- set up automated publishing to PyPI and the MCP Registry, released as 0.3.0 then 0.3.1.

### Tool annotations, MCP resources and prompts, log analyzer

- added read-only/write annotations to every tool so clients can reason about side effects.
- exposed categories, accounts, and institutions as MCP resources, plus reusable prompt templates for common financial analyses.
- added a log analyzer and token-optimization work to keep tool responses compact.

## 2026-02-02

### CI, linting, and coverage

- added a GitHub Actions workflow running tests, ruff lint/format, and coverage across Python 3.10–3.13.
- resolved all outstanding mypy type errors.

## 2026-02-01

### Switched to the monarchmoneycommunity fork

- moved off the original `monarchmoney` library to the community fork to pick up an API endpoint fix, released as 0.2.0.
- added integration tests with `.env` setup docs and security warnings about the unofficial API and credential handling.

## 2025-10-20

### Enhanced transaction tool definitions

- expanded transaction tool schemas with clearer parameter descriptions and editability notes.
- improved logging clarity and documentation.

## 2025-10-19

### Auto-fill missing date parameters

- `get_transactions` and `search_transactions` now auto-fill a missing start or end date instead of erroring.

## 2025-10-15

### Bulk transaction updates

- added `update_transactions_bulk` for updating many transactions in one parallel call.
- fixed the auth retry path to use a fresh client after re-authentication, and ensured every tool routes through the retry wrapper.

## 2025-10-13

### Lazy authentication

- the server now authenticates only when a tool is invoked rather than at startup, with better handling of startup auth errors.

## 2025-10-10

### Transaction tool reliability fixes

- fixed several transaction-tool bugs and removed redundant tools (including the duplicative `get_transactions_batch`).
- made date parsing consistent across tools.

## 2025-10-08

### Claude GitHub Actions

- added Claude-powered PR assistant, code review, and website-regeneration workflows.

## 2025-10-06

### Compact transaction format

- added a compact transaction output format with a `verbose` option to control response size.
- automatically clear the session on authentication errors so a stale session recovers on the next call.

## 2025-07-30

### Date parsing and broken-pipe resilience

- added comprehensive broken-pipe error handling and graceful shutdown.
- enhanced natural-language date parsing with multi-format fallbacks and clearer error messages.

## 2025-07-29

### FastMCP migration and strict typing

- migrated from the legacy `Server` to the modern FastMCP framework.
- replaced `Any` types with strict Pydantic validation models and added return-type annotations throughout.

### Authentication, logging, and full API coverage

- added secure session handling with MFA support and structured logging via `structlog`.
- completed coverage of the Monarch Money API surface as individual tools.

### Batching, analytics, and stdio stability

- added intelligent batching tools and usage analytics, routed to Claude's MCP log with filterable markers.
- eliminated stdout contamination and AsyncIO runtime errors so the JSON-RPC stdio transport stays clean.
- fixed date serialization errors in `get_transactions`.

## 2025-06-24

### Initial release

- first version of the Monarch Money MCP server.
