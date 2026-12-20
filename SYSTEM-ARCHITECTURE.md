# PendHub · System Architecture

**Versi 0.2 · Design Draft · Phase 09 · 5 Desember 2026**

## 1. Ringkasan eksekutif

PendHub memakai modular monolith Express per sekolah dengan PostgreSQL sebagai sumber state otoritatif, React SPA untuk portal, dan Next.js untuk website publik. Deployment dan release tiga repository berdiri sendiri. Worker dari codebase backend menangani scanning, sinkronisasi publikasi dan pekerjaan yang tidak perlu menahan request. Satu origin portal untuk dashboard dan API menyederhanakan batas cookie. Website mengambil DTO publik melalui jaringan privat. Akses privat dikendalikan backend, termasuk media.

Rancangan pilot memakai cache payload berdasarkan versi dengan pemeriksaan izin penyajian yang segar pada setiap request dinamis. Konsekuensinya, saat backend gagal memverifikasi konten, website merespons 503. Konten yang dicabut tidak disajikan ulang dari cache. Rancangan ini menjaga pemisahan antara status `PUBLISHED` di backend dan status sinkronisasi website.

## 2. Ruang lingkup dan sumber kebenaran

Baseline requirement adalah ketiga PRD 1.1 — Draft — Requirement Refined. `B`, `D`, dan `W` di bawah berarti [PRD Backend](pendhub-backend/PRD-BACKEND.md), [PRD Dashboard](pendhub-dashboard/PRD-DASHBOARD.md) dan [PRD Website](pendhub-profile_theme1/PRD-WEBSITE-TEMPLATE.md). DEC-01–11 dan 40 acceptance scenarios ditelusuri dari versi tersebut. Dokumen ini menentukan arsitektur dan kontrak tingkat sistem. Rincian fisik database, OpenAPI final, threat model terperinci, serta spesifikasi UI dan workflow repository berada pada Phase 05–09. Semua angka atau pilihan baru bertanda **usulan** sampai disetujui atau divalidasi.

## 3. Batas produk

Satu sekolah menguasai domain, infrastruktur, backend, portal, template yang dipasang, PostgreSQL, storage, secrets dan backup sendiri. Root workspace hanya untuk pengembangan lintas proyek. Setiap repository memiliki Git, dependency, build, deployment, dan versi sendiri. Integrasi lintas repository melalui API dan artefak kontrak berversi. Produk tetap School Management System, Academic Portal, School Website CMS dan SPMB. Pengelolaan tenant, database bersama, Platform Super Admin, runtime template switching dan layanan pusat developer berada di luar scope. B §§1–2, D §1, W §§1, 3, 11.

## 4. Pendorong arsitektur

| Pendorong | Keputusan dan trade-off | Bukti yang dibutuhkan |
|---|---|---|
| Integritas nilai, presensi dan SPMB | Satu DB transaksional, relasi efektif, snapshot terbit, lock sempit. Domain terpisah dalam satu codebase | Uji concurrency, histori, dan retry |
| Keamanan data siswa | Default deny pada data/API/media, projection eksplisit, pemeriksaan session live, cache privat no-store | Uji akses negatif dan privacy boundary |
| Operasi sekolah | Topologi kecil dengan artefak immutable, pemilik sekolah dan restore off-site. Satu host memiliki failure domain bersama | Drill restore dan handover |
| Performa dan kesederhanaan | Pool/worker terpisah, DB queue, cache per revisi. Tambah service saat pengukuran menunjukkan kebutuhan | Mixed workload p95 dan saturasi |
| Evolusi tanpa rilis serentak | API kanonis, manifest tersemat dalam deployment, compatibility test dan release matrix | Consumer tests dan upgrade/rollback |

## 5. System Context · C4 L1

```mermaid
flowchart LR
  V["Pengunjung sekolah"]
  U["Siswa, guru, staf, operator, principal, owner"]
  A["Pendaftar dan panitia SPMB"]
  O["Administrator infrastruktur sekolah"]
  S["PendHub · satu sistem untuk satu sekolah"]
  M["Kanal aktivasi terverifikasi · wajib ada, email opsional"]
  B["Penyimpanan backup off-site · wajib"]
  V -->|Informasi publik| S
  U -->|Akademik dan CMS| S
  A -->|Penerimaan| S
  O -->|Deploy, audit, restore| S
  S -->|Undangan dan pemulihan| M
  S -->|Backup terenkripsi| B
```

## 6. Container Architecture · C4 L2

```mermaid
flowchart LR
  C["Browser"]
  subgraph P["Deployment satu sekolah"]
    E["Reverse proxy TLS"]
    D["Dashboard · React static JS dan HTML"]
    W["Website · Next.js runtime"]
    A["Backend · Express modular monolith"]
    J["Worker · satu codebase dengan Express"]
    DB[("PostgreSQL · data, job, audit, outbox")]
    S[("Object storage · quarantine, private, approved public")]
    SC["Malware scanner · wajib"]
    OBS["Monitoring milik sekolah · wajib"]
  end
  OFF["Backup off-site · wajib"]
  MAIL["Provider email · opsional"]
  C --> E
  E --> D
  E -->|API same-origin portal| A
  E -->|Website dan media publik terkendali| W
  W -->|Public DTO dan preview scoped| A
  A --> DB
  J --> DB
  A --> S
  J --> S
  J --> SC
  J -->|Signed event| W
  J -.-> MAIL
  A --> OBS
  J --> OBS
  W --> OBS
  DB -->|Backup job| OFF
  S -->|Backup job| OFF
```

Diagram merupakan pembagian container, termasuk aset SPA yang dijalankan di browser. Backup job administratif mempunyai akses sendiri. Diagram komponen C4 L3 tersedia di [Backend](pendhub-backend/ARCHITECTURE.md), [Dashboard](pendhub-dashboard/ARCHITECTURE.md) dan [Website](pendhub-profile_theme1/ARCHITECTURE.md); keseluruhan mencakup tujuh pandangan termasuk konteks, container, komponen, deployment dan trust boundary.

## 7. Integrasi dan sinkronisasi lintas repository

| Alur | Pemilik kontrak | Invariant |
|---|---|---|
| Dashboard → API portal | Backend, OpenAPI kanonis | Same-origin, sesi staff/student/applicant; autentikasi dan semua scope diperiksa server |
| Website → API internal publik | Backend | HTTPS jaringan privat sesuai batas host, DTO terbit, tanpa bearer admin dan tanpa akses DB |
| Website → jalur preview privat | Backend | Token scope resource/revisi, no-store/noindex, jalur terpisah dari API publik |
| Worker → website | Backend bersama consumer | Event berversi, HMAC, replay check, acknowledgment dan konfirmasi invalidation dibedakan |
| Manifest → backend dan website | Repository template menghasilkan artefak, sekolah memilih versi saat deployment | Fingerprint manifest yang sama untuk template terpasang, validasi server dan preflight, dashboard membaca capabilities |
| API artifact → dua consumer | Pipeline backend dan release maintainer sekolah | Versi/digest yang dipin, contract CI, rekam kompatibilitas; build consumer tidak mengambil source repo lain |

ADR baseline ada di dokumen ini. Setiap repo menyimpan salinan ringkas invariant dan ID ADR untuk bekerja mandiri. Perubahan lintas proyek dimulai dari change proposal dengan ID ADR/API version, perubahan kompatibilitas, dan acceptance yang terdampak. Rilis artefak kontrak backend, perbarui ringkasan di repo terdampak melalui review masing-masing, lalu uji kombinasi dalam release matrix sekolah. Jika ada perbedaan, requirement PRD dan kontrak kanonis yang disepakati mengikat MVP. Catat drift sebelum upgrade.

## 8. Batas domain dan dependency

Backend mempunyai pemilik tunggal per aggregate dan menyediakan application interface bertipe untuk konsumsi internal. Identity/RBAC, Settings/Master dan Academic Core menyediakan scope serta reference reads. Attendance, Grading dan Admissions mengonsumsi interface tersebut. CMS, Appearance dan Media mengelola input publikasi. Reports dan Public API adalah projection facade yang membaca interface pemilik data. Orkestrator application dapat menggabungkan perintah lintas module di satu transaksi melalui transaction context yang sama. Modul bisnis tidak mengimpor reader yang bergantung kembali padanya, dan tidak melakukan write ke repository modul lain. Jobs dispatch application commands. Audit/outbox adalah port lintas domain tanpa callback ke publisher dalam transaksi. Arah DAG dan kontrak per module dijabarkan pada arsitektur backend. B §§2–7.

## 9. Trust Boundaries

```mermaid
flowchart LR
  subgraph I["Internet dan browser"]
    USER["Portal browser"]
    VIS["Pengunjung publik"]
  end
  subgraph EDGE["Edge sekolah · TLS dan routing"]
    RP["Reverse proxy · host/path allowlist"]
  end
  subgraph APP["Zona aplikasi privat"]
    WEB["Next.js · read published dan preview scoped"]
    API["Express · validasi dan policy"]
    WRK["Worker · identitas terpisah"]
  end
  subgraph DATA["Zona data privat"]
    PG[("PostgreSQL")]
    OS[("Tiga boundary object storage")]
    SC["Scanner terisolasi"]
  end
  subgraph OPS["Administrasi dan pemulihan"]
    ADM["Akses sekolah · MFA dan VPN atau IP terbatas"]
    BK["Backup off-site dan recovery keys"]
  end
  USER -->|Portal HTTPS| RP
  VIS -->|Website HTTPS| RP
  RP --> WEB
  RP --> API
  WEB -->|Public DTO atau jalur scoped| API
  API --> PG
  API --> OS
  WRK --> PG
  WRK --> SC
  WRK --> OS
  WRK -->|Event terautentikasi| WEB
  ADM -->|Operasi privat| APP
  DATA -->|Backup terenkripsi| BK
```

Edge menolak Host tak dikenal dan mengganti forwarded headers dari client. API mempercayai hanya proxy yang dikenal. Admin, runtime, migrasi, worker, scanner dan backup mempunyai identitas berbeda. PostgreSQL, worker, scanner dan storage privat tidak memiliki jalur internet inbound. Konten publik disajikan melalui gateway yang memeriksa status aset. Akses zona aplikasi dari website dibatasi ke capability publik/preview, sehingga runtime website tidak diberi konektivitas ke zona data.

## 10. Autentikasi dan otorisasi

### 10.1 Baseline sesi dan browser

Satu session family per browser login. Access token JWT 15 menit di memori, refresh opaque acak dengan hash di backend dan expiry absolut tujuh hari sejak login. Gunakan JWT signing asimetris menggunakan RS256 sesuai CD-013. Allowlist satu algoritme yang dipilih per verifier, issuer sekolah yang tetap, audience API, type yang spesifik, signature, expiry dan not-before bila ada. Claim minimum meliputi subject ID, session ID, versi akses, issued-at, expiry, issuer, audience, identifier token dan header key ID. Hindari PII dan daftar role sebagai sumber authorization. Kunci baru dipakai untuk sign, kunci lama boleh verify selama umur access token maksimum ditambah clock skew terukur (usulan 30 detik). Pada insiden, keluarkan kunci kompromi dari allowlist segera dan revoke sesi terdampak. [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html)

Usulan cookie `__Host-pendhub_rt` memakai Secure, HttpOnly, SameSite=Lax, Path=/, tanpa Domain dan Max-Age maksimal sisa lifetime family. Scope host khusus portal. Gateway meneruskan refresh cookie hanya ke capability auth yang membutuhkannya dan menghapusnya dari jalur aset/application lain. Auth memakai respons no-store. Mutasi berbasis cookie menuntut Origin portal yang tepat dan token CSRF yang terikat sesi atau pre-session login, termasuk logout dan refresh. Tidak dibutuhkan CORS browser lintas origin pada baseline. Allowlist exact origin bila kelak disetujui. [RFC 9700, prinsip refresh rotation dan reuse detection](https://www.rfc-editor.org/rfc/rfc9700.html)

```mermaid
sequenceDiagram
  actor U as Pengguna
  participant D as Dashboard
  participant A as Backend auth
  participant S as Session store
  U->>D: Login pada portal
  D->>A: Kredensial dan konteks CSRF
  A->>S: Periksa status, hash password dan throttling
  alt Akun privileged
    A-->>D: Challenge singkat
    U->>D: TOTP atau recovery code yang sah
    D->>A: Selesaikan challenge
    A->>S: Verifikasi dan konsumsi challenge
  end
  A->>S: Buat family, audit dan expiry absolut
  A-->>D: Access JWT di memori dan refresh cookie
  D->>A: Muat permission aktual dengan bearer
```

### 10.2 Lifecycle, refresh race dan recovery

| Flow | Kontrol |
|---|---|
| Aktivasi | Petugas membuat INVITED; kanal sekolah memberi token single-use ter-hash, singkat dan bertujuan sempit. Resend membatalkan undangan lama. Verifikasi lalu ACTIVE. Untuk applicant, registrasi saat periode buka hanya membuat konteks terbatas hingga verifikasi. |
| Reset, change password, backup MFA | Reset merespons generik, token terikat tujuan dan akun. Change memerlukan bukti kredensial/reauth sesuai risiko. TOTP secret dienkripsi, recovery codes ter-hash dan single-use. Recovery sekolah menggunakan bukti identitas, audit, invalidate sesi lama dan enroll MFA ulang. MFA challenge sementara bukan sesi portal. |
| Logout, all devices, admin revoke | Logout saat ini merevoke family dan membersihkan cookie. All devices serta revoke administratif scoped merevoke family terkait dan menaikkan versi akses bila relevan. Suspend/disable, reset/password, privilege change, dan kompromi membuat sesi lama yang terdampak tidak valid. Reactivation mewajibkan login baru. Cooldown login tidak mengubah status administratif. |
| Live authorization | Setiap protected request memeriksa versi dan status akun/sesi aktual pada primary DB; perubahan sensitif memeriksa ulang dalam transaksi. JWT yang masih sah secara kriptografis tidak cukup untuk sesi revoked. |

Single-flight per tab menahan 401 sejajar. Browser mencoba Web Locks pada origin portal dan BroadcastChannel untuk sinyal refresh/logout/ganti akun tanpa token. Tab tanpa access token mendapatkan access lewat refresh yang diserialkan. Tanpa dukungan koordinasi, backend tetap mengendalikan race dan UI dapat meminta login ulang setelah konflik yang belum pulih. Access dan refresh tidak masuk localStorage/sessionStorage. Usulan menambah cookie binding HttpOnly host-only untuk mengurangi salah klasifikasi. Ini bukan sender-constraining kriptografis dan tidak melindungi bila kedua artefak dicuri. [Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)

Backend mengunci family dan menghasilkan satu successor. Catat waktu konsumsi, binding ter-hash, dan fingerprint attempt untuk korelasi. **Usulan jendela collision lima detik:** predecessor dengan binding benar yang bertabrakan dekat rotasi mendapat 409 tanpa token, tanpa Set-Cookie, dan tanpa revoke. Replay predecessor yang valid di luar jendela atau dengan binding berbeda merevoke family secara atomik. Penyerang yang hanya memegang predecessor tidak memperoleh successor. Bila respons hilang, UI memastikan status credential cookie saat ini melalui capability terautentikasi berbasis cookie dan CSRF yang tidak mengeluarkan token atau mengubah rotasi. Jika cookie sudah current, UI dapat refresh satu kali memakai attempt baru setelah koordinasi. Jika cookie masih predecessor atau status tidak dapat dipastikan, UI meminta login lagi setelah upaya terbatas; tidak mengirim ulang predecessor setelah batas. Jalur ini sengaja tidak menyimpan kembali successor plaintext. Kegagalan DB menghasilkan 503, bukan klasifikasi replay. Tunda retry bisnis sampai sesi kembali valid dan hanya ulang operasi read atau mutation dengan idempotency yang cocok. Test sinkronisasi timeout, tab ditutup, refresh/logout bersamaan dan role berubah saat access token belum expire.

```mermaid
sequenceDiagram
  participant T as Tab pertama
  participant U as Tab kedua
  participant A as Backend
  participant F as Family di primary DB
  T->>A: Refresh dengan binding dan attempt
  A->>F: Lock dan konsumsi token saat ini
  F-->>A: Commit satu successor
  A-->>T: Set-Cookie dan access jika respons sampai
  U->>A: Refresh yang sudah terlanjur memakai predecessor
  alt Collision dalam batas dengan binding sah
    A-->>U: Konflik tanpa token atau Set-Cookie
    U->>A: Periksa credential jar setelah koordinasi
    A-->>U: Current atau perlu login ulang
  else Replay terkonfirmasi
    A->>F: Revoke family
    A-->>U: Autentikasi ulang
  end
```

### 10.3 RBAC, scope dan exact-change approval

Authentication mengidentifikasi akun dan sesi. Role mengelompokkan permission; permission adalah aksi pada resource. Ownership dan assignment mengikat akses ke objek, periode efektif dan field. Eligibility serta publication status menambah syarat pada resource state. Approval authority adalah hak terpisah, baik untuk mengajukan maupun menyetujui. Role adalah SCHOOL_OWNER, PRINCIPAL, OPERATOR, TEACHER, STAFF, STUDENT, ADMISSIONS_OFFICER dan APPLICANT. PUBLIC adalah anonim.

Resolusi multi-role menggabungkan grant yang cocok untuk aksi yang sama beserta scope masing-masing. Grant untuk satu field tidak dapat mengangkat akses ke objek dari grant lain yang tidak memenuhi scope. Deny by default. Policy membuat predikat untuk list/detail/mutation/bulk/download/ekspor; repo menerapkan predikat pada query dan respon memakai field allowlist. Guru hanya pada assignment efektif dan field yang ditunjuk. Student hanya self dan nilai terbit. Operator tetap dapat membuat akun semua role dengan grant istimewa yang belum disetujui tetap tertahan. TOTP dan reautentikasi diuji server untuk operasi sensitif; usulan freshness reauth lima menit, terikat sesi dan purpose, final pada Phase 07. Tanpa permission cache lintas request pada pilot. Bila dibutuhkan, versi server tetap diperiksa sebelum grant dipakai.

Approval menyimpan requester, target, exact change terkanonisasi, keadaan/versi target dan policy yang diharapkan, fingerprint, status, expiry, serta approver owner independen. Mutasi request menghasilkan request baru. Eksekusi hanya satu kali, memeriksa ulang MFA, actor, approver aktif, versi target dan fingerprint, lalu consume approval, ubah grant, revoke sesi terdampak dan tulis audit dalam satu transaksi. Semua jalur yang dapat menurunkan owner efektif, termasuk perubahan definisi permission, mengunci guard sekolah yang sama dan menghitung owner aktif efektif setelah perubahan sebelum commit. Boundaries fisik guard ditetapkan Phase 05. Bootstrap administratif hanya saat initial state yang berizin. Transfer mengaktifkan dan memverifikasi owner penerima sebelum melepas owner lama; recovery eksternal sekolah memakai bukti identitas, proses offline terkontrol dan audit, tanpa bypass runtime atau akun developer.

## 11. Data architecture konseptual

| Aggregate dan pemilik | Referensi dan lifecycle |
|---|---|
| Identity, User, Session Family, Credential, Invitation; Identity/Sessions | Status akun terpisah dari status sekolah. Credential, recovery dan auth version dapat dicabut tanpa menghapus aktor historis |
| Grant, Permission, PrivilegeApproval; Access | Unik per cakupan, approval immutable setelah diajukan, audit append-only |
| School Settings; Settings | Satu konfigurasi aktif. Sumber identitas resmi, default Asia/Jakarta, proyeksi publik explicit |
| Student, Guardian, Staff, Teacher role/assignment; Master | NIS/employee number unik per sekolah, NISN opsional unik. Guru adalah kapabilitas pengajar dari staff/master; profil pendidik publik terpisah |
| Academic Year, Semester, Curriculum Revision, Level, Classroom, Subject, Calendar, Room, Schedule; Academics | Kunci historis berversi, relasi dan eligibility efektif. Jadwal mencegah bentrok guru, kelas, ruang, peserta paralel. Resource yang direferensikan dipensiunkan |
| Enrollment, Teaching Assignment, Homeroom Assignment; Academics | Interval setengah terbuka, validasi tumpang tindih lingkup utama, perpindahan/naik kelas menutup dan membuat relasi, bukan overwrite |
| Student/Staff Attendance, Work Schedule, Attendance Revision; domain presensi masing-masing | Satu pencatatan per peserta/sesi, jam server, referensi roster efektif, koreksi final independen |
| Grading Policy, Assessment, Grade Entry, Grade Snapshot/Revision; Grading | Policy, bobot, rumus, mode pembulatan, output dan konteks referensi direkam. Nilai terbit immutable, revisi membuat snapshot baru, semester terkunci butuh reopen berizin |
| Applicant Identity, Application, Quota Reservation, Conversion; Admissions | Identitas terverifikasi, saldo reserved + consumed ≤ kuota, satu konversi efektif per identitas dan kebijakan yang berlaku |
| CMS Content Revision, Appearance, Published Projection; CMS/Appearance, Public facade | Draft berbeda dari published pointer. Epoch publik monoton dan revocation tombstone; rollback membuat revisi baru |
| Asset, Asset Reference; Media | Karantina → privat / approved public melalui gate; status terpisah dari file; revocation mendahului penghapusan fisik yang diizinkan |
| Audit Event, Job, Idempotency Record, Publication Event; port audit dan operasi | Retensi sesuai kategori, outcome atomik dengan mutasi, deduplikasi, job/outbox bisa pulih |

Referensi akademik historis harus tetap dapat dibaca setelah akun nonaktif, mutasi, jadwal berubah, atau mata pelajaran dipensiunkan, sesuai retensi dan scope. Pengarsipan menyembunyikan entitas dari operasi aktif. Soft delete dipakai saat restorasi diperlukan; hard delete hanya ketika retensi dan referensi mengizinkan. Rekonsiliasi penghapusan juga berlaku pada restore. UUID internal, waktu server UTC dan batas periode dari zona waktu sekolah mengikuti PRD. Klasifikasi dan akses dibahas di §17. Tidak ditetapkan tabel, kolom, indeks fisik atau Prisma schema.

## 12. Transaksi dan idempotency · DATA-003

Baseline Read Committed, transaksi singkat dan lock deterministik. Unique constraint adalah pengaman terakhir, optimistic version menjaga edit dengan jeda interaksi manusia. Row-level lock menjaga invariant pada aggregate panas; atomic conditional update cocok untuk saldo/versi tunggal. Serializable hanya ditinjau untuk invariant lintas himpunan tanpa guard yang jelas. Ulangi deadlock/serialization failure secara terbatas dengan jitter dan key yang sama; konflik logis harus dikembalikan ke klien. Perubahan state, receipt, audit keberhasilan dan outbox yang diperlukan commit bersama. Audit penolakan teredaksi dicatat setelah rollback. Scanning, email, storage dan webhook di luar transaksi. Untuk operasi gabungan ambil guard pemilik bila diperlukan, lalu account/session berurutan stabil dan lock domain menurut urutan yang terdokumentasi. Periksa kembali versi dan otorisasi mutasi sebelum commit. [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html) · [Prisma transactions](https://www.prisma.io/docs/orm/fundamentals/transactions)

| Operasi | Lingkup transaksi dan invariant konseptual |
|---|---|
| Check-in siswa | Guard sesi bersinggungan dengan close/cancel, validasi roster/enrollment dan waktu server. Unik peserta per sesi, retry mengembalikan receipt dan waktu semula |
| Check-in/out staf | Lock record dan cek sesi/policy serta urutan. Satu pasangan waktu untuk satu peserta/sesi. Check-out tanpa check-in yang sah ditolak |
| Finalisasi presensi | Close lebih dulu, lock sesi CLOSED, pastikan roster direview, hitung ABSENT yang eligible, lalu LOCKED. Koreksi final memerlukan approver independen dan jejak versi |
| Publish/revisi nilai | Lock report, cek assignment, periode, approval dan policy 100%, commit snapshot immutable, pointer dan audit. Revisi approved menghasilkan versi baru |
| Reservasi SPMB | Guard jalur dan aplikasi dengan urutan stabil atau capacity update atomik. Reserved + consumed ≤ kuota; expiry/withdraw melepaskan tepat sekali |
| Konversi siswa | Guard jalur, identity dan aplikasi. Validasi reservation dan hasil pencocokan. Satu commit akun/grant, siswa, enrollment, pemakaian kuota dan status; identitas terkonversi unik sesuai kebijakan |
| Approval privilege/last owner | Guard sekolah yang sama untuk semua jalur perubahan, consume approval sekali, audit dan revoke. Count owner aktif efektif tetap ≥1 |
| CMS publish/unpublish dan media revoke | Lock resource/revisi dan guard epoch, commit pointer/tombstone, epoch, audit serta outbox; cek aset sebelum publish |
| CSV | Preview terikat actor/digest/expiry. Commit batch P0 all-or-nothing, validasi ulang field/identitas/izin setelah preview. Constraint menolak konflik concurrent |

Idempotency key di-scope oleh instance, actor terautentikasi, operasi, dan resource/collection; fingerprint input tervalidasi mencakup target/versi atau digest impor. Server claim key dengan uniqueness dan lease. Duplikat sedang diproses dapat menunggu terbatas atau menerima konflik retryable. Payload berbeda dengan key sama ditolak 409. Lease baru memakai fencing agar attempt kedaluwarsa tidak commit. Receipt atomik menyimpan hasil minimum dan status, tanpa token, signed URL atau payload sensitif. Access scope diperiksa ulang pada replay; hasil dicabut tidak disajikan dari receipt. Sesudah respons hilang, ulang key dan fingerprint untuk mengembalikan outcome commit tanpa efek ganda.

Wajib untuk check-in/out, finalize, publish/revisi nilai, submit/reserve/withdraw/convert SPMB, privilege apply, publish/unpublish/archive, media promote/revoke dan commit impor yang dapat diulang. Update biasa memakai semantik HTTP dan version bila relevan. Usulan retensi receipt minimum 48 jam untuk presensi, tujuh hari untuk administrasi. Natural uniqueness dan state machine tetap berlaku setelah expiry. Phase 05 menentukan constraint fisik; Phase 06 mendefinisikan header, expiry dan bentuk error.

### 12.1 Duplikat check-in

```mermaid
sequenceDiagram
  participant A as Client A
  participant B as Client B
  participant S as Attendance
  participant P as PostgreSQL
  par Tindakan pertama
    A->>S: Check-in
  and Tindakan paralel
    B->>S: Check-in peserta dan sesi sama
  end
  S->>P: Guard sesi dan buat satu catatan
  P-->>S: Commit catatan dan receipt
  S-->>A: Receipt dengan waktu asli
  S-->>B: Receipt yang sama atau tunggu terbatas
```

### 12.2 Respons hilang setelah commit

```mermaid
sequenceDiagram
  participant D as Dashboard
  participant S as API
  participant P as PostgreSQL
  D->>S: Command dengan key
  S->>P: Commit mutasi dan receipt
  S--xD: Respons hilang
  D->>S: Retry key dan fingerprint sama
  S->>P: Scope ulang lalu baca receipt
  S-->>D: Outcome asli tanpa commit ulang
```

### 12.3 Perebutan satu kursi

```mermaid
sequenceDiagram
  participant A as Panitia A
  participant B as Panitia B
  participant S as Admissions
  participant P as PostgreSQL
  A->>S: Terima aplikasi pertama
  B->>S: Terima aplikasi berbeda
  S->>P: Lock jalur dan reservasi kursi terakhir
  P-->>S: Commit ACCEPTED dan reserved
  S->>P: Cek ulang kuota setelah lock pertama
  P-->>S: Kapasitas habis
  S-->>A: Diterima
  S-->>B: Konflik kapasitas
```

### 12.4 Konversi atomik

```mermaid
sequenceDiagram
  actor O as Panitia berizin
  participant S as Admissions orchestration
  participant P as PostgreSQL
  O->>S: Konversi calon yang sudah daftar ulang
  S->>P: Guard jalur dan identitas, lalu validasi aplikasi
  alt Identity siap dan kuota reserved
    S->>P: Commit akun, siswa, enrollment, kuota, audit
    P-->>S: ENROLLED dan receipt
    S-->>O: Hasil terotorisasi
  else Prasyarat gagal
    P-->>S: Rollback
    S-->>O: Human review atau konflik
  end
```

### 12.5 Last owner paralel

```mermaid
sequenceDiagram
  participant A as Petugas A
  participant B as Petugas B
  participant S as Access
  participant P as PostgreSQL
  A->>S: Nonaktifkan owner pertama
  B->>S: Turunkan role owner kedua
  S->>P: Lock guard sekolah lalu evaluasi A
  P-->>S: Commit A jika masih ada owner
  S->>P: Lock yang sama lalu evaluasi B dengan data baru
  P-->>S: Tolak jika hasilnya nol owner
  S-->>B: Konflik dan audit penolakan
```

## 13. Media · SEC-004

**Usulan baseline** managed S3-compatible object storage milik sekolah dengan endpoint private atau access policy service-only dan enkripsi at rest/in transit. Tiga boundary bucket/credentials per sekolah dan environment. Approved Public berarti boleh ditayangkan; bucket tetap tertutup dari internet. Managed mengurangi beban operasi dan perlu validasi residensi, support, egress dan backup. Self-hosted S3-compatible layak bila sekolah mampu menjaga disk, upgrade dan availability; filesystem lokal hanya development secara default, dan baru layak di produksi bila ACL, no-exec, root terpisah, backup dan revocation dapat dibuktikan. [Amazon S3 presigned URL semantics](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)

| Boundary | Network, aktor dan credential | Lifecycle, encryption, backup dan revocation |
|---|---|---|
| Quarantine | API ingest write-scoped, worker/scanner read-scoped, tanpa route browser. Scanner terisolasi dari egress arbitrary | RESTRICTED sementara, key acak dan enkripsi. Timeout/error tetap quarantine. Batas retensi; restore tidak menganggap objek clean |
| Private | Gateway API, owner atau petugas bermandat melalui policy. Credential storage read-only dan route privat. Website tak memiliki akses | CONFIDENTIAL/RESTRICTED, encrypted off-site backup. Dokumen akademik/SPMB tidak dipromosikan. Revoke menutup download baru |
| Approved Public | Worker promote, gateway read. Browser menerima URL gateway, origin storage tertutup. Gateway memeriksa state di primary | Aset scan clean/approved, byte versi immutable. Enkripsi, backup, metadata, revoke state dahulu, purge/cleanup sesuai retensi |

Upload dimulai dari authorization dan reservasi kuota total/sebagian. Stream dibatasi ukuran/waktu, validasi ekstensi, nama untuk display, MIME dan signature; key acak generated tanpa path dari client. Tolak executable, HTML aktif dan SVG. Scan pada digest/versi utuh, decode/re-encode gambar dengan pembatasan ukuran hasil decode. Timeout/error tidak dihitung clean. Copy atau put dilakukan sebelum activation DB, dengan object belum terjangkau gateway. Activation memeriksa digest, izin publikasi/klasifikasi, metadata, referensi dan audit. Pekerjaan orphan cleanup menunggu grace dan memastikan tidak ada pending write/ref sah. Replacement memakai asset/version baru, bukan overwrite. Delete fisik asynchronous dengan cek soal histori, retention, dan reference.

Private download menggunakan gateway terautentikasi untuk setiap permintaan/percobaan range baru. Gateway boleh mengambil byte dari signed origin URL internal singkat (usulan 60 detik), dengan no-store, nosniff dan Content-Disposition attachment bersih. URL origin tidak diteruskan ke browser. Jika kelak diberikan signed URL langsung untuk aset yang berisiko lebih rendah, expiry awal 60 detik adalah usulan dan URL/stream yang sudah ada bisa tetap berlaku. Untuk revocation ketat gunakan gateway dan kontrol durasi stream/recheck. Salinan unduhan tidak bisa ditarik. Public media gateway terpisah dari cookies portal, memakai MIME allowlist dan varian gambar terkontrol. Image optimizer tidak boleh memiliki rute yang mengabaikan state revoke. Setelah revoke, hentikan penyajian, invalidasi semua varian, halaman/OG dan baru bersihkan data fisik sesuai policy.

### 13.1 Upload

```mermaid
sequenceDiagram
  actor U as Pengguna berizin
  participant A as API media
  participant Q as Quarantine
  participant W as Worker dan scanner
  U->>A: Upload scoped
  A->>A: Reservasi kuota dan cek tipe awal
  A->>Q: Stream dengan key baru
  A-->>U: Asset pending
  W->>Q: Verifikasi digest dan scan
  alt Scan clean
    W->>A: Klasifikasi, activation dan audit
  else Timeout atau berbahaya
    W->>A: Tetap di quarantine
  end
```

### 13.2 Private download

```mermaid
sequenceDiagram
  actor U as Pengguna portal
  participant G as Gateway
  participant A as Object policy
  participant S as Private storage
  U->>G: Unduh dengan sesi
  G->>A: Cek scope, status scan dan revoke
  alt Sah
    G->>S: Signed fetch yang tidak keluar ke browser
    S-->>G: Byte stream
    G-->>U: Attachment no-store
  else Ditolak
    G-->>U: Error tanpa metadata privat
  end
```

### 13.3 Publikasi media

```mermaid
sequenceDiagram
  actor O as Publisher
  participant A as API
  participant S as Approved public storage
  participant G as Gateway publik
  O->>A: Approve aset clean
  A->>S: Siapkan aset versi baru
  A->>A: Commit status, referensi dan audit
  G->>A: Cek versi aktif dan izin publik
  A-->>G: Izinkan hanya aset approved yang aktif
```

### 13.4 Revocation media

```mermaid
sequenceDiagram
  actor O as Petugas
  participant A as Backend
  participant G as Gateway
  participant W as Worker dan website
  O->>A: Revoke
  A->>A: Commit tombstone dan event
  G->>A: Request baru untuk aset atau varian
  A-->>G: Tidak boleh disajikan
  A-->>W: Event purge
  W-->>A: ACK sesudah bukti purge
```

## 14. Publikasi, cache dan preview · INT-004

Publication pointer, revision/slug, tombstone bila dicabut, epoch monoton per sekolah, audit dan outbox berubah dalam satu transaksi. Worker mengirim event at-least-once dengan event ID, instance/audience, schema version, epoch, jenis, timestamp dan scope/tag allowlist. HMAC mengikat body dan konteks penerima. Timestamp/jendela replay diverifikasi, rotate secret dengan overlap terbatas dan retry menandatangani ulang memakai ID sama. Receipt durable dikelola melalui capability integrasi backend. Versi lama tidak mengembalikan pointer lama; gunakan watermark per scope atau purge scope gabungan bila ada gap. Epoch baru untuk resource berbeda tidak otomatis menutup event lama yang belum dibuktikan.

| Perubahan | Efek invalidation |
|---|---|
| Publish/update, rollback | Snapshot baru dengan epoch maju; rollback menerbitkan revisi baru setelah cek ulang eligibility/media. Purge resource, feed, homepage, SEO dan sitemap terdampak |
| Unpublish/archive | Tombstone segera, purge detail, turunan, list/search, redirect dan sitemap |
| Slug change | Perbarui canonical dan redirect tervalidasi; purge jalur lama dan baru; redirect menghormati status target |
| Navigation/appearance | Purge layout, menu, footer, homepage, logo dan metadata terkait |
| Media replacement/revocation | Ganti pointer jika replacement. Revoke menutup gateway; purge URL, varian, halaman, OG dan katalog yang merujuk |

Lifecycle `CREATED → PENDING → PROCESSING → DELIVERED → ACKNOWLEDGED`, dengan `RETRYING` dan `FAILED`. CREATED tercatat saat transaksi bisnis. PROCESSING memakai lease. DELIVERED hanya bukti event diterima. ACKNOWLEDGED memerlukan bukti purge atau bypass lapis terkelola dan probe menurut scope; on-demand revalidation yang hanya dijadwalkan belum cukup. FAILED memunculkan alert dan retry administratif yang diaudit. Dashboard memperlihatkan status CMS dan sync terpisah. Outbox mengurangi keterlambatan; sumber status boleh tayang tetap primary backend.

**Usulan pilot** dynamic SSR untuk data CMS, metadata/sitemap dinamis, redirect yang dapat dicabut dan route media. Public browser/edge/CDN tidak menyimpan HTML atau signed/media response yang mutable tanpa gate. Cache aplikasi hanya payload berdasarkan instance, query allowlisted, revision dan manifest/locale yang relevan. Setiap request baru meminta head no-store dari primary untuk resource dan dependency vector. Render payload versi yang sama dan cek epoch sebelum output bila halaman menggabungkan resource. Jika state berubah, render ulang sekali dalam deadline atau 503. Untuk konten ketat, jangan mulai streaming sebelum check. Asset gateway memeriksa versi dan status aset/tombstone untuk setiap fetch; optimizer tidak mempunyai jalur bypass. Static shell dan hashed build assets aman untuk cache. ISR final HTML ditunda sampai ada gate edge dan bukti purge. Matikan prefetch dan gunakan navigasi yang benar-benar mengunjungi server untuk konten revocable; observasi browser back/forward pada pengujian. [Next.js self-hosting dan cache](https://nextjs.org/docs/app/guides/self-hosting) · [Next.js revalidation](https://nextjs.org/docs/app/getting-started/revalidating)

Fallback konten biasa maksimum lima menit hanya jika head sehat dan menyatakan revisi cache tetap sah. Ketidakpastian head, kegagalan API atau media menghasilkan 503 aman; tombstone atau absent yang terkonfirmasi menghasilkan 404. Default no stale-if-error pada konten yang dapat dicabut. **Target usulan:** sesudah commit, request dengan pemeriksaan baru tidak mendapat revisi yang dicabut; respons HTML yang sudah lolos check dibatasi residual maksimal dua detik, stream terkelola target maksimal 10 detik dengan cap/recheck/pemutusan jika diperlukan. Verifikasi kelayakan untuk video dan koneksi lambat sebelum mengaktifkan; kalau tidak mampu, batasi delivery dan setujui target. Usulan p95 konfirmasi purge ≤30 detik pada kondisi sehat, alert >60 detik. Browser yang sudah menerima konten, screenshot, indeks eksternal dan cache pihak ketiga tetap risiko residual. Trade-off baseline adalah availability website bergantung pada lookup state; tampilkan pesan layanan statis tanpa konten CMS saat outage. Uji event gagal/terbalik/duplikat, restart, website outage/recovery, 304/cache/optimizer, dan HEAD pada primary.

**Preview** memerlukan izin sesuai resource. Backend menerbitkan opaque token single-use yang ter-hash, scope sekolah/resource/revisi/pemohon/sesi dengan expiry usulan dua menit. Handoff memakai POST ke origin website; bila dipilih mekanisme lain jangan memasukkan rahasia di URL yang tercatat. Website menebus lewat jalur privat dan dapat menerbitkan session preview scoped pendek (usulan lima menit) dengan cookie host-only terpisah. Periksa ulang grant dan sesi yang mengizinkan pada tiap view. Revoke saat user logout atau izin/revisi dicabut. Private academic data tidak masuk DTO preview. No-store, noindex, no-referrer, tanpa cache bersama, admin bearer, log token atau telemetry.

### 14.1 Publish

```mermaid
sequenceDiagram
  actor O as Publisher
  participant A as Backend
  participant P as PostgreSQL
  participant J as Worker
  participant W as Website
  O->>A: Publish revisi berizin
  A->>P: Commit pointer, audit, epoch dan outbox
  A-->>O: PUBLISHED dan sync pending
  J->>W: Event HMAC
  W-->>J: Delivered
  W->>W: Purge dan probe
  W-->>J: Bukti epoch dan cakupan purge
  J->>P: ACKNOWLEDGED
```

### 14.2 Preview

```mermaid
sequenceDiagram
  actor U as Editor
  participant D as Dashboard
  participant A as Backend
  participant W as Website
  U->>D: Preview
  D->>A: Minta grant resource dan revisi
  A-->>D: Token scoped single-use
  D->>W: Handoff tanpa bearer admin
  W->>A: Redeem via jalur privat
  A-->>W: Preview DTO scoped
  W-->>U: Halaman no-store dan noindex
```

### 14.3 Unpublish

```mermaid
sequenceDiagram
  actor O as Publisher
  actor V as Pengunjung
  participant A as Backend
  participant W as Website
  O->>A: Tarik publikasi
  A->>A: Commit tombstone dan outbox
  V->>W: Buka halaman lama
  W->>A: Periksa head di primary
  A-->>W: Dicabut
  W-->>V: 404 tanpa payload lama
  A-->>W: Invalidation asynchronous
```

### 14.4 Failed revalidation

```mermaid
sequenceDiagram
  participant J as Worker
  participant W as Website
  participant A as Head di backend
  actor V as Pengunjung
  J->>W: Event yang sah
  W--xJ: Bukti purge tidak diterima
  J->>J: Retry dan alert status tertunda
  V->>W: Request baru
  W->>A: Validasi head
  alt Revisi cocok dan sah
    A-->>W: Versi current
    W-->>V: Payload yang diizinkan
  else Tidak pasti atau dicabut
    W-->>V: 503 jika gagal atau 404 jika dicabut
  end
  J->>W: Retry dengan ID sama
```

## 15. API architecture

Backend memiliki OpenAPI 3.1 kanonis, REST `/api/v1`, stable operationId dan capability groups auth/sessions, accounts/RBAC, academic, presensi, grading, reporting, admissions, administrative CMS, appearance, private media, audit, public content dan internal integration. Endpoint internal tidak diekspos edge. Resource plural, GET read-only, POST create/transition, PATCH field yang diizinkan dan precondition, DELETE mengikuti lifecycle. DTO admin, self dan public eksplisit; raw Prisma tidak keluar. OpenAPI final dan permission per operasi Phase 06.

- Input schema strict, pagination default 20 maksimum 100 dengan stable tie-breaker. Filter, sort, search, proyeksi field serta batas range per resource terdokumentasi. Ekspor scoped mengikuti query dan izin terpisah. Bulk CSV siswa all-or-nothing, batas batch dan konflik bertipe; upload streaming dan scan async, download via gateway. Tetapkan grade bulk outcome per operasi pada Phase 06.
- Timestamp ISO 8601 UTC/offset eksplisit, local date mengikuti timezone IANA sekolah. Date range ditetapkan setengah terbuka. Desimal **usulan** string presisi, UI memakai nilai backend; input enum strict, consumer menyediakan fallback aman untuk unknown output tanpa mengubah izin.
- Envelope data/meta dan error/meta dengan Request ID, 400 format, 401 auth, 403 deny, 404 absent/disclosure policy, 409 conflict, 422 business invalid, 429 throttling, 500 sanitized, 503 deps unavailable. Retry sesuai §12, bukan default semua mutation. Response sensitif no-store. OpenAPI/Swagger internal production disable atau auth/network restricted, contoh sintetis, Try it out dibatasi.
- Artefak contract berversi/digest dipin di consumer. Usulkan type generation dengan generator dipin, CI memeriksa runtime drift dan kompatibilitas. SemVer, API major dan jendela deprecation lihat §22.

## 16. Background jobs

**Usulan PostgreSQL-backed jobs/outbox** dan satu worker pilot dari codebase sama. Claim dengan row lock/skip-locked atau conditional lease, commit claim cepat, I/O di luar transaksi. Simpan state, deadline, attempt, owner lease, referensi minimal dan outcome teredaksi. Gunakan fencing, timeout, exponential backoff+jitter, max attempt dan failed queue; replay operator scoped dan audit. Lease expiry mengatasi crash. Dedupe efek per event/objek, ukuran payload kecil dan tanpa secrets/PII. Pool worker terpisah, slot scanning/upload dan laporan terbatas, revalidation diprioritaskan dan worker cleanup di luar puncak. Pantau lag, umur job dan saturasi. Redis atau broker baru dievaluasi bila polling/DB contention terbukti mengganggu core; keduanya menambah operasi, recovery dan tetap memerlukan outbox untuk commit domain. [PostgreSQL SELECT dan locking clause](https://www.postgresql.org/docs/current/sql-select.html)

P0 mencakup scanning, revalidation, pengiriman pesan akun bila kanal email dipilih, expiry kuota, cleanup media/session/idempotency, maintenance dan monitoring. Import CSV siswa P0 bounded preview/commit; kerja import/export berukuran besar dapat dijadwalkan di P1. Backup job memakai admin credential terpisah. Worker tidak menerima traffic internet.

## 17. Security dan privacy baseline

| Layer | Kontrol |
|---|---|
| Aplikasi | Schema strict dan safe Prisma/parameterisasi, scoped query per objek dan field, mass assignment ditolak, CSP/headers, CSRF/Origin, rate/size limits, secure errors. Structured content, output encoding, generated storage key dan SSRF/redirect exact origin plus egress boundary |
| DB | Network privat, TLS sesuai topologi, runtime no-DDL, akun migrasi terpisah, backup terenkripsi, query timeout/pool cap, audit append-only dengan akses terbatas dan uji integritas |
| Infrastruktur | HTTPS, trust proxy terbatas, firewall, SSH key/VPN atau IP terbatas, secrets runtime, non-root dan read-only bila cocok, tanpa Docker socket di container, dependency/secret scans, proteksi branch/CI dan integrity artefak |
| Defacement dan SEO spam | MFA registrar/hosting/Git/CI, alert DNS dan perubahan deployment, audit publish/DB, monitor hasil render, metadata, sitemap, redirect, link mencurigakan dan digest artefak. Eskalasi sekolah, isolasi, preservasi bukti, revoke/rotate, recover versi tepercaya, purge dan verifikasi publik sampai origin. Detail Phase 07 |

| Kelas | Contoh dan pengendalian |
|---|---|
| PUBLIC | Profil institusi dan guru disetujui serta approved media. Projection explicit, cache hanya setelah status valid. Purge saat revoke |
| INTERNAL | Konfigurasi, jadwal, workflow operasional. Scope per tujuan, no-store privat, monitoring hanya agregat |
| CONFIDENTIAL | Siswa/wali, nilai, presensi, HR dan audit teredaksi. Self/assignment atau mandat, DTO minimum, no shared cache, ekspor audited, backup terenkripsi |
| RESTRICTED | Dokumen SPMB, kesehatan, identifier sensitif, kredensial, ekspor sensitif dan backup. Gateway privat, akses minimum, log hanya referensi teredaksi, retensi/deletion dan restore terkendali |

Gunakan fixture sintetis. PII siswa tidak dikirim ke external analytics tanpa dasar terverifikasi. Consent, lawful processing, retensi, hak subjek serta transfer lintas negara perlu validasi sekolah/pihak berkompeten. Detail compliance dan threat model belum dinilai. B §§8, 10, 12. [OWASP ASVS](https://asvs.owasp.org/)

## 18. Deployment per sekolah

```mermaid
flowchart TB
  DNS["Domain dan DNS milik sekolah"]
  subgraph VPS["VPS pilot · satu failure domain"]
    EDGE["Reverse proxy · dua host TLS"]
    STATIC["SPA build statis"]
    NEXT["Next.js Node runtime"]
    API["Express Node runtime"]
    WORK["Worker dan scanner terisolasi"]
    PG[("PostgreSQL privat dengan SSD")]
  end
  OBJ[("Managed object storage · per sekolah")]
  BACK["Backup off-site · akun sekolah terpisah"]
  MON["Monitoring milik sekolah dan probe luar"]
  DNS --> EDGE
  EDGE -->|portal sekolah| STATIC
  EDGE -->|portal sekolah API v1| API
  EDGE -->|website sekolah| NEXT
  NEXT -->|Jalur privat dan allowlist| API
  API --> PG
  WORK --> PG
  WORK -->|Signed revalidation| NEXT
  API --> OBJ
  WORK --> OBJ
  PG --> BACK
  OBJ --> BACK
  EDGE --> MON
  WORK --> MON
```

Contoh host `sekolah.sch.id` dan `portal.sekolah.sch.id`. Administrator sekolah menguasai DNS, registrar, certificate renewal, firewall dan monitoring. Edge 443/HTTP redirect, SSH via jaringan manajemen terbatas, DB/worker/origin storage tanpa inbound publik. SPA index no-cache untuk update, hashed static long-cache. Portal mem-proxy kelompok API browser yang diizinkan pada origin yang sama. Tidak perlu hostname API public terpisah pada pilot. Next.js mengakses capability publik dari private route dengan service identity atau allowlist network yang diverifikasi; preview integration terpisah dari layanan admin. Batasi origin bypass dan overexposure router internal dengan identity/path guard di edge dan backend. Gunakan TLS pada jalur lintas host/network, DB managed dengan private connection jika dipilih. Database tidak dipakai frontend untuk availability fallback.

| Topologi/teknologi | Evaluasi dan keputusan usulan |
|---|---|
| Single VPS semua lokal | Biaya operasional awal sederhana, VM menjadi failure domain untuk API/DB/disk. Memerlukan off-site backup dan perawatan storage |
| VPS + managed object storage | **Usulan pilot**, proxy, SPA, Next, Express, PostgreSQL dan worker pada satu VPS, object storage dan backup off-site di akun sekolah. Mengurangi ketergantungan disk media lokal. Availability tetap tergantung VPS/DB |
| VPS + managed PostgreSQL | Mengurangi kerja backup/PITR dan memisahkan resource DB bila provider mendukung. Tambahan biaya, network latency, IAM dan review privasi. Pertimbangkan saat restore/DB contention terukur |
| Multi-server | Scale frontend/API dan pisahkan workers/reports; memerlukan coordination, observability, pool cap, load balancing dan validasi purge semua instance. Tetap target opsional berdasarkan pengukuran |
| Caddy vs Nginx | **Caddy usulan** untuk TLS renewal dan konfigurasi kecil. Nginx cocok jika tim sudah mengelola TLS/proxy policy; validasi limits, headers dan akses internal pada keduanya. [Caddy Automatic HTTPS](https://caddyserver.com/docs/automatic-https) · [Nginx proxy](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) |
| Docker Compose vs service manager | **Compose usulan** untuk reproduksi single-host dengan digest, resource limits, volume dan network terpisah. Native services menjadi alternatif bila tim sudah mampu patch dan verifikasi. Compose satu host bukan HA; Kubernetes tidak menjadi syarat MVP. [Compose production](https://docs.docker.com/compose/how-tos/production/) |

### Environment dan ownership

Development memakai layanan lokal atau disposable dengan fixture sintetis. Testing memakai DB/infrastruktur sementara dan credentials terpisah. Staging deploy artefak kandidat dengan synthetic data, noindex dan akses terbatas. Production hanya instance sekolah, backup terenkripsi dan network yang terpisah; backup production tidak dimuat ke dev/test. Backend memiliki schema config runtime (DB, auth key handle, storage, worker, allowed hosts), dashboard mempertahankan config publik same-origin yang boleh masuk build, website memakai origin server-only, canonical, manifest dan integration secrets. Sekolah memiliki value dan secret store. Startup memvalidasi tipe/constraint dan dependency kritis; readiness gagal jika config wajib hilang, manifest mismatch atau migration incompatible. Jangan log value rahasia. Tidak ada Dockerfile, Compose, .env atau rilis aktual dalam tahap ini.

## 19. Performance dan kapasitas · NFR-001

Target PRD 1.1: 2.000 siswa, 200 guru/staf, 200 pengguna serentak, API read p95 <500 ms, write p95 <800 ms; upload dan ekspor panjang diukur terpisah. Target availability 99,5% bulanan, RPO ≤24 jam, RTO ≤4 jam. Website Lighthouse Mobile ≥90, LCP ≤2,5 detik, INP ≤200 ms, CLS ≤0,1; CWV p75, WCAG 2.2 AA. Dashboard <3 detik initial usable view pada profil pilot plus WCAG 2.2 AA. B §9, D §10, W §§8, 10.

**Asumsi beban uji awal**, bukan data aktual: dataset sintetis 3 tahun dengan 6 semester, 2.000 siswa aktif/200 staf, distribusi rombel dan histori import/mutasi, status SPMB dan CMS. Steady 25 read/s dan 10 write/s, burst 200 klien check-in pada 10 detik dengan retry; ulang untuk presensi mapel, lalu tambah 100 login/menit, 10 input nilai/s termasuk bulk kecil dan 5 baca laporan/s dalam interval uji. Uji 1 commit CSV bounded, 2 ekspor sedang, 4 upload 10 MiB dan scanning bersamaan. Uji SPMB dekat deadline termasuk reservasi satu kursi dan pendaftaran paralel. Uji website 10 halaman/s, asset cache dingin/hangat, update dan purge, ditambah 20 detik API outage serta recovery. Angka ini merupakan target workload builder yang disesuaikan dengan pilot; tidak menyamakan 200 sesi dengan 200 request/s.

| Profil awal per sekolah | CPU/RAM/SSD dan layout usulan | Titik evaluasi |
|---|---|---|
| Development | 2 vCPU, 4–8 GiB, SSD 30–50 GB; service disposable tanpa data production | Build/test fungsional dan profil memori |
| Pilot/small | 4 vCPU, 16 GiB, SSD 100–150 GB untuk DB, build/runtime dan log; media managed terpisah | Scanner dan SSR diuji bersama DB, disk/IOPS, bandwidth burst dan kemampuan restore |
| Medium | 8 vCPU, 16–32 GiB, SSD 200–300 GB atau DB managed privat; worker terpisah jika contention | Pilih vertical/worker separation setelah ukur queue dan p95 |
| Larger | Aplikasi 8–16 vCPU total, RAM 32 GiB+; ukur DB terpisah awal 4–8 vCPU/16–32 GiB dan volume SSD 250–500 GB sebagai titik benchmark | Multi-replica hanya dengan koordinasi auth/cache dan pool budgets; ukuran akhir berdasarkan storage/backup/IOPS |

Angka kapasitas bukan benchmark atau jaminan concurrency. Usulan awal pool API 12, worker 4, dan cadangan admin/migrasi/backup 8 koneksi, dengan headroom DB dan timeouts diukur. Mulai satu slot scanning, satu slot revalidation terpisah, satu slot maintenance/report, scale setelah ukur. Set body limit per route, streaming upload, queue cap, budget query, throttling per IP+actor dan response timeout per route. Indeks konseptual mengikuti access pattern berupa scope/period/assignment/status dan sort key; Phase 05 memilih indeks fisik setelah EXPLAIN/dataset. Paginasi dan projections mengurangi query work. Agregasi server terukur; rekap berat dibatasi dan tidak berbagi slot presensi. Gunakan varian gambar berbatas, lazy load dan font lokal, dan rotasi log.

Hitung kapasitas media dari jumlah file × ukuran rata-rata × turunan/versi/retensi; contoh 2.000 × 5 × 2 MiB ≈19,5 GiB sebelum turunan/backup. Ukur I/O DB dan backup terpisah; sebagai ilustrasi 10 page/s × 250 KiB ≈20 Mbit/s sebelum upload/overhead. Cadangkan ruang untuk WAL, index build, upgrade dan staging restore. Biaya operasional mencakup compute, SSD/IOPS, storage/egress, backup/retensi, monitoring, domain, kanal email dan waktu admin. Tidak ada estimasi harga sebelum sekolah/provider dipilih.

**Validation plan.** Ukur per endpoint dan campuran beban (steady 15 menit, burst berulang, soak 1–2 jam sebagai usulan), p50/95/99, throughput, error, pool wait, query time, CPU/RAM/IOPS, scanner queue lag, worker lease reclaims, drift sync, bandwidth. Jalankan profil tanpa dan dengan jobs/backup, warm/cold cache, failure injection dan restore drill. Latensi API dihitung dari edge sampai response selesai; upload/ekspor diukur mandiri. Gunakan perangkat mobile dan jaringan yang disepakati untuk Lighthouse/CWV/aksesibilitas. Jika p95/queue atau resource melewati guard secara berulang, diagnosis query/pool dahulu lalu scale worker, DB atau SSR sesuai pelaku bottleneck. Single VPS memerlukan SLI dan alert, tanpa klaim availability yang sudah tercapai.

## 20. Observability dan reliability

| Surface | Sinyal dan pemilik |
|---|---|
| API/proxy | Request ID tepercaya/generate, status/latensi per operationId, ukuran, retry/rate limit, saturation. Liveness cek proses; readiness cek schema/DB, manifest dan dependencies kritis. Status minimal publik, detail internal |
| DB | Pool wait, koneksi aktif, query lambat sanitized, locks/deadlocks, storage/WAL, backup lag. Alerta ops sekolah |
| Worker/storage | Queue age per jenis, lease/retry/failure, scan timeout/quarantine size, object usage, private access denied, outbox lag dan delivery vs ACK. Alerta operator dan ops |
| Website | 404 vs 503, head latency, stale deny, purge deadline, Lighthouse/probes, rendered-content drift, DNS/TLS, SEO/link integrity. Penerima alert publikasi dan keamanan jelas |
| Backup | Jadwal, umur backup terakhir verified, copy integrity, hasil restore drill, RPO/RTO actual. Ops sekolah menindaklanjuti kegagalan |

Application logs bersifat diagnostik dan terstruktur; audit append-only mencatat actor/resource/action/outcome yang boleh diaudit; security events adalah sinyal terklasifikasi untuk eskalasi (replay, privilege, publish abnormal, DNS/edge drift). Korelasikan event ID/request ID tanpa merekam token, password, secrets, TOTP/recovery codes, private URL, query sensitif atau dokumen. Edge/telemetry menggunakan allowlisted fields dan redaksi default. Metrics berlabel cardinality rendah tanpa user ID. Storage log/rotation/retensi ditentukan sekolah, hak baca/audit terpisah, sink error tracking eksternal hanya setelah evaluasi privasi. SLI usulan memakai probe rute publik dan API core serta persentase request berhasil sepanjang bulan; tentukan window, pengecualian maintenance dan kanal on-call sebelum pilot. Health scanner yang gagal menahan media, mengirim alert dan menghindari menurunkan semua transaksi akademik. Monitoring dan backup berjalan dari akun sekolah.

## 21. Backup dan disaster recovery

Backup terenkripsi off-site harian dengan kredensial terpisah dan integrity manifest. Simpan PostgreSQL, private/approved media, config sekolah, manifest template, deployment metadata/digests, recovery material melalui escrow yang dikuasai sekolah dan dipisahkan dari data biasa. Karantina tidak dipulihkan sebagai clean. Untuk DB-media consistency, ambil point/snapshot DB dan manifest object ID/version/digest yang direferensikan, salin/verifikasi object immutable yang persis terkait, dan tahan cleanup saat snapshot membutuhkan versi tersebut. Backup baru berstatus verified bila media yang wajib ada, metadata dan DB bisa dibuka/diuji. Retensi backup final menunggu kebijakan dan validasi hukum; lindungi bucket off-site dari penghapusan akun runtime dan uji akses sekolah.

Restore pada jaringan terisolasi: pilih backup verified dan release yang kompatibel, buka escrow, pulihkan DB dan aset berdasarkan manifest, verifikasi integritas dan migration version, rekonsiliasi deletion/revoke dan status publish dari catatan insiden yang terpercaya, invalidate sesi lama, rotasi secrets jika kompromi, purge cache, uji authorization dan smoke, lalu buka traffic. Jangan memulihkan akses developer yang dicabut tanpa mandat baru. Ketika kompromi, bedakan backup terbaik dan backup tepercaya, preserve bukti di lokasi terpisah. RPO 24 jam berarti perubahan sejak backup terakhir dapat hilang sampai 24 jam pada target; uji interval aktual dan usulkan WAL/PITR atau snapshot lebih sering saat presensi/penilaian/SPMB kritis. Usulan drill sebelum pilot, berkala per kuartal dan setelah perubahan pemulihan. Ukur waktu deteksi/isolasi, restore data/media, verifikasi dan cutover terhadap RTO ≤4 jam; tes dari akun sekolah setelah kredensial developer dicabut.

## 22. Release dan distribusi · OPS-001

Independent SemVer backend/dashboard/template. Bedakan API major, contract artefact version, schema manifest version/template version, dan migration state. Usulan matriks yang disimpan sekolah:

| Bukti kombinasi | Gate yang dicek |
|---|---|
| Backend image/digest dan API major + contract digest | Operation/DTO compatibility dan runtime hardening |
| Dashboard build/digest + consumer contract | Pair dengan backend yang terpasang dan rollback yang didukung |
| Template image/digest + manifest schema/digest | API major cocok, manifest deployment sama pada backend/website, smoke preview/publish/revoke |
| Migration state sebelum/sesudah dan jalur backout | App lama masih bisa jalan atau restore telah diuji |
| Backup ID, namespace sekolah, owner dan tanggal | Data/media/config/secrets/domain/appearance tetap tersedia |

Usulan dukung kombinasi current dan satu release sebelumnya yang diverifikasi, dengan jendela deprecation 90 hari untuk kontrak yang kompatibel selama sekolah memiliki jalur upgrade. Patch security didistribusikan sebagai image/artefak immutable terverifikasi dari registry atau mirror sekolah; offline bundle alternatif saat registry tidak dapat diakses. Pakai release notes, SBOM/integrity evidence, dan record kompatibilitas. Jika patch kritis perlu mempercepat jadwal, informasikan sekolah dan uji transisi prioritas. Tidak ada license server atau pusat developer yang diperlukan aplikasi.

Preflight mengecek versi/digest, environment, permissions, migration plan, kapasitas, driver scanner/storage, manifests dan backup restore point. Upgrade bertahap dengan expand/contract, backup sebelum migrasi, smoke test dan monitoring setelah switch. Kembalikan versi aplikasi hanya jika schema kompatibel. Destructive migration memerlukan explicit plan dan restore yang terverifikasi, termasuk kehilangan write pascabackup yang direkonsiliasi. Handover menyertakan domain/TLS, config, artefak, escrow, dokumentasi, kunci admin sekolah, runbook dan prosedur revokasi developer. Rollback mempertahankan identitas, media, konfigurasi, domain, appearance dan konten sekolah sejauh kompatibilitas tersertifikasi.

## 23. Testing architecture

Unit menguji policy/domain invariant dan transform DTO. Service test menguji transisi dengan dependency terkontrol. Repository integration pada PostgreSQL nyata menguji constraint, locking dan authorization-aware queries. API integration menguji route/middleware/error envelope. CI contract drift menguji canonical OpenAPI dan dua consumer; E2E menguji role, UI/browser, website dan event. Security tests di staging berizin dengan fixture sintetis, ditambah concurrency, idempotency, load, observability, accessibility (axe dan manual), smoke deployment, restore dan rollback. Phase 04 mendokumentasikan skenario, tanpa menjalankan test aplikasi atau menulis test code.

| ID PRD | Tingkat utama | Asersi |
|---|---|---|
| BE-AC-01 | Service + PostgreSQL concurrency | Satu owner tidak dapat diturunkan |
| BE-AC-02 | Service + API authz | Exact change, expiry, self-approval, sekali eksekusi |
| BE-AC-03 | API + browser E2E | JWT expiry, rotasi paralel, MFA, revoke/replay |
| BE-AC-04 | Repository/API authorization | Self/assignment dan field-level bulk |
| BE-AC-05 | Service + PostgreSQL | Enrollment/assignment historis dan hak baru |
| BE-AC-06 | Service + API | Close/reopen dan scope |
| BE-AC-07 | PostgreSQL concurrency + API fault | Duplicate check-in dan respons hilang |
| BE-AC-08 | Unit + API | Jadwal, libur, zona waktu dan denominator |
| BE-AC-09 | Service + API | Check-in/out dan independensi approve |
| BE-AC-10 | Service + DB + API | Snapshots, scope dan bobot |
| BE-AC-11 | PostgreSQL concurrency + API | Kuota serta konversi unik |
| BE-AC-12 | API + storage integration | Karantina fail-closed dan download scoped |
| BE-AC-13 | API authz + render E2E | Izin publish, konten berbahaya ditahan |
| BE-AC-14 | PostgreSQL/API + unit | All-or-nothing CSV dan ekspor aman |
| BE-AC-15 | Event integration + website E2E | Purge, out-of-order dan outage |
| BE-AC-16 | Deployment + DR | Compatibility, restore dan rollback |
| BE-AC-17 | Drill operasi + security | Handover, revoke dan defacement |
| BE-AC-18 | PostgreSQL concurrency | Dua owner, paling banyak satu aksi berhasil |
| DB-AC-01 | Browser multi-tab E2E | Single-flight, cleanup, revoke |
| DB-AC-02 | Dashboard consumer + E2E | Approval target/permission, status resmi |
| DB-AC-03 | Dashboard E2E + API authz | Direct URL, field dan cache isolation |
| DB-AC-04 | Browser E2E + fault injection | Satu receipt, retry dan libur |
| DB-AC-05 | Dashboard consumer + E2E | Check-out dan reject self-approval |
| DB-AC-06 | Dashboard consumer + E2E | Histori dan versi terbit |
| DB-AC-07 | Form + contract + E2E | Batch commit dan ekspor scoped |
| DB-AC-08 | Dashboard E2E + API | Kuota, konversi, berkas privat |
| DB-AC-09 | E2E lintas proyek | Preview, izin, update tanpa redeploy |
| DB-AC-10 | Component + consumer | Warna/aset invalid dan ID read-only |
| DB-AC-11 | Consumer + E2E | CMS status terpisah dari sync |
| DB-AC-12 | Dashboard fault E2E | 503, 409 dan form/data cleanup |
| WEB-AC-01 | Mobile/browser E2E + a11y | Route inti, CTA resmi dan states |
| WEB-AC-02 | Consumer contract + deployment | Kompatibilitas template pertama |
| WEB-AC-03 | API + website E2E | Token expired/scope, preview no-store, publish |
| WEB-AC-04 | Renderer unit + a11y | Kontras fallback, aset invalid |
| WEB-AC-05 | SEO/route E2E | Canonical, slug, redirect, sitemap |
| WEB-AC-06 | Media/cache E2E | Revocation varian, retry dan status |
| WEB-AC-07 | Fault integration + E2E | 404/503 dan safe fallback |
| WEB-AC-08 | Security integration + E2E | Sanitasi, origin, replay event |
| WEB-AC-09 | Public DTO/media contract | Tidak ada data akademik privat |
| WEB-AC-10 | Monitoring/drill | Alert, bukti, pemulihan dan purge |

Release gate sama dengan PRD: zero unresolved Critical dan High security findings yang telah diverifikasi; P0, authorization dan privacy boundary tests lulus; backup/restore, deployment/rollback dan hardening terverifikasi; dokumentasi keamanan dan runbook tersedia; kewajiban privasi yang berlaku terverifikasi. Bukti per kombinasi versi milik sekolah.

## 24. Architecture Decision Records

`ACCEPTED_BASELINE` meneruskan keputusan yang sudah ada dalam PRD/instruksi. Detail baru pada ADR tersebut tetap usulan jika ditandai. `PROPOSED` adalah rekomendasi teknis, `REQUIRES_APPROVAL` membutuhkan keputusan sebelum diadopsi. Phase 04 belum mengesahkan provider atau library baru.

| ID · title · status | Context, requirement, finding | Options considered | Decision and reason | Positive / negative consequences | Risk and validation plan | Dependencies and remaining decisions |
|---|---|---|---|---|---|---|
| ADR-001 · Single-tenant and Polyrepo · ACCEPTED_BASELINE | Distribusi per sekolah; B §§1–2, W §11; OPS-002 | Instance dan repo independen; shared runtime di luar batas | Satu instance/stack data per sekolah dan build independen sesuai ownership | Isolasi dan handover / overhead upgrade banyak sekolah | Uji pencabutan developer dan upgrade dua fixture sekolah | Kontrak, domain dan aset milik sekolah |
| ADR-002 · Modular Monolith · ACCEPTED_BASELINE | Scope P0 transaksional; B §§2, 5–6, 9; DATA-003 | Monolith modular, microservices, distributed workflows | Satu backend + worker satu codebase, karena invariant lintas domain dapat commit bersama | Deploy sederhana / satu failure domain | Uji transaksi & mixed load sebelum scale-out | Worker/pool dan topology pilot |
| ADR-003 · Feature-based dan Layered Architecture · ACCEPTED_BASELINE | Scope dan testability; B §§2–3; INT-001, SEC-002 | Explicit ports/composition, generic CRUD, DI framework | Feature memiliki repo/policy sendiri dan interface aplikasi; DI dengan composition root | Ownership dapat dilacak / adapter per boundary | Guard arsitektur dependency DAG dan repository integration | Naming konkret dan layout repo saat implementasi |
| ADR-004 · Authentication and Session · ACCEPTED_BASELINE | DEC-02 dan B §8.1, D §9; SEC-001 | Same-origin vs cross-origin; refresh serial vs grace; RS256 vs EdDSA | Pertahankan JWT 15 menit, family tujuh hari, opaque rotate, TOTP. Koordinasi cross-tab, verifikasi akun/sesi live, RS256 CD-013 dan bounded collision CD-012 setelah binding terbukti | Revoke cepat / lookup per request, re-login bila cookie tertinggal | Uji duplicate refresh/lost response, replay dan revoke | Review race, window, cookie dan key rotation Phase 07 |
| ADR-005 · Authorization and Scoped Access · ACCEPTED_BASELINE | DEC-03, B §3; RBAC-001/002 | Pure roles vs permission+scope; guard owner vs broad serializable | Permission per aksi dengan object/field scope; approval exact change. Usulan satu owner guard | Least privilege / rule dan query lebih eksplisit | Uji scope negatif, dua active owner dan approval race | Guard/constraint fisik, matrix operasi |
| ADR-006 · Historical Academic Data · ACCEPTED_BASELINE | DEC-01/04/05 dan B §§5–6; DATA-001 | Overwrite, snapshot semua entitas, relasi efektif+snapshot terbit | Relasi efektif, policy berversi dan immutable published snapshot | Rekap dapat direproduksi / histori menambah ukuran data | Uji pindah kelas, ganti guru, semester tertutup | ERD fisik, kebijakan retensi, konversi komponen |
| ADR-007 · Transactions and Idempotency · PROPOSED | PRD B §7 dan DEC-09; DATA-003 | Global serializable, per-aggregate lock, version + natural constraints | Read Committed, guard/lock sempit, version, retry terbatas, receipt atomik | Retry aman / lock contention dan penyimpanan receipt | Uji lost response dan duplicate, competing reservations | TTL key, order lock dan constraint Phase 05/06 |
| ADR-008 · Media Storage Boundaries · PROPOSED | DEC-07/08, B §8.2, W §7; SEC-004 | S3 managed, self-hosted, filesystem; direct link vs gateway | Tiga boundary dan controlled delivery; usulan S3 managed serta gateway untuk file privat/revocable | Revocation terkendali / traffic gateway dan provider review | Test scan outage, negative auth, origin/optimizer bypass | Provider, scanner, retention dan revocation SLO |
| ADR-009 · Publication and Cache Revocation · PROPOSED | B §§5.6, 7, W §§6–7; INT-004 | Static/ISR, cache biasa, dynamic SSR dengan head gate | Transactional outbox, epoch lookup primary, payload cache berversi dan fail-safe. SSR menghindari stale HTML bypass | Konsistensi publikasi / latency dan availability bergantung head | Uji delayed/old event, media revocation dan failure injection | Target in-flight/purge, browser dan agreement scoped |
| ADR-010 · Contract-First OpenAPI · ACCEPTED_BASELINE | DEC-09, B §7; INT-001/003, MVP-001 | Source import, code-first, canonical OpenAPI | Backend memelihara artefak OpenAPI, consumer pin digest dengan contract CI | Polyrepo mandiri / review compatibility lintas tim | Drift tests dan backward-compatible smoke | Generator, error/DTO final Phase 06 |
| ADR-011 · Background Jobs · PROPOSED | B §§5.6, 6, 9; INT-004, SEC-006 | Postgres queue, Redis, broker | DB-backed worker/outbox agar durable dengan sedikit layanan | Operasi sederhana / polling dan contention DB | Campur login/upload/export dan crash recovery | Slot, lease, capacity trigger Redis |
| ADR-012 · Deployment Topology · APPROVED_WITH_CONDITIONS | B §8.4 dan W §11; OPS-001/002, NFR-001 | Single VPS, managed DB/storage, multi-server | Baseline CD-026, provider dan kapasitas produksi menunggu pilot | Setup kecil / failure domain VM | Probe TLS, hardening, load/DR pilot | Provider, region, budget, host dan tooling |
| ADR-013 · Versioning and Distribution · PROPOSED | DEC-09/10, W §11; OPS-001 | Coordinated releases, pinned compatibility matrix | Independent SemVer dan pinned artifacts, usulan current+prior dan deprecation 90 hari | Upgrade fleksibel / kombinasi perlu tests | Upgrade/rollback fixture, migration validation | Durasi dukungan dan delivery security patch |
| ADR-014 · Observability · PROPOSED | B §§8.4–9; SEC-005/007, NFR-002 | Hosted central, school-controlled local/export | Logs/metrics/alert milik sekolah, kanal eksternal hanya terverifikasi | Kemandirian dan redaksi / sekolah memegang on-call | Uji alert defacement, queue lag dan redaksi | Retention, collector dan owner per alert |
| ADR-015 · Backup/DR · PROPOSED | B §§8.4, 9–10; OPS-002, NFR-002 | Daily off-site, lebih sering/PITR, local-only | Daily verified off-site DB/media/metadata, evaluasi PITR untuk periode kritis | Pemulihan mandiri / storage, keys dan drill | Uji integrity/consistency, deletion dan waktu pulih | Retention, escrow dan frekuensi akhir |
| ADR-016 · Supporting Library Selection · APPROVED_WITH_CONDITIONS | D §2, W §§3, 8, B §2; NFR-001/002 | Mantine vs headless, TanStack Query vs manual, React Router vs alternatif, fetch/XHR vs Axios, Zod vs validator kontrak, RHF vs Mantine Form | Baseline CD-023–025 termasuk Axios, Zod, Tailwind dan Lucide. Pin versi setelah verifikasi | Kecepatan MVP / lock-in, bundle dan risiko dependency | Spike mobile/a11y/presensi dan contract drift | Evaluasi lisensi, versi, aksesibilitas dan LTS |

## 25. Resolusi finding arsitektur

Status di bawah membedakan rancangan dari bukti implementasi.

| ID · requirement PRD | Decision dan architecture control | Risiko tersisa | Implementasi yang diperlukan | Verifikasi yang diperlukan | Status |
|---|---|---|---|---|---|
| DATA-003 · retry/concurrency B §7 | ADR-007, scoped key/fingerprint/receipt dan short targeted locks transaksi | Contention/idempotency lease dan error mapping | Guard, receipts, retries dan repositori scoped | Race check-in, kuota, konversi, owner dan lost response | RESOLVED_IN_ARCHITECTURE; constraint Phase 05, wire Phase 06 |
| INT-004 · scoped preview dan revalidation B §§5.6, 7; W §7 | ADR-009, outbox, epoch gate primary, ACK purge, no-store dan fail-safe 503 | Respons in-flight, browser cache, dependency pada availability backend | Head version gate, tombstone, preview revoke, event/ack consumer dan media purge | Out-of-order, failed event, API/website outage, purge SLO | RESOLVED_IN_ARCHITECTURE; target dan topologi perlu validasi |
| SEC-001 · sessions B §8.1; D §9 | ADR-004, binding, atomic rotation, bounded collision, live auth version, cookie/CSRF | Browser tak mendukung koordinasi, lost cookie, pencurian kedua artefak | Auth/refresh/state probe, revoke, Web Locks dan CSRF integration | Multi-tab, lost response, replay, privilege revoked sebelum JWT expire | RESOLVED_IN_ARCHITECTURE; crypto/browser policy detail Phase 07 |
| SEC-004 · media B §8.2; W §7 | ADR-008, quarantine/private/approved, fail-closed, gateway berstatus primary | In-flight stream dan URL yang sudah terbit; pilihan provider dan latensi | Storage policy terpisah, scanner, signed internal fetch, revocation asset/varian | Scanner outage, object auth, optimizer bypass, measured residual | PARTIALLY_RESOLVED; desain boundary tersedia, provider dan target stream perlu approval/spike |
| NFR-001 · target B §9; D §10; W §§8, 10 | ADR-002/011/012, workload dan profil kapasitas awal, pool/worker isolation | Trafik dan hosting pilot belum diukur | Test harness sintetis, instrumentation dan budgets | Mixed load, CWV, 503, queue/share dan capacity limits | RESOLVED_IN_ARCHITECTURE; PENDING_VERIFICATION |
| OPS-001 · distribusi B §§7, 9, 12; W §11 | ADR-013, release tuple/matrix, artefak verifiable, upgrade/backout dan handover | Window support dan registry/mirror belum disepakati | Compatibility CI, backups dan reproducible release artifacts | Upgrade/rollback dan sekolah mengoperasikan rilis tanpa developer | RESOLVED_IN_ARCHITECTURE; window/provider masih usulan |
| RBAC-001 · privileged owner B §3 | ADR-005, approval exact change dan guard atomik semua jalur owner | Jalur tulis bypass bila guard terlewat | Guard dan invariant di semua aplikasi, revoke sesi dan audit | Uji dua owner concurrent, approval expiry dan self-approval | RESOLVED_IN_ARCHITECTURE; PENDING_IMPLEMENTATION |
| SEC-005 · defacement B §8.4; W §9 | ADR-012/014/015, control registrar/CI, integrity monitor dan restore + purge | IaC/alert dan SOP sekolah belum diuji | Pipeline proteksi, school-owned monitoring, alert dan runbook | Drill defacement/DNS/CI, restore artefak tepercaya, verifikasi publik | DEFERRED_TO_SECURITY_DESIGN; PENDING_VERIFICATION |

## 26. Keputusan terbuka dan batas fase berikutnya

- **Architecture approval** · Caddy/Compose, provider dan topology pilot, S3-compatible managed/scanner, RS256 dan cookie/binding/window collision yang diusulkan, media/HTML latency budget, dan jangka dukungan versi; approval library tetap per ADR-016.
- **Phase 05 Database Design** · Bentuk aggregate fisik, kunci interval dan overlap guard, FK dan unique constraints, index/pool berdasarkan workload, transaksi owner guard, session rotation/receipt and outbox durability, mapping versi/epoch. Diagram fisik, index, kolom, migration dan Prisma schema tidak dibuat di sini.
- **Phase 06 API Contract** · Operation ID/paths final, schemas, scopes dan errors konkret, auth recovery dan status, receipt TTL/wire, preview handoff, event schema dan ack contract.
- **Phase 07 Security Design** · Threat/abuse cases STRIDE, CSRF dan cookie review, key/storage/scan and egress policy, tests revoke/replay, security matrix dan incident response final.
- **Phase 08 UI/UX dan Phase 09 Engineering** · Detail navigation/journeys, wireframes, design system, AGENTS.md, coding standards dan Git workflow.
- **Kebijakan sekolah** · Kanal akun/recovery, review CMS, retensi, SPMB, period rules, remedial, rounding, shift/cuti, dan toleransi. **Validasi hukum** · data anak, lawful basis, consent, hak subjek, retensi, transfer/residensi dan kewajiban pelaporan.
- **Implementasi/verifikasi** · Load, end-to-end, aksesibilitas, DR, privacy dan penetration test berizin, CI compatibility, monitoring/defacement drill serta production gate.

Tidak ditemukan konflik material dengan PRD 1.1. Penamaan contoh folder backend mengikuti `modules/` karena PRD memberikannya sebagai contoh, sedangkan assignment Phase 04 juga mengizinkan `features/`. Makna transaksi lintas repository adalah lintas repository data dalam codebase backend. Eksposur API publik internet dan level cache/ISR bersifat pilihan topologi; pilot menggunakan API internal dan fail-safe SSR untuk konten yang dapat dicabut. Template tetap terikat deployment. Blueprint ini belum mengunci format penyimpanan atau endpoint final.

## 27. Kesiapan Database Design

**READY WITH CONDITIONS.** Phase 05 dapat dirancang sesudah instruksi berikutnya. Invariant, ownership, dan model transaksi cukup untuk menyusun alternatif ERD. Finalisasi bagian auth/receipt, guard owner, reserved/consumed, epoch/outbox dan media references bergantung pada keputusan fisik serta hasil review retention, refresh collision dan control revocation. Provider/library tidak menghalangi model logis. Tidak ada readiness claim produksi.

## 28. Referensi dan changelog

- Baseline produk: [Backend 1.1](pendhub-backend/PRD-BACKEND.md), [Dashboard 1.1](pendhub-dashboard/PRD-DASHBOARD.md), [Website 1.1](pendhub-profile_theme1/PRD-WEBSITE-TEMPLATE.md).
- Pembagian tingkat diagram dan notasi: [C4 Model](https://c4model.com/diagrams) · [Mermaid sequence syntax](https://mermaid.js.org/syntax/sequenceDiagram.html).
- Arsitektur privasi dipetakan ke ruang validasi yang ditetapkan PRD Backend §8.3 dan §13. Versi library/provider direview ulang saat dipin.

| Versi | Perubahan |
|---|---|
| 0.1 · 5 Desember 2026 | Phase 04 draft: empat dokumen, 16 ADR, delapan finding arsitektur serta peta 40 acceptance. Rekomendasi provider, library, rollout dan angka uji menunggu approval atau validasi |

## Penutupan keputusan Phase 09

Node 24 LTS target awal. Backend memakai Express/TS strict/PostgreSQL/Prisma/Zod/RS256/Argon2id/TOTP/Helmet/Pino/OpenAPI 3.1, Swagger UI terbatas, PostgreSQL jobs, Vitest/Supertest/npm. Dashboard memakai React/TS strict/Vite, Mantine UI/Form/Charts, Tabler, Router, TanStack Query, Axios terpusat, Zod, Tiptap terbatas, Vitest/Playwright/npm. Website Next App Router, TypeScript strict, Tailwind CSS dan CSS custom properties, Lucide, Native Fetch, Server Components/SSR sesuai publication head, Metadata API, restricted Image, Playwright/npm. Infrastruktur Linux LTS, Docker/Compose/Caddy, private PostgreSQL, S3-compatible adapter, ClamAV pilot, worker terpisah, GitHub Actions, off-site encrypted backups dan monitoring milik sekolah. Provider produksi, exact package compatibility dan release support window tetap gate. Tidak ada perubahan terhadap deployment independen.

CD-011/013/014/016/017 diimplementasikan pada dokumen desain. RS256, minimum claim, per-school environment key dan rollover/emergency berlaku. CD-012 tidak menjadikan lima detik approval classifier. CD-015 menahan teacher master write tanpa field allowlist. CD-018 menahan bukti mandatory yang tidak tercakup model. CD-019 P0 domain status. CD-022 mengesahkan desain preview, scoped workload, HMAC per instance, replay fence dan purge evidence, dengan provider verification bersyarat.

## Changelog Phase 09

Draft arsitektur 0.2 dan artefak kontrak 2.0.0. Tidak mengubah single-tenant, polyrepo atau pembagian tanggung jawab.
