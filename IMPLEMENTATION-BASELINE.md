# PendHub — Implementation Baseline

Baseline konsolidasi 0.2 · Phase 09 · 5 Desember 2026 · **READY WITH CONDITIONS**

## 1. Scope produk

PendHub adalah School Management System, portal akademik, SPMB, dan CMS website sekolah. P0 mempertahankan akun/izin, profil institusi, siswa dan pegawai, periode dan histori akademik, presensi siswa dan pegawai, grading, laporan, SPMB, CMS, media, appearance, website, audit, security dan pemulihan. Tiga PRD **1.1** serta keputusan produk **DEC-01–DEC-11** menjadi baseline yang diwarisi dari Phase 03. Persetujuan Phase 09 dan kondisi berlaku tercatat pada Consolidated Decisions.

## 2. Arsitektur tetap

Satu backend dan satu PostgreSQL untuk tiap sekolah, dengan sembilan domain logis dalam DB tersebut. Dashboard dan website dirilis secara independen. Backend modular monolith menggunakan feature/service/repository patterns, REST contract-first, scope authorization di server dan event outbox. Template Next.js berdiri sendiri. Operator mengubah konten dan branding sesuai manifest terpasang. Produk mengecualikan tenant management, shared data plane, global platform role, runtime template switching, dan ketergantungan wajib pada runtime milik developer.

## 3. Stack yang disetujui

| Area | Baseline berlaku | Bukti sebelum pin atau rollout |
| --- | --- | --- |
| Backend · CD-013/023 | Node.js 24 LTS, Express, TypeScript strict, PostgreSQL, Prisma, Zod, JWT RS256 dan opaque refresh, Argon2id, TOTP, Helmet, Pino, OpenAPI 3.1 dan Swagger UI terkontrol, PostgreSQL-backed jobs, Vitest, Supertest, npm. | Intersect engines, native binary dan OpenSSL, PostgreSQL support, JOSE/key lifecycle, lock behavior, upload dan queue adapter. |
| Dashboard · CD-024 | React, TypeScript strict, Vite, Mantine UI/Form/Charts, Tabler Icons, React Router, TanStack Query, Axios terpusat, Zod, Tiptap dengan schema terbatas, Vitest, Playwright, npm. Same-origin API proxy dan access token in-memory. | Verify peer dependencies, charts, AbortSignal, upload progress, refresh coordination dan accessibility. |
| Website · CD-025 | Next.js App Router, TypeScript strict, Tailwind CSS, CSS custom properties, Lucide React, Native Fetch, Server Components, SSR untuk mutable head checks, Metadata API, Next Image terbatas, Playwright, npm. | Verify Next/React dan runtime, image optimizer sesuai revocation, SSR no-store/head gate, CSP dan accessibility. |
| Infrastruktur · CD-026 | Linux LTS, Docker dan Compose, Caddy, PostgreSQL privat, S3-compatible storage adapter, ClamAV untuk pilot, worker Node independen, GitHub Actions, backup off-site terenkripsi dan monitoring school-controlled. | Provider produksi, support windows, private ingress/roles, capacity, scanner latency/updates/fail-closed, restore dan proof publikasi. |

Kandidat canonical dan public artifact **4.0.0** hasil keputusan periode awal M04 memakai OpenAPI **3.1.0**. Kandidat M03 menggunakan **3.0.0**. Artefak Phase 09 **2.0.0** adalah referensi desain sebelumnya. Wire tetap `/api/v1`. Exact majors/minors dan adapter khusus mengikuti verifikasi kompatibilitas, lisensi, maintenance, security dan platform target. Review dokumentasi upstream konsisten dengan Node 24 sebagai baseline. Lacak prasyarat saat pin melalui [Node LTS](https://nodejs.org/en/about/previous-releases), [Prisma system requirements](https://www.prisma.io/docs/orm/reference/system-requirements), [Vite](https://vite.dev/guide/) dan [Next.js](https://nextjs.org/docs/app/getting-started/installation).

## 4. Standar implementasi

Root [AGENTS.md](AGENTS.md) dan instruksi lokal tiap repo berlaku setelah closure. Artifact pin, scope policy dan deployment per sekolah harus dapat diverifikasi secara independen.

## 5. Tanggung jawab dan distribusi artefak

| Proyek | Pemilik |
| --- | --- |
| `pendhub-backend` | Domain behavior, schema/transaction, policy, canonical OpenAPI, derived public subset, ops/audit/backup. Publikasikan artifact immutable dengan version/digest dan release compatibility. |
| `pendhub-dashboard` | React portal/admin, kontrak integrasi canonical yang dipin dan feature-local UI. Role context hanya UX. |
| `pendhub-profile_theme1` | Next.js Template 01, public OpenAPI yang dipin, SSR/publication gate dan jalur internal preview/revalidation. |
| Workspace root | Referensi lintas proyek, source ownership dan keputusan. Build atau runtime tiap proyek tetap independen. |

## 6. MVP dan pengurangan kompleksitas

Jumlah artefak menunjukkan cakupan desain. Prioritas implementasi ditentukan oleh capability P0, dependency dan bukti keamanan. Pertahankan business invariant; pilih cut yang dapat ditutup tanpa menggandakan entity atau menghilangkan requirement.

| Domain sesuai Phase 05 | Entity P0 inti | Operasi P0 representatif | Layar inti | Supporting infrastructure | P1 / penyederhanaan |
| --- | --- | --- | --- | --- | --- |
| Identitas, sesi, akses | users, auth_sessions, refresh_rotations, account_tokens, MFA, user_roles, role_permissions, privilege_requests/decisions, school_guards | login, verifyMfaChallenge, refreshSession, getMe, getRolePermissions, revokeOwnSession; seven protected actions gated | D-LOGIN, D-MFA, D-USERS, D-PRIVILEGEDETAIL, D-SESSIONS | Same-origin, audit, secrets dan school recovery | No additional auth engine. No special SSO or tenant administration. |
| Sekolah dan master orang | school_identities, academic_settings, students, guardians, student_guardians, student_status_events, employees, employment_periods | listStudents, getStudent, updateStudent (gated), listEmployees, getSchoolSettings, listAssignedStudents | D-STUDENTS, D-STUDENT, D-EMPLOYEE, D-SETTINGS, D-ROSTER | Scope queries and version provider | No parallel student profile DB, teacher write manual gate, durable correction case conditional |
| Akademik | academic_years, semesters, period_changes, grade_levels, class_groups, subjects, class_subjects, curricula/junctions, enrollments, assignments, schedule/occurrence and guards | listSemesters, activateSemester, reopenSemester, createEnrollment, transferEnrollment, listTeachingAssignments, listScheduleOccurrences | D-PERIODS, D-CURRICULUM, D-CALENDAR, D-ASSIGN, D-SCHEDULE, D-ENROLL, D-REOPEN | Historical integrity and time-zone-aware queues not mandatory for every schedule read | Rooms/groups as configured; no calendar microservice or duplicate curriculum stores |
| Presensi siswa dan staf | student and staff attendance policies/sessions/records, work_schedules, attendance_corrections | openStudentAttendanceSession, checkInStudent, checkInStaff, checkOutStaff, finalizeStudentAttendance, approveStaffAttendanceCorrection serta listMyEligibleStudentAttendanceSessions dan listMyCurrentStaffAttendanceOccurrences | D-ATTENDANCESESSION, D-SELFCHECKIN, D-SELFWORK, D-WORKMANAGE, D-CORRECTIONS | Snapshot and server clock, exact retry, school holiday/shift policy | No extra roster copy for new discovery, QR/GPS deferred |
| Penilaian | grading policies/version/components, gradebooks, assessments, student_grade_entries, grade_submissions/approval, published snapshots/results, corrections | saveBulkGradeEntries, submitGrades, approveGrades, publishGrades, listMyPublishedGrades | D-GRADEBOOK, D-GRADEAPPROVAL, D-SELFGRADES, D-GRADEPOLICY | Immutable published output and permission scope | Advanced analytics/breakdown optional, no browser final grade recalculation |
| SPMB | applicants, identity, mandates, periods/pathways/requirements, applications/revisions/docs/reviews, transition/quota, re-registration and conversion | registerApplicant, attachApplicationDocument, decideAdmissionApplication, completeReregistration, verifyReregistration (gated), convertAdmissionApplication | D-APPLICATION, D-ADMISSIONDETAIL, D-ADMISSIONPERIOD, W-ADMISSIONS | Scoped media, human review, locks and unique conversion | Payment and duplicate evidence models deferred, minimal proof only if mandated |
| CMS, appearance dan preview | cms_contents/revisions/reviews/routes/publications, navigation, installed_manifests, appearance, publication_clocks, preview_grants | saveCmsDraft, publishCmsContent, unpublishCmsContent, getAppearanceCapabilities, publishAppearance, getPublicPage, getPublicPublicationHead | D-CMSEDIT, D-APPEARANCE, D-PUBLICATION, W-HOME, W-ARTICLE, W-PREVIEW | Outbox, validated rendering, head/epoch and purge proof | No generic builder/theme marketplace, public stats until lawfully projected |
| Media | media_assets, media_upload_intents, media_scan_results, media_variants | createUploadIntent, uploadMediaBytes, completeMediaUpload, getMediaScanStatus, downloadPrivateMedia, revokeMedia, getPublicMedia | D-MEDIA, D-MEDIADETAIL, D-APPLICATION, W-GALLERY | Quarantine, isolated scanner, scoped gateway and primary revoke | No new bucket per feature or public origin bypass, provider selection conditional |
| Operasi, audit, impor dan ekspor | audit_events, publication outbox/delivery/receipts, idempotency_records, background_jobs, import_batches, export_jobs | getStudentImportPreview, commitStudentImport, getDashboardOverview, createReportExport, getReportExport, listAuditEvents | D-IMPORT, D-REPORT, D-EXPORT, D-AUDIT, D-PUBLICATION | Single scoped worker queue and secure backup/restore | Use bounded domain status. Generic job/large exports deferred or gated. Reports reuse source DTO. |


Rekomendasi penyederhanaan berfokus pada pemakaian kembali model dan kontrak yang ada. Query discovery menggunakan record existing. Job status P0 memakai domain resource. Report tetap bounded dan server-side. Widget memakai Overview dan sumber resmi. CSV template dapat berupa artefak versi rilis setelah kolom disahkan. Pertahankan satu queue PostgreSQL, satu set DTO authority per scope dan jaringan yang dipisah per sekolah sesuai topology. Redis, broker tambahan, Elasticsearch, Kubernetes, microservices dan navigasi global tidak punya justifikasi pada pilot.

## 7. Hierarki sumber kebenaran

| Jenis informasi | Canonical | Turunan dan penyelesaian konflik |
| --- | --- | --- |
| Scope dan business requirement | Tiga PRD 1.1, DEC-01–11 | Architecture, API dan UI menerapkan, tidak mengubah requirement diam-diam. |
| Arsitektur dan boundary | SYSTEM-ARCHITECTURE.md dan ADR | Architecture repo punya implementasi lokal yang kompatibel. |
| Data dan invariant | DATABASE-DESIGN.md, PRISMA-SCHEMA-DRAFT.md untuk fisik desain, DATABASE-INVARIANTS.md untuk rule/gates | ERD, data dictionary dan traceability konsisten dengan draft. |
| API wire, DTO, status dan signature | API canonical openapi.yaml | Public OpenAPI adalah projection. Catalog, permission matrix dan consumer guides berturunan. |
| Authorization | Scope/role dari PRD, metadata canonical yang telah disepakati untuk implementasi | API-authorization/security matrices menampilkan evidence. Konflik material dengan PRD/security memblokir operasi, tidak diputus dengan precedence sepihak. |
| Security | SECURITY-CONTROLS.md dan security architecture untuk control baseline | Threats, test plan, dan frontend security dokumentasikan mitigasi/evidence. |
| Dashboard dan website UI | UI/UX docs dalam repo masing-masing | Capability dan wire mengikuti kontrak. Deployment manifest berversi merupakan sumber supported branding runtime setelah diterapkan. |
| Keputusan fase | CONSOLIDATED-DECISIONS.md untuk routing keputusan dan approval tercatat | Hanya resolusi approved boleh diterapkan melalui versi/change log di dokumen canonical. |

## 8. Baseline keamanan yang diwarisi

Access 15 menit in-memory, opaque family tujuh hari absolut digest-only dan rotasi satu successor, HttpOnly Secure + CSRF, TOTP privileged, revoke live dan school recovery. Scoped RBAC deny-by-default, field allowlist dan guard last owner berlaku pada setiap writer termasuk bulk/status/maintenance. MFA/reauth exact change wajib untuk workflow sensitif sebagaimana PRD. Tiga boundary media, verified scan, scoped private gateway, primary head/tombstone, event delivery terpisah dari purge, preview single-use/no-store. Kontrol tidak diturunkan menjadi fitur opsional. Detail proposed dan gate terdapat pada register.

## 9. Batas implementasi

Planning bisa mempersiapkan foundation, DTO fixtures, scoped reads dan invariant checks. Kode/kontrak yang bergantung pada unresolved CD tetap ditahan sampai keputusan dan bukti desain sufficient. Jangan menambah endpoint agar bentuk UI terlihat lengkap. Backend menentukan state, timestamps, version, quota dan authorizations. Planning domain bisa maju dengan stubs/fixtures desain yang tidak menjanjikan kemampuan yang masih terblokir.

## 10. Peta dependency tingkat tinggi

```mermaid
flowchart LR
  F["Foundation dan konfigurasi"] --> D["DB ports, scope, transaksi"]
  D --> I["IAM dan RBAC"]
  D --> M["Identitas sekolah, siswa dan pegawai"]
  M --> A["Periode, kurikulum, enrollment, assignment"]
  I --> A
  A --> P["Presensi siswa dan staf"]
  A --> G["Gradebook dan snapshot"]
  P --> R["Reports scoped"]
  G --> R
  I --> S["Media ports dan scan"]
  S --> C["CMS, appearance, publication"]
  I --> C
  M --> N["SPMB dan konversi"]
  A --> N
  S --> N
  P --> U["Dashboard integration"]
  G --> U
  N --> U
  R --> U
  C --> W["Website public dan preview"]
  U --> V["End-to-end verification"]
  W --> V
```

Media ports/UI status dan CMS renderer dapat dirancang paralel dengan akademik; deployment scanner dan end-to-end preview menunggu gate masing-masing. Reports bergantung source domain yang authoritative. Detail tugas dan sprint tetap fase lanjutan.

## 11. Blocker dan titik buka

| Keputusan | Scope dan titik buka | Pemilik |
| --- | --- | --- |
| CD-011/013/014/016/017 | Desain tersedia. Uji exact proof, key rotation, CAS dan discovery/commit sebelum rilis. | IAM, data, akademik/HR dan QA |
| CD-012 | Collision window/classifier tertahan sampai binding kuat dan multi-tab/recovery tervalidasi. Gunakan safe reauth saat context ambigu. | IAM/security |
| CD-015 | Teacher master writes tertahan sampai allowlist per operasi, periode efektif dan school policy disahkan. | Akademik, sekolah dan security |
| CD-018/020 | Jika bukti wajib belum dapat dimodelkan, tahan langkah terkait. Koreksi profil menunggu SOP, field scope, approver dan SLA. | Panitia, sekolah dan privacy |
| CD-019 | Job polling generik tertahan sampai typed correlation, ownership dan result scope terbukti. | Backend dan security |
| CD-021/022/026 | Scanner/production provider, workload proof, preview handoff, revocation dan restore membutuhkan bukti pada target. | Ops dan security |
| CD-027–031 | Kebijakan shift/libur/nilai/identitas dan bukti legal, retensi, delivery limit dan operasional tetap gate pada scope masing-masing. | Sekolah, ops dan legal |
| CD-032–036 | Acceptance P0/release proof wajib. Metrik dan detail baru memerlukan DTO approved, statistik publik tetap disembunyikan, ekspor besar P1. | Product, QA dan privacy |

## 12. Konfigurasi sekolah dan legal

Toleransi kehadiran, shift, hari libur/cuti, koreksi, rounding/remedial, form SPMB, jalur dan deadline, daftar field guru dan recovery channel perlu school sign-off. Pilih min safe behavior dan freeze data policy pada workflow yang bergantung. Andalkan data operator terverifikasi, bukan asumsi nilai per sekolah. Legal menilai dasar pemrosesan, persetujuan wali, retensi/audit, transfer/vendor dan incident notification sebelum produksi.

## 13. Release verification

Wajib zero unresolved Critical/High, P0 acceptance, scope object/field, revocation/MFA dan database invariants, privacy, media, cache revocation, scans dependency/secret, hardening, backup/restore, rollout/rollback, incident drill, accessibility evidence dan legal sign-off. Pisahkan design closure, implementation readiness, implementation completion, verification completion, dan production readiness. Phase 09 menyelesaikan closure desain dan standar implementasi.

## 14. Versi

Baseline dan arsitektur **0.2**, database desain **0.2**, PRD **1.1**, API artifact **2.0.0**, OpenAPI **3.1.0**. Phase 09 menutup desain exact step-up, discovery dan concurrency; perubahan artifact protected dicatat dalam [reconciliation](DOCUMENTATION-RECONCILIATION.md).

## 15. Readiness

**READY WITH CONDITIONS** untuk perencanaan Phase 10. Otorisasi untuk memulai fase berikutnya mengikuti instruksi pengguna. Conditions pada §11–13 berlaku per workflow dan lingkungan target.
