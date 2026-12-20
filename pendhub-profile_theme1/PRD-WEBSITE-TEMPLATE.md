# PRD Website Template — School Public Website

**Versi:** 1.1 | **Status:** Draft — Requirement Refined | **Tanggal:** 5 Desember 2026 | **Repository:** `pendhub-profile_theme1`

## 1. Visi dan batas

PendHub menyediakan website sekolah yang cepat, mobile-friendly, aksesibel, dan informatif untuk siswa, calon siswa, wali, dan masyarakat. Template pertama memakai Next.js dan TypeScript. Setiap desain adalah proyek dan repository independen, memakai kontrak publik kanonis backend dan dipasang melalui deployment sekolah. Sekolah memiliki konfigurasi, domain, storage dan kredensial tersendiri. Backend, dashboard, dan website dapat dirilis independen tanpa source import lintas repository atau server pusat milik developer.

P0 mencakup profil/konten terbit, SEO, branding configurable, portal link dan informasi umum SPMB. Data berasal dari API sekolah. Backend tetap menjadi sumber kebenaran data, validasi, dan authorization. Website tidak mengakses PostgreSQL atau menjalankan logika akademik. Konten demo dan identitas sekolah yang di-hardcode dikecualikan dari production. Template tambahan P1 dan bukan dependensi uji release P0. Operator mengelola konten dan branding template terpasang, dengan identitas template read-only.

## 2. Riset referensi desain
Referensi dipilih berdasarkan relevansi fitur dan contoh praktik desain, bukan ranking trafik (tidak tersedia data popularitas terverifikasi). Jangan menyalin merek, foto atau desain secara identik.

| Referensi | Temuan dari halaman publik | Adaptasi produk |
|---|---|---|
| SMK Telkom Malang — https://smktelkom-mlg.sch.id/ | Profil, program vokasi, video profil, berita, prestasi dan akses layanan digital | Hero identitas kuat, kartu program, prestasi, portal quick links |
| Labschool UNJ — https://labschool-unj.sch.id/ | Berita institusi dan jalur informasi penerimaan | Navigasi profil dan berita yang jelas, CTA pendaftaran |
| PSB Labschool — https://psb.labschool-unj.sch.id/ | Informasi penerimaan dan FAQ per jalur/jenjang | Halaman SPMB dengan timeline, syarat, FAQ dan link aplikasi |
| SMK TELEKOM — https://smktelekom.sch.id/ | Publikasi berita, profil dan dokumentasi kegiatan melalui CMS | Konten dinamis, arsip berita, dokumentasi kegiatan |
| SchoolStatus — https://www.schoolstatus.com/blog/10-best-school-website-design-examples | Contoh navigasi intuitif dan informasi akademik | Navigasi ringkas, akses mobile, prioritas kebutuhan orang tua |
| Schudio — https://www.schudio.com/school-website-design/ | Branding sekolah, navigasi, accessibility, admissions | Semantic color tokens, WCAG target, CTA penerimaan yang jelas |

Kesimpulan: desain modern pertama sebaiknya mengutamakan foto sekolah autentik, identitas kuat, CTA SPMB, program/keunggulan, berita dan prestasi terbaru, serta jalur cepat menuju portal. Referensi diperiksa melalui penelusuran web tanggal dokumen; tidak dilakukan audit visual atau benchmarking performa langsung.

## 3. Stack dan arsitektur
Next.js App Router, TypeScript strict, server components default; client components hanya untuk interaksi. Tailwind CSS dan CSS custom properties, Lucide React, dan Playwright. Exact dependencies mengikuti CD-025. Pin versi Next.js/React yang kompatibel dan aman. Gunakan SSR/runtime untuk halaman mutable dengan primary head gate. Cache hanya untuk body snapshot yang masih cocok dengan head; halaman mutable tidak memakai static export. Data fetch server-side via public REST API; tidak connect langsung ke PostgreSQL.

```text
src/
  app/
    layout.tsx
    page.tsx
    profil/
    akademik/
    guru/
    berita/[slug]/
    pengumuman/
    agenda/
    prestasi/
    fasilitas/
    ekstrakurikuler/
    galeri/
    spmb/
    kontak/
    halaman/[slug]/
    api/revalidate/route.ts
    sitemap.ts
    robots.ts
    not-found.tsx
    error.tsx
  features/                # domain UI: school, news, admissions, gallery
  components/              # header, footer, sections, cards, accessibility
  lib/                     # typed API, validation, SEO, URL allowlist
  styles/                  # semantic tokens and template defaults
  config/                  # template manifest, deployment config
  tests/
```
Setiap template memiliki desain, komponen, layout dan styling independen; kontrak data sama. `TEMPLATE_ID`, version dan capabilities berasal dari deployment manifest, bukan setting yang dapat diubah operator. Tidak perlu theme engine lintas project atau monorepo.

## 4. Information architecture (P0)

Semua capability data dalam tabel relatif terhadap `/api/v1/public`. Preview memakai jalur terotorisasi tersendiri di §7. Data publik berasal dari projection eksplisit yang mengikuti lifecycle backend. Route UI dan nama field bersifat peta capability, dengan kontrak final pada OpenAPI.

| Halaman atau komponen | Data publik yang diperlukan | Capability |
|---|---|---|
| `/` | Hero dari banner CMS, headline, CTA, shortcut, sambutan, program, prestasi/berita, section opsional dan agregat yang disetujui | `/homepage`, `/school`, `/appearance` |
| `/profil` | Nama/jenjang, sejarah, visi/misi, sambutan, NPSN dan akreditasi bila terverifikasi serta disetujui | `/school`, `/pages/:slug` |
| `/akademik` | Program, jurusan opsional, ringkasan kurikulum terbit | `/departments`, `/pages/:slug` |
| `/guru` | Profil pendidik yang disetujui, dengan field publik eksplisit | `/teachers` |
| `/berita`, `/berita/:slug` | Daftar/detail artikel terbit, kategori, search/filter/sort dan pagination server-side | `/articles`, `/articles/:slug` |
| `/pengumuman`, `/agenda`, `/prestasi` | Pengumuman terbit dan tenggat, agenda/tanggal/lokasi publik, prestasi terverifikasi dan kategori | `/announcements`, `/events`, `/achievements` |
| `/fasilitas`, `/ekstrakurikuler`, `/galeri` | Fasilitas/foto, deskripsi/jadwal publik ekskul, album foto/video yang disetujui | `/facilities`, `/extracurriculars`, `/gallery` |
| `/spmb` | Periode, jalur, syarat, alur, deadline/FAQ dan CTA ke portal sekolah. Hasil individual, berkas dan formulir privat tetap pada dashboard | `/admissions` |
| `/kontak` | Alamat resmi, kanal layanan, jam operasional bila tersedia, tautan peta | `/school` |
| `/halaman/:slug`, `/privasi` | Halaman CMS terbit, pemberitahuan privasi dan kontak pengelola | `/pages/:slug`, `/pages/privasi` |
| Header, footer, portal link | Logo/nama, navigasi maksimum dua tingkat, tautan portal terkonfigurasi, kontak, sosial approved, privasi | `/school`, `/navigation`, `/appearance` |
| SEO dan redirect | Metadata per resource dan default sekolah, slug/canonical/redirect terverifikasi, sitemap terbit, URL aset OG approved | DTO resource, `/school`, `/sitemap` |

Modul opsional yang kosong dapat tidak dirender. Angka publik hanya dari agregat yang disetujui. Header/footer merujuk identitas resmi dan navigasi terbit dari backend. Domain portal/SPMB berasal dari deployment/config yang di-allowlist. Website memakai waktu yang dikembalikan backend untuk konteks layanan sekolah. Field data siswa, nilai, presensi, wali, HR privat dan dokumen SPMB berada di luar DTO, HTML/JSON serta cache publik.

## 5. Template 01 — Modern (usulan desain pertama)
Arah visual: modern, bersih, grid editorial, whitespace cukup, gambar autentik, warna sekolah sebagai aksen; hindari efek berlebihan. Desktop max content width sekitar 1200–1280px, mobile-first. Layout pertama:

```text
┌─────────────────────────────────────────┐
│ Logo + Nama | Navigasi | Portal Sekolah │
├─────────────────────────────────────────┤
│ Hero: foto sekolah + headline + CTA     │
│ [Profil Sekolah] [Pendaftaran SPMB]      │
├─────────────────────────────────────────┤
│ Quick links: Jadwal/Portal/Info/SPMB     │
├─────────────────────────────────────────┤
│ Sambutan kepala sekolah + profil        │
├─────────────────────────────────────────┤
│ Program / Jurusan / Keunggulan          │
├─────────────────────────────────────────┤
│ Statistik agregat yang disetujui        │
├─────────────────────────────────────────┤
│ Prestasi | Berita terbaru               │
├─────────────────────────────────────────┤
│ Fasilitas / Ekskul / Galeri             │
├─────────────────────────────────────────┤
│ Pengumuman & Agenda                     │
├─────────────────────────────────────────┤
│ CTA SPMB + Kontak                       │
├─────────────────────────────────────────┤
│ Footer + tautan privasi                 │
└─────────────────────────────────────────┘
```
Hero menggunakan satu gambar utama atau slider sederhana jika perlu, kontrol pause/manual jika autoplay; default no autoplay. Statistik tidak hardcode angka dan hanya tampil bila backend menyediakan agregat publik yang telah disetujui; tidak menampilkan data individual. Jika CTA jadwal memerlukan login, label jelas dan menuju portal. Optional sections collapse ketika kosong, tanpa placeholder rusak.

Template berikutnya: Classic dengan layout institusional dan editorial; Creative dengan bentuk lebih ramah anak dan aksen ceria. Keduanya P1 dan bukan deliverable implementasi saat ini. Semua template harus mendukung core pages, accessibility, security dan contract v1; desain tidak boleh menghilangkan akses fitur inti.

## 6. Branding dan appearance contract

Website membaca `/api/v1/public/appearance` untuk versi terbit. Kontrak publik memuat `primary_color`, `secondary_color`, `accent_color`, `background_color`, `text_color`, serta URL logo dan favicon approved yang sudah di-resolve (nama field rancangan `logo_url` dan `favicon_url`). ID aset hanya ada di DTO administratif dashboard/backend. Banner/hero berasal dari CMS melalui `/public/homepage`. Private storage key dan signed URL privat dilarang pada DTO publik.

Manifest deployment berversi memuat template identifier, template version, field appearance yang didukung, defaults, asset constraints dan versi kontrak kompatibel. Untuk template pertama primary/secondary wajib; field tambahan mengikuti capabilities. Backend `/appearance/capabilities` menyajikan manifest yang terpasang. Template menerima branding tambahan, termasuk tipografi, hanya jika dibatasi oleh manifest. External font injection, runtime template switching, dan custom CSS/JS bebas berada di luar fitur. Perubahan template dilakukan pada deployment yang kompatibel.

Validasi backend menjadi acuan untuk HEX, kontras pasangan semantic sesuai WCAG 2.2 AA, dan status media. Website memvalidasi kembali respons sebelum mengikat CSS custom properties `--school-primary`, `--school-secondary`, `--school-accent`, `--school-background`, dan `--school-text`. Gunakan warna on-primary/on-secondary yang memenuhi kontras dan fallback manifest yang aman jika field absen/invalid. Jangan menampilkan aset dengan origin atau klasifikasi tidak sah. Layout, komponen dan gaya internal tetap milik template.

## 7. Integrasi API dan caching

`SCHOOL_API_BASE_URL` server-only menunjuk backend sekolah sendiri. Website memakai DTO yang dibatasi pada `/api/v1/public/...` untuk halaman §4. Backend memiliki OpenAPI kanonis dengan REST v1, stable operationId, skema DTO, error, query allowlist dan versi kompatibel. Fetch server-side, pagination dan search di server. Website tidak menerima bearer admin, raw ORM entities, atau data akademik privat. Template pertama dan consumer contract tests cukup untuk P0. Template tambahan menguji versi kontrak kompatibel pada rilisnya.

- **Preview.** Admin berizin memperoleh token singkat yang terikat sekolah, resource dan revisi. Website menebusnya melalui capability preview backend, mengecek expiry/scope, dan merender revisi yang ditunjuk. Preview no-store, noindex dan tanpa shared cache. Token admin tidak dikirim ke website. Token preview tidak masuk log/telemetry atau diteruskan ke origin lain.
- **Publikasi dan invalidation.** Konten menggunakan lifecycle DRAFT, REVIEW bila diwajibkan, PUBLISHED, UNPUBLISHED, ARCHIVED. Preview, revisi baru dan restore belum mengubah versi publik sampai disetujui untuk publish. Website merender versi terbit. Publish, unpublish, archive, slug change dan media revocation menginvalidasi resource, halaman turunan, navigasi, sitemap, URL lama dan varian aset yang terdampak.
- **Event dan status.** `POST /api/revalidate` adalah jalur rancangan website. Verifikasi signature HMAC body, timestamp, scope instance, jenis resource/tag allowlist, dan replay protection. Proses event berversi secara idempotent, tolak event tidak sah, dan event lama tidak boleh mengembalikan revisi tercabut. Retry melalui backend outbox. Hasil sinkronisasi terukur diteruskan ke backend untuk status pending/sukses/gagal atau tertunda pada dashboard; status CMS terpisah dari status sync. Mekanisme acknowledgment, skema event serta batas propagasi sensitif ditetapkan di arsitektur.
- **Fallback dan pencabutan.** SSR/ISR dan cache tags mengikuti strategi render yang dipilih. Konten biasa memiliki target fallback TTL maksimum lima menit. Pada API timeout/gangguan, lakukan bounded retry untuk GET dan gunakan salinan publik hanya saat validitasnya bisa dipastikan. Konten dicabut dan aset yang kehilangan akses dilarang muncul lewat cache atau lazy fallback. Bila status aman tidak dapat dipastikan, gunakan 503 dan error state. Respons 404 hanya untuk resource publik yang memang tidak tersedia sesuai kontrak, bukan untuk kegagalan backend. TTL biasa bukan pengganti purge konten sensitif.
- **Media.** Hanya URL aset approved yang berasal dari backend/origin yang diizinkan. Karantina dan media privat tidak dapat dipakai dalam hero, logo, galeri atau OG. Revocation perlu menjangkau URL asal, varian image optimizer, halaman, metadata dan cache perantara. Detail arsitektur penyimpanan/caching tetap terbuka.

Atur `noindex` pada preview/staging, dan respons/headers yang mencegah penyimpanan bersama. Portal dashboard menangani autentikasi internal dan pendaftaran. PUBLIC adalah konteks anonim.

## 8. SEO, performa dan accessibility
- Metadata dinamis title/description/canonical/OG dari CMS dengan fallback. Canonical berasal dari domain deployment tervalidasi, bukan Host header arbitrary. Structured data School/EducationalOrganization, Article, BreadcrumbList hanya data nyata; tidak mengarang rating/akreditasi.
- Sitemap hanya halaman terbit/canonical; robots dan noindex preview/staging; semantic heading H1, breadcrumbs, internal links, slug stabil; redirect lama yang aman jika slug berubah. Social sharing image public approved.
- Next Image atau image pipeline yang kompatibel, width/height eksplisit, responsive sizes, lazy load bawah fold; prioritaskan hero, gunakan font lokal/subset, hindari banyak JS dan video autoplay.
- Target Core Web Vitals p75: LCP <=2.5s, INP <=200ms, CLS <=0.1 (target, bukan hasil pengukuran). Lighthouse mobile >=90 sebagai target lab pada halaman representatif; uji device/jaringan nyata sebelum release.
- WCAG 2.2 AA target: contrast 4.5:1 teks biasa, 3:1 teks besar, focus visible, keyboard navigation, skip link, alt text, landmark, reduced motion, label form, carousel controls. Uji mobile 360px, tablet, desktop.

## 9. Security dan anti-defacement

Gunakan HTTPS, CSP ketat dengan nonce/hash sesuai render, frame-ancestors, nosniff, Referrer-Policy dan HSTS setelah TLS tervalidasi. Renderer mengutamakan structured rich text. HTML, bila diperlukan, mengikuti allowlist sanitization yang sama dengan backend. Konten tidak tepercaya tidak dirender melalui dangerouslySetInnerHTML. Script/CSS arbitrary, HTML mentah, event handler, iframe bebas, skema URL tidak aman dan remote fetching arbitrary dilarang. Media dan embedding yang sah mengikuti origin allowlist tanpa wildcard, validasi SSRF/redirect dan klasifikasi approved. External links mengikuti kebijakan yang disetujui, termasuk verifikasi domain sosial sekolah. Ad network/script iklan berada di luar MVP.

Private-by-default mengikuti klasifikasi PUBLIC/INTERNAL/CONFIDENTIAL/RESTRICTED backend. Website hanya memakai PUBLIC projection. Nama atau foto yang diterbitkan secara editorial mengikuti dasar pemrosesan, pemberitahuan dan persetujuan yang berlaku. Foto atau berkas privat tidak dapat dipilih sebagai konten publik. Tracker memerlukan penilaian privasi. Website tidak menyimpan JWT, refresh/reset token, recovery codes atau secrets dalam output/telemetry; preview token sensitif juga tidak dicatat. Secret runtime berada di luar `NEXT_PUBLIC_*`. Pastikan staging tidak mengindeks data dan gunakan data sintetis pada pengujian.

Deployment memakai artefak immutable atau terverifikasi integritasnya, non-root, security/dependency/secret scans, patch rutin, HTTPS dan rate limit di edge sesuai hosting. Perlindungan registrar/DNS, hosting MFA, kredensial deployment, Git/CI dan akses developer mengikuti PRD backend §8. Monitor judul, metadata, isi halaman ter-render, redirect, tujuan tautan, integritas file/artefak, SEO spam dan status revalidation. Untuk defacement atau tautan perjudian, eskalasi insiden, isolasi jalur terdampak, simpan bukti, revoke akses/rotasi secrets, pulihkan revisi dan artefak tepercaya, purge seluruh cache terkait, lalu verifikasi konten, DNS/redirect, sitemap dan URL media sebelum memulihkan operasi penuh. Bukti dan tindakan direkam sesuai kebijakan akses dan privasi.

## 10. Acceptance criteria

Baseline engineering acceptance untuk satu deployment pilot memakai dataset sintetis lintas periode dan fixture SD/SMP/SMA/SMK. Kapasitas awal 2.000 siswa, 200 guru/staf, dan 200 pengguna serentak. API read p95 di bawah 500 ms, write p95 di bawah 800 ms. Upload dan ekspor berjangka panjang diukur terpisah. Availability target 99,5% per bulan, RPO maksimum 24 jam, dan RTO maksimum 4 jam. Target website adalah Lighthouse Mobile minimal 90, LCP ≤2,5 detik, INP ≤200 ms, CLS ≤0,1, dan WCAG 2.2 AA. Target aksesibilitas WCAG 2.2 AA juga berlaku untuk dashboard. Angka tersebut merupakan target validasi, bukan hasil ukur atau SLA.

Uji halaman representatif pada profil perangkat/jaringan pilot. Core Web Vitals pada p75, Lighthouse Mobile sebagai pengukuran lab, serta axe dan pemeriksaan manual. Uji cache dingin/hangat, invalidation, origin error, dan optimasi gambar. Target seluruh jenjang divalidasi dengan fixture sintetis.

| ID | Given | When | Then |
|---|---|---|---|
| WEB-AC-01 | Template pertama dan backend kompatibel, identitas sekolah tersedia | Pengunjung membuka halaman inti pada ponsel dan desktop | Navigasi, layout dan status loading/empty/error dapat digunakan; link portal/SPMB menuju domain yang disetujui; CTA privat tetap membawa pengguna ke portal. |
| WEB-AC-02 | Backend memakai kontrak v1 dan satu template terpasang | CI menguji build website terhadap consumer fixtures dan kombinasi versi | Skema, query/error, data dan kompatibilitas template pertama lulus. Release P0 tidak membutuhkan repository template tambahan. |
| WEB-AC-03 | Draft warna/logo dan konten ada, dengan satu token berizin dan satu token expired/out-of-scope | Preview dibuka lalu publisher menerbitkan revisi valid | Hanya token sah menampilkan draft tanpa shared cache/indexing dan versi publik lama tetap hingga publish. Setelah sinkronisasi, website merender versi baru tanpa redeploy rutin. |
| WEB-AC-04 | Warna di luar kontrak atau media logo tidak approved diterima dari respons uji | Website merender halaman | Fallback semantic yang aman digunakan dan URL tidak sah tidak dirender. Tombol/teks pasangan warna tetap mengikuti target aksesibilitas. |
| WEB-AC-05 | Artikel terbit dan sitemap, canonical, OG serta redirect terverifikasi | Slug diganti atau halaman di-unpublish/archive | Alamat lama mengikuti aturan aman, sitemap/metadata/cache diperbarui, dan revisi dicabut tidak muncul lagi. |
| WEB-AC-06 | Aset approved telah muncul pada hero dan varian gambar ter-cache | Aset dicabut dan event tertunda atau dikirim ulang | URL/aset turunan dan referensi publik terdampak mengikuti revocation; konten dicabut tidak kembali dari cache. Retry idempotent dan status terlacak. |
| WEB-AC-07 | API origin tidak tersedia dan salinan publik aman tidak dapat dipastikan | Pengunjung membuka resource saat outage, kemudian membuka slug yang benar-benar tidak ada saat layanan pulih | Outage menghasilkan state 503. Slug yang memang tidak ada menghasilkan 404. Cache tidak menyajikan konten yang telah dicabut. |
| WEB-AC-08 | Renderer menerima fixture konten berbahaya, event signature invalid/replay, atau URL remote di luar izin | Preview, public render dan revalidation dipanggil | Tidak ada konten aktif yang dieksekusi atau remote fetch tak sah; event invalid/replay gagal mengubah cache. |
| WEB-AC-09 | Akun pendaftar dan dokumen privat ada di backend | Audit memeriksa response data, HTML, sitemap, OG/JSON, URL media dan cache | Identitas pendaftar, dokumen, nilai, presensi dan data akademik privat tidak tersedia di jalur publik. |
| WEB-AC-10 | Monitoring aktif pada staging dan sekolah memiliki akses serta runbook | Simulasi berizin mengubah tautan, redirect atau metadata SEO, lalu petugas menjalankan penanganan | Monitoring mengirim alert, bukti disimpan, perubahan dicabut, dan halaman publik, metadata, sitemap, URL media serta redirect diverifikasi sebelum layanan normal. |

### Release gate produksi bersama (P0)

- Zero unresolved Critical security findings dan zero unresolved High security findings. Penutupan setiap temuan harus diverifikasi.
- Acceptance P0, authorization, dan privacy boundary tests lulus pada kombinasi release yang akan dipasang.
- Backup dan restore, deployment dan rollback, serta production hardening telah diverifikasi.
- Dokumentasi keamanan dan runbook operasional tersedia bagi sekolah.
- Kewajiban privasi yang berlaku telah diverifikasi.

Release production hanya dapat dinyatakan siap setelah seluruh gate terpenuhi.

## 11. Deployment dan maintenance
Contoh domain sekolah adalah `sekolah.sch.id` untuk website dan `admin.sekolah.sch.id` untuk dashboard. API dapat memiliki hostname sendiri sesuai deployment. Browser dashboard memakai reverse proxy same-origin sebagai baseline, dan website mengambil public API sekolah secara server-side. Domain, canonical, CTA, TLS, secrets dan origin tidak berasal dari input konten.

Template memiliki Git repository, build, SemVer, CI/CD dan deployment independen. CI meliputi lint, typecheck, unit, contract, build, E2E dan security scans. Rilis memakai matriks kompatibilitas, preflight, artefak berversi/terverifikasi, smoke test, distribusi patch dan rollback kompatibel dengan DB/konten. Backup dan restore konten/media/konfigurasi mengikuti operasi sekolah. Catat domain/registrar, HTTPS, revalidation, variables, licence aset, monitoring dan prosedur upgrade. Sekolah memegang akun/kredensial operasional dan dapat mencabut akses developer. Operasi dan pemulihan tidak memerlukan runtime pusat milik developer.

## 12. Scope lanjutan dan keputusan terbuka
**P0** mencakup akun dan permission, identitas sekolah, siswa/guru/staf, akademik, enrollment dan assignment, presensi siswa dan staf, nilai dan rekap, SPMB, CMS, media, appearance, template website pertama, audit, keamanan, backup, recovery, dan deployment.

**P1** dapat mencakup rapor PDF resmi, kenaikan kelas massal, QR dinamis, template tambahan, publikasi terjadwal, notifikasi lanjutan, impor master tambahan, dan advanced reporting. Kanal aman untuk undangan, reset, dan verifikasi akun termasuk P0.

**P2/pengembangan lanjutan** mencakup portal wali, LMS, pembayaran SPP, perpustakaan, inventaris, payroll, aplikasi mobile native, dan advanced analytics. GPS bersifat opsional untuk masa depan dan biometrik dikecualikan dari MVP. Integrasi eksternal atau pendidikan memerlukan izin dan spesifikasi tersendiri. Runtime template switching, arsitektur SaaS multi-tenant, dan injeksi kode bebas berada di luar scope.

Untuk website, peningkatan seperti pencarian lintas konten, multilingual, analytics yang menghormati privasi, jadwal publik lanjutan dan virtual tour tetap kandidat setelah MVP. **OPEN_DECISION** meliputi desain visual final, foto/font/copywriting yang disetujui sekolah, provider hosting, detail cache/revalidation/acknowledgment, TTL token preview, mekanisme pencabutan URL media, dan verifikasi dasar pemrosesan serta kebijakan privasi publik.

Dokumen terkait: PRD-BACKEND.md, PRD-DASHBOARD.md.

## 13. Changelog

| Versi | Perubahan | Finding terkait |
|---|---|---|
| 1.1 · Draft — Requirement Refined · 5 Desember 2026 | Pemetaan identitas resmi, public DTO, konten SEO, SPMB, serta kontrak template pertama (§§1, 4, 7) | FR-002, BR-005, INT-003, MVP-001 |
| 1.1 | Lifecycle terbit, manifest berversi, aset approved, token preview, event dan pencabutan cache (§§6–7) | BR-006, INT-002, INT-004, SEC-004 |
| 1.1 | Renderer aman, privasi publik, respons defacement, rilis independen, pilot dan gate bersama (§§8–12) | SEC-003, SEC-005, SEC-006, SEC-007, PRIV-001, PRIV-002, NFR-001, NFR-002, OPS-001, OPS-002, AC-001, AC-002 |

## Klarifikasi Phase 09

PRD 1.1 tetap. Tailwind CSS, semantic CSS custom properties, Lucide React dan App Router disetujui. Kontrak public artifact 2.0.0 mempertahankan proyeksi dan URI publik. Statistik publik optional tetap disembunyikan sampai approved DTO tersedia. Link portal hanya dari trusted configuration. Preview/publication mengikuti CD-022 dan provider verification.

## Changelog Phase 09

Engineering clarification tooling, support dan CD-022. Acceptance ID PRD 1.1 dipertahankan.
