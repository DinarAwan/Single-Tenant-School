# PendHub Website Template 1 — Security

Phase 07 · API public v2.0.0 · PRD 1.1 · Standalone deployment baseline

## Deployment and trust boundaries

Website Next.js operates on school-owned origin, separately from portal. SSR uses only allowlisted backend origin with scoped private integrations. Public runtime validates the pinned `openapi-public.yaml` artifact from the PendHub API Contract v2.0.0 release and its checksum. Only server modules handle secret env, workload credentials, preview state and delivery keys. No server config or private payload in client bundles, props, hydration, RSC/HTML, sitemap, SEO/OG, analytics or browser logs. Private CMS/public projections are distinguished even for admin browsers. A Next route or Node runtime never grants PostgreSQL access.

## Public rendering, appearance and URLs

Use schema-validated public DTO and approved render state. Map TEXT, HEADING, LINK and MEDIA through fixed components and escaping, with no arbitrary HTML, scripts, inline events, CSS, SVG active or iframes. Unknown fields do not expand render behavior. All external links are normalized HTTPS allowlisted by school policy, explicit CTA origin for SPMB, no credentials, executable or protocol-relative URLs; no automatic fetch of editor-supplied URL. Dynamic slugs strict with canonical local paths, safe redirect targets and denied unrecognized aliases. Use installed manifest and semantic colour defaults, validate HEX and contrast, and render logo/favicon only from approved media gateway. Allowlist image origin/variants and prevent Next optimizer from bypassing active asset revoke. Restrict service egress to known destination and approved addresses, deadlines and size budgets. No arbitrary redirects or remote media requests.

## Headers and isolation

HTTPS canonical host, CSP default none, scripted paths use nonce or pinned hashes, styles from known build sources, img-src managed approved origin, font-src controlled assets, connect-src approved origins, frame-ancestors/object-src/base-uri none, form-action exact destinations. Production config avoids unsafe script execution. Separate and audit CSP for Swagger (if segregated), preview no-store/noindex/no-referrer and private integration origin. Set nosniff, appropriate Permissions-Policy and exact referrer behavior. Accept trusted forwarded headers only from the school proxy.

## Preview

Dashboard POSTs single-use scoped proof to `handoffWebsitePreview` on exact allowlisted website origin. Server redeems via `redeemPreviewGrant`, then redirects to an approved clean route and uses isolated host-only Secure HttpOnly short-lived preview cookie. Proposed grant TTL two minutes and session five minutes. `getScopedPreview` checks original session, revision and live scope for each view. No query token or referrer leakage, analytics, shared caches/ISR/CDN, SEO, sitemap or public HTML. Treat expired, unknown and revoked previews as same safe absence. Public build does not import preview inputs into static generation.

## Publication and fail-safe cache

Backend commits content pointer/tombstone, epoch and outbox together. Web receives `receivePublicationEvent` on private ingress and verifies HMAC of raw body/timestamp using approved key ID, bounded time, event ID/fingerprint, allowlisted schema and epoch. Exact duplicates reuse receipt, stale events may purge scope without restoring older content. Record delivery independently from purge. Ack `recordPublicationPurge` only after verifying actual cache layers, paths and derivatives at the scope epoch.

Before using a local cache read `getPublicPublicationHead` from primary per dependency and compare epoch/revision. Published ordinary data cached server-side at most five minutes proposal only when authoritatively current. Withdrawn/missing → 404. Unavailable head/pointer or incomplete evidence → 503; do not serve unverifiable stale cached data. Read-time gateway denies new requests against revoked asset, including optimizer/variants and metadata references. Revalidation purges managed paths, sitemaps, page/data, OG and derivative caches. Already delivered bytes and active stream cutoff remain operational risk.

## SEO, defacement and verification

Build canonical/metadata/sitemap/structured data from approved safe DTOs only. Monitor new external links, hidden or unexpected DOM, redirect chain, title/OG/canonical/sitemap, public path allowlist, build digest, DNS and cert changes. Alert editorial and school incident leads. Preserve safe snapshots without opening suspicious links. Hold affected publish permissions, revoke relevant credentials, restore trusted content/artifact, purge caches and verify public rendering plus metadata/URL integrity. Keep school ownership and recovery contacts.

Verify fixtures for SSR/DOM escape, safe URLs, CSP, appearance fallback, public privacy, HMAC/dedupe/epoch, single-use preview, revoked cache and derivatives, 404 vs 503, search/SEO and publication recovery. Isolated school release tests use synthetic data. Confirm deployment constraints, acceptable stream residual and monitored failure modes before release. [Next.js data security](https://nextjs.org/docs/app/guides/data-security).

## Konsolidasi Phase 09

CD-022 mengesahkan no-store/noindex, revision-bound single-use preview, workload scoped audience, signing HMAC per sekolah/environment dan deduplication. Uji provider/ingress dan end-to-end matched purge evidence sebelum rilis. 404 untuk absent/withdrawn dan 503 bila publisher state tidak terbukti. Managed assets/variants tunduk pada revocation. Statistik publik ditahan sampai approve DTO. Tautan portal memakai trusted configuration.

## Changelog Phase 09

Artifact 2.0.0 dengan proyeksi publik yang sama dan baseline CD-022 bersyarat.
