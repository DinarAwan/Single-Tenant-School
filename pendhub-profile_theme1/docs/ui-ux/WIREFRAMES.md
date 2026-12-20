# PendHub Website Template 01 — Wireframes

Phase 08 · Low fidelity tekstual. Brackets menunjukkan region, bukan markup atau implementation. Semua nama data dan keadaan adalah placeholder label konseptual. Uji desain pada viewport 320–1440 px; aksesibility focus dan scope backend melekat pada setiap aksi. Rute bertanda provisional disampaikan sebagai wireframe gated.

## WW-001 — Beranda desktop

Rute W-HOME.

```text
┌ Logo dan nama, skip link dan navbar dua tingkat; Portal dan SPMB
│ Hero judul singkat dan CTA di kiri; approved image di kanan. Pengumuman, profil/sambutan, program, berita, agenda dan galeri saat tersedia.
│ Kontak, privasi dan tautan portal scoped pada footer; section opsional hanya yang terbit.
└ Nav desktop memiliki landmark, satu H1 dan CTA portal berlabel.
```

## WW-002 — Beranda mobile

Rute W-HOME.

```text
┌ Logo nama dan tombol Menu
│ Disclosure nav / close button; CTA tetap terlihat tanpa hover
│ Hero teks dan CTA sebelum gambar; pengumuman, program dan berita satu/dua kolom; sections stack.
└ Footer kontak/privasi, reduced motion dan touch target 44 px.
```

## WW-003 — Profil sekolah

Rute W-PROFILE.

```text
┌ Breadcrumb dan H1 Profil
│ Jump links sejarah/visi-misi/sambutan bila ada
│ Identitas verified, narasi typed, visual approved opsional.
└ Kontak resmi bukan data pegawai raw; absent section disembunyikan.
```

## WW-004 — Program akademik

Rute W-PROGRAM.

```text
┌ H1 Program akademik
│ Kartu 1/2/3 kolom; judul, summary terbit, link halaman sah
│ Program dan jurusan hanya jika dipublikasikan; empty state daftar panjang.
└ CTA ke SPMB jika valid dan relevan.
```

## WW-005 — Daftar berita

Rute W-NEWS.

```text
┌ H1 Berita dan form pencarian
│ Category dan sort allowlist lalu jumlah jika API menyediakan
│ Kartu judul/tanggal/ringkasan; 20/page sesuai default backend.
└ Pagination dengan aria-current; search zero berbeda dari error.
```

## WW-006 — Detail artikel

Rute W-ARTICLE.

```text
┌ Breadcrumb > H1 > tanggal terbit
│ Satu kolom content 65–72ch, image approved bila ada
│ Blok text heading link media yang valid.
└ Canonical terverifikasi, alt/media, no stale withdrawn.
```

## WW-007 — Galeri

Rute W-GALLERY.

```text
┌ H1 Galeri
│ Grid gambar aktif dengan caption, daftar album bila diberikan
│ Approved media link; kiosk dapat memakai keyboard dan list.
└ Revoked derivative disembunyikan atau 404 bila resource utama.
```

## WW-008 — Pendidik

Rute W-EDUCATORS.

```text
┌ H1 Pendidik
│ Kartu nama publik dan jabatan, foto approved opsional
│ Layout 1 hingga 3 kolom, text bio bila field ada.
└ Tanpa kontak HR dan tanpa data sebelum approved.
```

## WW-009 — Informasi SPMB

Rute W-ADMISSIONS.

```text
┌ H1 Informasi penerimaan
│ Periode, jalur, syarat, FAQ dan waktu yang authority berikan
│ CTA Buka portal pendaftaran, periode kosong tampil sebagai informasi resmi.
└ Domain allowlist dan CTA aman; hasil individu tetap di portal.
```

## WW-010 — Kontak

Rute W-CONTACT.

```text
┌ H1 Kontak sekolah
│ Alamat/jam resmi dan tautan telepon/email bila tersedia
│ Tautan peta opsional yang disetujui; tidak menaruh iframe bebas.
└ Kontak dan privasi footer tanpa detail internal.
```

## WW-011 — Halaman 404

Rute W-NOTFOUND.

```text
┌ H1 Halaman tidak tersedia
│ Pesan ringkas untuk absent/withdrawn
│ Tautan aman ke Beranda atau Berita tanpa memuat rute lama.
└ Status HTTP 404 dan noindex.
```

## WW-012 — Halaman 503

Rute W-UNAVAILABLE.

```text
┌ H1 Layanan sementara tidak tersedia
│ Pesan status publikasi tidak dapat dipastikan
│ Tombol Coba lagi terbatasi, kontak resmi hanya jika dapat dibuktikan aman.
└ Status HTTP 503, no-store dan Retry-After bila tersedia.
```

## WW-013 — Preview template terpasang

Rute W-PREVIEW.

```text
┌ Pita Preview revisi di atas chrome
│ Render actual template sesuai grant dan revisi saat ini
│ Desktop/mobile sesuai viewport, tombol kembali ke dashboard trusted. Expired letakkan panel aman.
└ Noindex/no-store/no-referrer dan tanpa token pada URL.
```
