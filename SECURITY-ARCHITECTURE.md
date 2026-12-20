# PendHub — Security Architecture

Phase 09 · 5 Desember 2026 · PRD 1.1 · API 2.0.0 · **READY WITH CONDITIONS** untuk perencanaan Phase 10

## 1. Ringkasan eksekutif

PendHub melindungi data akademik dan publikasi sekolah dengan pengendalian berlapis yang dapat dioperasikan sekolah. Kontrak keamanan menetapkan perilaku penolakan, bukti yang harus dikumpulkan, dan keputusan yang masih memblokir operasi tertentu. Persetujuan desain, penerapan kontrol, dan verifikasi rilis adalah tiga keadaan terpisah.

## 2. Cakupan keamanan

Satu instance sekolah, modular monolith Express/TypeScript dan worker backend, PostgreSQL, storage, dashboard React/Vite dan website Next.js dengan deployment independen. Model meliputi identitas, kontrol akses, transaksi, CMS, media, frontend, data, edge, infrastruktur, CI/CD, backup dan respons. Admin sekolah memegang domain, akun recovery, deployment, key custody dan evidence. Seluruh audit dan recovery dapat dijalankan sekolah tanpa kewajiban layanan developer terpusat.

## 3. Prinsip keamanan

Deny by default, least privilege, separation of duties, private by default, data minimization, scope hidup dan fail-closed pada bukti yang tidak dapat dipercaya. Threat model mengukur confidentiality, integrity, availability, authenticity, accountability dan recoverability. Otorisasi di backend serta role/constraint DB membantu mengurangi dampak penyimpangan pada satu lapisan. Penutupan risiko memerlukan bukti teknis.

## 4. Standar keamanan

OWASP ASVS **5.0.0 Level 2** adalah usulan baseline. Penilaian memilih kontrol tingkat lebih tinggi bila sesuai untuk administrasi privileged, data anak, key custody dan dokumen privat. OWASP Top 10:2025 dan API Security Top 10:2023 memandu risiko, WSTG 4.2 memandu rancangan verifikasi, STRIDE memandu kategori ancaman, dan NIST SSDF SP 800-218 v1.1 memandu rilis. Mapping ASVS per bab dokumenter disediakan. Mapping requirement individu dan hasil verifikasi merupakan pekerjaan QA. [OWASP ASVS](https://asvs.owasp.org/) · [Top 10:2025](https://owasp.org/Top10/2025/) · [API Top 10:2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) · [WSTG 4.2](https://owasp.org/www-project-web-security-testing-guide/v42/) · [Microsoft STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) · [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final).

## 5. Inventaris aset

Daftar aset lengkap memuat owner, klasifikasi, kebutuhan CIA, lokasi, actor, trust boundary dan recovery. PUBLIC berasal dari projection approved. INTERNAL meliputi konfigurasi dan editorial draft. CONFIDENTIAL meliputi data operasional teridentifikasi dan audit field minimum. RESTRICTED meliputi credential, data anak, hasil akademik, dokumen privat dan backup. Field yang lebih sensitif mengikuti klasifikasi lebih ketat. [Inventaris aset](pendhub-backend/docs/security/THREAT-MODEL.md).

## 6. Attack surface

Website memiliki ingestion DTO, SSR, router/search, CMS/media/SEO, redirect, preview dan endpoint revalidation. Dashboard mengelola browser state, form, akses role, login/reset/MFA/activation, upload, import/export dan approval. Backend memiliki ingress hingga repository/transaction, job, storage adapter, integrasi dan dokumentasi API. Infrastruktur memiliki DNS, registrar, proxy, TLS, SSH, host, DB, scanner, Git, registry, secrets, backup dan collector. Seluruh operasi canonical dipetakan dalam matriks.
 
## 7. Trust boundaries

Trust boundaries TB-01–12 mencakup internet/edge, dashboard/proxy/API, internal SSR/API, data plane, storage/scanner, worker/website, preview, release developer/sekolah, backup, control plane, outbound communication, dan observability. Reverse proxy memutus trusted forwarding. Jaringan publik tidak memiliki akses ke PostgreSQL, scanner, worker, storage privat dan health. Rincian 11 data flows tersedia pada threat model.

## 8. Autentikasi dan MFA

**Password.** Usulan minimal 15 Unicode code points (untuk password baru), maksimal 128 sesuai kontrak, NFC konsisten, tanpa silent truncation dan tanpa composition rule. Password manager dan paste didukung. Tolak password umum/bocor memakai daftar lokal atau mekanisme terverifikasi tanpa mengirim password. Hash Argon2id dengan salt acak per akun. Kandidat 64 MiB, t=3, p=1, output 32 byte dan salt 16 byte merupakan titik ukur, dengan batas KDF worker adaptif dan OWASP floor 19 MiB, t=2, p=1. Ukur memori dan p95 terhadap pilot, lakukan rehash saat login sah, dan pakai proof activate/reset purpose-bound single-use/expiry dengan respons nonenumeratif. Reset tidak mengirim password dan tidak menggantikan MFA. [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html) · [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/authenticators/).

**JWT.** Signing asimetris RS256 disetujui melalui CD-013 sesuai ADR-004, RSA ≥2048, akses JWT 900 detik in-memory. Algoritme dipin dari konfigurasi lokal, key ID berasal dari registry tepercaya. Verifikasi signature, iss, aud, sub, sid, jti, iat, exp dan nbf bila ada. Cap skew usulan ±30 detik untuk batas jam yang relevan, cap lifetime absolute 900 detik. JWT membawa ID referensial minimum. Verifier memastikan akun, authVersion dan sesi live pada aksi privat. Pisahkan signer dari verifier. Distribusikan public key baru sebelum sign dengan kid baru, overlap bounded sampai token terakhir expire + skew lalu retire. Emergency hard-revoke key, cabut sesi terdampak dan distribusikan public key pengganti melalui mekanisme sekolah. Pemulihan key membutuhkan custodian terpisah. [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html).

**Refresh.** Opaque random ≥256 bits usulan, digest-only dan lifetime absolut tujuh hari. TX-04 mengunci akun, family dan predecessor. CURRENT dengan bukti sah dapat rotate sekali. Predecessor yang cocok dalam race terikat konteks maksimum lima detik proposal memberi REFRESH_COLLISION 409 tanpa token, cookie atau revoke. Durable evidence penggunaan predecessor yang tidak memenuhi collision setelah authenticating relevant context dapat menjadi confirmed reuse dan memicu revoke family plus REFRESH_REUSED. Ambiguous state tidak menghasilkan access token atau memicu revoke tanpa bukti. Revoked/expired → denial dan login. DB outage → 503. Koordinasi tab memakai Web Locks bila tersedia dan sinyal tanpa secret. Setelah lost response, tunggu bounded lalu probe dengan cookie dan CSRF, tanpa issuance. CURRENT → maksimal satu refresh baru, ROTATED/REAUTH_REQUIRED atau bukti tidak tersedia → login ulang. Raw successor tidak dapat dipulihkan dari digest.

**Cookie/CSRF.** Refresh dan pre-auth memakai host portal khusus, Secure, HttpOnly, SameSite=Lax, Path=/ dan tanpa Domain untuk prefix __Host-. Max-Age mengikuti sisa expiry. Clear dengan faktor scope yang sama. Optional binding cookie dipisah dan digest-nya ditinjau sebelum kontrak dibekukan. Proxy hanya forward cookie ke endpoint terkait dan menyaring trusted forwarded headers. Login, refresh, logout, activation dan recovery berbasis cookie memerlukan exact Origin dan CSRF terikat konteks. Bootstrap hanya membentuk konteks transport. Hubungkan probe GET ke credential dan CSRF tanpa mutasi. Fail closed pada Origin tidak sah. CORS default tertutup lintas origin. Logout current merevoke family, logout-all mereset sesi pengguna, password reset/change, suspension, disable, role/permission dan MFA recovery mencabut sesi terdampak dan menaikkan marker auth sesuai scope. Owner transfer menerapkan revoke dan audit dalam transaksi.

**MFA dan step-up.** TOTP seed CSPRNG terenkripsi AEAD dengan context account/authenticator dan key ID. Konfirmasi enrollment hanya dalam challenge scoped dan terbatas, dengan accepted step tracking dan throttling. Recovery codes acak ditampilkan sekali, penyimpanan verifier/digest dan consume atomik. MFA reset privileged membutuhkan verifikasi independen sekolah dan enrollment baru setelah revoke. Step-up CD-011 memakai password plus TOTP terbaru dan proof maksimum lima menit, terikat sesi dan niat perubahan. Recovery proof atau MFA enrollment tidak membuka aksi privilese normal sampai state dipastikan. Metadata tujuh aksi mengikuti artifact 2.0.0 dan bukti ST-052.

## 9. Otorisasi

Role aplikasi yang ada adalah SCHOOL_OWNER, PRINCIPAL, OPERATOR, TEACHER, STAFF, STUDENT, ADMISSIONS_OFFICER, APPLICANT. Role memberi kandidat izin, service mengevaluasi action, principal, object, assignment kelas/mapel/periode, status, field, dan approval. OWASP-style BOLA review berlaku terhadap semua akses termasuk query counts, job/receipt, file dan projek CMS. Teacher roster hanya basic approved data. NIS/NISN, wali/kontak darurat, status, linkage akun, rekam kesehatan/ketidakhadiran sensitif, dan enrollment tidak masuk write guru sebelum keputusan GAP-05. Semua writer memakai allowlist input/output, status egress minimal dan 404 jika scope objek tidak dapat dibuktikan.

Approval privileged mengikat actor, target, izin, versi, perubahan, fingerprint, expiry dan approver independen. MFA/reauth dicek saat approval/execution menurut kebijakan yang ditentukan. Owner guard lock bersama serialisasi disable/suspend/delete/demotion/grant, perubahan izin dan bulk/maintenance yang berdampak. Approval valid tetap tidak mengizinkan kehilangan owner aktif efektif terakhir. Owner baru diaktifkan dan diverifikasi sebelum transfer menyusutkan akses owner lama.

## 10. Keamanan aplikasi

Parse input ke canonical form sekali, schema unknown-field rejection, Unicode dan limit panjang, enum/UUID/date/numeric, nesting/array/payload dan query allowlists. Gunakan Prisma typed methods atau parameter binding pada raw query, dengan dynamic ordering berbasis enum kode. Jangan lipat client DTO ke model persistence. Validasi object-level di dalam query dan state dalam transaksi. Ulang otorisasi pada replay receipt. Escape sink teks, render typed WYSIWYG nodes, batasi maksimal nested nav sesuai invariant dan cap node sesuai schema. Tidak ada iframe bebas, SVG aktif, arbitrary HTML/JS/CSS. [Prisma raw queries](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/raw-queries) · [React DOM](https://react.dev/reference/react-dom/components/common).

## 11. Keamanan API

Matriks merujuk actual operation IDs dan membedakan pre-auth, public, self, academic, admin, sensitive read/write, upload, download, export, workload, HMAC dan probes. Semua body mematuhi kategori Phase 06. 429 membawa Retry-After, 503 bila keamanan sesi, publikasi atau pemrosesan berisiko tidak dapat dikonfirmasi. Per-class rate quotas dengan budget actor, IP/context dan cost. Permission/ratelimit tidak diambil dari input client. Attendance memverifikasi waktu, roster, closure dan uniqueness. Grade mengunci policy/submission dan published snapshot. SPMB mengunci quota dan verified identity dalam konversi. Swagger production off by default, canonical staging private dengan auth, contoh sintetis, pemisahan public spec dan privileged try-out dibatasi. [API security matrix](pendhub-backend/docs/security/API-SECURITY-MATRIX.md).

## 12. Keamanan database

Role runtime typed DML terbatas, worker scope job/media/outbox, migration DDL melalui window dengan approval, audit writer append-only, backup read/job yang terisolasi, monitor metrics, dan maintenance time-bound. Tidak memakai role superuser untuk runtime, tidak membuka DB ke internet, pisahkan pools dan set timeout sesuai p95, lock budget dan retry Phase 06. Scoped export/backup serta evidence dipantau. Constraint Phase 05 meliputi referential integrity, owner guard, history, idempotency, uniqueness, quota dan locked snapshots. [PostgreSQL roles](https://www.postgresql.org/docs/current/user-manag.html).

## 13. Keamanan media

Upload authenticated intent purpose/MIME/size/filename, generated provider key, immutable checksum, scan exact staged bytes. Fail-closed pada scanner salah/timeout/unknown. Cap awal 10 MiB image, 20 MiB PDF private, 5 MiB CSV; allowlist final dan provider belum disetujui. Pilihan storage/scanner dan isolasi pada SDEC-017–019. Private download gateway scope live, attachment/nosniff/no-store dan internal fetch signed singkat. No Range baseline. Public gateway menguji approved active state serta parent variants. Revoke commit menolak request baru, purge lapisan terkelola dan ukur target stream aktif ≤10 detik. Bytes yang sudah diterima dapat tetap ada di perangkat. Monitor incomplete upload, orphan cleanup, scanner updates dan reconcile digest.

## 14. Keamanan website

Next SSR hanya menggunakan approved public DTO, konfigurasi server-only, URL HTTPS yang diizinkan dan canonical internal. Presence string, preview, metadata, sitemap, HTML, JSON dan optimizer dibatasi kelas data. Policy egress allowlist protokol/origin, validasi resolved address dan redirect per hop yang diizinkan, deny jaringan privat/metadata endpoint kecuali internal service route yang ditetapkan, serta deadline dan cap byte. Asset berbasis known gateway serta generated object key. HEAD primary and epoch mengikat dependency cache. 404 withdrawn/absent, 503 jika safe state tidak diketahui. Preview POST clean URL, one-use hashed grant, TTL usulan 2/5 menit, live revocation, no-store/noindex/no-referrer. HMAC raw body/timestamp event private, dedupe event ID + fingerprint, expiry, rotation dan proof per epoch/scope. [Next.js data security](https://nextjs.org/docs/app/guides/data-security).

## 15. Anti-defacement dan spam perjudian

Separate authors/publishers, review independen untuk risiko terpilih, allowlisted links, CSP, audit revisi, Git/release control, registrar MFA/transfer lock dan immutable production build. Monitor perubahan link, hidden DOM, redirect, canonical, OG, sitemap, public routes, source artefact/digest, DNS, cert dan login privileged. Respons menahan publish terdampak, menjaga bukti, cabut sesi/credential, restore revisi atau artefak tepercaya, purge dan cek ulang halaman/metadata/media/DNS. Pantau pascapemulihan dan simpan tindakan perbaikan.

## 16. Infrastruktur

Pakai ingress HTTPS, TLS 1.2/1.3 sesuai policy dukungan, verified proxies, Host allowlist, private subnets, SSH keys dan MFA admin jump path. HSTS setelah validasi seluruh host yang dicakup, nosniff, Frame protection via CSP, strict referrer dan Permissions-Policy minimal. Container non-root, filesystem read-only bila cocok, deny privilege/docker socket, cap resource dan rotasi log. Health dan scanner private, monitor disk/cert/pools. [Express production security](https://expressjs.com/en/advanced/best-practice-security/).

## 17. Supply chain dan patch

Pin lockfiles dan base image by digest, protect branches, review PR, isolated runners dan CI least access, review SBOM/dependencies/secrets/SAST/image serta verifikasi provenance. Publisher artifact dan school release approver dipisah. Patch melalui impact triage, compatibility, preflight backup, controlled rollout dan rollback. Sekolah menyimpan artefak trusted serta akses admin sendiri.

## 18. Manajemen rahasia

Secrets per sekolah dan environment, store externalized, ACL per workload, short expiry sedapatnya, in-transit encryption, metadata key ID dan rotation evidence. Custodian sekolah dan recovery independen, break-glass time-bound dan diaudit. Pisahkan JWT signing, MFA AEAD, HMAC, DB/storage, provider mail, CI dan backup encryption. Browser builds tidak menerima rahasia server.

## 19. Privasi dan data anak

Scope and purpose dicatat per data class, private by default, registry lawful basis, wali/consent bila diwajibkan dan DPIA applicability, field allowlists public/private, verifikasi rights requests, kontrol retention, export/deletion, legal hold dan restore ledger. Review vendor processing, residency dan transfer lintas negara. Tidak ada analytics/tracking pihak ketiga untuk data anak tanpa penilaian dan approval. UU PDP menetapkan data anak sebagai data spesifik dan perlakuan pemrosesan khusus. Pasal 25 mengatur persetujuan orang tua dan/atau wali untuk pemrosesan data anak sesuai ketentuan peraturan. Legal sekolah menentukan penerapan, bukti persetujuan, DPIA untuk pemrosesan berisiko tinggi, penanganan transfer dan hubungan PDP dengan PP 17/2025 serta Permen Komdigi 9/2026. [UU 27/2022](https://peraturan.bpk.go.id/Download/224884/UU%20Nomor%2027%20Tahun%202022.pdf) · [PP 17/2025](https://peraturan.bpk.go.id/Details/316698/pp-no-17-tahun-2025) · [Permen Komdigi 9/2026](https://jdih.komdigi.go.id/produk_hukum/view/id/1007/t/peraturan%2Bmenteri%2Bkomunikasi%2Bdan%2Bdigital%2Bnomor%2B9%2Btahun%2B2026).

| Kelompok | Baseline desain dan bukti yang dibutuhkan |
| --- | --- |
| Identitas siswa, wali, presensi, nilai dan SPMB | Perlu definisi purpose/legal basis per workflow, minimisasi field, scope actor/assignment, waktu retensi, hak koreksi dan verifikasi wali bila relevan. |
| Pegawai, publikasi pendidik dan foto | Data HR tetap privat. Public snapshot hanya field dan aset yang lolos persetujuan, purpose dan bukti hak penggunaan. |
| Email, analytics, monitoring dan backup | Hanya approved provider dan data minimum, cek lokasi, instruksi pemroses, retention, erasure dan akses. Backup melindungi histori dan reapply privacy ledger sebelum kembali melayani. |

## 20. Monitoring dan audit

Sekolah memiliki UTC time source, requestId, alert routes, auth/replay/approval privilege, unauthorized object accesses, grade/attendance/admission changes, media/scan/revoke, CMS publish, deploy, backup failure dan signal heartbeat. Log audit append-only, hasil deny dicatat teredaksi. Jangan simpan raw tokens, passwords, MFA secrets/codes, preview proof, private URLs, medical detail atau full documents dalam log. Incident evidence khusus memakai custodian, minimal access, integrity dan retensi yang disetujui.

## 21. Incident response

Incident lead sekolah memegang SEV classification, containment, evidence chain, escalation dan recovery. Privacy/legal mengendalikan keputusan pemberitahuan. Playbook mencakup kompromi akun dan infrastruktur, paparan data, integritas akademik, malware dan defacement. [Incident Response](pendhub-backend/docs/security/INCIDENT-RESPONSE.md).

## 22. Backup dan pemulihan

Backup konsisten DB, media, school config dan manifest, release metadata dan keys melalui escrow terpisah. Encrypted off-site, immutable dan independent credentials. Restore bersih terisolasi, verify roles/metadata/checksum, replay approved revoke dan deletion ledger, expire sesi/job lease terdampak dan purge sebelum ingress. Target RPO ≤24 jam dan RTO ≤4 jam dibuktikan dengan drill sekolah.

## 23. Gate rilis

Sebelum implementasi, terapkan scope CD-011/013/014 yang disetujui dan pertahankan gate field guru, collision binding dan provider. Selama implementasi, gunakan strict middleware/repository, secure rendering, rate budgets, telemetry dan tests. Sebelum release, P0 acceptance passed, zero unresolved Critical/High, test plan evidence, hardening, legal and school sign-off, backup/restore, rollback dan incident drill. Continuous ops mencakup patching, monitoring, rotation, access review dan restore recertification. [Security Test Plan](pendhub-backend/docs/security/SECURITY-TEST-PLAN.md).

## 24. Ringkasan keputusan

Proposal mempertahankan RS256 sesuai opsi ADR-004, cookie host-only, digest-only refresh, scoped authorization, HMAC publication, provider-agnostic storage, scanner fail-closed, dan school-led incident response. SDEC memisahkan baseline yang diwarisi dari pilihan yang menunggu persetujuan.

## 25. Resolusi temuan

35 finding IDs dirunut dari changelog PRD 1.1. Register memetakan ADR, kontrak/database, kontrol, sisa risiko dan bukti. Ancaman dan kontrol dalam desain menggunakan status terbuka hingga implementasi dan verifikasi. [Security Decisions](pendhub-backend/docs/security/SECURITY-DECISIONS.md).

## 26. Keputusan terbuka

Prioritas implementasi dan verifikasi meliputi exact step-up, optimistic version, field allowlist guru, refresh binding/classifier dan MFA recovery. Storage, scanner, issuer and stream SLO membutuhkan pilot. Legal, retention, custody dan support release memerlukan sekolah. UI/UX Phase 08 boleh dirancang setelah instruksi eksplisit. Flow yang diblokir membutuhkan state pending/denied dan persetujuan sebelum implementasi.

## 27. Referensi dan changelog

Baseline lokal adalah System Architecture, tiga PRD 1.1, arsitektur repository, Phase 05, Phase 06 dan panduan integrasi. Standar eksternal dibaca sebagai referensi desain. [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/) · [OWASP ASVS 5.0.0](https://asvs.owasp.org/) · [RFC 9700 refresh rotation](https://www.rfc-editor.org/rfc/rfc9700.html).

2026-12-05 · Phase 07 · Threat model, controls, decision and revision registers, per-operation matrix, test plan, hardening, incident playbooks, frontend baselines.

## Penutupan desain keamanan Phase 09

RS256 menjadi approved algorithm dengan allowlist, issuer/audience/exp, sid/kid, minimal claims, signing keys per sekolah dan environment, planned rotation dan emergency revoke. CD-012 memperbolehkan bounded collision hanya bila binding dapat dipertanggungjawabkan, lima detik hanya kandidat uji. Safe reauthentication bila tidak terbukti. CD-011 menerapkan scoped one-use proof pada tujuh aksi REV-009 tanpa melemahkan RBAC, approval independen dan owner guard. CD-014 mewajibkan version owner yang monotonic. Discovery siswa/pegawai hanya self-linked dan tidak menggantikan authorization mutation. CD-015 mempertahankan field write deny-by-default. CD-018 conditioning proof per kebijakan dan CD-019 P0 domain status. CD-022 workload audience, instance HMAC, no-store/noindex, event and purge evidence terpisah serta head fail-safe. Gate produksi dan school/legal/provider verification masih berlaku. 

## Changelog Phase 09

Sinkronisasi approved design dengan kontrak artifact 2.0.0. Tidak ada bukti runtime baru.
