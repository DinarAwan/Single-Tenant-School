# PendHub Website Template 01 — Design System

Phase 08, diselaraskan Phase 09 · Usulan · PRD 1.1 dan public OpenAPI 2.0.0

## Modern Academic

Website sekolah menampilkan identitas resmi, jalur informasi jelas dan akses ponsel yang cepat. Gunakan hierarchy sederhana, foto sekolah yang telah disetujui, heading informatif, surface ringan, dan primary CTA sesuai periode. Layout hero, grid, navigation dan footer dimiliki Template 01. Template masa depan boleh menggunakan layout sendiri dengan kontrak appearance yang sama.

## Mapping konfigurasi dan default

| Field manifest/API | Semantic token dan default usulan | Aturan |
| --- | --- | --- |
| primary_color | `--school-primary`, #17365D | Primary CTA, active nav, accent headings kondisi kontras. |
| secondary_color | `--school-secondary`, #0F766E | Secondary CTA filled atau section emphasis. |
| accent_color | `--school-accent`, #B45309 | Opsional, dekorasi/labels terkontrol. Pastikan pasangan aksesibel bila untuk teks. |
| background_color | `--school-background`, #F8FAFC | Canvas. Content cards putih stabil, section alternates light gray #F1F5F9. |
| text_color | `--school-text`, #0F172A | Body/title. Secondary text #475569 dari template jika valid. |
| logo_url, favicon_url | Brand media dari proyeksi public | HTTPS origin media khusus, approved dan active. Editor mengirim managed asset ID. Fallback text wordmark atau logo default bila URL invalid atau withdrawn. |
| typographyKey | Whitelist family jika manifest mengizinkan | Usulan heading Source Sans 3/Inter atau system sans, body Inter/system sans. Font self-host/verifikasi, zero external URLs dari input. |

Tipe, field, default terpasang dan compatibility berasal dari manifest yang berwenang. Proposal visual digunakan untuk prototype dan diverifikasi terhadap fallback manifest sebelum release. Text-on-primary/secondary usulan #FFFFFF. Check contrast per pasangan termasuk foreground, focus, secondary controls dan page backgrounds. Border decorative #CBD5E1, control #64748B pada surface terang. Button filled/outline/text, focus #1D4ED8 + white offset. Card editorial default border tanpa elevation, card poster gambar 16:9, gallery 4:3 dengan intrinsic dimensions, educator 1:1. Akses kontras dilindungi melalui fallback semantic pasangan yang sah setelah validate. Fallback warna/asset hanya kalau publication state terbukti aman. Head uncertain → 503.

## Tipografi dan grid

Hero H1 44/52 desktop dan 30/38 mobile, H2 30/38 desktop dan 24/32 mobile, heading kartu 18/26, body 16/26, meta 14/22, CTA 16/24 semibold. Prose 65–72ch. Spacing px 4, 8, 12, 16, 24, 32, 48, 64, 80, radius 8/12/16. Max header/content width 1280, section gaps 48–80 desktop dan 32–48 mobile. Header 64 px desktop / 56 mobile, footer columns collapse.

| Viewport | Layout |
| --- | --- |
| 320–599 | Mobile nav dengan trigger; hero teks sebelum image, satu kolom isi dan gallery 2 kolom bila muat. Padding 16 px. |
| 600–899 | Hero stack atau 2 area bila teks tetap terbaca, grid 2 kolom dan nav drawer. |
| 900–1199 | Desktop nav bila label muat, hero split, 2–3 col cards dan prose alternatif. |
| ≥1200 | Grid 12 dengan section alignment, header/footer full-width aligned, hero dibatasi content width. |

Gambar dioptimalkan sesuai DPR/viewport, memiliki width/height, hero only high priority jika tampil, gambar below fold lazy load dari gateway approved. Motion transisi ringan, tanpa carousel autoplay dan hormati reduced-motion.

## Aksesibilitas dan rendering

Landmark header/nav/main/footer, skip link, satu H1, urutan headings konsisten. Menu disclosure keyboard, focus kembali setelah ditutup, button dan anchors diberi label. Teks memenuhi WCAG 2.2 AA target 4,5:1, large 3:1, non-text controls 3:1, reflow 320 CSS px dan 200% text zoom, target utama 44 px. Informasikan state loading/error dengan aria-live terbatas, sediakan alt tepat atau kosong untuk dekoratif, no autoplay audio. Render block typed dan escape text; arbitrary raw styles, scripts dan arbitrary iframe di luar editor. Uji CTA, keyboard, sticky focus, mobile/tablet, valid/invalid branding dan OS reduced motion sebelum release. [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

## Changelog Phase 09

Tailwind CSS dan semantic CSS custom properties disetujui bersama Lucide React. Manifest tetap membatasi supported branding; rendering dan aksesibilitas perlu verifikasi implementasi. Public artifact 2.0.0.
