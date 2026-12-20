# PendHub Dashboard — Design System

Phase 08, diselaraskan Phase 09 · Usulan · PRD 1.1 dan API v2.0.0

## Arah visual

Modern Enterprise Dashboard. Surface putih dan neutral, biru sebagai default portal, heading jelas dan kepadatan tabel terukur. Satu tindakan utama per tampilan. Gunakan teks untuk arti status dan angka. Chart hanya saat mendukung perbandingan dan menyertakan tabel alternatif. School appearance yang diubah operator hanya mengatur website. Dukungan branding dashboard memerlukan keputusan P1 mengenai aksesibilitas, konfigurasi dan kompatibilitas. Dark mode P1 opsional setelah pasangan warna, chart, focus dan form diuji ulang.

## Token semantik

| Scale | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 950 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Blue | #EFF6FF | #DBEAFE | #BFDBFE | #93C5FD | #60A5FA | #3B82F6 | #2563EB | #1D4ED8 | #1E40AF | #1E3A8A | #172554 |
| Slate | #F8FAFC | #F1F5F9 | #E2E8F0 | #CBD5E1 | #94A3B8 | #64748B | #475569 | #334155 | #1E293B | #0F172A | #020617 |

| Token | Usulan | Pemakaian dan pasangan |
| --- | --- | --- |
| Canvas / surface / raised | #F8FAFC / #FFFFFF / #FFFFFF | Canvas, panels/tables, elevated modal. |
| Border decorative / control | #CBD5E1 / #64748B | Separator vs batas input yang harus terlihat. |
| Text primary / secondary | #0F172A / #475569 | Body/headings dan secondary/help di background terang. |
| Accent / on-accent | #1D4ED8 / #FFFFFF | Primary action/link. Hover #1E40AF, active #1E3A8A, selected #DBEAFE dengan #1E3A8A. |
| Focus ring / offset | #1D4ED8 / #FFFFFF | Ring 2 px dan offset 2 px; pada permukaan biru ring dual-tone, text fokus tidak tertutup sticky region. |
| Disabled surface / text | #F1F5F9 / #64748B | Inactive control dan label accessible; alasan disabled dalam teks aktif terpisah. |
| Success bg / text | #DCFCE7 / #166534 | Tindakan confirmed atau PRESENT terverifikasi. |
| Warning bg / text | #FEF3C7 / #92400E | LATE, expiry atau pending, sertakan label mode domain. |
| Error bg / text | #FEE2E2 / #991B1B | Reject, validation, failed; ABSENT hanya final atau status authoritative. |
| Info bg / text | #DBEAFE / #1E40AF | Draf/scheduled atau informasi.
| Neutral bg / text | #F1F5F9 / #334155 | Not yet, locked, revoked atau state yang perlu penjelasan netral. |

Pada baseline, teks biasa memenuhi target kontras ≥4,5:1, teks besar ≥3:1, dan komponen/batas penting ≥3:1 pada pasangan yang ditentukan. Uji setiap state dan perbedaan modes saat implementasi. Focus ring ganda diperlukan di atas bg yang mendekati warna ring.

## Tipografi

Inter self-host terverifikasi atau system sans fallback. Font size pakai rem dan zoom native. Numeric metrics memakai tabular figures. Nilai kosong tampil “Belum diisi” atau em dash berlabel accessible; angka 0 tampil sebagai 0.

| Peran teks | Size / line-height | Weight |
| --- | --- | --- |
| H1 halaman | 28/36 px, mobile 24/32 | 650–700 |
| H2 section | 22/30 | 650 |
| H3/card | 18/26 | 600 |
| Body | 16/24 | 400 |
| Table/body compact | 14/22 | 400 |
| Label/form/button | 14/20 | 600 |
| Helper, error dan metadata | 13/20 | 400–500 |
| Angka metric | 28/36 | 650–700 |

## Spacing dan layout

Skala px 4, 8, 12, 16, 20, 24, 32, 40, 48, 64. Sidebar 248 px, compact 72 px untuk ukuran yang mendukung, header 64 px desktop dan 56 px mobile. Desktop grid 12 kolom gap 24 px, tablet 8 gap 16, mobile 4 gap 12. Dashboard content maksimum 1440 px, halaman form 720 px, autentikasi 440 px. Sections gap 24–32, card padding 16–24, form stack gap 16 atau 24 antarseksi, table padding 12 horizontal/10 vertikal dan row baseline 44 px. Radius 6/10/14 px untuk input/panel/dialog. Elevation 0 untuk mayoritas surface, shadow sederhana untuk overlay/dialog dan kontras melalui border saat bergerak.

| Breakpoint | Susunan |
| --- | --- |
| 320–599 | Satu kolom, drawer untuk nav/filter, step forms dan primary actions minimal 44 px. |
| 600–899 | 1–2 kolom, discovery work sesuai viewport dan landscape. |
| 900–1199 | 2–3 kolom dan sidebar compact bila konten cukup. |
| 1200–1599 | Sidebar penuh dan panels sejajar sesuai kebutuhan. |
| ≥1600 | Limit readable width, gunakan extra space untuk reference/context, hindari melebarkan line length. |

## Interaksi dan status

| State | Perlakuan |
| --- | --- |
| Default, hover, active | Default jelas lewat label dan affordance; hover ringan untuk pointer, active lebih gelap, keyboard equivalent. |
| Focus | Ring offset visible, fokus sumber kembali saat dialog/drawer ditutup, tidak hilang saat refetch. |
| Selected | Aria-selected/aria-current sesuai widget, teks atau icon tambahan. |
| Disabled dan blocked | Inactive bounded scope serta alasan berdekatan; kondisi tooltip bukan satu-satunya sumber. |
| Loading | Tampilkan inline progress dan aria-busy; state loading menahan aksi yang sedang dikirim saja. |
| Error dan success | Error inline + summary yang link ke field; success setelah server mengonfirmasi, status diumumkan ringkas. |
| Pending | Pending approval, verifikasi, scanner, background job atau purge punya label domain berbeda. |

Pakai icon Tabler yang familier untuk section, status, warning dan aksi. Ikon dekoratif aria-hidden. Icon-only membutuhkan accessible name dan target yang memadai. Jangan mengandalkan posisi, warna dan ikon saja. Status grade “Draf tersimpan”, “Dikirim”, “Disetujui”, “Terbit” dan “Terkunci” berbeda. Presensi memisahkan presence, verifikasi dan receipt waktu. Media memisahkan sent, scan, classification, publication dan revoked.

## WCAG dan QA

Target WCAG 2.2 AA. Siapkan keyboard only, focus order, focus visible dan tidak tertutup, semantics headings/table/dialog/error/aria-live, skip to content, non-text contrast, reflow 320 CSS px serta 200% text zoom, reduced motion, dan 44 px target utama sebagai preferensi produk. Periksa baseline WCAG 24 px beserta exception, tidak memakai exception sebagai default design. Table horizontal scroll lokal bila matriks esensial, menyediakan format daftar/form edit alternatif untuk gradebook. Screen reader umum dan browser mobile pilot. Verifikasi actual rendered states sebelum menyatakan conformant. [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

## Changelog Phase 09

CD-024 mengunci Mantine UI/Form/Charts dan Tabler. Status proof expired, approval mismatch, concurrency conflict dan presensi eligibility memakai state backend pada artifact 2.0.0.
