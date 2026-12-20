# PendHub Profile Theme 1 · Architecture

**Versi 0.2 · Design Draft · Phase 09 · 5 Desember 2026**

## 1. Baseline mandiri

[PRD Website Template 1.1](PRD-WEBSITE-TEMPLATE.md) mengikat halaman inti dan WEB-AC-01–10. Website Next.js/TypeScript adalah template independen per sekolah. Backend REST `/api/v1` kanonis mengirim hanya public DTO terbit. Jalur preview scoped terpisah. Website tidak punya akses PostgreSQL, data akademik privat, admin bearer, atau source import lintas repo. Portal sekolah di domain terpisah menangani login, hasil SPMB individual dan dokumen. Template tambahan dirilis terpisah di P1. Branding yang dapat dikonfigurasi memakai manifest terpasang; ID read-only dan template dipasang saat deployment.

## 2. Component Diagram · C4 L3

```mermaid
flowchart LR
  E["Edge host publik"]
  subgraph WEB["Next.js runtime"]
    R["App Router dan server page composition"]
    H["Published head verifier dan DTO client"]
    P["Immutable revision payload cache"]
    T["Manifest dan token mapper"]
    V["Preview route scoped"]
    W["Revalidation receiver dan purge evidence"]
    M["Media rendering dengan approved URL"]
    I["Client islands · menu dan galeri"]
  end
  A["Backend internal public/preview capabilities"]
  G["Revocation-aware media gateway"]
  E --> R
  E --> V
  A -->|Signed event| W
  W --> P
  R --> H
  H --> P
  H --> A
  R --> T
  R --> M
  R --> I
  V --> A
  M --> G
```

## 3. Folder dan boundary

```text
src/
  app/          # App Router, layouts, public routes, preview, revalidation
  components/   # header/nav/footer, semantic primitives dan client islands
  features/     # school, editorial, gallery, programs, admissions
  lib/          # server-only API, head validation, error dan SEO mappers
  config/       # environment, build metadata dan manifest schema adapter
  styles/       # global/editorial CSS dan accessibility helpers
  theme/        # semantic token mapper dan fallback
  types/        # tipe public consumer dari kontrak pinned
```

App Router menyatukan layout dan metadata. Server Components menjadi default. Client Components hanya untuk interaksi seperti menu ponsel, galeri, filter yang mengubah URL, atau carousel accessible. Komponen client menerima props minimal hasil proyeksi, tidak menerima credential, API privat atau state preview yang dapat dipersist. Dependency dari App Router ke feature/adapter; komponen konten tidak memanggil endpoint arbitrary. Live API base dan integration keys berada di server-only config.

## 4. Routing dan data fetching

| Route | Capability pada `/api/v1/public` | Peta render |
|---|---|---|
| `/`, header/footer | `/homepage`, `/school`, `/navigation`, `/appearance`, hero/banner dari CMS | Server composition dengan dependency vector yang konsisten |
| `/profil`, `/akademik`, `/guru` | `/school`, `/pages/:slug`, `/departments`, `/teachers` | DTO terbit; proyeksi guru approved dan ringkasan program, tanpa data HR atau akademik individual |
| `/berita`, detail | `/articles`, `/articles/:slug` | Search/filter/pagination server-side, URL query dinormalisasi dan allowlisted |
| Pengumuman, agenda, prestasi, fasilitas, ekskul, galeri | `/announcements`, `/events`, `/achievements`, `/facilities`, `/extracurriculars`, `/gallery` | Published list dan approved media URLs |
| `/spmb`, `/kontak`, `/privasi`, `/halaman/:slug` | `/admissions`, `/school`, `/pages/:slug` | Informasi umum, kontak resmi, link portal dan notice dari satu sekolah |
| Sitemap, canonical, metadata, redirects | `/sitemap` dan metadata resource terbit | Head validated, canonical dari domain deployment, bukan header Host atau URL input |
| Preview dan revalidation | Capability internal terotorisasi di backend, receiver website internal | Tanpa shared cache, di luar endpoint publik |

Fetch server-side pada API sekolah dengan deadline, bounded retry hanya untuk read, allowlist resource/query, dan parse/validate DTO. Public DTO yang diterima tidak berisi raw Prisma, signed URL privat, key storage, kredensial, identitas siswa/wali atau dokumen. Kategori dan pagination mengikuti parameter server, link/CTA memvalidasi allowed schemes dan domain portal terkonfigurasi. Semua komponen mengambil data sekolah dari API versi compatible, dengan fallback netral untuk field opsional yang kosong.

## 5. Render, failure handling dan caching · ADR-009

- **Usulan default pilot** dynamic SSR untuk semua konten CMS, header/footer yang berubah, SEO/sitemap, redirect, dan rute media yang bisa dicabut. Static render untuk shell statis yang tidak berisi data bertayang dan immutable hashed assets. ISR dari full HTML dapat dievaluasi kemudian bila edge revalidates izin dan purge seluruh lapis, dan SLO diuji. Cache Next/App Router, CDN, image optimizer, browser prefetch dan service worker tidak boleh menyajikan konten revocable di luar gate.
- Awali request dengan head lookup no-store ke primary backend untuk status, revision dan publication epoch. In-memory cache hanya immutable payload per instance, resource, canonical query, revision dan manifest/locale yang relevan. Untuk halaman multi-source, cocokkan dependency vector/epoch sebelum body keluar, termasuk metadata, OG dan redirect. Bila epoch berubah, render ulang terbatas atau 503. Pilih controlled response path yang dapat menetapkan status HTTP nyata sebelum streaming. App Router error boundary menangani UI, sementara route/edge error path harus mengembalikan 503 yang dapat diuji, bukan sekadar tampilan error 200 setelah flush.
- Jika payload origin gagal tetapi head sehat dan versi sama, cached payload ordinary boleh dipakai maksimum lima menit. Bila izin tayang tidak diketahui, 503 dengan shell layanan netral. Jika absent/tombstoned terkonfirmasi, 404. Tidak mengandalkan `stale-while-revalidate`, TTL atau ETag sebagai izin tayang. 304 hanya setelah pengecekan head dan aktif. Disable cache/prefetch yang melompati request untuk halaman strict; gunakan full navigation bila diperlukan dan uji browser back/forward serta cache RSC.
- Setelah commit revoke, request baru yang mengecek head tidak mendapat konten dicabut. Target usulan residual response HTML yang sudah lolos check ≤2 detik, stream aset terkelola ≤10 detik melalui cap/recheck, dengan pengujian video/koneksi lambat. Usulan p95 konfirmasi purge ≤30 detik saat sehat dan alert >60 detik. Data yang sudah diterima browser/diunduh dan cache eksternal tidak dapat ditarik. Jika target tidak tercapai, batasi delivery strict sebelum rilis dan putuskan kebijakan exposure. Availability website bergantung pada check state, dengan fallback 503 aman. [Next.js self-hosting](https://nextjs.org/docs/app/guides/self-hosting) · [Next.js revalidation](https://nextjs.org/docs/app/getting-started/revalidating)

## 6. Lifecycle publikasi dan revalidation

Backend menerbitkan pointer dan outbox atomik. Event site scoped memuat event ID, schema, timestamp, instance/audience, jenis, revision/epoch dan tag/paths allowlisted. Receiver internal (rute rancangan `/api/revalidate`) memverifikasi HMAC atas body/konteks, freshness/timestamp, audience instance dan replay. Persist dedup receipt melalui capability backend; recovery instance tidak bergantung pada memori terakhir. Gunakan watermark per scope, purge gabungan jika ada gap, dan jangan rollback epoch. Backend menangani retry bounded/backoff. Delivery receipt berarti diterima. ACK sukses membutuhkan verifikasi purge/bypass seluruh lapis terkelola dan probe untuk revisi. Dashboard mendapat status pending, delivered, acknowledged, retrying atau failed dari backend, bukan dari query browser.

Publish, rollback-as-new-revision, unpublish, archive, slug change, navigation/appearance, media replacement dan media revoke membersihkan scope turunan yang relevan. Sitemap, redirects, OG image, listing, layout dan varian optimizer termasuk scope. Event yang hilang atau out-of-order tidak menjadikan revisi dicabut tersedia kembali karena head tetap primary/read-time. Jika website mati, worker retry dan sync pending/failed, saat kembali cek head dan epoch sebelum menerima traffic. Multi-replica/CDN hanya setelah invalidation dan proof terkoordinasi bisa ditunjukkan. Kegagalan purge meminta alert serta retry, tidak mengaktifkan stale fallback.

## 7. Preview

Dashboard memberi handoff khusus, usulan POST ke origin website di-allowlist. Token opaque ter-hash pada backend, single-use dan usulan expiry dua menit, resource/revisi/school/actor/session terikat. Tidak membawa bearer portal. Website memvalidasi origin/expiry, menebus token melalui internal capability dan, bila diperlukan, membuat session preview terpisah host-only pendek (usulan lima menit) untuk revisi tersebut. Setiap request preview recheck izin/grant; revoke saat logout, permission dicabut atau revisi dibatalkan. Terapkan no-store/noindex/no-referrer, tidak menggunakan public route cache, no-telemetry pada token/URL konten. Preview hanya DTO scoped kategori CMS/appearance, tidak mengakses private academic data. URL/aset draft tetap mengikuti policy media yang diizinkan; private document tidak dirender. Token kedaluwarsa atau salah scope ditolak dengan pesan netral. Preview tidak memungkinkan arbitrary path.

## 8. Manifest dan appearance · ADR-008/009/010

Repository template memiliki konten dan default **versioned deployment manifest** yang dihasilkan sebagai artefak dengan image/digest. Backend memiliki schema capability kanonis dan memvalidasi instance manifest pada deploy/startup. Sekolah memasang manifest semver/digest yang sama pada backend dan template berdasarkan release tuple. Backend menyajikan capabilities read-only ke dashboard. Startup/preflight memeriksa manifest schema/API compatibility dan digest identik; mismatch tidak memperluas izin atau mengganti template. Perubahan field mengutamakan penambahan opsional + default untuk consumer lama; breaking change memerlukan major atau migration yang disepakati. Template tambahan menghasilkan manifest sendiri; tidak ada theme engine pusat.

Manifest memuat template ID, template version, schema version, API compatibility, allowed branding/config fields, default HEX, supported asset type, batas ukuran/dimensi dan font allowlist lokal bila didukung. Warna primary, secondary, accent, background, text masuk token CSS `--school-primary`, `--school-secondary`, `--school-accent`, `--school-background`, `--school-text`. Gunakan typed mapper HEX dan accessible on-colors, dengan fallback manifest netral dan kontras WCAG AA. Untuk template pertama primary/secondary wajib pada konfigurasi publish. Admin DTO memakai ID aset, publik hanya approved logo/favicon URL yang sudah di-resolve. Banner/hero dari CMS, bukan input CSS. Layout, typography dan komponen tetap milik template. CD-025 menetapkan Tailwind CSS untuk utilities dan CSS custom properties untuk semantic branding tokens. Validasi backend final, consumer menolak nilai serta URL tidak sah sebelum render.

## 9. Media, SEO, security dan aksesibilitas

Media render hanya URL gateway approved yang dapat dicabut. Jangan mengizinkan remote URL arbitrary atau wildcard. Gunakan gambar/varian hasil proses terkontrol dan signed storage locator tidak di HTML/JSON. Usulan pilot precomputed approved variants; Next Image dapat dipakai jika loader mempertahankan gateway check untuk setiap varian dan tidak menghadirkan bypass cache. Set ukuran/responsive sizes, alt text, lazy load nonhero, prioritaskan konten utama. Evaluasi video ukuran besar sesuai revocation target. Jangan pasang ad network atau external tracker tanpa validasi.

Metadata title/description/OG, canonical dan structured data tervalidasi. Sitemap hanya published/canonical; slug/redirect allowlisted, HTML menggunakan semantic headings/breadcrumbs. `robots` dan headers noindex untuk preview, nonproduction tetap dibatasi akses jika relevan. Navigasi keyboard/focus, skip link, landmarks, 360 px ke desktop, reduced motion, carousel controls dan WCAG 2.2 AA. Target Lighthouse Mobile ≥90, LCP ≤2,5 detik, INP ≤200 ms, CLS ≤0,1, p75 untuk target CWV. Target diuji pada konfigurasi dan profil perangkat pilot.

HTTPS, CSP, frame-ancestors, HSTS setelah TLS tervalidasi, nosniff dan Referrer-Policy. Structured rich text atau sanitasi allowlist yang sama dengan backend; tanpa JavaScript/CSS bebas, unsafe URL, HTML tidak tepercaya, dan iframe bebas. Boundary SSRF pada origin API/media fixed, schema allowlist, deny redirect ke host/protokol di luar izin. Secret tidak masuk NEXT_PUBLIC vars, HTML, log, telemetry atau static build. Monitor source hash, rendered content, metadata/SEO, sitemap, redirect, external link dan sinkronisasi. Jika terindikasi defacement, sekolah membatasi exposure, mempertahankan bukti, mencabut akses, memulihkan artefak/revisi tepercaya, purge, lalu verifikasi seluruh turunan sebelum layanan dibuka.

## 10. Testing dan deployment independen

| Acceptance | Rencana |
|---|---|
| WEB-AC-01/02 | Mobile/browser E2E dan consumer contract matrix dengan template pertama |
| WEB-AC-03/04 | Preview token valid/invalid, publish tanpa redeploy, warna/URL invalid dan fallback aksesibel |
| WEB-AC-05/06 | Slug/redirect/canonical/sitemap dan unpublish/revoke image variant, event berulang/terbalik |
| WEB-AC-07/08 | API available vs outage 404/503, no unsafe stale, HMAC/replay serta renderer aman |
| WEB-AC-09/10 | Audit DTO/HTML/JSON/media/cache, staging defacement latihan dan bukti purge |

Test unit dan consumer untuk mapping DTO/tokens, integration untuk version gate dan event, E2E cross-repo dan accessibility/security/load/restore di synthetic staging. Gunakan build digest yang sama untuk staging dan production dengan konfigurasi per environment. Next.js runtime deploy independen, non-root, no Docker socket, immutable artifacts, own env/secret dan DNS/TLS milik sekolah. Internal API private network; gateway tidak membuka DB/store. Compatibility preflight mencakup template version, manifest schema/digest, backend API major, public school/appearance, preview, revalidation dan 503. Rollback image yang kompatibel tidak mengembalikan revisi atau aset tercabut. Uji backup/restore, ownership sekolah dan patch distribusi.

ADR-001, ADR-008–010, ADR-012–016 memiliki ringkasan invariant di sini. Sinkronisasi lintas repo memakai ID keputusan dan artefak contract/manifest yang dipin, bukan reference source root. Rilis mengikuti gate PRD zero unresolved Critical/High yang telah diverifikasi, P0/authorization/privacy lulus, backup/restore, deploy/rollback, production hardening, runbook serta kewajiban privasi sudah diverifikasi.

**0.1 · 5 Desember 2026** · Draft Phase 04 untuk website template pertama, rendering dan revocation, manifest, preview, SEO dan release.

## Stack disetujui Phase 09

Next.js TypeScript strict dengan App Router, Tailwind CSS dan CSS custom properties untuk semantic manifest tokens, Lucide React, Native Fetch server-side, Server Components sebagai default yang sesuai, SSR publikasi terverifikasi, Metadata API dan restricted Image optimization. Playwright dan npm independen. Operator hanya memilih supported branding fields. Handoff/publish tunduk CD-022 dan provider-specific verification. 

## Changelog Phase 09

Draft 0.2 · Tailwind/Lucide menggantikan pilihan styling/tool opsional sebelumnya. Public artifact 2.0.0 dengan proyeksi operasi yang sama.
