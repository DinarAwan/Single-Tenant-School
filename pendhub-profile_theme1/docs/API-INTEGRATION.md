# PendHub Website Template 1 — API Integration

Public contract artifact `pendhub-api-contract-v2.0.0` · OpenAPI 3.1.0 · wire `/api/v1/public` · Phase 06 design

## Sumber dan compatibility

Repository `pendhub-backend` menerbitkan `openapi-public.yaml` dari kontrak canonical sebagai bagian release *PendHub API Contract v2.0.0*, bersama checksum SHA-256, synthetic fixtures dan matriks API major ↔ template version ↔ manifest version. Pin versi + checksum pada kanal artifact sekolah; URL registry ditetapkan release engineering. Pakai public-only spec untuk types dan runtime validation. Validasi kombinasi Template 1 pada CI sebelum rilis. Integrasi preview dan revalidation memerlukan kontrak private terpisah dari canonical release yang sama, hanya pada server workload website dengan scope. Website menjalankan template terpasang; editor mengubah konfigurasi, tidak mengganti template runtime.

## Peta halaman dan operasi

| Route/area website | Operation ID | DTO atau output |
| --- | --- | --- |
| Shared shell, identitas, kontak, jam operasional | getPublicSchool, getPublicAppearance, getPublicNavigation | PublicSchool, PublicAppearance, PublicNavigation. |
| Beranda, highlight dan hero | getPublicHomepage, listPublicBanners | PublicHome, PublicBanner. |
| Profil, tentang, visi, kebijakan privasi serta halaman informasi lain | getPublicPage | PublicContent atau canonical redirect aman. |
| Artikel/berita, kategori dan detail | listPublicArticles, getPublicArticle | PublicContentSummary, PublicContent, PublicArticleRedirect. |
| Pengumuman dan agenda | listPublicAnnouncements, listPublicEvents, getPublicPage | Ringkasan, event dan halaman published scoped route. |
| Prestasi, fasilitas, ekstrakurikuler | listPublicAchievements, listPublicFacilities, listPublicExtracurriculars, getPublicPage | Ringkasan typed dan published page/route. |
| Program atau jurusan, pendidik, galeri | listPublicPrograms, listPublicEducators, listPublicGallery | Program/teacher approved projections dan resolved media. |
| SPMB, periode, jalur, syarat, FAQ | getPublicAdmissions | PublicAdmission list, current public period, applyUrl ke portal. |
| Media dan derivative aktif | getPublicMedia | Binary image gateway yang mengecek active/approved status. |
| Sitemap dan canonical | listPublicSitemap, getPublicPublicationHead, getPublicArticle, getPublicPage | SitemapEntry, PublicHead dan route envelope. |
| Semua resource yang memakai cache internal | getPublicPublicationHead | Head primary untuk revision/epoch dan canonical path. |

Website SSR memakai baseURL deployment HTTPS dari configured allowlist. Paginasi publik default 20/max 100 pada lists berhalaman, sort yang didefinisikan spec dan tie-break stabil. Semantic sections memisahkan empty resmi, 404, 503 dan loading. Private CTA membawa pengguna ke portal berizin.

## Identitas, appearance dan CMS

`PublicSchool` menampilkan info institusi yang disetujui, alamat, kontak, akreditasi opsional dan jam kerja menurut timeZone. `PublicAppearance` resolve warna HEX dan logo/favicon URLs; map ke semantic tokens. Validasi warna dan kontras WCAG 2.2 AA, pakai fallback manifest/semantic theme bila invalid selama diketahui revision tetap aman. Render logo/favicons hanya dari allowlisted public media gateway. Identitas publik pendidik berdasarkan approved snapshot, tanpa profil HR, akun atau kontak internal.

Navigation adalah header/footer typed nodes berisi label dan HTTPS allowlisted/internal routes. Jangan merender href yang berisi executable scheme, protocol-relative, credential atau origin yang tidak disetujui. CMS renderer menerima TEXT, HEADING, LINK, MEDIA dari published typed nodes dan escape teks. Tidak ada arbitrary HTML, user scripts, inline handlers, external iframe atau custom JS/CSS payload. Unknown node ditolak/fallback aman sesuai compatibility. Search/category hanya published DTO. SPMB menampilkan periode, pathway, syarat, FAQ, approved quota opsional dan applyUrl yang allowlisted; hasil individual dan berkas dibaca melalui portal setelah autentikasi.

## Media, cache dan revocation

Gunakan URL dari DTO public allowlisted yang meneruskan setiap permintaan ke gateway; derivatives serta optimizer ikut pemeriksaan revoke dan tidak membypass lewat storage origin. Per request buat dependency set (konten, school, navigation, appearance, media/sitemap bila dipakai) dan cek head primary pada budget bounded. Response HTTP mutable dan preview no-store. Cache server untuk public biasa memakai identity/version/epoch, usulan paling lama 5 menit, dan disajikan hanya setelah head membuktikan revision dan scope cocok. Response cache publik beserta SEO/OG/JSON markup/sitemap harus ikut revocation. API/head unreachable atau bukti tak cukup → 503; absent atau withdrawn → 404 tanpa membedakan. Asset denied menghapus img/OG yang dicabut; dependency yang tidak dapat dibuktikan safe menahan halaman sesuai kontrak. No stale CDN fallback dari cache yang tidak bisa diverifikasi. Request baru media ditolak pada revoke commit; bytes yang sudah diterima berada di luar kemampuan gateway.

## Preview dan revalidation

Dashboard memperoleh `createPreviewGrant` dengan resource dan revision persis. Browser POST token satu kali ke `handoffWebsitePreview` pada origin website approved; backend `redeemPreviewGrant` via workload, rekomendasi token TTL dua menit, scope session lima menit. Website melakukan 303 ke route sendiri tanpa proof dalam URL dan HttpOnly Secure scoped cookie; server resolve `getScopedPreview` via private workload. Verifikasi grant active/revoked. Preview dikecualikan dari shared cache, sitemap atau indexing; set no-store, noindex dan referrer policy no-referrer. Tenant data, admin preview payload, access token dashboard dan provider URL jangan muncul pada HTML public. Session invalid/expired hanya memberi safe missing preview.

`receivePublicationEvent` menerima event commit dari outbox melalui private ingress. Verifikasi signature raw bytes HMAC, timestamp, key ID, event ID, schema version dan scope. Exact duplicate idempotent; replay/digest mismatch ditolak dan event tertunda tidak mengembalikan revision lama. Bedakan delivered dengan purged dan laporkan `recordPublicationPurge` melalui workload hanya jika scope epoch dan bukti terverifikasi. Purge website, image variant dan sitemap/canonical path sesuai scope, lalu cek head primary dan cache dependencies.

## SEO dan error

Gunakan canonicalPath internal yang sah dan permanent redirect server untuk alias aktif sesuai response, tanpa open redirect. OG media hanya approved dan aktif; build metadata/JSON dengan typed escaping. Sitemap hanya published canonical paths, preview noindex, halaman yang revoked keluar dari sitemap dan OG. Jangan redirect 404 ke homepage. `404 RESOURCE_NOT_FOUND` absent/withdrawn, `503 SERVICE_UNAVAILABLE` ketika publish state tidak terbukti, `429` hindari thundering herd dengan Retry-After. Correlation ID boleh tampil pada error yang aman. Audit log integrasi tidak memuat token, HMAC proof mentah, private data, atau stack.

## Pengujian consumer

Uji semua route dan screen sizes, public fixture dan current-only template build, safe fallback warna dan asset, partial page availability, canonical alias, unpublish/asset revoke saat event tertunda, duplicate/invalid event, primary outage dan missing saat pulih. Snapshot HTML/metadata/sitemap/cache memastikan private academic, applicant identity dan draft tidak terproyeksi. Observability uji defacement response dan mapping event receipt ke hasil purge. Release kompatibilitas fixture, matrix, synthetic privacy dan restore/purge gate sebelum perubahan template atau rollout.

## Baseline integrasi Phase 09

Pin public artifact **2.0.0** dari backend. Namespace API tetap `/api/v1/public`. Perubahan artefak terkait rebaseline canonical praimplementasi. Seluruh 20 operasi dan DTO publik tetap. Gunakan Next App Router, Native Fetch server-side dan validasi scope approved. Portal link hanya berasal dari konfigurasi tepercaya. Statistik publik disembunyikan sampai ada approved projection. Preview terisolasi dan provider-specific deployment tetap conditional. CD-022 mewajibkan single-use, exact revision, short expiration, no-store/noindex, workload audience, HMAC per instance, replay dedupe, dan separate purge evidence. Tampilkan 404 bagi absent/withdrawn dan 503 ketika state publikasi tidak dapat dibuktikan.

## Changelog Phase 09

Artifact publik 1.0.0 → 2.0.0, URL dan DTO publik sama. Integrasi preview dan pemeriksaan publikasi diperjelas.
