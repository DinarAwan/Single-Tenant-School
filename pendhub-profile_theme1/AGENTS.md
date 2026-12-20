# AGENTS.md — PendHub Profile Theme 1

Template 01 Modern Academic adalah website publik independen per sekolah. Gunakan Next.js App Router, TypeScript strict, Tailwind CSS, semantic CSS custom properties, Lucide React, Native Fetch server-side, Server Components saat sesuai, SSR untuk mutable publication head, Metadata API, restricted Next Image, Playwright dan npm. Ikuti [PRD](PRD-WEBSITE-TEMPLATE.md), [arsitektur](ARCHITECTURE.md), [integrasi public API](docs/API-INTEGRATION.md), [security](docs/SECURITY.md), [website IA](docs/ui-ux/WEBSITE-ARCHITECTURE.md) dan [design system](docs/ui-ux/DESIGN-SYSTEM.md). Pin public artifact 2.0.0 dan gunakan wire `/api/v1`.

Otoritas berurutan: tugas eksplisit berwenang, AGENTS.md yang berlaku, approved product/implementation baseline, canonical docs, konvensi terverifikasi, proposal. Jika konflik material, cek pemilik dokumen dan keputusan terbaru, jelaskan dampak dan minta approval atas scope terkait. Cek cwd dan Git jika ada. Pertahankan user changes dan lakukan commit/push/deploy hanya dengan otorisasi eksplisit.

## Boundary dan styling

- Public DTO explicit allowlist. Akses backend sesuai public spec. Preview hanya melalui workflow scoped yang ditetapkan. Akses DB langsung, backend source import, admin credential luas, private media dan data privat siswa/nilai/presensi/SPMB dilarang.
- Template ID/version dikendalikan deployment. Pertahankan repo independen, layout dan components milik template. Runtime switching dan shared theme engine di luar scope.
- School name, address, logo, favicon, contact, colors, statistics dan article content berasal dari trusted configuration atau public API. Pakai safe fallback manifest yang disetujui. Sembunyikan statistik sampai approved public projection; synthetic data hanya fixtures.
- Tailwind utilities dan manifest-compatible semantic CSS custom properties. Terapkan HEX/color contrast validation, WCAG AA, semantic HTML, responsive layout, minimal motion dan reduced-motion. Tolak arbitrary CSS. Pakai approved media URLs dari allowlisted origin dan image restrictions yang menghormati revocation.
- Render content terstruktur melalui typed, allowlisted nodes. Validasi URLs dan redirects. Tolak unsafe nodes, JavaScript CMS dan dangerous HTML. Pertahankan CSP.

## Publication, preview dan SEO

Primary head, revision, tombstone dan media revocation menentukan apa yang boleh dirender. Body cache hanya dipakai bila revision cocok dengan verified head. Hilang atau withdrawn mengikuti 404; validity tidak diketahui mengikuti 503. Cegah stale fallback untuk withdrawn/revoked content. Delivery receipt dan purge proof terpisah.

Preview hanya exact revision dan scoped workload audience. Grant singkat, single-use, no-store/noindex, validated ingress dan clean redirect. Lindungi proof/credentials dari URL, logs, headers eksternal dan client bundles. HMAC publication signature per instance, replay/dedupe dan provider/rotation evidence mengikuti CD-022. Implementasikan safe failure saat proof atau verifier belum tersedia. Production provider/stream/scan verification dan legal/privacy tetap gate.

Gunakan Metadata API, trusted canonical origin, sitemap/Open Graph dari public verified DTO, semantic headings dan safe redirects. Jaga anti-SEO-spam. Preview, missing dan unknown publication jangan dimasukkan sitemap. Restrict optimizer, cache dan indexing pada fixture test untuk memastikan publication policy.

## Kode dan verifikasi

Gunakan strict TypeScript, typed boundaries, `unknown` plus narrowing, runtime validation dan explicit errors. Ikuti PascalCase components/types, camelCase functions/hooks, kebab-case feature dirs serta wire names canonical. npm dan lockfile repo mandiri. Review runtime/platform, peers, support, license dan security. Frontend env publik, server secrets hanya di server dan dipisah per environment dan sekolah. Jangan gunakan production data dalam tests.

Sebelum edit, identifikasi source, kontrak, gates dan file terkait. Review diff dan docs setelah edit. Jalankan public DTO/rendering tests, unsafe-content/token tests, branding contrast, publication failure/503, revocation/404, preview isolation, responsive/a11y dan Playwright E2E sesuai fitur. Laporkan bukti aktual, kegagalan dan batas verifikasi. Runtime dan production readiness mengikuti release gate.
