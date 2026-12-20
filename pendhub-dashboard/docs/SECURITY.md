# PendHub Dashboard — Security

Phase 07 · API v2.0.0 · PRD 1.1 · Security design applicable to this standalone repository

## Browser and session

Dashboard React/Vite uses same-origin reverse proxy, HTTPS and exact portal origin. Keep access JWT only in JS memory (900 seconds) and refresh in host-only Secure HttpOnly SameSite=Lax cookie (seven-day absolute family). No persisted credential in localStorage, sessionStorage, service worker, IndexedDB, URLs or analytics. Fetch sets approved credentials/method and correct content type. Bootstrap `getCsrfContext` for `login`, `activateAccount`, requests using a pre-auth cookie and refresh/logout according to OpenAPI. Validate that all mutation flows that rely on cookies receive backend CSRF protection and exact Origin checks. Strip secrets from interceptors, browser errors, development tools output, route analytics and event payloads. Set Cache-Control no-store on private traffic and deny browser cross-origin by default.

`login` may return a scoped MFA challenge. Use `verifyMfaChallenge`, `beginMfaEnrollment`, `confirmMfaEnrollment` and recovery only with allowed proof/state. TOTP and activation proof never enter links/log. Show recovery codes once in the authenticated feature and remove them on navigation. Use anti-enumeration messaging for forgot/recovery. Step-up supports approved recent authentication and MFA for privilege actions. Metadata discrepancy on `approvePrivilegeRequest`, `executePrivilegeRequest` and protected user actions is a documented implementation gate. Render denied and pending-approval states.

## Refresh and revocation

Single-flight per tab, use Web Locks if available and BroadcastChannel for signals only. Never share raw JWT, cookie or identifiers across active accounts via broadcast. Refresh with attempt ID; on 409 REFRESH_COLLISION wait bounded and call `probeRefreshSession`. CURRENT permits one fresh attempt, ROTATED, unknown or unavailable confirmation leads to safe reauthentication. On 503 keep protected actions unavailable without interpreting it as evidence of account compromise. Retry only scoped safe reads or exact key mutations once where contract permits. Confirm changed mutation intent explicitly.

On logout, account change, revoke or terminal auth failure: cancel in-flight requests, reset UI and scoped query caches, revoke Blob URLs, clear sensitive staged data and secrets, ignore late results by session generation. Shared computers may not retain private responses. CSRF token/context is reset on session change. AccessRevoked UI reflects backend, never relies on local token TTL alone.

## Role-aware UI and form handling

`getMe` and API v2.0.0 canonical artifact inform role-aware buttons. UI guards improve navigation while backend enforces actual scope. Include actor/session/role and effective scope in query keys. Honor 404 absent/foreign uniformly, 403 denied, 409 state/version and 422 field error. Safe message and requestId only, map JSON Pointers to authorized fields. Never render server error/URL as HTML. Mutations send explicitly permitted dirty fields, the authoritative expectedVersion and correct idempotency key. Avoid optimistic success for approvals, quota, publication and corrections. NIS/NISN, account link, guardian data, health and protected fields are inaccessible for teacher write unless a future contract approves typed fields. Current teacher master write must remain unavailable. Students see own published grades only. Panitia scope is based on effective period and pathway.

## Editor, upload and sensitive data

Render typed CMS nodes via React escaping. No arbitrary HTML injection or URL scheme, scripts, custom CSS, active SVG or arbitrary iframe. Links route through a normalized validated destination and only managed media are previewed. Validate allowlisted content inputs, then enforce server DTO on save. Preview handoff POST to exact website origin with single-use scoped proof, no persistence, no query/hash token and no analytics. Show separate publish/delivery/purge states.

Authorized file intent sets purpose/MIME/size, uploads to backend gateway and waits for verified scan. Never automatically render unverified bytes. Download privately via scoped gateway, as attachment, no cached artifact or provider URL. Blob lifetime limited to usage. CSV import checks preview, scope and validation, then explicit confirm and replay key. Export only approved fields and safely encoded CSV. Redact sensitive data in screensharing and issue evidence using synthetic fixtures.

## Headers, tests and release

CSP allowlist fixed assets via hashes or scoped nonce, default-src none, bounded script/style/img/font/connect sources, frame-ancestors none, object-src none, base-uri none and form-action portal plus exact handoff website. Enforce no unsafe script, abuse telemetry redacted. School ops controls HTTPS, frame restrictions, referrer policy no-referrer on sensitive handoff and strict CORS. Test browser CSRF and cookie attributes, pure DOM rendering, cross-tab refresh/collision/late response, object/field deny, credential/recovery boundaries, expiry, mixed release, stale version, check-in receipt, secure attachment/cache and UI states in isolated synthetic fixtures. Pin compatibility/version/checksum for canonical release bundle described in this repository's API integration guide. No production approval until school release gate and security evidence are complete. [React browser DOM options](https://react.dev/reference/react-dom/components/common).

## Konsolidasi Phase 09

Axios terpusat mengatur request/cancellation. Aplikasi mengurus refresh single-flight/cross-tab dengan bounded recovery. Simpan access dan scoped proof hanya di memori. REV-009 selesai pada tingkat desain dan kontrak. Proof sekali pakai ke `reauthenticate` dan aksi target terikat scope, versi, sesi, fingerprint dan approval; backend tetap otoritatif. Pending/rejected/expired/conflict tidak merender perubahan privilege sebelum commit. Student/staff discovery bersifat self-scoped. Deny-by-default write master guru dan policy tambahan tetap berlaku. Verifikasi runtime belum dilakukan.

## Changelog Phase 09

API artifact 2.0.0 dan approval scoped CD-011/012/015/016/017.
