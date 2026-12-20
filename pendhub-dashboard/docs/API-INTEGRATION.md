# PendHub Dashboard — API Integration

Contract artifact `pendhub-api-contract-v2.0.0` · OpenAPI 3.1.0 · wire `/api/v1` · Phase 06 design

## Sumber dan rilis

Canonical `openapi.yaml` milik repository `pendhub-backend`, diterbitkan sebagai artifact release *PendHub API Contract v2.0.0* bersama checksum SHA-256, release notes, synthetic fixtures, dan matriks compatibility. Ambil artifact terpin dari kanal release sekolah yang disetujui dan verifikasi checksum sebelum validation atau generation. Penetapan URL kanal dan alat CI masih menunggu release engineering. Dashboard milik repository ini dapat memakai schema tersebut tanpa import backend source atau koneksi PostgreSQL. Jika kontrak terpasang di backend major selain v1 atau di luar matrix, hentikan flow yang terdampak dan perlihatkan error compatibility.

## Transport dan sesi

1. Arahkan browser ke proxy same-origin dashboard untuk `/api/v1`. Bootstrap `getCsrfContext`; pegang CSRF token dan access JWT hanya di memori.
2. `login` mengembalikan `AUTHENTICATED` atau `MFA_REQUIRED`; kirim `verifyMfaChallenge` bila diperlukan. `activateAccount`, `beginMfaEnrollment`, `confirmMfaEnrollment` memakai konteks terbatas saat activation mengharuskan MFA. `forgotPassword`, `resetPassword`, `recoverMfa` dan `requestAccountRecovery` mempunyai UI generic accepted/invalid. Undangan dan reset proof dipakai sesuai tujuan, tidak disimpan pada URL/log.
3. Gunakan credentials same-origin, access Authorization Bearer, CSRF untuk mutasi cookie dan operasi auth yang mensyaratkannya. Refresh cookie Secure HttpOnly, tujuh hari absolut. Access 15 menit hanya in-memory. `getMe` menyinkronkan sesi, role/permission dan versi.
4. Access expiry: single-flight di tab dan koordinasi lintas tab via lease/broadcast state tanpa mentransfer raw secrets ke storage. `refreshSession` memakai attemptId UUID. Pada `REFRESH_COLLISION`, tunggu Retry-After, lalu `probeRefreshSession`; maksimum satu refresh baru jika CURRENT. ROTATED/REAUTH_REQUIRED tanpa browser cookie successor yang sah meminta login ulang. Original request hanya diulang sekali bila aman; mutasi membutuhkan idempotency key yang sama atau explicit reconfirm.
5. `listOwnSessions` dan `revokeOwnSession` untuk session management. `logout`, `logoutAllSessions`, `changePassword` dan revoke status membersihkan private state termasuk IndexedDB/offline cache bila ada, layar transient, request yang berjalan, query caches dan file object URLs. `reauthenticate` sebelum sensitive step dan tunjukkan prompt MFA sesuai response.

## API client dan izin

Central client membangun base URL same-origin, memvalidasi envelope/safe runtime DTO, mempropagasi correlation ID, mengelola AbortController, retry policy dan typed `error.code`. Query key memuat actor/session generation, route, filter, page, role context dan effective period sesuai UI. Jangan cache lintas actor. RBAC UI berasal dari `getMe` serta matrix canonical; server memutuskan izin final per request, field dan row. NIS/NISN dan enrollment hanya operator authorized, guru assignment-scoped, administrator pengawasan tanpa edit nilai sumber. Panitia scope periode/jalur; applicant self. Role context yang dipilih bukan simulasi hak server.

## Peta fitur dan operasi

| Layar/aksi | Operasi utama | Sikap UI |
| --- | --- | --- |
| Onboarding, undangan, account/session | getCsrfContext, login, verifyMfaChallenge, getMe, listUsers, inviteUser, resendUserInvitation, updateUser, suspendUser, reactivateUser, disableUser, listOwnSessions, revokeUserSessions | Role protected masuk workflow exact change; pesan akun generic. |
| Roles, approval, audit perubahan | listRoles, listPermissions, getRolePermissions, assignUserRole, removeUserRole, createPrivilegeRequest, approvePrivilegeRequest, rejectPrivilegeRequest, executePrivilegeRequest | Pisahkan request/approve/execute; jangan tampilkan grant baru sebelum commit. |
| Settings sekolah | getSchoolSettings, updateSchoolSettings, getAcademicSettings, getInstalledTemplateManifest | Field allowed, principal type, version opaque; template ID read-only. |
| Master siswa/wali | listStudents, createStudent, getStudent, updateStudent, listStudentGuardians, linkStudentGuardian, updateStudentGuardian, changeStudentStatus, archiveStudent, linkStudentAccount | Teacher scoped memakai listAssignedStudents/getAssignedStudent; teacher master write menunggu GAP-05. |
| Pegawai | listEmployees, getEmployee, createEmployee, updateEmployee, changeEmploymentPeriod, archiveEmployee, listEmployeeWorkSchedule | Periode efektif dan history terpisah dari akun. |
| Akademik | listSemesters, createSemester, activateSemester, closeSemester, requestSemesterReopening, approveSemesterReopening, reopenSemester, rolloverAcademicPeriod, listCurriculumVersions, listEnrollments, transferEnrollment, promoteStudent, listTeachingAssignments, createTeachingAssignment, listScheduleOccurrences | Filter semester dan assignment; preserve history; persetujuan independen untuk reopen. |
| Layanan diri siswa | getMyStudentProfile, getMyCurrentEnrollment, listMyEnrollmentHistory, listMyClassSchedule, listMyStudentAttendance, listMyPublishedGrades, requestMyStudentProfileCorrection, listMyAnnouncements | Hanya data sendiri, published grades, receipt koreksi provisional. |
| Presensi siswa | listStudentAttendanceSessions, openStudentAttendanceSession, listStudentAttendanceRoster, checkInStudent, setManualStudentAttendance, verifyStudentAttendance, finalizeStudentAttendance, requestStudentAttendanceCorrection, approveStudentAttendanceCorrection | Satu niat check-in memakai key yang sama; gunakan receipt waktu server; tandai claimed versus verified/final. |
| Presensi kerja | listMyWorkSchedule, listMyStaffAttendance, listStaffAttendanceOccurrences, checkInStaff, checkOutStaff, recordStaffAbsence, resolveMissingCheckout, finalizeStaffAttendance, requestStaffAttendanceCorrection, approveStaffAttendanceCorrection, getStaffAttendanceReport | Lock dan policy berversi, missing checkout dibedakan dari waktu kosong. |
| Gradebook dan nilai | listGradebooks, listAssessments, listDraftGradeEntries, upsertDraftGradeEntry, saveBulkGradeEntries, submitGrades, listGradeApprovalQueue, approveGrades, rejectGrades, publishGrades, listGradePublications, requestGradeCorrection | Bulk atomic, error per indeks, grade null tetap null, published snapshot immutable. |
| Portal pendaftar | registerApplicant, verifyApplicantRegistration, getApplicantProfile, listMyApplications, createApplication, updateApplicationDraft, attachApplicationDocument, submitApplication, resubmitApplication, withdrawApplication, getMySelectionResult, completeReregistration | Draft input typed, private documents, proses tunggu authoritative. |
| Panitia SPMB | listAdmissionPeriods, listAdmissionPathways, getAdmissionQuota, changeAdmissionCapacity, listOfficerApplications, reviewAdmissionDocument, reviewApplicantIdentity, verifyAdmissionApplication, decideAdmissionApplication, verifyReregistration, convertAdmissionApplication | Render quota/state server, ambiguity review; konversi retry dengan key asli. |
| CMS dan navigasi | listCmsContent, saveCmsDraft, listCmsRevisions, submitCmsReview, approveCmsReview, publishCmsContent, unpublishCmsContent, rollbackCmsContent, saveNavigationDraft, publishNavigation | Pisahkan edit/review/publish; tampilkan state konten dan sync berbeda. |
| Appearance dan preview | getInstalledTemplateManifest, getAppearance, saveAppearanceDraft, restoreAppearanceRevision, publishAppearance, createPreviewGrant, revokePreviewGrant, getPublicationSynchronization | Protect manifest; POST token ke handoff URL allowlisted, jangan gunakan URL query. |
| Media | createUploadIntent, uploadMediaBytes, completeMediaUpload, getMediaUploadStatus, getMediaScanStatus, downloadPrivateMedia, approvePublicMedia, revokeMedia | Kandidat publik harus clean+approved; release private bytes hanya melalui gateway. |
| Ringkasan, reports dan export | getDashboardOverview, getStudentAttendanceReport, getTeacherAttendanceReport, getStudentGradeReport, getClassroomSummary, getSemesterSummary, getAcademicYearSummary, getAdmissionsReport, getAuditReport, createReportExport, getReportExport, downloadReportExport | Scope server per report, termasuk ekspor siswa STUDENT_MASTER dengan field minimum dan attachment no-store. |
| Import siswa | createStudentImport, validateStudentImport, getStudentImportPreview, commitStudentImport, getStudentImportResult, cancelStudentImport | Putuskan commit setelah validate/preview; simpan key dan expectedVersion saat submit. |
| Operations dan audit | getAsyncOperation, listPublicationSynchronizations, retryPublicationSynchronization, listAuditEvents, listAuthenticationEvents, listSecurityEvents, listPrivilegedChangeHistory, listCmsPublicationHistory, listAttendanceCorrectionHistory, listGradeRevisionHistory | Permissions terpisah, safe jobRef, audit read-only, errors teredaksi. |

Operasi list/detail dan command tambahan tiap layar berasal dari tag canonical. Empty state beda dari loading, 503, forbidden, serta satu hasil stale.

## Query, mutasi dan concurrency

Untuk collection gunakan page basis 1, limit default 20/max 100, search literal 2–100, dan enum sort/filter dari schema. Range tanggal pada timezone sekolah, timestamps UTC, decimals sebagai string. Filter merefresh page dan request sebelumnya dibatalkan. Patch hanya field dirty yang diizinkan; tidak echo seluruh row atau field sensitif. Kirim expectedVersion sesuai command atau header jika ditetapkan. `409 VERSION_CONFLICT` meminta refetch dan UI merge/confirm tanpa menimpa draft. Ambiguous failure memakai key/fingerprint asli; perubahan payload yang disengaja memakai key baru setelah result sebelumnya direkonsiliasi. Jangan memalsukan status UI hasil optimistic pada privilege/quota/publish. `401` refresh atau login ulang, `403/404` bersihkan data stale, `422` map path ke field, `429/503` hormati Retry-After/backoff, `500` tampilkan requestId. CSV export bisa expired dan memerlukan niat baru.

## File dan pekerjaan latar

Create intent dengan purpose/MIME/filename/size, kirim bytes ke URL operasi pada proxy, selesaikan dengan hash SHA-256, dan pantau scan. Upload raw file tidak dirender sebelum clean; dokumen SPMB private. Unduh dengan authenticated fetch, download Blob attachment, revoke object URL setelah selesai. Jangan cache binary, atau menampilkan path internal. Report memerlukan permission sumber + export; registry punya expiry, success/failed dan ukuran cap. Poll scoped job/registry dengan backoff jitter, hentikan jika terminal, revoke atau pengguna meninggalkan layar. Status publish, delivery dan purge ditampilkan sebagai informasi terpisah.

## Pengujian dan compatibility

Contract snapshots dan mock dari artifact terpin, CI validates reference, security, success/error schema dan reactive fixtures. Uji session two-tabs/lost response, role action denied, student foreign ID, staff correction, grade snapshot, quota retry, quota/private media, import rollback, published cache, error/loading/empty, API 503 dan version conflict. Pertahankan current compatibility matrix (backend wire major v1, dashboard supported artifact versions); support window masih proposal. Upgrade artifact dan generated types pada release yang disetujui; CI menjalankan mixed build untuk versi yang didukung. Dashboard hanya memakai DTO admin/scoped sesuai layar dan tidak memakai DTO internal worker kecuali metadata operasi untuk status terotorisasi.

## Baseline integrasi Phase 09

Gunakan canonical artifact **2.0.0** dan base URI `/api/v1` melalui same-origin proxy. Axios terpusat menggantikan pilihan fetch/XHR terpisah. Gunakan signal cancellation dan upload progress dari path transport yang disetujui. Application-level coordinator mengurus single-flight, Web Locks atau ekuivalen yang tervalidasi, lalu signal antar tab tanpa bearer. Cookie HttpOnly, access in-memory. Jika binding/collision belum tervalidasi, hentikan retry dan reauthenticate. 503 tidak berarti revoke atau confirmed reuse.

- **REV-009 / CD-011**. Untuk protected user action dan tiga approval actions, gunakan `reauthenticate.stepUp` dengan exact intent, recent password + TOTP. Kirim proof in-memory di `X-Step-Up-Ref`; jangan log atau persist. Pisahkan permission dari proof. Scope change berarti confirmation dan proof baru. Scope denial membuang stale data target. Exact retry hanya untuk Idempotency-Key dan intent sama setelah reauthorization.
- **CD-016/017**. Gunakan `listMyEligibleStudentAttendanceSessions` dan `listMyCurrentStaffAttendanceOccurrences`. Own context dan action flags dari server. Bedakan empty resmi, loading dan 503. Check-in/out memakai ID dari discovery dan receipt server, tanpa menebak sesi.
- **CD-014**. Ambil versi dari owning resource menurut `x-concurrency`. 409 mempertahankan dirty draft bila masih sah, refetch dan konfirmasi intent baru. Grade decimals dan authoritative metrics tetap sumber backend.
- **CD-018/019**. Periksa mandatory evidence saat daftar ulang. P0 poll domain upload intent, import batch, export job dan publication sync; `completeMediaUpload` → `UploadStatus`. Generic job masih tertahan. Koreksi profil menunggu SOP REV-003.
- **Distribusi**. Pin versi dan checksum artifact yang diterbitkan. Test request/response compatibility pada rollout karena step-up dan media response mengubah consumer. Tidak ada generated client atau package pada Phase ini.

## Changelog Phase 09

Kontrak 1.0.0 → 2.0.0, Axios terpusat dipilih, scope step-up, discovery dan version dipetakan.
