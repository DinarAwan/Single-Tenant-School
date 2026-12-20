# PendHub — Website Template 01 Development Backlog

Phase 10 · 6 Desember 2026 · 16 task desain. Repo sasaran `pendhub-profile_theme1`.

Template 01 Modern Academic memiliki build sendiri. Next App Router, TS strict, Tailwind CSS, semantic custom properties, Lucide React, Native Fetch server-side, Server Components, SSR publication head, Metadata API, restricted Next Image, Playwright dan npm. Pin public OpenAPI artifact 2.0.0 dan wire `/api/v1`. Foreign repo IDs merupakan provider capability references, dengan acceptance dan DTO lokal dari artifact/version. Jalur preview internal terpisah dan scoped di server.

[AGENTS](../AGENTS.md) · [PRD](../PRD-WEBSITE-TEMPLATE.md) · [Architecture](../ARCHITECTURE.md) · [Public contract integration](API-INTEGRATION.md) · [Security](SECURITY.md) · [Website IA](ui-ux/WEBSITE-ARCHITECTURE.md) · [Design System](ui-ux/DESIGN-SYSTEM.md)

Gunakan branding sekolah yang approved dari manifest/API, validasi contrast/HEX dan approved media origins. Jangan hardcode sekolah produksi atau menampilkan public stats tanpa approved projection. Renderer typed, safe links, CSP, WCAG 2.2 AA, responsive and reduced-motion. Head/epoch live menentukan render mutable content. No-store/503 bila status tidak dapat dibuktikan, 404 bila withdrawn. Preview revision-bound, single-use dan noindex/no-store. SEO hanya dari verified public DTOs.

## Milestone dan alur lokal

| Milestone | Scope lokal |
| --- | --- |
| M00 | Initialization BE, DASH, WEB secara mandiri |
| M12 | Website Template 01 |
| M14 | Deployment readiness, candidate dan release |

Urutan mengikuti prerequisite task. Dependency lintas repo menunjukkan capability atau artifact yang perlu tersedia dan diuji. READY berlaku untuk preflight dalam sesi yang diotorisasi. CONDITIONAL/BLOCKED mengikuti gate yang tercantum. Evidence verifikasi terpisah dari status rencana. Sizing S/M/L adalah ukuran relatif. Milestone/gate detail lintas repo dapat dibaca pada Implementation Plan bila tersedia.

## Task terurut

### M00-WEB-001 — Inisialisasi Next App Router

**Target dan rencana** pendhub-profile_theme1, M00, **CONDITIONAL**, S. Sediakan inisialisasi Next app router untuk pengalaman sekolah yang terverifikasi.

- **Scope** Node 24 LTS, TS strict, npm scripts, Tailwind baseline/locks and Playwright config. **Eksklusi** Root tooling, production credentials dan auto Git init.
- **Dependen** —. **Blocker/kondisi** B24.
- **Requirement** NFR-001, OPS-001. **Data** Tidak ada persistence langsung.
- **Operation IDs** Belum ada operasi untuk scope ini.
- **Security** —. **Skenario trace** —.
- **Deliverable** Independent build skeleton and CI-facing commands.
- **Tes wajib** Build from local checkout, engine/peer check, docs preserved.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-002 — Public contract dan server data adapter

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, M. Sediakan public contract dan server data adapter untuk pengalaman sekolah yang terverifikasi.

- **Scope** Server Native Fetch with pinned public YAML, DTO validation and errors, safe origin/egress. **Eksklusi** Canon private imports, DB, browser credential, generated type wajib.
- **Dependen** `M00-WEB-001`, `M01-BE-003`. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-004, M09-CMS-003, M09-CMS-002) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicSchool`, `getPublicAppearance`, `getPublicPublicationHead`.
- **Security** CTRL-010, CTRL-014. **Skenario trace** WEB-AC-02.
- **Deliverable** Server-side typed adapter, independent snapshot and fixtures.
- **Tes wajib** No admin component, invalid response safe fallback, contract build.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-003 — Publication verification dan failure UX

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, L. Sediakan publication verification dan failure ux untuk pengalaman sekolah yang terverifikasi.

- **Scope** Primary head verified per request, immutable bodies only sesuai verified epoch, actual 404/503 and noindex. **Eksklusi** Stale resurrection, client trust, error page HTTP 200.
- **Dependen** `M12-WEB-002`, `M09-CMS-002`. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-002, M09-CMS-004, M08-MEDIA-003) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicPublicationHead`, `getPublicPage`, `getPublicArticle`, `getPublicMedia`.
- **Security** CTRL-023, CTRL-010, CTRL-013. **Skenario trace** BE-AC-15, DB-AC-11, WEB-AC-06, WEB-AC-07, ST-041, ST-058, UAC-027, UAC-028.
- **Layar** W-NOTFOUND, W-UNAVAILABLE.
- **Deliverable** SSR guard and fail-safe response coverage.
- **Tes wajib** Head unavailable, withdrawn/tombstone, mismatch, cache race and HTTP status.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-011 — Scoped preview, event dan purge

**Target dan rencana** pendhub-profile_theme1, M12, **CONDITIONAL**, L. Sediakan scoped preview, event dan purge untuk pengalaman sekolah yang terverifikasi.

- **Scope** Single-use handoff, clean 303, revision-bound SSR, HMAC verifier and purge evidence. **Eksklusi** Token URLs, arbitrary fetch, release on delivery ACK.
- **Dependen** `M12-WEB-003`, `M09-CMS-005`. **Blocker/kondisi** B13.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002, BE-11, BE-12, BE-13, BE-14, DB-06. **Data** Melalui backend (M09-CMS-005, M09-CMS-002) · contoh entitas preview_grants, publication_clocks, publication_outbox_events, publication_receipts, published projections.
- **Operation IDs** `receivePublicationEvent`, `recordPublicationPurge`, `getPublicPublicationHead`, `handoffWebsitePreview`, `redeemPreviewGrant`, `getScopedPreview`.
- **Security** CTRL-024, CTRL-025, CTRL-010, CTRL-013, CTRL-023. **Skenario trace** WEB-AC-03, WEB-AC-08, ST-038, ST-056, UAC-024, UAC-036.
- **Layar** W-PREVIEW.
- **Deliverable** Private preview routes and integration handlers isolated from public builds.
- **Tes wajib** Expiry/mismatch/dedupe, out-of-order event, no-store/noindex and separate purge proof.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-001 — Design system Modern Academic dan layout

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, M. Sediakan design system modern academic dan layout untuk pengalaman sekolah yang terverifikasi.

- **Scope** Tailwind, semantic custom properties, Lucide, public shell dan accessible nav. **Eksklusi** Hardcoded school identity, arbitrary CSS.
- **Dependen** `M00-WEB-001`. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Tidak ada persistence langsung.
- **Operation IDs** Belum ada operasi untuk scope ini.
- **Security** —. **Skenario trace** —.
- **Deliverable** Local component primitives, typography and responsive layout.
- **Tes wajib** Contrast check, reduced motion, keyboard focus, viewport/zoom.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-004 — Identitas, homepage dan branding

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, M. Sediakan identitas, homepage dan branding untuk pengalaman sekolah yang terverifikasi.

- **Scope** Manifest tokens with safe contrast, public school/nav/hero, trusted portal link. **Eksklusi** Synthetic school content, public stats unapproved, arbitrary target override.
- **Dependen** `M12-WEB-001`, `M12-WEB-003`, `M09-CMS-003`, `M09-CMS-004`. **Blocker/kondisi** B23.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M08-MEDIA-003, M09-CMS-002, M09-CMS-004, M09-CMS-003, M10-ADM-001) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicMedia`, `getPublicPublicationHead`, `getPublicHomepage`, `getPublicSchool`, `getPublicAppearance`, `getPublicNavigation`, `listPublicBanners`, `listPublicAnnouncements`, `listPublicPrograms`, `listPublicFacilities`, `listPublicAchievements`, `listPublicArticles`, `listPublicEvents`, `listPublicGallery`, `getPublicPage`, `getPublicAdmissions`.
- **Security** CTRL-010, CTRL-013, CTRL-023. **Skenario trace** WEB-AC-01, WEB-AC-04, UAC-022, UAC-031, UAC-033.
- **Layar** W-HOME, W-PROFILE, W-CONTACT, W-PORTAL.
- **Deliverable** Home, profile, contact, portal redirect dan asset-backed header.
- **Tes wajib** Wrong color, missing assets, approved origin only, keyboard nav.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-005 — Daftar program, pendidik dan komunitas

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, M. Sediakan daftar program, pendidik dan komunitas untuk pengalaman sekolah yang terverifikasi.

- **Scope** Typed public cards and approved fields from content routes. **Eksklusi** Private staff details, stats and unverified image.
- **Dependen** `M12-WEB-003`, `M09-CMS-004`. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-004) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicPage`, `listPublicPrograms`, `listPublicEducators`, `listPublicAchievements`, `listPublicFacilities`, `listPublicExtracurriculars`.
- **Security** CTRL-010, CTRL-013, CTRL-023. **Skenario trace** —.
- **Layar** W-PROGRAM, W-EDUCATORS, W-ACHIEVE, W-FACILITY, W-ACTIVITY.
- **Deliverable** Reusable grids and scoped editorial pages.
- **Tes wajib** DTO minimal, optional/empty states, mobile and accessible headings.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-006 — Berita, artikel dan pengumuman

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, M. Sediakan berita, artikel dan pengumuman untuk pengalaman sekolah yang terverifikasi.

- **Scope** Approved typed editorial, listing/pagination, canonical alias and safe node renderer. **Eksklusi** Raw HTML/script and unpublished snapshot .
- **Dependen** `M12-WEB-003`, `M09-CMS-004`. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-004) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `listPublicArticles`, `getPublicArticle`, `listPublicAnnouncements`, `getPublicPage`, `listPublicEvents`.
- **Security** CTRL-013, CTRL-031, CTRL-010, CTRL-023. **Skenario trace** WEB-AC-05, WEB-AC-08, UAC-025, UAC-027, UAC-036.
- **Layar** W-NEWS, W-ARTICLE, W-NOTICES, W-EVENTS.
- **Deliverable** App Router editorial pages and content registry.
- **Tes wajib** Unsafe nodes and URLs, slug absent vs out of service, withdrawn at cache.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-007 — Galeri dan media publik

**Target dan rencana** pendhub-profile_theme1, M12, **CONDITIONAL**, M. Sediakan galeri dan media publik untuk pengalaman sekolah yang terverifikasi.

- **Scope** Restricted Next Image and approved public gateway, responsive gallery and media revoke checks. **Eksklusi** Direct storage URL, cached revoked variants and autoplay.
- **Dependen** `M12-WEB-003`, `M08-MEDIA-003`, `M09-CMS-004`. **Blocker/kondisi** B10, B11, B12.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-002, M08-MEDIA-003, M09-CMS-004) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicPublicationHead`, `getPublicMedia`, `listPublicGallery`.
- **Security** CTRL-014, CTRL-022, CTRL-010, CTRL-013, CTRL-023. **Skenario trace** WEB-AC-04, WEB-AC-06, ST-041, UAC-027.
- **Layar** W-GALLERY.
- **Deliverable** Media gateway integration with alt/captions.
- **Tes wajib** Revocation/ETag, image policy and keyboard/photo layout.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-008 — Informasi SPMB publik

**Target dan rencana** pendhub-profile_theme1, M12, **CONDITIONAL**, S. Sediakan informasi spmb publik untuk pengalaman sekolah yang terverifikasi.

- **Scope** Approved periods/pathways summary and trusted registration link. **Eksklusi** Applicant records and private admissions credentials.
- **Dependen** `M12-WEB-003`, `M10-ADM-001`. **Blocker/kondisi** B22.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M10-ADM-001) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicAdmissions`.
- **Security** CTRL-010, CTRL-013, CTRL-023. **Skenario trace** WEB-AC-09, UAC-017.
- **Layar** W-ADMISSIONS.
- **Deliverable** Public info page, safe empty when closed.
- **Tes wajib** WEB-AC-09, wrong DTO hidden, dates and mobile CTA.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-009 — Halaman dinamis dan privasi

**Target dan rencana** pendhub-profile_theme1, M12, **CONDITIONAL**, M. Sediakan halaman dinamis dan privasi untuk pengalaman sekolah yang terverifikasi.

- **Scope** Typed page routes, legal-approved privacy content and trusted metadata. **Eksklusi** Invention of privacy policy, direct unpublished access.
- **Dependen** `M12-WEB-003`, `M09-CMS-004`. **Blocker/kondisi** B14, B15, B16, B17.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-004) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicPage`, `getPublicSchool`.
- **Security** CTRL-030, CTRL-010, CTRL-013, CTRL-023. **Skenario trace** —.
- **Layar** W-PAGE, W-PRIVACY.
- **Deliverable** Shared page renderer and verified policy page.
- **Tes wajib** Scope/publish state, heading reading order, valid redirect and legal evidence.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-010 — SEO, sitemap dan metadata

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, M. Sediakan seo, sitemap dan metadata untuk pengalaman sekolah yang terverifikasi.

- **Scope** Metadata API, canonical/OG, verified sitemap and noindex on error/preview. **Eksklusi** Unverified routes in crawler output, SEO spam.
- **Dependen** `M12-WEB-003`, `M12-WEB-004`, `M12-WEB-006`. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-004, M09-CMS-002) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `listPublicSitemap`, `getPublicPublicationHead`.
- **Security** CTRL-010, CTRL-013, CTRL-023. **Skenario trace** WEB-AC-05, WEB-AC-07, ST-058, UAC-036.
- **Layar** W-SITEMAP.
- **Deliverable** Metadata utilities and sitemap generation.
- **Tes wajib** Only approved canonical active, no preview/withdrawn URL, alias and head outage.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-012 — WCAG dan performance readiness

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, M. Sediakan wcag dan performance readiness untuk pengalaman sekolah yang terverifikasi.

- **Scope** Profile representative pages, media/full layout budgets, WCAG checks and mobile responsive. **Eksklusi** Production synthetic content and unmeasured caching changes.
- **Dependen** `M12-WEB-004`, `M12-WEB-005`, `M12-WEB-006`, `M12-WEB-007`, `M12-WEB-008`, `M12-WEB-009`, `M12-WEB-010`. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-004, M08-MEDIA-003) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicHomepage`, `getPublicPage`, `getPublicMedia`.
- **Security** —. **Skenario trace** —.
- **Deliverable** Accessibility and performance evidence with fixture manifest.
- **Tes wajib** Lighthouse/CWV representative and keyboard/reading order test.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-013 — Contract E2E dan operasional website

**Target dan rencana** pendhub-profile_theme1, M12, **NOT_STARTED**, M. Sediakan contract e2e dan operasional website untuk pengalaman sekolah yang terverifikasi.

- **Scope** Public routes lifecycle, given versions, health fail/school-owned release evidence. **Eksklusi** Claim release from fixtures alone.
- **Dependen** `M12-WEB-011`, `M12-WEB-012`, `M09-CMS-004`. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Melalui backend (M09-CMS-004, M09-CMS-003, M10-ADM-001, M09-CMS-002, M08-MEDIA-003) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicSchool`, `getPublicAppearance`, `getPublicNavigation`, `getPublicHomepage`, `listPublicBanners`, `getPublicPage`, `listPublicArticles`, `getPublicArticle`, `listPublicAnnouncements`, `listPublicEvents`, `listPublicAchievements`, `listPublicFacilities`, `listPublicExtracurriculars`, `listPublicPrograms`, `listPublicEducators`, `listPublicGallery`, `getPublicAdmissions`, `listPublicSitemap`, `getPublicPublicationHead`, `getPublicMedia`.
- **Security** —. **Skenario trace** WEB-AC-01, WEB-AC-02, WEB-AC-10.
- **Deliverable** Public contract/browser E2E, compatibility checklist.
- **Tes wajib** WEB-AC set, 20 public ops, revoked content/media and no private leakage.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M14-WEB-001 — Candidate website independen

**Target dan rencana** pendhub-profile_theme1, M14, **NOT_STARTED**, M. Sediakan candidate website independen untuk pengalaman sekolah yang terverifikasi.

- **Scope** Independent build and deployable image, per-school env config, target-host smoke and rollback plan. **Eksklusi** Production deploy otomatis dan parent workspace dependencies.
- **Dependen** `M12-WEB-013`, `M01-BE-003`. **Blocker/kondisi** —.
- **Requirement** OPS-001, OPS-002, SEC-006, SEC-007. **Data** Melalui backend (M09-CMS-004, M09-CMS-002) · contoh entitas published projections, cms_publications, publication_clocks, installed_manifests, media_assets.
- **Operation IDs** `getPublicSchool`, `getPublicPublicationHead`.
- **Security** CTRL-034. **Skenario trace** WEB-AC-10, ST-050.
- **Deliverable** Website candidate, manifest and release notes.
- **Tes wajib** Standalone build, trusted host, dry-run config and smoke on authorized target.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk runtime eksternal yang tertunda, catat VERIFICATION_PENDING.

### M12-WEB-014 — Template tambahan P1

**Target dan rencana** pendhub-profile_theme1, M12, **DEFERRED**, M. Sediakan template tambahan p1 untuk pengalaman sekolah yang terverifikasi.

- **Scope** Template lain dalam repo terpisah jika diprioritaskan. **Eksklusi** Runtime theme marketplace/switcher.
- **Dependen** —. **Blocker/kondisi** —.
- **Requirement** FR-002, INT-002, INT-003, SEC-003, SEC-005, NFR-002. **Data** Tidak ada persistence langsung.
- **Operation IDs** Belum ada operasi untuk scope ini.
- **Security** —. **Skenario trace** —.
- **Deliverable** Future change case.
- **Tes wajib** Product approval, compatibility and approved capability manifest.
- **Selesai ketika** checks di atas lulus pada batas yang dimiliki task, deliverable dapat ditinjau, dan dampak izin/invariant telah diperiksa. Untuk sekarang hanya pencatatan prioritas, tanpa implementation evidence.

## Mapping semua route website

Termasuk 19 layar pada acceptance trace Phase 09 dan dua route utility, W-PORTAL dan W-SITEMAP. Brand tokens dari installed manifest + typed appearance. Semua konten dan image dipakai setelah approved source dan verified head/asset; links aman. Scope preview/workload private terpisah. Empty section optional menyembunyikan statistika yang belum approved.

| Layar/route | Task | Public operations atau preview scoped | Layout/komponen dan konten | SEO | Responsive/a11y/error | Bukti publication/media |
| --- | --- | --- | --- | --- | --- | --- |
| W-HOME · `/` Beranda | M12-WEB-004 | `getPublicHomepage`, `getPublicSchool`, `getPublicAppearance`, `getPublicNavigation`, `listPublicBanners`, `listPublicAnnouncements`, `listPublicPrograms`, `listPublicFacilities`, `listPublicAchievements`, `listPublicArticles`, `listPublicEvents`, `listPublicGallery`, `getPublicPage`, `getPublicAdmissions` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Identitas, hero, CTA, kabar dan section terbit opsional | Title sekolah dan ringkasan umum; approved OG bila tersedia | Hero satu kolom mobile, CTA sebelum gambar. Sembunyikan section optional jika kosong · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-PROFILE · `/profil` Profil sekolah | M12-WEB-004 | `getPublicSchool`, `getPublicPage` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Identitas dan konten profil, sejarah, visi/misi, sambutan dari halaman CMS | Title profil, canonical internal dan deskripsi typed | Stack identitas dan bagian editorial, navigasi anchor keyboard · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-PROGRAM · `/akademik` Program akademik | M12-WEB-005 | `getPublicPage`, `listPublicPrograms` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Daftar program publik dan halaman kurikulum atau jurusan yang terbit | Title Akademik dan canonical; metadata halaman bila tersedia | Kartu 1/2/3 kolom, empty resmi untuk daftar · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-EDUCATORS · `/guru` Pendidik | M12-WEB-005 | `listPublicEducators` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Nama publik, jabatan, bio/foto hanya bila disetujui | Title Pendidik, tanpa metadata internal | Grid fleksibel, alt bermakna atau kosong bila foto dekoratif · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-NEWS · `/berita` Berita | M12-WEB-006 | `listPublicArticles` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Daftar artikel terbit, filter/search/pagination dari kontrak | Canonical list normalized dan metadata list | Search label, stacked cards dan empty/no results terpisah · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-ARTICLE · `/berita/{slug}` Detail artikel | M12-WEB-006 | `getPublicArticle` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Judul, tanggal, abstract, media dan body typed dari revision valid | SEO dari PublicSeo; alias lokal mengikuti PublicArticleRedirect | Teks 65–72ch dan gambar responsif; alt dan caption bila tersedia · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-NOTICES · `/pengumuman` Pengumuman | M12-WEB-006 | `listPublicAnnouncements`, `getPublicPage` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Ringkasan pengumuman terbit, detail via CMS route bila sah | Title Pengumuman dan listed canonical | List text, informasi tanggal bila ada, empty resmi · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-EVENTS · `/agenda` Agenda | M12-WEB-006 | `listPublicEvents`, `getPublicPage` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Tanggal/lokasi publik bila ada, pengelompokan sesuai tanggal sekolah | Title Agenda; metadata event typed hanya jika tersedia | Tanggal text, sort documented, agenda list tanpa kalender horizontal · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-ACHIEVE · `/prestasi` Prestasi | M12-WEB-005 | `listPublicAchievements`, `getPublicPage` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Kartu dan deskripsi prestasi yang approved | Title Prestasi dan safe OG default | Grid ringan, media optional · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-FACILITY · `/fasilitas` Fasilitas | M12-WEB-005 | `listPublicFacilities`, `getPublicPage` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Deskripsi fasilitas dan media approved | Title Fasilitas dan canonical lokal | Kartu satu kolom mobile dengan rasio gambar stabil · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-ACTIVITY · `/ekstrakurikuler` Ekstrakurikuler | M12-WEB-005 | `listPublicExtracurriculars`, `getPublicPage` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Kegiatan dan detail terbit, jadwal hanya jika konten resmi | Title Ekstrakurikuler dan metadata typed | List/kartu dengan hierarchy, hide optional · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-GALLERY · `/galeri` Galeri | M12-WEB-007 | `listPublicGallery`, `getPublicMedia` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Approved published albums dan media aktif | Title Galeri; OG approved aktif | Grid 2/3 kolom, alternatif link keyboard, no autoplay · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-ADMISSIONS · `/spmb` Informasi SPMB | M12-WEB-008 | `getPublicAdmissions` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Periode/jalur, syarat, FAQ yang tersedia, CTA ke applyUrl approved | Title SPMB dan scope periode publik tanpa identitas pribadi | CTA dekat jadwal, syarat dalam text, kondisi tidak ada periode · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-CONTACT · `/kontak` Kontak sekolah | M12-WEB-004 | `getPublicSchool`, `getPublicPage` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Alamat, telepon, email dan jam layanan resmi, link peta hanya bila approved | Title Kontak menggunakan identitas sekolah, field opsional ditahan | Link nomor/email berlabel, peta external link yang aman · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-PAGE · `/halaman/{slug}` Halaman CMS | M12-WEB-009 | `getPublicPage` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Dynamic published route yang terverifikasi, node typed | PublicSeo canonical lokal, redirect typed bila ada | Prose satu kolom, path slug aman dan fallback · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-PRIVACY · `/privasi` Kebijakan privasi | M12-WEB-009 | `getPublicPage`, `getPublicSchool` | Public shell, typed section/cards, approved Media component · Anonim · public DTO atau safe deployment link · Kebijakan CMS terbit dan kontak pengelola yang approved | Title dan canonical privasi, proses editorial legal | Prose accessible, headings dan last update hanya bila field tersedia · Loading aman, empty resmi, 404/503 sesuai state | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-PORTAL · `/portal` Tautan layanan portal | M12-WEB-004 | `getPublicNavigation` | Server utility · Anonim · public DTO atau safe deployment link · Navigasi ke portal origin sekolah dari konfigurasi terverifikasi | Tidak dimasukkan dalam sitemap halaman konten, target tervalidasi | Tidak menerima parameter destination; fallback tautan resmi · Validate target or fallback http | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-SITEMAP · `/sitemap.xml` Sitemap publik | M12-WEB-010 | `listPublicSitemap`, `getPublicPublicationHead` | Server utility · Anonim · public DTO atau safe deployment link · Daftar path canonical terbit yang masih aktif | Feed hanya canonical yang tervalidasi dan epoch aman | Response mesin; browser tidak memerlukan komponen tersendiri · Validate target or fallback http | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-PREVIEW · `/_preview` Preview template terpasang | M12-WEB-011 | `handoffWebsitePreview`, `redeemPreviewGrant`, `getScopedPreview` | Private preview shell, isolated renderer · Cookie preview scoped · workload · Rute bersih dari 303 handoff; cookie preview pendek, revision scoped, pastikan tetap berlaku | noindex/no-store/no-referrer dan keluar dari sitemap | Label Preview, desktop dan mobile memakai viewport browser; expired state aman · Resolve grant, expired fallback no-store | B13 · revision scope, no-store/noindex |
| W-NOTFOUND · `HTTP 404 fallback` Halaman tidak tersedia | M12-WEB-003 | `getPublicPage`, `getPublicArticle`, `getPublicMedia` | Failure shell dan safe navigation · Publik aman sesuai output HTTP · Tidak tersedia untuk slug absent/withdrawn, media revoked, atau preview invalid sesuai konteks | HTTP 404 tanpa canonical redirect ke home, noindex | Tombol ke beranda atau nav aman tanpa memulihkan cached resource · Status HTTP + safe retry/navigation | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |
| W-UNAVAILABLE · `HTTP 503 fallback` Layanan sementara tidak tersedia | M12-WEB-003 | `getPublicPublicationHead` | Failure shell dan safe navigation · Publik aman sesuai output HTTP · Head atau asset dependency kritis tidak bisa dibuktikan | HTTP 503 dengan no-store, Retry-After bila tersedia, noindex | Tautan Aman/Rerender dan kontak hanya bila data approved terpisah tersedia · Status HTTP + safe retry/navigation | SSR head verified untuk mutable routes. Approved variants dan revoke untuk media. |

## Mapping 20 operationId public dan DTO

Gunakan envelope/schema bernama dari projection yang dipin. Dynamic routes juga memproses typed redirect sesuai kontrak. Preview/event internal tidak dimasukkan ke daftar public.

| Public operation | Website task | Backend task | Success DTO | Layar | Verifikasi |
| --- | --- | --- | --- | --- | --- |
| `getPublicSchool` | M12-WEB-004 | M09-CMS-004 | EnvelopePublicSchool | W-HOME, W-PROFILE, W-CONTACT, W-PRIVACY | M12-WEB-013 · public DTO, status dan scope |
| `getPublicAppearance` | M12-WEB-004 | M09-CMS-003 | EnvelopePublicAppearance | W-HOME | M12-WEB-013 · public DTO, status dan scope |
| `getPublicNavigation` | M12-WEB-004 | M09-CMS-003 | EnvelopePublicNavigation | W-HOME, W-PORTAL | M12-WEB-013 · public DTO, status dan scope |
| `getPublicHomepage` | M12-WEB-004 | M09-CMS-004 | EnvelopePublicHome | W-HOME | M12-WEB-013 · public DTO, status dan scope |
| `listPublicBanners` | M12-WEB-004 | M09-CMS-004 | ListOfPublicBanner | W-HOME | M12-WEB-013 · public DTO, status dan scope |
| `getPublicPage` | M12-WEB-009 | M09-CMS-004 | EnvelopePublicPageResult | W-HOME, W-PROFILE, W-PROGRAM, W-NOTICES, W-EVENTS, W-ACHIEVE, W-FACILITY, W-ACTIVITY, W-CONTACT, W-PAGE, W-PRIVACY, W-NOTFOUND | M12-WEB-013 · public DTO, status dan scope |
| `listPublicArticles` | M12-WEB-006 | M09-CMS-004 | PageOfPublicContentSummary | W-HOME, W-NEWS | M12-WEB-013 · public DTO, status dan scope |
| `getPublicArticle` | M12-WEB-006 | M09-CMS-004 | EnvelopePublicPageResult | W-ARTICLE, W-NOTFOUND | M12-WEB-013 · public DTO, status dan scope |
| `listPublicAnnouncements` | M12-WEB-006 | M09-CMS-004 | PageOfPublicContentSummary | W-HOME, W-NOTICES | M12-WEB-013 · public DTO, status dan scope |
| `listPublicEvents` | M12-WEB-006 | M09-CMS-004 | PageOfPublicEvent | W-HOME, W-EVENTS | M12-WEB-013 · public DTO, status dan scope |
| `listPublicAchievements` | M12-WEB-005 | M09-CMS-004 | PageOfPublicContentSummary | W-HOME, W-ACHIEVE | M12-WEB-013 · public DTO, status dan scope |
| `listPublicFacilities` | M12-WEB-005 | M09-CMS-004 | PageOfPublicContentSummary | W-HOME, W-FACILITY | M12-WEB-013 · public DTO, status dan scope |
| `listPublicExtracurriculars` | M12-WEB-005 | M09-CMS-004 | PageOfPublicContentSummary | W-ACTIVITY | M12-WEB-013 · public DTO, status dan scope |
| `listPublicPrograms` | M12-WEB-005 | M09-CMS-004 | PageOfPublicProgram | W-HOME, W-PROGRAM | M12-WEB-013 · public DTO, status dan scope |
| `listPublicEducators` | M12-WEB-005 | M09-CMS-004 | PageOfPublicEducator | W-EDUCATORS | M12-WEB-013 · public DTO, status dan scope |
| `listPublicGallery` | M12-WEB-007 | M09-CMS-004 | PageOfPublicContent | W-HOME, W-GALLERY | M12-WEB-013 · public DTO, status dan scope |
| `getPublicAdmissions` | M12-WEB-008 | M10-ADM-001 | ListOfPublicAdmission | W-HOME, W-ADMISSIONS | M12-WEB-013 · public DTO, status dan scope |
| `listPublicSitemap` | M12-WEB-010 | M09-CMS-004 | PageOfSitemapEntry | W-SITEMAP | M12-WEB-013 · public DTO, status dan scope |
| `getPublicPublicationHead` | M12-WEB-003 | M09-CMS-002 | EnvelopePublicHead | W-SITEMAP, W-UNAVAILABLE | M12-WEB-013 · public DTO, status dan scope |
| `getPublicMedia` | M12-WEB-007 | M08-MEDIA-003 | Binary/conditional HTTP media gateway | W-GALLERY, W-NOTFOUND | M12-WEB-013 · public DTO, status dan scope |

## Blocker dan safe fallback

| ID dan keputusan | Task lokal | Pemilik | Resolusi | Fallback | Scope diblokir |
| --- | --- | --- | --- | --- | --- |
| B10 · CD-021 CD-026 | M12-WEB-007 | Ops sekolah + Privacy | Provider produksi memenuhi kontrak, policy dan runtime gates | Adapter dev/pilot dan data sintetis | Storage produksi dan publish asset |
| B12 · CD-021 CD-030 | M12-WEB-007 | Ops + Security | Owner menyetujui dan target dibuktikan | Block new/retried revoked reads immediately sesuai head, stop feature release bila stream gate applicable | Stream production SLO |
| B13 · CD-022 CD-030 | M12-WEB-011 | Security + Hosting | Verify on target before enabling preview and delivery channels | Preview tertahan, public 503 bila head tak terverifikasi | Preview/workload dan delivery/purge |
| B14 · CD-031 | M12-WEB-009 | Legal + Privacy sekolah | Sign-off dan evidence suspend/delete/restore | Synthetic data saja | Pemrosesan data nyata |
| B15 · CD-031 | M12-WEB-009 | Legal + Privacy sekolah | Lawful basis dan notice disetujui | Synthetic data saja | Data sekolah produksi |
| B16 · CD-031 | M12-WEB-009 | Legal + Sekolah | Policy dan evidence sah untuk alur terkait | Synthetic data, jangan collect data anak nyata | Pemrosesan yang mensyaratkan consent |
| B17 · CD-021 CD-031 | M12-WEB-009 | Legal + Ops | Approved provider and transfer policy | Local synthetic pilot | Cross-border production transfer |
| B22 · CD-029 | M12-WEB-008 | Panitia + Product + Privacy | Configuration sign-off dan private/public evidence | School configuration empty/closed state | Pendaftaran live dan public SPMB schedule |
| B23 · CD-033 CD-034 CD-036 | M12-WEB-004 | Product + Privacy + Backend | Contract update authorized plus consumer tests | Existing authorized metrics, published self result, no public stats | Metrik/statistik atau detail baru saja |
| B24 · CD-023 CD-024 CD-025 CD-026 | M00-WEB-001 | Repo owners | Verify per repo before pinning and building | Mulai pemeriksaan read-only, pause install sampai runtime sesuai | Scaffolding dan dependency pin per repo |

## Progress tracker

Status bukti mengikuti NOT_STARTED, IN_PROGRESS, IMPLEMENTED, VERIFICATION_PENDING, VERIFIED, BLOCKED, DEFERRED. Saat ini seluruh evidence source/test kosong. Persentase dihitung dari VERIFIED dalam scope release yang disetujui dibagi jumlah task dalam scope itu, termasuk conditional/blocked P0 yang masih diwajibkan. Deferred di luar denominator. Update saat per-task evidence tersedia.

| Task | Milestone | Repo | Status bukti | Dependen task | Bukti implementasi | Bukti tes | Blocker/kondisi | Pekerjaan tersisa |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M00-WEB-001 | M00 | pendhub-profile_theme1 | NOT_STARTED | — | — | — | B24 | Independent build skeleton and CI-facing commands |
| M12-WEB-002 | M12 | pendhub-profile_theme1 | NOT_STARTED | M00-WEB-001, M01-BE-003 | — | — | — | Server-side typed adapter, independent snapshot and fixtures |
| M12-WEB-003 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-002, M09-CMS-002 | — | — | — | SSR guard and fail-safe response coverage |
| M12-WEB-011 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-003, M09-CMS-005 | — | — | B13 | Private preview routes and integration handlers isolated from public builds |
| M12-WEB-001 | M12 | pendhub-profile_theme1 | NOT_STARTED | M00-WEB-001 | — | — | — | Local component primitives, typography and responsive layout |
| M12-WEB-004 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-001, M12-WEB-003, M09-CMS-003, M09-CMS-004 | — | — | B23 | Home, profile, contact, portal redirect dan asset-backed header |
| M12-WEB-005 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-003, M09-CMS-004 | — | — | — | Reusable grids and scoped editorial pages |
| M12-WEB-006 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-003, M09-CMS-004 | — | — | — | App Router editorial pages and content registry |
| M12-WEB-007 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-003, M08-MEDIA-003, M09-CMS-004 | — | — | B10, B11, B12 | Media gateway integration with alt/captions |
| M12-WEB-008 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-003, M10-ADM-001 | — | — | B22 | Public info page, safe empty when closed |
| M12-WEB-009 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-003, M09-CMS-004 | — | — | B14, B15, B16, B17 | Shared page renderer and verified policy page |
| M12-WEB-010 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-003, M12-WEB-004, M12-WEB-006 | — | — | — | Metadata utilities and sitemap generation |
| M12-WEB-012 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-004, M12-WEB-005, M12-WEB-006, M12-WEB-007, M12-WEB-008, M12-WEB-009, M12-WEB-010 | — | — | — | Accessibility and performance evidence with fixture manifest |
| M12-WEB-013 | M12 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-011, M12-WEB-012, M09-CMS-004 | — | — | — | Public contract/browser E2E, compatibility checklist |
| M14-WEB-001 | M14 | pendhub-profile_theme1 | NOT_STARTED | M12-WEB-013, M01-BE-003 | — | — | — | Website candidate, manifest and release notes |
| M12-WEB-014 | M12 | pendhub-profile_theme1 | DEFERRED | — | — | — | — | Future change case |
