# PendHub — Implementation Plan

Phase 10 · 6 Desember 2026 · Rencana implementasi berbasis keputusan Phase 09

## 1. Ringkasan dan batas produk

Mulai development dengan M00-BE-001 setelah tugas itu diotorisasi dan toolchain yang memenuhi baseline tersedia. Sasaran MVP adalah pengelolaan sekolah, portal akademik, SPMB dan CMS publik yang dapat dijalankan secara independen per sekolah. Delivery per capability, dengan bukti akses, integritas dan operasional pada setiap irisan.

Satu deployment dan **satu PostgreSQL privat per sekolah**, dengan sembilan domain logis. Backend modular monolith, feature/service/repository dan contract-first REST menentukan aturan bisnis. Tiga repo independen merilis artefaknya masing-masing. Dashboard dan website hanya mengakses kontrak. Template 01 adalah repo tersendiri, dengan konfigurasi branding berbasis manifest dan identitas template dikendalikan deployment. Workspace root untuk koordinasi dokumen. Tenant switching, global platform role, shared data plane, root Git/npm/monorepo, source import antarrepo, centralized mandatory runtime dan runtime template switching di luar cakupan.

[Implementation Baseline](IMPLEMENTATION-BASELINE.md) · [Consolidated Decisions](CONSOLIDATED-DECISIONS.md) · [Phase 09 reconciliation](DOCUMENTATION-RECONCILIATION.md) · [AGENTS](AGENTS.md) · [System Architecture](SYSTEM-ARCHITECTURE.md) · [Security Architecture](SECURITY-ARCHITECTURE.md) · [UI/UX Architecture](UI-UX-ARCHITECTURE.md)

## 2. Baseline stack

| Area | Pilihan disetujui |
| --- | --- |
| Backend | Node.js 24 LTS, Express, TypeScript strict, PostgreSQL, Prisma, Zod, JWT RS256, opaque refresh, Argon2id, TOTP, Helmet, Pino, OpenAPI 3.1, Swagger UI terkontrol, PostgreSQL jobs, Vitest, Supertest, npm. |
| Dashboard | React, TS strict, Vite, Mantine UI/Form/Charts, Tabler Icons, React Router, TanStack Query, Axios terpusat, Zod, Tiptap terbatas, Vitest, Playwright, npm. |
| Website | Next App Router, TS strict, Tailwind CSS, CSS custom properties, Lucide React, Native Fetch server-side, Server Components, SSR publication verification, Metadata API, restricted Next Image, Playwright, npm. |
| Operasional | Ubuntu/Linux LTS, Docker Compose, Caddy, private PostgreSQL, adapter S3-compatible, ClamAV pilot, separate Node worker, GitHub Actions, encrypted off-site backups dan school-controlled monitoring. |

Pin exact dependency versions per repo saat compatibility verification. Tinjau runtime/OS, peer dan native binary, lisensi, maintenance, release support serta security. One PostgreSQL worker queue dengan typed status domain. Redis, Kubernetes, Kafka, RabbitMQ, Elasticsearch dan microservices tidak menjadi dependency MVP.

## 3. Workspace yang diperiksa

CWD `D:\Project\singgle-tenant-school`. Inventaris awal 47 file, seluruhnya dokumentasi Markdown atau OpenAPI YAML, termasuk empat AGENTS. Ketiga direktori proyek sudah memiliki PRD, arsitektur, AGENTS dan docs. Pemeriksaan recursive mencakup hidden files. Tidak ada metadata Git, package.json, lockfile, source aplikasi, schema Prisma aktif, migration, actual env atau konfigurasi runtime. Rencana menganggap direktori existing perlu inisialisasi di tempat dengan menjaga dokumen.

Workstation memperlihatkan Node **22.19.0**, npm **10.9.3**, dan Git **2.40.1.windows.1** pada PATH. `docker` dan `psql` tidak ditemukan melalui `Get-Command`. Bukti ini menyangkut perintah yang tersedia di sesi tersebut. B24 menahan instalasi/build M00 bila Node 24 LTS belum tersedia untuk sesi implementasi. Tidak ada pemeriksaan kapasitas host, container, service DB atau port live pada Phase 10.

## 4. Strategi delivery

1. Inisialisasi independen per repo. Tegakkan batas HTTP/DB, manifest versi, auth, audit dan transaksi sebelum jalur yang menulis data.
2. Kerjakan irisan use case backend sampai transaction → contract → integration tests → consumer slice → E2E. Aktifkan operasi sensitif hanya setelah positive/negative authorization dan invariant tests lulus.
3. Mulai shell, components dan fixtures dashboard/website segera setelah M00 lokal. Gunakan DTO dari artifact. Integrasi real dimulai per capability dan dibuktikan terpisah.
4. Gunakan safe failure yang sudah disetujui saat scope kondisional tertahan. Release scope dicatat eksplisit. P0 yang masih memerlukan enforcement atau bukti tetap menjadi gate.
5. Prioritaskan core P0. Tetapkan QR/GPS, rapor PDF resmi, bulk promotion, ekspor besar, staff import, scheduled publication, notifikasi lanjutan dan template tambahan sesuai P1/baseline. Portal wali, native mobile, LMS, payroll, inventaris dan pembayaran termasuk P2 atau change request tersendiri.

## 5. Roadmap dan completion gates

Roadmap memakai milestone M00–M14. Entri pada satu milestone dapat mulai jika dependency task-nya terpenuhi. Urutan angka berfungsi untuk identitas, dengan irisan media, frontend dan staging bergerak sesuai DAG. Planned deliverables di bawah berlaku untuk sesi development yang diotorisasi.

| ID | Milestone | Entry | Scope dan deliverables | Verifikasi | Exit | Risiko | Stop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M00 | Initialization BE, DASH, WEB secara mandiri | Repo owner memastikan cwd dan docs, B24, tugas tiap repo diotorisasi | Package, TS strict, lint/formatter, test scripts, ignore/env example policy, build independen | Clean build/typecheck/test smoke per repo dan hash docs | Tiap repo yang selesai dapat dibuild sendiri, kandidat Phase 10 mulai BE | Toolchain Windows dan peer versions | Stop bila Node/engines tak kompatibel, file pengguna tertimpa, atau scope Git tidak jelas |
| M01 | Backend HTTP foundation dan artifact contract | M00 backend | App factory, config/limits/error, probe privat, bundle 2.0.0, Swagger terbatas | Supertest, OpenAPI strict, projection/dependency closure, private probe | Bootstrap/listener terpisah, startup invalid fail, DTO/error contract dipenuhi | Proxy dan workload verifikasi target | Stop bila health mengaku ready tanpa dependency atau docs privileged terbuka |
| M02 | Database foundation dan IAM seed | M00 backend, desain 0.2 dan disposable PostgreSQL | Prisma per tahap, custom constraints, role split, invariant, bootstrap owner dan synthetic fixtures | Fresh/upgrade/failed migration, constraint/FK/query, role isolation | Migrations repeatable dari kosong dan previous slice, rollback/restore validated pada dev | DDL lock, DB target dan runtime/migration grants | Stop bila history/FK/constraint hilang atau target real data |
| M03 | IAM, RBAC dan step-up | M01 HTTP + M02 IAM/seed | Login-MFA/refresh/recovery, user admin, guard, approval dan exact step-up | Concurrent last owner, grant/deny in transaction, token/key/CSRF/revoke dan step-up variants | Privileged mutasi eligible hanya melalui exact proof; fallback reauth aman menuju next slice | Provider mail/recovery, collision dan key custody | Stop membuka protected mutasi tanpa final owner/approval check |
| M04 | Identitas sekolah/people, roster dan impor | IAM. Roster menunggu assignment, impor menunggu enrollment dan scanned files | Master services, migration, state/links dan CSV gated | FK/unique/linkage, BOLA, positive allowed DTO, race/preview/rollback | Master scoped siap. Roster dan import ditutup setelah dependencies sendiri, teacher edits/correction hanya jika disetujui | CSV policy, field allowlist, proof handoff | Stop hanya branch yang perlu field, SOP atau bukti file yang belum ada |
| M05 | Histori dan domain akademik | M04 master inti terverifikasi, M03 approval, M02 rails | Term, master, curriculum, calendar, enrollment, effective assignment dan schedule | Active semester/curriculum seal, overlap/invariant tests, transfer/close/reopen race | Histori lama tidak berubah, authority period/assignment scoped dan jadwal tervalidasi | School package policy dan migration time | Stop jika transaksi menghapus history atau scope period melebar |
| M06 | Presensi siswa dan pegawai | M05 academic core/schedule; M04 HR; school policies pada jalur terkait | Sessions/roster, discovery, TX-06/07, verification/finalization, correction | Race, duplicate/retry, timezone, cross-midnight, expired/locked, independent correction | Self discovery dan mutation recheck, receipt dan histori terverifikasi | Shift, cuti, toleransi dan denominator | Stop pada transisi/label yang policy-nya belum disahkan |
| M07 | Nilai dan pelaporan | M05 enrollment/assignment untuk grading; M06 + M10/M09 hanya pada rekap atau audit yang memakai hasilnya | Draft, policy/review dan immutable grades, scoped reports/audit dan bounded export | Null vs 0, Decimal, bulk CAS, publish snapshots, scoped CSV dan retention checks | Nilai terbit dan report backend konsisten dengan histori, UI read verified snapshots | Rounding, remedial, timing load, denominator | Stop publikasi atau report yang membutuhkan school policy/evidence yang belum ada |
| M08 | Worker, karantina media dan gateway | Worker M01/02; upload M03 scoped auth; scanner verified sebelum consumer file | Domain jobs, adapter, quarantine, scan, private/public media dan revoke | File restriction, fail-closed, queued/crash, private download, revoked variants | Hanya file bersih/berizin digunakan, public delivery menunggu head dan provider gate yang berlaku | Production storage, cutoff stream dan scanner capacity | Stop promote file saat scanner/authorization tidak terbukti |
| M09 | CMS, manifest, publish dan preview | M03 scoped IAM dan M08 scan/private untuk editor. Approved public media untuk media-backed publication | Content/revisions, head/outbox, appearance and nav, safe public DTOs, scoped preview | Reviewer/authority, CAS, code/data boundaries, publication race dan 404/503 | Public projection mematuhi head, delivery ACK/purge terpisah, preview gate dipenuhi sebelum expose | HMAC, workload, ingress/provider | Stop publish bila approved asset/state invalid, stop preview bila trust target belum dibuktikan |
| M10 | SPMB | M03 account, M04 school/master, M08 private media, M05 enrollment untuk konversi | Period/pathway/mandates, applicant/docs, review, quota, evidence, conversion | Identity duplicates/mandate, last seat, no leak, atomic/idempotent convert | Aplikasi dan keputusan scoped. Konversi hanya bila verifikasi wajib terpenuhi | Form, identity matching, bukti, recovery | Stop affected application/conversion branch jika aturan wajib belum cukup |
| M11 | Dashboard | M00 dashboard untuk UI shell; contract bundle untuk adapter; backend task per feature untuk live integration | AppShell, Axios/auth, role portals, tables/forms, academic, SPMB, CMS/media, accessibility | Vitest, contract pin, Playwright per role, manual a11y and error states | DB-AC/UAC relevan lulus untuk planned release scope, fixture-only sebagai evidence terpisah | Dependency per layar, blocked policy dan browser behavior | Stop inference permission dari client atau unblock aksi tanpa backend proof |
| M12 | Website Template 01 | M00 website untuk design system; public bundle untuk DTO; M09 head dan public outputs per page | App Router shell, website pages, template tokens, SEO, preview/noindex, revocation | Public contract, status HTTP, CSP/content, keyboard, responsive, privacy dan CWV | WEB-AC sesuai scope, public data aman, preview isolated, 404/503 fail-safe | Published school content, allowlisted assets, target reliability | Stop serving unknown/stale head, fake identity, atau unscoped preview |
| M13 | System integration dan security verification | Integrated slice, staging candidate dari M14-OPS-001, school fixture policy | Pin matrix, PRD/ST/UAC evidence, load, security, restore/rollback and drills | 40 functional, 63 security, relevant UX, performance dan production evidence candidates | Evidence per test/version, applicable unresolved High/Critical keep release blocked | Target infra, production absence, missing policy | Stop candidate approval bila evidence applicable belum tersedia |
| M14 | Deployment readiness, candidate dan release | Packaging mulai setelah fondasi backend, repo kandidat mandiri. Final release setelah M13 dan sign-off | Independent build artifacts, staged checks, Compose/Caddy plan, migration/rollback dan school handover | Artifact/smoke, environment isolation, restore, post-migration support serta rollback drill | Version pin/secrets/backup/monitoring lengkap, sign-off dan izin deployment aktual | Support window, privacy, provider, ekspektasi operasional | Stop production release bila consent/legal/provider/ops gates atau explicit authorization belum terpenuhi |

**Bukti gate.** Task **IMPLEMENTED** memiliki diff dan invariant yang terkait. **VERIFICATION_PENDING** berarti ada implementation evidence dan bukti target/dependency masih kurang. **VERIFIED** memerlukan checks yang dipersyaratkan dan evidence bisa ditinjau. Kesiapan produksi dinilai lewat M14 berdasarkan versi dan scope release yang disetujui.

## 6. Dependency graph

```mermaid
flowchart LR
  BE0["M00 BE"] --> HTTP["M01 HTTP + contract artifact"]
  BE0 --> DB["M02 DB + IAM seed"]
  HTTP --> AUTH["M03 IAM + exact protected workflow"]
  DB --> AUTH
  HTTP --> JOB["M08 worker / media foundations"]
  DB --> JOB
  AUTH --> PEOPLE["M04 people + school core"]
  PEOPLE --> ACADEMIC["M05 term, enrollment, assignment, jadwal"]
  AUTH --> ACADEMIC
  AUTH --> MEDIA["M08 quarantine → scan → scoped gateway"]
  JOB --> MEDIA
  ACADEMIC --> DATT["M06 student attendance"]
  PEOPLE --> WATT["M06 staff attendance"]
  ACADEMIC --> WATT
  ACADEMIC --> GRADE["M07 grading"]
  DATT --> RPT["M07 scoped reports/exports"]
  WATT --> RPT
  GRADE --> RPT
  MEDIA --> RPT
  ACADEMIC --> CSV["M04 import + roster completion"]
  MEDIA --> CSV
  AUTH --> CMS["M09 CMS, manifest, head dan outbox"]
  MEDIA --> CMS
  CMS --> PRIV["M09 preview/delivery verified"]
  PEOPLE --> ADM1["M10 SPMB configuration dan intake"]
  MEDIA --> ADM1
  ADM1 --> ADM2["M10 review, quota dan conversion"]
  ACADEMIC --> ADM2
  WATT --> AUD["M07 audit/history tail"]
  DATT --> AUD
  GRADE --> AUD
  CMS --> AUD
  D0["M00 DASH"] --> DSHELL["M11 dashboard shell"]
  W0["M00 WEB"] --> WSHELL["M12 website components"]
  HTTP --> DSHELL
  HTTP --> WSHELL
  DSHELL --> DASH["M11 live feature integrations"]
  AUTH --> DASH
  RPT --> DASH
  CSV --> DASH
  CMS --> DASH
  PRIV --> DASH
  ADM2 --> DASH
  AUD --> DASH
  WSHELL --> WEB["M12 public live/SEO + scoped preview"]
  CMS --> WEB
  PRIV --> WEB
  ADM1 --> WEB
  HTTP --> STAGE["M14 backend packaging/staging"]
  DB --> STAGE
  DASH --> DC["M14 dashboard candidate"]
  WEB --> WC["M14 website candidate"]
  STAGE --> QA["M13 integrated tests/security"]
  DC --> QA
  WC --> QA
  QA --> REL["M14 final release gate"]
  Policy(["School policy and lawful data conditions"]) -.-> DATT
  Policy -.-> WATT
  Policy -.-> GRADE
  Policy -.-> ADM2
  Provider(["Scanner / storage / ingress evidence"]) -.-> MEDIA
  Provider -.-> PRIV
  Provider -.-> REL
  Legal(["Legal, backup/restore and release authorization"]) -.-> REL
```

Garis solid menunjukkan prerequisite desain untuk penggunaan yang digambarkan. Garis putus menunjukkan kondisi eksternal/school sebelum jalur terkait tersedia. Detail ordering yang dapat diperiksa adalah kolom Dependen pada backlog. `M08-MEDIA-002` menyediakan file bersih privat untuk imports, intake SPMB dan CMS. Public media gateway dipakai live setelah head dan revocation terintegrasi. M05-ACA-003 bergantung pada M05-ACA-001, M05-ACA-002 dan capability master siswa terverifikasi dari M04-STUDENT-001 (checkpoint bf9d504). Setelah enrollment terverifikasi, M04-STUDENT-001 dapat menutup self profile dan filter kelas/semester. M04-STUDENT-002 mengikuti M05-ACA-003 dan M05-ACA-004. M04-IMPORT-001 tetap mengikuti syarat scanned media dan B21. Audit history reader menyusul domain publisher. M14 packaging bisa mendahului M13, sementara persetujuan release M14 menyusul M13.

**Jalur penentu urutan.** Fondasi BE → HTTP/DB → IAM → people/academic → grading/presensi/rekap dan IAM/DB → media → CMS/website atau admissions/conversion → candidate → M13 → release. Cabang aktual yang paling panjang bergantung pada kapasitas, kesiapan sekolah dan provider. Belum ada estimasi kalender. Prefer urutan pembuktian IAM, academic history, file boundaries dan publication head sebelum menambah volume fitur.

**Paralel dan soft dependency.** Pilihan komponen dan desain shell tidak menunggu runtime backend. Setelah artifact tersedia, dashboard membuat centralized Axios, forms dan tabel dengan fixtures, website menyiapkan public adapters, renderer dan design tokens. Live integration per task memakai real semantics yang sama sejak akses sampai error/receipt. Media minimal tidak menunggu grading. Phase changes pada API/DB dicatat via approval/change control. Safety parity dan rollback adalah dependency yang mengikat consumer release.

## 7. Integrasi dan distribusi kontrak

M01-BE-003 menerbitkan canonical/public artifacts immutable, versi, SHA-256 manifest, release notes, allowed compatibility matrix dan fixtures sintetis dari pipeline backend. Artifact Phase 09 **2.0.0**, OpenAPI 3.1, wire **`/api/v1`**. Public bundle adalah closure eksak dari 20 public operations. Canonical tetap sumber perubahan.

Dashboard menyimpan snapshot canonical yang direview bersama manifest atau mengambilnya melalui verified release registry/cache saat mengubah pin, lalu dapat dibuild dari checkout sendiri. Website menyimpan atau mengambil public-only snapshot dengan cara setara. Private preview/integration memakai hanya DTO scoped dari jalur internal sesuai [panduan integrasi Website](pendhub-profile_theme1/docs/API-INTEGRATION.md), dengan artifacts/build separation dan server credentials. Opsi generated TypeScript types melalui review tool/generator dan drift proof. Pilihan default types lokal typed adapters mengikuti artifact yang dipin, tanpa relative imports backend. Pada setiap perubahan kontrak jalankan schema/example validation, compare consumers, stale pin detection dan semver review. Backend release menyatakan kompatibilitas, smoke lintas versi dijalankan sebelum rollout consumer. Artifact publik bebas DTO privat.

## 8. Database migration strategy

Pilih **hybrid foundational schema lalu migration per domain**. Full initial schema membuat release capability tergantung 102 model sejak awal, memperbesar review dan DDL footprint. Incremental murni dapat mengulang guards/roles dan membuat FK anchor hilang. Hybrid membuat anchor global minimum (users untuk FK, grant/owner seed, audit dan idempotency) sambil membuat migration kecil bersesuaian dengan use case. Worker/job, media, academics, content dan SPMB masuk saat dependencies tercukupi. Seluruh 102 proposed tables, 185 FK dan 36 enum tetap baseline desain 0.2. P1 tanpa demand tetap deferred, dengan review FK sebelum menunda entity yang ternyata dipakai oleh P0.

Dalam M04 buat master pegawai sebelum school identity dengan optional principal FK. Sertakan academic_settings saat parent semesters tersedia pada M05, sebelum endpoint settings live. Buat pasangan FK sirkular seperti CMS current draft/revision dalam satu migration dependency group. Untuk IAM, urutkan user, audit dan privilege records sebelum proof yang merujuk workflow. FK opsional tetap ditegakkan setelah migration sukses. Pakai urutan create anchor, add checked dependencies, backfill terukur, validate/activate. Confirm topology tiap slice dari [Prisma Draft](pendhub-backend/docs/database/PRISMA-SCHEMA-DRAFT.md), [ERD](pendhub-backend/docs/database/ERD.md), [Dictionary](pendhub-backend/docs/database/DATA-DICTIONARY.md) dan [Invariants](pendhub-backend/docs/database/DATABASE-INVARIANTS.md). Daftar sembilan domain dan semua tabel ada di backlog backend.

Prisma schema dan reviewed custom SQL bekerja bersama untuk composite FK, enum/state checks, non-overlap/exclusion ranges, partial uniques, atomic owner and quota, audit append-only, monotonic version counters dan fences. Gunakan single migration writer, role terpisah dari runtime/worker, immutable migrations yang sudah diterapkan dan transactional migration ketika semantik DB mengizinkan. Simulasikan clean install, upgrade from previous slice, failed migration recovery, lock budgets/query plans, seed rerun dan ability to restore. Lindungi enrollment/assignment historis, attendance snapshots, grade snapshots dan proof digest. Gunakan forward fix atau restore rehearsal, expand/contract untuk perubahan kompatibilitas, tanpa schema reset terhadap data sekolah.

## 9. Security sejak capability dibuat

M01–02 menegakkan secure config, private probes, redaksi, sanitized envelopes, request budgets, role DB dan invariants. M03 mewajibkan login/MFA, RS256/JWT validation, safe refresh, CSRF dan revoke. CD-011 mengikat proof berumur pendek pada user, sesi, target, operasi, versi, exact fingerprint dan approval terkait. Gunakan digest dan konsumsi sekali bersama perubahan dan last-owner guard. Terapkan scope/approval pada setiap writer. CD-012 menahan collision classifier sampai proof binding terbukti dan memakai safe reauth bila outcome ambigu. M04–07 menjaga object/field scope, effective assignment/period, idempotency, versions, historis dan bounded reports. M08 menegakkan file boundary dan scanner fail-closed sebelum consumer boleh memakai berkas. M09 menerapkan Content Security Policy, typed nodes, safe links, HMAC/workload verification, scoped preview, verified head/tombstone dan separate purge evidence. M10 menegakkan private admissions, mandat, kuota dan konversi atomik. M11/M12 menjaga session/cache isolation dan proyeksi publik. M13/M14 membuktikan supply chain, privacy, restore, incident response dan anti-defacement pada target.

[Control catalog](pendhub-backend/docs/security/SECURITY-CONTROLS.md) · [Threat model](pendhub-backend/docs/security/THREAT-MODEL.md) · [API security matrix](pendhub-backend/docs/security/API-SECURITY-MATRIX.md) · [Test plan](pendhub-backend/docs/security/SECURITY-TEST-PLAN.md)

| Control canonical | Task implementasi/verifikasi |
| --- | --- |
| CTRL-001 Edge dan TLS | M01-BE-001, M14-OPS-001 |
| CTRL-002 Password dan reset | M03-AUTH-001, M03-AUTH-002 |
| CTRL-003 JWT verifier dan rotation | M03-AUTH-001, M13-QA-002 |
| CTRL-004 Refresh family atomik | M03-AUTH-001, M03-AUTH-005, M11-DASH-002 |
| CTRL-005 CSRF dan cookie scope | M03-AUTH-001, M11-DASH-002 |
| CTRL-006 Live session dan revoke | M03-AUTH-001, M03-AUTH-004 |
| CTRL-007 TOTP enrollment dan step-up | M03-AUTH-002, M03-AUTH-004, M11-DASH-005 |
| CTRL-008 Recovery independen | M03-AUTH-002 |
| CTRL-009 Scoped authorization | M03-AUTH-003, M04-STUDENT-002, M05-ACA-004, M11-DASH-004 |
| CTRL-010 Field allowlists dan DTO | M04-STUDENT-001, M04-STUDENT-002, M09-CMS-004, M10-ADM-001, M12-WEB-002 |
| CTRL-011 Exact approval dan last owner | M03-AUTH-004, M11-DASH-005 |
| CTRL-012 Validation dan query budget | M01-BE-001, M04-IMPORT-001 |
| CTRL-013 Typed content dan CSP | M09-CMS-001, M11-DASH-015, M12-WEB-006 |
| CTRL-014 Safe outbound dan file paths | M08-MEDIA-001, M12-WEB-002, M12-WEB-007 |
| CTRL-015 Anti-abuse budgets | M01-BE-001, M03-AUTH-001, M06-ATT-002, M10-ADM-002 |
| CTRL-016 Idempotency fences | M02-DATA-001, M06-ATT-002, M10-ADM-004 |
| CTRL-017 Academic integrity | M05-ACA-003, M05-ACA-004, M06-ATT-004, M07-GRADE-002 |
| CTRL-018 Admission integrity | M10-ADM-003, M10-ADM-004 |
| CTRL-019 Upload intent dan quarantine | M08-MEDIA-001 |
| CTRL-020 Scanner dan privacy boundary | M08-MEDIA-002, M10-ADM-002 |
| CTRL-021 Private download dan export | M08-MEDIA-002, M07-RPT-002 |
| CTRL-022 Public media revoke | M08-MEDIA-003, M12-WEB-007 |
| CTRL-023 Publish dan cache fail-safe | M09-CMS-002, M09-CMS-004, M12-WEB-003 |
| CTRL-024 Preview isolation | M09-CMS-005, M11-DASH-016, M12-WEB-011 |
| CTRL-025 Signed event dan workload | M09-CMS-005, M12-WEB-011, M14-OPS-001 |
| CTRL-026 Audit dan minimisasi log | M01-BE-001, M02-DATA-001, M07-RPT-003 |
| CTRL-027 DB role isolation | M02-DATA-001, M14-OPS-001 |
| CTRL-028 Secrets dan key custody | M03-AUTH-001, M14-OPS-001 |
| CTRL-029 Browser dan admin docs | M01-BE-002, M11-DASH-002 |
| CTRL-030 Privacy dan lifecycle data | M10-ADM-004, M12-WEB-009, M14-OPS-002 |
| CTRL-031 Defacement prevention dan detection | M09-CMS-002, M12-WEB-006, M13-QA-002 |
| CTRL-032 Host dan container isolation | M14-OPS-001 |
| CTRL-033 Registrar, DNS dan TLS custody | M14-OPS-002 |
| CTRL-034 Supply chain integrity | M01-BE-003, M14-OPS-001, M14-DASH-001, M14-WEB-001 |
| CTRL-035 Backup dan restore | M13-QA-002, M14-OPS-002 |
| CTRL-036 Incident containment | M13-QA-002, M14-OPS-002 |
| CTRL-037 Release assurance | M13-QA-001, M14-OPS-002 |
| CTRL-038 Authorization browser hygiene | M11-DASH-002, M11-DASH-019 |
| CTRL-039 Worker fencing dan isolation | M08-JOB-001, M09-CMS-002 |
| CTRL-040 Versioned sensitive mutations | M02-DATA-001, M03-AUTH-004, M05-ACA-001, M07-GRADE-001 |
| CTRL-041 Artifact egress dan mail | M03-AUTH-002, M07-RPT-002, M08-MEDIA-002 |
| CTRL-042 School-owned alerting dan integrity evidence | M13-QA-002, M14-OPS-002 |

## 10. Testing strategy dan evidence

| Lapisan | Check yang menjadi gate capability |
| --- | --- |
| Backend | Unit untuk policy, serialization, validation dan transitions. Service/repository integration memakai disposable PostgreSQL dan actual constraints. Supertest untuk envelope/schema/error, authorization positives dan denied scope/fields, users/worker boundaries, transaction rollback, concurrency dan replay. |
| Dashboard | Vitest components/forms, typed client and version conflicts. Real backend fixtures untuk browser lifecycle, refresh race, privilege/caches, Playwright per role plus keyboard/focus/mobile/WCAG checks. |
| Website | Validate DTO dan renderer/token logic, SSR status/revocation, preview no-store/noindex, head/cache race dan SEO. Playwright real API for published/withdrawn/stale states. Manual a11y checks. |
| Sistem | Contract version mismatch, E2E cross repo, authorization matrix per actor/object/field, delivery/purge, load, DB restore, migration upgrade, rollout/rollback dan incident drill. |

Evidence fixture menggunakan synthetic users for allowed and denied roles, different scopes, actor revocation dan prior historical data. Setiap jalur transaksi kritis memiliki success, stale, replay, race dan rollback tests yang relevan. Log redacted dengan run ID, fixture/source version, command/CI link, environment, expected vs observed dan owner. Kode yang dibuat dan bukti test dinilai terpisah. Release candidate run M13 mengagregasi bukti dari milestone delivery. Gate yang belum tersedia dicatat per scenario, dengan negative/deny tests pada alur yang tertahan.

### 40 acceptance skenario PRD

| Skenario | Fixture/intensi dari PRD | Task pembuktian |
| --- | --- | --- |
| BE-AC-01 | Satu SCHOOL_OWNER aktif | M03-AUTH-004 |
| BE-AC-02 | Operator mempunyai approval untuk satu exact change dan request belum kedaluwarsa | M03-AUTH-004 |
| BE-AC-03 | Akun privileged memiliki sesi aktif pada dua tab | M03-AUTH-001, M03-AUTH-004, M11-DASH-003 |
| BE-AC-04 | Siswa A bukan pemilik data siswa B; guru hanya mendapat assignment serta field tertentu | M04-STUDENT-002, M11-DASH-006 |
| BE-AC-05 | Siswa sudah memiliki nilai/presensi di kelas A dan guru A memiliki riwayat assignment | M05-ACA-003, M05-ACA-004, M06-ATT-002, M07-GRADE-002 |
| BE-AC-06 | Semester sudah ditutup | M05-ACA-001, M07-GRADE-001 |
| BE-AC-07 | Siswa eligible dan sesi OPEN | M06-ATT-002, M11-DASH-009 |
| BE-AC-08 | Sesi belum buka, sudah tutup, batal, atau hari libur tanpa pengecualian | M06-ATT-001, M06-ATT-002 |
| BE-AC-09 | Staf mempunyai jadwal kerja eligible dan catatan terkunci | M06-ATT-003, M06-ATT-004 |
| BE-AC-10 | Nilai sumber telah terbit dan bobot/policy berversi | M07-GRADE-001, M07-GRADE-002 |
| BE-AC-11 | Tersisa satu kursi dan satu identitas mungkin memiliki dua aplikasi | M10-ADM-003, M10-ADM-004 |
| BE-AC-12 | Pendaftar berizin dan fixture dokumen valid, berbahaya, serta scanner tidak tersedia | M08-MEDIA-002, M10-ADM-002 |
| BE-AC-13 | Editor belum memiliki permission publish dan revisi CMS berisi input berisiko | M09-CMS-001, M09-CMS-002, M11-DASH-015 |
| BE-AC-14 | Batch CSV berisi duplikat, atau data berubah sejak preview | M04-IMPORT-001, M11-DASH-012 |
| BE-AC-15 | Website menampilkan konten terbit dan memiliki cache | M09-CMS-002, M08-MEDIA-003, M12-WEB-003 |
| BE-AC-16 | Build kandidat, backup DB/media/config dan matriks versi tersedia | M13-QA-002, M14-OPS-001 |
| BE-AC-17 | Sekolah menerima akses registrar, hosting, backup/kunci dan runbook | M14-OPS-002 |
| BE-AC-18 | Ada dua owner aktif dan ada dua tindakan dengan prasyarat administratif yang sah, masing-masing menonaktifkan satu owner | M03-AUTH-004 |
| DB-AC-01 | Akun privileged aktif dan ada dua tab | M03-AUTH-001, M11-DASH-002, M11-DASH-003 |
| DB-AC-02 | Operator mengajukan akun istimewa dan approval mencakup exact change tertentu | M03-AUTH-004, M11-DASH-005 |
| DB-AC-03 | Guru memiliki satu assignment dan siswa A memiliki data sendiri | M04-STUDENT-002, M11-DASH-006 |
| DB-AC-04 | Siswa eligible, respons pertama check-in hilang | M06-ATT-002, M11-DASH-009 |
| DB-AC-05 | Staf masuk pada jadwal sah | M06-ATT-003, M11-DASH-010 |
| DB-AC-06 | Siswa berganti kelas, guru pengganti mendapat assignment, dan nilai lama terbit | M05-ACA-003, M05-ACA-004, M07-GRADE-002, M11-DASH-008, M11-DASH-011 |
| DB-AC-07 | Import preview berisi conflict row atau import sah telah diverifikasi | M04-IMPORT-001, M11-DASH-012 |
| DB-AC-08 | Dua pendaftar berebut satu tempat dan dokumen milik satu pendaftar bersifat privat | M10-ADM-003, M10-ADM-004, M08-MEDIA-002, M11-DASH-013, M11-DASH-014 |
| DB-AC-09 | Konten draft dan warna valid telah disimpan, pengguna lain hanya memiliki hak edit | M09-CMS-001, M09-CMS-003, M11-DASH-015, M11-DASH-016 |
| DB-AC-10 | Logo privat, warna invalid, atau pasangan warna tidak memenuhi kontras | M08-MEDIA-003, M09-CMS-003, M11-DASH-016 |
| DB-AC-11 | Publikasi ditarik dan revalidation tertunda | M09-CMS-002, M12-WEB-003, M11-DASH-016 |
| DB-AC-12 | API 503 atau versi record sudah berubah | M11-DASH-002, M11-DASH-006, M11-DASH-011, M11-DASH-012 |
| WEB-AC-01 | Template pertama dan backend kompatibel, identitas sekolah tersedia | M12-WEB-004, M12-WEB-013 |
| WEB-AC-02 | Backend memakai kontrak v1 dan satu template terpasang | M01-BE-003, M12-WEB-002, M12-WEB-013 |
| WEB-AC-03 | Draft warna/logo dan konten ada, dengan satu token berizin dan satu token expired/out-of-scope | M09-CMS-005, M12-WEB-011 |
| WEB-AC-04 | Warna di luar kontrak atau media logo tidak approved diterima dari respons uji | M09-CMS-003, M12-WEB-004, M12-WEB-007 |
| WEB-AC-05 | Artikel terbit dan sitemap, canonical, OG serta redirect terverifikasi | M12-WEB-006, M12-WEB-010 |
| WEB-AC-06 | Aset approved telah muncul pada hero dan varian gambar ter-cache | M08-MEDIA-003, M12-WEB-003, M12-WEB-007 |
| WEB-AC-07 | API origin tidak tersedia dan salinan publik aman tidak dapat dipastikan | M12-WEB-003, M12-WEB-010 |
| WEB-AC-08 | Renderer menerima fixture konten berbahaya, event signature invalid/replay, atau URL remote di luar izin | M09-CMS-001, M09-CMS-005, M12-WEB-006, M12-WEB-011 |
| WEB-AC-09 | Akun pendaftar dan dokumen privat ada di backend | M10-ADM-001, M12-WEB-008 |
| WEB-AC-10 | Monitoring aktif pada staging dan sekolah memiliki akses serta runbook | M12-WEB-013, M14-WEB-001, M14-OPS-002 |

### 63 skenario security

| Skenario canonical | Operation/lingkungan | Task verifikasi | Kondisi |
| --- | --- | --- | --- |
| ST-001 SQL binding | listStudents getAuditReport | M04-STUDENT-001, M07-RPT-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-002 Stored content safety | saveCmsDraft getPublicPage | M09-CMS-001, M09-CMS-004 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-003 Reflected output | listPublicArticles | M09-CMS-004 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-004 DOM rendering | getScopedPreview | M09-CMS-005 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-005 CSRF dan origin | login refreshSession logout | M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-006 JWT signature | getMe | M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-007 JWT expiry | getMe | M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-008 JWT issuer dan audience | getMe | M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-009 JWT algorithm | getMe | M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-010 Revocation live | getMe revokeOwnSession | M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-011 Refresh collision | refreshSession probeRefreshSession | M03-AUTH-001 | B01: assert safe reauth. Uji cabang collision bila binding disahkan. |
| ST-012 Confirmed refresh misuse | refreshSession | M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-013 MFA issuance dan challenge | login verifyMfaChallenge confirmMfaEnrollment | M03-AUTH-001, M03-AUTH-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-014 Password reset | forgotPassword resetPassword | M03-AUTH-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-015 Lost refresh response | refreshSession probeRefreshSession | M03-AUTH-001 | B01: safe reauth saat successor tidak bisa dibuktikan. |
| ST-016 Cross-tab dan logout | logoutAllSessions refreshSession revokeOwnSession | M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-017 TOTP dan recovery | verifyMfaChallenge recoverMfa requestAccountRecovery | M03-AUTH-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-018 Object-level matrix | getStudent getEmployee getEnrollment getStaffAttendanceRecord getOfficerApplication getMediaAsset getAsyncOperation | M04-STUDENT-001, M04-HR-001, M05-ACA-003, M06-ATT-003, M10-ADM-003, M08-MEDIA-002, M08-JOB-002, M13-QA-001 | B04: generic poll tetap ditolak. Negative scope pada semua surfaces yang aktif. |
| ST-019 Field-level matrix | getAssignedStudent updateStudent saveBulkGradeEntries | M04-STUDENT-002, M04-STUDENT-001, M07-GRADE-001 | B02: teacher fields denied sampai allowlist disetujui. |
| ST-020 Protected privilege workflow | createPrivilegeRequest approvePrivilegeRequest rejectPrivilegeRequest executePrivilegeRequest | M03-AUTH-004 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-021 Student privacy | getMyStudentProfile listAssignedStudents listStudentGuardians | M04-STUDENT-001, M04-STUDENT-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-022 Mass assignment | updateUser updateStudent updateApplicationDraft saveCmsDraft | M03-AUTH-003, M04-STUDENT-001, M10-ADM-002, M09-CMS-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-023 Unauthorized grade mutation | upsertDraftGradeEntry saveBulkGradeEntries | M07-GRADE-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-024 Unpublished grade | listMyPublishedGrades getStudentGradeReport | M07-GRADE-002, M07-RPT-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-025 Last owner concurrency | disableUser removeUserRole executePrivilegeRequest | M03-AUTH-004, M03-AUTH-003 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-026 Check-in concurrency | checkInStudent checkInStaff checkOutStaff finalizeStudentAttendance | M06-ATT-002, M06-ATT-003, M06-ATT-004 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-027 Quota concurrency | decideAdmissionApplication | M10-ADM-003 | B09/B22: school-approved identity dan quota fixtures. |
| ST-028 Unique conversion | convertAdmissionApplication | M10-ADM-004 | B05/B09: mandatory verification tidak bisa dilewati. |
| ST-029 Invalid upload | createUploadIntent uploadMediaBytes completeMediaUpload | M08-MEDIA-001, M08-MEDIA-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-030 Scanner outage | completeMediaUpload getMediaScanStatus approvePublicMedia | M08-MEDIA-002, M08-MEDIA-003 | B11: uji fail closed dan batas kapasitas scanner. |
| ST-031 Private download | downloadPrivateMedia getPublicMedia | M08-MEDIA-002, M08-MEDIA-003 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-032 Unsafe URL policy | saveCmsDraft saveNavigationDraft | M09-CMS-001, M09-CMS-003 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-033 Outbound network boundaries | getPublicMedia | M08-MEDIA-003 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-034 Safe file path | uploadMediaBytes downloadReportExport | M08-MEDIA-001, M07-RPT-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-035 CMS publication authority | publishCmsContent unpublishCmsContent | M09-CMS-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-036 SPMB access scope | getMySelectionResult listOfficerApplicationDocuments downloadPrivateMedia | M10-ADM-004, M10-ADM-003, M08-MEDIA-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-037 CMS lifecycle integrity | publishCmsContent rollbackCmsContent getPublicPage | M09-CMS-002, M09-CMS-004 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-038 Preview isolation | createPreviewGrant handoffWebsitePreview getScopedPreview | M09-CMS-005, M12-WEB-011, M11-DASH-016 | B13: preview verified ingress atau fail closed. |
| ST-039 Preview reuse | redeemPreviewGrant revokePreviewGrant | M09-CMS-005 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-040 HMAC validation dan replay | receivePublicationEvent | M09-CMS-005 | B13: workload/handoff dan replay proof pada target. |
| ST-041 Revocation cache | unpublishCmsContent revokeMedia getPublicPublicationHead getPublicMedia | M09-CMS-002, M08-MEDIA-003, M12-WEB-003, M12-WEB-007 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-042 Public DTO dan audit redaksi | getPublicSchool getPublicAdmissions listPublicSitemap listAuditEvents | M09-CMS-004, M10-ADM-001, M07-RPT-003 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-043 Event reorder dan purge evidence | receivePublicationEvent recordPublicationPurge getPublicationSynchronization | M09-CMS-005, M09-CMS-002 | B13: delivery ACK tidak dianggap bukti purge. |
| ST-044 Swagger dan HTTPS | Verifikasi sistem | M01-BE-002, M14-OPS-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-045 Internal route dan health | getLiveness getReadiness getScopedPreview | M01-BE-002, M09-CMS-005 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-046 Abuse limit | login registerApplicant checkInStudent createReportExport | M03-AUTH-001, M10-ADM-002, M06-ATT-002, M07-RPT-002, M01-BE-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-047 Shared school Wi-Fi | login checkInStudent checkInStaff | M03-AUTH-001, M06-ATT-002, M06-ATT-003, M13-QA-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-048 Defacement drill | unpublishCmsContent rollbackCmsContent getPublicPage recordPublicationPurge | M09-CMS-002, M09-CMS-004, M09-CMS-005, M13-QA-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-049 Infra dan database role isolation | Verifikasi sistem | M02-DATA-001, M14-OPS-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-050 Supply chain dan patch | Verifikasi sistem | M14-OPS-001, M14-DASH-001, M14-WEB-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-051 Key rotation | getMe receivePublicationEvent | M03-AUTH-001, M09-CMS-005, M13-QA-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-052 Fresh step-up enforcement | reauthenticate approvePrivilegeRequest rejectPrivilegeRequest executePrivilegeRequest suspendUser reactivateUser disableUser revokeUserSessions | M03-AUTH-004, M11-DASH-005 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-053 DB invariants dan state race | transferEnrollment finalizeStudentAttendance publishGrades commitStudentImport | M05-ACA-003, M06-ATT-002, M07-GRADE-002, M04-IMPORT-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-054 Password policy dan resource | activateAccount changePassword login | M03-AUTH-002, M03-AUTH-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-055 Revoked role dan receipt | getMe checkInStudent getAsyncOperation downloadReportExport | M03-AUTH-001, M06-ATT-002, M08-JOB-002, M07-RPT-002 | B04: denied pada polling generik yang belum tersedia. |
| ST-056 Browser dan CSRF headers | getCsrfContext handoffWebsitePreview | M03-AUTH-001, M09-CMS-005, M11-DASH-002, M12-WEB-011 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-057 CSV dan exports | createReportExport downloadReportExport getStudentImportPreview commitStudentImport | M07-RPT-002, M04-IMPORT-001 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-058 Website degradasi dan SEO | getPublicPublicationHead listPublicSitemap getPublicAppearance | M09-CMS-002, M09-CMS-004, M09-CMS-003, M12-WEB-003, M12-WEB-010 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-059 Deploy, DNS, TLS dan rollback | Verifikasi sistem | M14-OPS-001, M14-OPS-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-060 Logging dan evidence integrity | listSecurityEvents listAuditEvents | M07-RPT-003 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-061 Availability burst dan worker | createReportExport completeMediaUpload getReadiness | M07-RPT-002, M08-MEDIA-002, M01-BE-002 | Skenario canonical, evidence per versi dan lingkungan. |
| ST-062 Backup restore dan privacy | Verifikasi sistem | M13-QA-002, M14-OPS-002 | Evidence restore dan privacy gate masing-masing. |
| ST-063 Production security gate | Verifikasi sistem | M14-OPS-002 | Release evidence lengkap, tidak waive unresolved Critical/High. |

### 39 skenario UX

| Kriteria | Layar | Task pembuktian |
| --- | --- | --- |
| UAC-001 Navigasi berbasis capability | D-OVERVIEW D-PORTALHOME | M11-DASH-004 |
| UAC-002 Multi-role | D-OVERVIEW D-CLASSES | M11-DASH-004, M11-DASH-006 |
| UAC-003 Direct URL unauthorized | D-DENIED D-STUDENT | M11-DASH-001, M11-DASH-006 |
| UAC-004 Tindakan unauthorized | D-STUDENT D-GRADEAPPROVAL | M11-DASH-006, M11-DASH-011 |
| UAC-005 MFA challenge | D-LOGIN D-MFA | M11-DASH-003 |
| UAC-006 Step-up exact intent | D-PRIVILEGEDETAIL | M11-DASH-005 |
| UAC-007 Sesi kedaluwarsa | D-LOGIN D-ACCOUNT | M11-DASH-003 |
| UAC-008 Protected operation blocked | D-USER D-PRIVILEGEDETAIL | M11-DASH-005 |
| UAC-009 Check-in mobile | D-SELFCHECKIN | M11-DASH-009 |
| UAC-010 Duplicate attendance retry | D-SELFCHECKIN D-SELFWORK | M11-DASH-009, M11-DASH-010 |
| UAC-011 Session expired atau closed | D-SELFCHECKIN | M11-DASH-009 |
| UAC-012 Grade draft dan nol | D-GRADEBOOK | M11-DASH-011 |
| UAC-013 Grade submission | D-GRADEBOOK | M11-DASH-011 |
| UAC-014 Grade publication | D-GRADEAPPROVAL D-SELFGRADES | M11-DASH-011 |
| UAC-015 Version conflict | D-GRADEBOOK D-CMSEDIT D-STUDENT | M11-DASH-011, M11-DASH-015, M11-DASH-006 |
| UAC-016 Nilai terbit siswa | D-SELFGRADES | M11-DASH-011 |
| UAC-017 Privasi pendaftar | D-APPLICATION D-ADMISSIONDETAIL W-ADMISSIONS | M11-DASH-013, M11-DASH-014, M12-WEB-008 |
| UAC-018 Upload pending scan | D-MEDIA D-APPLICATION | M11-DASH-016, M11-DASH-013 |
| UAC-019 Upload rejected | D-MEDIADETAIL D-APPLICATION | M11-DASH-016, M11-DASH-013 |
| UAC-020 Klasifikasi media | D-MEDIA D-APPEARANCE | M11-DASH-016 |
| UAC-021 Format HEX | D-APPEARANCE | M11-DASH-016 |
| UAC-022 Kontras appearance | D-APPEARANCE W-HOME | M11-DASH-016, M12-WEB-004 |
| UAC-023 Template read-only | D-APPEARANCE | M11-DASH-016 |
| UAC-024 Preview isolation | D-APPEARANCE W-PREVIEW | M11-DASH-016, M12-WEB-011 |
| UAC-025 Draft versus publish | D-CMSEDIT W-ARTICLE | M11-DASH-015, M12-WEB-006 |
| UAC-026 Sinkronisasi gagal | D-PUBLICATION | M11-DASH-016 |
| UAC-027 Konten dicabut | W-ARTICLE W-GALLERY W-NOTFOUND | M12-WEB-006, M12-WEB-007, M12-WEB-003 |
| UAC-028 API atau head outage | W-UNAVAILABLE D-REPORT | M12-WEB-003, M11-DASH-012 |
| UAC-029 Validasi CSV | D-IMPORT | M11-DASH-012 |
| UAC-030 Ekspor besar provisional | D-REPORT D-EXPORT | M11-DASH-012 |
| UAC-031 Keyboard dan focus | D-GRADEBOOK D-PRIVILEGEDETAIL W-HOME | M11-DASH-011, M11-DASH-005, M12-WEB-004 |
| UAC-032 Error form aksesibel | D-APPLICATION D-APPEARANCE | M11-DASH-013, M11-DASH-016 |
| UAC-033 Navigasi mobile dan zoom | D-PORTALHOME W-HOME | M11-DASH-004, M12-WEB-004 |
| UAC-034 Kuota dan konversi | D-ADMISSIONDETAIL | M11-DASH-014 |
| UAC-035 Audit dan alert | D-AUDIT D-PUBLICATION | M11-DASH-017, M11-DASH-016 |
| UAC-036 SEO dan alias | W-ARTICLE W-SITEMAP W-PREVIEW | M12-WEB-006, M12-WEB-010, M12-WEB-011 |
| UAC-037 Izin koreksi independen | D-CORRECTIONS D-SELFWORK | M11-DASH-010 |
| UAC-038 Histori transfer | D-ENROLL D-STUDENT | M11-DASH-008, M11-DASH-006 |
| UAC-039 Aksi owner terakhir | D-USER D-PRIVILEGEDETAIL | M11-DASH-005 |

## 11. Performance dan operasional

Baseline desain: **2.000 siswa, 200 guru/staf, 200 pengguna serentak**. Read API p95 **<500 ms**, write **<800 ms** pada workload API representatif, dengan ukuran dataset, concurrency, warm-up, durasi, environment, status/error rate dan assertion dicatat. Upload/expensive exports diukur terpisah. Target availability **99,5% per bulan**, **RPO ≤24 jam**, **RTO ≤4 jam**, dashboard dan website **WCAG 2.2 AA**. Website target p75 LCP ≤2,5 detik, INP ≤200 ms, CLS ≤0,1 dan Lighthouse Mobile ≥90 untuk sampel halaman. Ukur CWV/real-device dengan profil yang representatif dan catat keterbatasan staging. Semua angka adalah target desain.

- M02/M05: compare FK/index/check plan, synthetic school data dan effective assignment/history queries. Selidiki plans, slow queries dan lock waits sebelum menambah index.
- M03/M06: login burst, school shared-network budget, single-owner/refresh constraints, attendance bursts, duplicate retry dan close race.
- M07/M10: bulk grading, null/precision, quota concurrency, transaction retries, queue-saturation and scoped reporting.
- M08/M09/M12: upload set ukuran/type representatif, scan concurrency/latency/update/outage, revoked active streams dan public traffic/head verification. Catat split services/body cache. Jaga consistency saat load.
- M13/M14: mixed workflow candidate, alerting, RPO/RTO dari restore isolated DB/media/manifest, rollback dan status publik. Growth optimizations memerlukan measured bottleneck dan review. 

## 12. Development workflow dan Git

Untuk setiap task: baca AGENTS yang berlaku, periksa cwd/repo dan user changes, baca sumber canonical relevan, cek prerequisite/blocker, inspeksi source, buat rencana singkat, implementasi scope yang diotorisasi, jalankan checks, review diff/security, sinkronkan dokumentasi terdampak, laporkan bukti dan stop pada batas task. Jangan auto-advance. Pertahankan dokumen saat scaffold. Jangan mencatat bukti sebelum command/test sukses.

Git independen tiap repo. Rekomendasi small team: trunk `main`, short-lived `feature/<task-id>-<slug>` atau `fix/<slug>`, PR kecil, PR review dan branch protection dengan per-repo required checks apabila remote diotorisasi. Opsi `develop` hanya jika parallel release line yang nyata membutuhkannya. Commit convention `feat`/`fix`/`docs`/`test` bila disepakati. Independent SemVer release tags dan release notes dengan artifacts, compatibility, upgrade dan rollback evidence. Remote URL, access dan signing milik repo masing-masing. Git initialization, remote creation, commit, push, deployment dan beberapa operasi terpisah mengikuti izin pengguna.

## 13. Workstation Windows

Recommendation: Node 24 LTS dan npm native per repo di PowerShell. Gunakan `npm.cmd` bila policy PowerShell tidak menjalankan script shim. Gunakan Git native ketika repo authorized. PostgreSQL disposable melalui Docker Desktop bila sudah tersedia dan diizinkan, atau native local PostgreSQL dengan test DB/credentials terpisah bila Docker tidak tersedia. Prefer gunakan Docker/Linux service untuk parity ClamAV dan S3-compatible storage dalam lingkungan dev. Ketika scanner dev belum bisa diverifikasi, gunakan isolated mocks hanya untuk tests transport, dan jangan menyatakan alur serving file siap. DB prod tetap Linux/private. Tidak ada requirement konfigurasi Windows baru pada Phase 10.

| Layanan lokal | Port awal usulan | Catatan |
| --- | --- | --- |
| Backend API | 4100 | Loopback, `/api/v1`, probes zona privat. |
| Vite dashboard | 5173 | Proxy same-origin `/api/v1` ke backend, browser gunakan origin dashboard. |
| Next website | 3000 | Native Fetch di server, preview integration private. |
| PostgreSQL dev/test | 55432 / 55433 | Boleh satu instance test disposable dengan DB/role terpisah, atau ports terpisah sesuai isolasi. |
| S3-compatible dev | 4900 / 4901 | API/console loopback, credentials dev beda dari sekolah. |
| ClamAV dev | 43310 | Bind internal/private, host port hanya jika adapter lokal membutuhkannya. |
| Local proxy opsional | 4443 | Pakai hanya untuk uji HTTPS/cookie/ingress parity, tanpa melemahkan cookie baseline. |

Periksa listeners yang sudah ada dan pilih port bebas sebelum start. Sediakan node process independen, schema env typed, contoh env aman per project, synthetic fixtures dan namespace pengujian. Perkirakan resource berdasarkan build, PostgreSQL, ClamAV DB signatures/reload, Docker/Playwright browsers, images dan cache/test DB. Sebagai titik awal estimasi perangkat, 16 GB RAM dan ruang kosong 30 GB membantu menjalankan stack lokal, dengan kebutuhan aktual diukur sebelum menjalankan semuanya. Jalankan services per slice jika host terbatas.

## 14. CI/CD independen

| Repo | PR dan merge | Candidate dan release |
| --- | --- | --- |
| Backend | `npm ci`, lint/format, typecheck, unit/Supertest, Prisma validate dan migration clean/upgrade against disposable PostgreSQL, contract/reference/examples/projection checks, build, dependency/secret scans | Build image, release contract bundle/checksum, provenance, staging verification, explicit deploy gate |
| Dashboard | `npm ci`, lint, typecheck, Vitest, manifest/pin compatibility, build, secret/dependency scans, a11y/E2E di test env | Independent artifact, staging same-origin smoke, consumer compatibility and rollback proof |
| Website | `npm ci`, lint, typecheck, public-only artifact proof, rendering/SEO/revocation tests, build, scans, Playwright | Independent artifact/image, public head/media and preview smoke per authorized target |

GitHub Actions per repo setelah authorized. Ordinary PR tidak memakai production credentials. Least-privilege CI, isolated untrusted PR jobs, constrained artifact signatures, protected environments dan separate school approval for production. Runtime deployment secret ownership remains school-side. Repo consumers build tanpa workspace parent.

## 15. Release plan dan go/no-go

Siapkan version matrix dan candidate images per repo. Deploy staging sesuai izin, pakai synthetic fixture dan private health probes. Validasi Docker Compose topology, Caddy/TLS, DB/worker private, secret refs, scanner/storage/workload provider dan monitoring sekolah. Backup sebelum migrasi terkait dan ukurkan restore ke target terisolasi. Gunakan urutan preflight → backup → single migrator → backend/worker checks → compatible dashboard/website → smoke/auth/public head/rollback probes. Kalau upgrade bermasalah, aktifkan rollback aplikasi saat kompatibel dengan schema, atau jalankan restore/fix-forward yang telah divalidasi. Revocation, cache dan publication proof tetap berlaku saat rollback.

Go hanya dengan acceptance P0 applicable, bukti security dengan **zero unresolved Critical/High**, performance, WCAG, restore, rollback, tabletop/incident drill, signed legal/provider/school consent dan operational handover. Handover mencakup registrar/hosting access, backup/key custody, health/alerts, runbooks, maintenance windows dan school monitoring. Quarantined uploads, exact privileged proof dan known/unknown public state diuji pada candidate. Production data dan deployment aktual menunggu otorisasi eksplisit dan privacy/legal gates. 

## 16. Blocker register

| ID | Keputusan | Milestone | Task | Severity | Status | Pemilik | Bukti | Resolusi | Fallback aman | Scope tertahan |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B01 | CD-012 | M03 M11 M13 | M03-AUTH-005 M11-DASH-002 M13-QA-002 | TINGGI | DEFERRED | IAM + Security | Binding kuat, classifier dan browser multi-tab/lost-response tests sebelum membuka cabang collision | Review dan evidence sebelum branch diaktifkan | Digest-only rotation dan safe reauth disetujui untuk MVP. Single-flight dan koordinasi tab tetap di backlog dashboard. | Collision dan revocation otomatis berdasarkan confirmed reuse |
| B02 | CD-015 | M04 M11 | M04-STUDENT-003 M11-DASH-018 | TINGGI | BLOCKED | Akademik sekolah + Data privacy | Positive allowlist, purpose, effective assignment dan field tests | School approval dan typed contract | Minimum scoped roster read | Edit master siswa oleh guru |
| B03 | CD-020 | M04 M11 | M04-STUDENT-004 M11-DASH-021 | TINGGI | BLOCKED | Sekolah + Privacy | SOP reviewer, field scope, minimisasi, SLA dan delivery trace | Handoff terverifikasi dan disetujui | Profil self read tersedia, CTA koreksi tertahan | Request koreksi profil |
| B04 | CD-019 | M08 M11 | M08-JOB-002 M11-DASH-012 | TINGGI | BLOCKED | Backend + Security | Typed correlation, purpose, ownership dan expiry/revoke/result checks | Endpoint diotorisasi dan dibuktikan | Polling status domain | Generic getAsyncOperation |
| B05 | CD-018 CD-029 | M10 M11 | M10-ADM-004 M11-DASH-013 M11-DASH-014 | TINGGI | CONDITIONAL | Panitia dan sekolah | Policy effective, verifier dan referensi bukti, keputusan/receipt scope dan TX-15 | School sign-off serta storage/verification mendukung bukti yang diwajibkan | Model confirmation existing jika cukup, tahan transisi jika mandatory proof kurang | Verify/convert bergantung bukti |
| B06 | CD-027 | M06 M11 | M06-ATT-003 M11-DASH-010 | TINGGI | CONDITIONAL | HR sekolah | Shift, cross-midnight, libur dan leave policy dengan fixture | Policy berversi dan persetujuan operasional | Tahan shift/leave yang belum disahkan | Jadwal, tindak lanjut staf |
| B07 | CD-027 | M06 M07 M11 | M06-ATT-001 M06-ATT-002 M06-ATT-003 M07-RPT-001 M11-DASH-009 M11-DASH-010 | TINGGI | CONDITIONAL | Akademik + HR sekolah | Siswa: toleransi dan finalisasi dari revisi policy, kalender serta roster eligible final. Pegawai: keputusan pilot masih diperlukan | School approval, expected totals, dan verifikasi rilis | Implementasi siswa dengan fixture yang disetujui; jadwal dan kebijakan pegawai tetap gated | Status dan rekap pegawai yang bergantung policy |
| B08 | CD-028 | M07 M11 | M07-GRADE-001 M07-GRADE-002 M07-RPT-001 M11-DASH-011 | TINGGI | CONDITIONAL | Kurikulum sekolah | Policy snapshot, precision/rounding serta remedial rules | Disahkan dan dibuktikan per versi | Draft fixture terkontrol, publish/report lawfully verified only | Kalkulasi dan publikasi policy-dependent |
| B09 | CD-029 | M10 M11 | M10-ADM-003 M10-ADM-004 M11-DASH-014 | TINGGI | CONDITIONAL | Panitia + Privacy | Matching, false matches, manual review scope dan consent | School validates rules and unique conversion proof | Assisted review jika disahkan, hold ambiguous identity | Identitas, kuota dan konversi |
| B10 | CD-021 CD-026 | M08 M11 M12 M13 M14 | M08-MEDIA-003 M11-DASH-016 M12-WEB-007 M13-QA-002 M14-OPS-002 | TINGGI | CONDITIONAL | Ops sekolah + Privacy | Provider private ACL/network, residency, credentials, availability dan restore | Provider produksi memenuhi kontrak, policy dan runtime gates | Adapter dev/pilot dan data sintetis | Storage produksi dan publish asset |
| B11 | CD-021 CD-026 | M08 M13 M14 | M08-MEDIA-002 M13-QA-002 M14-OPS-002 | TINGGI | CONDITIONAL | Ops + Security | Signatures, isolation, load/latency, timeout dan failure tests | ClamAV pilot layak pada target atau verified approved adapter | Quarantine fail closed | Pemakaian berkas tanpa successful verdict |
| B12 | CD-021 CD-030 | M08 M12 M13 M14 | M08-MEDIA-003 M12-WEB-007 M13-QA-002 M14-OPS-002 | TINGGI | CONDITIONAL | Ops + Security | Measured cutoff for active streams, gateway/CDN evidence | Owner menyetujui dan target dibuktikan | Block new/retried revoked reads immediately sesuai head, stop feature release bila stream gate applicable | Stream production SLO |
| B13 | CD-022 CD-030 | M09 M11 M12 M13 M14 | M09-CMS-005 M11-DASH-016 M12-WEB-011 M13-QA-002 M14-OPS-002 | TINGGI | CONDITIONAL | Security + Hosting | Audience/issuer/ingress, per-instance HMAC rotation, replay, primary head dan separate purge | Verify on target before enabling preview and delivery channels | Preview tertahan, public 503 bila head tak terverifikasi | Preview/workload dan delivery/purge |
| B14 | CD-031 | M12 M14 | M12-WEB-009 M14-OPS-002 | TINGGI | CONDITIONAL | Legal + Privacy sekolah | Retention schedule, deletion/legal hold dan backup lifecycle | Sign-off dan evidence suspend/delete/restore | Synthetic data saja | Pemrosesan data nyata |
| B15 | CD-031 | M12 M14 | M12-WEB-009 M14-OPS-002 | TINGGI | CONDITIONAL | Legal + Privacy sekolah | Lawful processing per purpose, notice dan processing register | Lawful basis dan notice disetujui | Synthetic data saja | Data sekolah produksi |
| B16 | CD-031 | M12 M14 | M12-WEB-009 M14-OPS-002 | TINGGI | CONDITIONAL | Legal + Sekolah | Applicability, guardian consent capture dan withdrawal flow | Policy dan evidence sah untuk alur terkait | Synthetic data, jangan collect data anak nyata | Pemrosesan yang mensyaratkan consent |
| B17 | CD-021 CD-031 | M12 M14 | M12-WEB-009 M14-OPS-002 | TINGGI | CONDITIONAL | Legal + Ops | Vendor/data jurisdiction, disclosure, transfer agreements | Approved provider and transfer policy | Local synthetic pilot | Cross-border production transfer |
| B18 | CD-031 CD-032 | M13 M14 | M13-QA-002 M14-OPS-002 | TINGGI | CONDITIONAL | Legal + Incident owner | Notification obligations, contacts dan timed exercise | Sign-off dan tabletop evidence | Draft runbooks and synthetic drills | Production incident response approval |
| B19 | CD-026 CD-030 CD-032 | M13 M14 | M13-QA-002 M14-OPS-002 | TINGGI | CONDITIONAL | Ops sekolah + QA | Supported runtime/version window, rate budgets, paging, rollback dan restore proof | Test target and approve support and ownership | Candidate only dan configurable limits | Rilis produksi |
| B20 | CD-003 CD-013 CD-030 | M03 M10 M11 M14 | M03-AUTH-002 M10-ADM-002 M11-DASH-003 M11-DASH-013 M14-OPS-002 | TINGGI | CONDITIONAL | IAM + Ops + Sekolah | Trusted delivery/recovery channel, SOP verifikasi independen, key lifecycle dan anti-enumeration evidence | Sekolah menyetujui SOP recovery dan membuktikan provider resmi pada target rilis | Delivery sintetis untuk tes. Aktivasi scoped dan enrollment owner bootstrap menjadi baseline backend. | Implementasi pemulihan independen. Kanal live untuk undangan dan reset adalah gate rilis. |
| B21 | CD-034 | M04 M11 | M04-IMPORT-001 M11-DASH-012 | SEDANG | CONDITIONAL | Data sekolah + QA | Required columns, encoding, row bounds, parser/API parity dan preview fixtures | Approve versioned CSV template dan import policy | No upload/commit outside verified format | CSV template dan produksi impor |
| B22 | CD-029 | M10 M11 M12 | M10-ADM-001 M10-ADM-002 M11-DASH-013 M11-DASH-014 M12-WEB-008 | TINGGI | CONDITIONAL | Panitia + Product + Privacy | Period, pathways, forms/fields, enrollment deadlines dan public projection | Configuration sign-off dan private/public evidence | School configuration empty/closed state | Pendaftaran live dan public SPMB schedule |
| B23 | CD-033 CD-034 CD-036 | M07 M11 M12 | M07-RPT-001 M11-DASH-004 M11-DASH-017 M12-WEB-004 | SEDANG | CONDITIONAL | Product + Privacy + Backend | Approved projection/field allowlist dan source métrik | Contract update authorized plus consumer tests | Existing authorized metrics, published self result, no public stats | Metrik/statistik atau detail baru saja |
| B24 | CD-023 CD-024 CD-025 CD-026 | M00 M01 M14 | M00-BE-001 M00-DASH-001 M00-WEB-001 M14-OPS-001 | TINGGI | CONDITIONAL | Repo owners | Node 24 LTS, lockfile and runtime/peer/OS compatibility, allowed setup | Verify per repo before pinning and building | Mulai pemeriksaan read-only, pause install sampai runtime sesuai | Scaffolding dan dependency pin per repo |

## 17. Complexity dan tracker

Sizing relatif: XS untuk perubahan sempit, S untuk slice kecil, M untuk use case standar, L untuk invariant/cross-boundary integration, XL untuk pekerjaan yang harus dipilah menurut capability. Semua tugas saat ini XS–L. Workflow atomic owner, enrollment, attendance, grade publish dan quota/conversion diuji sebagai satu efek transaksi, walaupun task preparation, enrollment/media prerequisites dan consumer terpisah. High-risk: M03-AUTH-004, M05-ACA-001/003, M06-ATT-002/003, M07-GRADE-002, M08-MEDIA-002/003, M09-CMS-002/005, M10-ADM-003/004, M12-WEB-003/011 dan M13–14 stage gates. Ukur throughput sesudah slice pertama, tanpa jadwal kalender dari ukuran relatif.

Bedakan **eligibility** backlog (READY, NOT_STARTED, CONDITIONAL, BLOCKED, DEFERRED) dan **status bukti** tracker (NOT_STARTED, IN_PROGRESS, IMPLEMENTED, VERIFICATION_PENDING, VERIFIED, BLOCKED, DEFERRED). READY bisa memulai preflight dalam sesi authorized. NOT_STARTED menunggu dependencies normal. CONDITIONAL memerlukan bukti atau approval per scope. BLOCKED belum boleh diaktifkan. DEFERRED menunggu prioritas baru. Tracker per repo mencatat dependency, evidence implementasi dan tests, blocker dan remaining work.

Progress terverifikasi = jumlah task VERIFIED pada scope release yang disetujui ÷ jumlah task dalam scope release, termasuk conditional dan blocked P0 yang masih diwajibkan. DEFERRED di luar denominator. Track jumlah implemented tanpa verifikasi dan blocked secara terpisah. Milestone verified hanya jika semua task/gate yang diwajibkan untuk scope milestone selesai dan artifact/test evidence dapat ditelusuri. Saat ini **0 task VERIFIED**.

| Repo | Total | READY | NOT_STARTED | CONDITIONAL | BLOCKED | DEFERRED |
| --- | --- | --- | --- | --- | --- | --- |
| Backend | 52 | 1 | 28 | 17 | 4 | 2 |
| Dashboard | 23 | 0 | 11 | 9 | 2 | 1 |
| Website | 16 | 0 | 10 | 5 | 0 | 1 |
| Total | 91 | 1 | 49 | 31 | 6 | 4 |

## 18. First implementation assignment · M00-BE-001

Prompt siap salin untuk sesi Development. 

```markdown
Anda bertugas mengerjakan PendHub Development **M00-BE-001 — Inisialisasi paket backend** pada `D:\Project\singgle-tenant-school\pendhub-backend`. Targetnya satu paket Node/TypeScript backend yang dapat dipasang, dibangun, dan diuji secara independen. Instruksi ini berlaku untuk satu tugas tersebut.

**Rujukan.** Baca AGENTS.md yang berlaku, AGENTS.md backend, ARCHITECTURE.md, PRD-BACKEND.md, dan baris M00-BE-001 pada docs/DEVELOPMENT-BACKLOG.md. Gunakan Implementation Baseline Phase 09 bila workspace root tersedia. Baseline minimum tetap Node.js 24 LTS, npm, TypeScript strict, backend modular monolith Express pada M01, serta OpenAPI artifact 2.0.0 dengan wire `/api/v1`. Patuhi task boundary dan jaga dokumen yang sudah ada.

**Preflight.** Periksa working directory, `git status` jika ada repo, hidden files, `node --version` dan versi npm. Inventaris atau hash dokumen yang sudah ada. Node yang ditemukan saat Phase 10 adalah 22.19.0. Cari runtime 24 LTS yang sudah tersedia dan berwenang digunakan. Jika tidak ada, laporkan blocker sebelum instalasi paket dan smoke checks. Pemasangan Node global, perubahan Windows, akses produksi, dan perubahan remote di luar otorisasi ini. Periksa engines, peer requirements, maintenance, lisensi, dan kerentanan deps minimal dengan dokumentasi atau metadata registry resmi. Pin versi yang kompatibel di lockfile. Paket runtime yang belum dipakai ditunda ke task penggunaannya.

**Pekerjaan yang diizinkan.** Tambahkan atau sesuaikan `package.json`, `package-lock.json`, `.gitignore`, konfigurasi TypeScript, konfigurasi lint/formatter/test, dan file TypeScript smoke minimal di backend saja. Buat paket `private` dengan Node 24 engine, strict mode, target/module resolution selaras dengan runtime, dan perintah `lint`, `format:check`, `typecheck`, `test`, dan `build`. Gunakan Vitest untuk satu smoke check yang menunjukkan toolchain berjalan. Tambahkan `start` atau `dev` hanya setelah ada entry point backend yang nyata pada M01. Instal dependency minimal pada repo backend setelah preflight lulus. Jika dokumentasi env dibutuhkan, catat kebijakan dan contoh aman tanpa credential aktual. Ignore dependency folder, output build, coverage, file env berisi secret, dan artefak lokal seperti log. Pertahankan PRD, arsitektur, AGENTS, dan seluruh docs, termasuk OpenAPI.

**Batas.** Tahap ini mengecualikan bootstrap Express, route bisnis, autentikasi, consumer lain, Prisma/schema/migration, database, seed, Docker, CI provider, deployment, remote, commit, dan push. Git lokal hanya boleh diinisialisasi bila pengguna memberi izin terpisah untuk folder backend. Jika repo sudah ada, pertahankan history dan perubahan pengguna. Workspace root, dashboard, dan website harus bebas perubahan dari tugas ini.

**Verifikasi dan selesai.** Jalankan install/reproduksi lockfile yang relevan, `npm run lint`, `npm run format:check`, `npm run typecheck`, `npm test`, dan `npm run build` dalam backend memakai Node 24. Di PowerShell boleh memakai `npm.cmd`. Periksa bahwa build/runner benar-benar mengeksekusi check yang dimaksud, lockfile cocok, dan dokumen awal utuh. Cek diffs atau bandingkan inventaris bila Git belum ada. Hentikan langkah yang bergantung bila runtime kurang, compatibility gagal, registry ditolak, terjadi konflik file pengguna, atau perlu perubahan scope secara material. Laporkan file dan versi terpilih, commands dan hasil aktual, bukti preservasi dokumen, blocker bila ada, serta status DoD. Selesai ketika paket independen clean-build/typecheck/test dan semua pemeriksaan yang berlaku lulus. Akhiri sesi setelah laporan M00-BE-001.
```

## 19. Readiness dan dokumen kerja

**READY WITH CONDITIONS.** Perencanaan selesai. M00-BE-001 siap dimulai dari preflight saat ditugaskan eksplisit. Instalasi dan build bergantung pada Node 24 LTS serta kompatibilitas yang dibuktikan. Scope-domain gates terbuka untuk pekerjaan independen yang memenuhi prerequisites. Hasil fase ini berupa empat dokumen dan structural validation.

- [Backend Development Backlog](pendhub-backend/docs/DEVELOPMENT-BACKLOG.md)
- [Dashboard Development Backlog](pendhub-dashboard/docs/DEVELOPMENT-BACKLOG.md)
- [Website Development Backlog](pendhub-profile_theme1/docs/DEVELOPMENT-BACKLOG.md)

## 20. Hasil verifikasi Phase 10

| Pemeriksaan aktual | Hasil |
| --- | --- |
| Workspace dan perubahan | 47 file awal identik menurut SHA-256. Empat dokumen baru, 51 file akhir. Empat AGENTS tersedia. Metadata Git, manifest paket, lockfile dan source aplikasi tidak ditemukan. |
| Artefak API dan coverage | Kedua YAML lolos duplicate-key dan validasi referensi. Artifact 2.0.0, OpenAPI 3.1, wire /api/v1. 347 operasi canonical dan 20 publik terpetakan, 578 schema canonical dan 647 contoh valid, closure publik terdiri dari 85 referensi komponen dan sama dengan subset canonical. |
| Database | Sembilan domain, 102 tabel desain, 185 FK dan 36 enum diverifikasi. Daftar tabel sama antara draft 0.2, ERD, Dictionary dan backlog backend. |
| UI dan traceability | 68 layar dashboard + 19 layar website yang ditelusuri Phase 09 = 87. Backlog website juga mencakup dua utility routes, W-PORTAL dan W-SITEMAP. Total 63 reusable components di katalog. Semua 40 PRD acceptance, 63 security scenarios, 39 UX acceptance, dan 42 security controls dipetakan. Register mempertahankan 36 canonical decisions dan 222 ID asal. |
| Urutan dan status | 15 milestone, 91 tugas dan 24 blocker. Task IDs, dependency closure, urutan tanpa cycle, status, safe gates, link lokal dan tracker diperiksa terhadap dokumen. Security prerequisites media, IAM/step-up, publication dan enrollment terhubung ke consumer terkait. |
| Batas bukti | Verifikasi struktural menggunakan Python/PyYAML/JSON Schema. Belum ada aplikasi, migration, CI runtime, staging, load, browser run, restore atau production evidence. Kesiapan runtime mengikuti tugas yang nanti diotorisasi. |
