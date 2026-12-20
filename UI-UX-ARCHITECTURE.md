# PendHub — UI/UX Architecture

Phase 09 · 5 Desember 2026 · PRD 1.1 · API 2.0.0 · **READY WITH CONDITIONS**

## Ringkasan

PendHub mendesain satu dashboard React role-aware untuk pekerjaan akademik dan administrasi, serta website Next.js Template 01 untuk informasi resmi sekolah. Keduanya dapat dirilis secara independen dan memakai artefak kontrak yang dipin. Rancangan mendahulukan tugas nyata: check-in ponsel, data master terstruktur, verifikasi berkas pendaftar, dan publikasi dengan status yang terbukti. Phase 09 dapat dimulai atas instruksi eksplisit dengan blocker di bawah tetap terbuka.

## Prinsip lintas repository

Satu instance dan batas data tiap sekolah. Backend tetap pemilik permission, data scope, waktu, status, perhitungan dan transaksi. Frontend memetakan capability ke navigasi, memprioritaskan tugas sesuai role, dan menampilkan bukti atau alasan penolakan. Rilis independen menggunakan version, compatibility matrix dan checksum artefak canonical/public. Judul status, bahasa, keyboard, error pattern dan semantik token serupa. Token branding dashboard dan appearance website terpisah. Template identifier tetap read-only.

## Persona

Asumsi perangkat, literasi dan hambatan berikut perlu divalidasi dalam wawancara sekolah dan uji tugas singkat. Role contoh selalu tunduk pada izin dan scope aktual.

| Persona | Tujuan | Tugas/fitur | Perangkat asumsi | Kebutuhan info | Literasi asumsi | Aksesibilitas | Keamanan | Hambatan potensial |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SCHOOL_OWNER | Arah dan kontrol sistem, baca audit, approve independent | Review exact grants, risk dan status account | Laptop dan ponsel untuk triage | Changes, expiry, status sesi, handover | Sedang; alur approval jarang sehingga wording penting | Focus aman dan state/expiry terbaca | MFA, separation dan scope; owner bukan akses akademik umum | Approval berulang/ambigu dan recoverability |
| PRINCIPAL | Memantau rekap dan review hasil | Approval nilai/koreksi, laporan, presensi pegawai | Laptop/tablet, ponsel saat bertugas | Periode, scope report, jumlah yang resmi dan status review | Sedang; familiar tabel | Teks status, chart dan tabel ekuivalen | Independent approvals dan mandat akses | Ringkasan terlalu padat atau status publish bercampur |
| OPERATOR | Mengelola banyak record dan penerbitan | Master, akun, impor, kalender, CMS/media/appearance | Monitor desktop/laptop dengan keyboard | Filter, histori, validation findings dan sync state | Bervariasi, terbiasa spreadsheet | Keyboard row entry, reflow, focus dan error summary | Field allowlist, import purpose, admin gate, redacted audit | Filter lambat, commit ambigu, bulk error sulit dilacak |
| TEACHER | Membuka sesi, cek roster dan isi nilai | Jadwal, kelas scoped, presensi siswa dan diri, gradebook | Ponsel saat kelas, laptop untuk gradebook | Occurrence waktu sekolah, eligible roster dan versi gradebook | Bervariasi; waktu terbatas | CTA 44 px, keyboard grade entry dan list alternative | Assignment efektif dan field edit guru ditahan | Waktu terbatas, koneksi kelas dan overlap kelas |
| STAFF | Catat masuk atau keluar sendiri | Jadwal kerja, receipt, histori dan koreksi | Ponsel low-cost, jaringan sekolah bersama | Occurrence saat ini, timestamp server dan status koreksi | Dasar hingga sedang | One primary action, target sentuh, teks status | Scope diri sendiri, late/missing state authoritative | Shift lintas hari, bingung jadwal vs occurrence |
| STUDENT | Cek jadwal, hadir dan lihat nilai terbit | Mobile check-in, histori, pengumuman, published grades | Ponsel pribadi atau bersama | Eligibility sesi, receipt waktu asli, periode/nilai milik sendiri | Dasar dan beragam | Bahasa ringkas, touch targets, low bandwidth dan zoom | No persistent token, data anak sendiri, safe logout | Koneksi lambat, retry berulang, perangkat dipakai bersama |
| ADMISSIONS_OFFICER | Review berkas dan putuskan seleksi sesuai kuota | Antrean, periksa dokumen, minta revisi, kuota dan konversi | Desktop/laptop | Mandat, checklist upload/scan, policy dan status application | Sedang; familiar Excel | Accessible comparisons, pola checklist | Berkas privat scoped, quota authoritative, approval sesuai policy | Lonjakan antrean dan duplicate intent |
| APPLICANT | Lengkapi pendaftaran dan baca hasil pribadi | Registrasi, draft, upload, perbaikan, daftar ulang | Ponsel atau perangkat keluarga | Syarat, progress resmi, file status, result sendiri dan deadline | Dasar, mungkin baru sekali menggunakan sistem | Wizard terarah, resume, error fokus dan zoom | Isolation data dan file privat, generic pre-auth | Foto besar, scan pending dan koneksi putus |
| Pengunjung anonim | Mencari identitas sekolah dan SPMB | Navigasi, profil, program, berita, kontak dan CTA portal | Ponsel/desktop, perangkat pembaca layar | Informasi resmi aktif, tanggal/tautan aman dan kontak | Beragam | Semantic navigation, reflow, alt dan high contrast | Public DTO, route validation dan fail-safe cache | Menu terlalu padat, link phishing atau lokasi halaman tidak pasti |


## Arah dashboard dan pilihan teknologi

Modern Enterprise Dashboard mengutamakan data readable, form satu tujuan, visual neutral dan primary action mudah dituju. React, TypeScript dan Vite mengikuti baseline. CD-024 menetapkan Mantine UI/Form/Charts, Tabler Icons, React Router, TanStack Query, Axios terpusat dan Zod. React Router menangani navigation and route state. TanStack Query memiliki cache server state; loader hanya mengoordinasi query yang sama. Mantine Form mengelola input dan adapter Zod untuk tipe field serta pemetaan JSON Pointer. Gunakan satu pemilik form, satu cache, dan satu kebijakan transport. [Mantine Form](https://mantine.dev/form/use-form/) · [React Router](https://reactrouter.com/start/modes) · [TanStack Query cancellation](https://tanstack.com/query/latest/docs/framework/react/guides/query-cancellation).

Fetch wrapper memusatkan auth header, abort/cancel, response error normalization dan refresh single-flight lintas tab. Axios memiliki interceptors siap pakai, tetapi frontend tetap harus mengelola replay, collision dan scope cleanup. Byte progress upload dapat memakai satu adapter XHR yang mengikuti kebijakan Fetch wrapper, tanpa menjadikan progress pengiriman sebagai status scan. Mantine Charts diusulkan hanya untuk widget analitis yang punya data resmi, memakai Recharts sebagai dependensi jika tim memilih adapter tersebut. Hindari penggunaan API chart library kedua bersamaan. Bandingkan direct Recharts jika kebutuhan aksesibilitas/visual tidak terpenuhi. Semua chart punya tabel alternatif. Tiptap restricted extensions adalah proposal untuk rich text; editor dan parser menegakkan node contract dan typed adapter. [XMLHttpRequest upload events](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/upload) · [Mantine Charts](https://mantine.dev/charts/getting-started/) · [Tiptap Schema](https://tiptap.dev/docs/editor/core-concepts/schema).

## Arah website

Modern Academic, mobile-first, navigasi dua tingkat maksimum, hero identitas sekolah dan CTA resmi, section CMS opsional sesuai konten terbit. Template 01 memiliki layout dan styles sendiri. Public DTO menyediakan ringkasan publik, navigasi, media approved, SPMB dan SEO. Data privat tidak masuk prop client, HTML, metadata, sitemap, logs, atau cache. Publish tidak memerlukan rutinitas frontend redeploy. Website berkewajiban menampilkan 404 atau 503 berdasarkan bukti publication state.

## Autentikasi, keamanan dan privasi UX

Access JWT 15 menit in-memory, refresh opaque di cookie HttpOnly, CSRF dan same-origin proxy. Login dan recovery memakai pesan generik. MFA challenge, enrollment dan recovery codes memakai proof yang terbatas, credential tidak ditampilkan atau dicatat. Pada collision refresh, UI menahan permintaan dan menjalankan probe sesuai kontrak. CURRENT membolehkan maksimum satu upaya baru yang terkoordinasi. Jika tak dapat dipastikan, login ulang. Revoke, ganti akun dan logout membatalkan query, menghapus private state, blob dan late response. 503 dibedakan dari sesi tercabut. 

| Baseline Phase 07 | Perlakuan UI dan bukti desain |
| --- | --- |
| REV-009, RBAC-001 | UI provisional menampilkan exact request, aktor, target, perubahan, versi dan expiry. Approval dan eksekusi memerlukan proof scoped dan exact version sesuai CD-011. Backend mengendalikan MFA, reauth, independence dan owner guard. |
| RBAC-002 / REV-005 | Route dan tab menunggu scope. Guru hanya roster minimal pada assignment efektif. Edit master siswa guru ditahan. Field sensitif dirender hanya dari DTO yang berhak. |
| SEC-001 | Step-up berbasis challenge, pending/revoked berbeda, no persistent access token dan no unsafe replay. |
| SEC-003 | Label aman, content renderer typed, tidak ada arbitrary HTML/JavaScript/CSS/iframe. Browser auth/preview no secret storage. |
| SEC-004 | Tampilkan upload, scan, klasifikasi, available dan revoked terpisah, private file via gateway, approved picker hanya aset clean/current. |
| SEC-005 | Audit redacted dan publication events terlihat oleh pengguna berizin. Alert provenance dan eskalasi incident mengikuti playbook sekolah; severity/resource detail tambahan tidak ditampilkan tanpa DTO. |
| INT-004 | Draft dan published terpisah, preview memakai POST proof sekali pakai dan isolasi noindex/no-store. Commit, delivery, purge pending, purge verified dan failure dibedakan. |
| PRIV-001/002 | Purpose scoped, applicant privacy, pembatasan media dan ekspor. Retensi, legal basis, consent/wali dan insiden menunggu validasi sekolah serta legal. |

## Aksesibilitas dan responsif

Target WCAG 2.2 AA. Teks biasa 4,5:1, teks besar dan kontrol bermakna 3:1; desain target utama 44 px dan penuhi kriteria minimum WCAG 24 px atau exception yang berlaku. Verifikasi 320 CSS px, 200% text zoom, keyboard, screen readers, focus visible/unobscured, form labels dan error associations, dialogs, semantic tables, alt text, atau chart text equivalent. Status selalu punya label. Ponsel memakai drawer, stack content, jadwal list, form step/touch. Scroll horizontal hanya lokal pada data dua dimensi esensial; hadirkan alternatif entry/reading. Motion optional dan menghormati reduced-motion. [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

## Traceability API dan verifikasi desain

Seluruh 347 operasi dikelompokkan menurut layar langsung, pendukung, operasi pekerjaan latar yang diamati melalui status, integrasi internal, probe privat, atau tanpa UI langsung. Catalog dashboard dan website merujuk exact operation ID, permission dari OpenAPI dan profil keamanan Phase 07. Query/mutation separation mengikuti metode canonical dan tipe semantik. Rute frontend usulan berbeda dari path server. Endpoint revalidation, receipt dan health tidak memperoleh halaman UI. Baseline acceptance diperiksa terhadap 40 PRD scenarios dan 63 security scenarios. Yang membutuhkan backend, konfigurasi, incident drill atau deployment tetap menjadi pembuktian sistem. Lihat [dashboard information architecture](pendhub-dashboard/docs/ui-ux/INFORMATION-ARCHITECTURE.md), [user flows](pendhub-dashboard/docs/ui-ux/USER-FLOWS.md), dan [website architecture](pendhub-profile_theme1/docs/ui-ux/WEBSITE-ARCHITECTURE.md).

## UX_API_GAP dan UX_DESIGN_CONFLICT

| ID dan layar | Bukti dan dampak | Usulan resolusi, pemilik, dan gate |
| --- | --- | --- |
| UX-API-01 · D-SELFCHECKIN | `listMyEligibleStudentAttendanceSessions` memberi sesi eligible dan receipt milik sendiri. | DESIGN_APPLIED CD-016. Kirim ID dari discovery dan perlakukan commit sebagai keputusan server. |
| UX-API-02 · D-SELFWORK | `listMyCurrentStaffAttendanceOccurrences` memberi occurrence self-scoped, jendela, status dan allowed actions. | DESIGN_APPLIED CD-017. Shift/cuti tetap school-policy gate. |
| UX-API-03 · Overview | `Overview` hanya memiliki roleContext dan optional studentCount, employeeCount, pendingApprovals, applications, finalizedAttendance dan publishedGrades. Tidak ada completeness master, pending grade entries, accounts total atau metrik operator lintas domain. | Gunakan field yang hadir dan list scoped bila berizin. Tampilan status tanpa total. Jika angka dibutuhkan, product/backend mengajukan DTO agregat paling kecil. |
| UX-API-04 · W-HOME dan W-PROGRAM | `PublicHome` punya headline, optional summary, banners dan highlights. Tidak ada field approved aggregate statistics atau taxonomy jurusan terpisah di public projection. | Hilangkan statistik struktural dan jurusan special jika tidak dipublikasikan. Program tersedia via `listPublicPrograms` dan editorial content via `getPublicPage`. DTO baru menunggu approval privasi/kebutuhan. |
| UX-API-05 · D-SELFGRADES dan D-STUDENT | `SelfPublishedGrade` adalah hasil terbit per mapel/semester versi. Breakdown assessment, GPA/agregat dan dokumen siswa generik belum ada di kontrak self. | Pertahankan daftar/scope yang dirilis. Detail sesi dan sumber dapat ditambahkan hanya setelah approved fields dan purpose. |
| UX-API-06 · D-MEDIADETAIL dan D-AUDIT | `MediaView` tidak memuat daftar dependensi penggunaan; `AuditEvent` tidak memuat severity, affected object detail atau incident status. | Tampilkan metadata/hasil aksi dan timeline redacted saja. Proposed impact/alert DTO minimal bila kebutuhan disetujui editorial/security. Audit tidak bisa diedit. |
| UX-API-07 · D-IMPORT | Preview berisi rowNo, field, code dan baris typed. Canonical tidak menyediakan endpoint download template CSV. | Sertakan template statis versi release sebagai opsi setelah backend mengesahkan kolom/format dan checksum, atau ajukan API bila format dinamis. Fitur unduh template masih provisional. |
| UX-API-08 · D-EXPORT | `createReportExport` P0 bounded dan `ExportStatus` domain-specific. Ekspor besar dan mapping cross-domain `getAsyncOperation` belum siap. | P0 gunakan domain status/download. P1 ekspor besar punya state queued/processing di desain, tetapi tidak dirilis sampai APID-035 dan REV-004 disetujui. |
| UX-API-09 · D-SCHEDULE dan D-REPORT | Rancangan mengevaluasi filter ruang, pegawai, kelas, subject, periode dan status. Canonical menerima subset berbeda per operasi. | Render hanya parameter yang ada pada OpenAPI untuk setiap endpoint. Tampilan ruang/subject scoped additional filters menunggu kontrak bila diperlukan. |
| UX-API-10 · W-HOME dan W-PORTAL | PublicSchool tidak punya portalUrl/mapsUrl. `PublicAdmission.applyUrl` dan approved safe navigation dapat membawa pengunjung ke destination yang sah. | Anchor portal memakai konfigurasi origin tepercaya atau entry nav approved. Halaman kontak menampilkan tautan peta valid hanya via editorial approved. Endpoint redirect alias opsional dan tidak menerima destination dari query. |
| UX-C01 · REV-009 | Canonical 2.0.0 mendefinisikan scoped step-up untuk tujuh operasi. | DESIGN_APPLIED CD-011. Verifikasi MFA/policy, expiry, exact approval dan guard sebelum rilis. |
| UX-C02 · Presensi | Discovery self-scoped tersedia untuk siswa dan pegawai. | Tampilkan hanya status terkontrak. Histori bukan bukti eligibility atau keputusan baru. |
| UX-C03 · Sync dan background | Istilah “Selesai” pada commit, delivered event dan purge akan membingungkan jika diringkas satu badge. | Gunakan UI status terpisah dan bukti backend per scope. Jangan menambah status wire di Phase 08. |

## Blocker lintas fase dan usulan revisi

| Keputusan sumber | Scope tertahan dan perilaku yang masih bisa didesain | Penutupan sebelum implementasi atau rilis |
| --- | --- | --- |
| REV-009 / RBAC-001 | Protected target untuk `suspendUser`, `reactivateUser`, `disableUser`, `revokeUserSessions`, dan workflow `approvePrivilegeRequest`, `rejectPrivilegeRequest`, `executePrivilegeRequest`. Safe read dan proposal exact change dapat digambarkan. | CD-011 disetujui. Wajib bukti runtime metadata, binding, independent approval dan owner guard sebelum rilis. |
| REV-001 / GAP-01 / APID-015 | Version-token master siswa, HR, konfigurasi, applicant, relasi dan occurrence. Read dan form state conflict tetap dapat dirancang. | CD-014 menetapkan version owner dan atomic CAS. Uji conflict/ABA sebelum rilis. |
| REV-002 / GAP-02 | Bukti verifikasi daftar ulang kedua dan konversi yang bergantung padanya tetap provisional/blocked. | Panitia/sekolah memilih aturan bukti lalu data/backend menyetujui persistence dan DTO. |
| REV-003 / GAP-03 | Koreksi profil siswa 202 handoff terbatas, tanpa claim tracking/durable status. | School owner tentukan proses handoff, privacy review, schema optional dan response expectations. |
| REV-004 / GAP-04 | Job generic tertahan; status domain upload/import/export tetap dipakai. | Durable correlation dan izin expiry/revoke, lalu spec dan safe poll. |
| REV-005 / GAP-05 | Guru tidak mengubah master siswa; daftar scoped read tetap tersedia. | Allowlist field dan assignment policy disetujui, lalu API authorization/DTO dan verification fixtures. |
| REV-006/007 | Pesan memakai envelope canonical dan rute UI berbeda secara eksplisit. | Verifikasi adapters dan mapping consumer, tanpa rename lintas dokumen otomatis. |
| REV-008/010 / ADR-004 | Safe reauth tersedia ketika outcome refresh ambigu. Gate hanya pada collision branch yang memerlukan binding. | CD-012 memerlukan bukti binding/classifier dan bounded probe, lima detik kandidat uji. |
| APID-032/033/034 / DBD-009/010/012 | Staff shift/cuti, aturan rounding/remedial, form dan matching SPMB. | Sekolah mengesahkan kebijakan, backend menyediakan representasi dan QA menguji status UI. |
| SDEC-017–026 / OPS-001/002 | Upload purpose caps, scanner/storage, active stream target, workload preview/publication, independent release. | Provider/spike dan security verification diperlukan sebelum produksi. |
| PRD/PRIV-001/002 / SDEC-036 | Data anak, analytics, public photos, retention, rights & incident notification. | Validasi sekolah/legal sebelum produksi dan sebelum memperluas projection. |

## Register keputusan UX

| ID dan konteks | Opsi | Rekomendasi | Alasan dan trade-off | Dampak API | Keamanan | Aksesibilitas | Implementasi | Status | Validasi |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UXD-001 Arah visual dashboard · Portal dipakai berulang dalam tugas padat | Enterprise netral, colorful dashboard atau decorative cards | Modern Enterprise Dashboard | Hierarchy dan tabel lebih mudah dipindai; ekspresi visual dibatasi | DTO tetap; no invented metrics | Status nonspekulatif dan terlabel | Kontras dan urutan fokus terlihat | Token, AppShell dan layout specs | PROPOSED | Uji scan tabel dan time-to-task operator |
| UXD-002 UI component library · Vite React memerlukan primitives | Mantine, headless + custom, design system bespoke | Mantine sebagai primitives usulan | Form dan overlay konsisten; review footprint dan customization | Props izin dari adapter | No styling as auth, strict content boundaries | Audit keyboard, drawer/dialog dan data table | Pin library setelah spike ADR-016 | REQUIRES_APPROVAL | Pilot dialog/forms/large table mobile |
| UXD-003 Icon library · Menu dan status perlu simbol konsisten | Tabler, Lucide dan SVG internal | Tabler modular | Kumpulan kecil dan mudah tree-shake; membutuhkan accessible labels | Tidak berubah | Icon tidak mengungkap role/data | Label text dan aria-hidden dekoratif | Map icons ke registry menu | PROPOSED | Audit nav and status non-color |
| UXD-004 Typography · Data padat dan pendidikan di perangkat beragam | Inter, Source Sans 3 dan system sans | Inter dashboard + system fallback; website Source Sans 3 atau Inter sesuai manifest | Tampilan mudah dipindai; self-host menambah file font | Website typographyKey hanya bila supported | No remote font URLs | Reflow, contrast dan tabular numerals | Font packaging bounded | PROPOSED | Uji mobile cold load, 200% zoom, display angka |
| UXD-005 Form library · Tim ingin maintain form field dan error pointer | Mantine Form, React Hook Form | Mantine Form dengan parser/validator Zod scoped | Satu integrasi primitives dan validation adapter; nilai async/reset harus diuji. RHF fit kompleks bila Mantine gagal pilot | API tetap validator akhir, JSON Pointer adapter | Submit only dirty allowed fields | Label/describedby/error focus | Hanya satu form owner, jauhkan server-state dari form buffer | REQUIRES_APPROVAL | Pilot grading, forms dinamis, import and applicant wizard |
| UXD-006 HTTP client · Refresh replay, cancel, upload byte progress | Native Fetch, Axios, Fetch + XHR upload adapter | Axios terpusat | AbortSignal, controlled retry dan upload progress | URL API same-origin dan semantics stable | Single-flight, exact retry and CSRF; no token persistent | Progress text dan cancel accessible | Single transport, app-owned cross-tab coordinator | APPROVED_WITH_CONDITIONS CD-024 | Cross-tab 409, auth replay, upload abort/progress fixture |
| UXD-007 Server-state · Predictable stale and scoped cache | TanStack Query atau manual cache | TanStack Query satu pemilik query cache, React Router data mode mengoordinasi route | Cancellation, pagination, invalidation nyata; cache lifetime harus disiplin | Pinned OpenAPI operations, server pagination | Scope baseline, clear on revoke/logout and actor change | Loading dan stale state terbedakan, live announce | No duplicate loader cache dan filter normalizer | REQUIRES_APPROVAL | Simulasikan account switch dengan late response |
| UXD-008 Design tokens · Website dan dashboard pakai branding domain berbeda | Global school theme, independent semantics | Tokens dashboard neutral/blue dan website manifest map | Konsistensi within product, school branding tetap domain website | Website supported fields dan safe defaults | Validated output, no CSS injection | Contrast test per semantic pair | Theme abstractions repo-lokal kecil | PROPOSED | Uji invalid field, dark subset and contrast pairs |
| UXD-009 Sidebar · Role capability bervariasi | Flat list, grouped capability sidebar | Grouped desktop sidebar dengan menu per permission | Menekan overload; perlu scope dan catalog exact | getMe dan canonical permissions | No unauthorized prefetch | Focus/aria-current dan label menu jelas | Registry satu per dashboard | PROPOSED | Probe role combinations dan URL langsung |
| UXD-010 Mobile navigation · Peran punya jumlah alur berbeda | Drawer universal atau bottom nav tetap | Drawer dan primary CTA sticky bila tidak obscure focus. Bottom nav P1 diuji hanya bila 3–5 tugas stabil | Satu navigasi untuk multi-role; beberapa tap tambahan | Route config dan capability readiness | Tidak render private views sewaktu loading | Touch 44 px, foco kembali dan reduced motion | Responsive shell dua ukuran | PROPOSED | Uji 320–430 px dan siswa guru dengan cohort kecil |
| UXD-011 Multi-role · Pengguna merangkap tugas | Gabung semua menu, switch per role kerja, multi-login | Work context optional dan capability nav scoped | Mengurangi beban keputusan, perlu clear scoped queries saat switch | roleContext untuk overview jika contract declared | Switch tidak menambah grant/tenant | Label context dan focus stable | Context hanya untuk tata letak dan filter | PROPOSED | Uji overlap role dan revoke saat context switch |
| UXD-012 Dashboard widgets · Data ringkasan DTO optional | Cards sample count atau metric authority + links | Tampilkan field authoritative bila grant/field; P0 tanpa inferensi raw rows | Kejujuran state dan p95 dibanding semua kartu wajib | Uncovered metrics masuk UX-API-03 | Small cells scoped, privacy not leak | Text alternative dan labels | Widget lane berdasarkan role dan scope | PROPOSED | Verifikasi empty vs api field absent vs zero |
| UXD-013 Data table · Operasi pada data besar | Client filter whole-data, server page, virtualized MVP | Server pagination/search/filter, native semantic table dengan summary mobile | Kinerja dan scope, banyak requests perlu cancel | page/limit, sort allowlist | No extra unauthorized columns/query | aria-sort dan scroll lokal; alternative compact | Table primitives dan feature DTO adapters | ACCEPTED_BASELINE | 5000 fixture with paged test and keyboard on 320 px |
| UXD-014 Gradebook · Nilai banyak kolom dan perlu keyboard | Full spreadsheet clone, entry form, semantic grid dan row form | Semantic table dengan edit terarah dan form per entry/mobile | Efficient repeated entry, a11y complexity diuji | Bulk atomic+expectedVersion, precision from backend | Assignment/live scope, no published leaks | Keyboard row/column cues and no drag reliance | Component GradeGrid scoped | PROPOSED | Nilai null/0, 409 dan screen reader grid alternatives |
| UXD-015 Presensi · Check-in ponsel dengan network lemah | List manual, mobile CTA authority, QR/GPS | CTA mobile dengan eligibility server dan receipt | Discovery approved; commit tetap otoritatif server | UX-API-01/02, no invented IDs | Key replay exact, server clock, individual scope | 44 px target, no color-only status | Receipt & partial gates | DESIGN_APPLIED CD-016/017 | Test eligible discovery, duplicate receipt dan deny |
| UXD-016 Wizard pendaftar · Pengguna perlu menyelesaikan docs/draft | Form single page atau wizard scoped | Step progression dan simpan draft server | Beban kognitif lebih kecil, membutuhkan status/policy schema | Existing application operations; APID-034 provisional | File private, owner-only dan scope pre-auth | Accessible steps/form errors | Keep actor-scoped form state in memory | REQUIRES_SCHOOL_POLICY | Uji dengan internet lambat dan scan fail |
| UXD-017 Editor CMS · Editor perlu struktur fleksibel dalam typed contract | Plain text, restricted Tiptap, raw HTML | Restricted Tiptap as proposal, schema-bound nodes | Familiar controls; library/extensions harus diaudit | CMS node version dan managed asset IDs | Typed sanitization dan preview isolation | Semantic toolbar, headings and keyboard | Content adapter and tests after library approval | REQUIRES_APPROVAL | Validate unknown nodes, undo/redo and sanitized render |
| UXD-018 Preview appearance · Operator perlu lihat actual template | Cross-origin iframe, editor approximation, secure POST handoff | Approximation berlabel plus handoff template terpasang | Actual intent accurate, perlu buka view/context | createPreviewGrant plus internal handoff scoped | Short grant no query/no-store/noindex, no include portal credential | Responsive quick mock via viewport, user initiated | Resolution SDEC-025/REV-010 where relevant | REQUIRES_SECURITY_REVISION | Same cookie attributes, revoked and expired preview tests |
| UXD-019 Media library · Daftar mencampur tipe publik dan privat | Satu galeri generik atau grid/list labelled | Grid/list segmented purpose/class dan state scan | State clearer, perlu akses filter yang benar | Existing MediaView; reference count UX-API-06 | Approved picker only, download fresh authorize | No thumbnail-only actions | Feature media adapter reuse in appearance/CMS | PROPOSED | Test staged scan, revoked and private links |
| UXD-020 Error presentation · Backend stable envelope | Raw error toast, uniform alert only, field+summary | Stable code to localized safe text, field JSON Pointer and severity | Actionable tanpa bocor, mapping needs drift checks | Preserve PRD envelope and Retry-After | Redacted logging, no foreign resource claims | aria-live and focus on error summary | Shared state and error adapter | ACCEPTED_BASELINE | UI fixtures for code drift, 403/404/503 |
| UXD-021 Async jobs · Status dari domain dan future large export | Generic scheduler UI or domain-native status | P0 domain status, async big export provisional | Fewer permission leaks, no unified poll before job mapping | APID-019/035 and REV-004 | Poll live-auth, backoff and stop on revoke | Coalesced progress status | Domain endpoint per upload/import/export, guarded generic adapter only later | REQUIRES_API_REVISION | Expired and transient status as API contract |
| UXD-022 Dark mode · Sebagian pengguna menginginkan theme gelap | P0 dual themes, P1, none | P1 optional after validation | P0 focus and contrast baseline with extension points | No config/theme via OpenAPI | Sensitive data unchanged in all modes | Verify all state colors later | Token aliases support mode | DEFERRED_TO_IMPLEMENTATION | Contrast grid and reduced-motion fixtures |
| UXD-023 Arah visual website · Keluarga mencari identitas/CTA | Modern Academic, landing marketing dense, portal copy | Modern Academic dengan hero dan editorial types | Memenuhi akses cepat dan informasi sekolah; optional sections stay hidden | Public DTO and appearance manifest | No auto-public private metrics | Legible headings, image hierarchy and mobile CTA | Template 01 isolated | PROPOSED | Task find admissions/contact, layout and network constraints |
| UXD-024 Komponen rendering website · Template agnostic API dengan ownership terpisah | Reusable widgets local, shared renderer cross repo | Local Next components typed public DTO map | Independent release, schema adapters need contract tests | Pinned public DTO | Safe URL and image gateway, no cross-repo imports | Semantics, alt, clear 404/503 | Website owns rendering and theme fallback | ACCEPTED_BASELINE | Verify privacy scrub, route and publication tests |
| UXD-025 Aksesibilitas · WCAG 2.2 AA baseline | Audit only vs design+implementation checks | Semantics, 320 reflow, 200% zoom, visible keyboard focus and 44px primary target | Component review up front, verification still required | Error and state messages across features | Focus/retry safe while authorization changes | Screen reader, keyboard, focus and contrast | Shared verification checklist per repo | ACCEPTED_BASELINE | Manual AT and contrast checks on releases |
| UXD-026 SEO preview · Operator menilai title/meta and slug | Raw metadata editor, approximate preview, rich search copy | Illustrative text/OG preview and canonical validated | Interpretable; search engines may display variants | Only SEO fields from canonical and published safe routes | No arbitrary canonical redirects, no draft indexing | Text version always accessible | Add editor panel, no external embeds | PROPOSED | Check slug change, OG/media revoked, noindex and safe links |
| UXD-027 Approval privileged REV-009 | Enable UI guard, hold affected command, hide entire module | Scoped proof dan exact review, fail closed pada mismatch | Proof/approval independen dan short expiry | Canonical 2.0.0 CD-011 | Independent approval/guard and MFA enforcement server-side | Blocked reason discoverable via keyboard | Gate per operation and protected target | DESIGN_APPLIED | Negative tests tanpa valid proof dan approval |
| UXD-028 Privasi publik dan metrik · PublicHome tidak memiliki approved statistics structured | Compute aggregates, editorial source, new typed stats | Hide stats P0 unless approved DTO future; render qualitative sections only | Avoid exposing student/HR data; editorial still available | UX-API-04 for structured statistics | Public-only projection and legal approval | Hide absent section without blank hierarchy | No extra widget without source | REQUIRES_API_REVISION | Diff public DTO/sitemap/HTML against PRD privacy |
| UXD-029 Compatible release · Three applications independently deployed | Live generated API imports, pinned artifacts with fixtures | Versioned artifacts, checksums and per repo typed adapter | Predictable rollout, need branch/release team ownership | OpenAPI 2.0.0 canonical/public | No private schema/code shared with public build | Verify states and focus with mixed versions | No build/deploy automation in this phase | ACCEPTED_BASELINE | Artifact contract fixture and compatibility preflight |
| UXD-030 Syarat profil dan presensi · Teacher write fields dan staff policy unresolved | Broad permission UI, scoped read-only and explicit policy gate | Teacher read-only, operator scoped writes after GAP-01, hold policy-dependent actions | Reduce flexibility until approval, keep safe task path | REV-001/005 plus APID-032 | Field/assignment server guard and history integrity | Reason text on unavailable action | Feature configuration gating actual contract | REQUIRES_SCHOOL_POLICY | Validate teacher edits denied and staff labels after policy |


## Review keputusan Phase 04–07

Setiap baris mengklasifikasikan dampak UI di Phase 08, bukan menaikkan approval atau release status sumber. Uraian sumber dirujuk melalui ID dan artefak terkait.

| Keputusan sumber | Judul/temuan | Status sumber | Kelas pengaruh | Implikasi Phase 08 |
| --- | --- | --- | --- | --- |
| APID-001 | OpenAPI 3.1 | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Schema-validated producer/consumer artifacts |
| APID-002 | Resource naming | PROPOSED | UX dan proposal desain | Exact op IDs, UI route naming independen |
| APID-003 | JSON naming | ACCEPTED_BASELINE | UX dan proposal desain | Wire field names mapping |
| APID-004 | Success envelope | ACCEPTED_BASELINE | UX dan proposal desain | data/meta dan empty/loading states |
| APID-005 | Problem Details | PROPOSED | UX dan proposal desain | Stable error envelope dan safe text |
| APID-006 | Pagination | PROPOSED | UX dan proposal desain | Page 1,20/max100 dan scoped total |
| APID-007 | Search dan filter | PROPOSED | UX dan proposal desain | Search and filters allowlisted per op |
| APID-008 | Decimal serialization | PROPOSED | UX dan proposal desain | Decimal string, null beda dari nol |
| APID-009 | Authentication response | ACCEPTED_BASELINE | UX dan proposal desain | Auth success/challenge states |
| APID-010 | Cookie dan CSRF | REQUIRES_SECURITY_DESIGN | Persetujuan/policy atau revisi sebelum alur terkait | Same-origin, proof dan cookie lifecycle |
| APID-011 | Refresh collision | REQUIRES_SECURITY_DESIGN | Persetujuan/policy atau revisi sebelum alur terkait | Collision probe bounded / reauth |
| APID-012 | Permission naming | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | Final permission naming sebelum menu freeze |
| APID-013 | State transition endpoints | PROPOSED | UX dan proposal desain | Explicit transitions dan button state |
| APID-014 | Idempotency | PROPOSED | UX dan proposal desain | Exact retry and safe error output |
| APID-015 | Optimistic concurrency | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | Version conflict, master durable strategy |
| APID-016 | Bulk operations | PROPOSED | UX dan proposal desain | Atomic bulk and row field errors |
| APID-017 | Media upload | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | File progress/intent types proposal |
| APID-018 | Private download | PROPOSED | UX dan proposal desain | Authorization ulang lalu attachment |
| APID-019 | Async job | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Domain status; generic poll blocked |
| APID-020 | Public projection | ACCEPTED_BASELINE | UX dan proposal desain | Public payloads independent projection |
| APID-021 | Publication events | REQUIRES_SECURITY_DESIGN | UX dan proposal desain | Separate event/purge labels |
| APID-022 | Preview handoff | REQUIRES_SECURITY_DESIGN | Persetujuan/policy atau revisi sebelum alur terkait | Scoped actual preview POST |
| APID-023 | Cache revocation | ACCEPTED_BASELINE | UX dan proposal desain | Primary head fail-safe |
| APID-024 | Contract distribution | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Artifact publication pipeline |
| APID-025 | API versioning | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | SemVer release, compat rollout |
| APID-026 | Swagger exposure | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | Swagger exposure bukan navigation |
| APID-027 | Rate limiting | REQUIRES_SECURITY_DESIGN | UX dan proposal desain | Safe backoff dan no unbounded retry |
| APID-028 | JWT signing dan reauth | REQUIRES_SECURITY_DESIGN | Persetujuan/policy atau revisi sebelum alur terkait | CD-011/CD-013 applied pada desain |
| APID-029 | Storage, scanner dan stream | REQUIRES_SECURITY_DESIGN | Persetujuan/policy atau revisi sebelum alur terkait | Scanner/stream targets instance ops |
| APID-030 | Retensi dan privasi | REQUIRES_LEGAL_VALIDATION | Persetujuan/policy atau revisi sebelum alur terkait | Retention/private exposure and approved DTO |
| APID-031 | Release support window | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | Release support window |
| APID-032 | Staff attendance policy | REQUIRES_SCHOOL_POLICY | Persetujuan/policy atau revisi sebelum alur terkait | Shift/attendance labels provisional |
| APID-033 | Rounding dan remedial | REQUIRES_SCHOOL_POLICY | Persetujuan/policy atau revisi sebelum alur terkait | Rounding dan remedial policy |
| APID-034 | SPMB identity matching dan form | REQUIRES_SCHOOL_POLICY | Persetujuan/policy atau revisi sebelum alur terkait | Typed applicant forms/human match |
| APID-035 | Batas ekspor dan polling | DEFERRED_TO_IMPLEMENTATION | Persetujuan/policy atau revisi sebelum alur terkait | Bounded export UI, large job P1 conditional |
| APID-036 | Teacher master field | REQUIRES_SCHOOL_POLICY | Persetujuan/policy atau revisi sebelum alur terkait | Teacher add fields denied pending policy |
| APID-037 | Database workflow gaps | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | Proposed database/workflow revisions |
| APID-038 | Validation dan generator | DEFERRED_TO_IMPLEMENTATION | Implementasi sistem/rilis; tidak menambah kontrol UI | Contract validation/generation toolchain |
| SDEC-001 | JWT algorithm | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | JWT opaque untuk UI, signer policy backend |
| SDEC-002 | Signing key rotation | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Rotation/retirement backend, UI sees reauth only |
| SDEC-003 | Refresh collision | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | Collision UX dan retry limits |
| SDEC-004 | Lost refresh response | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Lost response probe dan reauth |
| SDEC-005 | Replay detection | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | No UI access pada confirmed revoke |
| SDEC-006 | Cookie scope | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Cookie flags and scope separate |
| SDEC-007 | CSRF | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | CSRF binding review, trusted proxy |
| SDEC-008 | Argon2id policy | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Server KDF; UI policy field/error |
| SDEC-009 | MFA secret encryption | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | Credential encryption backend |
| SDEC-010 | Recovery workflow | REQUIRES_SCHOOL_POLICY | Persetujuan/policy atau revisi sebelum alur terkait | School recovery and generic UI |
| SDEC-011 | Privileged approval | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | Exact step-up CD-011 siap diimplementasikan dengan verifikasi |
| SDEC-012 | Teacher field permissions | REQUIRES_SCHOOL_POLICY | Persetujuan/policy atau revisi sebelum alur terkait | Student roster read, teacher writes held |
| SDEC-013 | Rate limiting | PROPOSED | UX dan proposal desain | 429/backoff and accessible wait feedback |
| SDEC-014 | CSP | PROPOSED | UX dan proposal desain | CSP review affects editor/render |
| SDEC-015 | Structured rich text | ACCEPTED_BASELINE | UX dan proposal desain | Typed CMS content practice |
| SDEC-016 | External links | PROPOSED | UX dan proposal desain | Approvals safe links and SEO |
| SDEC-017 | Upload types | PROPOSED | UX dan proposal desain | File type purpose and scan states |
| SDEC-018 | Storage provider | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | Provider behind stable adapter, no exposure |
| SDEC-019 | Malware scanner | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | Scanner decision and pending/rejected UI |
| SDEC-020 | Private download | PROPOSED | UX dan proposal desain | Fresh authorized private attachments |
| SDEC-021 | Public media revoke | ACCEPTED_BASELINE | UX dan proposal desain | Do not render revoked appearances/assets |
| SDEC-022 | Active stream cutoff | DEFERRED_TO_RELEASE_VERIFICATION | Implementasi sistem/rilis; tidak menambah kontrol UI | Active stream cutoff tested independently |
| SDEC-023 | HMAC event signing | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Signed event integrity via backend, delivery UI source |
| SDEC-024 | Workload authentication | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | Workload private no direct UI |
| SDEC-025 | Preview handoff | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Preview handoff and expired mode |
| SDEC-026 | Cache fail-safe | ACCEPTED_BASELINE | UX dan proposal desain | Safe 404/503 and no stale fallback |
| SDEC-027 | Database roles | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | DB scope enforcement, no distinct UI |
| SDEC-028 | Secrets storage | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | Secret custody, no input/log in UI |
| SDEC-029 | Audit integrity | PROPOSED | UX dan proposal desain | Audit events redacted and append-only |
| SDEC-030 | Security monitoring | PROPOSED | UX dan proposal desain | Monitoring alerts scoped; DTO gap |
| SDEC-031 | Anti-defacement | PROPOSED | UX dan proposal desain | Editorial, review and public verification |
| SDEC-032 | Swagger exposure | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | Swagger off/guard, no dashboard menu |
| SDEC-033 | Backup isolation | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Backup separate, no operator tool assumed |
| SDEC-034 | Dependency patching | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | School-controlled patch release |
| SDEC-035 | Incident ownership | REQUIRES_SCHOOL_POLICY | Implementasi sistem/rilis; tidak menambah kontrol UI | School incident custody and runbook |
| SDEC-036 | Legal scope and privacy | REQUIRES_LEGAL_VALIDATION | Persetujuan/policy atau revisi sebelum alur terkait | Legal review retention/document/child data |
| SDEC-037 | Master and workflow gap review | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | Resolve workflow/version restrictions |
| DBD-001 | Identifier | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Opaque IDs, tanpa perubahan UI fields |
| DBD-002 | Naming | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Fisik DB, DTO canonical dipertahankan |
| DBD-003 | Pegawai | PROPOSED | UX dan proposal desain | Pisahkan HR/account dan public educator |
| DBD-004 | Akun dan profil | PROPOSED | UX dan proposal desain | Profil akun bisa belum tertaut |
| DBD-005 | RBAC dan owner guard | ACCEPTED_BASELINE | Persetujuan/policy atau revisi sebelum alur terkait | Owner guard exact; REV-009 |
| DBD-006 | Histori enrollment | ACCEPTED_BASELINE | UX dan proposal desain | History enrollment dan transfer effect |
| DBD-007 | Kurikulum | PROPOSED | UX dan proposal desain | Kurikulum sealed dan authority per versi |
| DBD-008 | Eligibility | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Roster/eligibility; UX-API-01 |
| DBD-009 | Presensi pegawai | REQUIRES_SCHOOL_POLICY | Persetujuan/policy atau revisi sebelum alur terkait | Shift, absence, missing checkout dan discovery |
| DBD-010 | Grading aggregate | PROPOSED | UX dan proposal desain | Null/zero, versi policy dan aggregate official |
| DBD-011 | Hasil terbit | ACCEPTED_BASELINE | UX dan proposal desain | Published snapshot only |
| DBD-012 | Identitas applicant | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Matching ambigu dan human review SPMB |
| DBD-013 | Kuota | PROPOSED | UX dan proposal desain | Kuota dan hasil backend transactional |
| DBD-014 | CMS hybrid | PROPOSED | UX dan proposal desain | Typed CMS, slug dan revisions |
| DBD-015 | Appearance | PROPOSED | UX dan proposal desain | Manifest compatible dan default tokens |
| DBD-016 | Metadata media | REQUIRES_APPROVAL | Persetujuan/policy atau revisi sebelum alur terkait | Quarantine/clean/approved dan selected providers |
| DBD-017 | Refresh ledger | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Digest-only dan reauth/collision |
| DBD-018 | Outbox | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Committed dan purge acknowledgement terpisah |
| DBD-019 | Idempotency | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Scope key dan ambiguous retry |
| DBD-020 | Pekerjaan latar | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Domain status; REV-004 generic job gated |
| DBD-021 | Retensi audit | REQUIRES_LEGAL_VALIDATION | Persetujuan/policy atau revisi sebelum alur terkait | Audit retention dan legal evidence |
| DBD-022 | Constraint khusus | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Constraint baru tidak mengubah rute UI |
| DBD-023 | Migration | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Migration/compat gates, bukan layar |
| DBD-024 | Reporting/index | DEFERRED_TO_IMPLEMENTATION | Implementasi sistem/rilis; tidak menambah kontrol UI | Report filters dan server replies |
| ADR-001 | Single-tenant and Polyrepo | ACCEPTED_BASELINE | Implementasi sistem/rilis; tidak menambah kontrol UI | Shell role-aware, satu sekolah dan release independen |
| ADR-002 | Modular Monolith | ACCEPTED_BASELINE | Implementasi sistem/rilis; tidak menambah kontrol UI | Transport boundary; tanpa screen tambahan |
| ADR-003 | Feature-based dan Layered Architecture | ACCEPTED_BASELINE | UX dan proposal desain | Feature-local ownership dan shared primitives |
| ADR-004 | Authentication and Session | ACCEPTED_BASELINE | Persetujuan/policy atau revisi sebelum alur terkait | Session/MFA/refresh dan recovery gating |
| ADR-005 | Authorization and Scoped Access | ACCEPTED_BASELINE | Persetujuan/policy atau revisi sebelum alur terkait | Nav capability, field dan permission final |
| ADR-006 | Historical Academic Data | ACCEPTED_BASELINE | UX dan proposal desain | Histori dan scope temporal |
| ADR-007 | Transactions and Idempotency | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Retry/conflict confirm dan server transaction |
| ADR-008 | Media Storage Boundaries | PROPOSED | Persetujuan/policy atau revisi sebelum alur terkait | Storage purpose, scan dan private gateway |
| ADR-009 | Publication and Cache Revocation | PROPOSED | UX dan proposal desain | Draft/commit/purge, head, 404/503 dan preview |
| ADR-010 | Contract-First OpenAPI | ACCEPTED_BASELINE | UX dan proposal desain | Artifact exact ops dan DTO validation |
| ADR-011 | Background Jobs | PROPOSED | UX dan proposal desain | Job status dan bounded poll |
| ADR-012 | Deployment Topology | REQUIRES_APPROVAL | Implementasi sistem/rilis; tidak menambah kontrol UI | Deployment review, routing UX mengikuti topology |
| ADR-013 | Versioning and Distribution | PROPOSED | UX dan proposal desain | Independent pin, support window belum disahkan |
| ADR-014 | Observability | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Request ID, redacted failure dan event signals |
| ADR-015 | Backup/DR | PROPOSED | Implementasi sistem/rilis; tidak menambah kontrol UI | Recovery evidence via ops, tanpa menu backup wajib |
| ADR-016 | Supporting Library Selection | REQUIRES_APPROVAL | UX dan proposal desain | Approval stack frontend dan bundle spike |
| REV-001 | GAP-01 · APID-015; INV-08/28, TX-05/19 | Revisi usulan | Persetujuan/policy atau revisi sebelum alur terkait | Version writes blocked until model resolution |
| REV-002 | GAP-02 · APID-037; INV-18/19/21, TX-15 | Revisi usulan | Persetujuan/policy atau revisi sebelum alur terkait | Approval bukti kedua jika diwajibkan |
| REV-003 | GAP-03 · APID-037; INV-26 | Revisi usulan | Persetujuan/policy atau revisi sebelum alur terkait | Handoff koreksi profil, no workflow tracking |
| REV-004 | GAP-04 · APID-019/037; INV-29 | Revisi usulan | Persetujuan/policy atau revisi sebelum alur terkait | Durable job mapping and read scope |
| REV-005 | GAP-05 · APID-036; PRD B §3, BE-AC-04, DB-AC-03 | Revisi usulan | Persetujuan/policy atau revisi sebelum alur terkait | Teacher master field write blockage |
| REV-006 | CONFLICT-01 · APID-005; PRD B §7 | Revisi usulan | Implementasi sistem/rilis; tidak menambah kontrol UI | Keep JSON envelope |
| REV-007 | CONFLICT-02 · APID-002; PRD B §7 | Revisi usulan | Implementasi sistem/rilis; tidak menambah kontrol UI | Canonical IDs not UI URL |
| REV-008 | CONFLICT-03 · APID-011; ADR-004, TX-04 | Revisi usulan | Persetujuan/policy atau revisi sebelum alur terkait | Digest-only and browser reauth |
| REV-009 | SECURITY_DESIGN_CONFLICT · PRD B §3 dan SEC-001 vs `x-authorization.mfa` canonical | Revisi usulan | Persetujuan/policy atau revisi sebelum alur terkait | Seven privileged actions affected |
| REV-010 | SECURITY_DESIGN_CONFLICT · APID-010/011 vs ADR-004/TX-04 detail binding provisional | Revisi usulan | UX dan proposal desain | Proof binding and bootstrap contract |


## Kesiapan implementasi

Dokumentasi siap menjadi basis Phase 09 setelah instruksi eksplisit. **Documentation Consolidation and Decision Closure diperlukan sebelum implementasi** pada alur yang terblokir atau bergantung pada perubahan schema/contract/security. Konsolidasikan matriks izin final, kode error dan metadata MFA/re-auth; discovery presensi; version strategy; policy SPMB dan presensi; test fixture consumer dan approved library plan. Pekerjaan domain yang tidak bergantung pada blocker dapat diprioritaskan setelah scope implementasi diotorisasi. Production tetap mengikuti release gate PRD/security, bukti runtime, hardening dan verifikasi WCAG.

## Rekonsiliasi UX Phase 09

Dashboard memakai Axios terpusat dengan single-flight/cross-tab coordinator. Website memakai Tailwind CSS, semantic CSS custom properties dan Lucide, Native Fetch di server. Step-up CD-011 boleh dirancang untuk implementasi sesuai exact proof backend, dan safe reauth CD-012 saat recovery tidak terbukti. Discovery CD-016/017 sekarang tersedia pada kontrak artifact 2.0.0. Teacher write sensitif, proof mandatory SPMB, SOP koreksi dan generic job correlation tetap scope-blocked. Pakai metrik backend berizin, hide public stats, published grades milik sendiri, metadata audit/media yang tersedia, static versioned CSV template setelah mapping parser, ekspor besar P1, declared filters dan trusted portal link. Semua proposal Phase 08 yang bertentangan ditimpa hanya pada bagian keputusan yang disetujui. 

## Changelog Phase 09

Artifact API 2.0.0. UX readiness untuk Phase 10 **READY WITH CONDITIONS**. Seluruh jejak scenario dan UX acceptance dipertahankan.
