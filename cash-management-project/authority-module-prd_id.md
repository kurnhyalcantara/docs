# Dokumen Kebutuhan Produk (Product Requirements Document)
## Modul Authority — Platform Cash Management (Corporate Banking)

**Versi Dokumen:** 0.7.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2027-01-02
**Dokumen Terkait:** `platform-conventions_id.md` (Konvensi Platform Backend), `corporate-module-prd_id.md` (PRD Modul Corporate), `identity-module-prd_id.md` (PRD Modul Identity), `authentication-module-prd_id.md` (PRD Modul Autentikasi), `workflow-module-prd_id.md` (PRD Modul Workflow), `bank-administration-portal-prd_id.md` (PRD Bank Administration Portal)

---

# Daftar Isi

1. Ringkasan Eksekutif
2. Analisis Kapabilitas Bisnis
3. Penemuan Domain (Domain Discovery)
4. Bahasa Ubikuitas (Ubiquitous Language)
5. Bounded Context
6. Peta Konteks (Context Map)
7. Model Domain
8. Kebutuhan Fungsional
9. User Story & Kriteria Penerimaan
10. Arsitektur
11. Desain REST API dan Kontrak Internal
12. Desain Basis Data
13. Domain Event
14. State Machine
15. Sequence Diagram
16. Desain Keamanan
17. Kebutuhan Non-Fungsional
18. Risiko
19. Pengembangan di Masa Depan
20. Status Keputusan dan Open Questions

---

# 1. Ringkasan Eksekutif

Modul Authority adalah sumber kebenaran tunggal atas **apa yang boleh dilakukan setiap pengguna**: perannya, izin yang diperoleh dari peran itu, limit transaksinya, dan rekening yang boleh dipakainya. Modul lain bertanya kepada Authority sebelum menjalankan aksi yang sensitif.

Dokumen ini adalah bagian kedua dari tiga PRD: Corporate, Authority, dan Product License. Versi awal PRD Identity dan Autentikasi menyebut konteks ini "Authorization".

## Latar Belakang dan Masalah

Identity, Workflow, dan Corporate sudah mensyaratkan `CheckPermission`, tetapi belum ada modul yang menjawabnya. Token memuat `roles`, tetapi sumbernya belum ditetapkan. Limit per pengguna juga belum memiliki pemilik (OQ-05 PRD Workflow). Tanpa Authority, tidak ada aksi maker-signer yang dapat dijalankan, karena semua modul menolak aksi bila izin tidak dapat diperiksa.

## Prinsip Solusi

- **Tanpa peran berarti tanpa izin** — pengguna baru tidak dapat melakukan apa pun sampai diberi kewenangan
- **Tidak ada yang mengubah kewenangannya sendiri** — pengaju, penyetuju, dan subjek adalah tiga orang yang berbeda
- **Pencabutan berlaku seketika** — keputusan izin tidak di-cache oleh pemanggil
- **Keputusan tanpa ketergantungan sinkron** — Authority menjawab dari datanya sendiri, sehingga gangguan modul lain tidak menghentikan pemeriksaan izin

## Batas Ruang Lingkup

Modul ini **tidak** membuat, menonaktifkan, atau menyimpan profil pengguna; tidak memverifikasi login; tidak menetapkan siapa menyetujui transaksi apa; tidak mendaftarkan rekening; tidak memberi produk; dan tidak menghitung pemakaian limit.

## Target Pengguna

| Pengguna | Kebutuhan |
|---|---|
| Corporate Admin | Mengajukan peran, limit, dan rekening untuk pengguna korporasinya |
| Corporate SysAdmin | Memeriksa dan memutuskan pengajuan tersebut |
| Bank Administrator | Mengelola kewenangan admin bank dan membantu korporasi yang kehilangan admin |
| Corporate User | Mengetahui apa yang boleh ia lakukan |
| Service lain | Jawaban izin yang cepat dan terbaru |

## Hasil Utama (Key Outcomes)

| Hasil | Ukuran |
|---|---|
| Tidak ada kewenangan yang berubah tanpa dual control | 100% perubahan oleh manusia memiliki maker, signer, dan subjek yang berbeda |
| Hak yang dicabut tidak dapat dipakai | 0 izin diberikan setelah pencabutan di-commit |
| Setiap korporasi tetap dapat dikelola | Setiap korporasi yang kehilangan maker atau signer terdeteksi dan diberitahukan |

## Cara Membaca Status Kebutuhan

| Label | Arti |
|---|---|
| **[C]** Confirmed | Kebutuhan yang telah ditetapkan, termasuk kontrak yang sudah tertulis di PRD lain |
| **[A]** Assumption | Asumsi sementara agar analisis dapat berjalan |
| **[P]** Proposed | Usulan desain yang masih dapat berubah saat peninjauan |
| **[OQ]** Open Question | Keputusan bisnis yang belum ada; dirinci di §20 |
| **[F]** Future | Tidak tersedia pada MVP; dirinci di §19 |

Pernyataan tanpa label di bagian desain (§7, §10–§17) berstatus [P].

---

# 2. Analisis Kapabilitas Bisnis

## 2.1 Hierarki Kapabilitas

```mermaid
flowchart TB
    AM["Authority Management"]
    AM --> A["Katalog Peran dan Izin"]
    AM --> B["Kewenangan Pengguna"]
    AM --> C["Kendali Perubahan"]
    AM --> D["Keputusan Izin"]
    AM --> E["Keterkelolaan"]
    B --> B1["Penugasan peran"]
    B --> B2["Limit per pengguna"]
    B --> B3["Kewenangan per rekening"]
    C --> C1["Dual control"]
    C --> C2["Histori"]
    D --> D1["Izin administratif"]
    D --> D2["Kewenangan transaksi"]
    E --> E1["Peran awal dan bootstrap"]
    E --> E2["Pemantauan maker dan signer"]
```

## 2.2 Klasifikasi dan Prioritas

| Kapabilitas | Jenis | Tahap | Alasan |
|---|---|---|---|
| Keputusan izin | Core | MVP | Dibutuhkan semua modul |
| Penugasan peran | Core | MVP | Dasar dari keputusan izin |
| Limit per pengguna | Core | MVP | Membatasi risiko per orang |
| Kewenangan per rekening | Core | MVP, setelah Account Management tersedia | Data rekening berasal dari sana |
| Pengajuan dan persetujuan | Supporting | MVP | Syarat dual control |
| Peran awal dan bootstrap | Supporting | MVP | Tanpa ini tidak ada admin pertama yang berizin |
| Katalog peran dan izin | Supporting | MVP (hanya baca) | Peran bawaan sudah cukup untuk alur yang ada |
| Histori | Generic | MVP | Kebutuhan audit |
| Peran buatan korporasi | Supporting | Future (F-001) | Belum ada kebutuhan di luar peran bawaan |
| Kewenangan sementara dan delegasi | Supporting | Future (F-002) | Aturan masa berlakunya belum ada |

## 2.3 Evaluasi Kapabilitas pada Brief

Brief menempatkan beberapa kapabilitas pengguna di Authority. Berikut hasil evaluasinya:

| Kapabilitas pada brief | Keputusan | Pemilik |
|---|---|---|
| Registrasi, undangan, aktivasi, suspensi, penghentian, dan profil pengguna | Di luar [C] | Identity |
| Peran, penugasan, dan pencabutan | Di dalam | Authority |
| Kewenangan berbasis fungsi | Di dalam, lewat izin | Authority |
| Kewenangan berbasis rekening | Di dalam [C] | Authority; rekeningnya milik Account Management |
| Limit per pengguna | Di dalam | Authority; ditegakkan Transaction |
| Limit korporasi | Di luar [C] | Corporate |
| Kewenangan Maker, Checker, Signer | Izinnya di dalam; penugasannya di luar [C] | Authority dan Workflow |
| User Admin dan User SysAdmin | Dua peran: `corporate_admin` dan `corporate_sysadmin` [C] | Authority |

---

# 3. Penemuan Domain (Domain Discovery)

## 3.1 Aktor yang Teridentifikasi

| Aktor | Tipe | Interaksi |
|---|---|---|
| Corporate Admin | Manusia | Corporate Portal. Mengajukan perubahan kewenangan |
| Corporate SysAdmin | Manusia | Corporate Portal. Menyetujui atau menolak |
| Bank Administrator | Manusia | Bank Administration Portal. Maker atau signer untuk admin bank dan bantuan korporasi |
| Corporate User | Manusia | Melihat kewenangannya sendiri |
| Identity Module | Sistem | Memeriksa izin; memancarkan siklus hidup identitas |
| Corporate Module | Sistem | Memeriksa izin; meminta peran awal; memancarkan status korporasi |
| Workflow Module | Sistem | Memeriksa izin, satu per satu dan massal |
| Transaction Module | Sistem | Memeriksa kewenangan transaksi |
| Authentication Module | Sistem | Mengambil nama peran untuk token |
| Account Management | Sistem (nantinya) | Memancarkan rekening yang didaftarkan dan dicabut |
| Notification Module, Audit Module | Sistem | Pelanggan event |
| Scheduler | Sistem internal | Menandai pengajuan kedaluwarsa |

## 3.2 Proses Bisnis

| Proses | Mulai | Langkah | Selesai |
|---|---|---|---|
| Memberi kewenangan | Pengguna baru dibuat di Identity | Ajukan peran, limit, rekening → periksa → setujui | Pengguna dapat bekerja sesuai kewenangannya |
| Mengubah atau mencabut | Perpindahan tugas | Ajukan keadaan baru → periksa perbedaan → setujui | Pemeriksaan berikutnya memakai keadaan baru |
| Peran awal | Onboarding korporasi disetujui | Corporate meminta → Authority memeriksa dan menetapkan | Korporasi memiliki maker dan signer |
| Pencabutan otomatis | Identitas atau rekening tidak lagi berlaku | Terima event → cabut | Kewenangan tidak dapat dipakai |
| Pemeriksaan izin | Modul lain akan menjalankan aksi | Tanya → jawab dengan alasan | Aksi dijalankan atau ditolak |

## 3.3 Command dan Event yang Ditemukan

| Command | Aktor | Event hasil |
|---|---|---|
| `SubmitAuthorityChange` | Corporate Admin; Bank Administrator (maker) | `AuthorityChangeSubmitted` |
| `ApproveAuthorityChange` | Corporate SysAdmin; Bank Administrator (signer) | `AuthorityChangeApproved`, `UserAuthorityChanged` |
| `RejectAuthorityChange` | Corporate SysAdmin; Bank Administrator (signer) | `AuthorityChangeRejected` |
| `CancelAuthorityChange` | Maker pengaju | `AuthorityChangeCancelled` |
| `AssignInitialRoles` | Corporate Module | `UserAuthorityChanged` |
| `BootstrapBankRoles` | Petugas operasional, lewat perintah di container | `BankRolesBootstrapped`, `UserAuthorityChanged` |
| `RevokeForIdentity`, `RevokeForAccount` | Sistem, dari event | `UserAuthorityChanged` |

Kandidat `UserAuthorityAssigned` dan `UserAuthorityRevoked` pada brief digabung menjadi `UserAuthorityChanged`, karena satu persetujuan dapat menambah dan mencabut sekaligus.

## 3.4 Klasifikasi Domain

| Domain | Jenis | Alasan |
|---|---|---|
| Authority Management | Supporting | Aturan maker, signer, limit, dan rekening khas perbankan, tetapi bukan alasan utama nasabah memilih platform |
| Mekanisme RBAC | Generic | Pola umum: peran, izin, penugasan |
| Audit dan notifikasi | Generic | Dilayani modul lain |

---

# 4. Bahasa Ubikuitas (Ubiquitous Language)

| Istilah | Definisi | Konteks dan hubungan | Jangan disamakan dengan |
|---|---|---|---|
| **Permission (Izin)** | Hak melakukan satu aksi, misalnya `identity.request.sign` | Namanya ditetapkan modul yang memiliki aksi | Penugasan di Workflow |
| **Role (Peran)** | Kumpulan izin dengan nama, misalnya `corporate_admin` | Satu pengguna dapat memegang beberapa peran | Tipe principal di Identity |
| **Authority (Kewenangan)** | Keseluruhan hak satu pengguna: peran, limit, dan rekening | Dimodelkan sebagai `UserAuthority` | Entitlement milik korporasi |
| **Cakupan Izin** | Korporasi mana yang boleh dijangkau: `OWN_CORPORATE`, `ANY_CORPORATE`, atau `BANK` | Diperiksa pada setiap keputusan | Limit nominal |
| **Limit Pengguna** | Batas nominal per transaksi dan per hari untuk satu pengguna | Berlaku bersama limit korporasi; yang terkecil menang | Limit korporasi (Corporate) dan rentang matrix (Workflow) |
| **Kewenangan Rekening** | Hak satu pengguna atas satu rekening: `VIEW` atau `TRANSACT` | `TRANSACT` mencakup `VIEW` | Pendaftaran rekening di Account Management |
| **Kewenangan Transaksi** | Gabungan izin, limit, dan rekening untuk satu transaksi | Ditanyakan Transaction dalam satu panggilan | Penugasan Maker/Checker/Signer di Workflow |
| **Keterkelolaan** | Keadaan sebuah lingkup yang memiliki maker dan signer berbeda | Lingkup: satu korporasi, atau realm bank | Aturan minimum dua admin di Identity |
| **Subjek** | Pengguna yang kewenangannya diubah | Tidak boleh menjadi maker atau signer pengajuan itu | Pemanggil |
| **Bank-assisted** | Perubahan kewenangan korporasi yang dikerjakan bank atas surat resmi | Pola yang sama dengan PRD Identity | Bootstrap bank |

## 4.1 Istilah Pelaku yang Mudah Tertukar

| Istilah | Tipe principal di Identity | Peran di Authority | Keterangan |
|---|---|---|---|
| Corporate User | `CORPORATE_USER` | `payment_*` | Menjalankan transaksi |
| Corporate Admin | `CORPORATE_ADMIN` | `corporate_admin` | Maker administratif |
| Corporate SysAdmin | `CORPORATE_ADMIN` | `corporate_sysadmin` | Signer administratif |
| Maker (transaksi) | `CORPORATE_USER` | `payment_maker` | Membuat transaksi; juga harus ditugaskan di Workflow |
| Checker | `CORPORATE_USER` | `payment_checker` | Memeriksa; juga harus ditugaskan di Workflow |
| Signer (transaksi) | `CORPORATE_USER` | `payment_signer` | Persetujuan akhir; juga harus ditugaskan di Workflow |

Company, Product, License, dan Entitlement mengikuti §4 PRD Corporate. Lisensi menentukan apa yang boleh dipakai korporasi; kewenangan menentukan siapa di dalamnya yang boleh memakainya.

---

# 5. Bounded Context

## 5.1 Authority Bounded Context: Definisi

**Tanggung jawab bisnis:** menetapkan dan menjawab apa yang boleh dilakukan setiap pengguna.

**Kandidat microservice:** satu service, Authority Service, dengan satu basis data.

| Aspek | Isi |
|---|---|
| Aggregate yang dimiliki | `UserAuthority`, `AuthorityChangeRequest`, `Role` (hanya baca) |
| Kapabilitas yang disediakan | Keputusan izin (gRPC); pengelolaan kewenangan (REST); perubahan (event) |
| Invarian utama | BR-AZ-001, BR-AZ-002, BR-AZ-004, BR-AZ-006 |
| Dependency | Event Identity, Corporate, dan Account Management; tidak ada panggilan sinkron keluar |

## 5.2 Di Dalam dan di Luar Konteks

| Perhatian | Posisi | Alasan |
|---|---|---|
| Peran, izin, dan penugasannya | Di dalam | Inti konteks |
| Limit pengguna dan kewenangan rekening | Di dalam | Diberikan dan dicabut bersama peran seseorang |
| Dual control perubahan kewenangan | Di dalam [C] | Harus atomik dengan perubahannya |
| Data dan status pengguna | Di luar | Milik Identity; Authority menyimpan proyeksi minimum |
| Siapa menyetujui transaksi apa | Di luar [C] | Kebijakan persetujuan milik Workflow |
| Pemakaian limit | Di luar | Hanya Transaction yang mengetahuinya |
| Pendaftaran rekening | Di luar [C] | Milik Account Management |
| Produk yang dilisensikan | Di luar | Hak korporasi, bukan hak orang |

## 5.3 Justifikasi Batasan

**Mengapa Role Management tidak dipisah.** Peran tidak berguna tanpa penugasan, dan keduanya dibaca bersama pada setiap keputusan. Memisahkannya menambah panggilan jaringan di jalur paling sering dipakai.

**Mengapa terpisah dari Identity.** Seseorang dapat berganti tugas tanpa berganti identitas. Resolusi login juga tidak boleh berhenti karena gangguan pemeriksaan izin.

**Mengapa terpisah dari Workflow.** Izin menjawab "boleh menjadi Signer"; penugasan menjawab "Signer untuk aturan yang mana". Keduanya diperlukan [C] dan diubah pada waktu yang berbeda.

---

# 6. Peta Konteks (Context Map)

## 6.1 Gambaran Relasi

```mermaid
flowchart TB
    BFF["Corporate Portal BFF<br/>Bank Administration Portal BFF"]
    GW["API Gateway (Kong)"]
    AZ["Authority Module<br/>(OHS / PL)"]
    ID["Identity Module"]
    CO["Corporate Module"]
    WF["Workflow Module"]
    TX["Transaction Module"]
    AU["Authentication Module"]
    AC["Account Management<br/>(nantinya)"]
    NA["Notification, Audit"]

    BFF -->|REST| GW
    GW -->|REST + X-Authenticated-User| AZ
    ID -->|"gRPC: periksa izin, maker/signer terakhir"| AZ
    CO -->|"gRPC: periksa izin, peran awal"| AZ
    WF -->|"gRPC: periksa izin"| AZ
    TX -->|"gRPC: kewenangan transaksi"| AZ
    AU -->|"gRPC: GetRoles, CheckPermission"| AZ
    ID -->|"event identitas"| AZ
    CO -->|"event status korporasi"| AZ
    AC -.->|"event rekening"| AZ
    AZ -->|"seluruh integration event"| NA
```

## 6.2 Relasi Konteks Secara Rinci

### Authority → Identity, Corporate, Workflow (keputusan izin)
**Relasi:** Customer/Supplier, Authority sebagai Upstream, disajikan sebagai Open Host Service [C].
**Sinkron:** `CheckPermission` [C]; `CheckPermissions` untuk Workflow [P].
**Konsistensi:** kuat; pemanggil tidak menyimpan hasil di cache [C].
**Bila Authority tidak tersedia:** pemanggil menolak aksi (fail secure) [C].

### Authority → Transaction
**Relasi:** Customer/Supplier, Authority sebagai Upstream.
**Sinkron [P]:** `CheckTransactionAuthority`, menggabungkan izin, limit, dan rekening dalam satu jawaban.

### Authority → Authentication
**Relasi:** Customer/Supplier, Authority sebagai Upstream.
**Sinkron [P]:** `GetRoles` saat Access Token diterbitkan atau diperbarui. Bila gagal, token diterbitkan dengan `roles` kosong: pengguna tetap login, tetapi penyaringan awal menutup endpoint admin sampai token diperbarui.
`CheckPermission` dipanggil sebelum `client_secret` diterbitkan (`auth.client_secret.issue`) dan sebelum tindakan keamanan akun oleh Bank Administrator (`auth.admin.read`, `auth.session.revoke`, `auth.password.force_change`, `auth.account.unlock`).

### Identity → Authority
**Relasi:** Identity sebagai Upstream [C]; Authority memakai Anti-Corruption Layer.
**Asinkron:** `IdentityCreated`, `IdentityDeactivated`, `IdentityAnonymized` [C]; `IdentitySuspended`, `IdentityReactivated`, `BreakGlassBootstrapExecuted` [P].
**Sinkron [P]:** Identity memanggil `CheckAdminRemoval` sebelum admin disuspensi atau dinonaktifkan (FR-ASG-006).

### Corporate → Authority
**Relasi:** dua arah, sesuai §6.2 PRD Corporate.
**Asinkron [P]:** `CorporateRegistered`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed`. **Sinkron [P]:** Corporate memanggil `AssignInitialRoles`.

### Account Management → Authority
**Relasi:** Account Management sebagai Upstream [C]; modulnya belum ada.
**Asinkron [P]:** `AccountRegistered`, `AccountDeregistered`. Kebutuhan minimumnya ada di §11.6.

### Authority → Notification, Audit
**Relasi:** Published Language. Kegagalan konsumen tidak membatalkan perubahan kewenangan.

Tidak ada relasi Partnership maupun Shared Kernel.

---

# 7. Model Domain

## 7.1 Diagram Kelas

```mermaid
classDiagram
    class UserAuthority {
        <<Aggregate Root>>
        IdentityId identityId
        long version
        replaceWith(AuthorityContent)
        revokeAll(cause)
        revokeAccount(accountId)
        can(Permission, scope)
        limitFor(type, currency)
    }
    class RoleAssignment {
        <<Entity>>
        RoleCode role
        Instant assignedAt
    }
    class UserLimit {
        <<Value Object>>
        TransactionType type
        Currency currency
        Money perTransaction
        Money daily
    }
    class AccountAuthority {
        <<Value Object>>
        AccountId accountId
        AccessLevel level
    }
    class Role {
        <<Aggregate Root>>
        RoleCode code
        PrincipalType principalType
        AdminFunction adminFunction
    }
    class Permission {
        <<Value Object>>
        PermissionCode code
        PermissionScope scope
    }
    class AuthorityChangeRequest {
        <<Aggregate Root>>
        RequestId id
        IdentityId subjectId
        ScopeKey scope
        AuthorityContent proposed
        long baseVersion
        ContentDigest digest
        RequestStatus status
        IdentityId makerId
        IdentityId signerId
        approve()
        reject()
        cancel()
        expire()
    }
    class AuthorityScope {
        <<Entity>>
        ScopeKey key
        CoverageStatus coverage
    }
    UserAuthority "1" *-- "0..*" RoleAssignment
    UserAuthority "1" *-- "0..*" UserLimit
    UserAuthority "1" *-- "0..*" AccountAuthority
    Role "1" *-- "1..*" Permission
    RoleAssignment ..> Role : roleCode
    AuthorityChangeRequest ..> UserAuthority : subjectId
    AuthorityChangeRequest ..> AuthorityScope : scope
```

## 7.2 Aggregate

### UserAuthority
**Batas konsistensi:** seluruh kewenangan satu pengguna, diganti utuh dan diberi satu `version`.
**Invarian:** peran cocok dengan tipe principal; tidak memegang peran maker dan signer administratif sekaligus; limit dan rekening hanya untuk `CORPORATE_USER`; limit per transaksi tidak melebihi harian; rekening milik korporasi yang sama.
**Mengapa satu aggregate:** signer harus melihat dan menyetujui gabungannya. Peran tanpa limit, atau limit tanpa peran, tidak memberi gambaran risiko yang utuh.

### AuthorityChangeRequest
**Batas konsistensi:** satu pengajuan beserta keputusannya.
**Invarian:** maker, signer, dan subjek berbeda; hanya `PENDING` yang dapat diputuskan; isi tidak berubah setelah diajukan.

### Role
**Batas konsistensi:** satu peran beserta izinnya. Isinya diubah lewat rilis, bukan lewat aplikasi.

`AuthorityScope` menyimpan status keterkelolaan satu korporasi atau realm bank. Barisnya dikunci saat persetujuan, sehingga dua persetujuan bersamaan tidak dapat menghapus maker dan signer terakhir sekaligus.

## 7.3 Value Object

| Value Object | Aturan |
|---|---|
| `AuthorityContent` | Peran, limit, dan rekening sebagai satu isi lengkap |
| `PermissionCode` | `<modul>.<objek>.<aksi>` |
| `PermissionScope` | `OWN_CORPORATE`, `ANY_CORPORATE`, `BANK` |
| `AdminFunction` | `MAKER`, `SIGNER`, atau `NONE`; satu pengguna memegang paling banyak satu fungsi (BR-AZ-017) |
| `AccessLevel` | `VIEW`, `TRANSACT` |
| `ScopeKey` | `corporate_id` atau `BANK` |
| `ContentDigest` | SHA-256 dari serialisasi kanonis (RFC 8785) `request_id` dan isi pengajuan |

## 7.4 Domain Service dan Repository

| Nama | Jenis | Tanggung jawab |
|---|---|---|
| `PermissionEvaluator` | Domain Service | Memutuskan izin dari peran, cakupan, dan status pengguna |
| `TransactionAuthorityEvaluator` | Domain Service | Menggabungkan izin, limit, dan rekening |
| `CoveragePolicy` | Domain Service | Menghitung apakah suatu lingkup masih memiliki maker dan signer berbeda |
| `UserAuthorityRepository` | Port | Ambil dan simpan dengan pemeriksaan `version` |
| `ChangeRequestRepository` | Port | Simpan, kunci, dan cari pengajuan |
| `RoleRepository`, `ScopeRepository` | Port | Baca katalog peran; kunci dan perbarui lingkup |
| `ProjectionRepository` | Port | Proyeksi identitas, korporasi, dan rekening dari event |

---

# 8. Kebutuhan Fungsional

Prioritas: **Must** wajib untuk MVP, **Should** diharapkan pada MVP, **Could** dapat ditunda. Kebutuhan di luar MVP ada di §19.

"Alur pengajuan" di bawah berarti FR-CHG-001 sampai FR-CHG-006. "Admin yang berwenang" berarti Corporate Admin untuk korporasinya, atau Bank Administrator untuk realm bank dan bank-assisted.

## 8.1 Katalog Peran dan Izin

### FR-ROL-001: Katalog Peran Bawaan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Admin yang berwenang  
**Deskripsi:** Menyediakan daftar peran beserta izin, tipe principal, dan cakupannya (§11.1).  
**Aturan bisnis:** BR-AZ-003, BR-AZ-015 · **User story:** US-AZ-001  
**Prasyarat:** Izin `authority.user.read` atau `authority.admin.read`.  
**Alur utama:**
1. Admin membuka daftar peran.
2. Sistem menampilkan peran yang berlaku untuk lingkupnya beserta penjelasan izinnya.

**Alur alternatif:** Admin korporasi tidak melihat peran bank.  
**Alur pengecualian:** —  
**Pascakondisi:** Tidak ada perubahan data. Isi peran hanya berubah lewat rilis.

### FR-ROL-002: Melihat Kewenangan Pengguna
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Admin yang berwenang  
**Deskripsi:** Menampilkan daftar pengguna beserta peran, limit, rekening, dan pengajuan terbukanya.  
**Aturan bisnis:** BR-AZ-011 · **User story:** US-AZ-015  
**Prasyarat:** Izin `authority.user.read` (korporasi) atau `authority.admin.read` (bank).  
**Alur utama:**
1. Admin memilih pengguna atau memfilter menurut peran.
2. Sistem menampilkan kewenangan yang berlaku.

**Alur alternatif:** Pengguna tanpa kewenangan ditandai `NO_AUTHORITY`. Nama pengguna diambil BFF dari Identity.  
**Alur pengecualian:** Pengguna tidak ada atau milik korporasi lain → `ERR-AZ-001`.  
**Pascakondisi:** Tidak ada perubahan data.

### FR-ROL-003: Melihat Kewenangan Sendiri
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Semua pengguna  
**Deskripsi:** Setiap pengguna, termasuk Bank Administrator, dapat melihat peran, izin, limit, dan rekeningnya. Portal memakai izin ini untuk menampilkan menu.  
**Aturan bisnis:** BR-AZ-011 · **User story:** US-AZ-015  
**Prasyarat:** Pengguna sudah login.  
**Alur utama:**
1. Pengguna membuka halaman kewenangan.
2. Sistem membaca identitas dari konteks token.

**Alur alternatif:** —  
**Alur pengecualian:** —  
**Pascakondisi:** Tidak ada perubahan data.

## 8.2 Penugasan Kewenangan

### FR-ASG-001: Mengubah Kewenangan Pengguna
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Admin yang berwenang (maker)  
**Deskripsi:** Menetapkan peran, limit, dan rekening satu pengguna sebagai satu keadaan lengkap. Mencabut berarti mengirim keadaan tanpa hak tersebut.  
**Aturan bisnis:** BR-AZ-001, BR-AZ-002, BR-AZ-003, BR-AZ-004, BR-AZ-017 · **User story:** US-AZ-001, US-AZ-003  
**Prasyarat:** Pengguna tidak dinonaktifkan; maker bukan pengguna itu.  
**Alur utama:**
1. Maker memilih pengguna dan menyusun keadaan baru.
2. Sistem memvalidasi kecocokan peran, limit, rekening, dan keterkelolaan.
3. Alur pengajuan dijalankan.
4. Setelah disetujui, keadaan diganti dan `UserAuthorityChanged` dipancarkan.

**Alur alternatif:** Keadaan kosong mencabut seluruh kewenangan.  
**Alur pengecualian:** Peran tidak cocok → `ERR-AZ-002`; peran maker dan signer administratif sekaligus → `ERR-AZ-011`; pengguna nonaktif → `ERR-AZ-007`; tidak ada perbedaan → `ERR-AZ-008`; maker adalah subjek → `ERR-ACR-003`.  
**Pascakondisi:** Pemeriksaan izin berikutnya memakai keadaan baru.

### FR-ASG-002: Menetapkan Peran Awal
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Corporate Module  
**Deskripsi:** Menerapkan peran admin awal atas permintaan Corporate saat onboarding. Dual control sudah terjadi di Corporate [C].  
**Aturan bisnis:** BR-AZ-003, BR-AZ-004, BR-AZ-012, BR-AZ-017 · **User story:** US-AZ-004  
**Prasyarat:** Korporasi belum pernah menerima peran awal; pemanggil adalah Corporate.  
**Alur utama:**
1. Corporate memanggil `AssignInitialRoles`.
2. Sistem memastikan setiap identitas bertipe `CORPORATE_ADMIN`, aktif, dan milik korporasi itu.
3. Sistem hanya menerima `corporate_admin` dan `corporate_sysadmin`.
4. Seluruh peran diterapkan dalam satu transaksi.

**Alur alternatif:** `onboarding_id` dan isi yang sama dikirim lagi → hasil sukses yang sama. `IdentityCreated` belum diterima → `ERR-AZ-010`, dapat diulang.  
**Alur pengecualian:** Korporasi sudah menerima peran awal dari onboarding lain → `ERR-AZ-009`; satu admin menerima kedua peran → `ERR-AZ-011`; komposisi tidak memenuhi keterkelolaan → `ERR-AZ-006`.  
**Pascakondisi:** Korporasi berstatus `COVERED`.

### FR-ASG-003: Bantuan Bank
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker, signer)  
**Deskripsi:** Bank mengubah kewenangan pengguna korporasi yang tidak dapat mengelola dirinya, atas surat resmi.  
**Aturan bisnis:** BR-AZ-001, BR-AZ-002, BR-AZ-013 · **User story:** US-AZ-005  
**Prasyarat:** Izin bank dengan cakupan `ANY_CORPORATE`.  
**Alur utama:**
1. Maker mengisi nomor surat dan keadaan baru.
2. Alur pengajuan dijalankan oleh dua Bank Administrator.
3. Admin korporasi yang aktif diberi tahu.

**Alur alternatif:** —  
**Alur pengecualian:** Tanpa nomor surat → `ERR-ACR-011`.  
**Pascakondisi:** Histori menandai perubahan sebagai bank-assisted.

### FR-ASG-004: Bootstrap Peran Bank
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Petugas operasional  
**Deskripsi:** Memberi peran kepada admin bank pertama, melengkapi break-glass Identity (FR-BANK-004 PRD Identity).  
**Aturan bisnis:** BR-AZ-004, BR-AZ-014, BR-AZ-017 · **User story:** US-AZ-006  
**Prasyarat:** Realm bank tidak `COVERED`; tersedia persetujuan tertulis dua pejabat.  
**Alur utama:**
1. Petugas menjalankan perintah `bootstrap-bank-roles` di dalam container.
2. Sistem memeriksa bahwa kedua identitas adalah `BANK_ADMINISTRATOR` hasil break-glass Identity.
3. Petugas menetapkan siapa yang menerima `bank_maker` dan siapa yang menerima `bank_signer`.
4. `BankRolesBootstrapped` dipancarkan dan tim keamanan mendapat alert.

**Alur alternatif:** —  
**Alur pengecualian:** Realm bank sudah `COVERED` → perintah menolak berjalan.  
**Pascakondisi:** Realm bank memiliki satu maker dan satu signer, lalu dapat menambah admin lain lewat alur biasa.

### FR-ASG-005: Pencabutan Otomatis
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Sistem  
**Deskripsi:** Mencabut atau menahan kewenangan sesuai event modul lain.  
**Aturan bisnis:** BR-AZ-007, BR-AZ-008 · **User story:** US-AZ-007  
**Prasyarat:** —  
**Alur utama:**
1. `IdentityDeactivated` → seluruh kewenangan dicabut dan pengajuan terbukanya menjadi `STALE`.
2. `IdentitySuspended` atau `CorporateSuspended` → kewenangan tetap tersimpan, tetapi setiap pemeriksaan ditolak.
3. `CorporateClosed` → seluruh kewenangan di korporasi itu dicabut.
4. Keterkelolaan dihitung ulang.

**Alur alternatif:** Reaktivasi mengembalikan hak yang tertahan tanpa pengajuan baru.  
**Alur pengecualian:** Event lama atau berulang diabaikan.  
**Pascakondisi:** Hak orang yang sudah keluar tidak tersisa.

### FR-ASG-006: Menjaga Keterkelolaan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Sistem  
**Deskripsi:** Mencegah admin membuat korporasi atau realm bank kehilangan maker atau signer.  
**Aturan bisnis:** BR-AZ-004, BR-AZ-005 · **User story:** US-AZ-003, US-AZ-005, US-AZ-008  
**Prasyarat:** —  
**Alur utama:**
1. Saat pengajuan dan persetujuan, hitung keterkelolaan sesudah perubahan.
2. Tolak bila keadaan berubah dari `COVERED` menjadi tidak.
3. Untuk suspensi atau penonaktifan admin di Identity, `CheckAdminRemoval` menjawab `LAST_MAKER` atau `LAST_SIGNER` bila lingkup `COVERED` akan kehilangan fungsi itu; Identity lalu menolaknya.
4. Bila hilang karena event, ubah menjadi `AT_RISK` dan pancarkan `AdministrativeCoverageChanged`.

**Alur alternatif:** Lingkup yang sudah `AT_RISK` tetap dapat diperbaiki bertahap.  
**Alur pengecualian:** Perubahan menghilangkan keterkelolaan → `ERR-AZ-006`.  
**Pascakondisi:** Bank mengetahui korporasi yang perlu dibantu.

## 8.3 Limit Pengguna

### FR-LIM-001: Menetapkan Limit Pengguna
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Admin yang berwenang (maker)  
**Deskripsi:** Menetapkan limit per transaksi dan harian per tipe transaksi dan mata uang, sebagai bagian dari FR-ASG-001.  
**Aturan bisnis:** BR-AZ-003, BR-AZ-009, BR-AZ-010, BR-AZ-018, BR-AZ-019 · **User story:** US-AZ-009  
**Prasyarat:** Subjek bertipe `CORPORATE_USER`.  
**Alur utama:**
1. Maker mengisi limit untuk tiap tipe transaksi yang boleh dikerjakan.
2. Sistem memvalidasi nominal dan duplikasi.
3. Alur pengajuan dijalankan.

**Alur alternatif:** `payment_maker` atau `payment_signer` tanpa limit: diterima dengan peringatan `NO_LIMITS`, tetapi aksi yang mensyaratkan limit akan ditolak.  
**Alur pengecualian:** Nominal tidak sah atau pasangan berulang → `ERR-AZ-004`; subjek bukan `CORPORATE_USER` → `ERR-AZ-003`.  
**Pascakondisi:** Limit pengguna boleh lebih tinggi dari limit korporasi; yang terkecil yang berlaku.

## 8.4 Kewenangan Rekening

### FR-ACC-001: Menetapkan Kewenangan Rekening
**Prioritas:** Should · **Tahap:** MVP · **Aktor:** Admin yang berwenang (maker)  
**Deskripsi:** Menetapkan rekening yang boleh dilihat atau dipakai bertransaksi, sebagai bagian dari FR-ASG-001. Tersedia setelah Account Management ada.  
**Aturan bisnis:** BR-AZ-003, BR-AZ-010 · **User story:** US-AZ-010  
**Prasyarat:** Rekening sudah diterima lewat `AccountRegistered`; subjek bertipe `CORPORATE_USER`.  
**Alur utama:**
1. Maker memilih rekening dan tingkat aksesnya.
2. Sistem memeriksa bahwa rekening aktif dan milik korporasi yang sama.
3. Alur pengajuan dijalankan.

**Alur alternatif:** —  
**Alur pengecualian:** Rekening tidak dikenal atau milik korporasi lain → `ERR-AZ-005`.  
**Pascakondisi:** Rekening yang tidak tercantum tidak dapat dipakai pengguna itu.

### FR-ACC-002: Mencabut saat Rekening Dicabut
**Prioritas:** Should · **Tahap:** MVP · **Aktor:** Sistem  
**Deskripsi:** Menghapus kewenangan seluruh pengguna atas rekening yang dicabut di Account Management [C].  
**Aturan bisnis:** BR-AZ-008 · **User story:** US-AZ-010  
**Prasyarat:** —  
**Alur utama:**
1. Terima `AccountDeregistered`.
2. Tandai rekening tidak aktif, sehingga pemeriksaan langsung ditolak.
3. Hapus kewenangannya dari setiap pengguna, per kelompok.

**Alur alternatif:** —  
**Alur pengecualian:** Event berulang diabaikan.  
**Pascakondisi:** `UserAuthorityChanged` dipancarkan per pengguna.

## 8.5 Pengajuan dan Persetujuan (Dual Control)

### FR-CHG-001: Mengajukan Perubahan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Admin yang berwenang (maker)  
**Deskripsi:** Satu pengajuan mengubah satu pengguna.  
**Aturan bisnis:** BR-AZ-001, BR-AZ-002, BR-AZ-006 · **User story:** US-AZ-001  
**Prasyarat:** Izin `authority.change.submit` untuk lingkup subjek.  
**Alur utama:**
1. Periksa izin maker dari data Authority sendiri.
2. Validasi isi (FR-ASG-001).
3. Simpan `PENDING` dengan `base_version`, digest, dan masa berlaku 7 hari.
4. Pancarkan `AuthorityChangeSubmitted`.

**Alur alternatif:** —  
**Alur pengecualian:** Subjek masih memiliki pengajuan → `ERR-ACR-010`; izin tidak ada → `ERR-ACR-008`.  
**Pascakondisi:** Kewenangan yang berlaku belum berubah.

### FR-CHG-002: Memeriksa Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Admin yang berwenang  
**Deskripsi:** Menampilkan perbedaan peran, limit, dan rekening, serta izin yang bertambah atau berkurang.  
**Aturan bisnis:** BR-AZ-011 · **User story:** US-AZ-002  
**Prasyarat:** Izin baca untuk lingkup subjek.  
**Alur utama:**
1. Signer membuka pengajuan.
2. Sistem menampilkan perbedaan, peringatan, dan digest.

**Alur alternatif:** Peringatan yang tersedia: `NO_LIMITS`, `NO_ACCOUNTS`, `LIMIT_RAISED`, dan `ADMIN_ROLE_GRANTED`.  
**Alur pengecualian:** Tidak ada atau di luar lingkup → `ERR-ACR-001`.  
**Pascakondisi:** Tidak ada perubahan data.

### FR-CHG-003: Menyetujui Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Corporate SysAdmin; Bank Administrator (signer)  
**Deskripsi:** Persetujuan dan perubahan kewenangan terjadi dalam satu transaksi.  
**Aturan bisnis:** BR-AZ-001, BR-AZ-002, BR-AZ-004, BR-AZ-016 · **User story:** US-AZ-002  
**Prasyarat:** Pengajuan `PENDING`; izin `authority.change.approve`; token AAL2.  
**Alur utama:**
1. Kunci pengajuan, lingkup, dan kewenangan subjek.
2. Periksa izin signer, status, masa berlaku, digest, dan `base_version`.
3. Ulangi validasi isi dan keterkelolaan.
4. Ganti kewenangan, naikkan `version`, tulis histori dan outbox.

**Alur alternatif:** —  
**Alur pengecualian:** Maker sendiri → `ERR-ACR-002`; signer adalah subjek → `ERR-ACR-003`; sudah diputuskan → `ERR-ACR-004`; digest berbeda → `ERR-ACR-005`; kedaluwarsa → `ERR-ACR-006`; versi berubah → `ERR-ACR-007`; AAL1 → `ERR-ACR-009`; keterkelolaan hilang → `ERR-AZ-006`.  
**Pascakondisi:** Hak baru dan pencabutan langsung berlaku pada pemeriksaan berikutnya.

### FR-CHG-004: Menolak Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Corporate SysAdmin; Bank Administrator (signer)  
**Deskripsi:** Signer menolak dengan alasan.  
**Aturan bisnis:** BR-AZ-001, BR-AZ-002, BR-AZ-016 · **User story:** US-AZ-014  
**Prasyarat:** Sama dengan FR-CHG-003.  
**Alur utama:**
1. Signer mengisi alasan.
2. Status menjadi `REJECTED` dan maker diberi tahu.

**Alur alternatif:** —  
**Alur pengecualian:** Tanpa alasan → `ERR-REQUEST-003`.  
**Pascakondisi:** Kewenangan yang berlaku tidak berubah.

### FR-CHG-005: Membatalkan Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Maker pengaju  
**Deskripsi:** Maker menarik pengajuannya sendiri.  
**Aturan bisnis:** BR-AZ-006 · **User story:** US-AZ-014  
**Prasyarat:** Pengajuan masih `PENDING`.  
**Alur utama:**
1. Maker memilih batalkan.
2. Status menjadi `CANCELLED`.

**Alur alternatif:** —  
**Alur pengecualian:** Bukan maker → `ERR-ACR-001`; bukan `PENDING` → `ERR-ACR-004`.  
**Pascakondisi:** Subjek dapat diajukan lagi.

### FR-CHG-006: Kedaluwarsa dan Usang
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Scheduler, sistem  
**Deskripsi:** Pengajuan yang terlalu lama atau tidak lagi sesuai tidak dapat disetujui.  
**Aturan bisnis:** BR-AZ-006 · **User story:** US-AZ-014  
**Prasyarat:** Pengajuan `PENDING`.  
**Alur utama:**
1. Yang melewati 7 hari menjadi `EXPIRED`.
2. Kewenangan subjek berubah atau identitasnya dinonaktifkan → `STALE`.

**Alur alternatif:** Masa berlaku tetap diperiksa saat persetujuan.  
**Alur pengecualian:** —  
**Pascakondisi:** Maker membuat pengajuan baru bila masih diperlukan.

## 8.6 Keputusan Izin

### FR-DEC-001: Memeriksa Izin
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Identity, Corporate, Workflow  
**Deskripsi:** Menjawab apakah satu pengguna boleh melakukan satu aksi pada satu korporasi atau realm bank [C].  
**Aturan bisnis:** BR-AZ-007, BR-AZ-011, BR-AZ-015 · **User story:** US-AZ-011  
**Prasyarat:** Pemanggil terdaftar untuk RPC ini.  
**Alur utama:**
1. Terima `identity_id`, `action`, `corporate_id`, dan `attributes`.
2. Pastikan pengguna dan korporasinya aktif.
3. Cari izin di seluruh perannya dan periksa cakupan.
4. Kembalikan izinkan atau tolak beserta kode alasan.

**Alur alternatif:** Ditolak bukan galat: RPC tetap sukses dengan `allowed = false`. Atribut yang tidak dikenal diabaikan dan dicatat.  
**Alur pengecualian:** Pengguna atau izin tidak dikenal → ditolak dengan `UNKNOWN_IDENTITY` atau `UNKNOWN_PERMISSION`.  
**Pascakondisi:** Keputusan mencerminkan data yang sudah di-commit.

### FR-DEC-002: Memeriksa Izin Massal
**Prioritas:** Should · **Tahap:** MVP · **Aktor:** Workflow Module  
**Deskripsi:** Menjawab satu aksi untuk banyak pengguna, dipakai Workflow untuk peringatan `PERMISSION_MISSING`.  
**Aturan bisnis:** BR-AZ-011 · **User story:** US-AZ-011  
**Prasyarat:** Paling banyak 200 pengguna per panggilan [P].  
**Alur utama:**
1. Terima daftar pengguna.
2. Terapkan aturan FR-DEC-001 pada masing-masing.

**Alur alternatif:** —  
**Alur pengecualian:** Melebihi batas → `ERR-REQUEST-003`.  
**Pascakondisi:** Hasil hanya untuk peringatan, bukan dasar menjalankan transaksi.

### FR-DEC-003: Memeriksa Kewenangan Transaksi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Transaction Module  
**Deskripsi:** Menjawab izin, limit, dan akses rekening untuk satu aksi transaksi dalam satu panggilan.  
**Aturan bisnis:** BR-AZ-007, BR-AZ-009, BR-AZ-010, BR-AZ-018 · **User story:** US-AZ-012  
**Prasyarat:** Pemanggil terdaftar untuk RPC ini.  
**Alur utama:**
1. Periksa izin seperti FR-DEC-001.
2. Periksa akses `TRANSACT` atas rekening sumber.
3. Untuk Maker dan Signer, ambil limit menurut tipe transaksi dan mata uang.
4. Kembalikan keputusan, limit, dan `authority_version`.

**Alur alternatif:** Limit berlaku untuk aksi Maker dan Signer. Aksi Checker tidak memakai limit [C], BR-AZ-018.  
**Alur pengecualian:** Ditolak dengan alasan `NO_PERMISSION`, `NO_LIMIT`, `NO_ACCOUNT_ACCESS`, atau `IDENTITY_NOT_ACTIVE`.  
**Pascakondisi:** Transaction membandingkan nominal dengan limit pengguna dan limit korporasi, lalu memeriksa penugasan di Workflow.

### FR-DEC-004: Menyediakan Nama Peran untuk Token
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Authentication Module  
**Deskripsi:** Memberi Authentication daftar nama peran untuk klaim `roles`.  
**Aturan bisnis:** BR-AZ-015 · **User story:** US-AZ-013  
**Prasyarat:** Pemanggil terdaftar untuk RPC ini.  
**Alur utama:**
1. Authentication memanggil `GetRoles` saat menerbitkan atau memperbarui token.
2. Authority mengembalikan nama peran.

**Alur alternatif:** Pengguna tanpa kewenangan atau API client → daftar kosong.  
**Alur pengecualian:** —  
**Pascakondisi:** Klaim hanya dipakai untuk penyaringan awal, bukan keputusan [C].

## 8.7 Audit

### FR-AUD-001: Histori Kewenangan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Admin yang berwenang  
**Deskripsi:** Mencatat setiap perubahan beserta penyebab, maker, signer, serta keadaan sebelum dan sesudah.  
**Aturan bisnis:** BR-AZ-011, BR-AZ-016 · **User story:** US-AZ-015  
**Prasyarat:** Izin baca untuk lingkup subjek.  
**Alur utama:**
1. Admin membuka histori seorang pengguna.
2. Sistem menampilkan catatan terbaru lebih dulu.

**Alur alternatif:** Perubahan otomatis tampil dengan penyebabnya, misalnya `IDENTITY_DEACTIVATED`.  
**Alur pengecualian:** Di luar lingkup → `ERR-AZ-001`.  
**Pascakondisi:** Kewenangan seseorang pada waktu tertentu dapat direkonstruksi.

## 8.8 Aturan Bisnis

| ID | Aturan | Status |
|---|---|---|
| BR-AZ-001 | Setiap perubahan oleh manusia diajukan satu maker dan disetujui satu signer yang berbeda; tidak dapat dikonfigurasi | [C] |
| BR-AZ-002 | Subjek tidak boleh menjadi maker atau signer atas kewenangannya sendiri | [C] |
| BR-AZ-003 | Peran hanya dapat diberikan kepada tipe principal yang sesuai; `CORPORATE_ADMIN` tidak dapat menerima izin transaksi, limit, atau rekening | [C] |
| BR-AZ-004 | Lingkup `COVERED` memiliki sedikitnya satu pemegang fungsi maker dan satu pemegang fungsi signer, yaitu dua orang aktif yang berbeda | [P] |
| BR-AZ-005 | Pengajuan tidak boleh mengubah lingkup `COVERED` menjadi tidak `COVERED` | [P] |
| BR-AZ-006 | Satu subjek memiliki paling banyak satu pengajuan `PENDING` | [P] |
| BR-AZ-007 | Pengguna yang tersuspensi, nonaktif, atau korporasinya tidak aktif selalu ditolak | [P] |
| BR-AZ-008 | Penonaktifan identitas, penutupan korporasi, dan pencabutan rekening mencabut kewenangan terkait tanpa pengajuan | [C] |
| BR-AZ-009 | Limit pengguna dan limit korporasi berlaku bersamaan; batas yang efektif adalah yang terkecil | [P] |
| BR-AZ-010 | Tanpa limit atau tanpa akses rekening berarti ditolak, bukan tanpa batas | [P] |
| BR-AZ-011 | Admin korporasi hanya melihat dan mengubah pengguna korporasinya; korporasi diambil dari token | [C] |
| BR-AZ-012 | Peran awal hanya dapat ditetapkan satu kali per korporasi dan hanya oleh Corporate | [P] |
| BR-AZ-013 | Bank-assisted wajib memiliki nomor surat, dan maker serta signernya Bank Administrator | [P] |
| BR-AZ-014 | Bootstrap hanya berjalan bila realm bank tidak `COVERED` | [P] |
| BR-AZ-015 | Keputusan memakai data Authority, bukan klaim `roles` di token | [C] |
| BR-AZ-016 | Persetujuan dan penolakan memerlukan AAL2 | [P] |
| BR-AZ-017 | Satu orang tidak boleh memegang peran maker dan signer administratif sekaligus, baik di korporasi maupun di realm bank | [C] |
| BR-AZ-018 | Limit pengguna berlaku untuk Maker dan Signer transaksi, tidak untuk Checker | [C] |
| BR-AZ-019 | Limit harian dihitung gabungan dari semua rekening, per tipe transaksi dan mata uang | [C] |

## 8.9 Kombinasi Peran

| Kombinasi | Boleh? | Alasan |
|---|---|---|
| `corporate_admin` + `corporate_sysadmin` | Tidak [C] | BR-AZ-017; maker dan signer administratif adalah orang yang berbeda |
| `bank_maker` + `bank_signer` | Tidak [C] | BR-AZ-017 |
| `corporate_*` + `payment_*` | Tidak [C] | Tipe principal berbeda; orangnya memerlukan dua identitas |
| `payment_maker` + `payment_signer` | Ya, sebagai izin | Workflow melarang keduanya pada transaksi yang sama [C] |
| `payment_checker` + `payment_signer` | Ya [C] | Diizinkan PRD Workflow |
| `payment_maker` + `payment_checker` | Ya, sebagai izin | Maker ≠ Checker ditegakkan Workflow dan Transaction [C] |
| `bank_*` + `corporate_*` | Tidak | Realm berbeda |

---

# 9. User Story & Kriteria Penerimaan

Seluruh user story berada di bounded context Authority.

## US-AZ-001 — Memberi Kewenangan Pengguna Baru
**Sebagai** Corporate Admin, **saya ingin** menetapkan peran, limit, dan rekening untuk pengguna baru sekaligus, **agar** ia dapat bekerja sesuai tugasnya.

**Deskripsi:** Pengguna sudah dibuat di Identity dan belum memiliki kewenangan.  
**Kebutuhan:** FR-ROL-001, FR-ASG-001, FR-CHG-001  
**Aturan bisnis:** BR-AZ-001, BR-AZ-002, BR-AZ-003, BR-AZ-011, BR-AZ-017  
**Dependency:** Identity (`IdentityCreated`)

**Kriteria Penerimaan:**
- **Given** Budi bertipe `CORPORATE_USER` tanpa kewenangan, **When** saya mengajukan `payment_maker` dengan limit Rp500 juta per transaksi, **Then** pengajuan `PENDING` dan Budi belum dapat membuat transaksi.
- **Given** Budi hanya memiliki `payment_maker`, **When** saya mengajukan keadaan dengan `payment_checker` saja, **Then** perbedaan menampilkan satu peran ditambah dan satu dicabut.

**Skenario negatif:**
- Memberi `payment_maker` kepada admin → `ERR-AZ-002`.
- Memberi `corporate_admin` dan `corporate_sysadmin` kepada satu orang → `ERR-AZ-011`.
- Pengguna korporasi lain → `ERR-AZ-001`.
- Mengajukan untuk diri sendiri → `ERR-ACR-003`.

## US-AZ-002 — Memeriksa dan Menyetujui
**Sebagai** Corporate SysAdmin, **saya ingin** melihat perubahan izin sebelum menyetujui, **agar** tidak ada hak berlebih yang lolos.

**Deskripsi:** Signer melihat akibat perubahan, bukan hanya nama peran.  
**Kebutuhan:** FR-CHG-002, FR-CHG-003  
**Aturan bisnis:** BR-AZ-001, BR-AZ-002, BR-AZ-016  
**Dependency:** Authentication (AAL)

**Kriteria Penerimaan:**
- **Given** pengajuan menaikkan limit, **When** saya membukanya, **Then** nilai lama, nilai baru, dan peringatan `LIMIT_RAISED` tampil.
- **Given** saya memegang AAL2 dan bukan maker maupun subjek, **When** saya menyetujui, **Then** kewenangan berlaku pada pemeriksaan berikutnya.

**Skenario negatif:**
- Saya maker pengajuan itu → `ERR-ACR-002`.
- Saya subjeknya → `ERR-ACR-003`.
- Kewenangan subjek berubah sejak diajukan → `ERR-ACR-007`.

## US-AZ-003 — Mencabut Kewenangan
**Sebagai** Corporate Admin, **saya ingin** mencabut hak seseorang yang berpindah tugas, **agar** hak lamanya tidak dapat dipakai.

**Deskripsi:** Identitas tetap aktif; hanya kewenangannya yang berubah.  
**Kebutuhan:** FR-ASG-001, FR-ASG-006  
**Aturan bisnis:** BR-AZ-004, BR-AZ-005, BR-AZ-015  
**Dependency:** —

**Kriteria Penerimaan:**
- **Given** pencabutan `corporate_sysadmin` milik Sari disetujui, **When** Sari mencoba menandatangani dengan token lama, **Then** `CheckPermission` menjawab tolak.
- **Given** Sari adalah satu-satunya signer, **When** pencabutannya diajukan, **Then** sistem mengembalikan `ERR-AZ-006`.
- **Given** Sari adalah satu-satunya signer, **When** Identity memanggil `CheckAdminRemoval` untuk menonaktifkannya, **Then** jawabannya `LAST_SIGNER` dan penonaktifan ditolak.

**Skenario negatif:**
- Mengajukan keadaan yang sama → `ERR-AZ-008`.

## US-AZ-004 — Menerima Peran Awal
**Sebagai** Corporate Module, **saya ingin** menetapkan peran admin awal saat onboarding, **agar** korporasi baru langsung dapat mengelola dirinya.

**Deskripsi:** Dipanggil worker onboarding setelah Identity membuat admin.  
**Kebutuhan:** FR-ASG-002  
**Aturan bisnis:** BR-AZ-003, BR-AZ-004, BR-AZ-012  
**Dependency:** Corporate, Identity

**Kriteria Penerimaan:**
- **Given** kedua admin sudah diterima lewat `IdentityCreated`, **When** `AssignInitialRoles` dipanggil, **Then** kedua peran diterapkan sekaligus dan korporasi menjadi `COVERED`.
- **Given** panggilan yang sama diulang, **When** isinya identik, **Then** hasil sukses yang sama dikembalikan tanpa perubahan.

**Skenario negatif:**
- Peran `bank_maker` disisipkan → `ERR-AZ-002`.
- Onboarding kedua untuk korporasi yang sama → `ERR-AZ-009`.
- Identitas belum dikenal → `ERR-AZ-010` dan pemanggil mengulang.

## US-AZ-005 — Bantuan untuk Korporasi Tanpa Signer
**Sebagai** Bank Administrator, **saya ingin** mengubah kewenangan admin korporasi atas surat resmi, **agar** korporasi yang kehilangan signer dapat beroperasi lagi.

**Deskripsi:** Dikerjakan dua Bank Administrator.  
**Kebutuhan:** FR-ASG-003, FR-ASG-006  
**Aturan bisnis:** BR-AZ-001, BR-AZ-013, BR-AZ-017  
**Dependency:** Notification

**Kriteria Penerimaan:**
- **Given** korporasi `AT_RISK` karena satu-satunya signer keluar, dan admin baru sudah dibuat di Identity, **When** maker dan signer bank memberi `corporate_sysadmin` kepada admin baru itu, **Then** status kembali `COVERED` dan admin korporasi diberi tahu.

**Skenario negatif:**
- Tanpa nomor surat → `ERR-ACR-011`.
- Menambahkan `corporate_sysadmin` kepada maker yang tersisa tanpa mencabut `corporate_admin` → `ERR-AZ-011`.

## US-AZ-006 — Menyiapkan Admin Bank Pertama
**Sebagai** Petugas operasional, **saya ingin** memberi peran kepada dua admin bank hasil break-glass, **agar** platform dapat mulai dipakai.

**Deskripsi:** Tidak tersedia lewat API.  
**Kebutuhan:** FR-ASG-004  
**Aturan bisnis:** BR-AZ-014, BR-AZ-017  
**Dependency:** Identity (FR-BANK-004)

**Kriteria Penerimaan:**
- **Given** realm bank belum memiliki pemegang peran, **When** perintah dijalankan dengan nomor persetujuan tertulis, **Then** satu admin mendapat `bank_maker`, yang lain `bank_signer`, dan alert terkirim.

**Skenario negatif:**
- Realm bank sudah `COVERED` → perintah menolak.

## US-AZ-007 — Hak Hilang saat Karyawan Keluar
**Sebagai** Petugas kepatuhan, **saya ingin** kewenangan hilang otomatis saat identitas dinonaktifkan, **agar** tidak ada hak yang tertinggal.

**Deskripsi:** Dipicu event Identity dan Corporate.  
**Kebutuhan:** FR-ASG-005  
**Aturan bisnis:** BR-AZ-007, BR-AZ-008  
**Dependency:** Identity, Corporate

**Kriteria Penerimaan:**
- **Given** identitas Budi dinonaktifkan, **When** event diterima, **Then** seluruh kewenangannya dicabut dan pengajuan terbukanya menjadi `STALE`.
- **Given** identitas Budi hanya disuspensi, **When** ia direaktivasi, **Then** kewenangan lamanya berlaku lagi tanpa pengajuan baru.

**Skenario negatif:**
- Event yang sama diterima dua kali → tidak ada perubahan kedua.

## US-AZ-008 — Diberi Tahu saat Korporasi Tidak Dapat Dikelola
**Sebagai** Bank Administrator, **saya ingin** mengetahui korporasi yang kehilangan maker atau signer, **agar** bank dapat membantu sebelum mereka terhambat.

**Deskripsi:** Kehilangan ini terjadi karena event yang tidak dapat ditolak Authority.  
**Kebutuhan:** FR-ASG-006  
**Aturan bisnis:** BR-AZ-004  
**Dependency:** Notification

**Kriteria Penerimaan:**
- **Given** satu-satunya signer korporasi disuspensi, **When** event diterima, **Then** status menjadi `AT_RISK` dan bank serta admin yang tersisa diberi tahu.

**Skenario negatif:**
- Status tidak berubah → tidak ada pemberitahuan berulang.

## US-AZ-009 — Menetapkan Limit per Orang
**Sebagai** Corporate Admin, **saya ingin** membatasi nominal yang dapat dikerjakan setiap orang, **agar** kesalahan satu orang tidak berdampak besar.

**Deskripsi:** Limit ditetapkan per tipe transaksi dan mata uang.  
**Kebutuhan:** FR-LIM-001  
**Aturan bisnis:** BR-AZ-003, BR-AZ-009, BR-AZ-010, BR-AZ-019  
**Dependency:** Transaction, Corporate

**Kriteria Penerimaan:**
- **Given** limit Budi Rp500 juta dan limit korporasi Rp1 miliar, **When** Budi membuat transaksi Rp600 juta, **Then** Transaction menolaknya berdasarkan limit Budi.
- **Given** limit harian Budi Rp2 miliar dan ia sudah mengirim Rp1,5 miliar dari rekening A, **When** Budi mengirim Rp600 juta dari rekening B, **Then** Transaction menolaknya karena pemakaian semua rekening digabung.

**Skenario negatif:**
- Limit per transaksi di atas limit harian → `ERR-AZ-004`.
- Memberi limit kepada admin → `ERR-AZ-003`.

## US-AZ-010 — Mengatur Akses Rekening
**Sebagai** Corporate Admin, **saya ingin** menentukan rekening yang boleh dipakai setiap orang, **agar** rekening sensitif hanya dijangkau orang tertentu.

**Deskripsi:** Tersedia setelah Account Management ada.  
**Kebutuhan:** FR-ACC-001, FR-ACC-002  
**Aturan bisnis:** BR-AZ-008, BR-AZ-010  
**Dependency:** Account Management, Transaction

**Kriteria Penerimaan:**
- **Given** Budi memiliki `VIEW` atas rekening gaji, **When** Budi mencoba bertransaksi dari rekening itu, **Then** ditolak dengan `NO_ACCOUNT_ACCESS`.
- **Given** rekening dicabut di Account Management, **When** event diterima, **Then** tidak ada pengguna yang masih memiliki kewenangan atasnya.

**Skenario negatif:**
- Rekening milik korporasi lain → `ERR-AZ-005`.

## US-AZ-011 — Memeriksa Izin sebelum Aksi
**Sebagai** Modul pemanggil (Identity, Corporate, Workflow), **saya ingin** mendapat jawaban izin terbaru, **agar** aksi hanya dijalankan orang yang berhak.

**Deskripsi:** Pemanggil menolak aksi bila Authority tidak menjawab.  
**Kebutuhan:** FR-DEC-001, FR-DEC-002  
**Aturan bisnis:** BR-AZ-007, BR-AZ-011, BR-AZ-015  
**Dependency:** —

**Kriteria Penerimaan:**
- **Given** Sari memegang `corporate_sysadmin` di korporasi A, **When** izin `identity.request.sign` diperiksa untuk korporasi A, **Then** jawabannya izinkan.
- **Given** pemeriksaan yang sama untuk korporasi B, **When** dipanggil, **Then** jawabannya tolak dengan `OUT_OF_SCOPE`.

**Skenario negatif:**
- Nama izin salah ketik → ditolak dengan `UNKNOWN_PERMISSION` dan dicatat.

## US-AZ-012 — Memeriksa Kewenangan Transaksi
**Sebagai** Transaction Module, **saya ingin** mendapat izin, limit, dan akses rekening dalam satu jawaban, **agar** pemeriksaan konsisten dan cepat.

**Deskripsi:** Dipanggil saat membuat, memeriksa, dan menandatangani transaksi.  
**Kebutuhan:** FR-DEC-003  
**Aturan bisnis:** BR-AZ-009, BR-AZ-010, BR-AZ-018  
**Dependency:** Transaction, Workflow

**Kriteria Penerimaan:**
- **Given** pengguna memenuhi ketiganya, **When** `CheckTransactionAuthority` dipanggil, **Then** jawabannya izinkan beserta limit dan `authority_version`.
- **Given** Checker tidak memiliki limit, **When** aksi pemeriksaan ditanyakan, **Then** jawabannya izinkan bila izin dan akses rekening terpenuhi.

**Skenario negatif:**
- Limit Maker atau Signer untuk mata uang itu tidak ada → ditolak dengan `NO_LIMIT`.

## US-AZ-013 — Memuat Peran di Token
**Sebagai** Authentication Module, **saya ingin** mengambil nama peran saat menerbitkan token, **agar** gateway dapat menyaring akses awal.

**Deskripsi:** Nama peran saja, tanpa rincian izin.  
**Kebutuhan:** FR-DEC-004  
**Aturan bisnis:** BR-AZ-015  
**Dependency:** Authentication

**Kriteria Penerimaan:**
- **Given** pengguna memegang `payment_maker`, **When** token diterbitkan, **Then** klaim `roles` berisi `payment_maker`.

**Skenario negatif:**
- Authority tidak tersedia → token diterbitkan dengan `roles` kosong.

## US-AZ-014 — Menolak dan Membatalkan
**Sebagai** Corporate SysAdmin / Corporate Admin, **saya ingin** menolak usulan yang keliru, atau menarik usulan saya sendiri, **agar** hak yang salah tidak pernah berlaku.

**Deskripsi:** Berlaku juga untuk pengajuan bank.  
**Kebutuhan:** FR-CHG-004, FR-CHG-005, FR-CHG-006  
**Aturan bisnis:** BR-AZ-001, BR-AZ-006  
**Dependency:** Notification

**Kriteria Penerimaan:**
- **Given** pengajuan `PENDING`, **When** signer menolak dengan alasan, **Then** status `REJECTED` dan kewenangan tidak berubah.
- **Given** pengajuan berumur lebih dari 7 hari, **When** signer mencoba menyetujui, **Then** sistem mengembalikan `ERR-ACR-006`.

**Skenario negatif:**
- Orang lain membatalkan → `ERR-ACR-001`.

## US-AZ-015 — Melihat Kewenangan dan Historinya
**Sebagai** Corporate Admin / Corporate User, **saya ingin** melihat kewenangan yang berlaku dan riwayatnya, **agar** saya dapat menjelaskan siapa boleh melakukan apa dan sejak kapan.

**Deskripsi:** Pengguna biasa hanya melihat miliknya; admin melihat korporasinya.  
**Kebutuhan:** FR-ROL-002, FR-ROL-003, FR-AUD-001  
**Aturan bisnis:** BR-AZ-011  
**Dependency:** Identity (nama pengguna, lewat BFF)

**Kriteria Penerimaan:**
- **Given** kewenangan Budi berubah tiga kali, **When** admin membuka histori, **Then** ketiganya tampil dengan maker, signer, dan perbedaannya.
- **Given** saya pengguna biasa, **When** saya membuka kewenangan saya, **Then** peran, limit, dan rekening saya tampil.

**Skenario negatif:**
- Pengguna biasa membuka milik orang lain → `ERR-ACR-008`.

## 9.1 Keterlacakan

| Kebutuhan | Prioritas | User story | Aturan bisnis |
|---|---|---|---|
| FR-ROL-001 | Must | US-AZ-001 | BR-AZ-003, BR-AZ-015 |
| FR-ROL-002 | Must | US-AZ-015 | BR-AZ-011 |
| FR-ROL-003 | Must | US-AZ-015 | BR-AZ-011 |
| FR-ASG-001 | Must | US-AZ-001, US-AZ-003 | BR-AZ-001, BR-AZ-002, BR-AZ-003, BR-AZ-004, BR-AZ-017 |
| FR-ASG-002 | Must | US-AZ-004 | BR-AZ-003, BR-AZ-004, BR-AZ-012, BR-AZ-017 |
| FR-ASG-003 | Must | US-AZ-005 | BR-AZ-001, BR-AZ-002, BR-AZ-013 |
| FR-ASG-004 | Must | US-AZ-006 | BR-AZ-004, BR-AZ-014, BR-AZ-017 |
| FR-ASG-005 | Must | US-AZ-007 | BR-AZ-007, BR-AZ-008 |
| FR-ASG-006 | Must | US-AZ-003, US-AZ-005, US-AZ-008 | BR-AZ-004, BR-AZ-005 |
| FR-LIM-001 | Must | US-AZ-009 | BR-AZ-003, BR-AZ-009, BR-AZ-010, BR-AZ-018, BR-AZ-019 |
| FR-ACC-001 | Should | US-AZ-010 | BR-AZ-003, BR-AZ-010 |
| FR-ACC-002 | Should | US-AZ-010 | BR-AZ-008 |
| FR-CHG-001 | Must | US-AZ-001 | BR-AZ-001, BR-AZ-002, BR-AZ-006 |
| FR-CHG-002 | Must | US-AZ-002 | BR-AZ-011 |
| FR-CHG-003 | Must | US-AZ-002 | BR-AZ-001, BR-AZ-002, BR-AZ-004, BR-AZ-016 |
| FR-CHG-004 | Must | US-AZ-014 | BR-AZ-001, BR-AZ-002, BR-AZ-016 |
| FR-CHG-005 | Must | US-AZ-014 | BR-AZ-006 |
| FR-CHG-006 | Must | US-AZ-014 | BR-AZ-006 |
| FR-DEC-001 | Must | US-AZ-011 | BR-AZ-007, BR-AZ-011, BR-AZ-015 |
| FR-DEC-002 | Should | US-AZ-011 | BR-AZ-011 |
| FR-DEC-003 | Must | US-AZ-012 | BR-AZ-007, BR-AZ-009, BR-AZ-010, BR-AZ-018 |
| FR-DEC-004 | Must | US-AZ-013 | BR-AZ-015 |
| FR-AUD-001 | Must | US-AZ-015 | BR-AZ-011, BR-AZ-016 |

---

# 10. Arsitektur

Gaya arsitektur, teknologi, struktur direktori, dan jaringan mengikuti §2, §3, dan §5 Konvensi Platform. Bagian ini hanya memuat hal yang khusus Authority.

## 10.1 System Context Diagram

```mermaid
flowchart LR
    CA(["Corporate Admin / SysAdmin"])
    BA(["Bank Administrator"])
    CU(["Corporate User"])
    AZ["Authority Service"]
    ASK["Modul yang bertanya<br/>Identity, Corporate, Workflow, Transaction, Authentication"]
    SRC["Sumber event<br/>Identity, Corporate, Account Management"]
    SUP["Notification, Audit"]
    CA -->|"kelola kewenangan"| AZ
    BA -->|"kelola admin, bantu korporasi"| AZ
    CU -->|"lihat kewenangan sendiri"| AZ
    ASK -->|"bolehkah?"| AZ
    SRC -->|event| AZ
    AZ -->|event| SUP
```

## 10.2 Container Diagram

```mermaid
flowchart TB
    CPB["Corporate Portal BFF<br/>(Next.js)"]
    BPB["Bank Administration Portal BFF<br/>(Laravel)"]
    KG["Kong"]
    subgraph AUTHZ["Authority Service"]
        API["Authority Service (Go)<br/>REST + gRPC + consumer + scheduler"]
        DB[("PostgreSQL<br/>authority")]
    end
    RD[("Redis")]
    KF{{"Kafka"}}
    CALL["Service pemanggil"]
    CPB --> KG
    BPB --> KG
    KG -->|REST| API
    CALL -->|gRPC| API
    API --> DB
    API -->|"katalog respons"| RD
    API -->|outbox relay| KF
    KF -->|"event identitas, korporasi, rekening"| API
```

Tidak ada komponen infrastruktur baru. Policy engine terpisah tidak dipakai karena aturannya masih berupa pencarian peran dan cakupan.

## 10.3 Component Diagram

```mermaid
flowchart TB
    subgraph D["delivery"]
        H["REST handler"]
        G["gRPC handler"]
        E["event consumer"]
        S["scheduler, bootstrap command"]
    end
    subgraph U["usecase"]
        U1["pengajuan dan keputusan"]
        U2["pemeriksaan izin"]
        U3["sinkronisasi dan pencabutan"]
        U4["peran awal dan bootstrap"]
    end
    subgraph M["domain"]
        M1["UserAuthority, Role"]
        M2["AuthorityChangeRequest"]
        M3["PermissionEvaluator, CoveragePolicy"]
    end
    subgraph R["repository"]
        R1["postgres"]
        R2["outbox, inbox"]
    end
    H --> U1
    G --> U2
    G --> U4
    E --> U3
    S --> U1
    S --> U4
    U1 --> M2
    U1 --> M1
    U1 --> M3
    U2 --> M3
    U3 --> M1
    U4 --> M1
    U1 --> R1
    U2 --> R1
    U3 --> R1
    U4 --> R1
    U1 --> R2
    U3 --> R2
```

## 10.4 Service Dependency Diagram

```mermaid
flowchart LR
    ID["Identity"] -->|"CheckPermission, CheckAdminRemoval"| AZ["Authority"]
    CO["Corporate"] -->|"CheckPermission, AssignInitialRoles"| AZ
    WF["Workflow"] -->|"CheckPermission, CheckPermissions"| AZ
    TX["Transaction"] -->|CheckTransactionAuthority| AZ
    AU["Authentication"] -->|"GetRoles, CheckPermission"| AZ
```

Authority berada di ujung rantai: ia dipanggil banyak service, tetapi tidak memanggil siapa pun secara sinkron. Data dari modul lain diterima lewat event dan disimpan sebagai proyeksi minimum.

## 10.5 Konsistensi, Kegagalan, dan Idempotensi

| Kebutuhan | Pendekatan |
|---|---|
| Keputusan izin | Dibaca langsung dari PostgreSQL primer; replika dan cache tidak dipakai agar pencabutan berlaku seketika |
| Persetujuan dan perubahan | Satu transaksi basis data |
| Dua persetujuan bersamaan | Baris lingkup dikunci sebelum keterkelolaan dihitung |
| Status pengguna dan korporasi | Eventual consistency lewat event. Selama jeda, sesi pengguna yang disuspensi tetap dicabut Authentication |
| Event berulang atau terlambat | Inbox untuk `event_id`; versi atau waktu sumber hanya maju |
| Pencabutan satu rekening untuk banyak pengguna | Rekening ditandai tidak aktif lebih dulu, lalu dibersihkan per kelompok |
| `AssignInitialRoles` diulang | Kunci idempotensi `onboarding_id` dan digest isi |
| Authority tidak tersedia | Pemanggil menolak aksi; login tetap berjalan (§6.2) |

---

# 11. Desain REST API dan Kontrak Internal

Kontrak respons mengikuti §7 Konvensi Platform: galat bisnis memakai HTTP 200 dan seluruh skalar bertipe string. Kecuali disebutkan lain, aturan berikut berlaku untuk semua endpoint:

- **Header:** `Authorization: Bearer <token>` ke Kong; service menerima `X-Authenticated-User`. `Content-Type: application/json` untuk body.
- **Status HTTP:** 200 untuk sukses dan galat bisnis; 401 bila konteks pengguna tidak sah; 429 dan 5xx sesuai Konvensi Platform.
- **Galat umum:** `ERR-ACR-008` dan `ERR-REQUEST-*` tidak diulang di tabel.

## 11.1 Peran, Izin, dan Kode Galat

Nama izin mengikuti PRD modul pemiliknya. Izin `transaction.payment.*` adalah usulan sampai PRD Transaction ada (A-02). Izin `license.*` berasal dari PRD Product License. Izin `auth.*` berasal dari PRD Autentikasi; maker dan signer bank sama-sama memegang izin tindakan keamanan akun agar admin yang terkunci dapat dibuka rekannya.

| Peran | Tipe principal | Fungsi admin | Izin | Cakupan |
|---|---|---|---|---|
| `bank_viewer` | `BANK_ADMINISTRATOR` | — | `identity.admin.read`, `corporate.admin.read`, `authority.admin.read`, `workflow.definition.read`, `license.admin.read`, `auth.admin.read` | `BANK`, `ANY_CORPORATE` |
| `bank_maker` | `BANK_ADMINISTRATOR` | `MAKER` | Izin `bank_viewer` ditambah `identity.request.submit`, `corporate.change.submit`, `authority.change.submit`, `workflow.definition.submit`, `license.change.submit`, `auth.session.revoke`, `auth.password.force_change`, `auth.account.unlock` | `BANK`, `ANY_CORPORATE` |
| `bank_signer` | `BANK_ADMINISTRATOR` | `SIGNER` | Izin `bank_viewer` ditambah `identity.request.sign`, `corporate.change.approve`, `authority.change.approve`, `workflow.definition.approve`, `license.change.approve`, `auth.session.revoke`, `auth.password.force_change`, `auth.account.unlock` | `BANK`, `ANY_CORPORATE` |
| `bank_pii_viewer` | `BANK_ADMINISTRATOR` | — | `identity.pii.reveal` | `BANK`, `ANY_CORPORATE` |
| `corporate_admin` | `CORPORATE_ADMIN` | `MAKER` | `corporate.profile.read`, `license.corporate.read`, `identity.request.submit`, `authority.user.read`, `authority.change.submit`, `workflow.definition.read`, `workflow.config.read`, `workflow.config.manage`, `workflow.config.submit`, `auth.client_secret.issue` | `OWN_CORPORATE` |
| `corporate_sysadmin` | `CORPORATE_ADMIN` | `SIGNER` | `corporate.profile.read`, `license.corporate.read`, `identity.request.sign`, `authority.user.read`, `authority.change.approve`, `workflow.definition.read`, `workflow.config.read`, `workflow.config.approve`, `auth.client_secret.issue` | `OWN_CORPORATE` |
| `payment_viewer` | `CORPORATE_USER` | — | `transaction.payment.read` | `OWN_CORPORATE` |
| `payment_maker` | `CORPORATE_USER` | — | `transaction.payment.read`, `transaction.payment.create` | `OWN_CORPORATE` |
| `payment_checker` | `CORPORATE_USER` | — | `transaction.payment.read`, `transaction.payment.check` | `OWN_CORPORATE` |
| `payment_signer` | `CORPORATE_USER` | — | `transaction.payment.read`, `transaction.payment.sign` | `OWN_CORPORATE` |

`identity.pii.reveal` dipisahkan ke peran tersendiri agar maker dan signer bank tidak otomatis dapat membuka nomor identitas [P].

| Kode | Arti |
|---|---|
| `ERR-AZ-001` | Pengguna tidak ditemukan atau di luar lingkup pemanggil |
| `ERR-AZ-002` | Peran tidak ada atau tidak cocok dengan tipe principal |
| `ERR-AZ-003` | Limit dan rekening hanya untuk `CORPORATE_USER` |
| `ERR-AZ-004` | Limit tidak valid |
| `ERR-AZ-005` | Rekening tidak dikenal, tidak aktif, atau milik korporasi lain |
| `ERR-AZ-006` | Perubahan menghilangkan maker atau signer yang diperlukan |
| `ERR-AZ-007` | Pengguna sudah dinonaktifkan |
| `ERR-AZ-008` | Tidak ada perbedaan dengan kewenangan yang berlaku |
| `ERR-AZ-009` | Peran awal korporasi ini sudah pernah ditetapkan |
| `ERR-AZ-010` | Identitas belum diterima (`IDENTITY_NOT_PROJECTED`); coba lagi |
| `ERR-AZ-011` | Satu pengguna tidak boleh memegang peran maker dan signer administratif sekaligus |
| `ERR-ACR-001` | Pengajuan tidak ditemukan atau di luar lingkup pemanggil |
| `ERR-ACR-002` | Maker tidak dapat memutuskan pengajuannya sendiri |
| `ERR-ACR-003` | Subjek tidak dapat menjadi maker atau signer |
| `ERR-ACR-004` | Pengajuan tidak lagi `PENDING` |
| `ERR-ACR-005` | Digest tidak cocok dengan isi pengajuan |
| `ERR-ACR-006` | Pengajuan kedaluwarsa |
| `ERR-ACR-007` | Pengajuan usang karena kewenangan subjek berubah |
| `ERR-ACR-008` | Tidak berwenang |
| `ERR-ACR-009` | Diperlukan MFA (AAL2) |
| `ERR-ACR-010` | Subjek masih memiliki pengajuan `PENDING` |
| `ERR-ACR-011` | Bank-assisted memerlukan nomor surat |

## 11.2 API Corporate Portal

Seluruh path berawalan `/api/v1/authority`. Korporasi diambil dari token.

| ID | Method dan path | Tujuan | Izin | Galat khusus |
|---|---|---|---|---|
| API-AZ-01 | `GET /me` | Kewenangan sendiri. Juga menerima token Bank Administration Portal | Login saja | — |
| API-AZ-02 | `GET /roles` | Peran yang dapat diberikan di korporasi | `authority.user.read` | — |
| API-AZ-03 | `GET /users` | Daftar kewenangan. Query: `role`, `principal_type`, `authority_status`, `page`, `page_size` (maks. 100) | `authority.user.read` | — |
| API-AZ-04 | `GET /users/{identity_id}` | Kewenangan satu pengguna | `authority.user.read` | `ERR-AZ-001` |
| API-AZ-05 | `GET /users/{identity_id}/history` | Histori. Query: `page`, `page_size` | `authority.user.read` | `ERR-AZ-001` |
| API-AZ-06 | `POST /change-requests` | Mengajukan perubahan | `authority.change.submit` | `ERR-AZ-001..008`, `ERR-AZ-011`, `ERR-ACR-003`, `ERR-ACR-010` |
| API-AZ-07 | `GET /change-requests` | Daftar. Query: `status`, `subject_identity_id`, `mine`, `actionable`, `page`, `page_size` | `authority.user.read` | — |
| API-AZ-08 | `GET /change-requests/{request_id}` | Perbedaan, peringatan, dan digest | `authority.user.read` | `ERR-ACR-001` |
| API-AZ-09 | `POST /change-requests/{request_id}/approve` | Menyetujui dan menerapkan | `authority.change.approve` | `ERR-ACR-001..007`, `ERR-ACR-009`, `ERR-AZ-002..007`, `ERR-AZ-011` |
| API-AZ-10 | `POST /change-requests/{request_id}/reject` | Menolak. Body: `reason` | `authority.change.approve` | `ERR-ACR-001..004`, `ERR-ACR-006`, `ERR-ACR-009` |
| API-AZ-11 | `POST /change-requests/{request_id}/cancel` | Membatalkan. Body `{}` | `authority.change.submit` | `ERR-ACR-001`, `ERR-ACR-004` |

### API-AZ-04 — GET /api/v1/authority/users/{identity_id}
**Response 200 (`data`):**
```json
{
  "identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "principal_type": "CORPORATE_USER",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "authority_status": "EFFECTIVE",
  "roles": [ { "code": "payment_maker", "assigned_at": "2026-12-26T07:00:00Z" } ],
  "limits": [
    {
      "transaction_type": "DOMESTIC_TRANSFER",
      "currency": "IDR",
      "per_transaction": "500000000.00",
      "daily": "2000000000.00"
    }
  ],
  "accounts": [ { "account_id": "e1a2b3c4-0001-4d5e-8f60-000000000101", "access": "TRANSACT" } ],
  "open_request_id": "",
  "version": "1"
}
```

### API-AZ-06 — POST /api/v1/authority/change-requests
**Validasi:** `reason` 1–500 karakter; tidak ada peran, limit, atau rekening yang berulang; nominal desimal positif maks. 2 angka di belakang koma; `access` salah satu dari `VIEW`, `TRANSACT`; `base_version` adalah versi yang dilihat maker (`"0"` bila belum ada kewenangan).
**Request:**
```json
{
  "subject_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "base_version": "1",
  "reason": "Pindah ke tim pemeriksa",
  "authority": {
    "roles": ["payment_checker"],
    "limits": [],
    "accounts": [ { "account_id": "e1a2b3c4-0001-4d5e-8f60-000000000101", "access": "TRANSACT" } ]
  }
}
```
**Response 200:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "request_id": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
    "status": "PENDING",
    "content_digest": "sha256:9e2a5c8f1b4d7e0a3c6f9b2e5d8a1c4f7b0e3d6a9c2f5b8e1d4a7c0f3b6e9d2a",
    "expires_at": "2027-01-02T08:00:00Z"
  }
}
```
**Response 200 (galat):**
```json
{
  "code": "ERR-AZ-006",
  "code_client": "06",
  "title": "Required Approver Would Be Removed",
  "detail": "The change would leave the corporate without a required maker or signer.",
  "type": "https://authority.bank.com/errors/ERR-AZ-006",
  "instance": "/api/v1/authority/change-requests",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "data": { "missing_function": "SIGNER" }
}
```

### API-AZ-08 — GET /api/v1/authority/change-requests/{request_id}
**Response 200 (`data`):**
```json
{
  "request_id": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
  "subject_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "status": "PENDING",
  "bank_assisted": "false",
  "reason": "Pindah ke tim pemeriksa",
  "maker_identity_id": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "submitted_at": "2026-12-26T08:00:00Z",
  "expires_at": "2027-01-02T08:00:00Z",
  "base_version": "1",
  "content_digest": "sha256:9e2a5c8f1b4d7e0a3c6f9b2e5d8a1c4f7b0e3d6a9c2f5b8e1d4a7c0f3b6e9d2a",
  "changes": [
    { "path": "roles.payment_checker", "change": "ADDED", "before": "", "after": "payment_checker" },
    { "path": "roles.payment_maker", "change": "REMOVED", "before": "payment_maker", "after": "" }
  ],
  "permissions_gained": ["transaction.payment.check"],
  "permissions_lost": ["transaction.payment.create"],
  "warnings": []
}
```

### API-AZ-09 — POST /api/v1/authority/change-requests/{request_id}/approve
**Request:**
```json
{ "content_digest": "sha256:9e2a5c8f1b4d7e0a3c6f9b2e5d8a1c4f7b0e3d6a9c2f5b8e1d4a7c0f3b6e9d2a" }
```
**Response 200 (`data`):**
```json
{
  "request_id": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
  "status": "APPROVED",
  "subject_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "authority_version": "2",
  "applied_at": "2026-12-26T09:00:00Z"
}
```

**API-AZ-10 — Request:**
```json
{ "reason": "Limit terlalu tinggi untuk jabatannya" }
```

Daftar mengembalikan `items`, `page`, `page_size`, dan `total`. API-AZ-10 dan 11 mengembalikan `request_id` dan `status`.

### API-AZ-01 — GET /api/v1/authority/me
Identitas hanya diambil dari `X-Authenticated-User`; endpoint ini tidak memiliki parameter. Isinya sama dengan API-AZ-04 tanpa `open_request_id`, ditambah `permissions`.

**Response 200 (`data`), contoh Bank Administrator:**
```json
{
  "identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "principal_type": "BANK_ADMINISTRATOR",
  "corporate_id": "",
  "authority_status": "EFFECTIVE",
  "roles": [ { "code": "bank_viewer", "assigned_at": "2026-12-26T07:00:00Z" } ],
  "permissions": ["auth.admin.read", "authority.admin.read", "corporate.admin.read", "identity.admin.read", "license.admin.read", "workflow.definition.read"],
  "limits": [],
  "accounts": [],
  "version": "1"
}
```
- `permissions` adalah gabungan izin dari seluruh peran, tanpa duplikat dan diurutkan menurut abjad.
- `permissions` hanya untuk tampilan. Keputusan akses tetap memakai `CheckPermission` (BR-AZ-015).

## 11.3 API Bank Administrator

Hanya menerima token ber-`aud` Bank Administration Portal. Seluruh path berawalan `/api/v1/authority/admin`. Body dan respons sama dengan §11.2 kecuali yang disebutkan.

| ID | Method dan path | Perbedaan | Izin | Galat khusus |
|---|---|---|---|---|
| API-AZ-12 | `GET /roles` | Seluruh peran | `authority.admin.read` | — |
| API-AZ-13 | `GET /users` | Query tambahan: `corporate_id`; kosong berarti realm bank | `authority.admin.read` | — |
| API-AZ-14 | `GET /users/{identity_id}` dan `/history` | Pengguna mana pun | `authority.admin.read` | `ERR-AZ-001` |
| API-AZ-15 | `GET /scopes` | Status keterkelolaan. Query: `coverage`, `page`, `page_size` | `authority.admin.read` | — |
| API-AZ-16 | `POST /change-requests` | Tambahan `request_letter_ref`; wajib bila subjek pengguna korporasi | `authority.change.submit` | Sama dengan API-AZ-06, `ERR-ACR-011` |
| API-AZ-17 | `GET /change-requests` dan `/{request_id}` | Query tambahan: `corporate_id` | `authority.admin.read` | `ERR-ACR-001` |
| API-AZ-18 | `POST /change-requests/{request_id}/approve`, `/reject`, `/cancel` | Hanya untuk pengajuan yang dibuat bank | `authority.change.approve`, `authority.change.submit` | Sama dengan API-AZ-09..11 |

## 11.4 Kontrak gRPC yang Disediakan (`probopass.authority.v1.InternalAuthorityService`)

| RPC | Pemanggil | Request | Response | Status |
|---|---|---|---|---|
| `CheckPermission` | Identity, Authentication, Corporate, Workflow, Product License | `identity_id`, `action`, `corporate_id` (kosong untuk realm bank), `attributes` | `allowed`, `reason` | [C] |
| `CheckPermissions` | Workflow | `identity_ids[]`, `action`, `corporate_id`, `attributes` | `results[]` (`identity_id`, `allowed`, `reason`) | [P] |
| `CheckTransactionAuthority` | Transaction | `identity_id`, `corporate_id`, `action`, `transaction_type`, `currency`, `account_id` | `allowed`, `reason`, `per_transaction`, `daily`, `authority_version` | [P] |
| `GetRoles` | Authentication | `identity_id` | `roles[]` | [P] |
| `CheckAdminRemoval` | Identity | `identity_id` | `allowed`, `reason` (`LAST_MAKER`, `LAST_SIGNER`) | [P] |
| `AssignInitialRoles` | Corporate | `onboarding_id`, `corporate_id`, `assignments[]` (`identity_id`, `role`), `maker_identity_id`, `signer_identity_id` | Sukses; galat `ERR-AZ-002`, `ERR-AZ-006`, `ERR-AZ-009`, `ERR-AZ-010`, `ERR-AZ-011` | [P] |

Alasan penolakan: `UNKNOWN_IDENTITY`, `IDENTITY_NOT_ACTIVE`, `CORPORATE_NOT_ACTIVE`, `UNKNOWN_PERMISSION`, `NO_PERMISSION`, `OUT_OF_SCOPE`, `NO_LIMIT`, `NO_ACCOUNT_ACCESS`. Alasan hanya untuk log pemanggil dan tidak ditampilkan kepada pengguna.

## 11.5 Pemakaian `attributes`

Identity mengirim `request_type` dan `target_principal_type`. Pada MVP hanya satu aturan memakainya: `target_principal_type = BANK_ADMINISTRATOR` mensyaratkan cakupan `BANK`. Atribut lain dicatat untuk pengembangan berikutnya.

## 11.6 Kontrak Event yang Dibutuhkan

| Event | Pemilik | Data minimum | Status |
|---|---|---|---|
| `IdentityCreated` | Identity | `identity_id`, `principal_type`, `realm`, `corporate_id` | [C], sudah ada |
| `IdentitySuspended`, `IdentityReactivated`, `IdentityDeactivated`, `IdentityAnonymized` | Identity | `identity_id`, waktu kejadian | [C], sudah ada |
| `BreakGlassBootstrapExecuted` | Identity | Dua `identity_id` | [C], sudah ada |
| `CorporateRegistered`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed` | Corporate | `corporate_id`, `status`, `source_version` | [P], PRD Corporate |
| `AccountRegistered`, `AccountDeregistered` | Account Management | `account_id`, `corporate_id`, `source_version` | [P], belum ada PRD |

---

# 12. Desain Basis Data

## 12.1 Prinsip Desain

- Basis data PostgreSQL khusus Authority Service; modul lain tidak mengaksesnya.
- Foreign key hanya di dalam basis data ini. Foreign key ke tabel proyeksi memastikan kewenangan hanya merujuk identitas dan rekening yang sudah diterima.
- Proyeksi hanya memuat ID, tipe, dan status; tidak ada nama atau kontak.
- Keadaan yang berlaku disimpan di tabel relasional; keadaan lama ada di histori.
- `version` untuk optimistic locking, dan row lock saat persetujuan.

## 12.2 Kepemilikan Data

| Data | Tabel |
|---|---|
| Katalog peran | `roles`, `permissions`, `role_permissions` |
| Kewenangan pengguna | `user_authorities`, `user_roles`, `user_limits`, `user_accounts` |
| Lingkup dan peran awal | `authority_scopes`, `initial_role_grants` |
| Pengajuan dan histori | `change_requests`, `authority_history` |
| Proyeksi | `identity_projections`, `corporate_projections`, `account_projections` |
| Outbox, inbox, katalog respons | `outbox`, `processed_events`, `rc_feature`, `rc_general` (§7.4 dan §9 Konvensi Platform) |

## 12.3 Definisi Tabel

### roles, permissions, role_permissions
**Tujuan:** katalog peran, diisi migrasi dan hanya dibaca aplikasi.

```sql
CREATE TABLE roles (
    code            VARCHAR(32) PRIMARY KEY CHECK (code ~ '^[a-z][a-z_]+$'),
    name            VARCHAR(100) NOT NULL,
    description     TEXT NOT NULL DEFAULT '',
    principal_type  VARCHAR(32) NOT NULL CHECK (principal_type IN ('BANK_ADMINISTRATOR', 'CORPORATE_ADMIN', 'CORPORATE_USER')),
    admin_function  VARCHAR(8) NOT NULL DEFAULT 'NONE' CHECK (admin_function IN ('MAKER', 'SIGNER', 'NONE')),
    UNIQUE (code, principal_type, admin_function)
);

CREATE TABLE permissions (
    code         VARCHAR(64) PRIMARY KEY CHECK (code ~ '^[a-z]+\.[a-z_]+\.[a-z_]+$'),
    description  TEXT NOT NULL DEFAULT ''
);

CREATE TABLE role_permissions (
    role_code        VARCHAR(32) NOT NULL REFERENCES roles(code),
    permission_code  VARCHAR(64) NOT NULL REFERENCES permissions(code),
    scope            VARCHAR(16) NOT NULL CHECK (scope IN ('OWN_CORPORATE', 'ANY_CORPORATE', 'BANK')),
    PRIMARY KEY (role_code, permission_code, scope)
);
```

### identity_projections, corporate_projections, account_projections
**Tujuan:** status dari modul lain yang dibutuhkan saat memutuskan izin. Bukan sumber kebenaran.

```sql
CREATE TABLE corporate_projections (
    corporate_id    UUID PRIMARY KEY,
    status          VARCHAR(16) NOT NULL CHECK (status IN ('ACTIVE', 'SUSPENDED', 'CLOSED')),
    source_version  BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE identity_projections (
    identity_id     UUID PRIMARY KEY,
    principal_type  VARCHAR(32) NOT NULL CHECK (principal_type IN ('BANK_ADMINISTRATOR', 'CORPORATE_ADMIN', 'CORPORATE_USER', 'API_CLIENT')),
    corporate_id    UUID,                          -- NULL untuk realm bank; tanpa foreign key karena event dapat tiba tidak berurutan
    status          VARCHAR(16) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN ('ACTIVE', 'SUSPENDED', 'DEACTIVATED')),
    source_at       TIMESTAMPTZ NOT NULL,          -- occurred_at event terakhir yang diterapkan
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (identity_id, principal_type),
    CHECK ((principal_type = 'BANK_ADMINISTRATOR') = (corporate_id IS NULL))
);
CREATE INDEX idx_identity_corporate ON identity_projections(corporate_id, principal_type);

CREATE TABLE account_projections (
    account_id      UUID PRIMARY KEY,
    corporate_id    UUID NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    source_version  BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_account_corporate ON account_projections(corporate_id);
```

### user_authorities, user_roles, user_limits, user_accounts
**Tujuan:** kewenangan yang berlaku. `principal_type` dan `admin_function` disalin agar basis data menolak peran yang tidak cocok atau dirangkap. **Invarian:** peran cocok dengan tipe principal; limit dan rekening hanya untuk `CORPORATE_USER`.

```sql
CREATE TABLE user_authorities (
    identity_id     UUID PRIMARY KEY,
    principal_type  VARCHAR(32) NOT NULL CHECK (principal_type <> 'API_CLIENT'),
    version         BIGINT NOT NULL DEFAULT 1,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (identity_id, principal_type),
    FOREIGN KEY (identity_id, principal_type) REFERENCES identity_projections(identity_id, principal_type)
);

CREATE TABLE user_roles (
    identity_id     UUID NOT NULL,
    principal_type  VARCHAR(32) NOT NULL,
    role_code       VARCHAR(32) NOT NULL,
    admin_function  VARCHAR(8) NOT NULL,           -- disalin dari roles, dijaga foreign key
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (identity_id, role_code),
    FOREIGN KEY (identity_id, principal_type) REFERENCES user_authorities(identity_id, principal_type),
    FOREIGN KEY (role_code, principal_type, admin_function) REFERENCES roles(code, principal_type, admin_function)
);
-- satu fungsi administratif per orang (BR-AZ-017)
CREATE UNIQUE INDEX uq_user_admin_function ON user_roles(identity_id) WHERE admin_function <> 'NONE';
CREATE INDEX idx_user_roles_role ON user_roles(role_code);

CREATE TABLE user_limits (
    identity_id       UUID NOT NULL,
    principal_type    VARCHAR(32) NOT NULL DEFAULT 'CORPORATE_USER' CHECK (principal_type = 'CORPORATE_USER'),
    transaction_type  VARCHAR(64) NOT NULL,
    currency          CHAR(3) NOT NULL,
    per_transaction   NUMERIC(20,2) NOT NULL CHECK (per_transaction > 0),
    daily             NUMERIC(20,2) NOT NULL,
    PRIMARY KEY (identity_id, transaction_type, currency),
    FOREIGN KEY (identity_id, principal_type) REFERENCES user_authorities(identity_id, principal_type),
    CHECK (daily >= per_transaction)
);

CREATE TABLE user_accounts (
    identity_id     UUID NOT NULL,
    principal_type  VARCHAR(32) NOT NULL DEFAULT 'CORPORATE_USER' CHECK (principal_type = 'CORPORATE_USER'),
    account_id      UUID NOT NULL REFERENCES account_projections(account_id),
    access          VARCHAR(16) NOT NULL CHECK (access IN ('VIEW', 'TRANSACT')),
    PRIMARY KEY (identity_id, account_id),
    FOREIGN KEY (identity_id, principal_type) REFERENCES user_authorities(identity_id, principal_type)
);
CREATE INDEX idx_user_accounts_account ON user_accounts(account_id);
```

Kesamaan korporasi antara pengguna dan rekening diperiksa di domain.

### authority_scopes, initial_role_grants
**Tujuan:** status keterkelolaan sekaligus titik kunci, dan catatan peran awal agar hanya diterapkan sekali.

```sql
CREATE TABLE authority_scopes (
    scope_key     VARCHAR(36) PRIMARY KEY,          -- 'BANK' atau corporate_id
    coverage      VARCHAR(16) NOT NULL DEFAULT 'NOT_READY' CHECK (coverage IN ('NOT_READY', 'COVERED', 'AT_RISK')),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE initial_role_grants (
    corporate_id        UUID PRIMARY KEY,
    onboarding_id       UUID NOT NULL UNIQUE,
    content_digest      VARCHAR(80) NOT NULL,
    maker_identity_id   UUID NOT NULL,
    signer_identity_id  UUID NOT NULL,
    granted_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (maker_identity_id <> signer_identity_id)
);
```

### change_requests
**Tujuan:** pengajuan dual control. **Invarian:** maker, signer, dan subjek berbeda; satu `PENDING` per subjek; bank-assisted memiliki nomor surat.

```sql
CREATE TABLE change_requests (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id          UUID NOT NULL REFERENCES identity_projections(identity_id),
    scope_key           VARCHAR(36) NOT NULL REFERENCES authority_scopes(scope_key),
    base_version        BIGINT NOT NULL,            -- 0 bila subjek belum memiliki kewenangan
    before_state        JSONB NOT NULL,
    proposed_state      JSONB NOT NULL,
    content_digest      VARCHAR(80) NOT NULL,
    reason              VARCHAR(500) NOT NULL,
    bank_assisted       BOOLEAN NOT NULL DEFAULT FALSE,
    request_letter_ref  VARCHAR(128),
    status              VARCHAR(16) NOT NULL DEFAULT 'PENDING' CHECK (status IN (
                            'PENDING', 'APPROVED', 'REJECTED', 'CANCELLED', 'EXPIRED', 'STALE')),
    maker_id            UUID NOT NULL,
    submitted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ NOT NULL,
    signer_id           UUID,
    decided_at          TIMESTAMPTZ,
    decision_reason     VARCHAR(500),
    CHECK (maker_id <> subject_id),
    CHECK (signer_id IS NULL OR (signer_id <> maker_id AND signer_id <> subject_id)),
    CHECK (status NOT IN ('APPROVED', 'REJECTED') OR signer_id IS NOT NULL),
    CHECK (status <> 'REJECTED' OR decision_reason IS NOT NULL),
    CHECK (NOT bank_assisted OR request_letter_ref IS NOT NULL)
);
CREATE UNIQUE INDEX uq_change_pending ON change_requests(subject_id) WHERE status = 'PENDING';
CREATE INDEX idx_change_scope ON change_requests(scope_key, status, submitted_at DESC);
CREATE INDEX idx_change_expiry ON change_requests(expires_at) WHERE status = 'PENDING';
```

### authority_history
**Tujuan:** jejak append-only setiap versi kewenangan. `UPDATE` dan `DELETE` ditolak lewat hak akses basis data.

```sql
CREATE TABLE authority_history (
    id            BIGSERIAL PRIMARY KEY,
    identity_id   UUID NOT NULL,
    version       BIGINT NOT NULL,
    cause         VARCHAR(32) NOT NULL CHECK (cause IN (
                      'CHANGE_REQUEST', 'ONBOARDING', 'BANK_BOOTSTRAP',
                      'IDENTITY_DEACTIVATED', 'CORPORATE_CLOSED', 'ACCOUNT_DEREGISTERED')),
    cause_ref     VARCHAR(128) NOT NULL,            -- request_id, onboarding_id, event_id, atau nomor persetujuan
    maker_id      UUID,
    signer_id     UUID,
    before_state  JSONB NOT NULL,
    after_state   JSONB NOT NULL,
    occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (identity_id, version)
);
```

## 12.4 ERD

```mermaid
erDiagram
    roles ||--|{ role_permissions : "memuat"
    permissions ||--o{ role_permissions : "dirujuk"
    identity_projections ||--o| user_authorities : "memiliki"
    user_authorities ||--o{ user_roles : "memuat"
    roles ||--o{ user_roles : "diberikan"
    user_authorities ||--o{ user_limits : "memuat"
    user_authorities ||--o{ user_accounts : "memuat"
    account_projections ||--o{ user_accounts : "dirujuk"
    identity_projections ||--o{ change_requests : "subjek"
    authority_scopes ||--o{ change_requests : "membatasi"
    user_authorities ||..o{ authority_history : "mencatat"
    corporate_projections ||..o{ identity_projections : "status korporasi"
    corporate_projections ||..o| initial_role_grants : "peran awal"
```

Garis putus-putus berarti hubungan logis tanpa foreign key.

## 12.5 Referensi Lintas Service dan Siklus Hidup Data

- `identity_id`, `corporate_id`, dan `account_id` berasal dari event pemiliknya; tidak ada foreign key lintas basis data.
- Peran, limit, dan rekening yang dicabut dihapus dari tabel yang berlaku; jejaknya ada di `authority_history`.
- Saat `IdentityAnonymized`, tidak ada data pribadi yang perlu dihapus karena Authority hanya menyimpan ID.
- Masa simpan histori belum ditetapkan (OQ-03).
- Perubahan katalog peran adalah migrasi yang ditinjau Security. Izin baru ditambahkan lebih dulu daripada modul yang memakainya.

---

# 13. Domain Event

Envelope, outbox, percobaan ulang, dan inbox mengikuti §9 Konvensi Platform dengan prefiks `authority.`, `source_service` `authority-module`, dan `event_version` `1.0`. Kafka record key adalah `identity_id` subjek, kecuali event lingkup yang memakai `scope_key`.

## 13.1 Daftar Event

| ID | Event | Pemicu | Produsen | Konsumen |
|---|---|---|---|---|
| EVT-AZ-01 | `UserAuthorityChanged` | Versi kewenangan baru, apa pun penyebabnya | UserAuthority | Audit, Notification |
| EVT-AZ-02 | `AdministrativeCoverageChanged` | Status lingkup berubah | AuthorityScope | Notification, Audit |
| EVT-AZ-03 | `AuthorityChangeSubmitted` | Pengajuan dibuat | AuthorityChangeRequest | Notification, Audit |
| EVT-AZ-04 | `AuthorityChangeApproved`, `AuthorityChangeRejected`, `AuthorityChangeCancelled`, `AuthorityChangeExpired`, `AuthorityChangeStale` | Pengajuan berakhir | AuthorityChangeRequest | Notification, Audit |
| EVT-AZ-05 | `BankRolesBootstrapped` | Perintah bootstrap dijalankan | UserAuthority | Audit, alert keamanan |

Modul lain tidak boleh membangun salinan kewenangan dari event ini untuk memutuskan izin; keputusan selalu lewat RPC.

## 13.2 UserAuthorityChanged
**Makna Bisnis:** kewenangan seorang pengguna telah berubah dan sudah berlaku.

```json
{
  "identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "authority_version": 2,
  "cause": "CHANGE_REQUEST",
  "cause_ref": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
  "roles": ["payment_checker"],
  "roles_added": ["payment_checker"],
  "roles_removed": ["payment_maker"],
  "limits_changed": true,
  "accounts_changed": false,
  "maker_identity_id": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "signer_identity_id": "5b1e0c1a-0011-4c1e-9a10-000000000011"
}
```

## 13.3 AdministrativeCoverageChanged
**Makna Bisnis:** korporasi atau realm bank kehilangan, atau kembali memiliki, maker dan signer yang berbeda.

```json
{
  "scope_key": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "from": "COVERED",
  "to": "AT_RISK",
  "missing_function": "SIGNER",
  "cause": "IDENTITY_SUSPENDED"
}
```

## 13.4 AuthorityChange*
**Makna Bisnis:** pengajuan menunggu keputusan, atau hasil akhirnya. Hanya `AuthorityChangeApproved` yang disertai `UserAuthorityChanged`.

```json
{
  "request_id": "2c8d7e60-4f1a-4b92-8d3c-6e5f4a3b2c05",
  "subject_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "status": "APPROVED",
  "bank_assisted": false,
  "request_letter_ref": null,
  "maker_identity_id": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "signer_identity_id": "5b1e0c1a-0011-4c1e-9a10-000000000011",
  "reason": "Pindah ke tim pemeriksa",
  "decision_reason": null
}
```

## 13.5 BankRolesBootstrapped
**Makna Bisnis:** peran bank diberikan di luar dual control aplikasi atas persetujuan tertulis.

```json
{
  "assignments": [
    { "identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021", "role": "bank_maker" },
    { "identity_id": "5b1e0c1a-0022-4c1e-9a10-000000000022", "role": "bank_signer" }
  ],
  "approval_ref": "SK/IT-SEC/2026/001"
}
```

## 13.6 Event yang Dikonsumsi

| Event | Tindakan |
|---|---|
| `identity.IdentityCreated` | Buat proyeksi identitas; belum ada kewenangan |
| `identity.IdentitySuspended`, `identity.IdentityReactivated` | Perbarui status; hitung ulang keterkelolaan |
| `identity.IdentityDeactivated` | Cabut seluruh kewenangan; pengajuan terbuka menjadi `STALE` |
| `identity.IdentityAnonymized` | Tandai proyeksi `DEACTIVATED` bila belum |
| `identity.BreakGlassBootstrapExecuted` | Catat dua identitas yang boleh menerima bootstrap |
| `corporate.CorporateRegistered` | Buat proyeksi dan lingkup `NOT_READY` |
| `corporate.CorporateSuspended`, `corporate.CorporateReactivated` | Perbarui status proyeksi |
| `corporate.CorporateClosed` | Cabut kewenangan seluruh pengguna korporasi, per kelompok |
| `account.AccountRegistered`, `account.AccountDeregistered` | Tambah atau nonaktifkan proyeksi rekening (FR-ACC-002) |

---

# 14. State Machine

## 14.1 Siklus Hidup Kewenangan Pengguna

```mermaid
stateDiagram-v2
    [*] --> NO_AUTHORITY : Identitas diterima
    NO_AUTHORITY --> EFFECTIVE : Kewenangan pertama diterapkan
    EFFECTIVE --> EFFECTIVE : Isi diubah
    EFFECTIVE --> NO_AUTHORITY : Seluruh isi dicabut
    EFFECTIVE --> WITHHELD : Identitas atau korporasi disuspensi
    WITHHELD --> EFFECTIVE : Keduanya aktif kembali
    NO_AUTHORITY --> REVOKED : Identitas dinonaktifkan
    EFFECTIVE --> REVOKED : Identitas dinonaktifkan
    WITHHELD --> REVOKED : Identitas dinonaktifkan
    REVOKED --> [*]
```

| Status | Hasil pemeriksaan izin | Cara ditentukan |
|---|---|---|
| `NO_AUTHORITY` | Tolak | Tidak ada peran, limit, atau rekening |
| `EFFECTIVE` | Sesuai isi | Ada isi; identitas dan korporasi aktif |
| `WITHHELD` | Tolak | Ada isi, tetapi identitas atau korporasi tersuspensi |
| `REVOKED` | Tolak | Identitas `DEACTIVATED` |

Status dihitung dari isi dan proyeksi, tidak disimpan sebagai kolom, sehingga tidak dapat bertentangan dengan datanya. Status ini bukan status identitas: pengguna aktif tanpa peran tetap `NO_AUTHORITY`.

**Transisi tidak sah:** memberi kewenangan kepada identitas `REVOKED` (`ERR-AZ-007`).

## 14.2 Siklus Hidup Pengajuan

```mermaid
stateDiagram-v2
    [*] --> PENDING : Diajukan maker
    PENDING --> APPROVED : Disetujui signer lain
    PENDING --> REJECTED : Ditolak signer
    PENDING --> CANCELLED : Dibatalkan maker
    PENDING --> EXPIRED : Melewati 7 hari
    PENDING --> STALE : Kewenangan subjek berubah
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
    STALE --> [*]
```

| Transisi | Guard | Efek samping |
|---|---|---|
| → `APPROVED` | Maker, signer, dan subjek berbeda; izin; AAL2; digest dan versi cocok; keterkelolaan terjaga | Kewenangan diganti dan `UserAuthorityChanged` ditulis dalam transaksi yang sama |
| → `REJECTED` | Maker, signer, dan subjek berbeda; izin; AAL2; alasan terisi | Maker diberi tahu |
| → `CANCELLED` | Pelaku adalah maker | — |
| → `EXPIRED`, `STALE` | Sistem | Maker diberi tahu |

**Transisi tidak sah:** semua transisi dari status akhir (`ERR-ACR-004`).

## 14.3 Status Keterkelolaan Lingkup

```mermaid
stateDiagram-v2
    [*] --> NOT_READY : Korporasi terdaftar, atau realm bank dibuat
    NOT_READY --> COVERED : Peran awal atau bootstrap diterapkan
    COVERED --> AT_RISK : Maker atau signer hilang karena event
    AT_RISK --> COVERED : Maker dan signer berbeda tersedia lagi
```

| Transisi | Guard | Efek samping |
|---|---|---|
| → `COVERED` | Ada dua orang aktif berbeda yang memenuhi kedua fungsi | `AdministrativeCoverageChanged` |
| → `AT_RISK` | Bukan akibat pengajuan (BR-AZ-005) | `AdministrativeCoverageChanged`; bank dan admin tersisa diberi tahu |

**Transisi tidak sah:** `COVERED` → `AT_RISK` lewat pengajuan (`ERR-AZ-006`).

---

# 15. Sequence Diagram

Diagram menyederhanakan BFF dan Kong, dan menggambarkan relay outbox sebagai panah ke Kafka. Registrasi korporasi ada di §15 PRD Corporate dan registrasi pengguna di PRD Identity.

## 15.1 Memberi Kewenangan Pengguna Baru

```mermaid
sequenceDiagram
    participant KF as Kafka
    actor AD as Corporate Admin
    participant GW as BFF + Kong
    participant AZ as Authority Service
    participant DB as PostgreSQL
    KF->>AZ: IdentityCreated (CORPORATE_USER)
    AZ->>DB: Buat proyeksi, status NO_AUTHORITY
    AD->>GW: Pilih peran, limit, rekening
    GW->>AZ: POST /authority/change-requests
    AZ->>DB: Periksa izin maker dan proyeksi subjek
    alt Maker adalah subjek
        AZ-->>AD: ERR-ACR-003
    else Peran tidak cocok
        AZ-->>AD: ERR-AZ-002
    else Sah
        AZ->>DB: Simpan PENDING dan outbox
        AZ-->>AD: request_id
        AZ->>KF: AuthorityChangeSubmitted
    end
```

## 15.2 Menyetujui Perubahan

```mermaid
sequenceDiagram
    actor SA as Corporate SysAdmin
    participant AZ as Authority Service
    participant DB as PostgreSQL
    participant KF as Kafka
    SA->>AZ: GET /change-requests/{id}
    AZ-->>SA: Perbedaan, peringatan, digest
    SA->>AZ: POST …/approve (content_digest)
    AZ->>DB: BEGIN, kunci pengajuan, lingkup, kewenangan
    AZ->>AZ: Periksa signer, AAL2, digest, versi
    AZ->>AZ: Validasi ulang isi dan keterkelolaan
    alt Versi subjek berubah
        AZ->>DB: STALE, COMMIT
        AZ-->>SA: ERR-ACR-007
    else Keterkelolaan hilang
        AZ->>DB: ROLLBACK
        AZ-->>SA: ERR-AZ-006
    else Sah
        AZ->>DB: Ganti kewenangan, histori, outbox, COMMIT
        AZ-->>SA: APPROVED
        AZ->>KF: AuthorityChangeApproved, UserAuthorityChanged
    end
```

## 15.3 Pencabutan Berlaku Seketika

```mermaid
sequenceDiagram
    actor SG as Admin yang haknya dicabut
    participant ID as Identity
    participant AZ as Authority Service
    Note over AZ: Pencabutan corporate_sysadmin sudah di-commit
    SG->>ID: Tanda tangani permintaan (token lama, roles masih ada)
    ID->>AZ: CheckPermission(identity.request.sign)
    AZ-->>ID: allowed = false, NO_PERMISSION
    ID-->>SG: ERR-CR-007
```

## 15.4 Menetapkan Peran Awal

```mermaid
sequenceDiagram
    participant CO as Corporate (onboarding worker)
    participant AZ as Authority Service
    participant DB as PostgreSQL
    participant KF as Kafka
    CO->>AZ: AssignInitialRoles(onboarding_id, corporate_id, assignments)
    AZ->>DB: Cari initial_role_grants untuk korporasi
    alt onboarding_id dan digest sama
        AZ-->>CO: Sukses, tanpa perubahan
    else Onboarding lain
        AZ-->>CO: ERR-AZ-009
    else Belum ada
        AZ->>DB: Periksa proyeksi identitas
        alt Belum diterima
            AZ-->>CO: ERR-AZ-010 (dapat diulang)
        else Tersedia dan cocok
            AZ->>DB: Terapkan semua peran, lingkup COVERED, outbox
            AZ-->>CO: Sukses
            AZ->>KF: UserAuthorityChanged, AdministrativeCoverageChanged
        end
    end
```

## 15.5 Pencabutan karena Identitas Dinonaktifkan

```mermaid
sequenceDiagram
    participant ID as Identity
    participant KF as Kafka
    participant AZ as Authority Service
    participant DB as PostgreSQL
    participant NF as Notification
    ID->>KF: IdentityDeactivated
    KF->>AZ: Konsumsi (inbox)
    AZ->>DB: Kunci lingkup, cabut semua, pengajuan terbuka menjadi STALE
    AZ->>AZ: Hitung ulang keterkelolaan
    AZ->>KF: UserAuthorityChanged (IDENTITY_DEACTIVATED)
    opt Signer terakhir hilang
        AZ->>KF: AdministrativeCoverageChanged (AT_RISK)
        KF->>NF: Beri tahu bank dan admin tersisa
    end
```

## 15.6 Kewenangan Transaksi

```mermaid
sequenceDiagram
    actor US as Corporate User
    participant TX as Transaction
    participant AZ as Authority Service
    participant CO as Corporate
    participant WF as Workflow
    US->>TX: Buat transfer Rp600 juta
    TX->>AZ: CheckTransactionAuthority(create, DOMESTIC_TRANSFER, IDR, account)
    alt Ditolak
        AZ-->>TX: allowed = false, NO_ACCOUNT_ACCESS
        TX-->>US: Tidak berwenang
    else Diizinkan
        AZ-->>TX: limit pengguna
        TX->>CO: GetCorporateLimit
        CO-->>TX: limit korporasi
        TX->>TX: Bandingkan nominal dan pemakaian dengan batas terkecil
        TX->>WF: GetActiveConfiguration
        WF-->>TX: penugasan dan aturan
        TX->>TX: Pastikan pengguna ditugaskan sebagai Maker
    end
```

Urutan pemeriksaan di Transaction hanya ilustrasi; PRD Transaction yang menetapkannya.

## 15.7 Bootstrap Peran Bank

```mermaid
sequenceDiagram
    actor OP as Petugas operasional
    participant ID as Identity
    participant KF as Kafka
    participant AZ as Authority Service
    OP->>ID: bootstrap-bank-admins (nomor persetujuan)
    ID->>KF: IdentityCreated ×2, BreakGlassBootstrapExecuted
    KF->>AZ: Proyeksikan dan catat kelayakan
    OP->>AZ: bootstrap-bank-roles (maker, signer, nomor persetujuan)
    alt Realm bank sudah COVERED
        AZ-->>OP: Ditolak
    else Belum COVERED
        AZ->>AZ: Beri bank_maker kepada satu admin, bank_signer kepada yang lain
        AZ->>KF: BankRolesBootstrapped
        AZ-->>OP: Selesai
    end
```

---

# 16. Desain Keamanan

## 16.1 Model Ancaman

| Ancaman | Skenario | Kontrol |
|---|---|---|
| Eskalasi hak sendiri | Admin menambah peran untuk dirinya | Subjek tidak boleh menjadi maker atau signer; ditegakkan domain dan basis data |
| Pengangkatan bersekongkol | Maker dan signer memberi hak berlebih kepada orang ketiga | Peringatan, histori, event Audit, dan tinjauan berkala (F-004) |
| Token lama | Hak dicabut, tetapi token masih memuat peran | Keputusan dari data Authority, bukan token |
| Akses lintas korporasi | Admin korporasi A mengubah pengguna B | Cakupan izin dan `corporate_id` dari token; hasil disamarkan sebagai tidak ditemukan |
| Penyalahgunaan `AssignInitialRoles` | Service lain memberi peran tanpa dual control | Pemanggil hanya Corporate, dua peran saja, satu kali per korporasi |
| Penyalahgunaan bootstrap | Petugas memberi peran bank kapan saja | Hanya saat realm bank tidak `COVERED`, hanya untuk identitas break-glass, dan selalu memicu alert |
| Pemetaan izin oleh penyerang | Mencoba berbagai aksi untuk membaca hak orang | RPC hanya untuk service terdaftar; alasan penolakan tidak ditampilkan ke pengguna |

## 16.2 Model Akses

- **RBAC.** Izin hanya diperoleh lewat peran; tidak ada izin yang diberikan langsung kepada pengguna.
- **ABAC terbatas.** Cakupan korporasi, tipe principal target, limit, dan rekening adalah atribut yang diperiksa dengan aturan tetap. Bahasa kebijakan umum belum diperlukan.
- **Least privilege.** Default adalah tolak; izin sensitif memiliki peran tersendiri.
- **Isolasi tenant.** Endpoint `/admin/*` hanya menerima token portal bank. Signer korporasi tidak dapat memutuskan pengajuan bank, dan sebaliknya.

| Lapisan | Pertanyaan | Penegak |
|---|---|---|
| Authentication | Siapa pemanggilnya? | Authentication dan Kong |
| Authorization | Bolehkah melakukan aksi ini? | Authority memutuskan; modul pemilik aksi menegakkan |
| Kewenangan bisnis | Bolehkah untuk nominal, rekening, dan transaksi ini? | Transaction, dengan data Authority, Corporate, dan Workflow |

## 16.3 Separation of Duties

- Pengelola pengguna dan pelaku transaksi dipisahkan lewat tipe principal (BR-AZ-003).
- Maker dan signer administratif adalah orang yang berbeda (BR-AZ-017). Karena subjek juga tidak boleh terlibat, mengubah kewenangan seorang maker memerlukan maker lain, dan mengubah kewenangan seorang signer memerlukan signer lain.
- Korporasi dapat mengurus semua adminnya sendiri bila memiliki dua maker dan dua signer. Di bawah itu, perubahan pada satu-satunya maker atau signer memerlukan bank-assisted. Mengelola Corporate User tetap cukup dengan satu maker dan satu signer.
- Realm bank tidak memiliki pihak lain yang dapat membantu. Segera setelah bootstrap, maker kedua dan signer kedua perlu ditambahkan.

## 16.4 Perlindungan Data dan Audit

- Authority tidak menyimpan nama, email, atau nomor telepon.
- Limit dan rekening bersifat rahasia bisnis: tidak ditulis ke log, dan event hanya memuat penanda perubahannya.
- Penolakan izin dicatat sebagai log terstruktur berisi pemanggil, aksi, dan alasan. Keputusan yang diizinkan hanya dihitung sebagai metrik.
- Antar service mengikuti §5.2 Konvensi Platform; pemanggil dibatasi per RPC (§11.4).

---

# 17. Kebutuhan Non-Fungsional

Angka tanpa keterangan lain adalah target usulan [P], bukan SLA. Nilai yang belum memiliki dasar ditulis TBD.

| ID | Aspek | Kebutuhan | Target |
|---|---|---|---|
| NFR-AZ-01 | Kinerja | `CheckPermission`, `GetRoles`; bagian dari target Identity P95 < 500 ms | p99 < 50 ms |
| NFR-AZ-02 | Kinerja | `CheckTransactionAuthority` | p99 < 50 ms |
| NFR-AZ-03 | Kinerja | `CheckPermissions` untuk 200 pengguna | p99 < 200 ms |
| NFR-AZ-04 | Kinerja | Pengajuan dan persetujuan | p99 < 500 ms |
| NFR-AZ-05 | Ketersediaan | RPC keputusan; gangguannya menghentikan seluruh aksi sensitif | 99,95% per bulan, setara Workflow |
| NFR-AZ-06 | Skalabilitas | Jumlah pengguna dan pemeriksaan per detik | TBD (OQ-04) |
| NFR-AZ-07 | Konsistensi data | Perubahan yang di-commit terlihat pada pemeriksaan berikutnya | 100% |
| NFR-AZ-08 | Konsistensi data | Event identitas dan korporasi diterapkan dalam kondisi normal | < 5 detik |
| NFR-AZ-09 | Keamanan | Uji penetrasi mencakup eskalasi hak sendiri, lintas korporasi, dan RPC peran awal | Tidak ada temuan kritis atau tinggi yang terbuka |
| NFR-AZ-10 | Auditabilitas | Setiap versi kewenangan memiliki penyebab dan rujukan | 100% |
| NFR-AZ-11 | Maintainability | Setiap izin yang dipakai modul lain ada di katalog; diperiksa di CI | 100% |
| NFR-AZ-12 | Backup, restore, dan disaster recovery | RPO, RTO, dan jadwal uji restore. Restore ke titik lama dapat menghidupkan hak yang sudah dicabut, sehingga perlu prosedur pemeriksaan | TBD (OQ-05) |

## 17.1 Observabilitas Khusus Authority

| Metrik | Alert usulan |
|---|---|
| Latensi dan kegagalan RPC keputusan | Gagal > 1% dalam 5 menit |
| `UNKNOWN_PERMISSION` | Satu kejadian; biasanya kesalahan rilis |
| `UNKNOWN_IDENTITY` | Kenaikan tidak wajar; menandakan event tertinggal |
| Lingkup `AT_RISK` | Belum ditangani > 1 hari kerja; realm bank segera |
| Percobaan mengubah kewenangan sendiri | Kenaikan tidak wajar |
| Jeda konsumsi event | > 60 detik |
| `BankRolesBootstrapped` | Setiap kejadian |

---

# 18. Risiko

| ID | Jenis | Risiko | Dampak | Kemungkinan | Mitigasi | Pemilik |
|---|---|---|---|---|---|---|
| R-01 | Teknis | Authority menjadi titik kegagalan tunggal untuk aksi sensitif | Tinggi | Sedang | Tanpa ketergantungan sinkron, beberapa instance, dan alert | Platform Engineering |
| R-02 | Keamanan | Isi peran keliru memberi hak berlebih kepada banyak orang | Tinggi | Rendah | Perubahan katalog lewat migrasi yang ditinjau Security | Security Architecture |
| R-03 | Bisnis | Korporasi dengan satu maker atau satu signer memerlukan bantuan bank saat orang itu diganti | Sedang | Tinggi | Sarankan dua maker dan dua signer; pantau jumlah bank-assisted | Corporate Banking Operations |
| R-04 | Konsistensi data | Event suspensi terlambat, sehingga izin masih diberikan sesaat | Sedang | Rendah | Authentication mencabut sesi; pantau jeda konsumsi | Platform Engineering |
| R-05 | Integrasi | Account Management belum ada, sehingga kewenangan rekening belum dapat dipakai | Sedang | Tinggi | Sepakati event §11.6 saat PRD Account disusun | Chief Architect |
| R-06 | Integrasi | Nama izin di modul lain berbeda dari katalog | Sedang | Sedang | Pemeriksaan CI dan alert `UNKNOWN_PERMISSION` | Platform Engineering |
| R-07 | Operasional | Izin ada tetapi belum ditugaskan di Workflow, atau sebaliknya | Sedang | Tinggi | Peringatan `PERMISSION_MISSING` di Workflow; portal menampilkan keduanya | Product Owner |
| R-08 | Keamanan | Maker dan signer bersekongkol | Tinggi | Rendah | Histori, Audit, dan tinjauan berkala; risiko sisa diterima | CISO |

---

# 19. Pengembangan di Masa Depan

Seluruhnya berada di bounded context Authority.

| ID | Fitur | Alasan ditunda | Yang perlu disiapkan |
|---|---|---|---|
| F-001 | Peran buatan korporasi | Peran bawaan cukup untuk alur yang ada | Pemilik peran per korporasi; keputusan tetap per izin sehingga pemanggil tidak berubah |
| F-002 | Kewenangan sementara dan delegasi | Aturan masa berlaku belum ada | Masa berlaku pada peran dan limit; selaras dengan F-006 PRD Workflow |
| F-003 | Perubahan massal dan templat | Volume pengguna per korporasi belum diketahui | Satu pengajuan dengan banyak subjek |
| F-004 | Tinjauan kewenangan berkala | Kebijakan periodenya belum ada | Histori per versi sudah tersedia |
| F-005 | Kewenangan untuk API client | Menunggu keputusan host-to-host (OQ-01) | Tipe principal baru pada peran |
| F-006 | Keputusan lewat Mobile Approval | Alur web didahulukan | Endpoint keputusan sudah tidak bergantung pada portal |

---

# 20. Status Keputusan dan Open Questions

## 20.1 Keputusan

| ID | Keputusan | Status | Rujukan |
|---|---|---|---|
| D-01 | Data dan siklus hidup pengguna tetap milik Identity | Confirmed | §2.3 |
| D-02 | Authority memberi izin Maker, Checker, dan Signer; Workflow menetapkan penugasannya | Confirmed | §5.3 |
| D-03 | Kewenangan per rekening milik Authority; pendaftaran dan pencabutan rekening milik Account Management | Confirmed | §8.4 |
| D-04 | Limit per pengguna disimpan Authority dan ditegakkan Transaction | Confirmed | §8.3 |
| D-05 | Dual control tetap: satu maker dan satu signer, ditegakkan di modul ini | Confirmed | BR-AZ-001 |
| D-06 | Peran awal ditetapkan lewat onboarding di Corporate | Confirmed | FR-ASG-002 |
| D-07 | Tidak ada yang dapat mengubah kewenangannya sendiri | Confirmed | BR-AZ-002 |
| D-08 | Peran MVP bersifat bawaan dan tidak dapat diubah lewat aplikasi | Proposed | FR-ROL-001 |
| D-09 | Tanpa limit atau akses rekening berarti ditolak | Proposed | BR-AZ-010 |
| D-10 | Satu orang tidak boleh memegang peran maker dan signer administratif sekaligus | Confirmed | BR-AZ-017 |
| D-11 | Limit pengguna berlaku untuk Maker dan Signer, tidak untuk Checker | Confirmed | BR-AZ-018 |
| D-12 | Limit harian dihitung gabungan dari semua rekening | Confirmed | BR-AZ-019 |

## 20.2 Keputusan Arsitektur

| ID | Keputusan | Alternatif yang tidak dipilih | Status |
|---|---|---|---|
| AD-01 | Data modul lain diterima lewat event dan diproyeksikan | Memanggil Identity saat memutuskan: menambah latensi dan membuat ketergantungan melingkar | Proposed |
| AD-02 | Keputusan selalu lewat RPC, tanpa cache | Izin di token: pencabutan terlambat sampai 15 menit | Confirmed |
| AD-03 | Kewenangan diajukan sebagai keadaan lengkap | Perintah tambah atau cabut satu per satu: signer tidak melihat gabungannya | Proposed |
| AD-04 | RBAC dengan aturan tetap, tanpa policy engine | Policy engine: komponen baru tanpa kebutuhan yang jelas | Proposed |

## 20.3 Asumsi dan Open Questions

| ID | Asumsi | Akibat bila salah |
|---|---|---|
| A-01 | Terkonfirmasi: "Authorization" dan "Role Management" pada versi awal PRD lain adalah Authority Module | — |
| A-02 | Nama izin transaksi mengikuti pola `transaction.payment.*` | Katalog disesuaikan sebelum Transaction dirilis |
| A-03 | Identitas `DEACTIVATED` tidak dapat diaktifkan kembali | Pencabutan perlu dapat dipulihkan |

| ID | Pertanyaan | Usulan sementara |
|---|---|---|
| OQ-01 | Bolehkah API client memiliki kewenangan transaksi? | Tidak pada MVP, selaras dengan OQ-06 PRD Workflow |
| OQ-02 | Perlukah pencabutan mendesak tanpa signer? | Tidak; suspensi identitas oleh Fraud sudah menghentikan seluruh hak |
| OQ-03 | Berapa lama histori kewenangan disimpan? | Tidak dihapus sampai diputuskan Compliance |
| OQ-04 | Berapa jumlah pengguna dan beban puncak pemeriksaan izin? | TBD |
| OQ-05 | Berapa target RPO dan RTO? | TBD |

## 20.4 Penyesuaian yang Dibutuhkan di PRD Lain

Seluruh perubahan berikut sudah diterapkan pada 2026-12-26.

| PRD | Bagian | Penyesuaian | Diterapkan di |
|---|---|---|---|
| Authentication | FR-TOKEN-001 | Sebutkan sumber klaim `roles`: `GetRoles` ke Authority, dan nilai kosong bila gagal | v1.1.0 |
| Identity | §6.2, FR-BANK-004 | Sebutkan bahwa Authority juga memakai `IdentitySuspended`, `IdentityReactivated`, dan `BreakGlassBootstrapExecuted`, serta bahwa bootstrap dilanjutkan di Authority | v0.2.0 |
| Identity | §7.4 | Kontrak `CheckPermission` sudah cocok; nama "Authorization" dapat disamakan menjadi Authority | v0.2.0 |
| Identity | FR-LIFE-005 | Panggil `CheckAdminRemoval` agar maker atau signer terakhir tidak disuspensi atau dinonaktifkan | v0.2.0 |
| Workflow | OQ-05, §6.3 | Limit per pengguna dimiliki Authority; `CheckPermissions` sudah tersedia | v0.2.0 |
| Workflow | §16.4 | Kalimat tentang seseorang yang memegang izin Corporate Admin dan SysAdmin sekaligus tidak berlaku lagi (BR-AZ-017) | v0.2.0 |

---

**Kendali Dokumen**

| Versi | Tanggal | Penulis | Perubahan |
|---|---|---|---|
| 0.1.0 | 2026-12-26 | Platform Architecture Team | Draf awal |
| 0.2.0 | 2026-12-26 | Platform Architecture Team | Menetapkan pemisahan peran maker dan signer (BR-AZ-017), limit untuk Maker dan Signer (BR-AZ-018), dan limit harian gabungan (BR-AZ-019) |
| 0.3.0 | 2026-12-26 | Platform Architecture Team | Menambahkan izin `license.*` ke katalog peran |
| 0.4.0 | 2026-12-26 | Platform Architecture Team | Menambahkan `CheckAdminRemoval` dan izin `auth.client_secret.issue`; penyesuaian di PRD lain sudah diterapkan |
| 0.5.0 | 2027-01-02 | Platform Architecture Team | Menambahkan izin `identity.admin.read` ke `bank_viewer`, sehingga `bank_maker` dan `bank_signer` ikut memilikinya |
| 0.6.0 | 2027-01-02 | Platform Architecture Team | `GET /me` menerima token Bank Administration Portal dan mengembalikan `permissions`; FR-ROL-003 menjadi Must |
| 0.7.0 | 2027-01-02 | Platform Architecture Team | Menambahkan izin `auth.admin.read` ke `bank_viewer`, serta `auth.session.revoke`, `auth.password.force_change`, dan `auth.account.unlock` ke `bank_maker` dan `bank_signer` |

**Peninjauan Diperlukan Dari:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Persetujuan Diperlukan Dari:** Chief Architect, CISO, Head of Product — Banking Platform
