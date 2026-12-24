## 0.7.3

### Changed

- Upgraded to `http_parser` 4.1.3 and removed the Patchwork build hook,
  dependency and RFC850 overlay ([#80](https://github.com/medz/oxy/issues/80)).
  Oxy still resolves two-digit `Retry-After` years using the full timestamp
  at the 50-year boundary. The minimum SDK remains Dart 3.12.

## 0.7.2

### Fixed

- RFC850 `Retry-After` dates now work on the first Flutter native compilation
  without relying on build-hook overlay ordering. The internal parser handles
  the complete 50-year cutoff and retains other date formats and fallback.
- Cancelling a response stream now interrupts an already pending body read
  through Web transport and read/total timeout wrappers, without waiting for
  more server data or mutating the caller's cancellation signal.
- Absolute total deadlines now cancel the source while the body subscription
  is paused. Regressions preserve paused read-idle budgets and reject expired
  total-deadline chunks before delivery.
- Clarified that request/response fields are final while headers and body
  consumption retain mutable state; copying headers does not replay a body.

### Added

- Reproducible public-API Flutter macOS/Web application qualification with
  observed socket closure, timeout/cancellation/client-reuse regressions,
  payload integrity, response buffering, and RFC850 retry delays.
- A Web application CI job and a public contract baseline for the 1.0 review.

## 0.7.1

### Fixed

- Read timeouts now interrupt stalled native and Web response-body reads,
  including when the total timeout is disabled, and preserve `TimeoutError`.
- Native cancellation now stops pending response-body reads after headers
  arrive, preserving `CancelError` and the caller's reason.
- Default native capability flags no longer advertise unexposed proxy/TLS
  configuration. Web request-streaming capability reflects its runtime probe.

### Added

- Documented transport capabilities, browser restrictions, cancellation,
  timeouts, and custom transport ownership, with live HTTP regressions on
  native, Node, and Chrome.

## 0.7.0

### Breaking Changes

- Raised the declared minimum Dart SDK to 3.12, matching the required
  `patchwork ^0.5.0` dependency. Published 0.6.0 already fails dependency
  resolution on Dart 3.10 and 3.11 despite declaring a 3.10 minimum.

### Changed

- The default non-Web user-agent is now the version-independent `oxy` rather
  than the stale `oxy/0.3.0`. Applications can continue to set their own
  versioned user-agent through `ClientOptions.userAgent` or explicit headers.
- CI now checks Dart 3.12.0 as well as stable.
- Added concrete qualification gaps and admission gates for 1.0.

### Fixed

- Native transport now replaces `dart:io`'s default user-agent when Oxy or
  the caller provides one, rather than appending a second identity.
- Added the required base URL to the README and cookbook policy examples so
  their relative `/missing` request demonstrates status handling correctly.

## 0.6.0

### Breaking Changes

- Reworked request `Body` as a direct `ht.Body` subclass. The Oxy-specific
  `BodyKind`, `Body.from*`, `Body.open()`, and request-body `contentLength`
  APIs, plus `BodyStreamFactory`, were removed; use the upstream `ht.Body` APIs
  such as `stream()`, `bytes()`, `text()`, `json()`, `clone()`, `size`, and
  `contentType`.

### Added

- Added local benchmark suites for baseline costs and real Oxy, `package:http`,
  and Dio HTTP client comparisons against a shared loopback server.

### Changed

- Upgraded to `ht ^0.6.0` and accept upstream `ht.Body` values directly as
  request bodies.
- Replayable request bodies are cloned for retry and preserved-method redirect
  attempts so each attempt consumes an independent `ht.Body`.

### Fixed

- Patched RFC850 `Retry-After` date parsing through the local
  `http_parser` provider overlay.

## 0.5.0

### Breaking Changes

- Reworked `Headers` as a direct `ht.Headers` re-export. Oxy-specific helpers
  such as `getAll`, `copy`, and `toMultiValueMap` are no longer available; use
  `entries()`, `Headers(headers)`, and `getSetCookie()` instead.
- Removed `Request.withHeader`; use `Request.copyWith(headers: ...)` with
  `Headers(request.headers)` when deriving requests with changed headers.
- Replaced Oxy's local cookie jar API with `ocookie 0.3.0` primitives.
  `CookieMiddleware` now creates an in-memory jar by default and accepts
  upstream `CookieJar`, `CookieStore`, and `CookiePolicy` inputs through named
  parameters.
- Removed Oxy's `MemoryCookieJar`, `parseSetCookie`, and cookie request-matching
  extension APIs in favor of upstream `ocookie` primitives.
- Removed deprecated `ClientOptions.networkMiddleware` and
  `RequestOptions.networkMiddleware`; pass attempt middleware through
  `middleware` instead.

### Changed

- Upgraded to `ht ^0.4.2` and aligned header normalization and iteration with
  Fetch semantics.
- Upgraded to `ocookie ^0.3.0` and delegated cookie normalization, matching,
  sorting, and storage to upstream `ocookie`.
- Removed `ht.Body` as an accepted Oxy body source; use stable data
  containers such as `Blob` instead.

## 0.4.0

### Breaking Changes

- Removed middleware presets; compose middleware explicitly from the built-in
  middleware types instead.
- Redesigned middleware around lifecycle capabilities. `Middleware.intercept`
  and `Next` were replaced by request, attempt, final response, error, and
  finally capability interfaces.
- Deprecated `ClientOptions.networkMiddleware` and
  `RequestOptions.networkMiddleware`; configure common middleware through the
  primary `middleware` list instead.

### Added

- Added public API Dartdoc, a cookbook, and checked examples for reusable API
  clients, policies, no-throw flows, middleware, testing, and body
  replayability.
- `CookieMiddleware` now works across redirects and retries from the primary
  `middleware` list.

## 0.3.0

### Breaking Changes

- Rebuilt Oxy around semantic core types: `Client`, `Request`, `Response`,
  `Headers`, `Body`, policy types, middleware, typed errors, and `Result`.
- Removed `ht.Request`/`ht.Response` as Oxy's public request model along with
  the old `Oxy`/`OxyConfig` API shape.
- Replaced the `safe*` method matrix with unified result flows:
  `Result.capture(...)`, `Client.sendResult(...)`, `Client.requestResult(...)`,
  and `fetchResult(...)`.
- Status handling now uses `StatusPolicy`; non-2xx responses throw
  `StatusError` by default.

### Added

- Built-in native, web, and test transports under Oxy's own single-package
  transport layer.
- `Context` with typed `Attributes` for middleware coordination.
- Replayability-aware `Body` and `ResponseBody` primitives.
- Selective `ht` body-helper integration for `Blob`, `FormData`, `Multipart`,
  and `URLSearchParams` without exposing `ht.Request`/`ht.Response` as Oxy's
  request model.
- Hardened cookie scope validation, cache revalidation, browser forbidden
  headers, timeout enforcement, retry draining, and error-body preview handling.
- Added client-level native/test redirect following, explicit web redirect-limit
  policy errors, JSON `null` request bodies, and stronger middleware error
  normalization.
- Application and network middleware layers.
- Policy-driven timeout, retry, redirect, and status behavior.
- `MockTransport` via `package:oxy/testing.dart`.

### Changed

- Native clients keep connections alive by default and expose explicit
  `Client.close()` lifecycle management.
- Middleware now works with immutable/copy-on-write requests instead of
  mutating shared request instances.
- Cache, cookie, auth, logging, and request-id features remain in the single
  package but sit behind the common middleware pipeline.

## 0.2.2

### Fixed

- Restored browser compatibility for non-stream request bodies by avoiding accidental request streaming on HTTP/1.1 endpoints.
- Preserved the intended web body transport mode for manual `send(Request(...))` calls and hardened invalid internal body-mode metadata handling.
- Added browser regression coverage for JSON POST requests and manual request-body mode handling.

## 0.2.1

### Fixed

- Raised the `ht` lower bound to `^0.3.1` to avoid resolving the broken `ht 0.3.0` release.
- Updated Oxy request construction to match the corrected `ht 0.3.1` `Request(Object? input, [RequestInit? init])` API.
- Refreshed README snippets and public API tests for the `ht 0.3.1` hotfix line.

## 0.2.0

### Breaking Changes

- Upgraded to `ht 0.3` and aligned Oxy request/response APIs with the new `ht` request and response semantics.
- Low-level request construction now follows the `ht 0.3` model, including `RequestInput.*`, `RequestInit`, `HttpMethod`, and `HeadersInit`-based inputs where applicable.
- Middleware now forwards and mutates the active `Request` instance instead of depending on copied request objects. Custom middleware that relied on copy-on-write behavior should update to mutate the provided request before calling `next`.
- Re-exported cookie types now follow `ocookie 0.2.0` two-state flag semantics. `Cookie.httpOnly`, `Cookie.secure`, and `Cookie.partitioned` now default to `false`, and `CookieNullableField.httpOnly`, `CookieNullableField.secure`, and `CookieNullableField.partitioned` are no longer available.

### Changed

- Upgraded dependencies to `ht ^0.3.0` and `ocookie ^0.2.0`.
- Updated examples, README snippets, and test coverage for the `ht 0.3` request construction model.
- Aligned transport, cache, logging, auth, request ID, and cookie middleware behavior with the latest `ht` header and response APIs.

### Fixed

- Preserved request `Cookie` header precedence over cookie jar values when merging cookies in `CookieMiddleware`.
- Kept cookie parsing aligned with `ocookie 0.2.0`, including explicit `Secure=false`, `HttpOnly=false`, and `Partitioned=false` flag handling.
- Removed unnecessary request copying inside the middleware pipeline while preserving request mutation behavior across built-in middleware.

## 0.1.0

### Breaking Changes

- Rewritten around `ht` with a middleware-first architecture.
- Removed adapter abstraction and old multi-package workspace layout.
- Removed deprecated subpackages and adapter APIs (`oxy_dio`, `oxy_http`, old `use(...)` adapter flow).

### Added

- Unified VM/Web transports with consistent request/response behavior.
- Middleware system with built-ins:
  - `AuthMiddleware`
  - `CookieMiddleware` + `MemoryCookieJar` (via `ocookie`)
  - `CacheMiddleware` + `MemoryCacheStore`
  - `LoggingMiddleware`
  - `RequestIdMiddleware`
- Official presets:
  - `OxyPresets.minimal(...)`
  - `OxyPresets.standard(...)`
  - `OxyPresets.full(...)`
- `safe*` APIs and `OxyResult` for no-throw flows.
- Rich request options: retry, timeout, abort signal, redirect policy, HTTP error policy.

### Changed

- Public API simplified to a single top-level package: `package:oxy/oxy.dart`.
- Examples, docs, and CI updated for the new architecture and browser coverage.

### Fixed

- Native/Web redirect semantics and redirect error handling alignment.
- Web request streaming compatibility (`duplex: 'half'`) and upload progress semantics.
- Cache behavior edge cases (`no-cache`/`no-store`, 304 revalidation merge safety, LRU bounds).
- Cookie expiration/path matching correctness and cross-platform request ID randomness.

## 0.0.4

- First public preview.
