# Dokumen Kebutuhan Produk (Product Requirements Document)
## Modul Corporate — Platform Cash Management (Corporate Banking)

**Versi Dokumen:** 0.5.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2026-12-28
**Dokumen Terkait:** `platform-conventions_id.md` (Konvensi Platform Backend), `identity-module-prd_id.md` (PRD Modul Identity), `authentication-module-prd_id.md` (PRD Modul Autentikasi), `workflow-module-prd_id.md` (PRD Modul Workflow), `bank-administration-portal-prd_id.md` (PRD Bank Administration Portal)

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

Modul Corporate adalah sumber kebenaran tunggal atas **perusahaan nasabah**: siapa perusahaannya, apakah boleh memakai platform, berapa limit transaksinya, dan kebijakan apa yang berlaku bagi seluruh penggunanya. Modul ini juga memimpin onboarding, sehingga korporasi baru langsung memiliki admin yang dapat bekerja.

Dokumen ini adalah bagian pertama dari tiga PRD: Corporate, Authority, dan Product License. Istilah "Company" pada permintaan awal ditulis **Corporate**, mengikuti PRD yang sudah ada.

## Latar Belakang dan Masalah

Identity, Authentication, dan Workflow sudah merujuk korporasi, tetapi belum ada modul yang memilikinya. Identity menunggu event `CorporateRegistered` dan perubahan statusnya, Authentication menunggu kebijakan MFA korporasi, dan limit korporasi belum memiliki pemilik. Tanpa Modul Corporate, tidak ada korporasi yang dapat didaftarkan, disuspensi, atau ditutup secara konsisten di seluruh platform.

## Prinsip Solusi

- **Satu pengajuan untuk onboarding** — data korporasi, admin awal, dan perannya diajukan dan disetujui bersama
- **Dual control yang tetap** — setiap perubahan diajukan satu orang dan disetujui satu orang lain; tidak dapat dikonfigurasi
- **Satu pemilik per data** — pengguna milik Identity, peran milik Authority, produk milik Product License, dan rekening milik Account Management
- **Status korporasi berlaku di mana pun** — suspensi dan penutupan disebarkan lewat event, bukan disalin manual

## Batas Ruang Lingkup

Modul ini **tidak** membuat identitas, tidak menetapkan izin, tidak memberi lisensi produk, tidak mendaftarkan rekening, serta tidak menghitung pemakaian limit. Saat onboarding, Corporate meminta Identity dan Authority melakukan bagiannya; hasilnya tetap milik kedua modul itu.

## Target Pengguna

| Pengguna | Kebutuhan |
|---|---|
| Bank Administrator | Mendaftarkan dan mengelola korporasi dengan dual control |
| Corporate Admin, Corporate SysAdmin | Melihat data, limit, dan kebijakan korporasinya |
| Service lain | Mendapat status, kebijakan, dan limit korporasi yang dapat dipercaya |

## Hasil Utama (Key Outcomes)

| Hasil | Ukuran |
|---|---|
| Tidak ada perubahan korporasi tanpa dual control | 100% perubahan memiliki pengaju dan penyetuju yang berbeda |
| Korporasi baru langsung dapat mengelola dirinya | 100% onboarding yang selesai memiliki minimal satu admin maker dan satu admin signer yang berbeda |
| Status korporasi seragam di semua modul | 0 selisih pada rekonsiliasi harian yang tidak terselesaikan |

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
    CM["Corporate Management"]
    CM --> A["Registrasi dan Onboarding"]
    CM --> B["Data Korporasi"]
    CM --> C["Siklus Hidup"]
    CM --> D["Limit Korporasi"]
    CM --> E["Kebijakan Korporasi"]
    CM --> F["Kendali Perubahan"]
    A --> A1["Registrasi"]
    A --> A2["Admin awal dan peran"]
    B --> B1["Profil, alamat, kontak"]
    C --> C1["Suspensi, reaktivasi, penutupan"]
    D --> D1["Limit per tipe transaksi dan mata uang"]
    E --> E1["Kebijakan MFA dan administrasi"]
    F --> F1["Dual control"]
    F --> F2["Histori"]
```

## 2.2 Klasifikasi dan Prioritas

Klasifikasi ini relatif terhadap kapabilitas di dalam modul, bukan terhadap seluruh platform (§3.4).

| Kapabilitas | Jenis | Tahap | Alasan |
|---|---|---|---|
| Registrasi dan onboarding | Core | MVP | Tanpa ini tidak ada korporasi maupun admin pertama |
| Siklus hidup korporasi | Core | MVP | Status menentukan akses seluruh pengguna |
| Limit korporasi | Core | MVP | Membatasi paparan risiko per korporasi |
| Kebijakan MFA dan administrasi | Supporting | MVP | Sudah dibutuhkan Authentication dan Identity |
| Profil, alamat, kontak | Supporting | MVP | Data dasar untuk identifikasi dan korespondensi |
| Pengajuan dan persetujuan perubahan | Supporting | MVP | Syarat dual control |
| Histori perubahan | Generic | MVP | Kebutuhan audit |
| Hierarki induk-anak | Supporting | Future (F-001) | Belum ada kebutuhan bisnis yang memakainya |
| Pengajuan perubahan oleh admin korporasi | Supporting | Future (F-002) | Verifikasi dokumen masih dilakukan bank |
| Integrasi core banking | Supporting | Future (F-003) | Kontraknya belum tersedia |

## 2.3 Kapabilitas yang Berada di Luar Corporate

| Kapabilitas | Pemilik | Alasan |
|---|---|---|
| Pengguna, termasuk admin korporasi | Identity Module | Orang memiliki siklus hidup sendiri |
| Peran, izin, limit per pengguna, kewenangan per rekening | Authority Module | Menyangkut apa yang boleh dilakukan seseorang |
| Produk yang dimiliki korporasi | Product License Module | Hak komersial berubah terpisah dari data perusahaan |
| Pendaftaran dan pencabutan rekening | Account Management | Akan dimiliki modul tersendiri nantinya |
| Pemakaian limit dan eksekusi transaksi | Transaction Module | Hanya Transaction yang mengetahui transaksi berjalan |
| Kebijakan persetujuan transaksi | Workflow Module | Dijelaskan di PRD Workflow |

---

# 3. Penemuan Domain (Domain Discovery)

## 3.1 Aktor yang Teridentifikasi

| Aktor | Tipe | Interaksi |
|---|---|---|
| Bank Administrator (maker) | Manusia | Bank Administration Portal. Mengajukan registrasi dan perubahan |
| Bank Administrator (signer) | Manusia | Bank Administration Portal. Memeriksa, menyetujui, atau menolak |
| Corporate Admin, Corporate SysAdmin | Manusia | Corporate Portal. Hanya melihat korporasinya sendiri |
| Identity Module | Sistem | Membuat admin awal; memakai status dan kebijakan korporasi |
| Authority Module | Sistem | Menjawab pemeriksaan izin; menetapkan peran awal |
| Authentication Module | Sistem | Membaca kebijakan MFA saat login |
| Transaction Module | Sistem | Membaca status dan limit korporasi |
| Product License Module | Sistem | Memakai status korporasi; dirinci di PRD-nya |
| Notification Module, Audit Module | Sistem | Pelanggan event |
| Onboarding worker dan scheduler | Sistem internal | Menjalankan langkah onboarding; menandai pengajuan kedaluwarsa |

## 3.2 Proses Bisnis

| Proses | Mulai | Langkah | Selesai |
|---|---|---|---|
| Onboarding | Bank menerima dokumen korporasi | Ajukan data, admin awal, dan peran → setujui → Identity membuat admin → Authority menetapkan peran | Admin dapat login dan bekerja |
| Perubahan data | Permintaan perubahan dari korporasi | Ajukan → periksa perbedaan → setujui | Data berlaku dan event terkirim |
| Suspensi dan reaktivasi | Alasan kepatuhan atau permintaan resmi | Ajukan → setujui → event status | Akses seluruh pengguna mengikuti status |
| Penutupan | Berakhirnya hubungan nasabah | Ajukan → setujui → identitas dinonaktifkan Identity | Status final |
| Penetapan limit | Keputusan risiko bank | Ajukan → setujui | Limit dipakai Transaction |

## 3.3 Command dan Event yang Ditemukan

| Command | Aktor | Event hasil |
|---|---|---|
| `SubmitChange` | Bank Administrator (maker) | `CorporateChangeSubmitted` |
| `ApproveChange` | Bank Administrator (signer) | `CorporateChangeApproved` + event sesuai tipe perubahan |
| `RejectChange` | Bank Administrator (signer) | `CorporateChangeRejected` |
| `CancelChange` | Maker pengaju | `CorporateChangeCancelled` |
| `ExpireChanges` | Scheduler | `CorporateChangeExpired` |
| `AdvanceOnboarding` | Onboarding worker | `CorporateOnboardingCompleted`, `CorporateOnboardingActionRequired` |
| `RetryOnboarding` | Bank Administrator | — |
| `SaveDraft`, `DiscardDraft` | Bank Administrator (maker) | — |

Tidak ada command `ActivateCorporate`. Korporasi menjadi `ACTIVE` sebagai akibat langsung dari persetujuan registrasi, sehingga aktivasi tidak dapat dijalankan tanpa dual control.

## 3.4 Klasifikasi Domain

| Domain | Jenis | Alasan |
|---|---|---|
| Corporate Management | Supporting | Wajib ada dan memiliki aturan khusus bank, tetapi bukan pembeda utama platform dibanding pemrosesan transaksi |
| Dual control administratif | Supporting | Aturan tetap di setiap modul; tidak cukup besar untuk menjadi domain sendiri |
| Audit dan notifikasi | Generic | Kebutuhan umum yang dilayani modul lain |

---

# 4. Bahasa Ubikuitas (Ubiquitous Language)

| Istilah | Definisi | Konteks dan hubungan | Jangan disamakan dengan |
|---|---|---|---|
| **Corporate (Korporasi)** | Perusahaan nasabah yang memakai platform | Batas isolasi data; pemilik limit dan kebijakan | Rekening, pengguna, atau grup perusahaan |
| **Company Code** | Kode yang diketik pengguna saat login, misalnya `ACME01` | Diterbitkan Corporate; dipakai Identity untuk resolusi | `corporate_id` atau nomor CIF |
| **CIF** | Nomor nasabah di core banking | Dicatat pada korporasi; belum divalidasi otomatis | Company Code |
| **Onboarding** | Proses dari persetujuan registrasi sampai admin awal siap bekerja | Dipimpin Corporate, dikerjakan bersama Identity dan Authority | Registrasi, yaitu pencatatan korporasinya saja |
| **Admin Awal** | Admin korporasi pertama yang diajukan bersama registrasi | Menjadi identitas `CORPORATE_ADMIN` di Identity | Kontak korporasi |
| **Peran Awal** | Peran admin awal: `corporate_admin` (maker) atau `corporate_sysadmin` (signer) | Ditetapkan Authority atas permintaan Corporate | Tipe principal `CORPORATE_ADMIN` di Identity |
| **Kontak Korporasi** | Orang yang dihubungi bank untuk urusan perusahaan | Tidak dapat login | Contact Point pengguna di Identity |
| **Limit Korporasi** | Batas nominal seluruh transaksi korporasi per tipe dan mata uang | Disimpan Corporate, ditegakkan Transaction | Limit per pengguna (Authority) dan rentang approval matrix (Workflow) |
| **Kebijakan MFA** | Apakah seluruh pengguna korporasi wajib MFA | Dibaca Authentication | Faktor MFA milik pengguna |
| **Pengajuan** | Usulan perubahan yang menunggu persetujuan | Satu maker, satu signer | Persetujuan transaksi di Transaction Module |
| **Draf** | Isian yang belum diajukan | Hanya terlihat oleh pembuatnya; tidak mengunci apa pun | Pengajuan `PENDING` |
| **Maker / Signer administratif** | Pengaju dan penyetuju perubahan data administratif | Keduanya Bank Administrator pada MVP | Maker, Checker, dan Signer transaksi |

Istilah dari modul lain dipakai dengan arti berikut dan dirinci di PRD masing-masing:

| Istilah | Arti ringkas | Pemilik |
|---|---|---|
| User | Orang yang memiliki identitas dan dapat login | Identity |
| Role | Kumpulan izin dengan nama | Authority |
| Permission | Hak melakukan satu aksi | Authority |
| Authority | Kewenangan nyata seorang pengguna: peran, limit, dan rekening | Authority |
| Product | Layanan bank yang ditawarkan | Product License |
| License | Hak korporasi memakai suatu produk | Product License |
| Entitlement | Kemampuan yang diperoleh dari lisensi | Product License |

---

# 5. Bounded Context

## 5.1 Corporate Bounded Context: Definisi

**Tanggung jawab bisnis:** menjaga data, status, limit, dan kebijakan setiap korporasi, serta memimpin onboarding-nya.

**Kandidat microservice:** satu service, Corporate Service, dengan satu basis data.

| Aspek | Isi |
|---|---|
| Aggregate yang dimiliki | `Corporate`, `CorporateLimitSet`, `CorporateOnboarding`, `CorporateChangeRequest` |
| Kapabilitas yang disediakan | Pengelolaan korporasi (REST); status, kebijakan MFA, dan limit (gRPC); perubahan (event) |
| Invarian utama | BR-CORP-001, BR-CORP-003, BR-CORP-005, BR-CORP-008, BR-CORP-010 |
| Dependency | Identity, Authority |

## 5.2 Di Dalam dan di Luar Konteks

| Perhatian | Posisi | Alasan |
|---|---|---|
| Data, status, dan Company Code | Di dalam | Inti konteks |
| Limit korporasi | Di dalam [C] | Diputuskan pemilik produk |
| Penetapan admin awal dan peran | Di dalam, sebagai proses [C] | Bagian dari onboarding; data orangnya tetap milik Identity dan perannya milik Authority |
| Pengelolaan admin setelah onboarding | Di luar | Memakai alur Identity yang sudah ada |
| Rekening korporasi | Di luar [C] | Milik Account Management nantinya |
| Lisensi produk | Di luar | Milik Product License |
| Penghitungan pemakaian limit | Di luar | Hanya Transaction yang mengetahui pemakaiannya |

## 5.3 Justifikasi Batasan

**Mengapa satu service, bukan beberapa.** Data, limit, dan kebijakan dikelola orang yang sama, berubah jarang, dan memakai alur persetujuan yang sama. Memisahkannya menambah koordinasi tanpa manfaat bisnis.

**Mengapa terpisah dari Identity.** Korporasi tetap ada walaupun seluruh penggunanya berganti. Jalur login juga tidak boleh bergantung pada pengelolaan data perusahaan.

**Mengapa Organization Management tidak dibuat.** Belum ada proses yang memakai struktur cabang atau grup. Hierarki dicatat sebagai F-001.

**Mengapa onboarding dipimpin Corporate.** Onboarding dimulai dari pembuatan korporasi [C]. Corporate menyimpan kemajuan proses, sehingga kegagalan di satu langkah terlihat dan dapat dilanjutkan.

---

# 6. Peta Konteks (Context Map)

## 6.1 Gambaran Relasi

```mermaid
flowchart TB
    BFF["Bank Administration Portal BFF<br/>Corporate Portal BFF"]
    GW["API Gateway (Kong)"]
    CO["Corporate Module<br/>(OHS / PL)"]
    ID["Identity Module"]
    AZ["Authority Module"]
    AU["Authentication Module"]
    TX["Transaction Module"]
    PL["Product License Module"]
    AC["Account Management<br/>(nantinya)"]
    NA["Notification, Audit"]

    BFF -->|REST| GW
    GW -->|REST + X-Authenticated-User| CO
    CO -->|"gRPC: buat admin awal (ACL)"| ID
    CO -->|"gRPC: izin dan peran awal (ACL)"| AZ
    CO -->|"event korporasi"| ID
    AU -->|"gRPC: kebijakan MFA"| CO
    TX -->|"gRPC: status dan limit"| CO
    CO -->|"event limit dan status"| TX
    CO -->|"event status"| PL
    CO -.->|"event status"| AC
    CO -->|"seluruh integration event"| NA
```

## 6.2 Relasi Konteks Secara Rinci

### Corporate → Identity
**Relasi:** Customer/Supplier, Corporate sebagai Upstream [C]. Event adalah Published Language; Identity memakai Anti-Corruption Layer.
**Asinkron [C]:** `CorporateRegistered`, `CorporateUpdated`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed` (§6.2 PRD Identity).
**Rekonsiliasi:** Identity membandingkan proyeksinya setiap hari lewat `ListCorporates` [P].

### Identity → Corporate (admin awal)
**Relasi:** Customer/Supplier, Identity sebagai Upstream; Corporate memakai Anti-Corruption Layer (`IdentityPort`).
**Sinkron [P]:** `ValidateInitialAdmins`, `CreateInitialAdmins`. Kontraknya ada di §11.5 PRD Identity.
**Mengapa bukan event:** nama, email, dan nomor ponsel admin tidak boleh berada di Kafka, dan Corporate membutuhkan jawaban berhasil atau ditolak.

### Authority → Corporate
**Relasi:** Customer/Supplier, Authority sebagai Upstream; Corporate memakai Anti-Corruption Layer (`AuthorityPort`).
**Sinkron:** `CheckPermission` [C], kontrak yang sama dengan Identity dan Workflow; `AssignInitialRoles` [P].
**Bila tidak tersedia:** pengajuan dan keputusan ditolak (fail secure); onboarding menunggu dan dicoba ulang.

### Corporate → Authentication
**Relasi:** Customer/Supplier, Corporate sebagai Upstream [C].
**Sinkron:** `GetMfaPolicy` saat login; Authentication menyimpan hasilnya di cache ber-TTL pendek. Bila Corporate tidak tersedia, Authentication menerapkan kebijakan paling ketat [C].

### Corporate → Transaction
**Relasi:** Customer/Supplier, Corporate sebagai Upstream, disajikan sebagai Open Host Service.
**Sinkron [P]:** `GetCorporate`, `GetCorporateLimit`. **Asinkron [P]:** `CorporateLimitChanged` dan event status.
**Bila tidak tersedia:** transaksi baru ditolak (fail closed).

### Corporate → Product License, Account Management, Authority
**Relasi:** Published Language; konsumen menjadi Conformist terhadap event status korporasi. Kebutuhan masing-masing ditetapkan di PRD-nya.

### Corporate → Notification, Audit
**Relasi:** Published Language. Kegagalan konsumen tidak membatalkan perubahan korporasi.

Tidak ada relasi Partnership: tidak ada dua modul yang harus dirilis bersamaan secara terus-menerus.

---

# 7. Model Domain

## 7.1 Diagram Kelas

```mermaid
classDiagram
    class Corporate {
        <<Aggregate Root>>
        CorporateId id
        CompanyCode companyCode
        LegalIdentity legalIdentity
        CorporateStatus status
        MfaPolicy mfaPolicy
        AdministrationPolicy administrationPolicy
        long version
        updateProfile()
        changePolicy()
        suspend()
        reactivate()
        close()
    }
    class CorporateAddress {
        <<Entity>>
        AddressType type
        Address address
    }
    class CorporateContact {
        <<Entity>>
        ContactRole role
        PersonName name
        Email email
        Phone phone
    }
    class CorporateLimitSet {
        <<Aggregate Root>>
        CorporateId corporateId
        long version
        replaceLimits()
        limitFor(type, currency)
    }
    class CorporateLimit {
        <<Value Object>>
        TransactionType type
        Currency currency
        Money perTransaction
        Money daily
    }
    class CorporateOnboarding {
        <<Aggregate Root>>
        OnboardingId id
        CorporateId corporateId
        OnboardingStatus status
        FailedStep failedStep
        recordAdminsCreated()
        recordRolesAssigned()
        requireAction()
        resume()
        cancel()
    }
    class InitialAdmin {
        <<Entity>>
        AdminRef ref
        InitialRole role
        IdentityId identityId
    }
    class CorporateChangeRequest {
        <<Aggregate Root>>
        RequestId id
        ChangeType type
        LockKey lockKey
        ContentDigest digest
        RequestStatus status
        IdentityId makerId
        IdentityId signerId
        approve()
        reject()
        cancel()
        expire()
    }
    Corporate "1" *-- "1..2" CorporateAddress
    Corporate "1" *-- "1..10" CorporateContact
    CorporateLimitSet "1" *-- "0..*" CorporateLimit
    CorporateOnboarding "1" *-- "2..10" InitialAdmin
    CorporateLimitSet ..> Corporate : corporateId
    CorporateOnboarding ..> Corporate : corporateId
    CorporateChangeRequest ..> Corporate : corporateId
```

## 7.2 Aggregate

### Corporate
**Batas konsistensi:** data, status, dan kebijakan satu korporasi. Satu perubahan menaikkan `version` satu kali.
**Invarian:** Company Code tidak berubah; `SUSPENDED` selalu memiliki alasan; `CLOSED` bersifat final; tepat satu alamat terdaftar dan minimal satu kontak utama.

### CorporateLimitSet
**Batas konsistensi:** seluruh limit satu korporasi, diganti utuh.
**Mengapa terpisah dari `Corporate`:** limit dibaca Transaction dan berubah karena keputusan risiko, sehingga perubahan alamat tidak perlu menaikkan versi limit.
**Invarian:** satu limit per tipe transaksi dan mata uang; limit per transaksi tidak melebihi limit harian.

### CorporateOnboarding
**Batas konsistensi:** kemajuan onboarding satu korporasi. Bertindak sebagai process manager.
**Invarian:** minimal dua admin; minimal satu `corporate_admin` dan satu `corporate_sysadmin`; `COMPLETED` hanya bila setiap admin memiliki `identity_id` dan perannya sudah ditetapkan.

### CorporateChangeRequest
**Batas konsistensi:** satu pengajuan beserta keputusannya.
**Invarian:** signer berbeda dari maker; hanya `PENDING` yang dapat diputuskan; isi tidak berubah setelah diajukan.

Persetujuan mengubah pengajuan dan subjeknya dalam satu transaksi basis data. Ini sengaja melintasi batas aggregate: pengajuan yang berstatus disetujui tetapi belum berlaku lebih berbahaya daripada lock yang sedikit lebih luas.

## 7.3 Value Object

| Value Object | Aturan |
|---|---|
| `CompanyCode` | 4–16 karakter `A–Z` dan `0–9`; dinormalisasi (uppercase, trim) [P] |
| `LegalIdentity` | Nama legal, NPWP, nomor registrasi usaha, CIF |
| `Address` | Jalan, kota, provinsi, kode pos, negara (ISO 3166-1 alpha-2) |
| `MfaPolicy` | `required`; default `true` [P] |
| `AdministrationPolicy` | `required_signers` (selalu 1 [C]), `dormancy_days` (default 90, rentang 30–365 [P]) |
| `CorporateLimit` | Tipe transaksi, mata uang, limit per transaksi, limit harian |
| `ContentDigest` | SHA-256 dari serialisasi kanonis (RFC 8785) `request_id` dan isi pengajuan |

## 7.4 Domain Service dan Repository

| Nama | Jenis | Tanggung jawab |
|---|---|---|
| `ChangeApplier` | Domain Service | Menerapkan pengajuan yang disetujui pada aggregate yang sesuai |
| `InitialAdminPolicy` | Domain Service | Memeriksa jumlah dan kombinasi peran admin awal |
| `CorporateRepository` | Port | Cari berdasarkan ID dan Company Code; simpan dengan pemeriksaan `version` |
| `CorporateLimitRepository` | Port | Ambil dan ganti limit satu korporasi |
| `OnboardingRepository` | Port | Ambil onboarding yang siap dilanjutkan |
| `ChangeRequestRepository` | Port | Simpan, kunci, dan cari pengajuan |
| `DraftRepository` | Port | Simpan, ambil, dan hapus draf milik satu maker |
| `IdentityPort`, `AuthorityPort`, `CryptoPort` | Port | gRPC ke Identity dan Authority; enkripsi data pribadi (AES-256-GCM, AD-05) |

Domain event dirinci di §13 dan siklus hidup di §14.

---

# 8. Kebutuhan Fungsional

Prioritas: **Must** wajib untuk MVP, **Should** diharapkan pada MVP, **Could** dapat ditunda. Kebutuhan di luar MVP ada di §19.

"Alur pengajuan" di bawah berarti FR-CHG-001 sampai FR-CHG-006.

## 8.1 Registrasi

### FR-REG-001: Mengajukan Registrasi Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengajukan data korporasi, admin awal beserta perannya, kebijakan, dan limit dalam satu pengajuan [C].  
**Aturan bisnis:** BR-CORP-003, BR-CORP-004, BR-CORP-005, BR-CORP-006 · **User story:** US-CORP-001  
**Prasyarat:** Maker memiliki izin `corporate.change.submit`.  
**Alur utama:**
1. Maker mengisi seluruh data dan nomor dokumen onboarding.
2. Sistem memvalidasi format, keunikan, dan kombinasi peran.
3. Sistem memanggil `ValidateInitialAdmins` ke Identity.
4. Pengajuan `REGISTER_CORPORATE` disimpan sebagai `PENDING`.

**Alur alternatif:** Limit dikosongkan: korporasi tetap dapat didaftarkan, tetapi transaksi ditolak sampai limit ditetapkan.  
**Alur pengecualian:** Company Code terpakai → `ERR-CORP-002`; NPWP sudah terdaftar → `ERR-CORP-003`; admin tidak memenuhi syarat → `ERR-CORP-005`; ditolak Identity → `ERR-CORP-006`.  
**Pascakondisi:** Belum ada korporasi maupun identitas yang dibuat.

### FR-REG-002: Menerapkan Registrasi yang Disetujui
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (signer)  
**Deskripsi:** Persetujuan langsung membuat korporasi berstatus `ACTIVE` dan memulai onboarding.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-010, BR-CORP-015 · **User story:** US-CORP-002  
**Prasyarat:** Pengajuan `REGISTER_CORPORATE` berstatus `PENDING`.  
**Alur utama:**
1. Signer menyetujui (FR-CHG-003).
2. Dalam satu transaksi: korporasi, limit, dan onboarding dibuat; `CorporateRegistered` ditulis ke outbox.
3. Onboarding worker melanjutkan (FR-ONB-002).

**Alur alternatif:** —  
**Alur pengecualian:** Company Code atau NPWP terlanjur dipakai → pengajuan menjadi `STALE`, `ERR-CCR-006`.  
**Pascakondisi:** Korporasi `ACTIVE`, onboarding `WAITING_IDENTITY`.

### FR-REG-003: Menjaga Pengenal Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Sistem  
**Deskripsi:** Company Code dinormalisasi, unik, tidak dapat diubah, dan tidak dipakai ulang.  
**Aturan bisnis:** BR-CORP-003, BR-CORP-004 · **User story:** US-CORP-001  
**Prasyarat:** —  
**Alur utama:**
1. Normalisasi (uppercase, trim).
2. Periksa korporasi yang ada, termasuk `CLOSED`, dan pengajuan `PENDING`.

**Alur alternatif:** —  
**Alur pengecualian:** Bentrok dengan korporasi → `ERR-CORP-002`; bentrok dengan pengajuan `PENDING` → `ERR-CCR-010`.  
**Pascakondisi:** Satu Company Code selalu menunjuk satu korporasi.

### FR-REG-004: Mencari Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator  
**Deskripsi:** Daftar korporasi dengan filter nama, Company Code, CIF, status, dan status onboarding.  
**Aturan bisnis:** BR-CORP-015 · **User story:** US-CORP-005  
**Prasyarat:** Memiliki izin `corporate.admin.read`.  
**Alur utama:**
1. Bank Administrator mengisi filter.
2. Sistem mengembalikan hasil per halaman.

**Alur alternatif:** Tidak ada hasil → daftar kosong.  
**Alur pengecualian:** Izin tidak ada → `ERR-CCR-007`.  
**Pascakondisi:** Tidak ada perubahan data.

## 8.2 Data Korporasi

### FR-PRF-001: Melihat Data Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator, Corporate Admin, Corporate SysAdmin  
**Deskripsi:** Bank melihat korporasi mana pun; admin korporasi hanya melihat miliknya.  
**Aturan bisnis:** BR-CORP-013, BR-CORP-015 · **User story:** US-CORP-005, US-CORP-007  
**Prasyarat:** Izin `corporate.admin.read` (bank) atau `corporate.profile.read` (korporasi).  
**Alur utama:**
1. Pengguna membuka data korporasi.
2. Sistem menampilkan profil, status, kebijakan, dan limit.

**Alur alternatif:** Pada Corporate Portal, korporasi diambil dari `X-Authenticated-User`, bukan dari input.  
**Alur pengecualian:** Tidak ditemukan → `ERR-CORP-001`.  
**Pascakondisi:** Tidak ada perubahan data.

### FR-PRF-002: Mengubah Data Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengubah nama legal, pengenal legal, alamat, atau kontak. Company Code tidak termasuk.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-004, BR-CORP-007, BR-CORP-014 · **User story:** US-CORP-006  
**Prasyarat:** Korporasi `ACTIVE` atau `SUSPENDED`.  
**Alur utama:**
1. Maker mengirim data baru dan nomor surat permintaan.
2. Alur pengajuan dijalankan.
3. Setelah disetujui, `version` naik dan `CorporateUpdated` dipancarkan.

**Alur alternatif:** —  
**Alur pengecualian:** Korporasi `CLOSED` → `ERR-CORP-004`; tidak ada perbedaan → `ERR-CORP-010`.  
**Pascakondisi:** Data baru berlaku dan nilai lama tercatat di histori.

## 8.3 Onboarding Admin Awal

### FR-ONB-001: Aturan Admin Awal
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Sistem  
**Deskripsi:** Registrasi memuat 2–10 admin, masing-masing dengan username, nama, jabatan, email, ponsel, dan satu peran awal.  
**Aturan bisnis:** BR-CORP-005, BR-CORP-006 · **User story:** US-CORP-001, US-CORP-003  
**Prasyarat:** —  
**Alur utama:**
1. Periksa jumlah admin.
2. Periksa minimal satu `corporate_admin` dan satu `corporate_sysadmin`.
3. Periksa username, email, dan ponsel tidak berulang di dalam pengajuan.

**Alur alternatif:** —  
**Alur pengecualian:** Tidak memenuhi → `ERR-CORP-005` dengan rincian di `data.violations`.  
**Pascakondisi:** Komposisi admin memungkinkan dual control sejak hari pertama.

### FR-ONB-002: Menjalankan Onboarding
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Onboarding worker  
**Deskripsi:** Worker membuat admin di Identity, lalu menetapkan perannya di Authority. Setiap panggilan membawa `onboarding_id` sebagai kunci idempotensi.  
**Aturan bisnis:** BR-CORP-005, BR-CORP-013, BR-CORP-016 · **User story:** US-CORP-003  
**Prasyarat:** Onboarding `WAITING_IDENTITY` atau `WAITING_AUTHORITY`.  
**Alur utama:**
1. Panggil `CreateInitialAdmins`; seluruh admin dibuat atau tidak sama sekali.
2. Simpan `identity_id`; status menjadi `WAITING_AUTHORITY`.
3. Panggil `AssignInitialRoles`.
4. Status menjadi `COMPLETED`; `CorporateOnboardingCompleted` dipancarkan.

**Alur alternatif:** Identity belum menerima `CorporateRegistered`, Authority belum menerima `IdentityCreated`, atau modul tujuan tidak tersedia → dicoba ulang dengan backoff.  
**Alur pengecualian:** Ditolak dengan galat bisnis → `ACTION_REQUIRED` beserta langkah dan alasannya.  
**Pascakondisi:** Admin menerima kata sandi awal dari Authentication dan memiliki perannya.

### FR-ONB-003: Memantau dan Melanjutkan Onboarding
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator  
**Deskripsi:** Menampilkan kemajuan onboarding dan melanjutkan langkah yang gagal tanpa mengubah isi yang sudah disetujui.  
**Aturan bisnis:** BR-CORP-016 · **User story:** US-CORP-004  
**Prasyarat:** Untuk melanjutkan: status `ACTION_REQUIRED` dan izin `corporate.change.submit`.  
**Alur utama:**
1. Bank Administrator membuka onboarding.
2. Setelah penyebabnya diperbaiki, memilih lanjutkan.
3. Status kembali ke langkah yang gagal.

**Alur alternatif:** Dual control tidak diulang karena isinya sudah disetujui.  
**Alur pengecualian:** Status bukan `ACTION_REQUIRED` → `ERR-CORP-007`.  
**Pascakondisi:** Worker mencoba kembali.

### FR-ONB-004: Memperbaiki Admin Awal
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengganti daftar admin awal bila Identity menolaknya, misalnya karena email baru saja dipakai orang lain.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-005, BR-CORP-016 · **User story:** US-CORP-004  
**Prasyarat:** Onboarding `ACTION_REQUIRED` pada langkah Identity; belum ada admin yang dibuat.  
**Alur utama:**
1. Maker mengirim daftar pengganti lengkap.
2. Alur pengajuan `CORRECT_INITIAL_ADMINS` dijalankan.
3. Setelah disetujui, status kembali `WAITING_IDENTITY`.

**Alur alternatif:** —  
**Alur pengecualian:** Admin sudah dibuat → `ERR-CORP-007`; perubahan selanjutnya memakai alur Identity.  
**Pascakondisi:** Onboarding berlanjut dengan daftar baru.

## 8.4 Siklus Hidup

### FR-LIF-001: Menyuspensi Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Menghentikan sementara akses seluruh pengguna korporasi.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-008 · **User story:** US-CORP-008  
**Prasyarat:** Korporasi `ACTIVE`.  
**Alur utama:**
1. Maker memilih kategori alasan dan mengisi keterangan.
2. Alur pengajuan dijalankan.
3. Status menjadi `SUSPENDED`; `CorporateSuspended` dipancarkan.

**Alur alternatif:** Tindakan seketika tanpa signer belum disediakan (OQ-05); untuk satu orang, Fraud dapat memakai suspensi identitas.  
**Alur pengecualian:** Status bukan `ACTIVE` → `ERR-CORP-004`.  
**Pascakondisi:** Identity membuat seluruh identitas korporasi tersuspensi secara efektif [C].

### FR-LIF-002: Mereaktivasi Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengembalikan korporasi yang disuspensi menjadi `ACTIVE`.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-008 · **User story:** US-CORP-009  
**Prasyarat:** Korporasi `SUSPENDED`.  
**Alur utama:**
1. Maker mengisi alasan.
2. Alur pengajuan dijalankan.
3. Status menjadi `ACTIVE`; `CorporateReactivated` dipancarkan.

**Alur alternatif:** Identitas yang disuspensi sendiri tetap tersuspensi [C].  
**Alur pengecualian:** Status bukan `SUSPENDED` → `ERR-CORP-004`.  
**Pascakondisi:** Akses pengguna mengikuti status masing-masing.

### FR-LIF-003: Menutup Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengakhiri hubungan korporasi dengan platform secara permanen.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-008, BR-CORP-009 · **User story:** US-CORP-010  
**Prasyarat:** Korporasi `ACTIVE` atau `SUSPENDED`.  
**Alur utama:**
1. Maker mengisi alasan dan nomor surat.
2. Alur pengajuan dijalankan dengan peringatan bahwa tindakan ini final.
3. Status menjadi `CLOSED`; onboarding yang belum selesai menjadi `CANCELLED`; `CorporateClosed` dipancarkan.

**Alur alternatif:** Pemeriksaan transaksi yang masih berjalan belum ditetapkan (OQ-06).  
**Alur pengecualian:** Sudah `CLOSED` → `ERR-CORP-004`.  
**Pascakondisi:** Identity menonaktifkan seluruh identitas korporasi [C]; data korporasi tetap disimpan.

## 8.5 Limit Korporasi

### FR-LIM-001: Menetapkan Limit Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Menetapkan limit per transaksi dan limit harian untuk setiap tipe transaksi dan mata uang.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-010, BR-CORP-011 · **User story:** US-CORP-011  
**Prasyarat:** Korporasi `ACTIVE` atau `SUSPENDED`.  
**Alur utama:**
1. Maker mengirim daftar limit lengkap.
2. Sistem memvalidasi nominal dan duplikasi.
3. Alur pengajuan dijalankan; signer melihat nilai sebelum dan sesudah.
4. Versi limit naik dan `CorporateLimitChanged` dipancarkan.

**Alur alternatif:** Baris yang dihilangkan berarti limitnya dicabut, sehingga tipe transaksi itu ditolak.  
**Alur pengecualian:** Limit per transaksi melebihi harian, nominal ≤ 0, atau pasangan berulang → `ERR-CORP-008`.  
**Pascakondisi:** Limit baru berlaku untuk pembacaan berikutnya.

### FR-LIM-002: Menyediakan Limit
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Transaction Module  
**Deskripsi:** Memberi Transaction limit yang berlaku untuk satu tipe transaksi dan mata uang.  
**Aturan bisnis:** BR-CORP-010 · **User story:** US-CORP-012  
**Prasyarat:** Pemanggil terdaftar untuk RPC ini.  
**Alur utama:**
1. Transaction memanggil `GetCorporateLimit`.
2. Corporate mengembalikan status korporasi, limit, dan versinya.
3. Transaction membandingkan dengan pemakaian yang ia catat.

**Alur alternatif:** —  
**Alur pengecualian:** Korporasi tidak ada → `ERR-CORP-001`; limit belum ditetapkan → `ERR-CORP-009`.  
**Pascakondisi:** Corporate tidak mencatat pemakaian.

## 8.6 Kebijakan Korporasi

### FR-POL-001: Mengubah Kebijakan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengubah kewajiban MFA dan periode dormansi.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-012, BR-CORP-017 · **User story:** US-CORP-013  
**Prasyarat:** Korporasi `ACTIVE` atau `SUSPENDED`.  
**Alur utama:**
1. Maker mengirim kebijakan baru.
2. Alur pengajuan dijalankan.
3. `CorporateUpdated` dipancarkan.

**Alur alternatif:** MFA dimatikan: detail pengajuan menampilkan peringatan `MFA_WEAKENED`.  
**Alur pengecualian:** `required_signers` selain 1, atau dormansi di luar rentang → `ERR-REQUEST-003`.  
**Pascakondisi:** Identity memakai periode dormansi baru; Authentication memakai kebijakan MFA baru setelah cache-nya habis.

### FR-POL-002: Menyediakan Kebijakan MFA
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Authentication Module  
**Deskripsi:** Memberi Authentication kewajiban MFA satu korporasi saat login.  
**Aturan bisnis:** BR-CORP-017 · **User story:** US-CORP-013  
**Prasyarat:** Pemanggil terdaftar untuk RPC ini.  
**Alur utama:**
1. Authentication memanggil `GetMfaPolicy`.
2. Corporate mengembalikan kebijakan dan versinya.

**Alur alternatif:** —  
**Alur pengecualian:** Korporasi tidak ada → `ERR-CORP-001`; Authentication menerapkan kebijakan paling ketat.  
**Pascakondisi:** Tidak ada perubahan data.

## 8.7 Pengajuan dan Persetujuan (Dual Control)

### FR-CHG-001: Mengajukan Perubahan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Satu pintu untuk seluruh perubahan korporasi.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-002, BR-CORP-007, BR-CORP-015 · **User story:** US-CORP-001, US-CORP-006  
**Prasyarat:** Izin `corporate.change.submit`.  
**Alur utama:**
1. Periksa izin ke Authority.
2. Validasi isi sesuai tipe perubahan.
3. Simpan sebagai `PENDING` dengan `base_version`, digest, dan masa berlaku 7 hari.
4. Pancarkan `CorporateChangeSubmitted`.

**Alur alternatif:** —  
**Alur pengecualian:** Subjek masih memiliki pengajuan `PENDING` → `ERR-CCR-010`; Authority tidak tersedia → `ERR-CCR-008`.  
**Pascakondisi:** Data yang berlaku belum berubah.

### FR-CHG-002: Memeriksa Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator  
**Deskripsi:** Menampilkan maker, alasan, dokumen rujukan, nilai sebelum dan sesudah, serta peringatan.  
**Aturan bisnis:** BR-CORP-013, BR-CORP-015 · **User story:** US-CORP-014  
**Prasyarat:** Izin `corporate.admin.read`.  
**Alur utama:**
1. Signer membuka pengajuan.
2. Sistem menampilkan perbedaan dan digest.

**Alur alternatif:** Peringatan yang tersedia: `MFA_WEAKENED`, `NO_LIMITS`, `LIMIT_REMOVED`, dan `FINAL_ACTION`. Data pribadi admin awal hanya tampil selama belum dihapus (FR-AUD-002).  
**Alur pengecualian:** Tidak ditemukan → `ERR-CCR-001`.  
**Pascakondisi:** Tidak ada perubahan data.

### FR-CHG-003: Menyetujui Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (signer)  
**Deskripsi:** Persetujuan dan penerapan terjadi dalam satu transaksi basis data.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-002, BR-CORP-014, BR-CORP-015 · **User story:** US-CORP-002  
**Prasyarat:** Pengajuan `PENDING`; signer bukan maker; izin `corporate.change.approve`; token AAL2.  
**Alur utama:**
1. Periksa izin ke Authority tanpa cache.
2. Untuk registrasi dan perbaikan admin, ulangi `ValidateInitialAdmins`.
3. Kunci pengajuan dan subjeknya; periksa status, masa berlaku, digest, dan `base_version`.
4. Terapkan perubahan, tulis histori, dan tulis event ke outbox.

**Alur alternatif:** —  
**Alur pengecualian:** Maker sendiri → `ERR-CCR-002`; sudah diputuskan → `ERR-CCR-003`; digest berbeda → `ERR-CCR-004`; kedaluwarsa → `ERR-CCR-005`; versi berubah → `ERR-CCR-006`; AAL1 → `ERR-CCR-009`; admin ditolak Identity → `ERR-CORP-006`; Identity tidak tersedia → `ERR-CCR-011`.  
**Pascakondisi:** Pengajuan `APPROVED` dan perubahan berlaku, atau tidak ada yang berubah.

### FR-CHG-004: Menolak Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (signer)  
**Deskripsi:** Signer menolak dengan alasan.  
**Aturan bisnis:** BR-CORP-001, BR-CORP-015 · **User story:** US-CORP-014  
**Prasyarat:** Sama dengan FR-CHG-003.  
**Alur utama:**
1. Signer mengisi alasan.
2. Status menjadi `REJECTED` dan maker diberi tahu.

**Alur alternatif:** —  
**Alur pengecualian:** Tanpa alasan → `ERR-REQUEST-003`; maker sendiri → `ERR-CCR-002`.  
**Pascakondisi:** Data yang berlaku tidak berubah; subjek dapat diajukan lagi.

### FR-CHG-005: Membatalkan Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Maker menarik pengajuannya sendiri.  
**Aturan bisnis:** BR-CORP-007 · **User story:** US-CORP-014  
**Prasyarat:** Pengajuan `PENDING` milik maker tersebut.  
**Alur utama:**
1. Maker memilih batalkan.
2. Status menjadi `CANCELLED`.

**Alur alternatif:** —  
**Alur pengecualian:** Bukan maker → `ERR-CCR-001`; bukan `PENDING` → `ERR-CCR-003`.  
**Pascakondisi:** Subjek dapat diajukan lagi.

### FR-CHG-006: Kedaluwarsa dan Usang
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Scheduler, sistem  
**Deskripsi:** Pengajuan yang terlalu lama atau tidak lagi sesuai tidak dapat disetujui.  
**Aturan bisnis:** BR-CORP-007 · **User story:** US-CORP-014  
**Prasyarat:** Pengajuan `PENDING`.  
**Alur utama:**
1. Scheduler menandai yang melewati 7 hari sebagai `EXPIRED`.
2. Saat persetujuan, `base_version` atau pengenal yang sudah berubah membuat status `STALE`.

**Alur alternatif:** Scheduler terlambat: masa berlaku tetap diperiksa saat persetujuan.  
**Alur pengecualian:** —  
**Pascakondisi:** Maker membuat pengajuan baru bila masih diperlukan.

### FR-CHG-007: Menyimpan Draf
**Prioritas:** Should · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Maker menyimpan isian yang belum selesai, lalu melanjutkannya nanti. Berlaku untuk semua tipe pengajuan.  
**Aturan bisnis:** BR-CORP-013, BR-CORP-018 · **User story:** US-CORP-017  
**Prasyarat:** Izin `corporate.change.submit`.  
**Alur utama:**
1. Maker menyimpan isian; isian boleh belum lengkap.
2. Sistem hanya memeriksa format dan ukuran, lalu menyimpannya terenkripsi.
3. Maker membuka draf, melengkapi, dan mengajukan (FR-CHG-001).
4. Draf dihapus dalam transaksi yang sama dengan pembuatan pengajuan.

**Alur alternatif:** Maker membuang draf. Draf yang tidak diubah selama 30 hari [P] dihapus otomatis.  
**Alur pengecualian:** Draf tidak ada atau milik orang lain → `ERR-CCR-012`; `revision` tertinggal → `ERR-CCR-013`.  
**Pascakondisi:** Tidak ada korporasi, identitas, pengajuan, atau event yang dibuat, dan Company Code belum dipesan.

## 8.8 Integrasi dan Audit

### FR-INT-001: Menyediakan Status dan Rekonsiliasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Identity, Transaction, modul lain yang terdaftar  
**Deskripsi:** Menyediakan status satu korporasi serta daftar versi seluruh korporasi untuk rekonsiliasi.  
**Aturan bisnis:** BR-CORP-013, BR-CORP-014 · **User story:** US-CORP-016  
**Prasyarat:** Pemanggil terdaftar untuk RPC-nya.  
**Alur utama:**
1. Pemanggil meminta `GetCorporate` atau `ListCorporates`.
2. Corporate mengembalikan data tanpa kontak pribadi.

**Alur alternatif:** `ListCorporates` memakai cursor agar stabil saat data bertambah.  
**Alur pengecualian:** Tidak ditemukan → `ERR-CORP-001`.  
**Pascakondisi:** Tidak ada perubahan data.

### FR-AUD-001: Histori Perubahan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator  
**Deskripsi:** Mencatat setiap perubahan, keputusan, dan langkah onboarding beserta pelaku dan waktunya.  
**Aturan bisnis:** BR-CORP-009, BR-CORP-013 · **User story:** US-CORP-015  
**Prasyarat:** Izin `corporate.admin.read`.  
**Alur utama:**
1. Bank Administrator membuka histori korporasi.
2. Sistem menampilkan catatan terbaru lebih dulu.

**Alur alternatif:** —  
**Alur pengecualian:** Korporasi tidak ada → `ERR-CORP-001`.  
**Pascakondisi:** Histori tidak dapat diubah atau dihapus.

### FR-AUD-002: Menghapus Data Pribadi Admin Awal
**Prioritas:** Should · **Tahap:** MVP · **Aktor:** Scheduler  
**Deskripsi:** Data pribadi admin awal dihapus dari pengajuan karena pemiliknya adalah Identity.  
**Aturan bisnis:** BR-CORP-013 · **User story:** US-CORP-015  
**Prasyarat:** Onboarding `COMPLETED` atau `CANCELLED`, atau pengajuannya berakhir tanpa persetujuan.  
**Alur utama:**
1. Setelah 30 hari [P], isi terenkripsi dikosongkan.
2. Digest, peran, dan `identity_id` tetap disimpan.

**Alur alternatif:** —  
**Alur pengecualian:** —  
**Pascakondisi:** Pengajuan tetap dapat diaudit tanpa data pribadi.

## 8.9 Aturan Bisnis

| ID | Aturan | Status |
|---|---|---|
| BR-CORP-001 | Setiap perubahan diajukan satu maker dan disetujui satu signer yang berbeda; aturan ini tidak dapat dikonfigurasi | [C] |
| BR-CORP-002 | Maker dan signer perubahan korporasi adalah Bank Administrator pada MVP | [P] |
| BR-CORP-003 | Company Code unik, tidak berubah, dan tidak dipakai ulang, termasuk setelah korporasi ditutup | [P] |
| BR-CORP-004 | Satu NPWP hanya untuk satu korporasi yang belum `CLOSED` | [P], OQ-01 |
| BR-CORP-005 | Registrasi memuat minimal satu admin maker dan satu admin signer, yaitu dua orang berbeda | [C] |
| BR-CORP-006 | Satu admin awal memegang tepat satu peran awal | [P] |
| BR-CORP-007 | Satu korporasi memiliki paling banyak satu pengajuan `PENDING` | [P] |
| BR-CORP-008 | `SUSPENDED` wajib memiliki alasan dan `CLOSED` tidak dapat dibuka kembali | [P] |
| BR-CORP-009 | Data korporasi dan histori tidak dihapus saat korporasi ditutup | [P], OQ-07 |
| BR-CORP-010 | Tipe transaksi tanpa limit ditolak; tidak ada limit bukan berarti tanpa batas | [P] |
| BR-CORP-011 | Limit per transaksi tidak melebihi limit harian | [P] |
| BR-CORP-012 | `required_signers` selalu 1 | [C] |
| BR-CORP-013 | Data pribadi tidak ditulis ke event, log, atau histori | [P] |
| BR-CORP-014 | Setiap perubahan pada korporasi menaikkan `version`, yang menjadi `source_version` di konsumen | [C] |
| BR-CORP-015 | Izin diperiksa ke Authority tanpa cache dan ditolak bila Authority tidak tersedia | [C] |
| BR-CORP-016 | Isi onboarding yang sudah disetujui hanya dapat diganti lewat pengajuan baru | [P] |
| BR-CORP-017 | MFA wajib secara default | [P] |
| BR-CORP-018 | Draf hanya terlihat oleh pembuatnya, tidak mengunci apa pun, dan divalidasi penuh saat diajukan | [P] |

---

# 9. User Story & Kriteria Penerimaan

Seluruh user story berada di bounded context Corporate.

## US-CORP-001 — Mendaftarkan Korporasi Baru
**Sebagai** Bank Administrator (maker), **saya ingin** mengajukan data korporasi beserta admin awal dan perannya sekaligus, **agar** korporasi siap dipakai tanpa pengajuan kedua.

**Deskripsi:** Satu formulir menghasilkan satu pengajuan `REGISTER_CORPORATE`.  
**Kebutuhan:** FR-REG-001, FR-REG-003, FR-ONB-001, FR-CHG-001  
**Aturan bisnis:** BR-CORP-003, BR-CORP-004, BR-CORP-005, BR-CORP-006  
**Dependency:** Authority (`CheckPermission`), Identity (`ValidateInitialAdmins`)

**Kriteria Penerimaan:**
- **Given** Company Code `ACME01` belum dipakai dan ada satu admin per peran, **When** maker mengajukan, **Then** pengajuan `PENDING` dan belum ada korporasi maupun identitas yang dibuat.
- **Given** kode ditulis ` acme01 `, **When** maker mengajukan, **Then** sistem menyimpannya sebagai `ACME01`.

**Skenario negatif:**
- Kedua admin berperan `corporate_admin` → `ERR-CORP-005`.
- Company Code pernah dipakai korporasi yang sudah ditutup → `ERR-CORP-002`.
- Email admin dipakai identitas lain → `ERR-CORP-006`.

## US-CORP-002 — Menyetujui Registrasi
**Sebagai** Bank Administrator (signer), **saya ingin** memeriksa dan menyetujui registrasi yang diajukan rekan saya, **agar** hanya korporasi yang sah yang masuk ke platform.

**Deskripsi:** Persetujuan langsung mengaktifkan korporasi.  
**Kebutuhan:** FR-REG-002, FR-CHG-003  
**Aturan bisnis:** BR-CORP-001, BR-CORP-002, BR-CORP-015  
**Dependency:** Authority, Identity

**Kriteria Penerimaan:**
- **Given** pengajuan `PENDING` milik maker lain, **When** signer dengan AAL2 menyetujui digest yang ia lihat, **Then** korporasi `ACTIVE`, onboarding dimulai, dan `CorporateRegistered` terkirim.
- **Given** persetujuan gagal di tengah penyimpanan, **When** transaksi basis data dibatalkan, **Then** pengajuan tetap `PENDING` dan tidak ada korporasi yang dibuat.

**Skenario negatif:**
- Maker menyetujui sendiri → `ERR-CCR-002`.
- Token AAL1 → `ERR-CCR-009`.
- Authority tidak tersedia → `ERR-CCR-008`.

## US-CORP-003 — Admin Awal Siap Bekerja
**Sebagai** Corporate Admin, **saya ingin** menerima akun dengan peran yang benar setelah korporasi saya disetujui, **agar** saya dapat langsung mengelola pengguna.

**Deskripsi:** Onboarding berjalan otomatis setelah persetujuan.  
**Kebutuhan:** FR-ONB-001, FR-ONB-002  
**Aturan bisnis:** BR-CORP-005, BR-CORP-006  
**Dependency:** Identity (`CreateInitialAdmins`), Authority (`AssignInitialRoles`), Authentication (kata sandi awal)

**Kriteria Penerimaan:**
- **Given** registrasi dengan dua admin disetujui, **When** onboarding selesai, **Then** kedua identitas ada di Identity, masing-masing memiliki perannya, dan kata sandi awal terkirim.
- **Given** Identity sudah membuat admin tetapi jawabannya tidak sampai, **When** worker mengulang dengan `onboarding_id` yang sama, **Then** tidak ada admin ganda dan `identity_id` yang sama dikembalikan.

**Skenario negatif:**
- Identity belum menerima `CorporateRegistered` → worker mencoba ulang; status tetap `WAITING_IDENTITY`.

## US-CORP-004 — Menangani Onboarding yang Gagal
**Sebagai** Bank Administrator (maker), **saya ingin** mengetahui penyebab kegagalan dan melanjutkannya, **agar** korporasi tidak tertahan setengah jadi.

**Deskripsi:** Dua jalan keluar: lanjutkan langkah yang sama, atau ganti daftar admin.  
**Kebutuhan:** FR-ONB-003, FR-ONB-004  
**Aturan bisnis:** BR-CORP-001, BR-CORP-016  
**Dependency:** Identity, Authority, Notification

**Kriteria Penerimaan:**
- **Given** Identity menolak karena email terpakai, **When** maker mengganti admin dan signer menyetujui, **Then** onboarding kembali `WAITING_IDENTITY` dengan daftar baru.
- **Given** Authority menolak karena peran belum terpasang, **When** masalahnya diperbaiki dan maker melanjutkan, **Then** langkah Authority dijalankan lagi tanpa membuat ulang admin.

**Skenario negatif:**
- Mengganti admin setelah identitasnya dibuat → `ERR-CORP-007`.

## US-CORP-005 — Mencari dan Melihat Korporasi
**Sebagai** Bank Administrator, **saya ingin** menemukan korporasi dan melihat kondisinya, **agar** saya dapat menjawab pertanyaan nasabah.

**Deskripsi:** Daftar dengan filter dan halaman detail.  
**Kebutuhan:** FR-REG-004, FR-PRF-001  
**Aturan bisnis:** BR-CORP-015  
**Dependency:** Authority

**Kriteria Penerimaan:**
- **Given** ada tiga korporasi `SUSPENDED`, **When** saya memfilter status tersebut, **Then** hanya ketiganya yang tampil.

**Skenario negatif:**
- Tanpa izin `corporate.admin.read` → `ERR-CCR-007`.

## US-CORP-006 — Mengubah Data Korporasi
**Sebagai** Bank Administrator (maker), **saya ingin** mengajukan perubahan alamat atau kontak sesuai surat resmi, **agar** data korporasi tetap benar.

**Deskripsi:** Memakai pengajuan `UPDATE_PROFILE`.  
**Kebutuhan:** FR-PRF-002, FR-CHG-001  
**Aturan bisnis:** BR-CORP-007, BR-CORP-013, BR-CORP-014  
**Dependency:** Authority

**Kriteria Penerimaan:**
- **Given** alamat baru diajukan, **When** pengajuan masih `PENDING`, **Then** alamat lama tetap tampil sebagai data yang berlaku.
- **Given** pengajuan disetujui, **When** data diterapkan, **Then** `version` naik satu dan `CorporateUpdated` terkirim tanpa data kontak.

**Skenario negatif:**
- Korporasi masih memiliki pengajuan lain → `ERR-CCR-010`.
- Nilai baru sama dengan nilai lama → `ERR-CORP-010`.

## US-CORP-007 — Melihat Korporasi Sendiri
**Sebagai** Corporate Admin / Corporate SysAdmin, **saya ingin** melihat data, kebijakan, dan limit korporasi saya, **agar** saya tahu batas yang berlaku dan dapat meminta koreksi.

**Deskripsi:** Hanya baca; perubahan diajukan lewat bank pada MVP.  
**Kebutuhan:** FR-PRF-001  
**Aturan bisnis:** BR-CORP-015  
**Dependency:** Authority

**Kriteria Penerimaan:**
- **Given** saya login sebagai admin korporasi A, **When** saya membuka data korporasi, **Then** hanya data korporasi A yang tampil.

**Skenario negatif:**
- Menambahkan `corporate_id` korporasi lain ke request tidak mengubah hasil.

## US-CORP-008 — Menyuspensi Korporasi
**Sebagai** Bank Administrator (maker), **saya ingin** menghentikan sementara akses satu korporasi, **agar** risiko dibatasi selama pemeriksaan.

**Deskripsi:** Alasan wajib dipilih dari kategori yang tersedia.  
**Kebutuhan:** FR-LIF-001  
**Aturan bisnis:** BR-CORP-001, BR-CORP-008  
**Dependency:** Identity, Authentication, Transaction

**Kriteria Penerimaan:**
- **Given** korporasi `ACTIVE`, **When** suspensi disetujui, **Then** status `SUSPENDED` dan `CorporateSuspended` terkirim, sehingga Identity menyuspensi akses penggunanya.

**Skenario negatif:**
- Korporasi sudah `SUSPENDED` → `ERR-CORP-004`.
- Alasan kosong → `ERR-REQUEST-003`.

## US-CORP-009 — Mereaktivasi Korporasi
**Sebagai** Bank Administrator (maker), **saya ingin** mengaktifkan kembali korporasi yang selesai diperiksa, **agar** penggunanya dapat bekerja lagi.

**Deskripsi:** Status pengguna yang disuspensi sendiri tidak berubah.  
**Kebutuhan:** FR-LIF-002  
**Aturan bisnis:** BR-CORP-008  
**Dependency:** Identity

**Kriteria Penerimaan:**
- **Given** korporasi `SUSPENDED` dan satu penggunanya disuspensi Fraud, **When** reaktivasi disetujui, **Then** korporasi `ACTIVE`, sedangkan pengguna tersebut tetap tersuspensi.

**Skenario negatif:**
- Korporasi `CLOSED` → `ERR-CORP-004`.

## US-CORP-010 — Menutup Korporasi
**Sebagai** Bank Administrator (maker), **saya ingin** menutup korporasi yang tidak lagi menjadi nasabah, **agar** tidak ada akses yang tersisa.

**Deskripsi:** Final dan tidak dapat dibatalkan setelah disetujui.  
**Kebutuhan:** FR-LIF-003  
**Aturan bisnis:** BR-CORP-008, BR-CORP-009  
**Dependency:** Identity, Product License, Account Management

**Kriteria Penerimaan:**
- **Given** korporasi `ACTIVE` atau `SUSPENDED`, **When** penutupan disetujui, **Then** status `CLOSED`, `CorporateClosed` terkirim, dan data tetap dapat dilihat bank.
- **Given** onboarding belum selesai, **When** penutupan disetujui, **Then** onboarding menjadi `CANCELLED` dan worker berhenti.

**Skenario negatif:**
- Mengajukan perubahan apa pun setelah ditutup → `ERR-CORP-004`.

## US-CORP-011 — Menetapkan Limit Korporasi
**Sebagai** Bank Administrator (maker), **saya ingin** menetapkan limit per tipe transaksi dan mata uang, **agar** paparan risiko setiap korporasi terkendali.

**Deskripsi:** Daftar limit dikirim lengkap dan menggantikan yang lama.  
**Kebutuhan:** FR-LIM-001  
**Aturan bisnis:** BR-CORP-010, BR-CORP-011  
**Dependency:** Authority

**Kriteria Penerimaan:**
- **Given** limit harian transfer domestik Rp5 miliar, **When** kenaikan menjadi Rp10 miliar disetujui, **Then** pembacaan berikutnya mengembalikan Rp10 miliar dan versi limit naik.

**Skenario negatif:**
- Limit per transaksi Rp6 miliar dengan limit harian Rp5 miliar → `ERR-CORP-008`.

## US-CORP-012 — Memakai Limit Korporasi
**Sebagai** Transaction Module, **saya ingin** mengambil limit yang berlaku, **agar** transaksi yang melampaui batas ditolak.

**Deskripsi:** Transaction membandingkan limit dengan pemakaian miliknya.  
**Kebutuhan:** FR-LIM-002  
**Aturan bisnis:** BR-CORP-010  
**Dependency:** Transaction Module

**Kriteria Penerimaan:**
- **Given** limit untuk `DOMESTIC_TRANSFER` IDR tersedia, **When** `GetCorporateLimit` dipanggil, **Then** limit, versi, dan status korporasi dikembalikan.

**Skenario negatif:**
- Limit belum ditetapkan → `ERR-CORP-009` dan transaksi ditolak.

## US-CORP-013 — Mengatur Kebijakan Korporasi
**Sebagai** Bank Administrator (maker), **saya ingin** mengatur kewajiban MFA dan periode dormansi, **agar** keamanan sesuai profil risiko korporasi.

**Deskripsi:** Berlaku untuk seluruh pengguna korporasi.  
**Kebutuhan:** FR-POL-001, FR-POL-002  
**Aturan bisnis:** BR-CORP-012, BR-CORP-017  
**Dependency:** Identity, Authentication

**Kriteria Penerimaan:**
- **Given** MFA wajib, **When** maker mengajukan untuk mematikannya, **Then** signer melihat peringatan `MFA_WEAKENED` sebelum memutuskan.
- **Given** kebijakan disetujui, **When** Authentication memanggil `GetMfaPolicy`, **Then** nilai baru dikembalikan.

**Skenario negatif:**
- Dormansi 10 hari → `ERR-REQUEST-003`.

## US-CORP-014 — Memeriksa, Menolak, dan Membatalkan
**Sebagai** Bank Administrator, **saya ingin** melihat perbedaan lalu menolak, atau menarik pengajuan saya sendiri, **agar** usulan yang keliru tidak berlaku.

**Deskripsi:** Berlaku untuk semua tipe pengajuan.  
**Kebutuhan:** FR-CHG-002, FR-CHG-004, FR-CHG-005, FR-CHG-006  
**Aturan bisnis:** BR-CORP-001, BR-CORP-007  
**Dependency:** Authority, Notification

**Kriteria Penerimaan:**
- **Given** pengajuan `PENDING`, **When** signer menolak dengan alasan, **Then** status `REJECTED`, maker melihat alasannya, dan data tidak berubah.
- **Given** pengajuan berumur lebih dari 7 hari, **When** signer mencoba menyetujui, **Then** sistem mengembalikan `ERR-CCR-005`.

**Skenario negatif:**
- Orang lain mencoba membatalkan → `ERR-CCR-001`.
- Pengajuan sudah diputuskan → `ERR-CCR-003`.

## US-CORP-015 — Menelusuri Histori
**Sebagai** Bank Administrator, **saya ingin** melihat siapa mengubah apa dan kapan, **agar** pertanyaan auditor dapat dijawab.

**Deskripsi:** Histori mencakup perubahan, keputusan, dan langkah onboarding.  
**Kebutuhan:** FR-AUD-001, FR-AUD-002  
**Aturan bisnis:** BR-CORP-009, BR-CORP-013  
**Dependency:** Audit

**Kriteria Penerimaan:**
- **Given** limit pernah diubah dua kali, **When** histori dibuka, **Then** kedua perubahan tampil dengan maker, signer, alasan, serta nilai sebelum dan sesudah.
- **Given** onboarding selesai 30 hari lalu, **When** pengajuan registrasinya dibuka, **Then** data pribadi admin sudah terhapus, sedangkan peran dan digest masih ada.

**Skenario negatif:**
- Mengubah atau menghapus histori ditolak basis data.

## US-CORP-016 — Mencocokkan Data Korporasi
**Sebagai** Identity Module, **saya ingin** membandingkan proyeksi saya dengan data Corporate, **agar** event yang hilang dapat dideteksi.

**Deskripsi:** Dijalankan setiap hari oleh Identity.  
**Kebutuhan:** FR-INT-001  
**Aturan bisnis:** BR-CORP-014  
**Dependency:** Identity

**Kriteria Penerimaan:**
- **Given** proyeksi Identity tertinggal satu versi, **When** Identity membaca `ListCorporates`, **Then** selisih versi terlihat dan proyeksi dapat diperbaiki.

**Skenario negatif:**
- Pemanggil yang tidak terdaftar ditolak dengan `PERMISSION_DENIED`.

## US-CORP-017 — Menyimpan Draf
**Sebagai** Bank Administrator (maker), **saya ingin** menyimpan formulir registrasi yang belum selesai, **agar** isian saya tidak hilang saat data dari korporasi belum lengkap.

**Deskripsi:** Draf dapat dilanjutkan dari perangkat lain oleh maker yang sama.  
**Kebutuhan:** FR-CHG-007  
**Aturan bisnis:** BR-CORP-013, BR-CORP-018  
**Dependency:** Authority

**Kriteria Penerimaan:**
- **Given** data admin belum lengkap, **When** maker menyimpan draf, **Then** isian tersimpan dan tidak ada pengajuan yang dibuat.
- **Given** draf sudah lengkap, **When** maker mengajukannya, **Then** pengajuan `PENDING` dibuat dan drafnya terhapus.
- **Given** validasi saat mengajukan gagal, **When** sistem menolak pengajuan, **Then** draf tetap tersimpan.

**Skenario negatif:**
- Maker lain membuka draf tersebut → `ERR-CCR-012`.
- Draf diubah dari dua tab → penyimpanan kedua mendapat `ERR-CCR-013`.

## 9.1 Keterlacakan

| Kebutuhan | Prioritas | User story | Aturan bisnis |
|---|---|---|---|
| FR-REG-001 | Must | US-CORP-001 | BR-CORP-003, BR-CORP-004, BR-CORP-005, BR-CORP-006 |
| FR-REG-002 | Must | US-CORP-002 | BR-CORP-001, BR-CORP-010, BR-CORP-015 |
| FR-REG-003 | Must | US-CORP-001 | BR-CORP-003, BR-CORP-004 |
| FR-REG-004 | Must | US-CORP-005 | BR-CORP-015 |
| FR-PRF-001 | Must | US-CORP-005, US-CORP-007 | BR-CORP-013, BR-CORP-015 |
| FR-PRF-002 | Must | US-CORP-006 | BR-CORP-001, BR-CORP-004, BR-CORP-007, BR-CORP-014 |
| FR-ONB-001 | Must | US-CORP-001, US-CORP-003 | BR-CORP-005, BR-CORP-006 |
| FR-ONB-002 | Must | US-CORP-003 | BR-CORP-005, BR-CORP-013, BR-CORP-016 |
| FR-ONB-003 | Must | US-CORP-004 | BR-CORP-016 |
| FR-ONB-004 | Must | US-CORP-004 | BR-CORP-001, BR-CORP-005, BR-CORP-016 |
| FR-LIF-001 | Must | US-CORP-008 | BR-CORP-001, BR-CORP-008 |
| FR-LIF-002 | Must | US-CORP-009 | BR-CORP-001, BR-CORP-008 |
| FR-LIF-003 | Must | US-CORP-010 | BR-CORP-001, BR-CORP-008, BR-CORP-009 |
| FR-LIM-001 | Must | US-CORP-011 | BR-CORP-001, BR-CORP-010, BR-CORP-011 |
| FR-LIM-002 | Must | US-CORP-012 | BR-CORP-010 |
| FR-POL-001 | Must | US-CORP-013 | BR-CORP-001, BR-CORP-012, BR-CORP-017 |
| FR-POL-002 | Must | US-CORP-013 | BR-CORP-017 |
| FR-CHG-001 | Must | US-CORP-001, US-CORP-006 | BR-CORP-001, BR-CORP-002, BR-CORP-007, BR-CORP-015 |
| FR-CHG-002 | Must | US-CORP-014 | BR-CORP-013, BR-CORP-015 |
| FR-CHG-003 | Must | US-CORP-002 | BR-CORP-001, BR-CORP-002, BR-CORP-014, BR-CORP-015 |
| FR-CHG-004 | Must | US-CORP-014 | BR-CORP-001, BR-CORP-015 |
| FR-CHG-005 | Must | US-CORP-014 | BR-CORP-007 |
| FR-CHG-006 | Must | US-CORP-014 | BR-CORP-007 |
| FR-CHG-007 | Should | US-CORP-017 | BR-CORP-013, BR-CORP-018 |
| FR-INT-001 | Must | US-CORP-016 | BR-CORP-013, BR-CORP-014 |
| FR-AUD-001 | Must | US-CORP-015 | BR-CORP-009, BR-CORP-013 |
| FR-AUD-002 | Should | US-CORP-015 | BR-CORP-013 |

---

# 10. Arsitektur

Gaya arsitektur, teknologi, struktur direktori, dan jaringan mengikuti §2, §3, dan §5 Konvensi Platform. Bagian ini hanya memuat hal yang khusus Corporate.

## 10.1 System Context Diagram

```mermaid
flowchart LR
    BA(["Bank Administrator"])
    CA(["Corporate Admin / SysAdmin"])
    CO["Corporate Service"]
    PLAT["Modul platform lain<br/>Identity, Authority, Authentication, Transaction"]
    SUP["Modul pendukung<br/>Notification, Audit"]
    BA -->|"kelola korporasi"| CO
    CA -->|"lihat korporasi sendiri"| CO
    CO <-->|"onboarding, status, limit, kebijakan"| PLAT
    CO -->|"event"| SUP
```

## 10.2 Container Diagram

```mermaid
flowchart TB
    BPB["Bank Administration Portal BFF<br/>(Laravel)"]
    CPB["Corporate Portal BFF<br/>(Next.js)"]
    KG["Kong"]
    subgraph CORP["Corporate Service"]
        API["Corporate Service (Go)<br/>REST + gRPC + worker"]
        DB[("PostgreSQL<br/>corporate")]
    end
    RD[("Redis")]
    KF{{"Kafka"}}
    IDS["Identity Service"]
    AZS["Authority Service"]
    BPB --> KG
    CPB --> KG
    KG -->|REST| API
    API --> DB
    API -->|"katalog respons"| RD
    API -->|outbox relay| KF
    API -->|gRPC| IDS
    API -->|gRPC| AZS
```

Tidak ada komponen infrastruktur baru: seluruhnya sudah ada di Konvensi Platform.

## 10.3 Component Diagram

```mermaid
flowchart TB
    subgraph D["delivery"]
        H["REST handler"]
        G["gRPC handler"]
        S["scheduler, onboarding worker"]
    end
    subgraph U["usecase"]
        U1["pengajuan dan keputusan"]
        U2["kemajuan onboarding"]
        U3["baca korporasi, limit, kebijakan"]
    end
    subgraph M["domain"]
        M1["Corporate, CorporateLimitSet"]
        M2["CorporateOnboarding"]
        M3["CorporateChangeRequest"]
    end
    subgraph R["repository"]
        R1["postgres, outbox"]
        R2["grpcclient: Identity, Authority"]
        R3["crypto"]
    end
    H --> U1
    H --> U3
    G --> U3
    S --> U1
    S --> U2
    U1 --> M1
    U1 --> M2
    U1 --> M3
    U2 --> M2
    U3 --> M1
    U1 --> R1
    U1 --> R2
    U1 --> R3
    U2 --> R1
    U2 --> R2
    U3 --> R1
```

Panah dari use case ke repository melewati port; domain tidak mengenal adapter.

## 10.4 Service Dependency Diagram

```mermaid
flowchart LR
    AU["Authentication"] -->|GetMfaPolicy| CO["Corporate"]
    TX["Transaction"] -->|"GetCorporate, GetCorporateLimit"| CO
    CO -->|"ValidateInitialAdmins, CreateInitialAdmins"| ID["Identity"]
    CO -->|"CheckPermission, AssignInitialRoles"| AZ["Authority"]
    ID -->|"ListCorporates (harian)"| CO
    ID -->|CheckPermission| AZ
```

Corporate dan Identity saling memanggil, tetapi tidak pernah dalam satu request: panggilan Identity ke Corporate hanya rekonsiliasi harian. Jalur login hanya bergantung pada `GetMfaPolicy`, yang memiliki cache dan nilai cadangan.

## 10.5 Konsistensi, Kegagalan, dan Idempotensi

| Kebutuhan | Pendekatan |
|---|---|
| Persetujuan dan penerapan | Satu transaksi basis data; konsistensi kuat |
| Penyebaran status dan limit | Outbox dan Kafka; eventual consistency |
| Onboarding | Saga dengan orkestrasi: kemajuan disimpan setelah setiap langkah, tanpa transaksi terdistribusi |
| Panggilan ke modul lain | Dilakukan di luar transaksi basis data agar lock tidak menunggu jaringan |
| Panggilan ulang onboarding | `onboarding_id` sebagai kunci idempotensi; penerima mengembalikan hasil yang sama |
| Pengajuan ganda | Satu pengajuan `PENDING` per `lock_key`, ditegakkan unique index |
| Worker di beberapa instance | `SELECT … FOR UPDATE SKIP LOCKED` dengan masa sewa |
| Kompensasi | Tidak ada pembatalan otomatis: admin yang sudah dibuat tidak dihapus, onboarding dilanjutkan setelah diperbaiki |

Observabilitas mengikuti Konvensi Platform; metrik khusus ada di §17.1.

---

# 11. Desain REST API dan Kontrak Internal

Kontrak respons mengikuti §7 Konvensi Platform: galat bisnis memakai HTTP 200 dan seluruh skalar bertipe string. Kecuali disebutkan lain, aturan berikut berlaku untuk semua endpoint:

- **Header:** `Authorization: Bearer <token>` ke Kong; service menerima `X-Authenticated-User`. `Content-Type: application/json` untuk body.
- **Status HTTP:** 200 untuk sukses dan galat bisnis; 401 bila konteks pengguna tidak sah; 429 dan 5xx sesuai Konvensi Platform.
- **Galat umum:** `ERR-CCR-007`, `ERR-CCR-008`, `ERR-REQUEST-*` tidak diulang di tabel.

## 11.1 Izin dan Kode Galat

| Izin | Diberikan kepada |
|---|---|
| `corporate.admin.read` | Bank Administrator |
| `corporate.change.submit` | Bank Administrator (maker) |
| `corporate.change.approve` | Bank Administrator (signer) |
| `corporate.profile.read` | Corporate Admin, Corporate SysAdmin |

| Kode | Arti |
|---|---|
| `ERR-CORP-001` | Korporasi tidak ditemukan |
| `ERR-CORP-002` | Company Code sudah atau pernah dipakai |
| `ERR-CORP-003` | NPWP sudah terdaftar pada korporasi lain |
| `ERR-CORP-004` | Status korporasi tidak mengizinkan aksi ini |
| `ERR-CORP-005` | Komposisi admin awal tidak memenuhi syarat |
| `ERR-CORP-006` | Admin awal ditolak Identity; rincian di `data.violations` |
| `ERR-CORP-007` | Status onboarding tidak mengizinkan aksi ini |
| `ERR-CORP-008` | Limit tidak valid |
| `ERR-CORP-009` | Limit belum ditetapkan |
| `ERR-CORP-010` | Tidak ada perbedaan dengan data yang berlaku |
| `ERR-CCR-001` | Pengajuan tidak ditemukan |
| `ERR-CCR-002` | Maker tidak dapat memutuskan pengajuannya sendiri |
| `ERR-CCR-003` | Pengajuan tidak lagi `PENDING` |
| `ERR-CCR-004` | Digest tidak cocok dengan isi pengajuan |
| `ERR-CCR-005` | Pengajuan kedaluwarsa |
| `ERR-CCR-006` | Pengajuan usang karena data yang berlaku sudah berubah |
| `ERR-CCR-007` | Tidak berwenang |
| `ERR-CCR-008` | Pemeriksaan izin tidak tersedia; coba lagi |
| `ERR-CCR-009` | Diperlukan MFA (AAL2) |
| `ERR-CCR-010` | Subjek masih memiliki pengajuan `PENDING` |
| `ERR-CCR-011` | Pemeriksaan admin ke Identity tidak tersedia; coba lagi |
| `ERR-CCR-012` | Draf tidak ditemukan atau bukan milik pemanggil |
| `ERR-CCR-013` | `revision` draf tertinggal |

## 11.2 API Bank Administrator

Hanya menerima token ber-`aud` Bank Administration Portal. Seluruh path berawalan `/api/v1/corporate/admin`.

| ID | Method dan path | Tujuan | Izin | Galat khusus |
|---|---|---|---|---|
| API-CORP-01 | `GET /corporates` | Daftar. Query: `name`, `company_code`, `cif_number`, `status`, `onboarding_status`, `page`, `page_size` (maks. 100) | `corporate.admin.read` | — |
| API-CORP-02 | `GET /corporates/{corporate_id}` | Detail, kebijakan, limit, dan pengajuan terbuka | `corporate.admin.read` | `ERR-CORP-001` |
| API-CORP-03 | `GET /corporates/{corporate_id}/history` | Histori. Query: `page`, `page_size` | `corporate.admin.read` | `ERR-CORP-001` |
| API-CORP-04 | `GET /corporates/{corporate_id}/onboarding` | Kemajuan onboarding | `corporate.admin.read` | `ERR-CORP-001` |
| API-CORP-05 | `POST /corporates/{corporate_id}/onboarding/resume` | Melanjutkan langkah yang gagal. Body `{}` | `corporate.change.submit` | `ERR-CORP-001`, `ERR-CORP-007` |
| API-CORP-06 | `POST /change-requests` | Mengajukan perubahan | `corporate.change.submit` | `ERR-CORP-001..008`, `ERR-CORP-010`, `ERR-CCR-010..013` |
| API-CORP-07 | `GET /change-requests` | Daftar pengajuan. Query: `status`, `request_type`, `corporate_id`, `mine`, `actionable`, `page`, `page_size` | `corporate.admin.read` | — |
| API-CORP-08 | `GET /change-requests/{request_id}` | Isi, perbedaan, peringatan, dan digest | `corporate.admin.read` | `ERR-CCR-001` |
| API-CORP-09 | `POST /change-requests/{request_id}/approve` | Menyetujui dan menerapkan | `corporate.change.approve` | `ERR-CCR-001..006`, `ERR-CCR-009`, `ERR-CCR-011`, `ERR-CORP-006` |
| API-CORP-10 | `POST /change-requests/{request_id}/reject` | Menolak. Body: `reason` | `corporate.change.approve` | `ERR-CCR-001..003`, `ERR-CCR-005`, `ERR-CCR-009` |
| API-CORP-11 | `POST /change-requests/{request_id}/cancel` | Membatalkan. Body `{}` | `corporate.change.submit` | `ERR-CCR-001`, `ERR-CCR-003` |

### Draf

| ID | Method dan path | Tujuan | Izin | Galat khusus |
|---|---|---|---|---|
| API-CORP-13 | `POST /change-request-drafts` | Membuat draf | `corporate.change.submit` | — |
| API-CORP-14 | `GET /change-request-drafts` | Daftar draf milik pemanggil. Query: `page`, `page_size` | `corporate.change.submit` | — |
| API-CORP-15 | `GET /change-request-drafts/{draft_id}` | Isi draf | `corporate.change.submit` | `ERR-CCR-012` |
| API-CORP-16 | `PUT /change-request-drafts/{draft_id}` | Mengganti isi draf | `corporate.change.submit` | `ERR-CCR-012`, `ERR-CCR-013` |
| API-CORP-17 | `POST /change-request-drafts/{draft_id}/discard` | Membuang draf. Body `{}` | `corporate.change.submit` | `ERR-CCR-012` |

Body API-CORP-13 dan 16 sama dengan API-CORP-06, tetapi field boleh kosong; API-CORP-16 menambahkan `revision`. Untuk mengajukan draf, API-CORP-06 dipanggil dengan isi lengkap ditambah `draft_id` dan `draft_revision`.

**API-CORP-16 — Request:**
```json
{
  "revision": "2",
  "request_type": "REGISTER_CORPORATE",
  "corporate_id": "",
  "reason": "",
  "reference_document": "",
  "payload": { "corporate": { "company_code": "ACME01", "legal_name": "PT Acme Nusantara" } }
}
```
**Response 200 (`data`):**
```json
{ "draft_id": "9d2e4f60-1a7b-4c35-8e90-2b3c4d5e6f04", "revision": "3", "updated_at": "2026-12-26T02:40:00Z" }
```

### Tipe pengajuan

| `request_type` | `corporate_id` | Isi `payload` | `reference_document` |
|---|---|---|---|
| `REGISTER_CORPORATE` | Kosong | `corporate`, `policy`, `limits`, `initial_admins` | Wajib |
| `UPDATE_PROFILE` | Wajib | `corporate` lengkap tanpa `company_code` | Wajib |
| `UPDATE_POLICY` | Wajib | `policy` | Opsional |
| `UPDATE_LIMITS` | Wajib | `limits` | Opsional |
| `SUSPEND_CORPORATE` | Wajib | `reason_category` (`COMPLIANCE`, `CORPORATE_REQUEST`, `BANK_DECISION`) | Opsional |
| `REACTIVATE_CORPORATE` | Wajib | `{}` | Opsional |
| `CLOSE_CORPORATE` | Wajib | `{}` | Wajib |
| `CORRECT_INITIAL_ADMINS` | Wajib | `initial_admins` | Wajib |

### API-CORP-06 — POST /api/v1/corporate/admin/change-requests
**Validasi:** `reason` 1–500 karakter; NPWP 16 digit; email dan ponsel (E.164) valid; nominal desimal positif maks. 2 angka di belakang koma; `role` awal salah satu dari `corporate_admin`, `corporate_sysadmin`.
**Request:**
```json
{
  "request_type": "REGISTER_CORPORATE",
  "corporate_id": "",
  "reason": "Nasabah baru cash management",
  "reference_document": "ONB/2026/12/00123",
  "payload": {
    "corporate": {
      "company_code": "ACME01",
      "legal_name": "PT Acme Nusantara",
      "tax_id": "0012345678901000",
      "registration_number": "9120001234567",
      "cif_number": "1000234567",
      "addresses": [
        {
          "type": "REGISTERED",
          "street": "Jl. Jenderal Sudirman Kav. 1",
          "city": "Jakarta Selatan",
          "province": "DKI Jakarta",
          "postal_code": "12190",
          "country": "ID"
        }
      ],
      "contacts": [
        {
          "role": "PRIMARY",
          "name": "Dewi Lestari",
          "email": "dewi@acme.example",
          "phone": "+6281200000001"
        }
      ]
    },
    "policy": { "mfa_required": "true", "required_signers": "1", "dormancy_days": "90" },
    "limits": [
      {
        "transaction_type": "DOMESTIC_TRANSFER",
        "currency": "IDR",
        "per_transaction": "1000000000.00",
        "daily": "5000000000.00"
      }
    ],
    "initial_admins": [
      {
        "ref": "A1",
        "username": "budi.santoso",
        "full_name": "Budi Santoso",
        "position": "Finance Manager",
        "email": "budi@acme.example",
        "phone": "+6281200000002",
        "role": "corporate_admin"
      },
      {
        "ref": "A2",
        "username": "sari.wijaya",
        "full_name": "Sari Wijaya",
        "position": "Finance Director",
        "email": "sari@acme.example",
        "phone": "+6281200000003",
        "role": "corporate_sysadmin"
      }
    ]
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
    "request_id": "0f4b6c1e-1c1d-4a53-9a35-6a3c7e2d1b01",
    "status": "PENDING",
    "content_digest": "sha256:7c1d9a4e2b6f8035c1e4a7d0b3f6928e5c8b1d4f7a0e3c6b9d2f5a8e1c4b7d0a",
    "expires_at": "2027-01-02T03:00:00Z"
  }
}
```
**Response 200 (galat):**
```json
{
  "code": "ERR-CORP-006",
  "code_client": "06",
  "title": "Initial Admin Not Accepted",
  "detail": "One or more initial admins cannot be registered.",
  "type": "https://corporate.bank.com/errors/ERR-CORP-006",
  "instance": "/api/v1/corporate/admin/change-requests",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "data": { "violations": [ { "ref": "A2", "field": "email", "reason": "ALREADY_USED" } ] }
}
```

### API-CORP-02 — GET /api/v1/corporate/admin/corporates/{corporate_id}
**Response 200 (`data`):**
```json
{
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "company_code": "ACME01",
  "legal_name": "PT Acme Nusantara",
  "tax_id": "0012345678901000",
  "registration_number": "9120001234567",
  "cif_number": "1000234567",
  "status": "ACTIVE",
  "suspension_reason": "",
  "onboarding_status": "COMPLETED",
  "policy": { "mfa_required": "true", "required_signers": "1", "dormancy_days": "90" },
  "limits": [
    {
      "transaction_type": "DOMESTIC_TRANSFER",
      "currency": "IDR",
      "per_transaction": "1000000000.00",
      "daily": "5000000000.00"
    }
  ],
  "limits_version": "1",
  "addresses": [
    {
      "type": "REGISTERED",
      "street": "Jl. Jenderal Sudirman Kav. 1",
      "city": "Jakarta Selatan",
      "province": "DKI Jakarta",
      "postal_code": "12190",
      "country": "ID"
    }
  ],
  "contacts": [
    { "role": "PRIMARY", "name": "Dewi Lestari", "email": "dewi@acme.example", "phone": "+6281200000001" }
  ],
  "open_request_id": "",
  "version": "1",
  "created_at": "2026-12-26T04:10:00Z"
}
```

### API-CORP-04 — GET /api/v1/corporate/admin/corporates/{corporate_id}/onboarding
**Response 200 (`data`):**
```json
{
  "onboarding_id": "b7f0c9d2-3e4a-4c8b-8d10-5a6e7f8c9d02",
  "status": "ACTION_REQUIRED",
  "failed_step": "IDENTITY",
  "failure_code": "ALREADY_USED",
  "failures": [ { "ref": "A2", "field": "email" } ],
  "admins": [
    { "ref": "A1", "role": "corporate_admin", "identity_id": "", "role_assigned": "false" },
    { "ref": "A2", "role": "corporate_sysadmin", "identity_id": "", "role_assigned": "false" }
  ],
  "updated_at": "2026-12-26T04:11:00Z"
}
```

### API-CORP-08 — GET /api/v1/corporate/admin/change-requests/{request_id}
**Response 200 (`data`):**
```json
{
  "request_id": "3a9e5d70-8b2c-4f61-9c4d-7e1f2a3b4c03",
  "request_type": "UPDATE_POLICY",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "status": "PENDING",
  "reason": "Permintaan korporasi",
  "reference_document": "SRT/2026/12/0045",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "submitted_at": "2026-12-26T05:00:00Z",
  "expires_at": "2027-01-02T05:00:00Z",
  "base_version": "1",
  "content_digest": "sha256:1b4e7a0d3c6f9258e1b4d7a0c3f6e9b2d5a8c1f4e7b0d3a6c9f2e5b8a1d4c7f0",
  "changes": [ { "path": "policy.mfa_required", "before": "true", "after": "false" } ],
  "warnings": [ { "code": "MFA_WEAKENED" } ]
}
```

### API-CORP-09 — POST /api/v1/corporate/admin/change-requests/{request_id}/approve
**Validasi:** `content_digest` wajib dan harus sama dengan digest yang ditampilkan kepada signer.
**Request:**
```json
{ "content_digest": "sha256:1b4e7a0d3c6f9258e1b4d7a0c3f6e9b2d5a8c1f4e7b0d3a6c9f2e5b8a1d4c7f0" }
```
**Response 200 (`data`):**
```json
{
  "request_id": "3a9e5d70-8b2c-4f61-9c4d-7e1f2a3b4c03",
  "status": "APPROVED",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "corporate_version": "2",
  "applied_at": "2026-12-26T06:00:00Z"
}
```

### Contoh body lainnya
**API-CORP-06, `UPDATE_LIMITS`:**
```json
{
  "request_type": "UPDATE_LIMITS",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "reason": "Kenaikan volume pembayaran",
  "reference_document": "",
  "payload": {
    "limits": [
      {
        "transaction_type": "DOMESTIC_TRANSFER",
        "currency": "IDR",
        "per_transaction": "1000000000.00",
        "daily": "10000000000.00"
      }
    ]
  }
}
```
**API-CORP-10:**
```json
{ "reason": "NPWP tidak sesuai dokumen" }
```

Daftar (API-CORP-01, 03, 07) mengembalikan `items`, `page`, `page_size`, dan `total`. Item daftar memuat ringkasan tanpa kontak pribadi. API-CORP-05, 10, dan 11 mengembalikan ID dan status terbaru.

## 11.3 API Corporate Portal

Hanya menerima token yang memiliki `corporate_id`. Tidak ada parameter korporasi.

| ID | Method dan path | Tujuan | Izin | Galat khusus |
|---|---|---|---|---|
| API-CORP-12 | `GET /api/v1/corporate/me` | Profil, status, kebijakan, dan limit korporasi sendiri | `corporate.profile.read` | `ERR-CORP-001` |

Isi `data` sama dengan API-CORP-02, tanpa `cif_number`, `open_request_id`, `onboarding_status`, dan keterangan suspensi.

## 11.4 Kontrak gRPC yang Disediakan (`probopass.corporate.v1.InternalCorporateService`)

| RPC | Pemanggil | Request | Response | Galat |
|---|---|---|---|---|
| `GetMfaPolicy` | Authentication | `corporate_id` | `mfa_required`, `version` | `ERR-CORP-001` |
| `GetCorporate` | Transaction | `corporate_id` | `corporate_id`, `company_code`, `legal_name`, `status`, `version` | `ERR-CORP-001` |
| `GetCorporateLimit` | Transaction | `corporate_id`, `transaction_type`, `currency` | `corporate_status`, `per_transaction`, `daily`, `limits_version` | `ERR-CORP-001`, `ERR-CORP-009` |
| `ListCorporates` | Identity | `cursor`, `page_size` | `items` (isi sama dengan payload §13.2), `next_cursor` | — |

Nominal dikirim sebagai string desimal. Pemanggil baru, misalnya Product License, ditambahkan saat PRD-nya menetapkan kebutuhan itu.

## 11.5 Kontrak gRPC yang Dibutuhkan

| RPC | Pemilik | Request | Response | Status |
|---|---|---|---|---|
| `CheckPermission` | Authority | `identity_id`, `action`, `corporate_id`, `attributes` | izinkan / tolak | [C] |
| `AssignInitialRoles` | Authority | `onboarding_id`, `corporate_id`, `assignments[]` (`identity_id`, `role`), `maker_identity_id`, `signer_identity_id` | sukses, aman diulang; `IDENTITY_NOT_PROJECTED` dapat diulang | [P], PRD Authority |
| `ValidateInitialAdmins` | Identity | `company_code`, `admins[]` | `violations[]` | [P], §11.5 PRD Identity |
| `CreateInitialAdmins` | Identity | `onboarding_id`, `corporate_id`, `admins[]`, `reference_document`, `maker_identity_id`, `signer_identity_id` | `ref` → `identity_id`; `CORPORATE_NOT_PROJECTED` dapat diulang | [P], §11.5 PRD Identity |

`ValidateInitialAdmins` hanya pemeriksaan awal dan tidak memesan username atau email. Keputusan akhir tetap ada pada `CreateInitialAdmins`.

---

# 12. Desain Basis Data

## 12.1 Prinsip Desain

- Basis data PostgreSQL khusus Corporate Service; modul lain tidak mengaksesnya.
- UUID sebagai primary key; foreign key hanya di dalam basis data ini. ID dari modul lain disimpan sebagai nilai biasa.
- Kolom berakhiran `_enc` dienkripsi oleh service dengan AES-256-GCM karena memuat data pribadi (§16.3).
- Tidak ada hard delete pada korporasi, pengajuan, onboarding, dan histori; hanya draf yang dihapus permanen. Alamat, kontak, dan limit diganti utuh; nilai lamanya ada di pengajuan.
- `version` untuk optimistic locking, dan row lock saat keputusan.

## 12.2 Kepemilikan Data

| Data | Tabel |
|---|---|
| Korporasi, status, kebijakan | `corporates` |
| Alamat dan kontak | `corporate_addresses`, `corporate_contacts` |
| Limit | `corporate_limit_sets`, `corporate_limits` |
| Onboarding | `corporate_onboardings`, `corporate_onboarding_admins` |
| Pengajuan dan histori | `change_requests`, `change_request_drafts`, `corporate_history` |
| Outbox dan katalog respons | `outbox`, `rc_feature`, `rc_general` (§7.4 dan §9 Konvensi Platform) |

Modul ini tidak mengonsumsi event pada MVP, sehingga `processed_events` belum diperlukan.

## 12.3 Definisi Tabel

### change_requests
**Tujuan:** seluruh pengajuan dual control. **Invarian:** signer berbeda dari maker; satu `PENDING` per `lock_key`; penolakan memiliki alasan.

```sql
CREATE TABLE change_requests (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_type        VARCHAR(32) NOT NULL CHECK (request_type IN (
                            'REGISTER_CORPORATE', 'UPDATE_PROFILE', 'UPDATE_POLICY', 'UPDATE_LIMITS',
                            'SUSPEND_CORPORATE', 'REACTIVATE_CORPORATE', 'CLOSE_CORPORATE',
                            'CORRECT_INITIAL_ADMINS')),
    corporate_id        UUID,                    -- NULL untuk registrasi yang belum disetujui
    lock_key            VARCHAR(64) NOT NULL,    -- corporate_id, atau 'code:' + Company Code untuk registrasi
    base_version        BIGINT,                  -- versi korporasi, atau versi limit untuk UPDATE_LIMITS, saat diajukan
    before_enc          BYTEA,
    after_enc           BYTEA NOT NULL,          -- isi pengajuan tanpa admin awal
    initial_admins_enc  BYTEA,                   -- dikosongkan sesuai FR-AUD-002
    summary             JSONB NOT NULL DEFAULT '{}',  -- field yang berubah tanpa data pribadi
    content_digest      VARCHAR(80) NOT NULL,
    reason              VARCHAR(500) NOT NULL,
    reference_document  VARCHAR(128) NOT NULL DEFAULT '',
    status              VARCHAR(16) NOT NULL DEFAULT 'PENDING' CHECK (status IN (
                            'PENDING', 'APPROVED', 'REJECTED', 'CANCELLED', 'EXPIRED', 'STALE')),
    maker_id            UUID NOT NULL,           -- referensi Identity, bukan foreign key
    submitted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ NOT NULL,
    signer_id           UUID,
    decided_at          TIMESTAMPTZ,
    decision_reason     VARCHAR(500),
    CHECK (request_type = 'REGISTER_CORPORATE' OR (corporate_id IS NOT NULL AND base_version IS NOT NULL)),
    CHECK (status NOT IN ('APPROVED', 'REJECTED') OR (signer_id IS NOT NULL AND signer_id <> maker_id)),
    CHECK (status <> 'REJECTED' OR decision_reason IS NOT NULL)
);
CREATE UNIQUE INDEX uq_change_pending ON change_requests(lock_key) WHERE status = 'PENDING';
CREATE INDEX idx_change_corporate ON change_requests(corporate_id, submitted_at DESC);
CREATE INDEX idx_change_status ON change_requests(status, submitted_at DESC);
CREATE INDEX idx_change_expiry ON change_requests(expires_at) WHERE status = 'PENDING';
```

### corporates
**Tujuan:** identitas, status, dan kebijakan korporasi. **Invarian:** Company Code unik selamanya; NPWP unik di antara yang belum ditutup; alasan hanya saat `SUSPENDED`.

```sql
CREATE TABLE corporates (
    id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_code         VARCHAR(16) NOT NULL UNIQUE CHECK (company_code ~ '^[A-Z0-9]{4,16}$'),
    legal_name           VARCHAR(200) NOT NULL,
    tax_id               VARCHAR(16) NOT NULL CHECK (tax_id ~ '^[0-9]{16}$'),
    registration_number  VARCHAR(64) NOT NULL,
    cif_number           VARCHAR(32) NOT NULL,
    status               VARCHAR(16) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN ('ACTIVE', 'SUSPENDED', 'CLOSED')),
    suspension_category  VARCHAR(32) CHECK (suspension_category IN ('COMPLIANCE', 'CORPORATE_REQUEST', 'BANK_DECISION')),
    status_changed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    mfa_required         BOOLEAN NOT NULL DEFAULT TRUE,
    required_signers     INT NOT NULL DEFAULT 1 CHECK (required_signers = 1),
    dormancy_days        INT NOT NULL DEFAULT 90 CHECK (dormancy_days BETWEEN 30 AND 365),
    version              BIGINT NOT NULL DEFAULT 1,
    created_by_request   UUID NOT NULL UNIQUE REFERENCES change_requests(id),
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK ((status = 'SUSPENDED') = (suspension_category IS NOT NULL))
);
CREATE UNIQUE INDEX uq_corporates_tax_id ON corporates(tax_id) WHERE status <> 'CLOSED';
CREATE INDEX idx_corporates_name ON corporates(lower(legal_name) text_pattern_ops);
CREATE INDEX idx_corporates_cif ON corporates(cif_number);
CREATE INDEX idx_corporates_status ON corporates(status, id);
```

### change_request_drafts
**Tujuan:** isian yang belum diajukan. Dipisahkan dari `change_requests` karena boleh belum lengkap dan boleh dihapus permanen.

```sql
CREATE TABLE change_request_drafts (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    maker_id      UUID NOT NULL,
    request_type  VARCHAR(32) NOT NULL,
    corporate_id  UUID REFERENCES corporates(id),
    content_enc   BYTEA NOT NULL,
    revision      INT NOT NULL DEFAULT 1,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_drafts_maker ON change_request_drafts(maker_id, updated_at DESC);
CREATE INDEX idx_drafts_cleanup ON change_request_drafts(updated_at);
```

### corporate_addresses, corporate_contacts
**Tujuan:** alamat dan orang yang dihubungi bank. Kewajiban memiliki alamat terdaftar dan kontak utama diperiksa di domain.

```sql
CREATE TABLE corporate_addresses (
    corporate_id  UUID NOT NULL REFERENCES corporates(id),
    address_type  VARCHAR(16) NOT NULL CHECK (address_type IN ('REGISTERED', 'CORRESPONDENCE')),
    street        VARCHAR(255) NOT NULL,
    city          VARCHAR(100) NOT NULL,
    province      VARCHAR(100) NOT NULL,
    postal_code   VARCHAR(16) NOT NULL,
    country       CHAR(2) NOT NULL DEFAULT 'ID',
    PRIMARY KEY (corporate_id, address_type)
);

CREATE TABLE corporate_contacts (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id  UUID NOT NULL REFERENCES corporates(id),
    contact_role  VARCHAR(16) NOT NULL CHECK (contact_role IN ('PRIMARY', 'FINANCE', 'TECHNICAL')),
    name_enc      BYTEA NOT NULL,
    email_enc     BYTEA NOT NULL,
    phone_enc     BYTEA NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contacts_corporate ON corporate_contacts(corporate_id);
```

### corporate_limit_sets, corporate_limits
**Tujuan:** limit yang berlaku beserta versinya. **Invarian:** satu limit per tipe transaksi dan mata uang; limit per transaksi tidak melebihi harian.

```sql
CREATE TABLE corporate_limit_sets (
    corporate_id  UUID PRIMARY KEY REFERENCES corporates(id),
    version       BIGINT NOT NULL DEFAULT 1,
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE corporate_limits (
    corporate_id      UUID NOT NULL REFERENCES corporate_limit_sets(corporate_id),
    transaction_type  VARCHAR(64) NOT NULL,      -- kode milik Transaction (OQ-08 PRD Workflow)
    currency          CHAR(3) NOT NULL,
    per_transaction   NUMERIC(20,2) NOT NULL CHECK (per_transaction > 0),
    daily             NUMERIC(20,2) NOT NULL,
    PRIMARY KEY (corporate_id, transaction_type, currency),
    CHECK (daily >= per_transaction)
);
```

### corporate_onboardings, corporate_onboarding_admins
**Tujuan:** kemajuan onboarding. `source_request_id` menunjuk pengajuan yang memuat daftar admin yang berlaku. **Invarian:** satu onboarding per korporasi; langkah gagal hanya terisi saat `ACTION_REQUIRED`.

```sql
CREATE TABLE corporate_onboardings (
    id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id       UUID NOT NULL UNIQUE REFERENCES corporates(id),
    source_request_id  UUID NOT NULL REFERENCES change_requests(id),
    status             VARCHAR(20) NOT NULL DEFAULT 'WAITING_IDENTITY' CHECK (status IN (
                           'WAITING_IDENTITY', 'WAITING_AUTHORITY', 'ACTION_REQUIRED', 'COMPLETED', 'CANCELLED')),
    failed_step        VARCHAR(16) CHECK (failed_step IN ('IDENTITY', 'AUTHORITY')),
    failure            JSONB,                     -- kode dan ref admin, tanpa data pribadi
    attempt_count      INT NOT NULL DEFAULT 0,
    next_attempt_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at       TIMESTAMPTZ,
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK ((status = 'ACTION_REQUIRED') = (failed_step IS NOT NULL)),
    CHECK ((status = 'COMPLETED') = (completed_at IS NOT NULL))
);
CREATE INDEX idx_onboarding_due ON corporate_onboardings(next_attempt_at)
    WHERE status IN ('WAITING_IDENTITY', 'WAITING_AUTHORITY');

CREATE TABLE corporate_onboarding_admins (
    onboarding_id     UUID NOT NULL REFERENCES corporate_onboardings(id),
    admin_ref         VARCHAR(8) NOT NULL,
    initial_role      VARCHAR(32) NOT NULL CHECK (initial_role IN ('corporate_admin', 'corporate_sysadmin')),
    identity_id       UUID UNIQUE,                -- diisi setelah Identity membuatnya
    role_assigned_at  TIMESTAMPTZ,
    PRIMARY KEY (onboarding_id, admin_ref),
    CHECK (role_assigned_at IS NULL OR identity_id IS NOT NULL)
);
```

### corporate_history
**Tujuan:** jejak append-only. `UPDATE` dan `DELETE` ditolak lewat hak akses basis data.

```sql
CREATE TABLE corporate_history (
    id            BIGSERIAL PRIMARY KEY,
    corporate_id  UUID NOT NULL REFERENCES corporates(id),
    request_id    UUID REFERENCES change_requests(id),
    action        VARCHAR(40) NOT NULL,
    actor_id      UUID,                           -- NULL untuk sistem
    summary       JSONB NOT NULL DEFAULT '{}',    -- tanpa data pribadi
    occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_history_corporate ON corporate_history(corporate_id, id DESC);
```

## 12.4 ERD

```mermaid
erDiagram
    change_requests ||--o| corporates : "membuat"
    corporates ||--|{ corporate_addresses : "memiliki"
    corporates ||--|{ corporate_contacts : "memiliki"
    corporates ||--|| corporate_limit_sets : "memiliki"
    corporate_limit_sets ||--o{ corporate_limits : "memuat"
    corporates ||--|| corporate_onboardings : "memiliki"
    corporate_onboardings ||--|{ corporate_onboarding_admins : "memuat"
    change_requests ||--o{ corporate_onboardings : "sumber admin"
    corporates ||--o{ corporate_history : "mencatat"
    corporates |o--o{ change_request_drafts : "dirujuk"
    change_requests ||--o{ corporate_history : "dirujuk"
```

`change_requests.corporate_id` sengaja bukan foreign key: registrasi diajukan sebelum korporasinya ada, dan nilainya diisi saat disetujui.

## 12.5 Referensi Lintas Service

| Referensi | Pemilik | Cara menjaga |
|---|---|---|
| `maker_id`, `signer_id` | Identity | Dari `X-Authenticated-User`, tidak pernah dari body |
| `corporate_onboarding_admins.identity_id` | Identity | Dari jawaban `CreateInitialAdmins` |
| `transaction_type` | Transaction | Format diperiksa; keberadaan kode belum divalidasi (OQ-04) |
| `cif_number` | Core banking | Dicatat dari dokumen; belum divalidasi otomatis (OQ-02) |

## 12.6 Siklus Hidup Data dan Migrasi

- Korporasi `CLOSED` disimpan sampai masa retensi diputuskan (OQ-07).
- Migrasi berupa berkas SQL berurutan di repo service dan harus kompatibel dengan versi aplikasi sebelumnya.
- Pemindahan korporasi yang sudah ada dari sistem lama, bila ada, masih OQ-08.

---

# 13. Domain Event

Envelope, outbox, percobaan ulang, dan inbox mengikuti §9 Konvensi Platform dengan prefiks `corporate.`, `source_service` `corporate-module`, dan `event_version` `1.0`. Kafka record key adalah `corporate_id`, sehingga event satu korporasi selalu berurutan. Untuk pengajuan registrasi, key-nya `request_id` karena korporasi belum ada.

## 13.1 Daftar Event

| ID | Event | Pemicu | Produsen | Konsumen |
|---|---|---|---|---|
| EVT-CORP-01 | `CorporateRegistered` | Registrasi disetujui | Corporate | Identity [C], Authority, Product License, Audit |
| EVT-CORP-02 | `CorporateUpdated` | Profil atau kebijakan berubah | Corporate | Identity [C], Audit |
| EVT-CORP-03 | `CorporateSuspended` | Suspensi disetujui | Corporate | Identity [C], Authority, Transaction, Product License, Audit |
| EVT-CORP-04 | `CorporateReactivated` | Reaktivasi disetujui | Corporate | Identity [C], Authority, Transaction, Product License, Audit |
| EVT-CORP-05 | `CorporateClosed` | Penutupan disetujui | Corporate | Identity [C], Transaction, Authority, Product License, Audit |
| EVT-CORP-06 | `CorporateLimitChanged` | Limit disetujui | CorporateLimitSet | Transaction, Audit |
| EVT-CORP-07 | `CorporateOnboardingCompleted` | Seluruh peran awal ditetapkan | CorporateOnboarding | Notification, Audit |
| EVT-CORP-08 | `CorporateOnboardingActionRequired` | Langkah ditolak dengan galat bisnis | CorporateOnboarding | Notification, Audit |
| EVT-CORP-09 | `CorporateChangeSubmitted` | Pengajuan dibuat | CorporateChangeRequest | Notification, Audit |
| EVT-CORP-10 | `CorporateChangeApproved`, `CorporateChangeRejected`, `CorporateChangeCancelled`, `CorporateChangeExpired`, `CorporateChangeStale` | Pengajuan berakhir | CorporateChangeRequest | Notification, Audit |

Tidak ada event `CorporateActivated`: `CorporateRegistered` sudah berarti aktif. Event pengguna, peran, dan lisensi pada brief dimiliki modul lain.

## 13.2 CorporateRegistered / CorporateUpdated / CorporateSuspended / CorporateReactivated / CorporateClosed
**Makna Bisnis:** keadaan terbaru korporasi. Kelimanya memakai payload yang sama dan lengkap, sehingga konsumen yang kehilangan satu event pulih pada event berikutnya.

```json
{
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "company_code": "ACME01",
  "legal_name": "PT Acme Nusantara",
  "status": "ACTIVE",
  "suspension_category": null,
  "required_signers": 1,
  "dormancy_days": 90,
  "mfa_required": true,
  "source_version": 1
}
```

Konsumen mengabaikan event dengan `source_version` yang tidak lebih baru dari miliknya [C].

## 13.3 CorporateLimitChanged
**Makna Bisnis:** daftar limit yang berlaku telah diganti; tipe yang tidak tercantum tidak lagi memiliki limit.

```json
{
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "limits_version": 2,
  "limits": [
    {
      "transaction_type": "DOMESTIC_TRANSFER",
      "currency": "IDR",
      "per_transaction": "1000000000.00",
      "daily": "10000000000.00"
    }
  ]
}
```

Limit yang diisi saat registrasi juga memancarkan event ini.

## 13.4 CorporateOnboardingCompleted / CorporateOnboardingActionRequired
**Makna Bisnis:** admin awal siap bekerja, atau bank perlu bertindak.

```json
{
  "onboarding_id": "b7f0c9d2-3e4a-4c8b-8d10-5a6e7f8c9d02",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "status": "ACTION_REQUIRED",
  "failed_step": "IDENTITY",
  "failure_code": "ALREADY_USED",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021"
}
```

## 13.5 CorporateChange*
**Makna Bisnis:** pengajuan menunggu keputusan, atau hasil akhirnya. Hanya `CorporateChangeApproved` yang disertai perubahan.

```json
{
  "request_id": "3a9e5d70-8b2c-4f61-9c4d-7e1f2a3b4c03",
  "request_type": "UPDATE_POLICY",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "status": "APPROVED",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "signer_identity_id": "5b1e0c1a-0022-4c1e-9a10-000000000022",
  "reason": "Permintaan korporasi",
  "decision_reason": null,
  "changed_fields": ["policy.mfa_required"]
}
```

---

# 14. State Machine

## 14.1 Siklus Hidup Korporasi

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : Registrasi disetujui
    ACTIVE --> SUSPENDED : Suspensi disetujui
    SUSPENDED --> ACTIVE : Reaktivasi disetujui
    ACTIVE --> CLOSED : Penutupan disetujui
    SUSPENDED --> CLOSED : Penutupan disetujui
    CLOSED --> [*]
```

| Transisi | Guard | Efek samping |
|---|---|---|
| → `ACTIVE` (registrasi) | Pengenal unik; admin awal memenuhi syarat | Onboarding dibuat; `CorporateRegistered` |
| `ACTIVE` → `SUSPENDED` | Kategori alasan terisi | `CorporateSuspended` |
| `SUSPENDED` → `ACTIVE` | — | Kategori alasan dikosongkan; `CorporateReactivated` |
| → `CLOSED` | Dokumen rujukan terisi | Onboarding terbuka dibatalkan; `CorporateClosed` |

**Transisi tidak sah:** semua transisi dari `CLOSED`, dan transisi ke status yang sama (`ERR-CORP-004`).

Menunggu persetujuan bukan status korporasi, melainkan status pengajuannya. Kesiapan admin juga bukan status korporasi, melainkan status onboarding.

## 14.2 Siklus Hidup Onboarding

```mermaid
stateDiagram-v2
    [*] --> WAITING_IDENTITY : Registrasi disetujui
    WAITING_IDENTITY --> WAITING_AUTHORITY : Seluruh admin dibuat
    WAITING_AUTHORITY --> COMPLETED : Seluruh peran ditetapkan
    WAITING_IDENTITY --> ACTION_REQUIRED : Ditolak Identity
    WAITING_AUTHORITY --> ACTION_REQUIRED : Ditolak Authority
    ACTION_REQUIRED --> WAITING_IDENTITY : Admin diganti atau dilanjutkan
    ACTION_REQUIRED --> WAITING_AUTHORITY : Dilanjutkan
    WAITING_IDENTITY --> CANCELLED : Korporasi ditutup
    WAITING_AUTHORITY --> CANCELLED : Korporasi ditutup
    ACTION_REQUIRED --> CANCELLED : Korporasi ditutup
    COMPLETED --> [*]
    CANCELLED --> [*]
```

| Transisi | Guard | Efek samping |
|---|---|---|
| → `WAITING_AUTHORITY` | Setiap admin memiliki `identity_id` | Histori dicatat |
| → `COMPLETED` | Setiap peran sudah ditetapkan | `CorporateOnboardingCompleted` |
| → `ACTION_REQUIRED` | Galat bisnis, bukan gangguan jaringan | `CorporateOnboardingActionRequired` |
| `ACTION_REQUIRED` → `WAITING_IDENTITY` | `failed_step` = `IDENTITY` | Percobaan dihitung ulang |
| `ACTION_REQUIRED` → `WAITING_AUTHORITY` | `failed_step` = `AUTHORITY` | Percobaan dihitung ulang |

**Transisi tidak sah:** mengganti admin setelah `WAITING_AUTHORITY`, dan semua transisi dari `COMPLETED` atau `CANCELLED` (`ERR-CORP-007`).

Bila korporasi ditutup saat panggilan `CreateInitialAdmins` sedang berjalan, admin yang terlanjur dibuat ikut dinonaktifkan Identity lewat `CorporateClosed`.

## 14.3 Siklus Hidup Pengajuan

```mermaid
stateDiagram-v2
    [*] --> PENDING : Diajukan maker
    PENDING --> APPROVED : Disetujui signer lain
    PENDING --> REJECTED : Ditolak signer
    PENDING --> CANCELLED : Dibatalkan maker
    PENDING --> EXPIRED : Melewati 7 hari
    PENDING --> STALE : Data yang berlaku berubah
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
    STALE --> [*]
```

| Transisi | Guard | Efek samping |
|---|---|---|
| → `APPROVED` | Signer ≠ maker, izin, AAL2, digest cocok, belum kedaluwarsa | Perubahan diterapkan dalam transaksi yang sama |
| → `REJECTED` | Signer ≠ maker, izin, AAL2, alasan terisi | Maker diberi tahu |
| → `CANCELLED` | Pelaku adalah maker | — |
| → `EXPIRED`, `STALE` | Sistem | Maker diberi tahu |

**Transisi tidak sah:** semua transisi dari status akhir (`ERR-CCR-003`).

---

# 15. Sequence Diagram

Diagram menyederhanakan BFF dan Kong menjadi satu peserta, dan relay outbox menjadi panah ke Kafka. Alur penetapan peran dan lisensi produk ada di PRD Authority dan Product License.

## 15.1 Mengajukan Registrasi

```mermaid
sequenceDiagram
    actor MK as Bank Administrator (maker)
    participant GW as BFF + Kong
    participant CO as Corporate Service
    participant AZ as Authority
    participant ID as Identity
    participant DB as PostgreSQL
    MK->>GW: Kirim formulir registrasi
    GW->>CO: POST /corporate/admin/change-requests
    CO->>AZ: CheckPermission(corporate.change.submit)
    AZ-->>CO: izinkan
    CO->>CO: Validasi format dan komposisi admin
    CO->>ID: ValidateInitialAdmins
    alt Ada admin yang ditolak
        ID-->>CO: violations
        CO-->>MK: ERR-CORP-006
    else Semua diterima
        ID-->>CO: OK
        CO->>DB: Simpan PENDING dan outbox
        CO-->>MK: request_id dan digest
    end
```

## 15.2 Menyetujui Registrasi dan Mengaktifkan Korporasi

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant AZ as Authority
    participant ID as Identity
    participant DB as PostgreSQL
    participant KF as Kafka
    SG->>CO: POST …/approve (content_digest)
    CO->>AZ: CheckPermission(corporate.change.approve), tanpa cache
    alt Authority tidak tersedia
        CO-->>SG: ERR-CCR-008
    else Diizinkan
        AZ-->>CO: izinkan
        CO->>ID: ValidateInitialAdmins
        ID-->>CO: OK
        CO->>DB: BEGIN, kunci pengajuan
        CO->>CO: Periksa signer, status, masa berlaku, digest
        alt Signer adalah maker
            CO->>DB: ROLLBACK
            CO-->>SG: ERR-CCR-002
        else Sah
            CO->>DB: Simpan korporasi, limit, onboarding, histori, outbox
            CO->>DB: COMMIT
            CO-->>SG: APPROVED, corporate_id
            CO->>KF: CorporateRegistered
            KF->>ID: Buat proyeksi korporasi
        end
    end
```

## 15.3 Menjalankan Onboarding

```mermaid
sequenceDiagram
    participant WK as Onboarding worker
    participant DB as PostgreSQL
    participant ID as Identity
    participant AZ as Authority
    participant KF as Kafka
    participant AU as Authentication
    WK->>DB: Ambil onboarding WAITING_IDENTITY
    WK->>ID: CreateInitialAdmins(onboarding_id, admins)
    alt Korporasi belum diproyeksikan
        ID-->>WK: CORPORATE_NOT_PROJECTED
        WK->>DB: Jadwalkan percobaan berikutnya
    else Seluruh admin dibuat
        ID-->>WK: ref dan identity_id
        ID->>KF: IdentityCreated
        KF->>AU: Kirim kata sandi awal
        WK->>DB: WAITING_AUTHORITY
        WK->>AZ: AssignInitialRoles(onboarding_id, assignments)
        AZ-->>WK: OK
        WK->>DB: COMPLETED dan outbox
        WK->>KF: CorporateOnboardingCompleted
    end
```

Kata sandi awal dapat tiba beberapa saat sebelum peran ditetapkan. Admin yang login pada jeda itu belum memiliki izin apa pun, sehingga keadaan ini aman.

## 15.4 Onboarding Gagal dan Diperbaiki

```mermaid
sequenceDiagram
    participant WK as Onboarding worker
    participant ID as Identity
    participant CO as Corporate Service
    actor MK as Bank Administrator (maker)
    actor SG as Bank Administrator (signer)
    WK->>ID: CreateInitialAdmins(onboarding_id, admins)
    ID-->>WK: ALREADY_USED (A2.email), tidak ada admin dibuat
    WK->>CO: ACTION_REQUIRED (IDENTITY)
    CO-->>MK: Pemberitahuan lewat Notification
    MK->>CO: CORRECT_INITIAL_ADMINS (daftar lengkap)
    SG->>CO: Setujui
    CO->>CO: Ganti daftar admin, kembali ke WAITING_IDENTITY
    WK->>ID: CreateInitialAdmins(onboarding_id, admin baru)
    ID-->>WK: identity_id
```

Identity hanya menyimpan hasil idempotensi untuk panggilan yang berhasil, sehingga `onboarding_id` yang sama dapat dipakai lagi setelah penolakan.

## 15.5 Mengubah Profil

```mermaid
sequenceDiagram
    actor MK as Bank Administrator (maker)
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant DB as PostgreSQL
    participant KF as Kafka
    MK->>CO: UPDATE_PROFILE
    alt Ada pengajuan PENDING
        CO-->>MK: ERR-CCR-010
    else Diterima
        CO->>DB: Simpan PENDING, base_version = 1
        SG->>CO: Lihat perbedaan, lalu setujui
        CO->>DB: Kunci korporasi, periksa version = 1
        alt Versi sudah berubah
            CO->>DB: STALE
            CO-->>SG: ERR-CCR-006
        else Versi sama
            CO->>DB: Terapkan, version = 2, histori, outbox
            CO-->>SG: APPROVED
            CO->>KF: CorporateUpdated (source_version 2)
        end
    end
```

## 15.6 Suspensi Korporasi

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant KF as Kafka
    participant ID as Identity
    participant AU as Authentication
    participant TX as Transaction
    SG->>CO: Setujui SUSPEND_CORPORATE
    CO->>CO: ACTIVE → SUSPENDED dan outbox
    CO-->>SG: APPROVED
    CO->>KF: CorporateSuspended
    par
        KF->>ID: Status efektif identitas menjadi SUSPENDED
        ID->>KF: CorporateIdentitiesSuspended
        KF->>AU: Cabut seluruh sesi korporasi
    and
        KF->>TX: Tolak transaksi baru
    end
```

## 15.7 Penutupan Korporasi

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant KF as Kafka
    participant ID as Identity
    SG->>CO: Setujui CLOSE_CORPORATE
    alt Sudah CLOSED
        CO-->>SG: ERR-CCR-006
    else Masih terbuka
        CO->>CO: CLOSED, batalkan onboarding terbuka, outbox
        CO-->>SG: APPROVED
        CO->>KF: CorporateClosed
        KF->>ID: Nonaktifkan seluruh identitas
    end
```

## 15.8 Mengubah dan Memakai Limit

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant CO as Corporate Service
    participant KF as Kafka
    participant TX as Transaction
    SG->>CO: Setujui UPDATE_LIMITS
    CO->>CO: Ganti limit, limits_version = 2, outbox
    CO->>KF: CorporateLimitChanged
    KF->>TX: Hapus cache limit
    TX->>CO: GetCorporateLimit(DOMESTIC_TRANSFER, IDR)
    alt Limit tersedia
        CO-->>TX: per_transaction, daily, limits_version 2
        TX->>TX: Bandingkan dengan pemakaian harian
    else Belum ditetapkan
        CO-->>TX: ERR-CORP-009
        TX->>TX: Tolak transaksi
    end
```

## 15.9 Kebijakan MFA saat Login

```mermaid
sequenceDiagram
    participant AU as Authentication
    participant CO as Corporate Service
    AU->>AU: Periksa cache kebijakan
    alt Cache masih berlaku
        AU->>AU: Pakai nilai cache
    else Cache habis
        AU->>CO: GetMfaPolicy(corporate_id)
        alt Corporate menjawab
            CO-->>AU: mfa_required, version
        else Tidak tersedia
            AU->>AU: Terapkan kebijakan paling ketat
        end
    end
```

---

# 16. Desain Keamanan

## 16.1 Model Ancaman

| Ancaman | Skenario | Kontrol |
|---|---|---|
| Korporasi fiktif | Satu orang dalam mendaftarkan korporasi dan adminnya | Dual control, dokumen rujukan, dan histori |
| Eskalasi hak saat onboarding | Peran selain peran awal disisipkan | Hanya dua peran awal yang diterima; Authority memeriksanya lagi |
| Penyalahgunaan RPC onboarding | Service lain membuat admin tanpa persetujuan | Identity dan Authority membatasi pemanggil hanya Corporate, dan hanya satu kali per korporasi |
| Isi berubah setelah diperiksa | Pengajuan yang disetujui bukan yang dilihat signer | Digest wajib saat menyetujui |
| Pelonggaran kontrol | MFA dimatikan atau limit dinaikkan diam-diam | Dual control, peringatan, dan event ke Audit |
| Akses lintas korporasi | Admin korporasi A membaca data B | Korporasi hanya dari konteks token |

## 16.2 Autentikasi, Otorisasi, dan Kewenangan Bisnis

| Lapisan | Pertanyaan | Penegak |
|---|---|---|
| Authentication | Siapa pemanggilnya? | Authentication dan Kong |
| Authorization | Bolehkah ia melakukan aksi ini? | Authority (RBAC lewat `CheckPermission`) |
| Kewenangan bisnis | Bolehkah untuk pengajuan ini? | Corporate: signer ≠ maker, status, dan masa berlaku |

- **RBAC / ABAC.** RBAC cukup untuk MVP. Pemisahan maker dan signer adalah aturan domain, sehingga tetap berlaku walaupun satu orang memegang kedua izin.
- **Isolasi tenant.** Endpoint `/admin/*` hanya menerima token portal bank; endpoint `/me` hanya memakai `corporate_id` dari token.
- **`roles` di token.** Tidak dipakai untuk keputusan karena dapat tertinggal dari Authority.
- **Antar service.** Mengikuti §5.2 Konvensi Platform; pemanggil dibatasi per RPC (§11.4).

## 16.3 Perlindungan Data

- Nama, email, dan ponsel dienkripsi di kolom `_enc`; koneksi memakai TLS sesuai Konvensi Platform.
- Enkripsi memakai AES-256-GCM di dalam service, di balik `CryptoPort` (AD-05). Setiap ciphertext membawa ID kuncinya dan terikat pada kolom dan barisnya, sehingga tidak dapat dibuka setelah dipindahkan ke tempat lain.
- Kunci disimpan di file konfigurasi service yang tidak di-commit. Kunci baru dapat diaktifkan tanpa mengenkripsi ulang data lama; kunci lama disimpan selama masih ada data yang memakainya.
- Event, log, dan histori tidak memuat data pribadi (BR-CORP-013).
- Data admin awal dihapus dari Corporate setelah tidak diperlukan (FR-AUD-002).
- Digest dihitung bersama `request_id` agar nilai pribadi tidak dapat ditebak dengan mencocokkan hash.

## 16.4 Audit

Setiap perubahan dapat ditelusuri ke maker, signer, alasan, dokumen rujukan, dan versi yang dihasilkan. Percobaan menyetujui pengajuan sendiri dan akses yang ditolak dicatat sebagai kejadian keamanan.

---

# 17. Kebutuhan Non-Fungsional

Angka tanpa keterangan lain adalah target usulan [P], bukan SLA. Nilai yang belum memiliki dasar ditulis TBD.

| ID | Aspek | Kebutuhan | Target |
|---|---|---|---|
| NFR-CORP-01 | Kinerja | `GetMfaPolicy`; berada di jalur login yang ditargetkan < 3 detik (US-001 PRD Autentikasi) | p99 < 50 ms |
| NFR-CORP-02 | Kinerja | `GetCorporate`, `GetCorporateLimit` | p99 < 50 ms |
| NFR-CORP-03 | Kinerja | Pengajuan dan persetujuan, termasuk panggilan ke modul lain | p99 < 1 detik |
| NFR-CORP-04 | Ketersediaan | RPC untuk Authentication dan Transaction | 99,95% per bulan, setara Workflow |
| NFR-CORP-05 | Skalabilitas | Service stateless; volume korporasi dan transaksi puncak | TBD (OQ-09) |
| NFR-CORP-06 | Keandalan | Onboarding tanpa galat bisnis selesai otomatis setelah gangguan pulih | 100% |
| NFR-CORP-07 | Konsistensi data | Perubahan status sampai ke Identity dalam kondisi normal | < 5 detik |
| NFR-CORP-08 | Keamanan | Uji penetrasi mencakup self-approval, akses lintas korporasi, dan RPC onboarding | Tidak ada temuan kritis atau tinggi yang terbuka |
| NFR-CORP-09 | Auditabilitas | Setiap versi korporasi terhubung ke satu pengajuan | 100% |
| NFR-CORP-10 | Maintainability | Kontrak gRPC kompatibel mundur di dalam `v1` | `buf breaking` lolos |
| NFR-CORP-11 | Backup, restore, dan disaster recovery | RPO, RTO, dan jadwal uji restore | TBD (OQ-10) |

## 17.1 Observabilitas Khusus Corporate

| Metrik | Alert usulan |
|---|---|
| Onboarding `ACTION_REQUIRED` | Belum ditangani > 1 hari kerja |
| Umur onboarding `WAITING_*` tertua | > 15 menit |
| Percobaan menyetujui pengajuan sendiri | Kenaikan tidak wajar |
| Kegagalan `GetMfaPolicy` | > 1% dalam 5 menit |
| `ERR-CORP-009` dari Transaction | Kenaikan mendadak setelah perubahan limit |
| Umur outbox tertua | > 60 detik |

---

# 18. Risiko

| ID | Jenis | Risiko | Dampak | Kemungkinan | Mitigasi | Pemilik |
|---|---|---|---|---|---|---|
| R-01 | Bisnis | Data korporasi keliru karena CIF dan NPWP belum divalidasi otomatis | Tinggi | Sedang | Dokumen rujukan wajib dan pemeriksaan signer; F-003 | Corporate Banking Operations |
| R-02 | Teknis | Onboarding tertahan di antara modul | Sedang | Sedang | Kemajuan tersimpan, percobaan ulang idempoten, dan alert | Platform Engineering |
| R-03 | Keamanan | RPC onboarding melewati dual control di Identity | Tinggi | Rendah | Pemanggil dibatasi, satu kali per korporasi, maker dan signer diteruskan untuk audit | Security Architecture |
| R-04 | Konsistensi data | Status korporasi berbeda di modul lain | Tinggi | Rendah | Payload lengkap, `source_version`, dan rekonsiliasi harian | Platform Engineering |
| R-05 | Integrasi | RPC Identity dan Authority sudah dispesifikasikan tetapi belum dibangun | Tinggi | Sedang | Bangun RPC itu sebelum onboarding diuji menyeluruh | Chief Architect |
| R-06 | Operasional | Limit lupa ditetapkan sehingga transaksi korporasi baru ditolak | Sedang | Sedang | Peringatan `NO_LIMITS` saat registrasi diperiksa | Corporate Banking Operations |
| R-07 | Keamanan | Dua orang dalam bersekongkol | Tinggi | Rendah | Histori dan event ke Audit; risiko sisa diterima | CISO |
| R-08 | Operasional | Suspensi mendesak tertunda karena menunggu signer | Tinggi | Sedang | Putuskan OQ-05; sementara itu Fraud menyuspensi identitas satu per satu | Fraud, Corporate Banking Operations |
| R-09 | Keamanan | Kunci enkripsi bocor bersama file konfigurasi, atau hilang sehingga data pribadi tidak dapat dibuka | Tinggi | Rendah | File tidak di-commit dan aksesnya dibatasi, cadangan kunci terpisah, rotasi kunci; F-007 | Security Architecture |

---

# 19. Pengembangan di Masa Depan

Seluruhnya berada di bounded context Corporate.

| ID | Fitur | Alasan ditunda | Yang perlu disiapkan |
|---|---|---|---|
| F-001 | Hierarki korporasi induk-anak | Belum ada proses yang memakainya | Tambah relasi antarkorporasi; setiap anak tetap korporasi penuh sehingga konsumen tidak berubah |
| F-002 | Pengajuan perubahan oleh admin korporasi | Aturan verifikasi dokumen belum ada | `change_requests` sudah menyimpan maker dan signer tanpa mengikatnya ke realm bank |
| F-003 | Validasi CIF dan data legal ke core banking | Kontrak core banking belum tersedia | Port keluar baru; model korporasi tidak berubah |
| F-004 | Suspensi darurat tanpa signer | Menunggu OQ-05 | Kewajiban peninjauan setelah kejadian |
| F-005 | Limit bulanan, limit sementara, dan batas per jam | Aturannya belum ada | Tambah kolom dan masa berlaku pada limit |
| F-006 | Lebih dari satu signer | Ditetapkan satu signer | `required_signers` sudah ada di kontrak |
| F-007 | Kunci enkripsi di Vault | Vault belum tersedia di infrastruktur | Adapter `CryptoPort` baru; enkripsi ulang data `_enc` yang sudah ada |

---

# 20. Status Keputusan dan Open Questions

## 20.1 Keputusan

| ID | Keputusan | Status | Rujukan |
|---|---|---|---|
| D-01 | Tiga PRD terpisah; istilah Corporate dipakai untuk Company | Confirmed | §1 |
| D-02 | Data pengguna tetap milik Identity | Confirmed | §2.3 |
| D-03 | Admin awal dan perannya ditetapkan dalam onboarding saat pembuatan korporasi | Confirmed | §8.3 |
| D-04 | Limit korporasi milik Corporate | Confirmed | §8.5 |
| D-05 | Kewenangan per rekening milik Authority; pendaftaran dan pencabutan rekening milik Account Management | Confirmed | §2.3 |
| D-06 | Dual control tetap: satu maker dan satu signer, ditegakkan di modul ini | Confirmed | BR-CORP-001 |
| D-07 | Antar service memakai gRPC dan Kafka | Confirmed | §10 |
| D-08 | Limit ditegakkan dan pemakaiannya dihitung Transaction | Proposed | FR-LIM-002 |
| D-09 | Seluruh perubahan korporasi pada MVP dilakukan bank | Proposed | BR-CORP-002 |
| D-10 | Product License bukan bagian onboarding pada MVP | Confirmed | PRD Product License, D-07 |

## 20.2 Keputusan Arsitektur

| ID | Keputusan | Alternatif yang tidak dipilih | Status |
|---|---|---|---|
| AD-01 | Onboarding sebagai saga dengan orkestrasi di Corporate | Koreografi lewat event: status proses tidak terlihat di satu tempat | Proposed |
| AD-02 | Data admin awal dikirim lewat gRPC | Kafka: menyimpan data pribadi di log event | Proposed |
| AD-03 | Persetujuan dan penerapan dalam satu transaksi | Service approval terpisah: dapat disetujui tetapi tidak berlaku | Proposed |
| AD-04 | Event status membawa keadaan lengkap | Hanya perubahan: konsumen harus menerima semua event | Proposed |
| AD-05 | Data pribadi dienkripsi di service dengan AES-256-GCM, dengan kunci di file konfigurasi | Vault, seperti di Konvensi Platform: belum tersedia di infrastruktur; lihat F-007 | Confirmed |

## 20.3 Asumsi dan Open Questions

| ID | Asumsi | Akibat bila salah |
|---|---|---|
| A-01 | Terkonfirmasi: "Authorization" pada versi awal PRD Identity adalah Authority Module | — |
| A-02 | Satu korporasi memiliki satu CIF | CIF menjadi daftar |
| A-03 | Seluruh korporasi berbadan hukum Indonesia dan memiliki NPWP | Tambah tipe pengenal legal |

| ID | Pertanyaan | Usulan sementara |
|---|---|---|
| OQ-01 | Bolehkah satu badan hukum didaftarkan sebagai lebih dari satu korporasi? | Tidak; satu NPWP untuk satu korporasi yang belum ditutup |
| OQ-02 | Apakah CIF harus divalidasi ke core banking sebelum disetujui? | Tidak pada MVP; signer mencocokkan dokumen |
| OQ-04 | Dari mana daftar tipe transaksi yang sah untuk limit? | Transaction Module, sama dengan OQ-08 PRD Workflow |
| OQ-05 | Bolehkah korporasi disuspensi seketika tanpa signer pada kasus fraud? | Tidak pada MVP |
| OQ-06 | Bolehkah korporasi ditutup saat masih ada transaksi berjalan? | Boleh, dengan peringatan; Transaction menentukan penyelesaiannya |
| OQ-07 | Berapa lama data korporasi yang ditutup disimpan? | Tidak dihapus sampai diputuskan Compliance |
| OQ-08 | Adakah korporasi dari sistem lama yang perlu dipindahkan? | Dianggap tidak ada |
| OQ-09 | Berapa jumlah korporasi dan beban puncak? | TBD |
| OQ-10 | Berapa target RPO dan RTO? | TBD |
| OQ-11 | Kapan hari limit dimulai, dan memakai zona waktu apa? | 00.00 WIB, ditegakkan Transaction |
| OQ-12 | Bolehkah admin korporasi memperketat kebijakan MFA sendiri? | Tidak pada MVP; lewat bank |

## 20.4 Penyesuaian yang Dibutuhkan di PRD Lain

Seluruh perubahan berikut sudah diterapkan pada 2026-12-26.

| PRD | Bagian | Penyesuaian | Diterapkan di |
|---|---|---|---|
| Identity | FR-BANK-001, `ONBOARD_CORPORATE` | Pengajuan `ONBOARD_CORPORATE` diganti RPC `CreateInitialAdmins` dari Corporate, karena persetujuannya sudah terjadi di Corporate | v0.2.0 |
| Identity | §6.2, §11 | Tambah `ValidateInitialAdmins` dan `CreateInitialAdmins`; catat sebagai pengecualian dual control di Identity | v0.2.0 |
| Authentication | §6.2 | Beri nama RPC kebijakan MFA: `GetMfaPolicy` | v1.1.0 |
| Workflow | OQ-05 | Catat bahwa limit korporasi dimiliki Corporate; limit per pengguna dijawab PRD Authority | v0.2.0 |
| Konvensi Platform | §6 | Contoh `corporate_id` di header memakai awalan `corp_`, sedangkan DDL memakai UUID; samakan formatnya | v0.2.0 |

---

**Kendali Dokumen**

| Versi | Tanggal | Penulis | Perubahan |
|---|---|---|---|
| 0.1.0 | 2026-12-26 | Platform Architecture Team | Draf awal |
| 0.2.0 | 2026-12-26 | Platform Architecture Team | Simpan draf (FR-CHG-007); Authority menjadi konsumen event status |
| 0.3.0 | 2026-12-26 | Platform Architecture Team | Menetapkan bahwa lisensi produk bukan bagian onboarding (D-10) |
| 0.4.0 | 2026-12-26 | Platform Architecture Team | Penyesuaian di PRD Identity, Authentication, Workflow, dan Konvensi Platform sudah diterapkan |
| 0.5.0 | 2026-12-28 | Platform Architecture Team | Kolom `_enc` dienkripsi di service dengan AES-256-GCM, bukan Vault (AD-05, R-09, F-007) |

**Peninjauan Diperlukan Dari:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Persetujuan Diperlukan Dari:** Chief Architect, CISO, Head of Product — Banking Platform
