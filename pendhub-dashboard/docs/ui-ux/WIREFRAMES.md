# PendHub Dashboard — Wireframes

Phase 08 · Low fidelity tekstual. Brackets menunjukkan region, bukan markup atau implementation. Semua nama data dan keadaan adalah placeholder label konseptual. Uji desain pada viewport 320–1440 px; aksesibility focus dan scope backend melekat pada setiap aksi. Rute bertanda provisional disampaikan sebagai wireframe gated.

## DW-001 — Masuk

Rute D-LOGIN.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Identitas sekolah dan heading Masuk
[Nav berizin]  [Konten] Field akun, Password dengan show/hide, link Lupa password
               [Aksi]   Masuk; pesan aman di atas form

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Form satu kolom, keyboard input penuh; fokus error ringkas
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-002 — Challenge MFA

Rute D-MFA.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Kembali aman ke Mulai masuk, judul Verifikasi
[Nav berizin]  [Konten] Input kode tunggal mendukung paste; kode pemulihan bila tersedia
               [Aksi]   Verifikasi; challenge expired tampil dekat input

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Full width, jangan pakai enam field sebagai satu-satunya opsi
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-003 — Aktivasi dan enrollment MFA

Rute D-ACTIVATE D-ENROLLMFA.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Judul Aktivasi; step sesuai proof
[Nav berizin]  [Konten] Password dan konfirmasi; setup MFA hanya pada step sah, recovery codes sekali
               [Aksi]   Konfirmasi atau minta petugas resmi

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Stack form, tombol salin kode untuk recovery sekali dan instruksi aman
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-004 — Ringkasan owner

Rute D-OVERVIEW D-PRIVILEGE.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Ringkasan sekolah dan navigasi Keamanan
[Nav berizin]  [Konten] Antrean perubahan istimewa; tautan sesi, audit dan konfigurasi berizin
               [Aksi]   Buka antrean; state blocked pada protected workflow

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Prioritaskan antrean dan akses sesi, jangan munculkan private scores
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-005 — Ringkasan kepala sekolah

Rute D-OVERVIEW D-GRADEAPPROVAL.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Periode aktif dan cakupan kartu
[Nav berizin]  [Konten] Siswa/pegawai dari DTO, rekap presensi dan antrean nilai bila berizin
               [Aksi]   Tinjau approval atau buka laporan

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Kartu disusun atas tindakan penting; tooltip tidak wajib bagi pemahaman
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-006 — Ringkasan operator

Rute D-OVERVIEW D-PUBLICATION.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Header sekolah, periode, quick actions berizin
[Nav berizin]  [Konten] Daftar master, draft CMS, media diproses dan sinkronisasi gagal
               [Aksi]   Buka siswa / draft / feedback sync

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Kartu aksi dan event ringkas tanpa menjanjikan angka yang belum ada
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-007 — Beranda guru

Rute D-PORTALHOME D-ATTENDANCE.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Jadwal dan cakupan assignment saat ini
[Nav berizin]  [Konten] Jadwal hari ini, kelas aktif, presensi diri, sesi siswa, tautan gradebook
               [Aksi]   Kelola sesi sesuai izin; Pengumuman

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Satu CTA utama sesuai konteks; jadwal list per jam sekolah
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-008 — Beranda siswa

Rute D-PORTALHOME D-SELFCHECKIN.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Halo dan konteks enrollment sendiri
[Nav berizin]  [Konten] Jadwal hari ini, kartu status presensi, nilai terbit terbaru dan pengumuman
               [Aksi]   Buka check-in jika sesi terbukti eligible

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Tugas utama sebelum kartu histori, tidak perlu scroll untuk CTA
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-009 — Beranda staf

Rute D-PORTALHOME D-SELFWORK.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Konteks jadwal pribadi dan waktu sekolah
[Nav berizin]  [Konten] Occurrence terverifikasi bila tersedia, histori sendiri dan koreksi
               [Aksi]   Masuk/Keluar sesuai state server

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] CTA besar berdasarkan data discovery dan allowed actions
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-010 — Ringkasan panitia

Rute D-ADMISHOME D-ADMISSIONLIST.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Jalur dan periode dengan mandat efektif
[Nav berizin]  [Konten] Ringkasan kuota, antrean verifikasi, status konversi dari server
               [Aksi]   Buka antrean, jangan hitung jumlah dari kumpulan row parsial

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Filter berbentuk drawer, prioritas tugas yang sah
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-011 — Portal pendaftar

Rute D-APPLYHOME D-APPLICATION.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Progress aplikasi yang dimiliki
[Nav berizin]  [Konten] Kartu status, perubahan yang diminta dan dokumen pending
               [Aksi]   Lanjutkan draft atau baca hasil pribadi

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Step tetap terlihat, low-bandwidth tanpa prefetch dokumen privat
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-012 — Daftar siswa

Rute D-STUDENTS.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Toolbar nama halaman dan Tambah bila berizin
[Nav berizin]  [Konten] Cari/filter server, columns scoped, paginator
               [Aksi]   Buka detail, import/export terkendali

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Switch daftar ringkas, pilih sort/filter via drawer
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-013 — Detail siswa

Rute D-STUDENT.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Nama yang diizinkan dan status dari backend
[Nav berizin]  [Konten] Tabs histori/enrollment/presensi/nilai/wali/akun sesuai scope
               [Aksi]   Ubah hanya field berizin; konfirmasi archive/transfer

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Persist tab dalam rute, daftar ringkas dan field redacted
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-014 — Detail pegawai

Rute D-EMPLOYEE.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Identitas HR scoped dan status employment
[Nav berizin]  [Konten] Akun, assignment, wali kelas, jadwal dan histori dalam tabs
               [Aksi]   Tautkan akun, edit bila gate terbuka, buka editor profil publik terpisah

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Tabs overflow terarah, public projection tidak menyalin HR
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-015 — Kalender akademik

Rute D-CALENDAR.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Periode dan zona sekolah
[Nav berizin]  [Konten] Daftar kalender dan hari libur, heading bulan
               [Aksi]   Edit hari bila berizin, konfirmasi dampak

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Agenda chronologic sebagai default mobile
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-016 — Jadwal kelas

Rute D-SCHEDULE.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Selector periode, kelas dan pegawai sesuai kontrak
[Nav berizin]  [Konten] Timetable mingguan, side list konflik backend
               [Aksi]   Tambah atau ganti occurrence sesuai version scope

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Agenda/list toggle; hindari tactical scroll seluruh halaman
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-017 — Enrollment dan periode

Rute D-ENROLL D-REOPEN.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Periode aktif dan state dari backend
[Nav berizin]  [Konten] Panel enrollment lama dan proposed kelas/tanggal, reopening terpisah
               [Aksi]   Konfirmasi transfer exact; permintaan reopen scoped

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Stack before/after, date/time selalu zona sekolah
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-018 — Kelola sesi presensi

Rute D-ATTENDANCESESSION.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Kelas, tipe, interval dan status sesi
[Nav berizin]  [Konten] Roster dengan status presensi + verifikasi, tindakan manual/approval sesuai izin
               [Aksi]   Buka, tutup atau finalisasi pada state sah

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Kartu roster dengan aksi contextual, label tujuan finalisasi
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-019 — Check-in siswa di ponsel

Rute D-SELFCHECKIN.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Nama sesi dan kelas minimal dari discovery self-scoped
[Nav berizin]  [Konten] Waktu sekolah, eligibility dan status koneksi; receipt terpisah
               [Aksi]   CTA Catat kehadiran minimal 44 px; retry key yang sama bila aman

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Satu kolom full-width, label receipt announced; sesi tidak diklaim tanpa data sah
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-020 — Check-in/out kerja

Rute D-SELFWORK.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Jadwal aktif dan timezone sekolah
[Nav berizin]  [Konten] Masuk/keluar, status late atau koreksi bila authoritative
               [Aksi]   CTA masuk/keluar saat occurrence yang sah sudah diketahui

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Pisah tombol sesuai state dan tempatkan di area nyaman, no client timestamp
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-021 — Gradebook

Rute D-GRADEBOOK.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Assignment, periode, versi dan status draft
[Nav berizin]  [Konten] Tabel nama penilaian/entry/validation; blank tampil Belum diisi dan 0 tetap 0
               [Aksi]   Simpan draft, review perubahan lalu submit

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Tampilan per siswa/assessment; edit keyboard juga tersedia pada desktop
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-022 — Review dan publish nilai

Rute D-GRADEAPPROVAL.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Exact submission, aktor, versi dan status
[Nav berizin]  [Konten] Queue list dan panel review alasan/current snapshot
               [Aksi]   Approve/reject terpisah dari Publish

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Panel ditumpuk, confirm merangkum exact targets
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-023 — Form pendaftaran dan dokumen

Rute D-APPLICATION.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Progress step dan draft status
[Nav berizin]  [Konten] Data resmi typed, jalur, upload private/scan, recap
               [Aksi]   Simpan langkah, submit setelah prasyarat server

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Satu kolom dan resumable tanpa disimpan di localStorage
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-024 — Verifikasi berkas dan aplikasi

Rute D-ADMISSIONDETAIL.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Periode, jalur dan scope
[Nav berizin]  [Konten] Checklist requirement, status scan, review identitas, hasil dan kuota authoritative
               [Aksi]   Minta revisi / putuskan / konversi hanya saat siap

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Stack dan attachment download aman, proof ulang provisional jelas
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-025 — Editor artikel

Rute D-CMSEDIT.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Draft revision dan badge Publikasi terpisah
[Nav berizin]  [Konten] Form judul/slug/summary, structured editor, SEO dan media picker
               [Aksi]   Simpan draft → review → publish sesuai izin; actual preview via handoff

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Tabs form/body/SEO, unsaved status terlihat
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-026 — Pustaka media

Rute D-MEDIA D-MEDIADETAIL.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Grid/list, klasifikasi, filter status
[Nav berizin]  [Konten] Thumbnail approved aktif atau tile private redacted, scan/asset detail
               [Aksi]   Unggah, gantikan, cabut, hapus eligible

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Grid kecil atau list; detail bagian scroll sendiri tanpa preview raw
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-027 — Editor tampilan

Rute D-APPEARANCE.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Template dan versi read-only, status draft/terbit
[Nav berizin]  [Konten] Color picker plus HEX dan validation, eligible managed asset, ilustrasi desktop/mobile
               [Aksi]   Simpan / actual preview / publish berizin / restore draft

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Form di atas ilustrasi toggle viewport; keyboard dan fallback aman
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-028 — Role dan izin

Rute D-ROLES.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Role list / capability scope
[Nav berizin]  [Konten] Read-only roles + matrix permission, exact change summary untuk protected
               [Aksi]   Ajukan perubahan sesuai hak dan gate

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Horizontal matrix bisa memilih satu role lalu daftar izin text
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-029 — Approval privileged

Rute D-PRIVILEGEDETAIL D-USER.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Blocked pending contract revision dengan penjelasan
[Nav berizin]  [Konten] Requester, target, change, version, expiry, fingerprint cue dari API
               [Aksi]   Approve/reject/execute protected tetap disabled; flow step-up konseptual

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Urutan field jelas, fokus alert, jangan tunjukkan success provisional
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-030 — Audit dan peristiwa keamanan

Rute D-AUDIT.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Scope, periode dan filter
[Nav berizin]  [Konten] List UTC/local time, actor safe ref, event summary dan detail redacted
               [Aksi]   Lihat histori yang berizin dan tautan runbook

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Kartu event compact; severity dengan icon dan teks
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-031 — Laporan dan ekspor

Rute D-REPORT D-EXPORT.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Judul dan filter periode/type yang didukung
[Nav berizin]  [Konten] Ringkasan otoritatif di atas tabel scoped, chart opsional dengan data table
               [Aksi]   Terapkan filter; Ekspor; status/expiry dan download bila sah

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Mobile filter drawer, field utama tinggal terlihat, download tidak prefetch
[Feedback] loading / empty / denied / error / success otoritatif
```

## DW-032 — Impor CSV

Rute D-IMPORT.

```text
DESKTOP  [Konteks / breadcrumb / profil]  Wizard Upload, Validasi, Tinjau, Commit
[Nav berizin]  [Konten] Format yang tersedia, preview row/field dan konflik; warning all-or-nothing
               [Aksi]   Konfirmasi commit hanya bila batch valid

MOBILE   [Menu] [Judul] [Profil bila scoped]
[Konten / aksi teratas] Stack langkah dan error summary menuju row yang relevan
[Feedback] loading / empty / denied / error / success otoritatif
```

## Changelog Phase 09

D-SELFCHECKIN dan D-SELFWORK mengikuti discovery self-scoped artifact 2.0.0. Tombol mengikuti allowed actions, feedback dan receipt memakai hasil backend. Protected state mengikuti exact proof CD-011.
