# PendHub Dashboard · Architecture

**Versi 0.2 · Design Draft · Phase 09 · 5 Desember 2026**

## 1. Baseline mandiri

[PRD Dashboard 1.1](PRD-DASHBOARD.md) mengikat DB-01–DB-06 dan DB-AC-01–12. React, TypeScript strict dan Vite membangun satu SPA per sekolah, dengan role-aware layout dan fitur akademik, SPMB serta CMS. Backend adalah sumber otoritatif status, otorisasi, scope, validasi dan agregasi. REST same-origin `/api/v1`, OpenAPI kanonis milik backend. Tidak ada koneksi database, source import lintas repository, runtime developer pusat atau template switch. Git, build, versi, hosting dan release dashboard independen.

## 2. Component Diagram · C4 L3

```mermaid
flowchart LR
  U["Browser portal"]
  subgraph DASH["Dashboard SPA"]
    R["Route tree dan layout"]
    A["Auth provider dan session coordinator"]
    F["Feature pages, forms dan tables"]
    Q["Server-state query cache"]
    C["API transport dan error mapping"]
    N["Notification dan local UI state"]
  end
  API["Same-origin edge ke Express"]
  SITE["Website · preview scope terpisah"]
  U --> R
  R --> A
  R --> F
  F --> Q
  F --> N
  Q --> C
  A --> C
  C --> API
  F -->|Scoped preview handoff| SITE
```

## 3. Struktur dan batas organisasi

```text
src/
  app/          # bootstrap, root boundaries
  core/         # transport, session coordination dan config publik
  features/     # auth, students, staff, academics, attendance, grading,
                # reports, admissions, CMS, media, appearance, audit
  layouts/      # auth, staff/academic, applicant, admin
  routes/       # route tree, guard dan metadata menu
  providers/    # auth, query, UI dan notices
  shared/       # komponen tabel/form yang dapat dipakai lintas feature
  types/        # tipe transport yang dihasilkan dari artefak kontrak
```

Di tiap feature, folder API/pages/components/hooks/schemas/types/utilities dipakai sesuai kebutuhan. App/routes mengimpor public interface feature. Shared tidak mengimpor internal feature. Feature berkomunikasi lewat kontrak backend atau callback layout, tidak menulis cache milik feature lain secara diam-diam. Tipe OpenAPI dipin dari artefak build, bukan salinan service. Komponen visual tidak mengandung ACL atau rumus akademik.

| Feature | Tanggung jawab UI dan scope |
|---|---|
| Auth dan account | Login, aktivasi, reset/MFA/recovery, daftar/revoke sesi. Akun internal dibuat sekolah; pendaftar boleh registrasi di SPMB |
| Portal, master dan academics | Jadwal dan profil self, enrollment/assignment bertanggal, kelas/kurikulum, impor CSV preview/konfirmasi, close/reopen berizin |
| Attendance dan grading | Sesi siswa atau jadwal kerja staf, check-in/out, koreksi dan verifikasi. Grade grid/draft/approval dan nilai terbit mengikuti ID versi dan field scope |
| Management dan reporting | Overview, antrean approval dan audit, daftar/export scoped. Data dan definisi numerator/denominator dari backend |
| Admissions | Public portal registrasi khusus applicant, authenticated applicant shell, panitia sesuai mandat, berkas privat, kuota/status resmi dan konversi idempotent |
| CMS, media dan appearance | Draft/publish/revocation, asset picker, capabilities, status sinkronisasi, preview aktual terpisah |
| Users/roles/settings | Exact-change approval, guard owner, penggunaan reauth/MFA, identitas resmi dan timezone backend. Secrets dan domain deploy di luar UI edit |

## 4. Bootstrap, routing dan layout

Bootstrap memuat konfigurasi publik tervalidasi (API origin/path, release marker), provider UI/error boundary dan transport dengan session awal resolving. Satu upaya bootstrap refresh bila ada sesi, lalu baca `/auth/me` untuk role, permission dan scope hints. Bereaksi eksplisit terhadap unauthorized, forbidden dan unavailable. Lazy load feature chunks setelah route match. Tampilkan status loading awal yang aksesibel. Protected queries mulai setelah identity/auth scope jelas dan diputus saat logout.

| Jalur yang disarankan | Boundary UI |
|---|---|
| `/login`, aktivasi, lupa/reset password dan challenge MFA | Public shell dengan safe return path relatif. Tidak membaca data portal. Status generic untuk keamanan akun |
| `/apply` registrasi; aplikasi dan status applicant | Registration publik pada periode buka; halaman aplikasi/status protected dengan ownership |
| `/portal`, `/teaching`, presensi kerja | Self portal untuk STUDENT; assignment TEACHER; STAFF hanya kapabilitas kerja minimum |
| `/management`, `/admissions`, `/admin` | PRINCIPAL, ADMISSIONS_OFFICER, OPERATOR atau SCHOOL_OWNER sesuai permission; fitur yang tidak diizinkan menampilkan 403 bila route diakses langsung |
| `/account/sessions`, `/403`, `/404` | Housekeeping sesi self dan boundaries error |

Navigation berdasarkan permission aktual dan active work context. Role switch hanya mengganti layout/filter, tidak menukar sekolah atau memberi grant baru. Org owner tetap memakai permission terpisah untuk akses akademik. Data query memakai object scope dari API. UI boleh menyembunyikan/menonaktifkan aksi dan menjelaskan prasyarat. Route guard adalah kontrol UX; endpoint server melakukan authorization pada setiap operasi. Approval layar menunjukkan exact change, requester, target, approver, expiry dan status, tidak optimistis mengaktifkan grant. UI meminta reauth/TOTP sesuai backend.

## 5. Lifecycle sesi, race dan state isolation · ADR-004/005

Access JWT default 15 menit di memori. Refresh opaque di cookie HttpOnly/Secure, maksimum absolut tujuh hari, rotasi atomik. Usulan backend menggunakan cookie host-only `__Host-pendhub_rt`, Path=/, SameSite=Lax, credential yang diperlukan hanya lewat route auth. Same-origin API dan token CSRF serta Origin exact untuk mutasi cookie. Browser tidak membaca refresh. Jangan menyimpan access/refresh di localStorage, sessionStorage, URL, persisted query cache, telemetry atau service worker. UI mengikuti challenge MFA, status akun dan 403 backend. TOTP wajib privileged dan reauthentication untuk aksi sensitif.

Session coordinator memiliki status resolving, authenticated, refreshing, anonymous, dan temporarily unavailable. Single-flight dalam tab untuk bootstrap dan 401 expired. Gunakan Web Locks dan BroadcastChannel (usulan) untuk mengurutkan refresh lintas tab, sinyal metadata refresh/logout/ganti identitas tanpa token. Tab yang masih tidak memiliki access token meminta refresh sekali setelah memperoleh lock. Tanpa dukungan primitive, backend tetap single successor dan UI menangani 409 collision secara terbatas. Race valid tidak otomatis mencabut family. Usulan binding backend dan window collision lima detik, tanpa Set-Cookie pada loser. Bila respons refresh hilang, tanyakan status jar dengan capability auth no-store dan CSRF. Jika jar current, refresh sekali dengan attempt baru; jika tidak, stop dan minta login. 503 menyajikan kondisi sementara, bukan logout/replay. Confirmed reuse ditangani backend dengan revoke. Perubahan privilege/password atau suspend/disable membuat token lama tertolak di backend. Saat tab lain logout, batalkan requests, naikkan UI session generation, kosongkan server-state/PII form, object URLs dan state auth, lalu tolak respons terlambat dari generasi lama. Access eksklusif di memori.

## 6. API transport dan state

Typed API client mengikuti operation ID dan envelope data/error/meta, dengan HTTP same-origin dan request correlation header dari API. `AbortController` membatalkan read saat pindah route, filter stale atau logout. Timeout sesuai jenis task. Retry read hanya pada error transient dengan budget/backoff. Hormati 429 dan Retry-After. 401 expiry memicu satu refresh/follow-up, login/reset/MFA tidak masuk loop interceptor. Mutation hanya retry dengan kontrak idempotency yang cocok dan key/payload yang sama. Simpan key di memori selama tindakan. Setelah relaunch tanpa key tampilkan status backend sebelum menawarkan pengiriman baru. Konflik 409 menahan overwrite dan menawarkan compare/reload. 422 field errors diikat pada form, 403/404 membedakan batas berdasarkan respons aman, 503 menunjukkan unavailable. Notification global ringkas untuk status akun dan sistem; validasi field/konflik disajikan kontekstual dan screen-reader friendly. Error logs membuang data privat.

Server state memakai query cache in-memory **usulan TanStack Query**, query keys berisi subject/session generation, scope, resource, versi, filter dan page. No-store pada network sensitif dan tidak mem-persist cache lokal. Invalidasi scope tepat setelah mutasi, dedup reads, pisahkan background refresh dari resource approval yang harus segar. UI state filter, dialog, pagination dan draft form tetap local atau URL untuk filter non-sensitif. Hindari global store untuk server state. Kalkulasi nilai dan rekap dilakukan backend; UI mengatur formatting zona waktu/tanggal terlokalisasi dan label tanpa mengubah definisi.

| Interaksi | Pola |
|---|---|
| Tables/search/filter | Pagination/sort server dengan stable key/filter, debounce dan cancel. Jangan tarik semua data untuk sort atau hitung total. Data table bisa dipakai keyboard; virtualisasi grade grid hanya bila pengukuran menuntut |
| Forms | Constraint input ringan, schema client untuk UX, schema backend tetap authoritatif. Dirty state, draft, concurrency version, confirmation destructive dan inline error. Pindah akun menghapus draft privat lokal |
| CSV dan cetak | Filter/scope sama dengan backend, izin ekspor terpisah. Preview import, error row, confirm all-or-nothing. Unduh dari endpoint terotorisasi dengan no-store dan jalur file aman. Ekspor tidak mengoleksi halaman list mentah |
| Upload/media | Upload request berizin, progress terpisah dari status scan, retry sesuai upload/receipt dan size bounds. Pending/quarantine tidak dapat dipilih sebagai aset approved. Private download meminta keputusan server per objek |
| Presensi mobile | Waktu server dan eligibility, satu receipt per sesi/peserta, role-specific check-in/out. Jika offline, tampilkan belum dikonfirmasi dan ulang sesuai receipt flow. Tidak menampilkan klaim verifikasi lokasi |
| Reports | Definisi metrik dan angka dari backend. Absensi siswa harian/mapel dipisah; reason medis tidak tampil. Tabel/cetak, filter, pagination dan export hanya di scope permission |

## 7. CMS, appearance dan preview

DB-04/06 membaca manifest terpasang melalui capabilities (ID/versi read-only, schema/API compatibility, supported fields/defaults, types dan size limits). Pilih field primary/secondary/accent/background/text, logo dan favicon **via managed asset ID**, serta branding tambahan terbatas manifest. Banner memakai CMS. Form HEX dan contrast memberi feedback, backend final memutus. Asset picker mensyaratkan clean/approved dan field/scope yang sesuai. Draft reset ke default, restore membuat revisi baru. Review opsional sesuai kebijakan, publish/unpublish permission berbeda.

Preview meminta grant backend yang scoped ke resource/revisi/actor dan berumur singkat. Usulan open tab dengan POST handoff ke origin website allowlisted, no opener jika browser mendukung. Token admin tidak diteruskan. Jangan log grant, URL atau respons. Website menebus token ke backend dan memvalidasi no-store/noindex dan scope. Publish memperbarui status CMS, kemudian dashboard memperoleh status revalidation backend (pending, delivered belum purge, acknowledged, failed/retry). Approval dan sync tidak dianggap berhasil hanya dari request transport. Retry berdasar permission. Unpublish/archive/slug/media revoke selalu memiliki status, failed revalidation menampilkan petunjuk eskalasi dan tidak menampilkan cache sukses tanpa bukti backend. Tidak ada raw CSS/JS/HTML/iframe atau runtime template selector.

## 8. Library pendukung · ADR-016

| Tujuan | Rekomendasi | Alternatif dan trade-off | Kebutuhan/status |
|---|---|---|---|
| Routing | React Router data mode pada Vite | Declarative lebih ringan; TanStack Router memberi type-centric routing dengan kurva belajar. Hindari cache kedua pada loader | Routing wajib; pilihan **PROPOSED** |
| Komponen | Mantine untuk form/layout dasar | Headless + CSS memberi kontrol, tetapi lebih banyak perakitan; Mantine perlu audit bundle/a11y | Library opsional; **PROPOSED** |
| Server state | TanStack Query | Hook manual menghindari dependency, tetapi menambah retry, dedup dan eviction buatan | Mekanisme wajib; library **PROPOSED** |
| HTTP | Axios terpusat untuk JSON, upload dan download | Shared client menangani cancellation, progress dan lifecycle sesi | Disetujui melalui CD-024, versi pin mengikuti compatibility gate |
| Schema | Zod untuk validasi UX/konfigurasi | Tipe generated saja tidak memvalidasi runtime; validator JSON Schema memungkinkan reuse canonical | Schema runtime ditentukan per boundary; **PROPOSED** |
| Form | React Hook Form untuk grid/form besar dan multi-step | Mantine Form menyederhanakan integrasi, form sederhana dapat memakai state React. Pilih satu style setelah spike | Form library opsional; **PROPOSED** |

Pin versi kompatibel setelah spike pada mobile, check-in, grid nilai, upload, dan review bundle/dependency. [React Router](https://reactrouter.com/start/modes) · [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview) · [Mantine](https://mantine.dev/getting-started/) · [Axios cancellation](https://axios-http.com/docs/cancellation) · [Zod](https://zod.dev/) · [React Hook Form](https://react-hook-form.com/)

## 9. Responsive, accessibility dan keamanan

Desain dari 360 px ke desktop, fokus keyboard, label/landmark, reduced motion dan target WCAG 2.2 AA. Presensi dan pemulihan koneksi diuji pada ponsel. Gunakan loading/empty/error terpisah, tabel yang memiliki alternatif tampilan sempit, status nonwarna dan feedback aksi yang dapat dipahami. Target awal usable view <3 detik pada profil pilot yang diukur, lazy route dan jaga bundle.

CSP/HTTPS/HSTS tervalidasi, frame-ancestors, no mixed content, safe return paths serta render structured content. Config Vite bersifat publik dan tidak mengandung secrets. Privacy boundary menolak akses privat di service worker, query persisten, log dan analytics. Dokumen privat diunduh melalui gateway backend, tanpa public URL; browser object URLs dicabut setelah pakai. UI mengikuti izin dari API, tanpa memuat field maupun data yang tidak dibutuhkan. Event error teredaksi memakai Request ID.

## 10. Testing dan deployment independen

Unit untuk mapper/error, form, permission UI dan session coordinator. Consumer test memakai snapshot kontrak/response sintetis dan check version. Playwright E2E usulan untuk tab ganda, revocation, direct URL, check-in retry, upload, rekap, appearance, preview, unpublished sync dan 503/koreksi data. DB-AC-01–03 mencakup auth dan negative access, 04–08 workflow presensi sampai SPMB, 09–11 publikasi/branding, 12 fault/dirty state. Uji 360 px, keyboard, axe dan manual. Tidak ada test yang dijalankan pada tahap dokumentasi ini.

SPA build dipin versi SemVer/digest, static hosting pada domain portal sekolah dengan history fallback untuk route SPA yang sah dan API same-origin path yang tidak jatuh ke index.html. Cache index singkat atau no-cache, hashed assets immutable. Return paths terbatasi. Konfigurasi API publik, allowed preview origin, HTML headers dan route ownership dipreflight. Deploy matrix uji backend API major/contract digest dan dashboard artifact, staging smoke sebelum switch, rollback artefak saat API masih kompatibel. Tidak ada API secrets dalam bundle dan tidak ada dependency pada runtime developer.

ADR-001/003/004/005/009/010/012/013/016 menjadi rujukan lintas repo. Alur sinkronisasi memakai proposal terdokumentasi, artefak OpenAPI berversi dan compatibility tests yang dimiliki sekolah. Gate PRD mewajibkan zero unresolved Critical/High terverifikasi, P0/authorization/privacy pass, backup/restore dan deploy/rollback, hardening dan kewajiban privasi yang diverifikasi serta runbook tersedia.

**0.1 · 5 Desember 2026** · Draft Phase 04 untuk SPA, sesi lintas tab, consumer contract, feature boundaries dan independent release.

## Stack disetujui Phase 09

React/TS strict/Vite, Mantine UI/Form/Charts, Tabler, React Router, TanStack Query, Axios terpusat, Zod, Tiptap terbatas, Vitest, Playwright dan npm. Axios menangani API JSON/binary dan upload seperti yang didukung runtime. Request cancellation, single-flight, bounded/cross-tab recovery dan callback cache/actor scope tetap kebijakan aplikasi. Pemeriksaan peer/runtime dan file lock dilakukan saat setup authorized. 

## Changelog Phase 09

Draft 0.2 · pilihan HTTP Axios menggantikan rekomendasi Fetch/XHR Phase 08. Artifact 2.0.0, API /api/v1 tetap.
