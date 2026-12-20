# PRD Dashboard — School Portal & Website CMS

**Versi:** 1.1 | **Status:** Draft — Requirement Refined | **Tanggal:** 5 Desember 2026 | **Repository:** `pendhub-dashboard`

## 1. Product overview

PendHub Dashboard adalah portal akademik, penerimaan, administrasi, dan CMS sekolah. Aplikasi React ini dideploy independen per sekolah dalam polyrepo, bersama backend dan website publik Next.js yang masing-masing memiliki lifecycle rilis sendiri. Database, storage, domain, konfigurasi dan kredensial terisolasi per sekolah. Integrasi mengikuti kontrak API; akses database langsung, import source lintas repository, tenant switching, dan ketergantungan pada runtime milik developer berada di luar desain.

PRD-BACKEND versi 1.1 menjadi baseline aturan bisnis, authorization, validasi, status dan agregasi. Dokumen ini menentukan perilaku portal dan integrasi. P0 wajib untuk MVP, dengan Bahasa Indonesia sebagai default dan zona waktu yang berasal dari backend. Kesesuaian SD/SMP/SMA/SMK akan diuji dengan fixture sintetis dan satu pilot. Dashboard mengubah konten dan konfigurasi branding sesuai manifest template yang terpasang.

## 2. Stack dan struktur
React.js, TypeScript strict, Vite. Usulan library: React Router, Mantine UI, TanStack Query, Axios, Zod, React Hook Form (atau form library UI yang dipilih), Vitest dan Playwright. Pilih versi kompatibel dan pin lockfile. Tidak menggunakan monorepo.

```text
src/
  app/                     # providers, router, bootstrap
  layouts/                 # auth, portal, admin shells
  core/                    # auth session, API client, runtime config
  features/
    auth/
    dashboard/
    users/
    roles/
    students/
    staff/
    academics/
    attendance/
    grades/
    reports/
    admissions/
    cms/
    media/
    appearance/
    audit/
    settings/
  shared/
    components/
    hooks/
    utils/
    types/
  tests/
```
Setiap feature dapat memiliki `api/`, `pages/`, `components/`, `hooks/`, `schemas/`, `types/`, `utils/`. API client terpusat; query keys typed; API DTO digenerate dari OpenAPI atau disinkronkan dengan contract tests. Tidak menaruh seluruh state di global store; server state melalui query cache, local UI state di komponen. Route lazy loading; shared components tidak mengimpor feature internal.

## 3. Roles dan navigasi

Sidebar dan route mengikuti permission aktual dari `/auth/me`, dengan default deny sampai sesi dan scope diketahui. Pengguna dapat memilih konteks kerja untuk role yang dimilikinya. Pemilihan konteks tidak menambah permission. UI memakai field projection dari backend dan backend tetap memeriksa aksi, resource, ownership, assignment, periode, status, serta field pada setiap request. Direct URL/API tidak memperluas kewenangan.

| Role/konteks | Menu dan tindakan utama | Batas dan approval authority |
|---|---|---|
| SCHOOL_OWNER | Keamanan akun, approval privilege, audit, konfigurasi sensitif, recovery | MFA; hanya approval atas permintaan orang lain. Perubahan yang menghilangkan owner aktif terakhir ditolak |
| PRINCIPAL | Overview, guru/staf, siswa, presensi kerja, rekap, approval, SPMB/audit sesuai mandat | Field minimum sesuai tujuan dan permission. Approve/reject sesuai mandat; publish nilai membutuhkan izin tersendiri |
| OPERATOR | Akun, role, siswa/staf, akademik, CMS, media, appearance, navigasi, SEO, settings/audit | Dapat membuat semua akun. Privilege tinggi tetap menunggu approval owner. Edit nilai, publish/unpublish, dan export mengikuti permission eksplisit |
| TEACHER | Presensi sendiri, jadwal, kelas/siswa, presensi siswa, nilai, rekap | Scope assignment efektif kelas/mapel/semester dan field allowlist; self pada presensi kerja |
| STAFF | Presensi kerja sendiri, jadwal kerja, riwayat dan status koreksi | Minimum self/sesi eligible. Tanpa menu nilai atau data siswa dari role STAFF |
| STUDENT | Profil, jadwal, presensi, nilai terbit, riwayat, pengumuman | Self dan status publikasi; tidak melakukan check-in sebagai siswa lain |
| ADMISSIONS_OFFICER | Periode, jalur, pendaftar, verifikasi, seleksi, daftar ulang, rekap | Scope periode/jalur dan izin dokumen privat; keputusan hanya dalam mandat |
| APPLICANT | Portal pendaftaran, berkas, hasil individual, daftar ulang | Identitas dan aplikasi sendiri sesuai status. Applicant shell khusus, akses akademik mengikuti konversi |
| PUBLIC | Website publik dan tautan ke portal SPMB | Konteks anonim, tanpa menu atau akses akademik |

## 4. Functional requirements per role

### DB-01 — Portal siswa (P0)

- Beranda menampilkan jadwal harian, status presensi, nilai terakhir yang terbit, dan pengumuman yang diizinkan. Profil self mendukung permintaan koreksi melalui operator. NIS/NISN mengikuti field restriction backend.
- Ponsel dan desktop menampilkan sesi eligible, jam server, countdown informatif, bukti check-in, dan status verifikasi. Saat respons hilang, UI mempertahankan idempotency key untuk tindakan yang sama dan merekonsiliasi hasil dari server. Tampilkan apakah pencatatan belum dikonfirmasi atau telah diterima. UI tidak mengklaim verifikasi lokasi fisik.
- Riwayat memisahkan harian/mapel, bulan dan semester. Tampilkan PRESENT, LATE, SICK, EXCUSED, ABSENT dengan label Indonesia serta status review/finalisasi yang terpisah. Gunakan numerator/denominator server dan jangan menghitung sesi batal, belum final, atau libur tanpa pengecualian sebagai alfa.
- Nilai mencakup komponen dan rekap versi terbit, termasuk versi terbit yang terkunci, sesuai scope historis. Nilai kosong ditampilkan belum tersedia. Jadwal harian/mingguan memakai field minimum yang diizinkan.

### DB-02 — Portal guru/staf (P0)

- Guru melihat jadwal mengajar, sesi kerja, kelas assigned, nilai belum lengkap, status approval, dan rekap. TEACHER/STAFF melakukan check-in/out pada sesi kerja eligible dan melihat izin/sakit/cuti, riwayat dan status koreksi sendiri.
- Roster siswa dibatasi assignment efektif. Input/edit hanya field yang diizinkan. Operator berwenang mengelola identitas resmi dan enrollment. Riwayat kelas yang berganti tetap dapat ditelusuri sesuai permission.
- Presensi siswa mendukung sesi terjadwal harian/mapel, buka/tutup, roster, input manual/bulk, verifikasi guru, cancel dan finalisasi sesuai izin. Sesudah lock, pengguna mengajukan revisi beralasan. UI membedakan status sesi dan status kehadiran.
- Penilaian menampilkan semester, kelas, mapel dan assignment efektif, grid keyboard, komponen/bobot, versi policy, draft, submit, status APPROVED/REJECTED/PUBLISHED/LOCKED, alasan dan revisi. Tampilkan dirty state dan konflik 409; jangan timpa catatan. Dukung retry sesuai kontrak dan baca hasil per item/operasi yang dikembalikan backend.
- Rekap presensi/nilai, CSV dan print-friendly mengikuti katalog dan scope backend. Rekap menampilkan definisi metrik server.

### DB-03 — Portal kepala sekolah (P0)

- Overview memuat agregat backend untuk siswa, staf, kelas, sesi, dan nilai terbit. Kelola jadwal kerja, jam masuk/pulang, waktu buka/tutup, toleransi, peserta, kalender/libur, cuti dan kebijakan koreksi sesuai permission. Tampilkan check-in/out, histori dan koreksi beralasan.
- Antrean approval mencakup nilai, revisi nilai, koreksi presensi final, dan penutupan/pembukaan kembali periode sesuai kewenangan. Tampilkan scope, before/after, alasan, keputusan, histori dan permission publish. Pengaju dan approver koreksi final berbeda. Edit nilai sumber tetap mengikuti izin tersendiri.
- Pengawasan akademik dan SPMB mengikuti scope/tujuan. Keputusan penerimaan butuh mandat admissions. Audit menampilkan event dan diff teredaksi serta ringkasan keamanan sesuai izin.

### DB-04 — Operator & owner (P0)

- Kelola akun internal melalui jalur create/invite, aktivasi, resend, suspend, disable, reactivate, reset password, manajemen sesi/revoke, reautentikasi, TOTP dan recovery. Bedakan INVITED, ACTIVE, SUSPENDED, DISABLED dari cooldown login. Portal hanya membuka registrasi publik untuk calon siswa. Sekolah dapat memakai kanal aktivasi dan recovery aman bila email tidak tersedia. Jangan tampilkan password plaintext atau secrets.
- UI approval menunjukkan requester, target, exact change, role/permission, expiry, approver dan dampak. Perubahan request atau expiry meminta approval baru. Pemohon tidak dapat approve sendiri; operator tidak dapat menaikkan privilege sendiri. Setelah reautentikasi/MFA, backend memeriksa atomisitas dan perlindungan owner aktif terakhir untuk disable, delete, suspension, demotion dan pengurangan hak. UI menampilkan penolakan tanpa memaksakan perubahan cache lokal.
- Master meliputi siswa/wali, staf, tingkat, rombel, jurusan dan ruang opsional, mapel/kurikulum, wali kelas, kalender/libur, enrollment, assignment, jadwal, serta tahun/semester. Perubahan efektif, rollover dan close/reopen harus menjaga histori. Impor CSV siswa mencakup preview, duplikat, error per baris, konfirmasi, dan commit all-or-nothing. Ekspor master P0 mengikuti permission dan field minimum. Impor staf P1 bila belum dibutuhkan pilot.
- Kelola identitas resmi melalui School Settings, timezone configurable default Asia/Jakarta, dan konten narasi melalui CMS. NPSN/akreditasi/jam layanan yang opsional mengikuti sumber dan aturan proyeksi backend. Domain deployment read-only. Jangan duplikasi field resmi melalui editor konten.
- CMS meliputi profil, visi/misi, sambutan, berita/kategori, pengumuman, agenda, prestasi, fasilitas, ekskul, program/jurusan, galeri, banner/hero, halaman, navigasi/footer, profil publik guru, kontak dan SEO. Dukung revisi DRAFT, REVIEW jika diwajibkan, PUBLISHED, UNPUBLISHED, ARCHIVED, preview, restore dan rollback sebagai revisi baru. Edit, review, publish dan unpublish memakai izin terpisah. Draft baru dapat disimpan tanpa mengganti revisi publik.
- Media picker menampilkan progress, metadata/alt text, scope, penggunaan, scan dan status approved. Media karantina dan privat tidak selectable sebagai aset publik. Promosi/revocation berizin, klasifikasi, audit, dan UI status sinkronisasi. Unduhan privat tetap melalui capability terotorisasi. Status backup hanya ditampilkan bila backend menyediakan capability opsional yang aman; recovery/restore melalui runbook sekolah.
- Rekap kelas, semester, tahun, SPMB, dan audit memakai katalog backend. Filter, sort, tanggal, paginasi dan ekspor sesuai permission. UI boleh menampilkan status/peringatan tindakan sensitif yang disediakan backend. Advanced notification P1.

### DB-05 — SPMB/panitia dan pendaftar (P0)

Panitia mengelola periode, jalur, kuota, syarat, deadline, verifikasi identitas/dokumen privat, revisi, seleksi, daftar tunggu, daftar ulang dan konversi. Tampilkan reservasi/konsumsi kuota dari server, status resmi dan alasan. Pencocokan identitas ambigu masuk human review. Konversi mengulang dengan aman sesuai kontrak dan backend memberi akses akademik setelah konversi berhasil.

Pendaftar registrasi dan memverifikasi satu identitas, membuat draft bertahap, upload dokumen, submit, menindaklanjuti revisi/resubmission, melihat hasil individual, menarik aplikasi bila sah, serta daftar ulang. Jalur dan jumlah aplikasi mengikuti kebijakan sekolah. Tampilkan lifecycle resmi DRAFT, SUBMITTED, UNDER_REVIEW, NEEDS_REVISION, VERIFIED, ACCEPTED, WAITLISTED, REJECTED, WITHDRAWN, RE_REGISTERED dan ENROLLED. Website publik menyediakan informasi umum dan CTA ke portal; hasil dan dokumen pribadi tetap di portal.

## 5. Appearance editor (DB-06, P0)

`/appearance/capabilities` merepresentasikan versioned deployment manifest dan menyediakan template ID/versi read-only, contract version, supported fields, defaults dan asset constraints. Dashboard tidak memilih template atau mengimpor desain internal website.

| Field administratif | Kontrol dan validasi |
|---|---|
| primary_color, secondary_color | Color picker dan #RRGGBB, wajib untuk template pertama |
| accent_color, background_color, text_color | Ditampilkan sesuai capabilities, validasi HEX dan kontras pasangan semantic yang didukung |
| logo_media_id, favicon_media_id | Managed asset picker hanya untuk file approved, scan clean, memenuhi batas manifest |
| Branding tambahan bila didukung | Pilihan terkontrol oleh manifest, termasuk tipografi bila didukung. Tanpa input URL font bebas |
| Banner/hero dan headline | Diubah melalui CMS, dengan media yang disetujui dan aturan publikasi konten |

Alur memuat versi terbit dan draft, memvalidasi nilai, menyimpan draft, dan membuka preview revisi aktual di website. Preview memakai token scoped yang kedaluwarsa, no-store/noindex, tanpa access token dashboard dalam URL. Bila iframe dipilih pada arsitektur, origin harus exact allowlist dan sandbox mengikuti penilaian keamanan. Reset menyalin default template ke draft. Restore/rollback membuat revisi untuk diterbitkan kembali.

Setelah konfirmasi publish, dashboard menampilkan status CMS dan status sinkronisasi sebagai dua informasi berbeda. Status revalidation berasal dari backend dan mencakup pending, sukses, atau gagal/tertunda; pesan dan aksi yang berizin mengikuti kontrak. Website mendapatkan URL approved, sementara form admin tetap menggunakan managed asset ID. Publish ditolak jika warna/kontras, aset, atau field manifest invalid. Template switching, script/CSS arbitrary, HTML mentah, iframe bebas dan drag-drop layout berada di luar fitur.

## 6. Routes usulan
```text
/login, /activate, /forgot-password, /reset-password, /mfa, /account/sessions
/portal/home, /portal/profile, /portal/schedule
/portal/attendance, /portal/grades
/teaching/classes, /teaching/classes/:id/students
/teaching/attendance, /teaching/grades
/management/overview, /management/staff-attendance
/management/reports, /management/approvals
/admin/users, /admin/roles, /admin/students, /admin/staff
/admin/academics/:resource
/admin/cms/:resource, /admin/cms/:resource/:id
/admin/media, /admin/appearance, /admin/settings, /admin/audit
/admissions/periods, /admissions/applications/:id
/apply, /apply/:id, /apply/:id/status
/403, /404
```
Routes merupakan usulan UI; API mengikuti PRD backend v1. Route guard menunggu `/auth/me` selesai, menampilkan 403 untuk akses tak sah, tidak redirect loop. Public applicant register terpisah dari akun akademik.

## 7. Integrasi API

Dashboard memakai OpenAPI kanonis backend dengan pendekatan Contract-First. Nama endpoint di bawah adalah peta capability, mengikuti PRD backend §7. OpenAPI final menentukan operationId, DTO dan allowed filters, error, scope, parameter, serta pagination per resource.

| Feature/tindakan dashboard | Capability backend v1 |
|---|---|
| Sesi, aktivasi, verifikasi dan security | `/auth` login/refresh/me/logout, aktivasi/resend, reset/ubah password, verify/setup/recovery MFA, reautentikasi, list/revoke sesi, registrasi dan verify applicant |
| User/role/owner | `/users`, status/invite, role/permission list dan perubahan, daftar/ajukan/approve/reject/eksekusi approval privilege; audit terkait |
| Overview dan portal diri | `/dashboard/summary`, `/me/profile`, `/me/schedule`, `/me/attendance`, `/me/grades`, pengumuman sesuai izin |
| Master dan histori | `/students`, `/staff`, relasi wali/histori, koreksi profil, preview/commit impor siswa, ekspor master |
| Akademik | `/academic-years`, `/semesters`, `/grade-levels`, kelas/kurikulum/mapel/jurusan/ruang, wali kelas, kalender, enrollment, assignment, jadwal, rollover dan close/reopen |
| Sesi presensi dan approval | `/student-attendance/sessions`, `/staff-attendance/sessions`, peserta, jadwal kerja, eligibility, check-in/out, verifikasi/manual, finalize dan koreksi melalui `/attendance-revisions` |
| Nilai dan approval | `/grade-components`, `/grade-entries/bulk`, `/grade-reports` dengan policy/versi/grid, submit/approve/reject/reopen draft/publish/lock/revisions, antrean dan histori |
| Laporan | `/reports/attendance/students`, `/reports/attendance/staff`, `/reports/grades` ditambah ringkasan kelas/semester/tahun/SPMB, CSV/cetak, serta `/audit-events` scoped |
| SPMB | `/admissions/periods`, `/admissions/tracks`, `/admissions/applications`, status/verifikasi/revisi/submit ulang/withdraw, kuota, human review, daftar ulang dan enroll; `/media` scoped |
| CMS dan appearance | `/cms/:resource` dan lifecycle/revisi, `/appearance`, `/appearance/capabilities`, reset, publish/restore, token preview dan baca status sinkronisasi |
| Media/settings/audit | `/media` upload/progress/status/penggunaan/download/promote/revoke/delete, `/settings/school`, `/audit-events` dan ekspor berizin; informasi backup bila capability opsional tersedia |

Pencarian, filtering, sorting, date range, paginasi, dan agregasi di server. Dashboard melakukan debounce, membatalkan respons stale, dedup query, dan invalidasi yang relevan. Statistik menggunakan hasil backend. Reuse idempotency key hanya untuk retry tindakan yang sama. Optimistic concurrency menampilkan konflik 409. Ikuti 400 untuk payload, 401 untuk sesi, 403 untuk larangan, 404 sesuai kontrak, 422 untuk aturan bisnis, 429/Retry-After dan 503 untuk gangguan layanan. Cache sensitif no-store dan state/query dibersihkan saat logout, identitas berubah, atau sesi dicabut.

## 8. UI/UX dan komponen
Responsive desktop/tablet/mobile; guru dan siswa dapat presensi dari ponsel. Sidebar collapsible, breadcrumb, topbar, profil dan logout; desain dashboard konsisten dan terpisah dari tema website publik. Tabel server-side, filter, pagination, empty/loading/error states, toast untuk feedback singkat, inline error form, confirmation modal untuk tindakan berisiko. Form edit memiliki dirty-state guard; bulk actions memperlihatkan jumlah record dan hasil per record. Aksesibilitas: WCAG 2.2 AA sebagai target, keyboard, focus visible, label, screen reader, contrast, status tidak hanya warna. Jangan gunakan chart jika tabel/angka lebih jelas.

## 9. Frontend security

- Baseline reverse proxy same-origin untuk dashboard–API. Access JWT default 15 menit disimpan in-memory. Refresh token opaque di cookie HttpOnly/Secure dan tidak dibaca JavaScript; maksimum default sesi refresh tujuh hari. SameSite/path/scope sesuai arsitektur, dengan CSRF dan Origin check untuk mutasi berbasis cookie. localStorage/sessionStorage tidak menyimpan token.
- Access expiry memicu satu refresh terkoordinasi, termasuk pada beberapa tab. Jangan memulai loop atau replay penulisan tanpa kontrak aman. Refresh paralel tidak boleh menimpa sesi valid. Jika family dicabut, MFA/recovery selesai, privilege berubah, atau akun suspended/disabled, ikuti keputusan sesi backend, bersihkan data privat, dan minta login kembali bila diperlukan. TOTP wajib untuk akun privileged dan reautentikasi/MFA mengikuti sensitivitas aksi.
- CSP ketat, HTTPS, HSTS bila TLS tervalidasi, frame-ancestors sesuai kebijakan, no mixed content dan batasi inline/eval. Gunakan renderer structured rich text atau kebijakan sanitasi yang sama dengan backend. Jangan sediakan JavaScript/CSS bebas, iframe arbitrary, remote fetch atau URL unsafe.
- Rahasia tidak dimasukkan ke `VITE_*`, log, telemetry atau error tracker. Private-by-default, klasifikasi PUBLIC/INTERNAL/CONFIDENTIAL/RESTRICTED mengikuti backend. Role/object/field restrictions berlaku pada read, patch, bulk, audit, private media dan ekspor. Jangan cache data privat lewat service worker. Backend melindungi CSV dari formula injection serta memeriksa private download; UI memakai jalur resmi dan tidak menyalin URL privat ke CMS.
- Uji keamanan browser, input berbahaya, akses negatif, race refresh dan logout. Patuh pada kontrol operasi bersama di PRD backend §8 dan release gate §10, termasuk hardening deployment, hak akses dan privasi sekolah.

## 10. Non-functional dan acceptance

Baseline engineering acceptance untuk satu deployment pilot memakai dataset sintetis lintas periode dan fixture SD/SMP/SMA/SMK. Kapasitas awal 2.000 siswa, 200 guru/staf, dan 200 pengguna serentak. API read p95 di bawah 500 ms, write p95 di bawah 800 ms. Upload dan ekspor berjangka panjang diukur terpisah. Availability target 99,5% per bulan, RPO maksimum 24 jam, dan RTO maksimum 4 jam. Target website adalah Lighthouse Mobile minimal 90, LCP ≤2,5 detik, INP ≤200 ms, CLS ≤0,1, dan WCAG 2.2 AA. Target aksesibilitas WCAG 2.2 AA juga berlaku untuk dashboard. Angka tersebut merupakan target validasi, bukan hasil ukur atau SLA.

Dashboard dapat digunakan mulai lebar 360 px hingga desktop. Initial usable view <3 detik pada profil pilot yang disepakati. Lazy route, split bundle dan virtualized grade grid dipakai bila perlu. Uji mobile/keyboard, loading/empty/error, form validation, focus, konfirmasi dan status yang tidak bergantung warna. Unit test validators/hooks/permission UI, mock contract, dan Playwright E2E dengan backend test serta data sintetis mengikuti tool yang dipilih. Pilot memakai beban login, presensi, mixed traffic, ekspor/impor, query dashboard, upload, kegagalan API dan drill restore sesuai PRD backend.

| ID | Given | When | Then |
|---|---|---|---|
| DB-AC-01 | Akun privileged aktif dan ada dua tab | Access token kedaluwarsa dan kedua tab meminta refresh, lalu backend mencabut sesi karena role berubah | Refresh terkoordinasi, eligible request diulang sekali, state/akses privat dihapus setelah revoke dan UI menuntun autentikasi ulang. |
| DB-AC-02 | Operator mengajukan akun istimewa dan approval mencakup exact change tertentu | Target diubah, pemohon mencoba approve sendiri atau dua tab mengirim eksekusi | UI menampilkan penolakan sesuai kontrak dan tidak merender role baru tanpa keberhasilan yang dikonfirmasi server. Owner terakhir tetap aktif. |
| DB-AC-03 | Guru memiliki satu assignment dan siswa A memiliki data sendiri | Pengguna membuka direct URL di luar scope dan mengirim mutasi field terlindungi | Tidak ada data yang tampil/ter-cache dan field tetap utuh; UI menyajikan penolakan yang aman. |
| DB-AC-04 | Siswa eligible, respons pertama check-in hilang | Siswa mengulang check-in, lalu membuka sesi tertutup atau libur tanpa pengecualian | Retry menampilkan satu receipt dengan waktu asli. Sesi tidak sah tidak menghasilkan catatan baru, dan status final terlihat terpisah. |
| DB-AC-05 | Staf masuk pada jadwal sah | Staf check-out, kepala sekolah membaca rekap, dan pengaju mencoba approve koreksi final sendiri | Waktu masuk/pulang tercermin pada rekap scoped, dan tindakan self-approval ditolak. |
| DB-AC-06 | Siswa berganti kelas, guru pengganti mendapat assignment, dan nilai lama terbit | Pengguna membaca histori, lalu guru berizin mengajukan revisi nilai | Histori dan versi terbit lama tetap terlihat sesuai izin. Versi baru muncul kepada siswa setelah approval dan publish. |
| DB-AC-07 | Import preview berisi conflict row atau import sah telah diverifikasi | Operator mengonfirmasi commit dan meminta ekspor | Commit gagal tidak menulis sebagian data; commit sah memiliki hasil terverifikasi. Ekspor hanya memuat field yang diizinkan dan aman dari formula CSV. |
| DB-AC-08 | Dua pendaftar berebut satu tempat dan dokumen milik satu pendaftar bersifat privat | Panitia mengambil keputusan, konversi diulang, dan akun lain meminta dokumen | UI menampilkan kuota/status authoritative dan konflik bila perlu. Satu konversi sah menghasilkan satu enrollment. Berkas lintas objek tidak tampil. |
| DB-AC-09 | Konten draft dan warna valid telah disimpan, pengguna lain hanya memiliki hak edit | Pengguna preview, mencoba publish tanpa izin, lalu publisher sah mempublikasikan | Preview khusus revisi terisolasi, upaya publish tanpa izin ditolak, dan revisi terbit tampil di website setelah sinkronisasi tanpa redeploy rutin. |
| DB-AC-10 | Logo privat, warna invalid, atau pasangan warna tidak memenuhi kontras | Operator memilih atau mencoba menerbitkan konfigurasi | Aset/warna tidak sah ditolak; pesan menunjukkan field bermasalah. Template ID tetap read-only. |
| DB-AC-11 | Publikasi ditarik dan revalidation tertunda | Editor melihat status pada dashboard | Status konten dan status sinkronisasi tampil berbeda, dengan feedback terotorisasi. UI tidak menyatakan cache selesai sebelum hasil server. |
| DB-AC-12 | API 503 atau versi record sudah berubah | Pengguna berpindah halaman, mengekspor laporan, atau menyimpan form | Loading/empty/error bisa dibedakan, perubahan yang belum disimpan tidak ditimpa diam-diam dan data sensitif lama tidak dibocorkan. |

### Release gate produksi bersama (P0)

- Zero unresolved Critical security findings dan zero unresolved High security findings. Penutupan setiap temuan harus diverifikasi.
- Acceptance P0, authorization, dan privacy boundary tests lulus pada kombinasi release yang akan dipasang.
- Backup dan restore, deployment dan rollback, serta production hardening telah diverifikasi.
- Dokumentasi keamanan dan runbook operasional tersedia bagi sekolah.
- Kewajiban privasi yang berlaku telah diverifikasi.

Release production hanya dapat dinyatakan siap setelah seluruh gate terpenuhi.

## 11. Roadmap dan batas
**P0** mencakup akun dan permission, identitas sekolah, siswa/guru/staf, akademik, enrollment dan assignment, presensi siswa dan staf, nilai dan rekap, SPMB, CMS, media, appearance, template website pertama, audit, keamanan, backup, recovery, dan deployment.

**P1** dapat mencakup rapor PDF resmi, kenaikan kelas massal, QR dinamis, template tambahan, publikasi terjadwal, notifikasi lanjutan, impor master tambahan, dan advanced reporting. Kanal aman untuk undangan, reset, dan verifikasi akun termasuk P0.

**P2/pengembangan lanjutan** mencakup portal wali, LMS, pembayaran SPP, perpustakaan, inventaris, payroll, aplikasi mobile native, dan advanced analytics. GPS bersifat opsional untuk masa depan dan biometrik dikecualikan dari MVP. Integrasi eksternal atau pendidikan memerlukan izin dan spesifikasi tersendiri. Runtime template switching, arsitektur SaaS multi-tenant, dan injeksi kode bebas berada di luar scope.

Urutan bergantung pada auth/layout/RBAC, master akademik, portal/rekap, publikasi/appearance dan SPMB. Bukti lintas repository disiapkan untuk validasi pilot dan gate produksi.

**OPEN_DECISION.** Konfirmasi UI library, sekolah pilot, format impor/nilai/rapor, kebijakan kerja dan cuti, kanal recovery, cakupan review konten sensitif, dan branding tambahan yang terbatas manifest. Permission dan approval inti mengikuti PRD backend.

[OWASP Secure Application Development Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Application_Development_Cheat_Sheet.html)

## 12. Deployment dan serah terima

Dashboard memiliki repository, environment, build, versi, dan deployment independen. SemVer, contract test, compatibility matrix, preflight, smoke, rollback dan konfigurasi per sekolah mengikuti backend. Deploy dapat dioperasikan oleh sekolah tanpa server developer. Dokumentasikan DNS/TLS, same-origin proxy, pemisahan secrets, akses administrasi, pemulihan, dan cara mencabut user developer. UI library, kanal recovery, detail cookie/proxy, dan environment hosting final tetap OPEN_DECISION. Acceptance handover dan pemulihan memakai gate produksi bersama.

## 13. Changelog

| Versi | Perubahan | Finding terkait |
|---|---|---|
| 1.1 · Draft — Requirement Refined · 5 Desember 2026 | Status akun, STAFF, scope, field, approval operator/owner dan sesi (§§3–4, 9) | FR-001, RBAC-001, RBAC-002, SEC-001, SEC-002 |
| 1.1 | Data identitas dan master, histori, periode, presensi, nilai, rekap dan SPMB (§§4, 7) | FR-002, FR-003, FR-004, BR-001, BR-002, BR-003, BR-004, BR-005, DATA-001, DATA-002, DATA-003, INT-001 |
| 1.1 | Lifecycle CMS, media, manifest, preview dan status sinkronisasi (§§4–5, 7, 9) | BR-006, INT-002, INT-003, INT-004, SEC-003, SEC-004, SEC-007, PRIV-001, PRIV-002 |
| 1.1 | Pilot, scope, distribusi, acceptance dan gate bersama (§§10–12) | SEC-005, SEC-006, NFR-001, NFR-002, OPS-001, OPS-002, MVP-001, AC-001, AC-002 |

## Klarifikasi Phase 09

PRD 1.1 tetap. Self presensi memakai discovery API dan receipt authoritative. Axios terpusat dan stack UI disahkan dengan syarat compatibility. Protected actions memerlukan exact scope step-up CD-011. Guru tetap hanya roster minimum sampai persetujuan write fields. Artifact API 2.0.0 dengan URI /api/v1.

## Changelog Phase 09

Engineering clarification CD-011/012/014–019 dan scope UX. Acceptance ID PRD 1.1 dipertahankan.
