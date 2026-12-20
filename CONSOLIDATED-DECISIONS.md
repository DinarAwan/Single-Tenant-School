# PendHub — Consolidated Decisions

Phase 09 · 5 Desember 2026 · Canonical CD identifiers untuk perencanaan dan approval routing

## Otoritas dan cara membaca

DEC-01–DEC-11 dan PRD 1.1 tetap mengatur scope produk. Persetujuan eksplisit Phase 09 §4–8 menetapkan keputusan teknis serta kondisi di bawah. APPROVED mengunci desain; APPROVED_WITH_CONDITIONS hanya membuka scope yang memenuhi kondisi. Deployment tetap tunduk pada verifikasi target dan release gate. REV-009/010 masing-masing dihitung satu kali.

| Register asal | Entries | Keterangan |
| --- | --- | --- |
| DEC | 11 | Keputusan produk · Phase 03 |
| ADR | 16 | Keputusan arsitektur |
| DBD | 24 | Keputusan database |
| APID | 38 | Keputusan API |
| SDEC | 37 | Keputusan keamanan |
| UXD | 30 | Keputusan UX |
| REV | 10 | Usulan revisi asal |
| GAP | 5 | DATABASE_CONTRACT_GAP |
| CONFLICT | 3 | API_DESIGN_CONFLICT |
| UXAPI | 10 | UX_API_GAP |
| UXC | 3 | UX_DESIGN_CONFLICT |
| FIND | 35 | Finding awal |

Total keputusan asal **156** dari enam register. Total ID asal **222** setelah menambah finding/gap/revisi dari dokumen asal. Deduplikasi semantik menghasilkan **36 CD**. Setiap ID asal memiliki satu CD pemilik; dependency ke CD lain dapat tetap disebut pada isi.

| Status CD | Jumlah | Makna |
| --- | --- | --- |
| APPROVED | 15 | Baseline desain dan scope disetujui |
| APPROVED_WITH_CONDITIONS | 11 | Disetujui untuk scope yang memenuhi kondisi |
| REQUIRES_SCHOOL_POLICY | 4 | Kebijakan sekolah |
| REQUIRES_PROVIDER_SELECTION | 1 | Seleksi dan bukti provider |
| REQUIRES_IMPLEMENTATION_VERIFICATION | 2 | Verifikasi implementasi |
| REQUIRES_LEGAL_VALIDATION | 1 | Validasi legal dan privasi |
| DEFERRED_NON_BLOCKING | 2 | Deferred atau P1 |

### Prioritas closure

| Tier | Jumlah | Urutan label |
| --- | --- | --- |
| 1 | 21 | Implementation blockers atau baseline yang mengikatnya |
| 2 | 7 | Architecture/dependency dan pilihan pendukung |
| 3 | 3 | Kebijakan sekolah |
| 4 | 3 | Release verification/legal |
| 5 | 2 | Deferred enhancement |

## Register canonical

### CD-001 — Produk dan batas deployment

- **Status dan pemilik** APPROVED · Tier 1 · Pemilik produk dan ops
- **Rujukan asal** DEC-10, ADR-001, ADR-002, ADR-003, MVP-001, OPS-002
- **Baseline saat ini** PendHub per sekolah, delivery dan recovery independen
- **Rekomendasi** Pertahankan single tenant, polyrepo, modular monolith, feature/service/repository dan satu DB
- **Resolusi yang disetujui** Pertahankan single tenant, polyrepo, modular monolith, feature/service/repository dan satu DB. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber.
- **Dampak dan file** Scope desain dan paket foundation. Root, arsitektur tiga proyek · Semua repo
- **Keamanan dan bukti** Data/secrets terpisah per sekolah. Cek topology, manifests dan handover
- **Scope blokir dan deadline** Gate release, tidak menahan desain mandiri

### CD-002 — Histori akademik dan penugasan

- **Status dan pemilik** APPROVED · Tier 1 · Akademik dan data owner
- **Rujukan asal** DEC-01, ADR-006, DBD-003, DBD-006, DBD-007, BR-001, DATA-001, FR-004
- **Baseline saat ini** Effective range, schooling history, snapshot dan reopening terbatas
- **Rekomendasi** Pertahankan hubungan effective dated, write terotorisasi, tidak timpa rekam lama
- **Resolusi yang disetujui** Pertahankan hubungan effective dated, write terotorisasi, tidak timpa rekam lama. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber. Persetujuan M05 menetapkan capability master siswa terverifikasi (FK, status, linkage, wali, persistence dan otorisasi) sebagai prerequisite enrollment. Penyelesaian self profile dan filter siswa mengikuti enrollment. Keputusan approve/reject dan apply reopen mewajibkan MFA terbaru serta reautentikasi pada sesi yang sama. Approval berlaku 24 jam sejak disetujui. Window koreksi berakhir saat periode ditutup atau 24 jam setelah reopen, mana yang lebih dahulu. Lebar kolom akademik mengikuti OpenAPI. Kandidat 5.0.0 menambahkan permission jadwal mandiri dengan binding TEACHER dan STUDENT. Scope mengikuti penugasan atau enrollment masing-masing.
- **Dampak dan file** Model/repository akademik dan histori. PRD, DB, API, UI akademik · Backend dan dashboard
- **Keamanan dan bukti** Scope temporal menjaga integritas dan privasi. INV-08–12, uji transfer/overlap/reopen
- **Scope blokir dan deadline** Model dasar dapat dirancang; write kritis cek CD-014

### CD-003 — Autentikasi baseline

- **Status dan pemilik** APPROVED · Tier 1 · IAM dan owner sekolah
- **Rujukan asal** DEC-02, ADR-004, DBD-004, APID-009, SDEC-008, SDEC-010, FR-001, SEC-001
- **Baseline saat ini** JWT 15m in-memory, opaque family 7 hari absolut, digest, Argon2id, TOTP, revoke dan same-origin
- **Rekomendasi** Pertahankan baseline produk dan status akun; sekolah memegang recovery. Parameter hash dan proof recovery perlu benchmark/kebijakan
- **Resolusi yang disetujui** Pertahankan baseline produk dan status akun. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber.
- **Dampak dan file** Dasar IAM, tanpa freeze tuning/algoritme. PRD, arsitektur, DB IAM, security · Backend dan dashboard
- **Keamanan dan bukti** Generic recovery, anti-enumeration, secret hygiene. Lifecycle, rotation, recovery/limit dan revoke
- **Scope blokir dan deadline** Transport/finalization IAM terkait CD-011/012/013
- **Penutupan M03** Aktivasi akun internal memakai undangan scoped sekali pakai dan reset memakai token scoped sekali pakai. Administrasi deployment dapat memprovisikan proof owner pertama secara offline; akses istimewa membutuhkan aktivasi dan TOTP terverifikasi. B20 tetap menahan pemulihan independen sampai SOP sekolah disahkan. Pemilihan provider dan bukti pengiriman produksi adalah gate rilis.

### CD-004 — RBAC scoped dan owner efektif

- **Status dan pemilik** APPROVED · Tier 1 · Owner dan security
- **Rujukan asal** DEC-03, ADR-005, DBD-005, RBAC-001, RBAC-002
- **Baseline saat ini** Permission/action/object/field, exact approval, guard last owner, MFA untuk sensitive
- **Rekomendasi** Pertahankan invariant dan owner-independent approval; permission name, step-up wire dan field policy diputus terpisah
- **Resolusi yang disetujui** Pertahankan invariant dan owner-independent approval. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber.
- **Dampak dan file** Central policy dan scoped queries. PRD, DB invariants, API, security, UI · Backend dan dashboard
- **Keamanan dan bukti** Tidak memberi grant dari UI dan semua writer tunduk guard. Negative scope + two-owner concurrency
- **Scope blokir dan deadline** Lihat CD-011 dan CD-015; baca scope tidak terblokir global
- **Penutupan M03** `OPERATOR` dapat memberi dan mencabut `STUDENT`, `TEACHER` dan `STAFF` pada akun sekolah biasa lain dengan grant eksplisit, reautentikasi/MFA, versi, audit dan owner guard. `APPLICANT` mengikuti admissions. `ADMISSIONS_OFFICER` dan perubahan privileged mengikuti delegasi/approval canonical. Larangan self-mutation, approval independen, serta scope akademik tetap berlaku.

### CD-005 — Presensi dan lifecycle periode

- **Status dan pemilik** APPROVED · Tier 1 · Pimpinan sekolah dan akademik
- **Rujukan asal** DEC-04, BR-002, BR-003
- **Baseline saat ini** Roster snapshot, time server, attendance dan review terpisah, correction independen
- **Rekomendasi** Pertahankan self check-in P0, tanpa menghitung absent di client; policy shift dan discovery terpisah
- **Resolusi yang disetujui** Pertahankan self check-in P0, tanpa menghitung absent di client. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber.
- **Dampak dan file** Presensi siswa/staf dan session management. PRD, DB, API, UI · Backend dan dashboard
- **Keamanan dan bukti** Uniqueness dan server eligibility. INV-13–15, test race dan holiday
- **Scope blokir dan deadline** Discovery CD-016/017; policy CD-027

### CD-006 — Grading berversi

- **Status dan pemilik** APPROVED · Tier 1 · Akademik dan QA
- **Rujukan asal** DEC-05, DBD-010, DBD-011, APID-008, APID-016, UXD-014, BR-004
- **Baseline saat ini** Bobot 100%, nilai kosong berbeda nol, scope teacher, snapshot terbit immutable
- **Rekomendasi** Pertahankan decimal string approvals dan snapshot; policy rounding/remedial terpisah
- **Resolusi yang disetujui** Pertahankan decimal string approvals dan snapshot. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber.
- **Dampak dan file** Gradebook entry, review dan published reads. PRD, DB, API, dashboard UX · Backend dan dashboard
- **Keamanan dan bukti** Privasi nilai dan audit koreksi. INV-16/17, uji null/0, stale dan closed term
- **Scope blokir dan deadline** Policy per sekolah CD-028

### CD-007 — SPMB, kuota dan konversi

- **Status dan pemilik** APPROVED · Tier 1 · Panitia dan data owner
- **Rujukan asal** DEC-06, DBD-013, BR-005, DATA-002
- **Baseline saat ini** Mandat periode/jalur, hasil personal, reservasi/consumption dan konversi atomik
- **Rekomendasi** Pertahankan state machine, review hasil dan bukti; policy matching dan bukti verifikasi terpisah
- **Resolusi yang disetujui** Pertahankan state machine, review hasil dan bukti. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber.
- **Dampak dan file** SPMB portal plus website info umum. PRD, DB, API, security, UX · Semua repo
- **Keamanan dan bukti** No public results dan satu konversi sah. TX-13–15 dan scope per dokumen
- **Scope blokir dan deadline** CD-018 dan CD-029 menahan bagian policy-dependent

### CD-008 — CMS dan proyeksi publik

- **Status dan pemilik** APPROVED · Tier 1 · Editorial, website dan security
- **Rujukan asal** DEC-07, ADR-009, DBD-014, DBD-015, DBD-018, APID-020, APID-023, SDEC-015, SDEC-021, SDEC-026, UXD-024, BR-006, INT-002, INT-003, INT-004
- **Baseline saat ini** Fase terbit, typed content, installed manifest, pointer/tombstone dan no unsafe stale
- **Rekomendasi** Pertahankan approval, read-only template serta primary head fail-safe. Storage, proof, provider dan stream dibahas terpisah
- **Resolusi yang disetujui** Pertahankan approval, read-only template serta primary head fail-safe. Storage, proof, provider dan stream dibahas terpisah. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber.
- **Dampak dan file** Template 01 dan pipeline editorial. PRD, API, DB, security, UI · Semua repo
- **Keamanan dan bukti** Private/public DTO, 404 versus 503, purge evidence. Exact projection, revocation, wrong-origin/epoch dan renderer checks
- **Scope blokir dan deadline** Draft/read model dapat dirancang, integrasi CD-021/022/026

### CD-009 — Kontrak API dan kompatibilitas

- **Status dan pemilik** APPROVED · Tier 1 · Backend contract owner
- **Rujukan asal** DEC-09, ADR-010, APID-001, APID-002, APID-003, APID-004, APID-005, APID-006, APID-007, APID-013, UXD-013, UXD-020, REV-006, REV-007, CONFLICT-01, CONFLICT-02, INT-001
- **Baseline saat ini** REST /api/v1, OpenAPI 3.1, PRD envelope, page-based dan explicit action
- **Rekomendasi** Gunakan artifact 2.0.0 untuk patch protected pra-implementasi. Pertahankan envelope PRD dan wire /api/v1.
- **Resolusi yang disetujui** Artifact 2.0.0 disetujui sebagai rebaseline desain. Public projection tetap 20 operasi dengan kontrak yang sama.
- **Dampak dan file** Artefak terpin; metode, nama, error dan field stabil. API, source API consumer dan PRD · Semua repo
- **Keamanan dan bukti** No raw error, DTO scoped. YAML/refs/errors/public exact, consumer fixtures
- **Scope blokir dan deadline** Perubahan semantik mesti approval dan compatibility review
- **Penutupan M03** Kandidat immutable `3.0.0` menggantikan pin desain `2.0.0`. Perluasan array izin 100 → 297 dapat ditolak validator consumer lama. Wire `/api/v1`, envelope dan schema publik tetap. Re-pin consumer dan uji rollout sebelum publikasi.
- **M04-HR-001** `createEmployee` mewajibkan `initialEmployment` agar `EmployeeAdmin.kind` berasal dari periode kerja. Master, periode awal, audit dan receipt ditulis dalam satu transaksi. Perubahan request memakai kandidat immutable `4.0.0` pada wire `/api/v1`. Consumer perlu memperbarui pin dan form pembuatan pegawai sebelum rollout.

### CD-010 — Data minimization dan audit boundary

- **Status dan pemilik** APPROVED · Tier 1 · Data/privacy owner
- **Rujukan asal** DEC-08, SDEC-029, PRIV-001, SEC-005
- **Baseline saat ini** Klasifikasi, private default, audit redacted dan lifecycle data yang sah
- **Rekomendasi** Minimalkan data dan gunakan append-only audit; legal menentukan consent/retensi dan school ops mengurus respons
- **Resolusi yang disetujui** Minimalkan data dan gunakan append-only audit. Berlaku untuk prinsip baseline. Detail usulan tetap bertanda pada sumber.
- **Dampak dan file** DTO allowlist, redacted audit dan ekspor. PRD, data dictionary, security · Semua repo
- **Keamanan dan bukti** Mencegah kebocoran data anak. DTO/HTML/log tests, scoped audit dan release privacy evidence
- **Scope blokir dan deadline** Legal decisions CD-031 tetap gate

### CD-011 — REV-009 exact step-up

- **Status dan pemilik** APPROVED · Tier 1 · Product owner + IAM + security
- **Rujukan asal** REV-009, UXD-027, SDEC-011, UX-C01
- **Baseline saat ini** Step-up scoped melalui reauthenticate, header kondisional/wajib sesuai aksi, challenge digest dengan binding pada actor/sesi/securityVersion/target/versi/fingerprint/approval. Tujuh REV-009 metadata dan error disinkronkan.
- **Rekomendasi** Kontrak dan desain diterapkan. Uji enforcement, transaksi owner guard dan exact replay sebelum rilis.
- **Resolusi yang disetujui** Step-up scoped melalui reauthenticate, header kondisional/wajib sesuai aksi, challenge digest dengan binding pada actor/sesi/securityVersion/target/versi/fingerprint/approval. Tujuh REV-009 metadata dan error disinkronkan.
- **Dampak dan file** Backend dan dashboard memakai kontrak exact proof pada tujuh operasi. Verifikasi runtime tetap diperlukan sebelum rilis.
- **Keamanan dan bukti** Fresh TOTP, session/action/target/version/fingerprint, one-use. ST-020/025/052 plus bind/revoke/replay cases
- **Scope blokir dan deadline** Kontrak dan desain diterapkan. Uji enforcement, transaksi owner guard dan exact replay sebelum rilis.

### CD-012 — Refresh/cookie/probe closure

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 1 · Security + IAM + ops
- **Rujukan asal** APID-010, APID-011, DBD-017, SDEC-003, SDEC-004, SDEC-005, SDEC-006, SDEC-007, REV-008, REV-010, CONFLICT-03
- **Baseline saat ini** Digest-only single successor, single-flight/cross-tab dan probe terbatas. Lima detik kandidat uji. Reauth aman jika context atau recovery tak terbukti.
- **Rekomendasi** Binding/classifier belum tervalidasi membatasi collision branch. Tidak menghambat fallback reauth yang aman.
- **Resolusi yang disetujui** Digest-only single successor, single-flight/cross-tab dan probe terbatas. Lima detik kandidat uji. Reauth aman jika context atau recovery tak terbukti.
- **Dampak dan file** Tahan binding/classifier dan transport dependent behavior. Sistem auth, DB ledger, API dan dashboard guides/UX · Backend dan dashboard
- **Keamanan dan bukti** Known reuse revoke, tanpa recovered raw successor. ST-005/010–012/015/016/056 dan clock/outage/multi-tab
- **Scope blokir dan deadline** Binding/classifier belum tervalidasi membatasi collision branch. Tidak menghambat fallback reauth yang aman.
- **Penutupan M03** Fallback safe reauthentication disetujui sebagai baseline MVP. `M03-AUTH-005` ditunda sebagai pengembangan bersyarat. B01 tetap berlaku sebelum collision/classifier atau revocation otomatis berdasarkan confirmed reuse dapat diaktifkan. Single-flight dan koordinasi lintas tab tetap pada backlog dashboard.

### CD-013 — JWT signing dan key custody

- **Status dan pemilik** APPROVED · Tier 1 · Product owner, security dan ops
- **Rujukan asal** APID-028, SDEC-001, SDEC-002, SDEC-009, SDEC-028
- **Baseline saat ini** RS256, allowlist eksplisit, iss/aud/exp, minimal claims, sid/kid, keys per sekolah/environment, rotation overlap dan emergency revoke.
- **Rekomendasi** 1st deployment membutuhkan verifikasi JOSE, key ceremony dan rollover/revoke evidence. AEAD dan provider-specific custody tetap sesuai security review.
- **Resolusi yang disetujui** RS256, allowlist eksplisit, iss/aud/exp, minimal claims, sid/kid, keys per sekolah/environment, rotation overlap dan emergency revoke.
- **Dampak dan file** Paket IAM rollout; library compatibility dan ceremony. Arsitektur, security, API metadata · Backend dan ops
- **Keamanan dan bukti** No PII claims/secrets global, verifikasi live. Key rotation, unknown kid, compromise, recovery proof
- **Scope blokir dan deadline** 1st deployment membutuhkan verifikasi JOSE, key ceremony dan rollover/revoke evidence. AEAD dan provider-specific custody tetap sesuai security review.

### CD-014 — Concurrency master, aggregate dan CAS

- **Status dan pemilik** APPROVED · Tier 1 · Product owner dan data architect
- **Rujukan asal** ADR-007, APID-014, APID-015, DBD-019, DBD-022, SDEC-037, GAP-01, REV-001, DATA-003
- **Baseline saat ini** Versi monoton aggregate dengan compare/increment atomik, expectedVersion dan 409 VERSION_CONFLICT. Sumber record/version dideklarasikan di x-concurrency.
- **Rekomendasi** Design draft dan kontrak diterapkan. Prisma migration fisik dan uji invariant bagian implementasi yang terpisah.
- **Resolusi yang disetujui** Versi monoton aggregate dengan compare/increment atomik, expectedVersion dan 409 VERSION_CONFLICT. Sumber record/version dideklarasikan di x-concurrency.
- **Dampak dan file** Prisma draft, katalog, x-concurrency dan dashboard terikat ke record dan version owner yang dideklarasikan.
- **Keamanan dan bukti** Cegah lost update, ABA dan scope stale. ST-025/053/055, index/constraint review dan concurrent writers termasuk import
- **Scope blokir dan deadline** Design draft dan kontrak diterapkan. Prisma migration fisik dan uji invariant bagian implementasi yang terpisah.

### CD-015 — Izin per operasi dan edit master oleh guru

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 1 · Sekolah/akademik dan security
- **Rujukan asal** APID-012, APID-036, SDEC-012, GAP-05, REV-005, UXD-009, UXD-011, UXD-030, SEC-002
- **Baseline saat ini** Teacher baca DTO roster minimum sesuai effective assignment, periode dan permission. Field sensitif dan edit master denied-by-default.
- **Rekomendasi** Write master guru terblokir sampai school allowlist disahkan. Presensi, nilai dan read scope terpisah boleh direncanakan.
- **Resolusi yang disetujui** Teacher baca DTO roster minimum sesuai effective assignment, periode dan permission. Field sensitif dan edit master denied-by-default.
- **Dampak dan file** Tahan edit guru, pisahkan roster/attendance writes. Role context bukan grant. PRD scope, canonical authz, security dan UI · Backend dan dashboard
- **Keamanan dan bukti** No NIS/NISN, linkage, wali atau PII sensitif. ST-018/019/021/022, matrix by role/field dan negative direct URL
- **Scope blokir dan deadline** Write master guru terblokir sampai school allowlist disahkan. Presensi, nilai dan read scope terpisah boleh direncanakan.

### CD-016 — Discovery sesi presensi siswa

- **Status dan pemilik** APPROVED · Tier 1 · Product owner dan akademik
- **Rujukan asal** DBD-008, UX-API-01, UX-C02, UXD-015
- **Baseline saat ini** Tambahkan listMyEligibleStudentAttendanceSessions dengan subject derived dari siswa linked, roster dan server eligibility. Existing histories tidak mencukupi.
- **Rekomendasi** Desain diterapkan. Check-in tetap perlu TX-06 dan authorization runtime.
- **Resolusi yang disetujui** Tambahkan listMyEligibleStudentAttendanceSessions dengan subject derived dari siswa linked, roster dan server eligibility. Existing histories tidak mencukupi.
- **Dampak dan file** Satu additive GET tanpa tabel baru, UI discovery masih disabled. OpenAPI, catalogs/matrices, security tests, dashboard IA/flows · Backend dan dashboard
- **Keamanan dan bukti** Self identity, no teacher admin roster leakage. Prevent pre-open/cancel/holiday wrong roster, no cross-student and race tests
- **Scope blokir dan deadline** Desain diterapkan. Check-in tetap perlu TX-06 dan authorization runtime.

### CD-017 — Discovery occurrence guru dan staf

- **Status dan pemilik** APPROVED · Tier 1 · Product owner dan HR sekolah
- **Rujukan asal** UX-API-02
- **Baseline saat ini** Tambahkan listMyCurrentStaffAttendanceOccurrences dengan employee linked, existing schedule/session/record, jendela server dan receipt sendiri.
- **Rekomendasi** Desain diterapkan. Shift/leave policy sekolah dan TX-07 tetap perlu verifikasi.
- **Resolusi yang disetujui** Tambahkan listMyCurrentStaffAttendanceOccurrences dengan employee linked, existing schedule/session/record, jendela server dan receipt sendiri.
- **Dampak dan file** Satu additive GET memakai existing schedule/session/record. OpenAPI, catalogs/matrices, security tests, dashboard IA/flows · Backend dan dashboard
- **Keamanan dan bukti** Baca sendiri, check-in/out scoped dan time server. Overnight + overlapping occurrences, already checked, 404/503, concurrent actions
- **Scope blokir dan deadline** Desain diterapkan. Shift/leave policy sekolah dan TX-07 tetap perlu verifikasi.

### CD-018 — Bukti daftar ulang SPMB

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 1 · Product owner, panitia dan data owner
- **Rujukan asal** GAP-02, REV-002
- **Baseline saat ini** Gunakan confirmation and verification model existing bila memenuhi policy. Konversi tetap atomic dan mandatory evidence tidak dapat dilewati.
- **Rekomendasi** Varian bukti tambahan dan kebijakan sekolah belum approved. Tidak ada tabel/pembayaran baru sekarang.
- **Resolusi yang disetujui** Gunakan confirmation and verification model existing bila memenuhi policy. Konversi tetap atomic dan mandatory evidence tidak dapat dilewati.
- **Dampak dan file** Tahan varian mandatory independent proof; conversion hanya bila bukti policy terpenuhi. PRD §5.5, DB draft dan API/UX SPMB · Backend dan dashboard
- **Keamanan dan bukti** Docs tetap private, quota lock/identity uniqueness. TX-14/15, test revoked/stale evidence dan policy variants
- **Scope blokir dan deadline** Varian bukti tambahan dan kebijakan sekolah belum approved. Tidak ada tabel/pembayaran baru sekarang.

### CD-019 — Pekerjaan latar dan korelasi generik

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 1 · Backend, data dan security
- **Rujukan asal** ADR-011, DBD-020, APID-019, APID-037, GAP-04, REV-004, UXD-021
- **Baseline saat ini** P0 status media, impor, ekspor dan publikasi memakai status domain. Upload completion mengembalikan UploadStatus.
- **Rekomendasi** Generic getAsyncOperation tertahan sampai purpose/ownership/result scope dan typed correlation terbukti.
- **Resolusi yang disetujui** P0 status media, impor, ekspor dan publikasi memakai status domain. Upload completion mengembalikan UploadStatus.
- **Dampak dan file** Tidak membuat queue per domain dan no generic job screen. DB jobs, OpenAPI, security dan dashboard · Backend dan dashboard
- **Keamanan dan bukti** Reauthorize typed result resource, actor dan workflow. ST-055/061 dan restore expiry/correlation
- **Scope blokir dan deadline** Generic getAsyncOperation tertahan sampai purpose/ownership/result scope dan typed correlation terbukti.

### CD-020 — Koreksi profil siswa

- **Status dan pemilik** REQUIRES_SCHOOL_POLICY · Tier 1 · Sekolah dan privacy owner
- **Rujukan asal** GAP-03, REV-003
- **Baseline saat ini** PRD meminta ajukan koreksi profil; schema 202 fields/reason, no case tracking
- **Rekomendasi** P0 handoff sekolah terotorisasi minimal via operation yang ada setelah SOP. Durable case atau employee flow perlu keputusan scope
- **Resolusi yang disetujui** Menunggu bukti approval atau verifikasi sesuai status.
- **Dampak dan file** Tahan submit bila SOP/delivery trace belum sah. Read profil lanjut pada scope. PRD, API, audit/data, UX · Backend dan dashboard
- **Keamanan dan bukti** No direct master writes, min evidence, no raw values dalam audit. Receipt, retry minimal, reviewer scope dan retention review
- **Scope blokir dan deadline** Sebelum fitur koreksi profil dikirim ke sekolah

### CD-021 — Media storage, scanner dan revocation

- **Status dan pemilik** REQUIRES_PROVIDER_SELECTION · Tier 2 · Ops, media security, procurement dan legal
- **Rujukan asal** ADR-008, DBD-016, APID-017, APID-018, APID-029, SDEC-017, SDEC-018, SDEC-019, SDEC-020, SDEC-022, UXD-019, SEC-004
- **Baseline saat ini** Quarantine/private/approved public, gateway object-level dan fail-closed wajib. Provider dan 10s target belum approved
- **Rekomendasi** Adapter S3-compatible, ClamAV terisolasi kandidat dev/pilot, production setelah due diligence dan capacity test. Stream SLO ukur; kill new access at commit
- **Resolusi yang disetujui** Menunggu bukti approval atau verifikasi sesuai status.
- **Dampak dan file** Ports, lifecycle dan fixtures planning dapat maju tanpa vendor. Architecture, API, DB media, security, frontend UX · Semua repo
- **Keamanan dan bukti** Scan exact digest, no dirty bytes; isolate private provider. ST-029–031/041/049/061, abort/residual buffers
- **Scope blokir dan deadline** Sebelum real media processing/provider release, template UI tidak perlu menunggu vendor

### CD-022 — Preview, delivery dan workload proof

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 1 · Product owner, security, integration ops
- **Rujukan asal** APID-021, APID-022, SDEC-023, SDEC-024, SDEC-025, UXD-018, UX-C03
- **Baseline saat ini** Scoped single-use preview revisi, no-store/noindex, scoped workload audience, HMAC per instance, replay/dedupe, primary head dan separate purge evidence.
- **Rekomendasi** Provider/ingress dan runtime verification tetap gate. 404 absent/withdrawn, 503 unknown, tanpa stale bypass.
- **Resolusi yang disetujui** Scoped single-use preview revisi, no-store/noindex, scoped workload audience, HMAC per instance, replay/dedupe, primary head dan separate purge evidence.
- **Dampak dan file** Tahan freeze preview/event ingress sampai approval; typed draft/reads lanjut. Security, API, outbox DB, UI kedua frontend · Semua repo
- **Keamanan dan bukti** Single-use preview/revq, scoped raw event and no public credentials. ST-038–043/045/051/058
- **Scope blokir dan deadline** Provider/ingress dan runtime verification tetap gate. 404 absent/withdrawn, 503 unknown, tanpa stale bypass.

### CD-023 — Baseline library backend

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 2 · Technical lead dan release QA
- **Rujukan asal** ADR-016, DBD-001, DBD-002, APID-038
- **Baseline saat ini** Backend Node 24 LTS, Express, TS strict, PostgreSQL/Prisma/Zod, RS256/opaque refresh/Argon2id/TOTP, Helmet/Pino, Swagger UI/OpenAPI 3.1, PostgreSQL jobs, Vitest/Supertest/npm.
- **Rekomendasi** Exact versions dan library queue/JWT/upload/TOTP melalui compatibility, lisensi, maintenance dan security validation.
- **Resolusi yang disetujui** Backend Node 24 LTS, Express, TS strict, PostgreSQL/Prisma/Zod, RS256/opaque refresh/Argon2id/TOTP, Helmet/Pino, Swagger UI/OpenAPI 3.1, PostgreSQL jobs, Vitest/Supertest/npm.
- **Dampak dan file** Pilih setelah compatibility/license/OS/driver spike. Arsitektur repo, baseline dan decision log · Backend
- **Keamanan dan bukti** Validate request, header dan logger redaction. Engine/openssl/runtime, ORM DB and CI fixture
- **Scope blokir dan deadline** Exact versions dan library queue/JWT/upload/TOTP melalui compatibility, lisensi, maintenance dan security validation.

### CD-024 — Stack dan desain Dashboard

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 2 · Frontend lead dan product owner untuk material selection
- **Rujukan asal** UXD-001, UXD-002, UXD-003, UXD-004, UXD-005, UXD-006, UXD-007, UXD-008, UXD-010, UXD-012, UXD-016, UXD-017
- **Baseline saat ini** Dashboard memakai React/TS strict/Vite, Mantine UI/Form/Charts, Tabler, React Router, TanStack Query, Axios terpusat, Zod, Tiptap terbatas, Vitest/Playwright/npm.
- **Rekomendasi** Axios menggantikan Fetch/XHR primer sebelumnya. Verify cancellation, upload dan refresh coordinator, performance dan aksesibilitas.
- **Resolusi yang disetujui** Dashboard memakai React/TS strict/Vite, Mantine UI/Form/Charts, Tabler, React Router, TanStack Query, Axios terpusat, Zod, Tiptap terbatas, Vitest/Playwright/npm.
- **Dampak dan file** Satu transport policy dan shared design system. Dashboard architecture/UI specs, API/security integration · Dashboard
- **Keamanan dan bukti** No duplicate caches/raw tokens, typed CMS nodes. Mobile performance, keyboard, 409 and logout; library peer dependencies
- **Scope blokir dan deadline** Axios menggantikan Fetch/XHR primer sebelumnya. Verify cancellation, upload dan refresh coordinator, performance dan aksesibilitas.

### CD-025 — Stack dan desain Template 01

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 2 · Website lead dan UX
- **Rujukan asal** UXD-023, UXD-026
- **Baseline saat ini** Website Next TS strict App Router, Tailwind CSS/CSS custom properties, Lucide React, Native Fetch, Server Components dan SSR saat perlu, Metadata, restricted Image, Playwright/npm.
- **Rekomendasi** No arbitrary CSS dan no unsafe stale. Exact versions dan deployment verifier masih perlu dibuktikan.
- **Resolusi yang disetujui** Website Next TS strict App Router, Tailwind CSS/CSS custom properties, Lucide React, Native Fetch, Server Components dan SSR saat perlu, Metadata, restricted Image, Playwright/npm.
- **Dampak dan file** Minimal build, no duplicate style engines. Website architecture/DS/security baseline · Website
- **Keamanan dan bukti** SSR gate/head and safe images, uploader no raw HTML. Compat SSR/build, brand contrast and mobile payload
- **Scope blokir dan deadline** No arbitrary CSS dan no unsafe stale. Exact versions dan deployment verifier masih perlu dibuktikan.

### CD-026 — Topologi, distribusi dan backup

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 2 · Ops sekolah dan release engineering
- **Rujukan asal** ADR-012, ADR-013, ADR-015, APID-024, APID-025, APID-026, APID-031, DBD-023, SDEC-027, SDEC-032, SDEC-033, SDEC-034, UXD-029, OPS-001
- **Baseline saat ini** Linux LTS, Docker/Compose/Caddy, private PostgreSQL, S3-compatible adapter, ClamAV pilot, worker Node, GitHub Actions, encrypted off-site backups dan monitoring sekolah.
- **Rekomendasi** Production provider, support window, capacity, restore dan hardening evidence belum selesai.
- **Resolusi yang disetujui** Linux LTS, Docker/Compose/Caddy, private PostgreSQL, S3-compatible adapter, ClamAV pilot, worker Node, GitHub Actions, encrypted off-site backups dan monitoring sekolah.
- **Dampak dan file** Deployment profile, release and rollback gates. Workspace/Repo architecture, security ops, distribution docs · Semua repo
- **Keamanan dan bukti** No developer dependency, least-grants, separate restore keys. ST-044/045/049/050/059/062, planned after system
- **Scope blokir dan deadline** Production provider, support window, capacity, restore dan hardening evidence belum selesai.

### CD-027 — Kebijakan presensi sekolah

- **Status dan pemilik** Disetujui untuk implementasi siswa dan pegawai dengan fixture sintetis. Kebijakan dan bukti operasi sekolah tetap gate rilis · Tier 3 · HR dan akademik sekolah
- **Rujukan asal** DBD-009, APID-032, Sprint M06 dan Sprint M06 Completion
- **Siswa** `selfCheckInAllowed` opsional dengan default `false`. Enrollment, assignment, kalender dan frozen roster menentukan eligibility. Toleransi dihitung dari `opensAt` untuk sesi harian dan sesi mapel tanpa occurrence, atau awal occurrence yang terkait. Klaim atau input manual yang belum diverifikasi menahan finalisasi. Anggota roster tanpa klaim atau input menjadi ABSENT saat finalisasi.
- **Pegawai** Jendela, toleransi, shift lintas hari, review checkout dan jenis izin yang membebaskan kewajiban dikonfigurasi per revisi policy. Kalender memakai tanggal mulai lokal dan membutuhkan alasan penugasan eksplisit untuk libur. Checkout di luar jendela reguler sebelum cutoff dapat dicatat untuk review. Missing checkout membutuhkan bukti waktu aktual atau persetujuan independen tanpa timestamp sesuai policy. Pegawai mengajukan cuti/izin sendiri. OPERATOR dapat membaca antrean dengan izin eksplisit dan PRINCIPAL independen memutuskan.
- **Fixture pegawai** Asia/Jakarta, Senin–Jumat 07:00–15:00, jendela masuk 06:00–15:00, toleransi 15 menit inklusif, jendela keluar 15:00–17:00. Bukti sintetis meliputi lintas hari, libur, pengecualian, izin/cuti, pembatalan dan review.
- **Rekap** PRESENT + LATE dibagi kewajiban eligible yang sudah final. Rekap siswa dipisahkan menurut jenis sesi. Rekap pegawai mengeluarkan pembatalan, libur tanpa penugasan, approved exemption dan pending review. Penyebut nol menghasilkan null. Fixture 16 PRESENT + 2 LATE dari 20 kewajiban final menghasilkan 90%.
- **Dampak** Kandidat 6.0.0 memuat policy pegawai bertipe, holiday reason, review checkout dan enam operasi cuti protected pada wire `/api/v1`. Perubahan membuka M06-ATT-003 dan dependency M06-ATT-004.
- **Gate rilis** Konfigurasi aktual siswa dan pegawai, persetujuan sekolah, hasil pilot dan release verification wajib sebelum pemakaian operasional.

### CD-028 — Kebijakan penilaian sekolah

- **Status dan pemilik** Disetujui untuk implementasi dan fixture sintetis · Tier 3 · Akademik sekolah
- **Rujukan asal** APID-033 dan keputusan B08 Sprint M07
- **Resolusi yang disetujui** Skala 0–100, bobot komponen tepat 100%, perhitungan decimal exact, rata-rata asesmen wajib yang eligible per komponen, dan pembulatan half-up sekali pada hasil akhir dua desimal. Nilai kosong berbeda dari 0 dan menahan submission.
- **Scope dan histori** Policy berversi terikat semester, versi kurikulum, serta mapel. Gradebook mengikat revisi tersegel. Assessment dapat memakai kelompok efektif. Snapshot menyimpan hasil, input dan policy yang berlaku saat terbit. Approval dan revisi tetap independen dan terdokumentasi.
- **Fixture** 85 × 20% + 90 × 20% + 80 × 25% + 88 × 35% menghasilkan 85,80. Gunakan zero, 100, missing, bobot di luar 100%, batas pembulatan, dan perubahan policy setelah publish sebagai bukti sintetis.
- **Gate sekolah** Konfigurasi nyata, minimum/KKM/KKTP, kategori, remedial, pengakuan nilai pindah kelas dan pengecualian khusus menunggu persetujuan sekolah. Verifikasi operasional dan rilis mengikuti gate yang berlaku.

### CD-029 — Kebijakan admission, identitas dan form

- **Status dan pemilik** REQUIRES_SCHOOL_POLICY · Tier 3 · Panitia, sekolah dan privacy
- **Rujukan asal** DBD-012, APID-034
- **Baseline saat ini** Periode/jalur/requirements dan human identity review, field form provisional
- **Rekomendasi** Sahkan field minimal, cutoff/jalur, kebijakan daftar ulang/matching dan required evidence. Tanpa pembayaran tambahan
- **Resolusi yang disetujui** Menunggu bukti approval atau verifikasi sesuai status.
- **Dampak dan file** Finalize applicant wizard policy-dependent fields. PRD, domain admissions/data, UX · Backend dan dashboard
- **Keamanan dan bukti** Private identity/docs and ambiguity review. ST-017/027/028/036 dan privacy basis
- **Scope blokir dan deadline** Sebelum form/matching/daftar ulang production

### CD-030 — Rate limits, observability dan workload

- **Status dan pemilik** REQUIRES_IMPLEMENTATION_VERIFICATION · Tier 4 · QA performance dan ops
- **Rujukan asal** DEC-11, ADR-014, DBD-024, APID-027, SDEC-013, SDEC-030, SDEC-031, NFR-001, NFR-002, SEC-007
- **Baseline saat ini** P0 pilot dan target NFR, role-separated pools; angka/budgets proposal
- **Rekomendasi** Audit telemetry, capacity, latency, rate fairness NAT dan workers measured. Failed scanner tidak mengurangi gate
- **Resolusi yang disetujui** Menunggu bukti approval atau verifikasi sesuai status.
- **Dampak dan file** Pilot configuration dan evidence. Architecture, API + security test plan/hardening · Semua repo
- **Keamanan dan bukti** Abuse protection dan redacted logs. ST-046–048/060/061, p95/pool/latency workload
- **Scope blokir dan deadline** Release verification, threshold proposal sebelum load test

### CD-031 — Legal validation dan retensi

- **Status dan pemilik** REQUIRES_LEGAL_VALIDATION · Tier 4 · Sekolah dan pihak legal berkompeten
- **Rujukan asal** DBD-021, APID-030, SDEC-036, PRIV-002
- **Baseline saat ini** PDP, pemrosesan data anak, hak subjek, hold/retention dan incident
- **Rekomendasi** Legal sekolah menetapkan basis, wali, DPIA, transfer/vendor, retention/backup dan notification yang applicable
- **Resolusi yang disetujui** Menunggu bukti approval atau verifikasi sesuai status.
- **Dampak dan file** Retention/disclosure policies sebelum produksi. PRD, security/privacy, incident dan ops · Semua repo
- **Keamanan dan bukti** Privacy by design, audit minim, deny ambiguous sharing. Qualified review plus ST-042/062/063
- **Scope blokir dan deadline** Sebelum real data, public child projection dan release

### CD-032 — Gate produksi, aksesibilitas dan respons

- **Status dan pemilik** REQUIRES_IMPLEMENTATION_VERIFICATION · Tier 4 · QA dan owner sekolah
- **Rujukan asal** SDEC-014, SDEC-035, UXD-025, AC-001, AC-002, SEC-003, SEC-006
- **Baseline saat ini** Approved release gate dengan zero Critical/High, WCAG target, hardening dan drill
- **Rekomendasi** Kumpulkan bukti technical/accessibility, verified owner/runbook dan legal sign-off; tidak menyebut deploy verified saat desain
- **Resolusi yang disetujui** Menunggu bukti approval atau verifikasi sesuai status.
- **Dampak dan file** Test scope dan sign-off sekolah. PRD, system/security, test plan, design system · Semua repo
- **Keamanan dan bukti** CSP, supply chain, recovery, private/public. 40 PRD acceptance + 63 ST + UX criteria applicable dan review accessibility
- **Scope blokir dan deadline** Sebelum production release

### CD-033 — Metrik, public stats dan navigasi website

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 2 · Product owner, privacy dan frontend
- **Rujukan asal** UX-API-03, UX-API-04, UX-API-10, SDEC-016, UXD-028
- **Baseline saat ini** Metrik dari API scoped, statistik publik disembunyikan sampai proyeksi disetujui. Portal link memakai trusted config.
- **Rekomendasi** Projection/metrics baru memerlukan approval scope dan privasi.
- **Resolusi yang disetujui** Metrik dari API scoped, statistik publik disembunyikan sampai proyeksi disetujui. Portal link memakai trusted config.
- **Dampak dan file** Tanpa endpoint metrik tambahan dan no dummy data. UI/UX root, dashboard IA, website architecture, OpenAPI schema · Semua repo
- **Keamanan dan bukti** No small-cell data leaks dan redirects trust. Verify absent/zero, public DTO privacy dan safe origin
- **Scope blokir dan deadline** Projection/metrics baru memerlukan approval scope dan privasi. Sprint M07 menyetujui baseline laporan P0, filter mapel, serta grant overview untuk PRINCIPAL, OPERATOR, TEACHER, STAFF dan STUDENT. Scope sumber setiap metrik tetap diotorisasi. Public stats dan sumber yang belum tersedia tetap gated.

### CD-034 — Detail terbatas, filter dan template CSV

- **Status dan pemilik** APPROVED_WITH_CONDITIONS · Tier 2 · Product/design, backend dan audit
- **Rujukan asal** UX-API-06, UX-API-07, UX-API-09, FR-003, FR-002
- **Baseline saat ini** Gunakan field audit/media yang available dan filter yang diketahui. CSV template statis berversi jika memenuhi kontrak impor.
- **Rekomendasi** Validate columns/parser dan release matching. DTO baru tetap perlu approval.
- **Resolusi yang disetujui** Gunakan field audit/media yang available dan filter yang diketahui. CSV template statis berversi jika memenuhi kontrak impor.
- **Dampak dan file** Core media/report/import jalan pada capabilities existing; optional extra view ditahan. UI, API catalog/error, CSV import design · Backend dan dashboard
- **Keamanan dan bukti** Scoped logs, no raw dependencies, formula/retention guard. Preview rows, parsing fixture dan authorized filters
- **Scope blokir dan deadline** Validate columns/parser dan release matching. DTO baru tetap perlu approval.

### CD-035 — Fitur tambahan dan ekspor besar

- **Status dan pemilik** DEFERRED_NON_BLOCKING · Tier 5 · Product owner dan sekolah
- **Rujukan asal** APID-035, UX-API-08, UXD-022
- **Baseline saat ini** Ekspor bounded P0; expor besar, dark mode dan fitur tambahan belum P0
- **Rekomendasi** P1 large export bila load/demand terbukti, no generic job polling hingga CD-019. Tahan QR/GPS/parent portal/template baru/LMS/payment/inventory/library/payroll
- **Resolusi yang disetujui** Menunggu bukti approval atau verifikasi sesuai status.
- **Dampak dan file** Scope minimum tanpa menghapus requirement inti. PRD roadmap, API and UX docs · Semua repo
- **Keamanan dan bukti** Security control gates tetap P0. Pilot demand/exposure dan accepted boundary
- **Scope blokir dan deadline** Tidak menahan P0 bounded reports

### CD-036 — Detail nilai self dan dokumen akademik

- **Status dan pemilik** DEFERRED_NON_BLOCKING · Tier 5 · Sekolah, product owner dan privacy
- **Rujukan asal** UX-API-05
- **Baseline saat ini** Published result per mapel/periode dengan scope sendiri. Breakdown, GPA dan dokumen siswa generik belum dikontrak
- **Rekomendasi** Dengan desain sekarang tampilkan daftar snapshot published saja. Perlu approval field/purpose sebelum P1 detail
- **Resolusi yang disetujui** Menunggu bukti approval atau verifikasi sesuai status.
- **Dampak dan file** Published read P0 utuh, tanpa endpoint tambahan. PRD dashboard, UI, OpenAPI grade self · Backend dan dashboard
- **Keamanan dan bukti** Data siswa dan draft tidak terekspos. ST-021/024 dan fixture tidak menurunkan scope
- **Scope blokir dan deadline** Optional detail di luar P0

## Persetujuan dan verifikasi tersisa

Kebijakan sekolah, SOP koreksi profil, provider/lisensi, legal/retensi dan release verification mengikuti [Implementation Baseline](IMPLEMENTATION-BASELINE.md). Aksi yang memerlukan bukti tambahan, izin field atau proof provider tetap mengikuti gate CD terkait. Persetujuan fase ini berlaku untuk dokumentasi.

## Indeks ID asli → canonical CD

| Keluarga | ID asal dan CD pemilik |
| --- | --- |
| DEC | DEC-10 → CD-001, DEC-01 → CD-002, DEC-02 → CD-003, DEC-03 → CD-004, DEC-04 → CD-005, DEC-05 → CD-006, DEC-06 → CD-007, DEC-07 → CD-008, DEC-09 → CD-009, DEC-08 → CD-010, DEC-11 → CD-030 |
| ADR | ADR-001 → CD-001, ADR-002 → CD-001, ADR-003 → CD-001, ADR-006 → CD-002, ADR-004 → CD-003, ADR-005 → CD-004, ADR-009 → CD-008, ADR-010 → CD-009, ADR-007 → CD-014, ADR-011 → CD-019, ADR-008 → CD-021, ADR-016 → CD-023, ADR-012 → CD-026, ADR-013 → CD-026, ADR-015 → CD-026, ADR-014 → CD-030 |
| DBD | DBD-003 → CD-002, DBD-006 → CD-002, DBD-007 → CD-002, DBD-004 → CD-003, DBD-005 → CD-004, DBD-010 → CD-006, DBD-011 → CD-006, DBD-013 → CD-007, DBD-014 → CD-008, DBD-015 → CD-008, DBD-018 → CD-008, DBD-017 → CD-012, DBD-019 → CD-014, DBD-022 → CD-014, DBD-008 → CD-016, DBD-020 → CD-019, DBD-016 → CD-021, DBD-001 → CD-023, DBD-002 → CD-023, DBD-023 → CD-026, DBD-009 → CD-027, DBD-012 → CD-029, DBD-024 → CD-030, DBD-021 → CD-031 |
| APID | APID-009 → CD-003, APID-008 → CD-006, APID-016 → CD-006, APID-020 → CD-008, APID-023 → CD-008, APID-001 → CD-009, APID-002 → CD-009, APID-003 → CD-009, APID-004 → CD-009, APID-005 → CD-009, APID-006 → CD-009, APID-007 → CD-009, APID-013 → CD-009, APID-010 → CD-012, APID-011 → CD-012, APID-028 → CD-013, APID-014 → CD-014, APID-015 → CD-014, APID-012 → CD-015, APID-036 → CD-015, APID-019 → CD-019, APID-037 → CD-019, APID-017 → CD-021, APID-018 → CD-021, APID-029 → CD-021, APID-021 → CD-022, APID-022 → CD-022, APID-038 → CD-023, APID-024 → CD-026, APID-025 → CD-026, APID-026 → CD-026, APID-031 → CD-026, APID-032 → CD-027, APID-033 → CD-028, APID-034 → CD-029, APID-027 → CD-030, APID-030 → CD-031, APID-035 → CD-035 |
| SDEC | SDEC-008 → CD-003, SDEC-010 → CD-003, SDEC-015 → CD-008, SDEC-021 → CD-008, SDEC-026 → CD-008, SDEC-029 → CD-010, SDEC-011 → CD-011, SDEC-003 → CD-012, SDEC-004 → CD-012, SDEC-005 → CD-012, SDEC-006 → CD-012, SDEC-007 → CD-012, SDEC-001 → CD-013, SDEC-002 → CD-013, SDEC-009 → CD-013, SDEC-028 → CD-013, SDEC-037 → CD-014, SDEC-012 → CD-015, SDEC-017 → CD-021, SDEC-018 → CD-021, SDEC-019 → CD-021, SDEC-020 → CD-021, SDEC-022 → CD-021, SDEC-023 → CD-022, SDEC-024 → CD-022, SDEC-025 → CD-022, SDEC-027 → CD-026, SDEC-032 → CD-026, SDEC-033 → CD-026, SDEC-034 → CD-026, SDEC-013 → CD-030, SDEC-030 → CD-030, SDEC-031 → CD-030, SDEC-036 → CD-031, SDEC-014 → CD-032, SDEC-035 → CD-032, SDEC-016 → CD-033 |
| UXD | UXD-014 → CD-006, UXD-024 → CD-008, UXD-013 → CD-009, UXD-020 → CD-009, UXD-027 → CD-011, UXD-009 → CD-015, UXD-011 → CD-015, UXD-030 → CD-015, UXD-015 → CD-016, UXD-021 → CD-019, UXD-019 → CD-021, UXD-018 → CD-022, UXD-001 → CD-024, UXD-002 → CD-024, UXD-003 → CD-024, UXD-004 → CD-024, UXD-005 → CD-024, UXD-006 → CD-024, UXD-007 → CD-024, UXD-008 → CD-024, UXD-010 → CD-024, UXD-012 → CD-024, UXD-016 → CD-024, UXD-017 → CD-024, UXD-023 → CD-025, UXD-026 → CD-025, UXD-029 → CD-026, UXD-025 → CD-032, UXD-028 → CD-033, UXD-022 → CD-035 |
| REV | REV-006 → CD-009, REV-007 → CD-009, REV-009 → CD-011, REV-008 → CD-012, REV-010 → CD-012, REV-001 → CD-014, REV-005 → CD-015, REV-002 → CD-018, REV-004 → CD-019, REV-003 → CD-020 |
| GAP | GAP-01 → CD-014, GAP-05 → CD-015, GAP-02 → CD-018, GAP-04 → CD-019, GAP-03 → CD-020 |
| CONFLICT | CONFLICT-01 → CD-009, CONFLICT-02 → CD-009, CONFLICT-03 → CD-012 |
| UXAPI | UX-API-01 → CD-016, UX-API-02 → CD-017, UX-API-03 → CD-033, UX-API-04 → CD-033, UX-API-10 → CD-033, UX-API-06 → CD-034, UX-API-07 → CD-034, UX-API-09 → CD-034, UX-API-08 → CD-035, UX-API-05 → CD-036 |
| UXC | UX-C01 → CD-011, UX-C02 → CD-016, UX-C03 → CD-022 |
| FIND | MVP-001 → CD-001, OPS-002 → CD-001, BR-001 → CD-002, DATA-001 → CD-002, FR-004 → CD-002, FR-001 → CD-003, SEC-001 → CD-003, RBAC-001 → CD-004, RBAC-002 → CD-004, BR-002 → CD-005, BR-003 → CD-005, BR-004 → CD-006, BR-005 → CD-007, DATA-002 → CD-007, BR-006 → CD-008, INT-002 → CD-008, INT-003 → CD-008, INT-004 → CD-008, INT-001 → CD-009, PRIV-001 → CD-010, SEC-005 → CD-010, DATA-003 → CD-014, SEC-002 → CD-015, SEC-004 → CD-021, OPS-001 → CD-026, NFR-001 → CD-030, NFR-002 → CD-030, SEC-007 → CD-030, PRIV-002 → CD-031, AC-001 → CD-032, AC-002 → CD-032, SEC-003 → CD-032, SEC-006 → CD-032, FR-003 → CD-034, FR-002 → CD-034 |

Gate dan rencana perubahan versi/artefak ada pada [Documentation Reconciliation](DOCUMENTATION-RECONCILIATION.md). Kondisi dasar implementasi ada pada [Implementation Baseline](IMPLEMENTATION-BASELINE.md).
