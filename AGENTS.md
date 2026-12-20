# AGENTS.md — PendHub Workspace

PendHub mencakup manajemen sekolah, portal akademik, SPMB dan CMS website. Satu deployment dan satu PostgreSQL privat per sekolah. Backend adalah sumber keputusan bisnis dan data. Workspace ini menaungi tiga repo independen:

- `pendhub-backend` · API, data dan worker sekolah.
- `pendhub-dashboard` · dashboard operator dan self-service.
- `pendhub-profile_theme1` · Template 01 publik dan preview berscope. Setiap template baru menjadi repo independen, dengan identitas deployment-controlled.

## Otoritas dan batas

Urutan rujukan: (1) tugas eksplisit pengguna yang berwenang, (2) `AGENTS.md` yang berlaku, (3) approved product dan implementation baseline, (4) canonical domain docs, (5) konvensi implementasi yang telah diverifikasi, (6) proposal belum disetujui. Security dan privacy tetap mengikat. Jika ada konflik material, identifikasi pemilik canonical, periksa keputusan disetujui terbaru, jelaskan dampak dan minta persetujuan perubahan untuk scope terkait. Pertahankan gate operasi yang belum memenuhi syarat dan lanjutkan pekerjaan independen yang diotorisasi.

Baca [Implementation Baseline](IMPLEMENTATION-BASELINE.md), [Consolidated Decisions](CONSOLIDATED-DECISIONS.md), [Documentation Reconciliation](DOCUMENTATION-RECONCILIATION.md), AGENTS lokal dan dokumen canonical untuk fitur yang dikerjakan. Gunakan [arsitektur](SYSTEM-ARCHITECTURE.md), [keamanan](SECURITY-ARCHITECTURE.md) dan [UI/UX](UI-UX-ARCHITECTURE.md) sesuai scope. Fokus pada rujukan yang relevan.

Root adalah koordinasi dokumen. Pertahankan riwayat Git dan npm/lockfile per repo. Hindari Git init, root package.json, monorepo tooling dan source import antarrepo. Periksa status Git repo jika tersedia. Jaga perubahan pengguna. Commit, push, force-push, destructive reset/clean dan pengubahan remote memerlukan otorisasi eksplisit. Batasi perubahan pada repo yang ditugaskan.

## Implementasi dan lintas repo

Kirim perubahan incrementally, pertahankan perilaku yang berlaku, gunakan struktur per fitur dan reuse komponen atau service yang relevan. Untuk perubahan API, mulai dari canonical OpenAPI backend dan requirement ID. Tinjau dampak semantik dan kompatibilitas. Setelah disetujui, sinkronkan projection publik, consumer guide atau fixture terkait, versi, checksum/release notes, API errors dan auth metadata. Consumer pin artifact yang sesuai. Sinkronkan desain data, impact migrasi, security controls dan keputusan arsitektur jika terdampak. Gunakan dokumen canonical yang ada.

Gunakan TypeScript strict. Beri tipe eksplisit pada public boundaries, inference pada local values yang jelas, `unknown` untuk untrusted data dan runtime validation. Hindari `any`, unsafe assertion, state global mutable, swallowed exceptions, dead code, duplicate business logic dan abstraksi tanpa tujuan. Buat fungsi kohesif dengan explicit error handling. Gunakan PascalCase untuk component/type/model, camelCase untuk identifier/field Prisma, prefiks `use` untuk hook, kebab-case untuk folder fitur, snake_case di PostgreSQL, UPPER_SNAKE_CASE untuk env dan wire names dari OpenAPI. Jaga nama canonical yang sudah ada.

Gunakan npm dan lockfile mandiri sesudah inisialisasi diotorisasi. Tinjau engines, peer dependencies, dukungan, lisensi dan kerentanan sebelum pin. Major upgrade dan forced fix yang breaking memerlukan review. Dokumentasikan env dengan contoh aman. Gunakan secret independen per sekolah/environment, simpan server secret di server dan anggap semua frontend-exposed env publik. Lindungi password, signing/MFA keys, token, backup/storage/email credentials, actual secret .env dan data sekolah dari source control dan logs. Jangan gunakan production mock data atau akses infrastruktur produksi tanpa izin eksplisit.

## Workflow dan pemeriksaan

1. Periksa working directory.
2. Tentukan repo sasaran dan status Git bila ada.
3. Baca AGENTS.md yang berlaku.
4. Baca persetujuan dan dokumen canonical yang relevan.
5. Periksa scope dan bukti blocker.
6. Inspeksi source dan entry point yang ada.
7. Identifikasi file dan consumer terdampak.
8. Buat rencana ringkas untuk perubahan nontrivial.
9. Kerjakan scope yang diotorisasi.
10. Jalankan pemeriksaan relevan yang tersedia.
11. Review diff, auth dan regression surface.
12. Laporkan perubahan, hasil aktual checks, keterbatasan dan pekerjaan tersisa. Akhiri pada batas tugas.

Ikuti konvensi existing untuk keputusan minor. Scope produk, arsitektur, schema, API, security, privileged authorization, deployment dan major dependency yang berubah material memerlukan persetujuan perubahan.

Bedakan blocker dokumentasi, arsitektur dan implementasi dari school policy, provider, legal, runtime dan release verification. CD-012 collision memerlukan binding. CD-015 teacher master write, CD-018 bukti wajib yang belum terpenuhi, CD-019 generic job, CD-020 SOP profil dan CD-022 integrasi provider belum terbukti tetap bergate. Jaga role/scope default deny serta public/private boundary. Mock auth, security disablement dan bypass dilarang. Scope independen dapat maju bila gate-nya terpenuhi.

Definition of Done per fitur mencakup traceability, approved design, kontrak dan DTO, validasi, auth, invariant dan transaksi, error behavior, responsive/a11y bila relevan, security/privacy, checks yang dijalankan, docs dan diff fokus bebas secret. Implementation-complete, runtime-verified dan production-ready adalah status terpisah. Phase 09 hanya desain dan panduan; perubahan source, setup, migrasi dan deploy mengikuti tugas pengguna berikutnya.
