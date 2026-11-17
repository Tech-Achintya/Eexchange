# EExchange Backend — Architecture, Flow & Learning Report

This report maps the backend of the EExchange project (`backend/`, Java 21 + Spring Boot 3) as it exists in code:
what each file does, what each method does, where the custom annotations live and work, how the AI moderation
pipeline is wired, and how filters / interceptors / resolvers combine in the request path.

---

## 1. Big picture

```
HTTP request
  → RequestIdFilter              (logging / tracing id)
  → AuthRateLimitFilter           (public auth routes only)
  → JWTfilter                     (auth + user status + revocation checks)
  → Spring Security               (rules, CORS, CSRF off, stateless)
  → RateLimitInterceptor          (per-endpoint @RateLimit rules)
  → Argument resolvers            (@CurrentUser, @CurrentAdmin)
  → Controllers                   (REST endpoints)
  → Services                      (business logic)
  → Repositories / Cache / Redis / DB / S3 / Email / AI
  → response
```

Numbers as implemented in code:

| Metric | Value |
|---|---|
| Java files | ~167 in `backend/src/main/java` |
| JPA entities / repositories | 10 / 10 (plus 1 custom audit repository) |
| DTOs | 45 |
| REST controllers | 14 |
| REST endpoints (`@GetMapping/@PostMapping/...`) | **43** |
| Service classes | 41 |
| Flyway migrations | 3 (`V1` schema, `V2` seed, `V3` additive) |
| Tables | 11 |
| Test classes | 42 |
| Async executors | 2 (`emailTaskExecutor`, `moderationTaskExecutor`) |
| Scheduled jobs | 2 (`ModerationRetryJob`, `TempBlockExpiryJob`) |
| Redis concerns | OTP, password-reset, lockout, token revocation, user status, feed cache/version, rate limiting, moderation locks |

---

## 2. Bootstrap / wiring

File: `backend/src/main/java/com/eexchange/backend/BackendApplication.java`

- `@SpringBootApplication`
- `@EnableCaching`, `@EnableAsync`, `@EnableScheduling`
- `@EnableJpaRepositories(basePackages = { "com.eexchange.backend.Repository", "com.eexchange.backend.Audit" })`
  → registers the custom JPA fragments, e.g. `AuditEventRepositoryImpl` (implements `AuditEventRepositoryCustom`,
  backed by JPA Criteria for paginated, filterable audit queries).

### 2.1 Configuration classes (package `com.eexchange.backend.Configuration`)

| Class | Responsibility |
|---|---|
| `SecurityConfig` | SecurityFilterChain, CORS allow-list, public/protected rules, exception handlers, BCrypt, AuthenticationManager |
| `WebMvcConfig` | Adds argument resolvers (`CurrentUserArgumentResolver`, `AdminArgumentResolver`) and registers `RateLimitInterceptor` |
| `AsyncConfig` | `emailTaskExecutor` (core 2, max 4, queue 100) and `moderationTaskExecutor` (core 2, max 4, queue 200) |
| `StorageConfig` | Storage port wiring (S3 implementation in prod, local in dev) |
| `Cache` | `FeedCacheProperties`, `RedisLuaScripts`, `CollegeFeedVersionService`, `FeedCacheService`, `FeedCacheKeyBuilder`, etc. |
| `Filters` | `RequestIdFilter`, `AuthRateLimitFilter`, `JWTfilter` |
| `Interceptors` | `RateLimitInterceptor` |
| `CustomAnnotations` | `RateLimit`, `RateLimits`, plus `@CurrentUser`, `@CurrentAdmin` |
| `RedisRateLimiter` | `consume(key, limit, windowSeconds) → RateLimitResult(allowed, retryAfterSeconds)` using Redis Lua |
| `Exception` | `RateLimitExceededException`, `RedisUnavailableException`, `RedisFailureSupport` |

---

## 3. Complete request lifecycle (layer by layer)

### 3.1 Security filter chain

`SecurityConfig.securityFilterChain(HttpSecurity http)`:

- CORS from `app.cors.allowed-origins` (comma-separated allow-list; trailing slash stripped; credentials enabled;
  no wildcards). Methods: GET/POST/PUT/PATCH/DELETE/OPTIONS. Headers: Authorization, Content-Type, X-Request-ID.
- CSRF disabled; sessions stateless; exceptionHandling → 401 entry point (`WWW-Authenticate: Bearer`) and 403
  access-denied handler; error responses written as the standard `ApiResponse` JSON via ObjectMapper.
- Public routes:
  - `/actuator/health` (public health check)
  - `/api/auth/**`, `/api/admin/auth/**` (auth entry points)
  - `GET /api/colleges`, `GET /api/categories` (public catalog)
- Protected: `/api/admin/**` requires authority `ROLE_SUPER_ADMIN` or `ROLE_MODERATOR`; **all others** authenticated.

Filter registration order (commented + code):

1. `AuthRateLimitFilter` — rate limit on auth routes
2. `JWTfilter` — token/status/revocation checks

### 3.2 Filters (order of execution)

#### RequestIdFilter — `backend/src/main/java/com/eexchange/backend/Configuration/Filters/RequestIdFilter.java`
- `@Order(Ordered.HIGHEST_PRECEDENCE)`, extends `OncePerRequestFilter`.
- Reads `X-Request-ID` header, validates `^[A-Za-z0-9-]{8,64}$`, else generates UUID hex.
- Puts into MDC (`requestId`) and echoes back on the response.
- Cleanup in `finally`.

#### AuthRateLimitFilter — `.../Configuration/Filters/AuthRateLimitFilter.java`
- `@Component`, extends `OncePerRequestFilter`, **not** added via Security chain manually — it is added in
  `SecurityConfig` via `addFilterBefore(authRateLimitFilter, jwtFilter.class)`, so it runs before the JWT filter.
- `shouldNotFilter`: skip `OPTIONS`, and skip when path does not start with `/api/auth/` or `/api/admin/auth/`.
- Key: `ratelimit:auth:ip:<remoteAddr>:<path with '/' → '_'>` — one bucket per auth route so a login attack can't
  consume OTP/reset budget and login budget together.
- Consumes `app.security.auth-rate-limit-per-minute` (default 20) per 60 s window via `RedisRateLimiter`.
- Exceeded → `429` + `Retry-After`; Redis failure → `503` (`RedisFailureSupport.writeServiceUnavailable`).

#### JWTfilter — `.../Configuration/Filters/JWTfilter.java`
- `@Component`, extends `OncePerRequestFilter`, `shouldNotFilter` for `/api/auth/**` and `/api/admin/auth/**`.
- `doFilterInternal`:
  - No `Authorization: Bearer ...` → continue chain (security rules decide 401/403 later).
  - Token = substring after `Bearer `.
  - If admin path (`/api/admin` or `/api/admin/...`) → `authenticateAdmin(token, ...)` else `authenticateUser(...)`.
  - Failure → `401` JSON error.
  - Success → `filterChain.doFilter(...)` and Spring Security has an authenticated context.
- `authenticateAdmin`: extract `adminId` from admin JWT → `AdminRepository.findById` → check active → build
  `AdminPrincipal(adminId, username, role)` → `UsernamePasswordAuthenticationToken` with authority
  `ROLE_<ROLE>` (e.g. `ROLE_SUPER_ADMIN`, `ROLE_MODERATOR`).
- `authenticateUser`: extract username/userId → `UserStatusCache.key(userId)` lookup in Redis → DB fallback →
  `TEMP_BLOCKED` window check via `blockedUntil`; then **token revocation cutoff** from
  `TokenRevocationService.KEY_TOKENS_VALID_AFTER + userId` in Redis → compare with token `iat` → `JWTutil.validateToken`
  → build `UserPrincipal(userId, username, collegeId)` → set SecurityContext authentication.

### 3.3 Interceptor (custom `@RateLimit`)

- `WebMvcConfig.addInterceptors` → `registry.addInterceptor(rateLimitInterceptor)`.
- `RateLimitInterceptor.preHandle(request, response, handler)`:
  - Only proceeds for `HandlerMethod` instances.
  - Finds merged repeatable `@RateLimit` annotations via `AnnotatedElementUtils.findMergedRepeatableAnnotations`.
  - For each: name defaults to `beanType.methodName`; identifier resolved by scope:
    - `IP` → `ip:<remoteAddr>`
    - `USER` → principal-based (`user:<id>` / `admin:<id>`), fallback `ip:<remoteAddr>`
  - Key: `ratelimit:<name>:<identifier>`; consume via `RedisRateLimiter.consume(key, limit, windowSeconds)`.
  - Denied → throw `RateLimitExceededException("Action rate limit reached. Please try again shortly.", retryAfterSeconds)`.
  - Redis failure → throw `RedisUnavailableException` (mapped to 503).
- Registered via `WebMvcConfigurer`, so it sits **after** the security chain but **before** the controller
  (interceptors run before handler invocation, after filters/security).

### 3.4 Custom annotations

Package: `com.eexchange.backend.Configuration.CustomAnnotations`

| Annotation | Purpose | Used on |
|---|---|---|
| `@RateLimit` | Declarative rate limit on a controller method | `@PostMapping`/`@GetMapping` etc. on mutating endpoints (e.g. `posts-create-day`, `posts-create-minute`, `posts-update`, `interests-create`, `posts-report`, …) |
| `@RateLimits` | Container annotation for repeatable `@RateLimit` grouping | Same methods (repeatable semantics) |
| `@CurrentUser` | Injects `UserPrincipal` from the current security context into a controller method param | e.g. endpoints needing the current user id |
| `@CurrentAdmin` | Injects `AdminPrincipal` from the current security context into a controller method param | e.g. admin endpoints needing the acting admin |

Resolvers (registered in `WebMvcConfig.addArgumentResolvers`):
- `CurrentUserArgumentResolver.supportsParameter` → annotation `@CurrentUser` + param type `UserPrincipal`; resolves from SecurityContext.
- `AdminArgumentResolver.supportsParameter` → annotation `@CurrentAdmin` + param type `AdminPrincipal`; resolves from SecurityContext.
- Because both use annotations and distinct principal types, they don't collide.

### 3.5 Security + exception handling behaviour

- Public: health, auth entry points, public GET catalog.
- Everything else authenticated; admin sub-path requires super admin / moderator.
- Errors: `GlobalExceptionHandler` maps domain exceptions to JSON; rate-limit exceptions to 429/503 with `Retry-After`.

---

## 4. Learning journey — authentication

### 4.1 `AuthController` and `AuthService`

`AuthController` (`/api/auth`) — public, method-level rate limits where applicable:
- `signup`, `verify-otp`, `resend-otp`, `login`, `forgot-password`, `validate-reset-token`, `reset-password`.

`AuthService` public methods and purpose:

1. `validateResetToken(String token)` — checks the reset token in Redis against user, expiry, single-use state.
2. `signup(SignupRequest)` — validate college match (`CollegeDomainService.CollegeMatchResult`), persist user,
   stash pending-signup payload in Redis (`pending:signup:{email}`) until OTP verifies; returns college name.
3. `verifyOtp(VerifyOtpRequest)` — drives OTP flow: `OtpService.generateAndSendOtp` → `OtpService.verifyOtp`; on success
   completes pending signup (creates user with password, status), issues JWT.
4. `login(LoginRequest, clientIp)` — lockout check, user status, password BCrypt verify, issue JWT, respond.
5. `forgotPassword(ForgotPasswordRequest)` — validate email, caps, cooldown, create single-use token (15 min, TTL from
   `app.password-reset.ttl-seconds`), send reset email via `EmailService`; on send failure releases cooldown.
6. `resetPassword(ResetPasswordRequest)` — validate token, reset password, revoke all sessions
   (`TokenRevocationService.revokeAllTokens`), respond success.
7. `resendOtp(ResendOtpRequest)` — cooldown + hourly caps → `OtpService.generateAndSendOtp`.

### 4.2 OTP journey

`OtpService`:
- `generateAndSendOtp(email, purpose)`:
  1. hourly counter check (`otp:hourly:{purpose}:{email}`, Lua INCR+TTL, cap `app.otp.hourly-max`);
  2. cooldown via `SET NX EX` on `otp:cooldown:{purpose}:{email}` (30 s), returning remaining wait on denial;
  3. generate 6-digit OTP (`SecureRandom`);
  4. store **SHA-256 hashed** OTP (`otp:{purpose}:{email}`, TTL `app.otp.ttl-seconds` = 900 → 15 min);
  5. increment hourly counter;
  6. reset attempts key;
  7. send email (`EmailService.sendOtpEmail`, HTML includes `ttlMinutes(otpTtlSeconds)` → "valid for 15 minutes").
- `verifyOtp(...)`: hash lookup, attempt count, expiry check, single-use consume, then finish signup/login-adjacent flow.

### 4.3 Password reset journey

- `forgotPassword`: keys `pwd_reset:token:{token}` (single-use, TTL = `app.password-reset.ttl-seconds` = 900), `pwd_reset:cooldown:{email}` (30 s), `pwd_reset:hourly:{email}`; sends link built from `app.password-reset.base-url`.
- `validateResetToken(token)`: Redis token lookup.
- `resetPassword`: validate → reset password (BCrypt) → revoke sessions via token cutoff (`user:tokens-valid-after:{userId}`, TTL = JWT expiry) → delete token.

### 4.4 Supporting security pieces

- `JWTutil`: sign/validate; student token TTL = 10 h (`APP_JWT_EXPIRY_MS`), admin = 2 h; carries userId, username, collegeId, iat.
- `UserStatusCache`: Redis status key + TTL; fallback to DB on Redis failure; handles ACTIVE/TEMP_BLOCKED/PERM_BLOCKED and `blockedUntil`.
- `TokenRevocationService`: stores per-user cutoff epoch-millis (`user:tokens-valid-after:{userId}`) with TTL = JWT expiry; JWT filter enforces `iat >= cutoff`.
- `LoginLockoutService`: `login:fail:{identifier}` hash counters; 5 failures → 900 s lockout (via `APP_LOGIN_*`).
- `CustomUserDetailsService` + `JWTfilter`: load user, validate token, map to `UserPrincipal`.

### 4.5 Admin authentication

- `AdminAuthController` (`/api/admin/auth`) public; `AdminLoginRequest`; `AdminService`-side admin login issues
  admin JWT with `AdminPrincipal(id, username, role)`.
- Admin tokens flow through the same `JWTfilter` via the admin branch, require admin to be active.
- `@CurrentAdmin` resolver supplies `AdminPrincipal` to admin controllers/services.

---

## 5. Rate limiting — implementation map

- **Annotations**: `@RateLimit(name, limit, windowSeconds, scope)` / `@RateLimits`, placed on controller methods
  (e.g. `@RateLimit(name = "posts-create-day", limit = 10, windowSeconds = 86400, ...)`).
- **Interceptor**: `RateLimitInterceptor.preHandle` → annotation discovery → identifier resolution →
  `ratelimit:<name>:<identifier>` key → `RedisRateLimiter.consume` → deny/throw.
- **Filter**: auth-only limit: `ratelimit:auth:ip:<ip>:<route>` limit 20/min.
- **Redis**: `RedisLuaScripts.RATE_LIMIT_WITH_TTL` (INCR + EXPIRE + return count/TTL); failures → 503 via
  `RedisFailureSupport` / `RedisUnavailableException`.
- **Error**: `RateLimitExceededException` → 429 with `Retry-After`.

---

## 6. Feed & caching journey

- Endpoint: `PostController` feed path → `PostQueryService.getFeed(...)`.
- Steps:
  1. User + collegeId from `@CurrentUser` principal (college comes from DB user, never from JWT).
  2. Normalize page/size/sort before cache lookup; invalid sorts fail early.
  3. `CollegeFeedVersionService.version(collegeId)` → read `feed:version:college:{id}` (default 1) from Redis.
  4. `FeedCacheService.get(version, ...)` → build key via `FeedCacheKeyBuilder`; on hit → deserialize
     `PageResponse<PostCardResponse>`; on miss/Redis error → DB path (fail-open).
  5. On miss: `PostRepository.findFeed(...)` (with `@EntityGraph(category, user)`, JPQL with filters:
     college, status `APPROVED`, `expiresAt > now`, category, `like` search, min/max price; count query too) → images
     → `FeedCacheService.put(...)` → set with TTL (default 3600, capped by earliest post expiry; skip if below 60 s
     min TTL; skip empty pages).
  6. Cache write: `SET NX EX lock:<key> 5s` with UUID token; `SET key json TTL`; release via Lua
     `RELEASE_LOCK` (token compare + DEL). Failures swallowed (fail-open).
- Invalidation: `PostService` bumps college feed version via `CollegeFeedVersionService.incrementVersion`, invoked
  **after commit** (`TransactionSynchronization.afterCommit`) so no stale snapshot is served; only visible transitions
  (e.g. moderation → APPROVED) bump; retry/reject/manual-review/delete don't.

---

## 7. Admin & moderation journey

### 7.1 Admin endpoints / services

- Controllers: `AdminAuthController` (`/api/admin/auth`), `AdminUserController` (`/api/admin/users` w/ block/unblock),
  `AdminPostController` (`/api/admin/posts` w/ delete), `AdminModerationController` (`/api/admin/moderation`:
  queue/approve/reject/requeue), `AdminReportController` (`/api/admin/reports`), `AdminAuditController`
  (`/api/admin/audit-log`).
- Guards: `/api/admin/**` → `SUPER_ADMIN` or `MODERATOR`; `@CurrentAdmin` resolver injects `AdminPrincipal`.
- Audit: `AuditService.logSystem(action, targetType, targetId, reason, metadata)` → `AuditEvent` persisted via custom
  repository (`AuditEventRepositoryImpl`, Criteria-based paged query); actions include block/unblock/delete/approve/
  reject/requeue/manual-review/report resolution etc.

### 7.2 AI moderation pipeline (end to end)

Entry points (both converge on `PostModerationProcessor.process(postId)`):

1. **Post-create path**: `PostService.create` → publishes `PostCreatedEvent(postId)` → listener
   `PostCreatedEventListener.onPostCreated` is `@Async("moderationTaskExecutor")` +
   `@TransactionalEventListener(phase = AFTER_COMMIT)` → `PostModerationProcessor.process`.
2. **Retry path**: `ModerationRetryJob` `@Scheduled(fixedDelayString = "${moderation.job-delay-ms:60000}")` scans
   pending posts, checks budget (`ModerationBudget`), batch size (`MODERATION_JOB_BATCH_SIZE=5`), then processes.

`PostModerationProcessor.process(postId)`:

1. Distributed lock: Redis `moderation:lock:{postId}` via `SET NX EX` (TTL 120 s), UUID token, release via Lua.
2. `readSnapshot(postId)` — wrapped in its own `TransactionTemplate`; requires status `PENDING_REVIEW`;
   respects `ModerationProperties.maxAttempts`; builds fingerprint (title + description + ordered image keys via
   `position`) and `ModerationService.PostModerationContext` (id, title, description, price, image URLs via
   `StorageService.publicUrl`).
3. No transaction held during AI call (comment says so) → `moderationService.review(context)` → OpenRouter service.
4. `applyVerdict(postId, fingerprint, result)` — wrapped in a second `TransactionTemplate` + `findByIdForUpdate` row
   lock; re-check status and **content fingerprint** (if changed during review → discard verdict); budget exhaustion
   (`DEFERRED`) → no write; outcomes:
   - `APPROVED` → set `APPROVED` (or `HIDDEN` if user blocked) → bump feed version.
   - `REJECTED` → if attempts >= max → `MANUAL_REVIEW` else `REJECTED` + rejection reason.
   - `RETRY_LATER` → stay `PENDING_REVIEW` or move to manual review at max.
   - Store `aiReviewResult` / `manualReviewResult` in fixed schema (model, promptVersion, verdict, code, failure,
     attempts, timestamps; no free-form model text persisted).

`OpenRouterModerationService`: calls the vision-language model (images + text), `ModerationVerdictParser` parses
verdicts into `APPROVED / REJECTED / RETRY_LATER / DEFERRED`; `ModerationBudget` enforces daily budget; retry backoff
(5/15/60 min) and `MODERATION_JOB_BATCH_SIZE`.

Admin moderation endpoints: approve / reject / requeue — applied through the same processor semantics.

---

## 8. Filters vs interceptors vs resolvers vs security — where each fits

| Component | Type | Runs | Purpose |
|---|---|---|---|
| `RequestIdFilter` | `OncePerRequestFilter` (`@Order` HIGHEST_PRECEDENCE) | In security chain | MDC + `X-Request-ID` for log correlation |
| `AuthRateLimitFilter` | `OncePerRequestFilter` (@Component, registered via security) | Before JWT | Auth-route rate limit |
| `JWTfilter` | `OncePerRequestFilter` (@Component, security) | After auth rate limit, before auth filters | Token + status + revocation validation, sets SecurityContext |
| `RateLimitInterceptor` | `HandlerInterceptor` (registered via WebMvcConfig) | After security chain, before controller | `@RateLimit` method rules |
| Argument resolvers | `HandlerMethodArgumentResolver` (`@Component`, via WebMvcConfig) | During handler invocation | `@CurrentUser`, `@CurrentAdmin` from SecurityContext |

Key design point: **filters operate at the servlet/security layer** (before security rules), **interceptors operate
at the MVC handler-mapping layer** (after security), and **resolvers supply typed principals** during argument
resolution. Rate limiting therefore exists in both places because auth routes are permit-listed (no security
authentication exists yet) while business endpoints require authentication.

---

## 9. How the whole system works together — the three most important flows

### Flow 1 — Signup → OTP → Login

```
Client
 → POST /api/auth/signup
   → Security: permitAll → AuthRateLimitFilter (bucket) → JWTfilter (skip auth path) → permitAll OK
   → RateLimitInterceptor (if annotated)
   → AuthService.signup → college validation, persist user, pending:signup:{email}
 → POST /api/auth/verify-otp
   → AuthRateLimitFilter → OtpService.generateAndSendOtp (cooldown/TTL/hash/email) → verifyOtp (consume, create user, issue JWT)
 → POST /api/auth/login
   → AuthRateLimitFilter (auth bucket) → JWTfilter (status/cutoff/validate) → AuthService.login (lockout, BCrypt, JWT)
 → protected endpoints
   → AuthRateLimitFilter (skip) → JWTfilter (full checks) → RateLimitInterceptor (@RateLimit) → @CurrentUser → service
```

### Flow 2 — Post create → AI moderation → feed update

```
POST /api/posts (multipart, authenticated)
 → security + rate limit + @CurrentUser
 → PostService.create → commit → publish PostCreatedEvent (AFTER_COMMIT)
   → PostCreatedEventListener.onPostCreated: @Async(moderationTaskExecutor) + AFTER_COMMIT
     → PostModerationProcessor.process(postId)
       → redis lock → readSnapshot (tx) → moderationService.review (AI, no tx) → applyVerdict (tx + row lock)
       → on APPROVED: increment college feed version (afterCommit) → feed cache key changes → next read is a miss → repopulate
 → response
Retry (job): @Scheduled 60 s → pick PENDING posts (budget/batch/lock) → processor
```

### Flow 3 — Admin action

```
Admin login (public) → JWTfilter admin branch → /api/admin/** requires ROLE_SUPER_ADMIN/MODERATOR
 → @CurrentAdmin → AdminModerationController → AdminModerationService → processor/audit/admin repo
 → audit log write → feed version bump when moderation outcome is visible
```

---

## 10. Failure handling & engineering decisions worth noting

- Cache fail-open: read/write Redis errors → fall back to DB (or skip write).
- Token cutoff fail-closed: Redis unavailable while reading cutoff → 503 (fail closed, per design).
- Auth rate limit Redis failure → 503.
- Moderation: no DB tx held during external AI call; re-checks fingerprint before applying verdict; budget
  exhaustion defers rather than counting as an attempt.
- Lock TTLs: moderation lock 120 s, feed fill lock 5 s, all via token-verified Lua release.
- Transaction synchronization used for after-commit cache version bump and event publishing.

## 11. Learning takeaways

1. **Filter vs interceptor vs resolver vs security** is a layered mental model: security is the gate, filters add
   behavior around the security chain, interceptors add behavior around handler mapping, resolvers extract typed
   principals.
2. **Rate limits on permit-listed auth routes** must live in a filter (no authentication yet); rate limits on
   authenticated business routes are natural for method interceptors → hence both.
3. **Async + AFTER_COMMIT** lets post-write workflows (moderation) run without holding DB transactions open.
4. **Lock + fingerprint + transactional re-checks** make async moderation safe against edits and concurrent runs.
5. **Cache invalidation via version keys** (not deletes) plus after-commit bumps avoids the stale-read and
   delete-storm problems.
6. **Redis as a state store** (not just cache) for OTP/lockout/rate-limit/revocation tokens is what keeps the
   attack-surface and state consistent at low cost.

---

*Report generated from code in `backend/src/main/java` and `backend/src/main/resources` (Nov 2025–2026). Numbers
reflect the implementation as committed; secrets and live values are intentionally not included.*
