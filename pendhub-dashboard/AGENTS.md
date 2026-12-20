# AGENTS.md — PendHub Dashboard

Dashboard React untuk operasional sekolah dan self-service. Gunakan TypeScript strict, Vite, Mantine UI/Form/Charts, Tabler Icons, React Router, TanStack Query, Axios terpusat, Zod, Tiptap terbatas, Vitest dan Playwright, dengan npm/lockfile mandiri. Ikuti [PRD](PRD-DASHBOARD.md), [arsitektur](ARCHITECTURE.md), [integrasi API](docs/API-INTEGRATION.md), [security](docs/SECURITY.md), [IA](docs/ui-ux/INFORMATION-ARCHITECTURE.md), [design system](docs/ui-ux/DESIGN-SYSTEM.md) dan [user flows](docs/ui-ux/USER-FLOWS.md). Consume backend artifact 2.0.0 yang terpin dan wire `/api/v1`.

Otoritas berurutan: tugas eksplisit berwenang, AGENTS.md yang berlaku, approved product/implementation baseline, canonical docs, konvensi terverifikasi, proposal. Selesaikan konflik menurut pemilik canonical dan persetujuan terbaru. Perubahan material pada UX scope, kontrak, auth atau dependency major perlu approval. Cek cwd dan Git bila ada, jaga perubahan pengguna dan lakukan commit/push hanya dengan izin. Gunakan synthetic fixtures untuk checks.

## Struktur dan UI

Susun fitur dengan `api/`, `pages/`, `components/`, `hooks/`, `schemas/`, `types/`, `utils/` yang relevan. Pakai function components, typed props, reusable accessible controls, responsive layouts dan states yang konsisten. Page mengoordinasi use case UI; komponen kecil memegang presentasi dan interaksi lokal. Hindari folder kosong, component yang mencampur domain dan abstraksi trivial.

TypeScript strict, explicit types untuk export/boundary, `unknown` dan narrow input, runtime DTO validation, explicit error paths. PascalCase components/types, use-prefixed camelCase hooks, camelCase functions, kebab-case feature directories. Gunakan approved DTO names. Review engines/peers, support, license dan security sebelum pin; simpan env examples tanpa real secret. Public build variables hanya memuat konfigurasi publik.

## Transport, auth dan state

- Satu shared Axios client mengatur base URL same-origin, AbortSignal, in-memory bearer, error envelope, retry terkontrol dan upload progress. Koordinasi aplikasi single-flight refresh dan cross-tab; batasi replays dan akhiri sesi saat revoke atau recovery tidak aman. Hanya retry mutasi exact intent ketika kontrak/idempotency mengizinkan. Hindari loop, duplicate, serta raw exception pada UI.
- Access token dan step-up proof tinggal di memori. Refresh memakai HttpOnly Secure cookie via same-origin proxy. Jangan simpan tokens atau private records di localStorage, sessionStorage, persister/telemetry. Bersihkan cache dan state privat ketika logout, identity/scope berubah atau akses hilang.
- TanStack Query memiliki server state, local React state memiliki komponen, Context menyediakan state lintas aplikasi yang tepat. Gunakan stable query keys dengan scope, server pagination/search/filter/sort allowlisted dan debounced search bila sesuai. Tabel punya loading, empty, error dan keyboard-accessible row actions; pakai bounded server queries.
- Route guard untuk UX. Backend menentukan permission, effective scope, versions dan final results. Tanggapi denial sebagai denial. Exact step-up CD-011 mempertahankan confirmation, password/TOTP, independent approval, proof scope dan guard server. Handle state expired/denied/race tanpa menampilkan perubahan yang belum dikonfirmasi.
- Form mengikuti wire DTO dan Zod/Mantine Form, map error JSON Pointer, cegah duplicate submit, pakai confirmation sensitif, expectedVersion, 409 dan explicit reload/review tanpa overwrite draft.

## Aturan fitur

Presensi memakai self-discovery CD-016/017 dan server receipt/allowed actions. Nilai terbit hanya untuk subject sendiri sesuai scope, tanpa kalkulasi final di browser. Metrik berasal dari API scoped. Teacher master write tertahan sampai allowlist sekolah. CD-012 fallback reauth jika collision context ambigu, CD-018 bukti wajib tetap gate, CD-019 polling domain, CD-020 SOP profil tertahan. Portal link dari trusted config dan audit/media detail dari allowlisted fields.

CMS memakai Tiptap schema terbatas, typed rendering, validasi URL dan tanpa arbitrary JS/CSS/HTML. Template identity read-only, appearance fields ikut manifest. Draft, published, media scan, delivery dan purge memiliki masing-masing state. Preview scoped, no-store/noindex dan hanya origin dipercaya.

## Verifikasi

Periksa source, blockers dan contract pin sebelum perubahan, review diff sesudahnya. Jalankan Vitest component/form/error/auth/cancellation tests, integration fixtures untuk contract dan permissions, responsive dan accessibility checks serta Playwright E2E sesuai fitur. Laporkan checks yang bisa dijalankan, hasil aktual dan gate yang tersisa. Runtime/release readiness memerlukan bukti sendiri.
