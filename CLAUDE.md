# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## PII & Data Privacy

**CRITICAL**: Never commit or include personally identifiable financial data in code, docs, tests, or commit messages. This includes:
- Real account names (e.g., specific credit card names like "Main Credit Card")
- Real merchant names from the user's transaction history
- Real transaction IDs, category IDs, or account IDs from Monarch Money
- Real dollar amounts tied to specific transactions
- Any data that could identify the user's financial institutions or spending habits

Use generic, obviously-fake examples instead: "Main Credit Card", "Corner Deli", "cat_001", "txn_123". Brand names like "Starbucks" are fine as generic illustrative examples in docstrings — the distinction is between "examples of merchants" vs "data from the user's actual account."

## Development Commands

### Basic Operations
- `uv sync` - Install dependencies and create/update virtual environment
- `uv run python server.py` - Run the MCP server directly for testing
- `uv add <package>` - Add new dependencies to the project
- `uv remove <package>` - Remove dependencies from the project

### Testing & Validation
- `uv run pytest tests/ -v --tb=short` - Run all tests
- `uv run mypy server.py browser_auth.py http_app.py` - Type checking
- `uv run ruff check .` - Lint
- `uv run ruff format --check .` - Format check (use `ruff format .` to auto-fix)
- `uv run python server.py` - Test server directly (all logs to stderr)
- `MONARCH_FORCE_LOGIN=true uv run python server.py` - Force fresh login (if session expires)

### Debugging Startup Issues (Updated July 2025)
- **Session expired**: Delete `~/.monarch-mcp/session.pickle` or set `MONARCH_FORCE_LOGIN=true`
- **JSON parse errors**: Fixed - all stdout output suppressed with `contextlib.redirect_stdout()`
- **MCP protocol compliance**: All logging/warnings redirected to stderr, third-party lib output suppressed
- **AsyncIO errors**: POSIX pipes and terminals use cancellable stdin with SDK framing. Windows and regular files use `run_stdio_async()`.
- **SSL warnings**: Suppressed from gql.transport.aiohttp to prevent stdout contamination
- **Date serialization errors**: Fixed - `build_date_filter()` returns ISO strings for JSON safety
- **Broken pipe errors**: Fixed - comprehensive graceful shutdown and error recovery implemented
- **Date parsing failures**: Enhanced with multi-format fallbacks and helpful error messages

### Usage Analytics & Optimization Monitoring

**View usage analytics in Claude's MCP log:**
```bash
# Monitor all analytics (tool calls, performance, errors)
tail -f <mcp-client-log> | grep "\[ANALYTICS\]"

# Watch for optimization suggestions
tail -f <mcp-client-log> | grep "\[OPTIMIZATION\]"

# Monitor performance (slow operations > 1 second)
tail -f <mcp-client-log> | grep "\[ANALYTICS\]" | grep -E "time: [1-9][0-9]*\.[0-9]+s"

# View session summaries and top tools
tail -f <mcp-client-log> | grep "session_summary"

# NEW: Debug tool calls with arguments (for optimization)
tail -f <mcp-client-log> | grep "\[TOOL_CALL\]"

# NEW: Monitor result sizes for context usage optimization
tail -f <mcp-client-log> | grep "\[RESULT_SIZE\]"

# NEW: Watch for large results (> 50KB) that may need optimization
tail -f <mcp-client-log> | grep "\[RESULT_SIZE\]" | grep -E "[5-9][0-9]\.[0-9]+ KB|[0-9]{3,}\.[0-9]+ KB"
```

**Logging privacy policy (September 2026):** logs carry tool name, outcome, timing, result size,
coarse `result_count`, and error *type/category* only — never argument values, IDs, merchants,
amounts, notes, search text, payloads, exception messages, or credentials. `tool_call` logs
`arg_names` only. `redact_sensitive` redacts financial keys whatever their type, and
`ThirdPartyLogSanitizer` strips library tracebacks. Use `safe_error_fields(e)` in new log calls, never
`error=str(e)`. The older marker formats below predate this and no longer include arguments.

**Log Format Examples:**
- `[TOOL_CALL] get_transactions | arg_names: ['limit', 'start_date', 'verbose']`
- `[ANALYTICS] tool_called: get_transactions | time: 0.234s | status: success`
- `[RESULT_SIZE] get_transactions | chars: 12,543 | size: 12.25 KB | transactions: 42 items`
- `[OPTIMIZATION] Consider using get_complete_financial_overview instead of separate get_accounts + get_transactions calls`
- `[ANALYTICS] session_summary: 15 calls | top_tool: get_transactions`

## Development Workflow & Git Guidelines

### Automated Development Process
**When no specific instructions are provided, follow this workflow:**

1. **Read Current Status**: Always start by reading the latest TODO items and status in this CLAUDE.md file
2. **Select Next Task**: Choose the highest priority pending task from the current status section
3. **Implement & Test**: Work on the task following the quality standards below
4. **Validate Before Commit**: Always run type checks and tests before committing
5. **Commit Each Feature**: Make atomic commits for individual features, fixes, or optimizations
6. **Update Status**: Periodically update CLAUDE.md status section (not every commit)

### Git Commit Standards

**Pre-push check (mirrors CI):**
```bash
uv run python scripts/ci.py
```

This runs ruff check, ruff format, mypy, and pytest — the same checks as `.github/workflows/ci.yml`. CI runs these on Python 3.10–3.13 against every PR to main.

**Commit Message Format:**
```
<type>: <concise description>

<optional body explaining why/what changed>
```

**Commit Types:**
- **feat**: New feature implementation
- **fix**: Bug fix or error resolution  
- **perf**: Performance optimization
- **refactor**: Code restructuring without behavior change
- **test**: Test additions or improvements
- **docs**: Documentation updates (including CLAUDE.md)
- **chore**: Maintenance tasks, dependency updates

**Examples:**
```bash
feat: add intelligent caching for frequently accessed accounts data

fix: resolve date serialization errors in get_transactions tool
- Convert build_date_filter() to return ISO strings instead of date objects
- Update tests to expect string dates for JSON serialization safety

perf: implement connection pooling for Monarch Money API requests

refactor: split server.py into modular components (auth, tools, models)
```

### CLAUDE.md Maintenance Schedule

**Update CLAUDE.md in these situations:**
- ✅ **Major milestones completed** (Phase completion, significant features)
- ✅ **Architecture changes** (New dependencies, structural changes)
- ✅ **Status changes** (Moving between development phases)
- ✅ **New TODO items discovered** during implementation
- ❌ **NOT every commit** - only for significant progress or new findings

**What to update:**
- Move completed tasks from "REMAINING" to "COMPLETED" sections
- Add newly discovered tasks to appropriate priority sections  
- Update "Current Status" metrics (test counts, error counts, etc.)
- Note any breaking changes or migration requirements

## Code Philosophy & Standards

### Human-Centric Design Principles
- **Simplicity over complexity** - Choose the most straightforward solution
- **Clean, self-documenting code** - Well-named functions/variables tell the story
- **Human-readable over clever** - Code should be immediately understandable
- **Minimal comments** - Code itself should explain what and why

### Type Safety (Zero Tolerance)
- **NO `Any` types** - Every value must have explicit, specific types
- **NO `as` assertions** - Use runtime validation with Pydantic instead
- **Explicit annotations** - Every function parameter and return value typed
- **Union types** with proper type guards for multiple valid types

### Error Handling
- **Specific exceptions** - Never catch generic `Exception`
- **Structured logging** - Context-rich logs for debugging
- **Fail fast** - Validate early, fail clearly
- **Graceful degradation** - Handle expected failures elegantly

## Current Architecture (FastMCP + Structured Logging)

**Modern FastMCP Implementation**
- Uses `FastMCP` from `mcp.server.fastmcp` (latest MCP protocol)
- Individual `@mcp.tool()` decorated functions (clean separation)
- JSON-RPC 2.0 over stdio transport
- Automatic capability negotiation and tool discovery

**Secure Authentication & Session Management**
- Sessions stored in `~/.monarch-mcp/` directory (override via `MONARCH_SESSION_DIR`) with 0700 permissions  
- Proper `RequireMFAException` handling
- Structured logging with `structlog` for debugging
- Environment variables: `MONARCH_EMAIL`, `MONARCH_PASSWORD`, `MONARCH_MFA_SECRET`

**Complete Monarch Money API Coverage (26 Tools)**
- **Core**: `get_accounts`, `get_transactions`, `get_budgets`, `get_cashflow`
- **Categories**: `get_transaction_categories`
- **Transactions**: `create_transaction`, `update_transaction`, `update_transactions_bulk`, `search_transactions`
- **Splits**: `get_transaction_splits`, `update_transaction_splits` (full-replace; empty list removes all splits)
- **Rules**: `get_transaction_rules`, `preview_transaction_rule` (read-only), `create_transaction_rule` (write). The pinned library has no rule methods, so these send raw GraphQL through `gql_call`. The list query mirrors upstream `monarchmoneycommunity` `get_transaction_rules` (dev@62bf8b1). Facts cross-checked against other Monarch clients (jamiew upstream, pulsemcp, robcerda): write merchant matching as `merchantNameCriteria` (not legacy `merchantCriteria`); `setCategoryAction` takes a category ID; `setMerchantAction` takes a merchant *name* (an ID creates a merchant named after it); amounts are unsigned with `isExpense`; a rule needs a merchant/statement/amount criterion (account/category IDs alone are refused); a non-null `errors` object is a rejection even when every field is null. Create success comes from the mutation alone; read-back is best-effort. Update/delete/reorder are not implemented (upstream jamiew has update/delete, which are full-replace and need a re-read to confirm delete). Live checks: `tests/test_integration_rules.py` (verified 2026-09-28: list, preview, and create incl. merchant rename + hide-from-reports; opt-in flags `MONARCH_RUN_INTEGRATION=1`, `MONARCH_RUN_RULE_WRITES=true`, `MONARCH_RUN_RULE_STAGED_PROBE=true`).
- **Investments**: `get_account_holdings` (requires `account_id`), `get_account_history`
- **Banking**: `get_institutions`, `refresh_accounts`
- **Planning**: `get_recurring_transactions`, `set_budget_amount`
- **Manual**: `create_manual_account`
- **Auth**: `authenticate_browser_session` (stdio only; browser sign-in via MCP `elicit_url`; captures cookies on a one-shot loopback server and re-seeds the session), `monarch_auth_status` (read-only, safe diagnostics)
- **Batch Operations**: `get_spending_summary`, `update_transactions_bulk`
- **Intelligent Analysis**: `get_complete_financial_overview`, `analyze_spending_patterns`

Also exposes 5 MCP resources (3 static lists + 2 parameterized templates: `accounts://{account_id}/holdings|history`) and 4 prompt templates.

**Transports & safety gates (September 2026)**
- `--transport stdio` (default) or `--transport http` / `MONARCH_TRANSPORT=http`. HTTP mode lives in `http_app.py`: stateless Streamable HTTP on `POST /mcp` (GET/DELETE → 405), `GET /healthz` → `{"status":"ok"}`, always-on Host/Origin validation (loopback + `MONARCH_ALLOWED_HOSTS`), and a body cap. Each `create_http_app()` owns exactly one `StreamableHTTPSessionManager`, run once by the app lifespan. Deployment: `Dockerfile`, `compose.yaml`, `deploy/README.md`.
- `RUNTIME` (set by `configure_runtime()`) holds transport, `writes_enabled` (`MONARCH_ENABLE_WRITES`; default false over HTTP, true over stdio), and `max_bulk_updates`.
- `WRITE_TOOLS` / `LOCAL_ONLY_TOOLS` are enforced twice: `MonarchFastMCP.list_tools`/`call_tool` hide and refuse them, and each tool body calls `require_tool_enabled(name)`. **A new mutating tool must be added to `WRITE_TOOLS` and call the guard** — `tests/test_write_gate.py` fails otherwise.
- Mutations go through `write_call()`: at most one retry, and only after an auth *rejection*. Ambiguous failures (timeout, dropped connection, 5xx) raise `WriteOutcomeUnknownError` telling the client to check before retrying. Write tools reject unknown argument names.

**Type-Safe Structured Output**
- Every tool returns a typed Pydantic model, so FastMCP advertises an `outputSchema` and emits structured content (plus a text fallback for older clients). See the "Structured output models" block in `server.py`.
- Monarch's GraphQL responses are dicts (e.g. `{"accounts": [...]}`), not bare lists. Use `extract_list(response, key)` (next to `extract_transactions_list`) to unwrap the inner list before counting it — passing the dict straight into a `list[...]` model field silently yields an empty list.
- `convert_dates_to_strings()` ensures JSON compatibility.

### Monarch Money API Integration

**Available API Methods** (from monarchmoney library):
- **Authentication**: `login()`, `interactive_login()`, `save_session()`, `load_session()`
- **Account Data**: `get_accounts()`, `get_account_holdings()`, `get_account_history()`, `get_institutions()`
- **Transaction Operations**: `get_transactions()`, `create_transaction()`, `update_transaction()`, `delete_transaction()`
- **Budget & Analysis**: `get_budgets()`, `set_budget_amount()`, `get_cashflow()`, `get_recurring_transactions()`
- **Categories**: `get_transaction_categories()`, `create_transaction_category()`
- **Account Management**: `create_manual_account()`, `request_accounts_refresh()`

**Error Handling**
- Handle `RequireMFAException` for multi-factor authentication scenarios
- Implement graceful fallback for invalid sessions and missing budget data
- All API responses must be validated before use

### Key Design Patterns

1. **Single Client Instance**: Global `mm_client` variable maintains one MonarchMoney connection
2. **Session Persistence**: Authentication state cached to avoid repeated logins
3. **Type-Safe Error Handling**: All exceptions properly typed and handled
4. **Runtime Validation**: All external data validated before processing
5. **MCP Protocol Compliance**: Strict adherence to JSON-RPC 2.0 and MCP specifications

### Dependencies (Latest Versions - Updated July 2025)

- **mcp[cli]**: Latest MCP protocol with FastMCP support (≥1.12.2)  
- **monarchmoneycommunity**: Python client for Monarch Money API — a maintained community fork, pinned to a commit SHA in `[tool.uv.sources]`. See "Upstream Library & Fork Landscape" below.
- **pydantic**: Runtime type validation and data models (≥2.11.7)
- **python-dateutil**: Enhanced date parsing support (≥2.9.0.post0)
- **structlog**: Structured logging for debugging (≥25.4.0)
- **types-python-dateutil**: Type stubs for proper dateutil typing (≥2.9.0.20250708)
- **pytest + mypy**: Testing and type checking (dev dependencies)
- Built with Python 3.10+ using modern async/await patterns

### Configuration

Server runs as MCP server configured in `.mcp.json` with:
- Command: `uv run python server.py` 
- Environment variables for Monarch Money credentials
- Absolute paths required for proper MCP integration
- Implements MCP capability negotiation for feature discovery

### Releasing & Publishing

Published to PyPI as `monarch-mcp-jamiew` and to the MCP Registry as `io.github.jamiew/monarch-mcp`. Users install via `uvx monarch-mcp-jamiew` (no clone) — so the `[project.scripts]` `monarch-mcp-jamiew = "server:run"` entry point must stay a *synchronous* wrapper (`run()`), never the async `main()` directly, or `uvx` launches a coroutine that's never awaited. Release flow: `/release` bumps `pyproject.toml`, tags `vX.Y.Z`, and `gh release create`s; the `release: published` event triggers `.github/workflows/publish.yml`, which publishes to both PyPI and the registry via **OIDC trusted publishing — no tokens stored**. The workflow sets `server.json`'s version from the tag, so `pyproject.toml` is the only manual version bump. Note: `[tool.uv.sources]`'s git pin of `monarchmoneycommunity` is dev-only and is *not* in the published wheel — PyPI installs resolve the `>=1.3.2` floor from `pyproject.toml` dependencies.

### Authentication Paths (Updated August 2026)

Tried in this order by `initialize_client()`:

0. **Saved session file** — always first, and needs no credentials. It is read once by
   `read_session_file()` with a restricted unpickler (no object construction; refuses
   symlinks, group/world-writable files, and unexpected fields). The client is then
   built with `MonarchMoney(token=...)` + `set_cookies()` — never the library's
   `load_session()`. **HTTP mode stops here** (session-only): it ignores and drops all
   credential env vars, never logs in, never deletes the session, and reloads only when
   `session.pickle`'s mtime changes. stdio without credentials behaves the same way.
1. **Token auth** — set `MONARCH_TOKEN` to the value after `Token ` in the
   `Authorization` header of a GraphQL request from a logged-in app.monarch.com session.
   Note that Monarch's web client does not always send that header (it may authenticate
   by cookie instead), so this path is only available when a token is actually present.
2. **Cookie auth (confirmed working 2026-08-22)** — `MONARCH_COOKIES` set to a full
   browser `Cookie` header string, copied from a GraphQL request in DevTools. Supply the
   **whole** header, not just `session_id` + `csrftoken`: the Cloudflare clearance
   cookies (`cf_clearance`, `__cf_bm`) are what the plain API client lacks. Two pairs
   alone are rejected with `{"detail": "Authentication credentials were not provided."}`.
   The `X-Csrftoken` header is also required — cookies without it fail with
   `{"detail": "CSRF Failed: CSRF token missing."}` — but `set_cookies()` sets it for you.
   Cookies are a one-time seed: after a successful login the token is persisted to the
   session file and reused, so `MONARCH_COOKIES` is only re-read when the session dies.
3. **Password + MFA** — `MONARCH_EMAIL` / `MONARCH_PASSWORD` / `MONARCH_MFA_SECRET`.

The `authenticate_browser_session` tool (see `browser_auth.py`) re-seeds a session at
runtime without restarting: it starts a single-use loopback server, asks the client to
open it via `Context.elicit_url` (falling back to `webbrowser.open` when the client has no
elicitation support), auto-detects cookies via the optional `browser` extra or accepts a
paste, then reuses `authenticate_with_cookies()`. Cookies never enter tool arguments,
tool results, or the model context. Auth failures reference the tool via
`BROWSER_AUTH_HINT` so an agent can recover on its own.

`.env` is loaded by `load_env_file()` from the server entry points only, never at import
time, so importing `server` in tests has no environment side effects. Real environment
variables always win over `.env`. Integration tests do not read `.env` and additionally
require `MONARCH_RUN_INTEGRATION=1`.

**Monarch CAPTCHA-gates programmatic password login.** Verified-correct TOTP codes are
rejected with a misleading `404 {"detail": "Your code was invalid..."}`; escalating
retries eventually produce `429 {"error_code": "CAPTCHA_REQUIRED"}`. The library only
raises `CaptchaRequiredException` on HTTP 403, so the 429 form arrives as a generic
`LoginFailedException` — `is_captcha_error()` matches on the message to catch both, and
aborts without retrying (retries escalate the block). If MFA login fails, check for
CAPTCHA before suspecting the TOTP code; cookie auth is the reliable path.

TOTP codes are single-use per 30s window, so `seconds_until_retry()` waits for the next
window before an MFA retry rather than replaying a code Monarch has already consumed.

### Session Management

- Session files stored in `~/.monarch-mcp/` directory (created automatically as 0700; override via `MONARCH_SESSION_DIR`)
- `persist_session()` writes atomically (temp file in the same dir + `os.replace`) with mode 0600
- With fallback credentials (stdio): session invalidation triggers `clear_session()` + re-authentication. Session-only: the file is kept and the error tells the user to reprovision (`server.py --provision-session`)
- Use `MONARCH_FORCE_LOGIN=true` to bypass session cache for debugging
- Sessions follow Monarch Money API session management patterns

## Status & Achievements

### ✅ COMPLETED (Production Ready)

#### Phase 1 Critical Fixes (All Complete)
- **✅ Type Safety**: Eliminated `Any` types, added Pydantic models, strict typing
- **✅ FastMCP Migration**: Modern MCP protocol with `@mcp.tool()` decorators
- **✅ Authentication Security**: `~/.monarch-mcp/` directory, 0600 permissions, `RequireMFAException` handling
- **✅ Structured Logging**: Context-rich logs with `structlog`
- **✅ Complete API Coverage**: All 14 Monarch Money API methods as tools

#### Quality Metrics (Correctness backport, November 2026)
- **635 passing offline tests**, 11 live-account tests skipped (4 existing warnings) on Python 3.13.5, including 133 new correctness regression cases and the existing privacy, HTTP, session, write-gate, and rule suites
- **26 tools** (all returning typed Pydantic models / structured output), 3 static resources + 2 resource templates, 4 prompts
- **MyPy clean** under the repo's strict config (no `Any` at non-boundaries, no `as`)
- **Security**: Proper session handling and MFA support
- **Stack**: MCP SDK 1.28.1 / FastMCP, Pydantic, structlog, pytest; dependency pins are unchanged by the correctness backport
- **Usage analytics**: Real-time performance tracking and optimization suggestions

#### Correctness backports

- POSIX stdio now exits on SIGINT or SIGTERM even with a partial request and an open pipe. Adapted upstream shutdown handling through `e820cf4` for SDK 1. Four subprocess tests cover both signals, large fragmented UTF-8 input, and EOF including /dev/null.
- Spending summaries aggregate all pages and exclude transfers. Overview and spending-pattern samples also exclude transfers and report truncation; category failures remain visible.
- Month/year inputs cover full calendar periods when used as both bounds. Missing end dates still mean today. Forecasts use recent complete months and category averages count expenses only.
- Core mutation responses distinguish confirmed rejections (plain `ValueError`, with scrubbed Monarch error text) from missing/malformed confirmations (`WriteOutcomeUnknownError`, with create/update-specific retry warnings, including bulk items). Zero-budget unsets accept an explicit null `budgetItem` without errors; missing payloads or records remain outcome-unknown. Null split lists become empty lists. The zero-budget response is tested offline but unverified live.
- All three spending analysis tools resolve account names using `displayName`, then `name`, then `Unknown`. Finite amounts are enforced and zero transaction updates are rejected. Keep the current response shapes, `write_call`, whole-batch validation, write gate, session-only auth, and private logging.
- Rule response checks remain separate and strict; do not replace them with upstream's permissive empty-list fallback. Browser authentication and HTTP deployment remain on the current SDK.

### ✅ ADVANCED FEATURES (Recently Completed)

#### Smart Tool Design & UX
- **✅ Bulk updates**: `update_transactions_bulk()` for updating multiple transactions in one call
  - Parallel execution for maximum performance
  - Individual error handling per transaction
  - Summary statistics (succeeded/failed counts)
  - Significantly reduces round-trips for batch updates
- **✅ Enhanced Date Parsing** (Updated July 2025): Comprehensive natural language support
  - Natural language: "last month", "yesterday", "this year", "last week", "this week"
  - Relative dates: "30 days ago", "6 months ago", "1 year ago"
  - Multiple formats: ISO, US, European, named months with comprehensive fallbacks
  - Range validation: Prevents invalid date ranges and provides helpful error messages
- **✅ Smart aggregations**: `get_spending_summary()` with category/account/month grouping
- **✅ AsyncIO Runtime Fix**: Server now uses `mcp.run_stdio()` for proper MCP protocol compliance

#### Usage Analytics & Optimization
- **✅ Usage tracking**: `@track_usage` decorator on every tool for comprehensive analytics (logs tool calls, timing, and result sizes to stderr — there is no `get_usage_analytics` tool; analytics are observed via Claude's MCP log)
- **✅ Performance monitoring**: Execution time, error rates, and pattern detection
- **✅ Analytics logging**: Special markers in Claude's MCP log for easy filtering and optimization insights
- **✅ Session-based tracking**: UUID-based session tracking with in-memory pattern analysis

#### Advanced Financial Analysis Tools (NEW)
- **✅ Complete Overview**: `get_complete_financial_overview(period)` - Single call combining 5 APIs:
  - Parallel execution: accounts, budgets, cashflow, transactions, categories
  - Intelligent summaries: transaction counts, income/expense totals, unique categories/accounts
  - Graceful error handling: Individual API failures don't break entire operation
  - Natural language periods: "this month", "last quarter", "this year"
  
- **✅ Pattern Analysis**: `analyze_spending_patterns(lookback_months, include_forecasting)` - Deep insights:
  - Multi-month trend analysis by category, account, and time period
  - Predictive forecasting based on 3-month rolling averages
  - Smart aggregations with confidence indicators
  - Account usage patterns and category performance metrics
  - Reports progress through an injected `Context` (`ctx.report_progress`)

#### Production Stability & Reliability Fixes (NEW)
- **✅ JSON-RPC Protocol Compliance**: All logging redirected to stderr to prevent stdout contamination
- **✅ Third-party Library Logging**: Configured aiohttp and monarchmoney to use stderr only
- **✅ Session Expiration Handling**: Clear error messages and recovery instructions for expired sessions
- **✅ Startup Error Prevention**: Eliminated all sources of stdout output during initialization
- **✅ Date Serialization Fix** (July 2025): Resolved critical JSON serialization errors in date handling
- **✅ Broken Pipe Error Handling** (July 2025): Comprehensive graceful shutdown and I/O error recovery
- **✅ Enhanced Date Parsing** (July 2025): Robust natural language parsing with multi-format fallbacks
- **✅ Dependency Updates** (July 2025): Updated to latest stable versions with security patches

### 🔄 REMAINING HIGH PRIORITY TASKS

#### 1. Enhanced Error Handling & Resilience
**Current State**: Basic error handling implemented, but can be improved
**Remaining Work:**
- Add retry logic with exponential backoff for network failures
- Implement circuit breaker pattern for API rate limiting
- Add specific exception types for different Monarch Money API errors
- Create MCP-compliant error response formatting with error codes

#### 2. Advanced Session Management
**Current State**: Basic session persistence with expiration handling
**Remaining Work:**
- Implement per-request session validation (currently only startup)
- Add automatic session refresh before expiration (proactive)
- Implement atomic file operations for session management
- Add session health monitoring and automatic recovery

#### 3. Real-time Data Caching & Performance
**Current State**: No caching implemented
**Remaining Work:**
- Add in-memory caching for frequently accessed data (accounts, categories)
- Implement Redis-based caching for multi-instance deployments: `uv add redis`
- Add cache invalidation strategies and TTL management
- Implement connection pooling for Monarch Money API requests

### 🔄 REMAINING MEDIUM PRIORITY TASKS

#### 4. Advanced Observability & Monitoring
**Current State**: Basic usage analytics and structured logging implemented
**Remaining Work:**
- Add OpenTelemetry metrics integration: `uv add opentelemetry-api`
- Implement health check tool for MCP clients
- Add correlation IDs for request tracing across tools
- Create performance dashboards and alerting

#### 5. Enhanced Financial Intelligence
**Current State**: Basic analysis tools implemented
**Remaining Work:**
- Add ML-based spending predictions and anomaly detection
- Implement category auto-classification for transactions
- Create budget vs. actual variance analysis with alerts
- Add investment performance tracking and portfolio analysis

#### 6. Advanced Tool Features
**Current State**: 19 core tools implemented
**Remaining Work:**
- Add bulk transaction operations (import/export)
- Implement transaction search with fuzzy matching
- Create automated bill detection and categorization
- Add goal tracking and savings recommendations

### 🔄 REMAINING LOW PRIORITY TASKS

#### 7. Code Architecture & Organization
**Current State**: Single file with 21 tools, comprehensive tests
**Remaining Work:**
- Split into modules: `auth.py`, `tools.py`, `models.py`, `config.py` (optional - current structure works well)
- Implement Pydantic Settings for configuration management
- Add plugin system for custom financial tools
- Create tool auto-discovery and registration system

#### 8. Developer Experience Enhancements
**Current State**: 42 comprehensive tests, type checking, structured logging
**Remaining Work:**
- Add integration tests with live Monarch Money API (optional)
- Create API documentation auto-generation from tool schemas
- Add development server mode with hot reloading
- Implement debugging tools and performance profilers

#### 9. Advanced MCP Features
**Current State**: Full MCP protocol compliance with FastMCP
**Remaining Work:**
- Add MCP resource endpoints for financial data exports
- Implement MCP prompts for guided financial workflows
- Create MCP sampling for transaction data exploration
- Add multi-server coordination for complex financial operations

## Updated Implementation Priority Order

### ✅ **COMPLETED PHASES**
1. **✅ Phase 1 (Critical)**: Type safety migration, MCP protocol compliance, security fixes - DONE
2. **✅ Phase 2 (Advanced Features)**: Smart batching, usage analytics, financial intelligence - DONE  
3. **✅ Phase 3 (Production Stability)**: JSON-RPC fixes, session handling, comprehensive testing - DONE
4. **✅ Phase 4a (Critical Resilience)** (July 2025): Date serialization fixes, broken pipe handling, dependency updates - DONE

### 🔄 **REMAINING PHASES**
4. **Phase 4b (Advanced Resilience)**: Retry logic, circuit breakers, connection pooling, caching
5. **Phase 5 (Intelligence)**: ML features, advanced analytics, financial insights
6. **Phase 6 (Ecosystem)**: MCP extensions, developer tools, architectural improvements

**Current Status** (December 2026 correctness backport): 635 offline tests pass and 11 live-account tests are skipped (4 existing warnings) on Python 3.13.5. The 26-tool fork retains its HTTP/session-only deployment, browser sign-in, private logging, write controls, and strict transaction-rule checks. Selected upstream fixes cover spending pagination, transfers, calendar dates, forecasting, mutation responses, and finite amounts; MCP SDK 2 migration and new upstream tools remain separate work.

## Upstream Library & Fork Landscape

**Last checked: `monarchmoneycommunity` row and our pin 2026-09-28; `hammem` and `keithah` rows 2026-06-30.** Update the dates and findings below whenever you re-analyze (see "How to keep this current").

This MCP server is a thin wrapper over a Python Monarch Money client. That client is a *fork of a fork*, so it's worth understanding the lineage:

| Repo | Role | Stars | Health (as of last check) |
|---|---|---|---|
| [`hammem/monarchmoney`](https://github.com/hammem/monarchmoney) | original parent | ~502 | **Still effectively abandoned.** Last commit 2025-11-03 (~8 months stale), not archived. Top open items are the same domain-change saga (`api.monarchmoney.com` → `api.monarch.com`); our fork already carries it. No new critical fixes we lack. Do **not** depend on this directly. |
| [`bradleyseanf/monarchmoneycommunity`](https://github.com/bradleyseanf/monarchmoneycommunity) | **what we use** | ~153 | **Most active fork by far.** `dev` HEAD `62bf8b1` (2026-09-25), ahead 2 / behind 1 vs `main`. Carries the domain fix, gql 4.0 fix, auth persistence, budget query fix, cookie-auth fallback, `upload_receipt_to_inbox`, and (newer than our pin) a native `get_transaction_rules`. PyPI `monarchmoneycommunity` 1.6.0. |
| [`keithah/monarchmoney-enhanced`](https://github.com/keithah/monarchmoney-enhanced) | sibling fork, **not used** | ~24 | **Gone stale** — last push 2026-01-17 (~5.5 months). Still the most feature-rich sibling (~126 public methods, service-oriented ~6,100 LOC + modules vs our single ~3,960-LOC file), on PyPI as `monarchmoney-enhanced` 0.11.0. The activity gap now favors cherry-picking from it over switching to it. |

**Our pin:** `pyproject.toml` → `[tool.uv.sources]` pins `monarchmoneycommunity` to a **specific commit SHA**, not a moving branch, for reproducible builds.
- **Pinned version: `c6904e4`**, an intentionally kept known-good commit (it was `dev` HEAD on 2026-06-30). As of 2026-09-28 it is **behind** upstream: `dev` HEAD `62bf8b1` is 79 commits ahead, and the pin is an ancestor of it (behind 0).
- **Newer upstream used only as a reference: `dev@62bf8b1`.** The transaction-rule tools copy its `get_transaction_rules` GraphQL into `server.py` and send it through the pinned library's `gql_call`, instead of bumping the pin.
- Upstream `jamiew/monarch-mcp` has moved its pin to `d30f285`. Bumping ours is a separate decision: re-run the full suite plus the opt-in live tests when doing it, and update the SHA *and* the comment in `pyproject.toml`.

**Unused capabilities in the fork we already depend on** (zero new dependencies — just need new `@mcp.tool()` wrappers in `server.py`): transaction tags (`get/set/create_transaction_tag`), `find_duplicate_transactions`, `get_transaction_details`, `get_cashflow_summary`, `get_subscription_details`, `get_credit_history`, `delete_transaction`, `create_transaction_category`, `update_account`, `request_accounts_refresh_and_wait`, and the newer `upload_receipt_to_inbox` (upload a receipt image → Monarch AI auto-categorizes/matches it).

**`keithah/monarchmoney-enhanced` (cherry-pick, don't switch):** has the bigger surface but is now stale (no push since 2026-01-17) and is **not** a strict superset — switching would lose our fork's `upload_attachment`, `upload_receipt_to_inbox`, `reset_budget`, flex-budget methods, and `get_credit_history`. Capabilities worth porting by lifting the isolated GraphQL queries from its `services/*.py` (ranked by value-per-effort; verify each against the live API, since its services layer is not always Monarch's real schema):
1. **Rules engine** — *partially ported (list, preview, create; see "Rules" above).* **Do not port rules from this fork**: its `services/transaction_service.py` uses a generic name/priority/isEnabled/conditions/actions schema that is not Monarch's live `TransactionRuleV2` schema (rejected during the rules work). For future rule update/delete/reorder: prefer the live-tested implementation in upstream `jamiew/monarch-mcp` (`update_transaction_rule` re-sends the full rule because updates are full-replace; `delete_transaction_rule` confirms by re-reading because the `deleted` flag is unreliable), keep this fork's `WRITE_TOOLS` gate / `require_tool_enabled` / `write_call` hardening, and use other captured clients (pulsemcp, robcerda, this fork's `monarchmoney.py`) only as corroboration.
2. **Net worth history + insights** (maps to "financial intelligence / investment performance" TODOs): `get_net_worth_history`, `get_insights`, `get_investment_performance`, `get_credit_score`. Isolated in `insight_service.py` / `investment_service.py`.
3. **Goals & Bills**: `get_goals`/`create_goal`/…, `get_bills` — small isolated query sets, common personal-finance value.

Skip porting enhanced's caching layer (`preload_cache`, cache metrics) and proactive-session methods (`validate_session`, `ensure_valid_session`) — our server is stateless-per-call, so importing that architecture isn't worth it; the CLAUDE.md caching TODO can be served in-process if needed.

### How to keep this current

Re-run this analysis periodically (e.g. quarterly, or when something breaks):
1. **Check our fork moved:** `gh api repos/bradleyseanf/monarchmoneycommunity/compare/main...dev` and compare `dev` HEAD SHA against our pinned SHA in `uv.lock`. Bump if meaningfully ahead.
2. **Check parent for new critical fixes:** `gh api 'repos/hammem/monarchmoney/issues?state=open&sort=reactions'` and the open PRs — verify our fork carries any new breaking-bug fixes.
3. **Check sibling forks:** `gh api 'repos/hammem/monarchmoney/forks?sort=stargazers'`. Diff method surfaces by downloading each fork's `monarchmoney/monarchmoney.py` and `comm`-ing the `def ` lists.
4. **Find unused wins:** diff the installed lib's public methods against the method names `server.py` passes to `api_call_with_retry(...)` — anything in the lib but not wrapped is a cheap new tool.
5. Update the **Last checked** date and the table above with what changed.

## Documentation References

**Keep These Updated Regularly:**
- **MCP Protocol**: https://modelcontextprotocol.io/llms-full.txt
- **MCP Python SDK**: https://github.com/modelcontextprotocol/python-sdk
- **Monarch Money API**: https://github.com/hammem/monarchmoney
- **MCP Server Examples**: https://github.com/modelcontextprotocol/servers
- Current stable MCP Protocol Version: "2025-11-25" (a newer draft exists that goes stateless and deprecates Sampling/Roots/MCP-logging — this server already logs to stderr, so it's well-positioned)
- This server uses structured tool output (outputSchema), tool/resource/prompt titles, resource templates, completions, and Context progress reporting (all 2025-06-18 features)
- Re-read all resources regularly to ensure compliance with any API or protocol changes
