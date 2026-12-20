# PendHub — Documentation Reconciliation

Phase 09 · 5 Desember 2026 · Final Decision Closure · Baseline 0.2

Stage A menerapkan persetujuan pengguna Phase 09 §4–8 ke canonical artifacts. Jejak Phase 08.5, tiga PRD 1.1, 36 CD dan 222 original IDs dipertahankan. Di bawah, “diterapkan” berarti dokumentasi desain. Verifikasi runtime mengikuti release gate.

## Status paket revisi

| Revisi asal | CD / temuan | Sebelum | Sesudah dan actual design delta | Dokumen terdampak | Kondisi dan bukti |
| --- | --- | --- | --- | --- | --- |
| REV-001 | CD-014 · GAP-01 | Blocked | APPLIED. Monotonic aggregate version; 409 dan version binding pada operasi. | Database Design, Dictionary, ERD, Prisma Draft, Invariants, OpenAPI, dashboard. | Check scope sebelum CAS, lock, rollback, duplicate intent dan ABA ST-053. |
| REV-002 | CD-018 · GAP-02 | Blocked untuk bukti wajib | APPLIED_WITH_CONDITIONS. Existing confirmation dan bukti scoped bila memenuhi policy, konversi memeriksa gate sebelum commit. | DB, OpenAPI, security dan UX SPMB. | Varian mandatory additional evidence menunggu sekolah dan model yang memadai. ST-027/028/036. |
| REV-003 | CD-020 · GAP-03 | Pending SOP | PENDING. Existing 202 shape ditahan sampai safe delivery, reviewer, minimisasi dan SLA ditetapkan. | API status gate, dashboard UX dan decision register. | School/privacy owner. Tidak mencatat raw PII sebagai bukti dan tidak menjanjikan durable case. |
| REV-004 | CD-019 · GAP-04 | Blocked generic | APPLIED_WITH_CONDITIONS. Status domain P0, completeMediaUpload menjadi UploadStatus. Generic tetap blocked. | OpenAPI, catalog, security, dashboard status. | Typing dan ownership/result auth sebelum generic exposure. |
| REV-005 | CD-015 · GAP-05 | Pending field policy | APPLIED_WITH_CONDITIONS. Teacher minimum roster read berdasarkan assignment; write denied by default. | PRD clarification, API/security dan UI. | Edit master menunggu school allowlist. Ordinary scoped attendance/grading independent. |
| REV-006 | CD-009 · CONFLICT-01 | Reconciled Phase 08.5 | CLOSED_PREVIOUSLY. Standard PRD envelope dan stable error codes tetap berlaku pada artifact 2.0.0. | API Contract, Error Catalog, consumer guides. | Tidak ada perubahan envelope; periksa typed error fixtures pada consumer. |
| REV-007 | CD-009 · CONFLICT-02 | Reconciled Phase 08.5 | CLOSED_PREVIOUSLY. Pertahankan route naming, operationId dan action conventions canonical. | OpenAPI, Endpoint Catalog, consumer guides. | Dua path discovery bersifat additive; tidak ada operasi yang dihapus. |
| REV-008 | CD-012 · CONFLICT-03 | Blocked classifier | APPLIED_WITH_CONDITIONS. Digest-only rotation, single-flight, bounded probe dan safe reauth. | Architecture, canonical API, security, dashboard. | Candidate lima detik tidak membuktikan legitimate collision. Branch collision menunggu bukti binding/classifier. |
| REV-009 | CD-011 · SECURITY_DESIGN_CONFLICT | Tujuh operasi blocked karena metadata | APPLIED. Reauth context, single-use proof, header, exact approval, 403 dan 409, challenge scope storage. | OpenAPI, authorization/security matrices, DB docs, controls/tests, integration/UX. | Enforcement dan acceptance severity gate masih perlu bukti. ST-020/025/052. |
| REV-010 | CD-012 · SECURITY_DESIGN_CONFLICT | Blocked proof transport | APPLIED_WITH_CONDITIONS. Secure cookie, exact Origin/CSRF, fail closed dan safe reauth. | Architecture, auth API/security dan dashboard. | Binding/classifier dan browser/ops compatibility belum terbukti. |
| REV-DISC-S | CD-016 · UX-API-01 | Blocked discovery | APPLIED. GET self eligible sessions, typed response dan authoritative receipt state. | OpenAPI, API/security matrices, dashboard IA/flows. | No foreign ids. TX-06 dan scope on mutation. |
| REV-DISC-E | CD-017 · UX-API-02 | Blocked discovery | APPLIED. GET self current work occurrences dan window/tindakan server. | OpenAPI, API/security matrices, dashboard IA/flows. | Policy shift/leave, cross-midnight, TX-07 dan no foreign IDs. |

REV-006/007 telah direkonsiliasi sebelum Phase 09. PRD envelope dan route canonical dipertahankan. Dari sepuluh paket, empat diterapkan penuh pada desain, lima diterapkan dalam batas persetujuan dengan kondisi tersisa, dan satu masih pending.

## Delta dan kompatibilitas

- **Kontrak**. Artifact 1.0.0 → **2.0.0** praimplementasi. URI `/api/v1` tetap. Dua private GET baru, tidak ada penghapusan. Perubahan requirement step-up untuk aksi existing dan response upload bersifat breaking untuk consumer draft lama. Re-pin artefak kedua frontend saat setup. Proyeksi publik masih 20 operasi dengan payload/komponen yang sama, version metadata mengikuti canonical.
- **REV-009**. `suspendUser`, `reactivateUser`, `disableUser`, `revokeUserSessions` memerlukan scoped proof pada target protected dan exact approval yang berlaku. `approvePrivilegeRequest`, `rejectPrivilegeRequest`, `executePrivilegeRequest` wajib scoped proof. Existing `reauthenticate` menerima `stepUp`, dengan password+TOTP. Proof dipertahankan hanya sebagai digest di `auth_challenges`. Request state version dan target version dibedakan.
- **CD-014**. Database physical design 0.1 → **0.2**. Tambah 29 counter/bidang versi dan tujuh field scope pada 29 tabel existing. Model, FK dan enum tetap. Expected version dan workflow owner dirujuk dari metadata `x-concurrency`. Tidak ada DDL aktif. Backend bertanggung jawab untuk anti-ABA, compare/increment atomic, approval exact, history dan receipt.
- **CD-016/017**. `listMyEligibleStudentAttendanceSessions` dan `listMyCurrentStaffAttendanceOccurrences`. Historical reads dan admin lists tidak memenuhi kebutuhan. Discovery memakai existing snapshot, jadwal, occurrence dan records. Use no-store, page envelope dan own receipt minimized. Tidak menambah tabel baru.
- **CD-013/022**. RS256 approved. Active key/rotation, per-instance HMAC, scoped workload, single-use revision preview, primary head, enforce 404/503 dan separate purge evidence. Provider/reset/verification tuning tetap gate, dengan safe defaults yang tidak memperluas akses.
- **Dokumen**. PRD tetap **1.1** karena requirement produk tetap, dengan klarifikasi engineering. Arsitektur 0.1 → 0.2. Baseline konsolidasi 0.1 → 0.2. Data Dictionary/ERD/Prisma/INVARIANTS berada pada design draft 0.2. Dokumen security/UI memiliki changelog Phase 09 dan artifact pin 2.0.0.

## UX API gaps

| ID | Disposisi Phase 09 |
| --- | --- |
| UX-API-01 | Discovery siswa ditambahkan dan dipetakan ke D-SELFCHECKIN. |
| UX-API-02 | Discovery pegawai ditambahkan dan dipetakan ke D-SELFWORK. |
| UX-API-03 | Tampilkan hanya metrik scoped yang tersedia. |
| UX-API-04 | Sembunyikan statistik publik sampai ada approved projection. |
| UX-API-05 | Tampilkan snapshot hasil terbit sendiri, tunda breakdown tambahan. |
| UX-API-06 | Audit/media detail menggunakan field berizin yang dikontrak. |
| UX-API-07 | Gunakan template CSV statis berversi jika header dan parser sesuai. |
| UX-API-08 | Ekspor besar P1. P0 memakai status domain. |
| UX-API-09 | Filter hanya dari deklarasi endpoint. |
| UX-API-10 | Tautan portal dari trusted configuration. |

## Gate dan bukti desain

Implementasi dapat direncanakan per scope. Teacher field writes, mandatory evidence yang tidak terpenuhi, generic job, handoff profil dan collision classifier tanpa binding tetap tertahan. School, provider, legal dan release checks dicatat di [Implementation Baseline](IMPLEMENTATION-BASELINE.md). Artifact 2.0.0 bukan persetujuan produksi. QA melanjutkan acceptance/negative auth, concurrency, cache, hardening, restore, rollback dan incident drill.

## Histori inventaris dan finding Phase 08.5

Tabel berikut adalah rekaman hash/count sumber Phase 08.5 sebelum patch Phase 09.




## Original finding traceability

| Finding asal | Requirement dari register Phase 07 | CD pemilik | Tindakan/verifikasi |
| --- | --- | --- | --- |
| AC-001 | Shared P0 production gate | CD-032 | 40 PRD acceptance + 63 ST + UX criteria applicable dan review accessibility. Sebelum production release |
| AC-002 | Cross consumers and acceptance quality | CD-032 | 40 PRD acceptance + 63 ST + UX criteria applicable dan review accessibility. Sebelum production release |
| BR-001 | Periode/effective history | CD-002 | INV-08–12, uji transfer/overlap/reopen. Model dasar dapat dirancang; write kritis cek CD-014 |
| BR-002 | Presensi siswa dan retry | CD-005 | INV-13–15, test race dan holiday. Discovery CD-016/017; policy CD-027 |
| BR-003 | Presensi kerja | CD-005 | INV-13–15, test race dan holiday. Discovery CD-016/017; policy CD-027 |
| BR-004 | Grade versions dan approval | CD-006 | INV-16/17, uji null/0, stale dan closed term. Policy per sekolah CD-028 |
| BR-005 | SPMB state dan konversi | CD-007 | TX-13–15 dan scope per dokumen. CD-018 dan CD-029 menahan bagian policy-dependent |
| BR-006 | Editorial lifecycle | CD-008 | Exact projection, revocation, wrong-origin/epoch dan renderer checks. Draft/read model dapat dirancang, integrasi CD-021/022/026 |
| DATA-001 | Histori relasi data | CD-002 | INV-08–12, uji transfer/overlap/reopen. Model dasar dapat dirancang; write kritis cek CD-014 |
| DATA-002 | Kuota dan konversi | CD-007 | TX-13–15 dan scope per dokumen. CD-018 dan CD-029 menahan bagian policy-dependent |
| DATA-003 | Idempotency, locks, version | CD-014 | ST-025/053/055, index/constraint review dan concurrent writers termasuk import. Sebelum write master dan eligible sensitive writes terkait |
| FR-001 | Akun, undangan dan lifecycle | CD-003 | Lifecycle, rotation, recovery/limit dan revoke. Transport/finalization IAM terkait CD-011/012/013 |
| FR-002 | Identitas sekolah dan setting resmi | CD-034 | Preview rows, parsing fixture dan authorized filters. Template sebelum user-facing import download; extra dibahas P1 |
| FR-003 | Master siswa/CSV | CD-034 | Preview rows, parsing fixture dan authorized filters. Template sebelum user-facing import download; extra dibahas P1 |
| FR-004 | Master pegawai dan scope SDM | CD-002 | INV-08–12, uji transfer/overlap/reopen. Model dasar dapat dirancang; write kritis cek CD-014 |
| INT-001 | Contract-first, independent consumer | CD-009 | YAML/refs/errors/public exact, consumer fixtures. Perubahan semantik mesti approval dan compatibility review |
| INT-002 | Appearance manifest | CD-008 | Exact projection, revocation, wrong-origin/epoch dan renderer checks. Draft/read model dapat dirancang, integrasi CD-021/022/026 |
| INT-003 | Public data boundary | CD-008 | Exact projection, revocation, wrong-origin/epoch dan renderer checks. Draft/read model dapat dirancang, integrasi CD-021/022/026 |
| INT-004 | Preview and revalidation | CD-008 | Exact projection, revocation, wrong-origin/epoch dan renderer checks. Draft/read model dapat dirancang, integrasi CD-021/022/026 |
| MVP-001 | P0 scope baseline | CD-001 | Cek topology, manifests dan handover. Gate release, tidak menahan desain mandiri |
| NFR-001 | Availability and abuse | CD-030 | ST-046–048/060/061, p95/pool/latency workload. Release verification, threshold proposal sebelum load test |
| NFR-002 | Availability, DR and observable | CD-030 | ST-046–048/060/061, p95/pool/latency workload. Release verification, threshold proposal sebelum load test |
| OPS-001 | School upgrade and rollout | CD-026 | ST-044/045/049/050/059/062, planned after system. Sebelum staging/release, bukan blocker domain logic |
| OPS-002 | Ownership and restore | CD-001 | Cek topology, manifests dan handover. Gate release, tidak menahan desain mandiri |
| PRIV-001 | Class and disclosure boundary | CD-010 | DTO/HTML/log tests, scoped audit dan release privacy evidence. Legal decisions CD-031 tetap gate |
| PRIV-002 | Retention, purge, lawful restore | CD-031 | Qualified review plus ST-042/062/063. Sebelum real data, public child projection dan release |
| RBAC-001 | Owner and sensitive irreversible changes | CD-004 | Negative scope + two-owner concurrency. Lihat CD-011 dan CD-015; baca scope tidak terblokir global |
| RBAC-002 | Role scope, permission/fields | CD-004 | Negative scope + two-owner concurrency. Lihat CD-011 dan CD-015; baca scope tidak terblokir global |
| SEC-001 | Authentication/crypto sessions | CD-003 | Lifecycle, rotation, recovery/limit dan revoke. Transport/finalization IAM terkait CD-011/012/013 |
| SEC-002 | Request validation and DB protection | CD-015 | ST-018/019/021/022, matrix by role/field dan negative direct URL. Catalog sebelum policy code; teacher write sebelum fitur edit guru |
| SEC-003 | XSS, CSRF and browser boundaries | CD-032 | 40 PRD acceptance + 63 ST + UX criteria applicable dan review accessibility. Sebelum production release |
| SEC-004 | Media state, storage and scanner | CD-021 | ST-029–031/041/049/061, abort/residual buffers. Sebelum real media processing/provider release, template UI tidak perlu menunggu vendor |
| SEC-005 | Defacement, audit and response | CD-010 | DTO/HTML/log tests, scoped audit dan release privacy evidence. Legal decisions CD-031 tetap gate |
| SEC-006 | School infra and supply chain | CD-032 | 40 PRD acceptance + 63 ST + UX criteria applicable dan review accessibility. Sebelum production release |
| SEC-007 | Abuse and sensitive entry points | CD-030 | ST-046–048/060/061, p95/pool/latency workload. Release verification, threshold proposal sebelum load test |

## Pemeriksaan akhir Phase 09

| Pemeriksaan | Hasil |
| --- | --- |
| Source dan repository boundaries | Tiga repo independen, satu PostgreSQL privat per sekolah. Inventory membandingkan SHA-256 dari 43 dokumen awal. Empat AGENTS dibuat dan semua link rujukannya tersedia di konteks lokalnya. |
| OpenAPI structural | PyYAML dengan rejection duplicate keys; 347 operationId unik; 578 JSON Schema canonical valid menurut Draft 2020-12; 623 contoh canonical dan 24 public tervalidasi; semua local references resolve. |
| Public projection | 20 operasi, 85 dependent component refs; equality dengan subset canonical dan closure komponen rekursif. Protected/admin/private schemas dikecualikan. |
| API, auth, security dan UX | 347 operationId sama pada endpoint catalog, authorization matrix, security matrix dan IA. Permission 310 protected dicocokkan. Tujuh aksi REV-009 memiliki conditional/required headers serta 403 yang sesuai. Enam kasus schema proof valid/invalid diperiksa. Dua route discovery scoped, no-store dan memakai pagination. |
| Data dan concurrency | Prisma draft, kamus dan ERD cocok untuk 102 tabel, termasuk 36 kolom pada 29 tabel tertarget. Ada sembilan domain, 185 FK, 36 enum desain, 30 INV dan 19 TX. 113 operasi memiliki concurrency owner; seluruh 409 VERSION_CONFLICT memiliki metadata. |
| Traceability | 36 canonical decisions dan 222 original IDs, 12 baris paket termasuk dua rekonsiliasi sebelumnya, 10 UX API gaps, 40 PRD acceptance cases dan 63 security test IDs. |
| Keterbatasan | Prisma CLI dan OpenAPI CLI spesifik tidak tersedia. Validasi memakai parser YAML dan JSON Schema yang tersedia. Tidak ada compile Prisma, integration test aplikasi, browser runtime test, migration, hardening, restore atau evidence produksi dari tahap ini. |

## Manifest perubahan Phase 09

Seluruh file yang berubah tercantum di bawah: **41 dokumen diperbarui, 4 dokumen dibuat**. Bandingkan inventaris historis di atas untuk sumber dari Phase 08.5.

| File | Perubahan |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Dibuat |
| [pendhub-backend/AGENTS.md](pendhub-backend/AGENTS.md) | Dibuat |
| [pendhub-dashboard/AGENTS.md](pendhub-dashboard/AGENTS.md) | Dibuat |
| [pendhub-profile_theme1/AGENTS.md](pendhub-profile_theme1/AGENTS.md) | Dibuat |
| [CONSOLIDATED-DECISIONS.md](CONSOLIDATED-DECISIONS.md) | Diperbarui |
| [DOCUMENTATION-RECONCILIATION.md](DOCUMENTATION-RECONCILIATION.md) | Diperbarui |
| [IMPLEMENTATION-BASELINE.md](IMPLEMENTATION-BASELINE.md) | Diperbarui |
| [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) | Diperbarui |
| [SYSTEM-ARCHITECTURE.md](SYSTEM-ARCHITECTURE.md) | Diperbarui |
| [UI-UX-ARCHITECTURE.md](UI-UX-ARCHITECTURE.md) | Diperbarui |
| [pendhub-backend/ARCHITECTURE.md](pendhub-backend/ARCHITECTURE.md) | Diperbarui |
| [pendhub-backend/PRD-BACKEND.md](pendhub-backend/PRD-BACKEND.md) | Diperbarui |
| [pendhub-backend/docs/api/API-AUTHORIZATION-MATRIX.md](pendhub-backend/docs/api/API-AUTHORIZATION-MATRIX.md) | Diperbarui |
| [pendhub-backend/docs/api/API-CONTRACT.md](pendhub-backend/docs/api/API-CONTRACT.md) | Diperbarui |
| [pendhub-backend/docs/api/API-DECISIONS.md](pendhub-backend/docs/api/API-DECISIONS.md) | Diperbarui |
| [pendhub-backend/docs/api/API-ENDPOINT-CATALOG.md](pendhub-backend/docs/api/API-ENDPOINT-CATALOG.md) | Diperbarui |
| [pendhub-backend/docs/api/API-ERROR-CATALOG.md](pendhub-backend/docs/api/API-ERROR-CATALOG.md) | Diperbarui |
| [pendhub-backend/docs/api/openapi-public.yaml](pendhub-backend/docs/api/openapi-public.yaml) | Diperbarui |
| [pendhub-backend/docs/api/openapi.yaml](pendhub-backend/docs/api/openapi.yaml) | Diperbarui |
| [pendhub-backend/docs/database/DATA-DICTIONARY.md](pendhub-backend/docs/database/DATA-DICTIONARY.md) | Diperbarui |
| [pendhub-backend/docs/database/DATABASE-DESIGN.md](pendhub-backend/docs/database/DATABASE-DESIGN.md) | Diperbarui |
| [pendhub-backend/docs/database/DATABASE-INVARIANTS.md](pendhub-backend/docs/database/DATABASE-INVARIANTS.md) | Diperbarui |
| [pendhub-backend/docs/database/ERD.md](pendhub-backend/docs/database/ERD.md) | Diperbarui |
| [pendhub-backend/docs/database/PRISMA-SCHEMA-DRAFT.md](pendhub-backend/docs/database/PRISMA-SCHEMA-DRAFT.md) | Diperbarui |
| [pendhub-backend/docs/security/API-SECURITY-MATRIX.md](pendhub-backend/docs/security/API-SECURITY-MATRIX.md) | Diperbarui |
| [pendhub-backend/docs/security/SECURITY-CONTROLS.md](pendhub-backend/docs/security/SECURITY-CONTROLS.md) | Diperbarui |
| [pendhub-backend/docs/security/SECURITY-DECISIONS.md](pendhub-backend/docs/security/SECURITY-DECISIONS.md) | Diperbarui |
| [pendhub-backend/docs/security/SECURITY-HARDENING.md](pendhub-backend/docs/security/SECURITY-HARDENING.md) | Diperbarui |
| [pendhub-backend/docs/security/SECURITY-TEST-PLAN.md](pendhub-backend/docs/security/SECURITY-TEST-PLAN.md) | Diperbarui |
| [pendhub-backend/docs/security/THREAT-MODEL.md](pendhub-backend/docs/security/THREAT-MODEL.md) | Diperbarui |
| [pendhub-dashboard/ARCHITECTURE.md](pendhub-dashboard/ARCHITECTURE.md) | Diperbarui |
| [pendhub-dashboard/PRD-DASHBOARD.md](pendhub-dashboard/PRD-DASHBOARD.md) | Diperbarui |
| [pendhub-dashboard/docs/API-INTEGRATION.md](pendhub-dashboard/docs/API-INTEGRATION.md) | Diperbarui |
| [pendhub-dashboard/docs/SECURITY.md](pendhub-dashboard/docs/SECURITY.md) | Diperbarui |
| [pendhub-dashboard/docs/ui-ux/DESIGN-SYSTEM.md](pendhub-dashboard/docs/ui-ux/DESIGN-SYSTEM.md) | Diperbarui |
| [pendhub-dashboard/docs/ui-ux/INFORMATION-ARCHITECTURE.md](pendhub-dashboard/docs/ui-ux/INFORMATION-ARCHITECTURE.md) | Diperbarui |
| [pendhub-dashboard/docs/ui-ux/UI-COMPONENTS.md](pendhub-dashboard/docs/ui-ux/UI-COMPONENTS.md) | Diperbarui |
| [pendhub-dashboard/docs/ui-ux/USER-FLOWS.md](pendhub-dashboard/docs/ui-ux/USER-FLOWS.md) | Diperbarui |
| [pendhub-dashboard/docs/ui-ux/WIREFRAMES.md](pendhub-dashboard/docs/ui-ux/WIREFRAMES.md) | Diperbarui |
| [pendhub-profile_theme1/ARCHITECTURE.md](pendhub-profile_theme1/ARCHITECTURE.md) | Diperbarui |
| [pendhub-profile_theme1/PRD-WEBSITE-TEMPLATE.md](pendhub-profile_theme1/PRD-WEBSITE-TEMPLATE.md) | Diperbarui |
| [pendhub-profile_theme1/docs/API-INTEGRATION.md](pendhub-profile_theme1/docs/API-INTEGRATION.md) | Diperbarui |
| [pendhub-profile_theme1/docs/SECURITY.md](pendhub-profile_theme1/docs/SECURITY.md) | Diperbarui |
| [pendhub-profile_theme1/docs/ui-ux/DESIGN-SYSTEM.md](pendhub-profile_theme1/docs/ui-ux/DESIGN-SYSTEM.md) | Diperbarui |
| [pendhub-profile_theme1/docs/ui-ux/WEBSITE-ARCHITECTURE.md](pendhub-profile_theme1/docs/ui-ux/WEBSITE-ARCHITECTURE.md) | Diperbarui |
