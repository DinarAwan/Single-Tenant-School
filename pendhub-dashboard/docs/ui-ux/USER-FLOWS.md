# PendHub Dashboard — User Flows and Acceptance

Phase 08, diselaraskan Phase 09 · Rancangan lintas portal/dashboard dan public handoff. Scope mengikuti PRD 1.1, API 2.0.0 dan profil keamanan. Gate blocked tetap berlaku saat diagram menggambarkan workflow setelah persetujuan. CTRL IDs merujuk katalog keamanan Phase 07. Bahasa UI Indonesia dan role permission server-side.

## J-001 — Masuk dan MFA pengguna internal

- **Aktor dan tujuan** Pengguna internal. Membuka portal dengan sesi sah.
- **Prasyarat dan entry** Konteks CSRF same-origin, akun aktif. D-LOGIN D-MFA.
- **Operasi dan izin** `getCsrfContext`, `login`, `verifyMfaChallenge`, `getMe`. Konteks diri, proof atau publik sesuai operasi.
- **Alternatif** Tanpa challenge bila backend mengizinkan; recovery code pada challenge sah.
- **Gagal** Proof salah/expired tetap di challenge atau buat konteks baru, pesan generik.
- **Kontrol dan selesai** CTRL-002 CTRL-005 CTRL-007 CTRL-038. Sesi sah dan navigasi capability siap.

```mermaid
flowchart TD
  N1["Masuk"]
  N2["Challenge bila diminta"]
  N3["Verifikasi"]
  N4["Muat cakupan akun"]
  A["Alternatif: Tanpa challenge bila backend mengizinkan; recovery code pada challenge sah"]
  E["Penolakan atau gagal: Proof salah/expired tetap di challenge atau buat konteks baru, pesan generik"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-002 — Aktivasi akun undangan

- **Aktor dan tujuan** Penerima undangan. Menyelesaikan aktivasi.
- **Prasyarat dan entry** Proof single-use via kanal resmi. D-ACTIVATE D-ENROLLMFA.
- **Operasi dan izin** `activateAccount`, `beginMfaEnrollment`, `confirmMfaEnrollment`. Konteks diri, proof atau publik sesuai operasi.
- **Alternatif** Tampilkan recovery codes sekali setelah enrolment, dukung legal device/browser.
- **Gagal** Expired/used ditanggapi pesan generik dan bantuan sekolah.
- **Kontrol dan selesai** CTRL-002 CTRL-007 CTRL-008. Akun teraktivasi, sesi normal hanya setelah syarat server.

```mermaid
flowchart TD
  N1["Baca proof"]
  N2["Atur password"]
  N3["MFA enrollment jika diwajibkan"]
  N4["Konfirmasi"]
  A["Alternatif: Tampilkan recovery codes sekali setelah enrolment, dukung legal device/browser"]
  E["Penolakan atau gagal: Expired/used ditanggapi pesan generik dan bantuan sekolah"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-003 — Operator membuat pengguna

- **Aktor dan tujuan** OPERATOR. Membuat akun dan mengirim undangan.
- **Prasyarat dan entry** Izin create/invite, form allowlist. D-USERS.
- **Operasi dan izin** `listUsers`, `createUser`, `inviteUser`, `resendUserInvitation`. users:list-users, users:create-user, users:invite-user, users:resend-user-invitation.
- **Alternatif** Undangan tertunda dapat diulang sesuai state dan batas.
- **Gagal** Validasi field/duplikasi tidak mengungkap akun di luar scope, kegagalan invite terpisah dari create.
- **Kontrol dan selesai** CTRL-009 CTRL-010 CTRL-041. Akun dan status undangan dikonfirmasi sumber.

```mermaid
flowchart TD
  N1["Cari akun"]
  N2["Isi profil minimal"]
  N3["Simpan"]
  N4["Undang"]
  A["Alternatif: Undangan tertunda dapat diulang sesuai state dan batas"]
  E["Penolakan atau gagal: Validasi field/duplikasi tidak mengungkap akun di luar scope, kegagalan invite terpisah"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-004 — Persetujuan role istimewa

- **Aktor dan tujuan** OPERATOR dan SCHOOL_OWNER independen. Memastikan exact change dapat diaudit.
- **Prasyarat dan entry** CD-011: verifikasi password dan TOTP, proof exact scope dan target, serta approval independen sesuai aksi. D-ROLES D-PRIVILEGEDETAIL.
- **Operasi dan izin** `createPrivilegeRequest`, `getPrivilegeRequest`, `approvePrivilegeRequest`, `rejectPrivilegeRequest`, `reauthenticate`, `executePrivilegeRequest`. iam:create-privilege-request, iam:get-privilege-request, iam:approve-privilege-request, iam:reject-privilege-request, iam:execute-privilege-request.
- **Alternatif** Reject memerlukan proof yang terikat ke niat penolakan.
- **Gagal** Expiry/mismatch/self-approval/last owner ditolak, jangan render grant baru.
- **Kontrol dan selesai** CTRL-007 CTRL-011 CTRL-040. Server mengonfirmasi grant dan audit sesudah commit. Proof approve, reject dan execute berbeda dan tidak dapat dipakai ulang.

```mermaid
flowchart TD
  N1["Tinjau exact change dan ajukan"]
  N2["Owner independen menilai permintaan dan versi"]
  N3["Step-up untuk approve atau reject"]
  N4["Commit keputusan"]
  N5["Executor berizin meninjau ulang dan meminta proof eksekusi"]
  N6["Commit efek, guard dan audit"]
  E["Denied, expired, mismatch atau last-owner conflict"]
  N1 --> N2 --> N3 --> N4
  N4 -->|Approved| N5 --> N6
  N3 --> E
  N5 --> E
```

## J-005 — Guru membuat sesi presensi

- **Aktor dan tujuan** TEACHER. Membuka sesi sesuai assignment.
- **Prasyarat dan entry** Assignment, periode dan kelas eligible. D-ATTENDANCE D-ATTENDANCESESSION.
- **Operasi dan izin** `listTeachingAssignments`, `listStudentAttendancePolicies`, `createStudentAttendanceSession`, `scheduleStudentAttendanceSession`, `openStudentAttendanceSession`. academic:list-teaching-assignments, student-attendance:list-student-attendance-policies, student-attendance:create-student-attendance-session, student-attendance:schedule-student-attendance-session, student-attendance:open-student-attendance-session.
- **Alternatif** Simpan state scheduled bila backend mengizinkan atau batalkan ketika berhak.
- **Gagal** Konflik assignment/jendela/libur tidak muncul sebagai open.
- **Kontrol dan selesai** CTRL-009 CTRL-017 CTRL-040. Sesi open terkonfirmasi dan roster eligible dibaca.

```mermaid
flowchart TD
  N1["Pilih assignment dan jenis"]
  N2["Buat sesi"]
  N3["Atur waktu"]
  N4["Buka"]
  A["Alternatif: Simpan state scheduled bila backend mengizinkan atau batalkan ketika berhak"]
  E["Penolakan atau gagal: Konflik assignment/jendela/libur tidak muncul sebagai open"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-006 — Siswa check-in

- **Aktor dan tujuan** STUDENT. Mencatat kehadiran sendiri.
- **Prasyarat dan entry** Gunakan `listMyEligibleStudentAttendanceSessions` untuk ID dari roster dan jendela server. D-SELFCHECKIN.
- **Operasi dan izin** `listMyEligibleStudentAttendanceSessions`, `checkInStudent`, `listMyStudentAttendance`. self:list-my-eligible-student-attendance-sessions, student-attendance:check-in-student, self:list-my-student-attendance.
- **Alternatif** Pada respons hilang ulang intent dengan key sama setelah scope live.
- **Gagal** Expired/tidak eligible/503 tampil state berbeda; tidak menambahkan record lokal.
- **Kontrol dan selesai** CTRL-009 CTRL-016 CTRL-017. Satu receipt asli dan status verifikasi masih terpisah.

```mermaid
flowchart TD
  N1["Discovery sesi siswa berizin"]
  N2["Konfirmasi"]
  N3["Kirim key sekali"]
  N4["Tampilkan receipt waktu server"]
  A["Alternatif: Pada respons hilang ulang intent dengan key sama setelah scope live"]
  E["Penolakan atau gagal: Expired/tidak eligible/503 tampil state berbeda; tidak menambahkan record lokal"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-007 — Verifikasi dan finalisasi presensi

- **Aktor dan tujuan** TEACHER atau petugas berizin. Menutup sesi dan menetapkan hasil.
- **Prasyarat dan entry** Roster snapshot server, izin terpisah per aksi. D-ATTENDANCESESSION D-CORRECTIONS.
- **Operasi dan izin** `listStudentAttendanceRoster`, `setManualStudentAttendance`, `verifyStudentAttendance`, `closeStudentAttendanceSession`, `finalizeStudentAttendance`, `requestStudentAttendanceCorrection`. student-attendance:list-student-attendance-roster, student-attendance:set-manual-student-attendance, student-attendance:verify-student-attendance, student-attendance:close-student-attendance-session, student-attendance:finalize-student-attendance, student-attendance:request-student-attendance-correction.
- **Alternatif** Koreksi hasil final melalui request dan approver terpisah.
- **Gagal** Conflict atau semester closed tetap pada state lama dan tampilkan refetch.
- **Kontrol dan selesai** CTRL-009 CTRL-017 CTRL-040. Backend menampilkan status terkunci/final serta histori.

```mermaid
flowchart TD
  N1["Baca roster"]
  N2["Verifikasi/manual bila diizinkan"]
  N3["Tutup"]
  N4["Tinjau finalisasi"]
  N5["Commit"]
  A["Alternatif: Koreksi hasil final melalui request dan approver terpisah"]
  E["Penolakan atau gagal: Conflict atau semester closed tetap pada state lama dan tampilkan refetch"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N1 --> A
  N4 --> E
  A --> N2
```

## J-008 — Check-in dan check-out pegawai

- **Aktor dan tujuan** TEACHER atau STAFF. Mencatat waktu kerja sendiri.
- **Prasyarat dan entry** Gunakan `listMyCurrentStaffAttendanceOccurrences`. Shift dan cuti mengikuti school policy. D-SELFWORK.
- **Operasi dan izin** `listMyCurrentStaffAttendanceOccurrences`, `listMyWorkSchedule`, `checkInStaff`, `checkOutStaff`, `listMyStaffAttendance`, `requestStaffAttendanceCorrection`. self:list-my-current-staff-attendance-occurrences, self:list-my-work-schedule, staff-attendance:check-in-staff, staff-attendance:check-out-staff, self:list-my-staff-attendance, staff-attendance:request-staff-attendance-correction.
- **Alternatif** Missing checkout punya alur koreksi, status cuti hanya bila disahkan.
- **Gagal** Occurrence salah/expired/duplikat jangan membuat waktu client authoritative.
- **Kontrol dan selesai** CTRL-009 CTRL-016 CTRL-017. Waktu server disajikan dengan timezone dan record sendiri.

```mermaid
flowchart TD
  N1["Baca occurrence self-scoped dan allowed actions"]
  N2["Check-in"]
  N3["Tampilkan receipt"]
  N4["Check-out eligible"]
  N5["Tampilkan histori"]
  A["Alternatif: Missing checkout punya alur koreksi, status cuti hanya bila disahkan"]
  E["Penolakan atau gagal: Occurrence salah/expired/duplikat jangan membuat waktu client authoritative"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N1 --> A
  N4 --> E
  A --> N2
```

## J-009 — Guru mengisi dan submit nilai

- **Aktor dan tujuan** TEACHER. Menyimpan draft lalu mengirim review.
- **Prasyarat dan entry** Assignment efektif, semester terbuka, policy backend. D-GRADEBOOK.
- **Operasi dan izin** `listDraftGradeEntries`, `upsertDraftGradeEntry`, `saveBulkGradeEntries`, `submitGrades`. grading:list-draft-grade-entries, grading:upsert-draft-grade-entry, grading:save-bulk-grade-entries, grading:submit-grades.
- **Alternatif** Satu entry atau bulk; pertahankan blank versus 0.
- **Gagal** 409 versi memicu reconcile; error per row tetap dapat dikoreksi, no partial claim.
- **Kontrol dan selesai** CTRL-009 CTRL-017 CTRL-040. Server menandai submission beserta versi.

```mermaid
flowchart TD
  N1["Pilih gradebook"]
  N2["Isi nilai"]
  N3["Simpan"]
  N4["Tinjau validasi"]
  N5["Submit"]
  A["Alternatif: Satu entry atau bulk; pertahankan blank versus 0"]
  E["Penolakan atau gagal: 409 versi memicu reconcile; error per row tetap dapat dikoreksi, no"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N1 --> A
  N4 --> E
  A --> N2
```

## J-010 — Principal meninjau nilai

- **Aktor dan tujuan** PRINCIPAL. Memutus submission sesuai izin.
- **Prasyarat dan entry** Scope persetujuan dan separation of duties. D-GRADEAPPROVAL.
- **Operasi dan izin** `listGradeApprovalQueue`, `getGradeSubmission`, `approveGrades`, `rejectGrades`, `publishGrades`. grading:list-grade-approval-queue, grading:get-grade-submission, grading:approve-grades, grading:reject-grades, grading:publish-grades.
- **Alternatif** Reject dengan alasan dan review versi baru.
- **Gagal** Approval tanpa grant, stale submission dan periode terkunci ditolak.
- **Kontrol dan selesai** CTRL-009 CTRL-017 CTRL-040. Status publish hanya setelah snapshot authoritative.

```mermaid
flowchart TD
  N1["Buka antrean"]
  N2["Tinjau exact submission"]
  N3["Approve atau reject"]
  N4["Publish oleh aktor berizin"]
  A["Alternatif: Reject dengan alasan dan review versi baru"]
  E["Penolakan atau gagal: Approval tanpa grant, stale submission dan periode terkunci ditolak"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-011 — Siswa melihat nilai terbit

- **Aktor dan tujuan** STUDENT. Membaca nilai sendiri per periode.
- **Prasyarat dan entry** Sesi aktif dan snapshot tersedia. D-SELFGRADES.
- **Operasi dan izin** `listMyPublishedGrades`. self:list-my-published-grades.
- **Alternatif** Tidak ada snapshot menampilkan empty state terbit.
- **Gagal** Forbidden/expired membersihkan private cache; draft tidak masuk UI.
- **Kontrol dan selesai** CTRL-009 CTRL-010 CTRL-038. Hanya snapshot milik siswa tampil.

```mermaid
flowchart TD
  N1["Buka portal"]
  N2["Pilih periode"]
  N3["Baca mata pelajaran dan skor"]
  N4["Lihat histori yang tersedia"]
  A["Alternatif: Tidak ada snapshot menampilkan empty state terbit"]
  E["Penolakan atau gagal: Forbidden/expired membersihkan private cache; draft tidak masuk UI"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-012 — Operator enroll atau pindahkan siswa

- **Aktor dan tujuan** OPERATOR. Menambah enrollment tanpa menghilangkan histori.
- **Prasyarat dan entry** Kelas dan semester eligible, version/authority. D-STUDENT D-ENROLL.
- **Operasi dan izin** `listStudentEnrollmentHistory`, `createEnrollment`, `getEnrollment`, `transferEnrollment`. students:list-student-enrollment-history, academic:create-enrollment, academic:get-enrollment, academic:transfer-enrollment.
- **Alternatif** Create enrollment baru jika state belum memiliki enrollment terkait.
- **Gagal** Overlap, closed semester dan stale fetched state menahan commit.
- **Kontrol dan selesai** CTRL-016 CTRL-017 CTRL-040. Histori lama dan enrollment baru diverifikasi.

```mermaid
flowchart TD
  N1["Pilih siswa"]
  N2["Baca konteks lama"]
  N3["Pilih kelas/tanggal efektif"]
  N4["Konfirmasi"]
  N5["Muat ulang histori"]
  A["Alternatif: Create enrollment baru jika state belum memiliki enrollment terkait"]
  E["Penolakan atau gagal: Overlap, closed semester dan stale fetched state menahan commit"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N1 --> A
  N4 --> E
  A --> N2
```

## J-013 — Registrasi dan upload SPMB

- **Aktor dan tujuan** Pendaftar. Mendaftar, mengisi draft dan melampirkan bukti.
- **Prasyarat dan entry** Periode buka, schema/form sekolah provisional, akun sendiri. D-APPLYENTRY D-APPLYVERIFY D-APPLICATION.
- **Operasi dan izin** `registerApplicant`, `verifyApplicantRegistration`, `createApplication`, `updateApplicationDraft`, `createUploadIntent`, `uploadMediaBytes`, `completeMediaUpload`, `getMediaUploadStatus`, `attachApplicationDocument`, `submitApplication`. admissions:create-application, admissions:update-application-draft, media:create-upload-intent, media:upload-media-bytes, media:complete-media-upload, media:get-media-upload-status, admissions:attach-application-document, admissions:submit-application.
- **Alternatif** Simpan draft, kembali ke langkah yang valid; revisi melalui resubmit.
- **Gagal** Scan fail/quarantine/unsupported type menahan lampiran; tidak expose URL storage.
- **Kontrol dan selesai** CTRL-018 CTRL-019 CTRL-020 CTRL-030. Submission dan dokumen diterima hanya saat backend menyatakan sah.

```mermaid
flowchart TD
  N1["Daftar"]
  N2["Verifikasi"]
  N3["Pilih jalur dan isi draft"]
  N4["Upload"]
  N5["Tunggu scan"]
  N6["Lampirkan"]
  N7["Review dan kirim"]
  A["Alternatif: Simpan draft, kembali ke langkah yang valid; revisi melalui resubmit"]
  E["Penolakan atau gagal: Scan fail/quarantine/unsupported type menahan lampiran; tidak expose URL storage"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 --> N7
  N1 --> A
  N6 --> E
  A --> N2
```

## J-014 — Panitia memverifikasi aplikasi

- **Aktor dan tujuan** ADMISSIONS_OFFICER. Memeriksa bukti sesuai mandat.
- **Prasyarat dan entry** Mandat aktif dan bukti berstatus bersih. D-ADMISSIONDETAIL.
- **Operasi dan izin** `getOfficerApplication`, `listOfficerApplicationDocuments`, `downloadPrivateMedia`, `startApplicationReview`, `reviewAdmissionDocument`, `verifyAdmissionApplication`, `requestApplicationRevision`. admissions:get-officer-application, admissions:list-officer-application-documents, media:download-private-media, admissions:start-application-review, admissions:review-admission-document, admissions:verify-admission-application, admissions:request-application-revision.
- **Alternatif** Minta revisi dengan alasan aman; buka review identitas bila ambigu.
- **Gagal** Dokumen pending scan atau foreign object tetap tertutup.
- **Kontrol dan selesai** CTRL-009 CTRL-018 CTRL-021. Keputusan verifikasi/revisi tercatat di aplikasi.

```mermaid
flowchart TD
  N1["Buka aplikasi"]
  N2["Unduh scoped"]
  N3["Verifikasi bukti"]
  N4["Putuskan verifikasi"]
  A["Alternatif: Minta revisi dengan alasan aman; buka review identitas bila ambigu"]
  E["Penolakan atau gagal: Dokumen pending scan atau foreign object tetap tertutup"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-015 — Keputusan dan reservasi kuota SPMB

- **Aktor dan tujuan** ADMISSIONS_OFFICER. Memberi keputusan berbasis kuota otoritatif.
- **Prasyarat dan entry** Aplikasi verified dan mandat, jumlah kursi dari server. D-ADMISSIONDETAIL D-ADMISHOME.
- **Operasi dan izin** `getAdmissionQuota`, `getOfficerApplication`, `decideAdmissionApplication`. admissions:get-admission-quota, admissions:get-officer-application, admissions:decide-admission-application.
- **Alternatif** Waitlist tidak ditampilkan sebagai kursi reserved.
- **Gagal** Capacity race dan versi lama refetch; tidak menebak kuota dari daftar.
- **Kontrol dan selesai** CTRL-009 CTRL-016 CTRL-018. Hasil dan angka authoritative dimuat.

```mermaid
flowchart TD
  N1["Tinjau status dan kuota"]
  N2["Pilih keputusan yang sah"]
  N3["Konfirmasi exact intent"]
  N4["Baca hasil/kuota"]
  A["Alternatif: Waitlist tidak ditampilkan sebagai kursi reserved"]
  E["Penolakan atau gagal: Capacity race dan versi lama refetch; tidak menebak kuota dari daftar"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-016 — Konversi pendaftar menjadi siswa

- **Aktor dan tujuan** ADMISSIONS_OFFICER. Konversi satu kali dalam transaksi.
- **Prasyarat dan entry** Daftar ulang dan bukti sesuai kebijakan, REV-002 bila wajib bukti kedua. D-ADMISSIONDETAIL.
- **Operasi dan izin** `reviewApplicantIdentity`, `verifyReregistration`, `convertAdmissionApplication`. admissions:review-applicant-identity, admissions:verify-reregistration, admissions:convert-admission-application.
- **Alternatif** Alihkan ambiguous identity ke human review.
- **Gagal** Retry menggunakan key asli; konflik versi dibaca ulang dan jangan buat siswa manual.
- **Kontrol dan selesai** CTRL-016 CTRL-018 CTRL-040. Satu konversi dan satu enrollment terkonfirmasi.

```mermaid
flowchart TD
  N1["Review identitas"]
  N2["Konfirmasi prasyarat"]
  N3["Eksekusi perintah konversi"]
  N4["Baca hasil"]
  A["Alternatif: Alihkan ambiguous identity ke human review"]
  E["Penolakan atau gagal: Retry menggunakan key asli; konflik versi dibaca ulang dan jangan buat"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-017 — Operator membuat artikel

- **Aktor dan tujuan** OPERATOR dengan grant editor. Menyimpan draft artikel terstruktur.
- **Prasyarat dan entry** Type dan node sesuai schema dan asset approved ketika required. D-CMS D-CMSEDIT.
- **Operasi dan izin** `createCmsDraft`, `saveCmsDraft`, `getCmsContent`, `createPreviewGrant`. cms:create-cms-draft, cms:save-cms-draft, cms:get-cms-content, operations:create-preview-grant.
- **Alternatif** Preview kecil illustrative terpisah dari actual template.
- **Gagal** Invalid node/url, slug collision atau stale version fokus ke masalah.
- **Kontrol dan selesai** CTRL-010 CTRL-013 CTRL-024. Draft dan versi tersimpan; belum terbit.

```mermaid
flowchart TD
  N1["Pilih tipe Article"]
  N2["Isi judul, slug, body, media dan SEO"]
  N3["Simpan"]
  N4["Tawarkan preview sah"]
  A["Alternatif: Preview kecil illustrative terpisah dari actual template"]
  E["Penolakan atau gagal: Invalid node/url, slug collision atau stale version fokus ke masalah"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-018 — Review dan publikasi CMS

- **Aktor dan tujuan** Editor, reviewer dan publisher. Terbitkan revisi persis setelah review yang diwajibkan.
- **Prasyarat dan entry** Izin per tahap dan revision version, konten memenuhi policy. D-CMSEDIT D-PUBLICATION.
- **Operasi dan izin** `submitCmsReview`, `approveCmsReview`, `rejectCmsReview`, `publishCmsContent`, `getPublicationSynchronization`, `retryPublicationSynchronization`. cms:submit-cms-review, cms:approve-cms-review, cms:reject-cms-review, cms:publish-cms-content, operations:get-publication-synchronization, operations:retry-publication-synchronization.
- **Alternatif** Reject atau rollback revisi yang benar sesuai permission.
- **Gagal** Publish denied/unsafe content atau sinkronisasi gagal tidak otomatis dianggap live.
- **Kontrol dan selesai** CTRL-013 CTRL-023 CTRL-025 CTRL-031. Commit dan sinkronisasi direpresentasikan sesuai bukti masing-masing.

```mermaid
flowchart TD
  N1["Ajukan review"]
  N2["Tinjau exact revision"]
  N3["Publish"]
  N4["Bedakan commit, delivery dan purge"]
  A["Alternatif: Reject atau rollback revisi yang benar sesuai permission"]
  E["Penolakan atau gagal: Publish denied/unsafe content atau sinkronisasi gagal tidak otomatis dianggap live"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-019 — Kustomisasi appearance

- **Aktor dan tujuan** OPERATOR dengan grant tampilan. Mengubah branding template terpasang.
- **Prasyarat dan entry** Manifest installed kompatibel, aset clean/approved, publish grant terpisah. D-APPEARANCE W-PREVIEW.
- **Operasi dan izin** `getAppearanceCapabilities`, `getAppearanceDraft`, `saveAppearanceDraft`, `createPreviewGrant`, `handoffWebsitePreview`, `getScopedPreview`, `publishAppearance`. appearance:get-appearance-capabilities, appearance:get-appearance-draft, appearance:save-appearance-draft, operations:create-preview-grant, appearance:publish-appearance.
- **Alternatif** Reset default / restore membuat draft revisi sesuai kontrak.
- **Gagal** Kontras/HEX invalid, mismatch, aset revoked dan stale version menghadang publish.
- **Kontrol dan selesai** CTRL-013 CTRL-022 CTRL-024. Revisi terbit dan status sinkronisasi dari backend.

```mermaid
flowchart TD
  N1["Baca manifest"]
  N2["Ubah supported field"]
  N3["Validasi"]
  N4["Simpan draft"]
  N5["Actual preview"]
  N6["Publish"]
  A["Alternatif: Reset default / restore membuat draft revisi sesuai kontrak"]
  E["Penolakan atau gagal: Kontras/HEX invalid, mismatch, aset revoked dan stale version menghadang publish"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N1 --> A
  N5 --> E
  A --> N2
```

## J-020 — Unggah media dan scan

- **Aktor dan tujuan** Operator atau pendaftar scoped. Mendapatkan aset yang aman untuk tujuannya.
- **Prasyarat dan entry** Tujuan, format, kuota, permintaan create intent terotorisasi. D-MEDIA D-MEDIADETAIL.
- **Operasi dan izin** `createUploadIntent`, `uploadMediaBytes`, `completeMediaUpload`, `getMediaUploadStatus`, `getMediaScanStatus`, `approvePublicMedia`. media:create-upload-intent, media:upload-media-bytes, media:complete-media-upload, media:get-media-upload-status, media:get-media-scan-status, media:approve-public-media.
- **Alternatif** Scanner outage tampil pending/quarantine dan retry status terbatas.
- **Gagal** Aset rejected, expired atau revoked tidak dibuka dan tidak masuk public picker.
- **Kontrol dan selesai** CTRL-019 CTRL-020 CTRL-022. Status approved/private/rejected ditampilkan berdasarkan server.

```mermaid
flowchart TD
  N1["Buat intent"]
  N2["Upload"]
  N3["Konfirmasi checksum"]
  N4["Tunggu scan"]
  N5["Tampilkan klasifikasi"]
  N6["Promosi jika sah"]
  A["Alternatif: Scanner outage tampil pending/quarantine dan retry status terbatas"]
  E["Penolakan atau gagal: Aset rejected, expired atau revoked tidak dibuka dan tidak masuk public"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N1 --> A
  N5 --> E
  A --> N2
```

## J-021 — Impor CSV siswa

- **Aktor dan tujuan** OPERATOR. Memeriksa dan commit batch siswa.
- **Prasyarat dan entry** File format approved, schema template release dan izin import. D-IMPORT.
- **Operasi dan izin** `createStudentImport`, `validateStudentImport`, `getStudentImportPreview`, `commitStudentImport`, `getStudentImportResult`. import:create-student-import, import:validate-student-import, import:get-student-import-preview, import:commit-student-import, import:get-student-import-result.
- **Alternatif** Unduh template lokal hanya setelah format canonical disepakati, perbaiki file lalu buat batch baru.
- **Gagal** Duplicate/unsupported rows menahan commit; no partial success.
- **Kontrol dan selesai** CTRL-012 CTRL-016 CTRL-021. Satu hasil commit atau rollback penuh.

```mermaid
flowchart TD
  N1["Ambil template yang diverifikasi"]
  N2["Unggah"]
  N3["Validasi"]
  N4["Review baris"]
  N5["Konfirmasi"]
  N6["Commit"]
  A["Alternatif: Unduh template lokal hanya setelah format canonical disepakati, perbaiki file lalu"]
  E["Penolakan atau gagal: Duplicate/unsupported rows menahan commit; no partial success"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N1 --> A
  N5 --> E
  A --> N2
```

## J-022 — Ekspor laporan

- **Aktor dan tujuan** Pengguna dengan grant report dan ekspor. Mendapatkan artefak scoped.
- **Prasyarat dan entry** Filters legal, batas P0; P1 ekspor besar menunggu kontrak. D-REPORT D-EXPORT.
- **Operasi dan izin** `createReportExport`, `getReportExport`, `downloadReportExport`. reporting:create-report-export, reporting:get-report-export, reporting:download-report-export.
- **Alternatif** Queue/processing dalam view konsep P1, tanpa menjanjikan job generic.
- **Gagal** Failed/expired atau sesi dicabut menutup download dan cache.
- **Kontrol dan selesai** CTRL-009 CTRL-021 CTRL-039. Artefak resmi dengan authorization fresh.

```mermaid
flowchart TD
  N1["Pilih laporan dan filter"]
  N2["Konfirmasi scope"]
  N3["Minta ekspor"]
  N4["Poll status domain"]
  N5["Unduh bila siap"]
  A["Alternatif: Queue/processing dalam view konsep P1, tanpa menjanjikan job generic"]
  E["Penolakan atau gagal: Failed/expired atau sesi dicabut menutup download dan cache"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N1 --> A
  N4 --> E
  A --> N2
```

## J-023 — Sesi berakhir dan autentikasi ulang

- **Aktor dan tujuan** Seluruh pengguna terautentikasi. Melanjutkan sesi tanpa membuka data lama.
- **Prasyarat dan entry** Sesi sebelumnya sah dan permintaan terputus. D-ACCOUNT D-LOGIN.
- **Operasi dan izin** `refreshSession`, `probeRefreshSession`, `getMe`, `login`. Konteks diri, proof atau publik sesuai operasi.
- **Alternatif** CURRENT menerima maksimum satu upaya baru berdasarkan kontrak, retry tepat hanya bila aman.
- **Gagal** Revoked/expired membersihkan cache, 503 tidak dianggap pencurian.
- **Kontrol dan selesai** CTRL-004 CTRL-006 CTRL-038. Akses baru sah atau layar login tanpa private UI.

```mermaid
flowchart TD
  N1["Tahan request"]
  N2["Koordinasi refresh"]
  N3["Probe jika collision"]
  N4["Muat scope baru atau login ulang"]
  A["Alternatif: CURRENT menerima maksimum satu upaya baru berdasarkan kontrak, retry tepat hanya"]
  E["Penolakan atau gagal: Revoked/expired membersihkan cache, 503 tidak dianggap pencurian"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-024 — Memulihkan konflik versi

- **Aktor dan tujuan** Editor atau petugas scoped. Meninjau perubahan sebelum mencoba lagi.
- **Prasyarat dan entry** Mutation yang menetapkan expectedVersion. D-GRADEBOOK D-CMSEDIT D-STUDENT.
- **Operasi dan izin** `saveBulkGradeEntries`, `saveCmsDraft`, `updateStudent`, `getCmsContent`, `getStudent`, `listDraftGradeEntries`. grading:save-bulk-grade-entries, cms:save-cms-draft, students:update-student, cms:get-cms-content, students:get-student, grading:list-draft-grade-entries.
- **Alternatif** Batalkan atau salin input yang aman pada actor yang sama.
- **Gagal** Jika permission berubah, hapus data yang tidak lagi visible; no auto overwrite.
- **Kontrol dan selesai** CTRL-009 CTRL-016 CTRL-040. ExpectedVersion terkini digunakan hanya setelah keputusan pengguna.

```mermaid
flowchart TD
  N1["Tahan draft privat"]
  N2["Refetch versi"]
  N3["Review delta jika kontrak memberi representasi"]
  N4["Konfirmasi niat baru"]
  A["Alternatif: Batalkan atau salin input yang aman pada actor yang sama"]
  E["Penolakan atau gagal: Jika permission berubah, hapus data yang tidak lagi visible; no auto"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N1 --> A
  N3 --> E
  A --> N2
```

## J-025 — Navigasi website ke portal SPMB

- **Aktor dan tujuan** Pengunjung anonim. Menemukan syarat dan membuka portal resmi.
- **Prasyarat dan entry** Halaman terbit, CTA origin allowlisted dan periode sumber dapat diperiksa. W-HOME W-ADMISSIONS D-APPLYENTRY.
- **Operasi dan izin** `getPublicNavigation`, `getPublicAdmissions`, `getPublicPublicationHead`, `registerApplicant`. Konteks diri, proof atau publik sesuai operasi.
- **Alternatif** Jika tidak ada periode, tetap tampilkan status resmi dan bantuan yang approved.
- **Gagal** Primary state tidak diketahui 503; CTA invalid disembunyikan.
- **Kontrol dan selesai** CTRL-014 CTRL-023 CTRL-030. Origin portal benar dan halaman publik tetap tanpa identitas pendaftar.

```mermaid
flowchart TD
  N1["Buka website"]
  N2["Pilih SPMB"]
  N3["Baca jalur/syarat"]
  N4["Ikuti CTA resmi"]
  N5["Masuk alur registrasi"]
  A["Alternatif: Jika tidak ada periode, tetap tampilkan status resmi dan bantuan yang"]
  E["Penolakan atau gagal: Primary state tidak diketahui 503; CTA invalid disembunyikan"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N1 --> A
  N4 --> E
  A --> N2
```

## Kriteria penerimaan UX

Seluruh kriteria berikut adalah rancangan verifikasi, dengan flow provisional diuji sebagai state tertahan sampai kontrak direvisi.

| ID / skenario | Layar | Given | When | Then |
| --- | --- | --- | --- | --- |
| UAC-001 Navigasi berbasis capability | D-OVERVIEW D-PORTALHOME | Izin aktual sudah dimuat | Aktor membuka shell | Menu hanya menampilkan kelompok yang dapat dibuka, sesuai permission dan scope. |
| UAC-002 Multi-role | D-OVERVIEW D-CLASSES | Akun memiliki dua work contexts | Pengguna mengganti context | Scope query lama dibatalkan, permission tetap dari server, rute baru sesuai akses. |
| UAC-003 Direct URL unauthorized | D-DENIED D-STUDENT | Objek di luar scope | Pengguna membuka URL langsung | 403 atau 404 aman sesuai response, data target tidak dirender maupun disimpan. |
| UAC-004 Tindakan unauthorized | D-STUDENT D-GRADEAPPROVAL | Role dapat membaca dan write grant tidak ada | Aktor memilih kontrol atau state berubah saat submit | Aksi tidak dieksekusi oleh UI; denial server tetap ditangani dan tidak ada success. |
| UAC-005 MFA challenge | D-LOGIN D-MFA | Server mengembalikan challenge | Pengguna menyelesaikan kode sah atau salah | Sesi normal hanya terbentuk setelah bukti sah; salah/expired pesan generik. |
| UAC-006 Step-up exact intent | D-PRIVILEGEDETAIL | Workflow versi baru secara hipotetis disetujui dan stale proof atau change | Approver melanjutkan perubahan | Step-up diikat ke intent dan versi yang tepat; sesi normal tidak menggantikan tindakan sensitif. |
| UAC-007 Sesi kedaluwarsa | D-LOGIN D-ACCOUNT | Tab paralel dan refresh collision atau revoke | Pengguna membuka rute privat | Koordinasi bounded, reauth bila diperlukan, bersihkan data privat dan jangan replay mutasi ambigu. |
| UAC-008 Protected operation blocked | D-USER D-PRIVILEGEDETAIL | Proof atau exact approval yang diperlukan invalid atau tidak tersedia | Aktor membuka aksi protected | Blocked dan alasan terlihat; action tidak mengirim request affected, grant baru tidak dirender. |
| UAC-009 Check-in mobile | D-SELFCHECKIN | Viewport 320 dan eligible session sah diberikan setelah gap ditutup | Siswa check-in | CTA bisa dijangkau, loading diumumkan, receipt waktu server tampil hanya setelah success. |
| UAC-010 Duplicate attendance retry | D-SELFCHECKIN D-SELFWORK | Respons pertama hilang dan niat sama | Aktor menekan retry dengan key semula | Satu receipt yang sama, tanpa record baru atau waktu palsu. |
| UAC-011 Session expired atau closed | D-SELFCHECKIN | Sesi invalid, libur atau not eligible | Siswa meninjau atau membuka kembali form | Teks sesuai status nonenumeratif, tidak membuat receipt atau sukses lokal. |
| UAC-012 Grade draft dan nol | D-GRADEBOOK | Entri null, entri 0 dan edit belum tersimpan | Guru membuka grid dan simpan draf sah | Tiga state dibedakan; save server terkonfirmasi tanpa publish. |
| UAC-013 Grade submission | D-GRADEBOOK | Guru punya assignment dan draft version valid | Guru review lalu submit | Status submission bersumber dari server, error row terarah. |
| UAC-014 Grade publication | D-GRADEAPPROVAL D-SELFGRADES | Submission sah dan principal memiliki grant publish | Publish confirmed atau denied | Hanya success terkonfirmasi menampilkan versi terbit, draft tetap privat. |
| UAC-015 Version conflict | D-GRADEBOOK D-CMSEDIT D-STUDENT | expectedVersion lokal tertinggal | Mutasi mendapat VERSION_CONFLICT | Pertahankan input selama scope sah, refetch dan tunggu keputusan pengguna sebelum retry. |
| UAC-016 Nilai terbit siswa | D-SELFGRADES | Ada draft dan published snapshots milik beberapa siswa | Siswa melihat nilai | Hanya snapshot terbit milik sendiri; tidak menghitung atau membuka breakdown yang tidak didukung. |
| UAC-017 Privasi pendaftar | D-APPLICATION D-ADMISSIONDETAIL W-ADMISSIONS | Ada private application/result dan actor asing | Buka portal/public page atau coba akses foreign fixture | Bukti pribadi, hasil dan berkas tidak terlihat, public DTO saja. |
| UAC-018 Upload pending scan | D-MEDIA D-APPLICATION | Bytes telah diunggah, scanner pending atau unavailable | Aktor membaca status | UI membedakan upload dan scan, preview/download dan promosi tidak tersedia. |
| UAC-019 Upload rejected | D-MEDIADETAIL D-APPLICATION | Backend mengembalikan scan rejection atau unsupported type pada fixture | Pengguna mencoba membuka aset | Rejection tampil aman, tidak merender file dan tidak menampilkan locator. |
| UAC-020 Klasifikasi media | D-MEDIA D-APPEARANCE | Private asset dan approved candidates ada | Operator memilih logo | Picker hanya menawarkan aset clean approved; private dibedakan dan asing 404. |
| UAC-021 Format HEX | D-APPEARANCE | Field warna supported dan input di luar format | Operator mengedit | Feedback format dan fokus field, request invalid tidak dimutasi. |
| UAC-022 Kontras appearance | D-APPEARANCE W-HOME | Pasangan warna gagal validasi | Operator menyimpan atau website melihat fixture invalid | Simpan/publish diblokir sesuai policy; site memakai fallback aman jika publication state proved. |
| UAC-023 Template read-only | D-APPEARANCE | Manifest template terpasang | Operator mengubah branding | Template ID/versi read-only, unsupported fields tidak dirender atau dikirim. |
| UAC-024 Preview isolation | D-APPEARANCE W-PREVIEW | Grant sekali pakai sah, expired dan revoked | Browser membuka handoff | Hanya preview scoped dirender, response no-store/noindex/no-referrer, expired panel aman dan token tanpa URL. |
| UAC-025 Draft versus publish | D-CMSEDIT W-ARTICLE | Draft tersimpan dan user edit tanpa grant publish | User preview lalu melihat versi publik | Draft status terpisah, publisher diperlukan, website tetap memakai revisi terbit yang sah. |
| UAC-026 Sinkronisasi gagal | D-PUBLICATION | Commit publikasi berhasil, delivery atau purge belum verified | Operator melihat status | Status commit/delivery/purge terpisah, retry hanya dengan izin. |
| UAC-027 Konten dicabut | W-ARTICLE W-GALLERY W-NOTFOUND | Tombstone aktif dan ada cache lama | Pengunjung membuka rute/variant | Resource yang dicabut tidak kembali, route 404 atau fragment asset ditahan sesuai dependency. |
| UAC-028 API atau head outage | W-UNAVAILABLE D-REPORT | Head tak dapat dibuktikan atau API 503 | Pengguna membuka halaman | Website 503, dashboard safe unavailable, bukan empty atau stale private view. |
| UAC-029 Validasi CSV | D-IMPORT | Preview invalid/duplicate dan batch valid tersedia | Operator memeriksa preview lalu confirm valid | Error diarahkan ke row/field; commit all-or-nothing dan tidak terjadi di preview. |
| UAC-030 Ekspor besar provisional | D-REPORT D-EXPORT | Scope P0 berizin, P1 besar belum disahkan | Pengguna mengajukan permintaan | P0 status authoritative dan download fresh; P1 queued concept ditandai belum tersedia. |
| UAC-031 Keyboard dan focus | D-GRADEBOOK D-PRIVILEGEDETAIL W-HOME | Pengguna keyboard saja | Tab, edit, buka/tutup dialog/drawer | Urutan logis, focus visible dan kembali ke trigger, ada alternatif grid. |
| UAC-032 Error form aksesibel | D-APPLICATION D-APPEARANCE | Server memberi JSON Pointer validation errors | Response dirender | Summary dan label ditautkan ke input, screen reader mendengar error tanpa raw field sensitif. |
| UAC-033 Navigasi mobile dan zoom | D-PORTALHOME W-HOME | 320 CSS px, zoom 200% dan reduced motion | Buka menu atau filter | CTA utama tetap dapat dipakai, drawer keyboard/touch, hanya scroll lokal jika esensial. |
| UAC-034 Kuota dan konversi | D-ADMISSIONDETAIL | Race satu kursi dan duplicate intent | Panitia mengambil keputusan dan melakukan retry konversi | Kuota/hasil server otoritatif, tidak ada duplicate siswa atau enrollment. |
| UAC-035 Audit dan alert | D-AUDIT D-PUBLICATION | Event sensitif tersedia dan alert field belum dikontrak | Role audit membuka detail | Metadata redacted tampil, tidak ada log editing, severity/incident workflow tidak dibuat-buat. |
| UAC-036 SEO dan alias | W-ARTICLE W-SITEMAP W-PREVIEW | Canonical/alias terbit berubah atau preview terjadi | Website merender detail, sitemap dan metadata | Link lokal valid, withdrawn dikeluarkan, preview noindex dan safe output. |
| UAC-037 Izin koreksi independen | D-CORRECTIONS D-SELFWORK | Aktor mengajukan koreksi milik sendiri dan ada approver independen | Aktor mencoba approve diri atau approver sah memutus | Self approval tidak tampak sebagai sah, histori tetap utuh. |
| UAC-038 Histori transfer | D-ENROLL D-STUDENT | Siswa berpindah kelas dan rekam nilai lama masih sah | Operator menyimpan transfer berizin | Enrollment lama tetap terbaca dalam scope dan tanggal efektif baru dibuktikan server. |
| UAC-039 Aksi owner terakhir | D-USER D-PRIVILEGEDETAIL | Ada simulasi dua perubahan owner serentak sesudah REV-009 ditutup | Operator membaca hasil | UI hanya menerima server-confirmed final state, penolakan last owner tetap terlihat aman. |

## Keterlacakan 40 skenario PRD 1.1

| Skenario PRD | Klasifikasi | Kriteria UX atau bukti terkait | Cakupan |
| --- | --- | --- | --- |
| BE-AC-01 | UI+system | UAC-008, UAC-039 | Last owner msg scope and no speculative update |
| BE-AC-02 | UI+system | UAC-006, UAC-008, UAC-039 | Exact change/expiry and independent approval |
| BE-AC-03 | UI+system | UAC-005, UAC-007 | Challenge and revocation, coordination fixture |
| BE-AC-04 | UI+system | UAC-003, UAC-004, UAC-016 | Scope and field deny |
| BE-AC-05 | UI+system | UAC-015, UAC-038 | History after transfer and assignment |
| BE-AC-06 | UI+system | UAC-004, UAC-015, UAC-038 | Closed semester and scoped reopening, backend invariant |
| BE-AC-07 | UI+system | UAC-009, UAC-010 | Receipt and concurrency |
| BE-AC-08 | UI+system | UAC-010, UAC-011 | Invalid session/holiday and record |
| BE-AC-09 | UI+system | UAC-010, UAC-037 | Staff receipt and no self-approval |
| BE-AC-10 | UI+system | UAC-012, UAC-013, UAC-014, UAC-015, UAC-016 | Grade revisions, locked period, zero/null |
| BE-AC-11 | UI+system | UAC-017, UAC-034 | Quota, duplicate conversion and human identity review |
| BE-AC-12 | UI+system | UAC-018, UAC-019, UAC-020 | Upload clean, scanner failure and document access |
| BE-AC-13 | UI+system | UAC-004, UAC-025, UAC-036 | Editorial permission and safe rendering |
| BE-AC-14 | UI+system | UAC-029, UAC-030 | Atomic import and safe export |
| BE-AC-15 | UI+system | UAC-026, UAC-027, UAC-028, UAC-036 | Revoked routes/media, event and fallback |
| BE-AC-16 | SYSTEM | UAC-028 | Artifact/restore/rollback evidence; UI unavailable only |
| BE-AC-17 | SYSTEM | UAC-035, UAC-036 | Incident/security ownership; UI evidence only |
| BE-AC-18 | UI+system | UAC-008, UAC-039 | Concurrent owner action reflects server |
| DB-AC-01 | UI+system | UAC-005, UAC-007 | Cross-tab activation/revoke |
| DB-AC-02 | UI+system | UAC-006, UAC-008, UAC-039 | Exact privilege approval and state |
| DB-AC-03 | UI | UAC-001, UAC-003, UAC-004 | Direct route and no unauthorized fields |
| DB-AC-04 | UI+system | UAC-009, UAC-010, UAC-011 | Receipt/invalid state |
| DB-AC-05 | UI+system | UAC-010, UAC-037 | Staff rekap and independent correction |
| DB-AC-06 | UI+system | UAC-014, UAC-016, UAC-038 | Historical transfer, replacement and grades |
| DB-AC-07 | UI+system | UAC-029, UAC-030 | CSV preview and exports |
| DB-AC-08 | UI+system | UAC-017, UAC-018, UAC-034 | Quota, conversion and document scope |
| DB-AC-09 | UI+system | UAC-024, UAC-025 | Preview, edit/publish roles |
| DB-AC-10 | UI | UAC-020, UAC-021, UAC-022, UAC-023 | Logo eligibility, HEX, contrast, installation |
| DB-AC-11 | UI+system | UAC-026, UAC-027 | Content state vs actual purge |
| DB-AC-12 | UI | UAC-015, UAC-028, UAC-030 | Failure and draft preservation |
| WEB-AC-01 | UI | UAC-017, UAC-033 | Mobile public pages and verified CTA |
| WEB-AC-02 | SYSTEM | UAC-022, UAC-023, UAC-033 | Independent compatible builds, UI fixtures only |
| WEB-AC-03 | UI+system | UAC-024, UAC-025, UAC-026 | Preview isolated and new revision |
| WEB-AC-04 | UI | UAC-020, UAC-022 | Fallback contrast and image allowlist |
| WEB-AC-05 | UI+system | UAC-027, UAC-036 | Clean alias/sitemap/OG |
| WEB-AC-06 | UI+system | UAC-020, UAC-026, UAC-027 | Revocation/variants and event receipt |
| WEB-AC-07 | UI+system | UAC-027, UAC-028 | 404 versus 503 |
| WEB-AC-08 | UI+system | UAC-024, UAC-036 | Typed nodes, signature, link validation |
| WEB-AC-09 | UI+system | UAC-017, UAC-020, UAC-035, UAC-036 | Exclude private fields and media |
| WEB-AC-10 | SYSTEM | UAC-026, UAC-027, UAC-035, UAC-036 | Incident drills and public verification evidence |

## Keterlacakan 63 skenario verifikasi Phase 07

Baris bertipe Sistem/backend tetap diuji pada scope asal. Kriteria UX di baris tersebut hanya memetakan tampilan hasil bila relevan.

| Skenario Phase 07 | Judul sumber | Klasifikasi | Kriteria UX terkait | Peran UI atau sistem |
| --- | --- | --- | --- | --- |
| ST-001 | SQL binding | Sistem/backend | UAC-003, UAC-029 | Repository binding evidence only |
| ST-002 | Stored content safety | UI | UAC-025, UAC-036 | Typed renderer and snapshot |
| ST-003 | Reflected output | UI | UAC-032, UAC-036 | Search/response text rendering |
| ST-004 | DOM rendering | UI | UAC-024, UAC-025 | Preview DOM escape |
| ST-005 | CSRF dan origin | UI + sistem | UAC-005, UAC-007 | CSRF backend plus browser fixture |
| ST-006 | JWT signature | Sistem/backend | UAC-007 | Signature verification service |
| ST-007 | JWT expiry | Sistem/backend | UAC-007 | Verifier clock independent |
| ST-008 | JWT issuer dan audience | Sistem/backend | UAC-007 | Issuer/audience verification |
| ST-009 | JWT algorithm | Sistem/backend | UAC-007 | Algorithm verification |
| ST-010 | Revocation live | UI + sistem | UAC-007 | Browser discards revoked data |
| ST-011 | Refresh collision | UI + sistem | UAC-007 | Single flight and server collision |
| ST-012 | Confirmed refresh misuse | Sistem/backend | UAC-007 | Replay classification and DB evidence |
| ST-013 | MFA issuance dan challenge | UI + sistem | UAC-005 | Challenge and no normal UI |
| ST-014 | Password reset | UI + sistem | UAC-005, UAC-007 | Generic reset/recovery UI |
| ST-015 | Lost refresh response | UI + sistem | UAC-007 | Lost response + conditional reauth |
| ST-016 | Cross-tab dan logout | UI | UAC-007 | Tabs, cleanup and no stale rendering |
| ST-017 | TOTP dan recovery | UI + sistem | UAC-005, UAC-006 | TOTP and recovery handling |
| ST-018 | Object-level matrix | UI + sistem | UAC-003, UAC-017 | Scoped matrix and UI denial |
| ST-019 | Field-level matrix | UI + sistem | UAC-004, UAC-016 | Field roles blocked |
| ST-020 | Protected privilege workflow | UI + sistem | UAC-006, UAC-008, UAC-039 | Privilege workflow and denial |
| ST-021 | Student privacy | UI + sistem | UAC-003, UAC-016 | Student data scope |
| ST-022 | Mass assignment | UI + sistem | UAC-004, UAC-032 | Unknown fields and protected state |
| ST-023 | Unauthorized grade mutation | UI + sistem | UAC-004, UAC-013 | Assignment/semester grade denial |
| ST-024 | Unpublished grade | UI + sistem | UAC-014, UAC-016 | Published-only DTO |
| ST-025 | Last owner concurrency | UI + sistem | UAC-008, UAC-039 | DB last-owner race and confirmed UI |
| ST-026 | Check-in concurrency | UI + sistem | UAC-009, UAC-010, UAC-011, UAC-037 | One receipt and close/duplicates |
| ST-027 | Quota concurrency | UI + sistem | UAC-034 | Quota authoritative concurrency |
| ST-028 | Unique conversion | UI + sistem | UAC-034 | Conversion result and retry |
| ST-029 | Invalid upload | UI + sistem | UAC-018, UAC-019, UAC-032 | Upload validation feedback |
| ST-030 | Scanner outage | UI + sistem | UAC-018, UAC-019 | Scanner outage |
| ST-031 | Private download | UI + sistem | UAC-017, UAC-020 | Private download and scoped state |
| ST-032 | Unsafe URL policy | UI + sistem | UAC-024, UAC-025, UAC-036 | Safe URLs and redirects |
| ST-033 | Outbound network boundaries | Sistem/backend | UAC-036 | Outbound boundary only |
| ST-034 | Safe file path | Sistem/backend | UAC-019 | File path underlying storage |
| ST-035 | CMS publication authority | UI + sistem | UAC-004, UAC-025 | CMS publication rights |
| ST-036 | SPMB access scope | UI + sistem | UAC-017, UAC-020 | App and officer doc privacy |
| ST-037 | CMS lifecycle integrity | UI + sistem | UAC-025, UAC-026, UAC-036 | Revision and safe render |
| ST-038 | Preview isolation | UI + sistem | UAC-024 | Preview headers and UI |
| ST-039 | Preview reuse | UI + sistem | UAC-024 | Grant replay and expired UI |
| ST-040 | HMAC validation dan replay | Sistem/backend | UAC-026, UAC-027 | Integration HMAC no direct UI |
| ST-041 | Revocation cache | UI + sistem | UAC-026, UAC-027, UAC-028 | Cache and UI fail-safe |
| ST-042 | Public DTO dan audit redaksi | UI + sistem | UAC-017, UAC-035, UAC-036 | Privacy public DTO/heavy evidence |
| ST-043 | Event reorder dan purge evidence | Sistem/backend | UAC-026 | Delivery/epoch/purge source evidence |
| ST-044 | Swagger dan HTTPS | Sistem/backend | UAC-028 | Swagger and HTTPS infrastructure |
| ST-045 | Internal route dan health | Sistem/backend | UAC-003 | Internal/health access with no menu |
| ST-046 | Abuse limit | UI + sistem | UAC-007, UAC-009, UAC-030 | Rate state and Retry-After |
| ST-047 | Shared school Wi-Fi | Sistem/backend | UAC-009 | Shared Wi-Fi and load, mobile response analogue |
| ST-048 | Defacement drill | Sistem/backend | UAC-026, UAC-035, UAC-036 | School incident tabletop with published evidence |
| ST-049 | Infra dan database role isolation | Sistem/backend | — | Host/database role check system only |
| ST-050 | Supply chain dan patch | Sistem/backend | — | Supply chain patch evidence system only |
| ST-051 | Key rotation | Sistem/backend | UAC-007 | Rotation runbook; no direct UI |
| ST-052 | Fresh step-up enforcement | UI + sistem | UAC-006, UAC-008 | Fresh MFA/step-up guard |
| ST-053 | DB invariants dan state race | UI + sistem | UAC-010, UAC-015, UAC-029, UAC-034, UAC-038 | DB invariants reflected in authoritative views |
| ST-054 | Password policy dan resource | UI + sistem | UAC-005, UAC-032 | Form policy feedback and verifier workload |
| ST-055 | Revoked role dan receipt | UI + sistem | UAC-003, UAC-007, UAC-010, UAC-030 | Revoked receipt and download UI |
| ST-056 | Browser dan CSRF headers | UI + sistem | UAC-005, UAC-024, UAC-031 | Browser header/CSP/cookies |
| ST-057 | CSV dan exports | UI + sistem | UAC-029, UAC-030 | CSV and export states |
| ST-058 | Website degradasi dan SEO | UI + sistem | UAC-022, UAC-027, UAC-028, UAC-036 | SSR failure/metadata |
| ST-059 | Deploy, DNS, TLS dan rollback | Sistem/backend | — | Deployment and DNS/TLS evidence |
| ST-060 | Logging dan evidence integrity | Sistem/backend | UAC-035 | Logging checked outside UI |
| ST-061 | Availability burst dan worker | Sistem/backend | UAC-018, UAC-028 | Capacity/worker system verification |
| ST-062 | Backup restore dan privacy | Sistem/backend | — | Restore and privacy system evidence |
| ST-063 | Production security gate | Sistem/backend | — | Production release gate system evidence |

## Rebaseline alur Phase 09

- J-004 dan UAC-006/008/039. Approver melihat exact request, outcome dan version. Jalankan `reauthenticate.stepUp` dengan TOTP, proof sempit untuk target, consume sekali dan check approval/owner guard. Jangan menampilkan privilege baru sebelum server commit. Proof expired atau state mismatch mengharuskan review niat baru. REV-009 selesai pada tahap desain, dengan execution tests PLANNED.
- J-006 dan J-008. Buka `listMyEligibleStudentAttendanceSessions` atau `listMyCurrentStaffAttendanceOccurrences`, pilih context yang diberikan dan lakukan check-in/out dengan key yang sama untuk exact retry. Tidak ada foreign actor ID. Empty sah berbeda dari outage. TX-06/07 memeriksa ulang pada mutation.
- J-015/016. Konversi tetap terikat bukti yang diwajibkan kebijakan dan identitas/kuota. Varian evidence tambahan yang belum disetujui tetap tertahan.
- J-020–023. Status scan, impor, ekspor dan sync memakai domain. Generic job dan large export belum menjadi P0. Refresh tidak mencoba mengulang raw successor, gunakan safe reauthentication.
- UAC lama dan pemetaan PRD/ST tetap stabil. Jalankan implementasi tests untuk protected scope/live state, bukan sekadar UI fixture.

## Changelog Phase 09

Artifact 2.0.0. Flow discovery, signed-off scoped proof dan status pending yang tersisa diselaraskan.
