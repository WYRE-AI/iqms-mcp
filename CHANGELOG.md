# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Upgrade busybox in the container image to 1.38.0-r13 or later (`apk upgrade --no-cache busybox busybox-binsh` in the runtime stage). This clears CVE-2026-124747 (high), CVE-2026-38753 and CVE-2026-38755 (medium), and CVE-2025-60876 (low), which the `node:26-alpine` base still ships as busybox 1.38.0-r9.
- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Added
- Handler-invocation test coverage for all seven domain modules (boms, inventory,
  purchase-orders, quality, sales-orders, schedule, workorders): each exported
  tool handler is now invoked directly against a mocked `IqmsClient`, asserting
  both the outbound call shape (snake_case tool args mapped to the client's
  camelCase params) and the response mapping (raw client rows/records mapped
  into the tool's JSON text content), plus rejected-call and unknown-tool-name
  error paths. Previously only the tool *surface* (`getTools()` names/schemas)
  was exercised — the request-shaping and response-mapping logic inside every
  `handleCall` ran in production with zero test coverage.
- `tests/unit/server-dispatch.test.ts`: end-to-end coverage of `createServer()`'s
  `CallToolRequestSchema` handler over a real in-memory MCP transport —
  `iqms_navigate` (valid/invalid domain), `iqms_status` (with/without
  credentials), the domain-routing loop, the try/catch that maps a thrown
  handler error into an `isError` result instead of rejecting, and the
  unknown-tool-name fallback. None of this dispatch/routing logic was
  previously invoked by any test.

### Fixed

- **The HTTP transport no longer exits on a malformed request (WYREAI-741).** The request
  target was parsed against the client-supplied `Host` header, and a value that does not parse
  (or a target such as `//`) threw inside the request listener before authentication. The
  target is now parsed against a fixed base, so `Host` is no longer consulted, and a target
  that still cannot be parsed gets a `400` JSON response while the server keeps running.

- **The published container could not start at all**: `ERR_MODULE_NOT_FOUND` for
  `@wyre-technology/node-iqms/dist/index.js`, so `iqms-mcp` crash-looped on every
  deploy. The SDK was declared as a git dependency
  (`github:wyre-technology/node-iqms#main`), and the SDK builds its `dist/` in a
  `prepare` script — which `npm ci --ignore-scripts` (the Dockerfile's install
  step, correctly used to avoid a premature build) skips. The dependency now
  resolves from GitHub Packages (`^1.0.1`), where `dist/` ships prebuilt in the
  published tarball. Added the `.npmrc` that scope needs.

### Added
- Initial scaffold of `iqms-mcp` server.
- Decision-tree navigation tools (`iqms_navigate`, `iqms_status`).
- Read tools across seven domains: work orders, inventory, BOMs, sales orders,
  purchase orders, schedule, quality.
- Write tools (workorders create / post production, inventory adjust, NCR create)
  that route through the WebAPI driver and return clear errors when the WebAPI
  module is not licensed.
- Stdio transport (local plugin mode) and Streamable HTTP transport (gateway mode)
  with per-request server lifecycle.

### Fixed
- `/health` liveness endpoint now returns an unconditional `200` instead of `503`
  when no credentials are present. An Azure Container Apps liveness probe carries
  no credentials, so the previous credential-gated status code caused the
  container to crash-loop. Credential detail is retained in the response body
  (`status`, `credentials`) for diagnostics only.
- `getClient()`'s per-tenant Oracle pool cache now stores the in-flight
  `Promise<IqmsClient>` instead of the resolved client. Previously, two
  concurrent requests for the same brand-new tenant credentials (a cold
  start) could both miss the cache before the first `IqmsClient.create()`
  resolved, each opening its own Oracle connection pool; the second cache
  write silently overwrote the first, orphaning a pool that was never
  closed. Callers now single-flight onto the same in-flight creation, and a
  failed creation removes its cache entry so the next call retries instead
  of caching a permanent rejection. No change to steady-state pool reuse or
  cross-tenant isolation semantics.
