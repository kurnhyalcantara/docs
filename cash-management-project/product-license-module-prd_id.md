# Dokumen Kebutuhan Produk (Product Requirements Document)
## Modul Product License — Platform Cash Management (Corporate Banking)

**Versi Dokumen:** 0.1.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2026-12-26
**Dokumen Terkait:** `platform-conventions_id.md` (Konvensi Platform Backend), `authority-module-prd_id.md` (PRD Modul Authority), `corporate-module-prd_id.md` (PRD Modul Corporate), `identity-module-prd_id.md` (PRD Modul Identity), `authentication-module-prd_id.md` (PRD Modul Autentikasi), `workflow-module-prd_id.md` (PRD Modul Workflow)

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

Modul Product License adalah sumber kebenaran tunggal atas **produk bank yang boleh dipakai setiap korporasi**: produk apa, dengan fitur apa, dan sampai kapan. Modul lain bertanya kepada modul ini sebelum membuka kapabilitas yang berlisensi.

Dokumen ini adalah bagian terakhir dari tiga PRD: Corporate, Authority, dan Product License. PRD Identity dan Autentikasi menyebut konteks yang sama sebagai "Product Licensing". Nama teknis modul ini disingkat menjadi `license` pada path, paket gRPC, event, dan izin.

## Latar Belakang dan Masalah

Identity sudah mensyaratkan `HasProduct` sebelum API client didaftarkan, dan Autentikasi mensyaratkan pemeriksaan lisensi untuk faktor MFA premium. Belum ada modul yang menjawab keduanya. Tanpa modul ini, hak komersial akan ditulis langsung di kode atau disamakan dengan izin pengguna, sehingga bank tidak dapat menghentikan satu produk tanpa menyentuh hak setiap orang.

## Prinsip Solusi

- **Lisensi bukan izin** — lisensi memberi hak kepada korporasi; siapa di dalamnya yang boleh memakai ditentukan Authority
- **Tanpa lisensi berarti tidak tersedia** — tidak ada produk yang aktif secara otomatis saat korporasi dibuat
- **Masa berlaku dihitung saat ditanya** — lisensi berakhir tepat waktu walaupun proses terjadwal terlambat
- **Setiap perubahan melewati dual control** — satu Bank Administrator mengajukan, yang lain menyetujui

## Batas Ruang Lingkup

Modul ini **tidak** menentukan izin pengguna, limit, atau alur persetujuan transaksi; tidak menghitung harga, tagihan, atau pemakaian produk; tidak memproses transaksi; dan tidak mengelola data korporasi.

## Target Pengguna

| Pengguna | Kebutuhan |
|---|---|
| Bank Administrator | Memberi, memperpanjang, menghentikan sementara, dan mengakhiri lisensi |
| Corporate Admin, Corporate SysAdmin | Melihat produk yang dimiliki dan kapan berakhir |
| Corporate User | Hanya melihat fitur yang tersedia bagi korporasinya |
| Service lain | Jawaban cepat apakah suatu produk atau fitur tersedia |

## Hasil Utama (Key Outcomes)

| Hasil | Ukuran |
|---|---|
| Produk hanya dipakai oleh korporasi yang berhak | 0 jawaban "tersedia" untuk lisensi yang disuspensi, berakhir, atau diakhiri |
| Tidak ada lisensi yang berubah tanpa dual control | 100% perubahan oleh manusia memiliki maker dan signer yang berbeda |
| Lisensi tidak berakhir tanpa peringatan | Pengingat terkirim sebelum setiap tanggal berakhir |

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
    PM["Product License Management"]
    PM --> A["Katalog Produk"]
    PM --> B["Pengelolaan Lisensi"]
    PM --> C["Kendali Perubahan"]
    PM --> D["Keputusan Entitlement"]
    A --> A1["Produk dan fitur"]
    B --> B1["Pemberian dan perpanjangan"]
    B --> B2["Suspensi dan pengakhiran"]
    B --> B3["Masa berlaku dan pengingat"]
    C --> C1["Dual control"]
    C --> C2["Histori"]
    D --> D1["Produk tersedia?"]
    D --> D2["Fitur tersedia?"]
```

## 2.2 Klasifikasi dan Prioritas

| Kapabilitas | Jenis | Tahap | Alasan |
|---|---|---|---|
| Keputusan entitlement | Supporting | MVP | Sudah disyaratkan Identity dan Autentikasi |
| Pemberian, perubahan, dan perpanjangan | Supporting | MVP | Sumber dari setiap keputusan |
| Suspensi, reaktivasi, dan pengakhiran | Supporting | MVP | Bank harus dapat menghentikan satu produk |
| Masa berlaku dan pengingat | Supporting | MVP | Lisensi terikat perjanjian |
| Pengajuan dan persetujuan | Supporting | MVP | Syarat dual control |
| Katalog produk | Supporting | MVP (hanya baca) | Produk dan fitur baru tetap memerlukan rilis kode |
| Histori | Generic | MVP | Kebutuhan audit dan sengketa |
| Pengelolaan katalog lewat portal | Supporting | Future (F-001) | Jumlah produk masih sedikit |
| Konfigurasi khusus produk | Supporting | Future (F-002) | Belum ada modul yang membutuhkannya |
| Permintaan produk oleh korporasi | Supporting | Future (F-003) | Bank memprosesnya di luar sistem dahulu |

## 2.3 Evaluasi Kapabilitas pada Brief

| Kapabilitas pada brief | Keputusan |
|---|---|
| Product catalog dan definition | MVP, hanya baca; aggregate terpisah di service yang sama [C] |
| Registration, provisioning, dan license assignment | Satu tindakan: memberi lisensi |
| Activation dan deactivation | Aktivasi mengikuti tanggal mulai; deaktivasi berarti suspensi atau pengakhiran |
| Subscription atau entitlement | Entitlement dihitung dari lisensi; penagihan di luar cakupan |
| Product-specific configuration | Future; pada MVP hanya fitur opsional yang dapat dipilih |
| Status, validity, renewal, suspension, termination, dan history | MVP |
| Relasi company, product, dan authority | Tiga pertanyaan terpisah (§4.1) |

---

# 3. Penemuan Domain (Domain Discovery)

## 3.1 Aktor yang Teridentifikasi

| Aktor | Tipe | Interaksi |
|---|---|---|
| Bank Administrator | Manusia | Bank Administration Portal. Maker atau signer perubahan lisensi |
| Corporate Admin, Corporate SysAdmin | Manusia | Corporate Portal. Melihat lisensi korporasinya |
| Corporate User | Manusia | Corporate Portal. Menu mengikuti fitur yang tersedia |
| Identity Module | Sistem | Memeriksa `API_ACCESS` saat pendaftaran API client |
| Authentication Module | Sistem | Memeriksa lisensi saat pendaftaran faktor MFA premium |
| Transaction Module | Sistem | Memeriksa fitur untuk jenis transaksi |
| Corporate Module | Sistem | Memancarkan status korporasi |
| Authority Module | Sistem | Menjawab izin Bank Administrator dan admin korporasi |
| Notification Module, Audit Module | Sistem | Pelanggan event |
| Scheduler | Sistem internal | Mengumumkan mulai dan berakhirnya lisensi, pengingat, dan pengajuan kedaluwarsa |

## 3.2 Proses Bisnis

| Proses | Mulai | Langkah | Selesai |
|---|---|---|---|
| Memberi lisensi | Perjanjian produk ditandatangani di luar sistem | Ajukan produk, fitur, masa berlaku → periksa → setujui | Produk tersedia pada tanggal mulai |
| Memperpanjang | Pengingat sebelum berakhir | Ajukan tanggal akhir baru → setujui | Lisensi berlanjut |
| Menghentikan sementara | Alasan komersial atau risiko | Ajukan → setujui | Produk tidak tersedia; lisensi masih dapat dipulihkan |
| Mengakhiri | Perjanjian berakhir lebih awal, atau korporasi ditutup | Ajukan → setujui; atau otomatis dari event | Lisensi berakhir permanen |
| Memeriksa entitlement | Modul lain akan membuka kapabilitas | Tanya → jawab dengan alasan | Kapabilitas dibuka atau ditolak |

## 3.3 Command dan Event yang Ditemukan

| Command | Aktor | Event hasil |
|---|---|---|
| `SubmitLicenseChange` | Bank Administrator (maker) | `LicenseChangeSubmitted` |
| `ApproveLicenseChange` | Bank Administrator (signer) | `LicenseChangeApproved` dan satu event lisensi |
| `RejectLicenseChange`, `CancelLicenseChange` | Signer; maker pengaju | `LicenseChangeRejected`, `LicenseChangeCancelled` |
| `AnnounceLicensePeriod` | Scheduler | `LicenseActivated`, `LicenseExpiring`, `LicenseExpired` |
| `TerminateForCorporate` | Sistem, dari `CorporateClosed` | `LicenseTerminated` |

## 3.4 Klasifikasi Domain

| Domain | Jenis | Alasan |
|---|---|---|
| Product Licensing | Supporting | Diperlukan untuk menjual platform, tetapi bukan pembeda utamanya |
| Product Catalog | Supporting | Masih kecil dan selalu dibaca bersama lisensi |
| Audit dan notifikasi | Generic | Dilayani modul lain |

---

# 4. Bahasa Ubikuitas (Ubiquitous Language)

| Istilah | Definisi | Konteks dan hubungan | Jangan disamakan dengan |
|---|---|---|---|
| **Product (Produk)** | Layanan bank yang ditawarkan, misalnya `API_ACCESS` | Didefinisikan di katalog; memuat fitur | Rekening atau jenis transaksi |
| **Fitur** | Kapabilitas terkecil yang dapat dibuka oleh produk | Termasuk otomatis (`INCLUDED`) atau dipilih (`OPTIONAL`) | Izin pengguna |
| **License (Lisensi)** | Hak satu korporasi memakai satu produk selama masa berlaku tertentu | Diberikan lewat dual control | Izin atau peran pengguna |
| **Entitlement** | Fitur yang saat ini boleh dipakai korporasi, dihitung dari lisensinya | Tidak disimpan | Lisensi, yang tetap ada walaupun disuspensi |
| **Masa Berlaku** | Tanggal mulai dan tanggal akhir, keduanya termasuk | Menurut tanggal di Asia/Jakarta | Masa berlaku pengajuan, yaitu 7 hari |
| **Status Administratif** | Keputusan bank: `GRANTED`, `SUSPENDED`, `TERMINATED` | Disimpan | Status efektif |
| **Status Efektif** | Keadaan pada saat ditanya: `SCHEDULED`, `ACTIVE`, `SUSPENDED`, `EXPIRED`, `TERMINATED` | Dihitung dari status administratif dan tanggal | Status korporasi |
| **Perpanjangan** | Mengubah tanggal akhir lisensi yang sama | Berlaku untuk lisensi yang belum diakhiri | Memberi lisensi baru setelah pengakhiran |
| **Referensi Perjanjian** | Nomor perjanjian komersial di luar sistem | Wajib saat memberi lisensi | Nomor surat bank-assisted di Authority |

## 4.1 Tiga Pertanyaan yang Berbeda

| Pertanyaan | Pemilik jawaban | Contoh |
|---|---|---|
| Bolehkah **korporasi** memakai fitur ini? | Product License | ACME memiliki produk transfer domestik |
| Bolehkah **orang** ini melakukan aksi ini? | Authority | Budi memegang `payment_maker` dengan limit Rp500 juta |
| Siapa yang harus menyetujui **transaksi** ini? | Workflow | Budi ditugaskan sebagai Maker, Sari sebagai Signer |

Ketiganya harus terpenuhi. Mengakhiri lisensi tidak menghapus peran atau penugasan siapa pun; keduanya hanya tidak lagi berguna untuk produk itu.

---

# 5. Bounded Context

## 5.1 Product License Bounded Context: Definisi

**Tanggung jawab bisnis:** menetapkan dan menjawab produk serta fitur yang boleh dipakai setiap korporasi.

**Kandidat microservice:** satu service, Product License Service, dengan satu basis data.

| Aspek | Isi |
|---|---|
| Aggregate yang dimiliki | `Product` (hanya baca), `ProductLicense`, `LicenseChangeRequest` |
| Kapabilitas yang disediakan | Keputusan entitlement (gRPC); pengelolaan lisensi (REST); perubahan (event) |
| Invarian utama | BR-PL-001, BR-PL-002, BR-PL-003, BR-PL-005 |
| Dependency | Authority (gRPC) untuk izin pengelola; event Corporate untuk status korporasi |

## 5.2 Di Dalam dan di Luar Konteks

| Perhatian | Posisi | Alasan |
|---|---|---|
| Produk, fitur, lisensi, dan masa berlaku | Di dalam | Inti konteks |
| Dual control perubahan lisensi | Di dalam [C] | Harus atomik dengan perubahannya |
| Izin pengguna memakai produk | Di luar [C] | Milik Authority |
| Status dan data korporasi | Di luar | Milik Corporate; hanya statusnya diproyeksikan |
| Harga, tagihan, dan kuota pemakaian | Di luar | Memerlukan data pemakaian yang tidak dimiliki modul ini |
| Cara kerja fitur | Di luar | Milik modul yang menyediakan fitur |

## 5.3 Justifikasi Batasan

**Mengapa Product Catalog tidak menjadi service sendiri [C].** Katalog hanya dipakai saat memberi lisensi dan menghitung entitlement, jumlah produknya sedikit, dan perubahannya jarang. Pemisahan akan menambah panggilan jaringan pada setiap keputusan. `Product` tetap aggregate terpisah, sehingga dapat dipindahkan bila katalog kelak dipakai untuk harga atau pemasaran.

**Mengapa terpisah dari Corporate.** Lisensi berubah mengikuti perjanjian komersial per produk, sedangkan data korporasi mengikuti status hukumnya. Satu korporasi memiliki banyak lisensi dengan masa berlaku berbeda.

**Mengapa terpisah dari Authority.** Lisensi diputuskan bank, sedangkan kewenangan diputuskan korporasi. Menyatukannya akan membuat admin korporasi dapat memengaruhi hak komersial.

---

# 6. Peta Konteks (Context Map)

## 6.1 Gambaran Relasi

```mermaid
flowchart TB
    BFF["Corporate Portal BFF<br/>Bank Administration Portal BFF"]
    GW["API Gateway (Kong)"]
    PL["Product License Module<br/>(OHS / PL)"]
    CO["Corporate Module"]
    AZ["Authority Module"]
    ID["Identity Module"]
    AU["Authentication Module"]
    TX["Transaction Module"]
    NA["Notification, Audit"]

    BFF -->|REST| GW
    GW -->|REST + X-Authenticated-User| PL
    CO -->|"event status korporasi"| PL
    PL -->|"gRPC: periksa izin"| AZ
    ID -->|"gRPC: HasProduct"| PL
    AU -->|"gRPC: HasProduct"| PL
    TX -->|"gRPC: CheckEntitlement"| PL
    PL -->|"seluruh integration event"| NA
```

## 6.2 Relasi Konteks Secara Rinci

### Product License → Identity
**Relasi:** Customer/Supplier, Product License sebagai Upstream [C], disajikan sebagai Open Host Service.
**Sinkron [C]:** `HasProduct(corporate_id, "API_ACCESS")` saat API client diajukan dan ditandatangani. Bukan saat login.
**Bila tidak tersedia:** pendaftaran API client ditolak; aksi lain tetap berjalan [C].

### Product License → Authentication
**Relasi:** Customer/Supplier, Product License sebagai Upstream [C].
**Sinkron:** `HasProduct(corporate_id, "PREMIUM_MFA")` saat faktor premium didaftarkan, bukan saat login [C]. Kode produknya usulan [P].
**Bila tidak tersedia:** pendaftaran faktor premium ditolak; faktor biasa dan login tidak terpengaruh [P].

### Product License → Transaction
**Relasi:** Customer/Supplier, Product License sebagai Upstream.
**Sinkron [P]:** `CheckEntitlement(corporate_id, feature_code)`. Transaction memetakan jenis transaksi ke `feature_code`.
**Bila tidak tersedia:** transaksi baru ditolak (fail closed).

### Corporate → Product License
**Relasi:** Corporate sebagai Upstream; Product License menjadi Conformist terhadap event status.
**Asinkron [P]:** `CorporateRegistered`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed`.

### Authority → Product License
**Relasi:** Customer/Supplier, Authority sebagai Upstream.
**Sinkron:** `CheckPermission` dengan izin `license.*` (§11.1). Bila gagal, aksi pengelolaan ditolak; RPC keputusan tidak terpengaruh.

### Product License → Notification, Audit
**Relasi:** Published Language. Kegagalan konsumen tidak membatalkan perubahan lisensi.

Tidak ada relasi Partnership maupun Shared Kernel. Workflow tidak memerlukan lisensi; konfigurasi untuk produk yang belum dilisensikan tidak berbahaya karena Transaction tetap menolaknya.

---

# 7. Model Domain

## 7.1 Diagram Kelas

```mermaid
classDiagram
    class Product {
        <<Aggregate Root>>
        ProductCode code
        String name
        ProductStatus status
    }
    class ProductFeature {
        <<Value Object>>
        FeatureCode code
        Inclusion inclusion
    }
    class ProductLicense {
        <<Aggregate Root>>
        LicenseId id
        CorporateId corporateId
        ProductCode productCode
        AdminStatus status
        ValidityPeriod period
        FeatureCode[] optionalFeatures
        String agreementRef
        long version
        effectiveStatus(today)
        entitlements(today)
        update(period, features)
        suspend(category)
        reactivate()
        terminate(cause)
    }
    class ValidityPeriod {
        <<Value Object>>
        LocalDate from
        LocalDate until
        contains(today)
    }
    class LicenseChangeRequest {
        <<Aggregate Root>>
        RequestId id
        ChangeType type
        CorporateId corporateId
        ProductCode productCode
        LicenseContent proposed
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
    Product "1" *-- "1..*" ProductFeature
    ProductLicense "1" *-- "1" ValidityPeriod
    ProductLicense ..> Product : productCode
    LicenseChangeRequest ..> ProductLicense : corporateId, productCode
```

## 7.2 Aggregate

### Product
**Batas konsistensi:** satu produk beserta fiturnya. Isinya diubah lewat rilis.
**Invarian:** sedikitnya satu fitur; kode tidak pernah dipakai ulang untuk arti lain.

### ProductLicense
**Batas konsistensi:** satu lisensi satu korporasi atas satu produk.
**Invarian:** paling banyak satu lisensi yang belum diakhiri per korporasi dan produk; tanggal akhir tidak mendahului tanggal mulai; fitur yang dipilih berstatus opsional pada produk itu; `TERMINATED` bersifat final.

### LicenseChangeRequest
**Batas konsistensi:** satu pengajuan beserta keputusannya.
**Invarian:** maker dan signer berbeda; hanya `PENDING` yang dapat diputuskan; isi tidak berubah setelah diajukan.

Entitlement bukan aggregate. Ia hasil perhitungan dari lisensi, produk, tanggal, dan status korporasi, sehingga tidak dapat berbeda dari sumbernya.

## 7.3 Value Object

| Value Object | Aturan |
|---|---|
| `ProductCode` | Huruf besar, misalnya `API_ACCESS` |
| `FeatureCode` | `<modul>.<fitur>`, ditetapkan modul penyedia fitur |
| `Inclusion` | `INCLUDED`, `OPTIONAL` |
| `ValidityPeriod` | Tanggal akhir boleh kosong, artinya tanpa batas |
| `ChangeType` | `GRANT_LICENSE`, `UPDATE_LICENSE`, `SUSPEND_LICENSE`, `REACTIVATE_LICENSE`, `TERMINATE_LICENSE` |
| `SuspensionCategory` | `COMMERCIAL`, `RISK`, `CORPORATE_REQUEST` |
| `ContentDigest` | SHA-256 dari serialisasi kanonis (RFC 8785) `request_id` dan isi pengajuan |

## 7.4 Domain Service dan Repository

| Nama | Jenis | Tanggung jawab |
|---|---|---|
| `EntitlementEvaluator` | Domain Service | Memutuskan ketersediaan produk atau fitur dari lisensi, tanggal, dan status korporasi |
| `BusinessCalendar` | Domain Service | Menentukan tanggal hari ini di Asia/Jakarta |
| `ProductRepository` | Port | Baca katalog |
| `LicenseRepository` | Port | Ambil dan simpan dengan pemeriksaan `version` |
| `ChangeRequestRepository` | Port | Simpan, kunci, dan cari pengajuan |
| `CorporateProjectionRepository` | Port | Status korporasi dari event |
| `PermissionPort` | Port | `CheckPermission` ke Authority |

---

# 8. Kebutuhan Fungsional

Prioritas: **Must** wajib untuk MVP, **Should** diharapkan pada MVP, **Could** dapat ditunda. Kebutuhan di luar MVP ada di §19.

"Alur pengajuan" di bawah berarti FR-CHG-001 sampai FR-CHG-006.

## 8.1 Katalog Produk

### FR-CAT-001: Melihat Katalog Produk
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator  
**Deskripsi:** Menampilkan produk beserta fitur dan statusnya (§11.1).  
**Aturan bisnis:** BR-PL-004 · **User story:** US-PL-001  
**Prasyarat:** Izin `license.admin.read`.  
**Alur utama:**
1. Admin membuka katalog.
2. Sistem menampilkan produk, fitur bawaan, dan fitur opsional.

**Alur alternatif:** Produk `RETIRED` tetap tampil, tetapi tidak dapat diberikan lagi.  
**Alur pengecualian:** —  
**Pascakondisi:** Tidak ada perubahan data. Katalog hanya berubah lewat rilis.

## 8.2 Pengelolaan Lisensi

### FR-LIC-001: Melihat Lisensi Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator  
**Deskripsi:** Mencari lisensi menurut korporasi, produk, status efektif, atau tanggal akhir.  
**Aturan bisnis:** BR-PL-006 · **User story:** US-PL-013  
**Prasyarat:** Izin `license.admin.read`.  
**Alur utama:**
1. Admin memasukkan filter.
2. Sistem menghitung status efektif dan menampilkan hasil.

**Alur alternatif:** Status korporasi tampil terpisah dari status lisensi.  
**Alur pengecualian:** Lisensi tidak ada → `ERR-PL-001`.  
**Pascakondisi:** Tidak ada perubahan data.

### FR-LIC-002: Melihat Produk Sendiri
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Corporate Admin, Corporate SysAdmin, Corporate User  
**Deskripsi:** Admin korporasi melihat lisensinya; semua pengguna korporasi mendapat daftar fitur yang tersedia untuk menyusun menu.  
**Aturan bisnis:** BR-PL-006, BR-PL-010 · **User story:** US-PL-009  
**Prasyarat:** Daftar lisensi memerlukan izin `license.corporate.read`; daftar fitur cukup dengan login.  
**Alur utama:**
1. Sistem mengambil korporasi dari token.
2. Sistem menampilkan lisensi, atau fitur yang saat ini tersedia.

**Alur alternatif:** Referensi perjanjian dan catatan internal bank tidak ditampilkan.  
**Alur pengecualian:** —  
**Pascakondisi:** Menu hanya bantuan tampilan; setiap aksi tetap diperiksa di service.

### FR-LIC-003: Memberi Lisensi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Memberi satu produk kepada satu korporasi dengan fitur opsional, masa berlaku, dan referensi perjanjian.  
**Aturan bisnis:** BR-PL-001, BR-PL-002, BR-PL-003, BR-PL-004, BR-PL-007 · **User story:** US-PL-001  
**Prasyarat:** Korporasi `ACTIVE`; produk `AVAILABLE`; belum ada lisensi produk itu yang belum diakhiri.  
**Alur utama:**
1. Maker memilih korporasi, produk, fitur opsional, dan masa berlaku.
2. Sistem memvalidasi isian.
3. Alur pengajuan dijalankan.
4. Setelah disetujui, lisensi dibuat dan `LicenseGranted` dipancarkan.

**Alur alternatif:** Tanggal mulai kosong atau sudah lewat saat disetujui → dimulai pada tanggal persetujuan. Tanggal mulai di masa depan → `SCHEDULED`.  
**Alur pengecualian:** Produk tidak tersedia → `ERR-PL-002`; lisensi sudah ada → `ERR-PL-003`; tanggal tidak sah → `ERR-PL-004`; fitur tidak sah → `ERR-PL-005`; korporasi tidak aktif → `ERR-PL-007`; tanpa referensi perjanjian → `ERR-PLR-010`.  
**Pascakondisi:** Entitlement tersedia sejak tanggal mulai.

### FR-LIC-004: Mengubah dan Memperpanjang Lisensi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengubah tanggal akhir atau fitur opsional lisensi yang belum diakhiri.  
**Aturan bisnis:** BR-PL-001, BR-PL-003, BR-PL-004, BR-PL-007 · **User story:** US-PL-003, US-PL-004  
**Prasyarat:** Lisensi tidak `TERMINATED`.  
**Alur utama:**
1. Maker mengubah tanggal akhir atau fitur.
2. Alur pengajuan dijalankan dengan perbedaan sebelum dan sesudah.
3. Setelah disetujui, `LicenseUpdated` dipancarkan.

**Alur alternatif:** Lisensi sudah `EXPIRED` → masa baru dimulai pada tanggal persetujuan, tanpa mengisi jeda. Lisensi yang disuspensi tetap disuspensi.  
**Alur pengecualian:** Tanggal akhir sebelum hari ini → `ERR-PL-004`; produk `RETIRED` diperpanjang → `ERR-PL-002`; tidak ada perbedaan → `ERR-PL-008`.  
**Pascakondisi:** Mengurangi masa berlaku atau fitur langsung berlaku setelah disetujui.

### FR-LIC-005: Menyuspensi Lisensi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Menghentikan satu produk sementara tanpa menghapus lisensinya.  
**Aturan bisnis:** BR-PL-001, BR-PL-005, BR-PL-008 · **User story:** US-PL-005  
**Prasyarat:** Status administratif `GRANTED` dan lisensi belum berakhir.  
**Alur utama:**
1. Maker mengisi kategori dan alasan.
2. Alur pengajuan dijalankan.
3. Setelah disetujui, seluruh fitur dari lisensi itu tidak tersedia dan `LicenseSuspended` dipancarkan.

**Alur alternatif:** —  
**Alur pengecualian:** Status tidak sesuai → `ERR-PL-006`.  
**Pascakondisi:** Masa berlaku tetap berjalan selama suspensi.

### FR-LIC-006: Mereaktivasi Lisensi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengembalikan lisensi yang disuspensi.  
**Aturan bisnis:** BR-PL-001, BR-PL-005 · **User story:** US-PL-005  
**Prasyarat:** Status administratif `SUSPENDED`; lisensi belum berakhir; korporasi `ACTIVE`.  
**Alur utama:**
1. Maker mengisi alasan.
2. Alur pengajuan dijalankan.
3. Setelah disetujui, `LicenseReactivated` dipancarkan.

**Alur alternatif:** Lisensi berakhir selama suspensi → perpanjang lebih dulu, lalu reaktivasi.  
**Alur pengecualian:** Status tidak sesuai → `ERR-PL-006`; korporasi tidak aktif → `ERR-PL-007`.  
**Pascakondisi:** Fitur yang sama tersedia lagi.

### FR-LIC-007: Mengakhiri Lisensi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Mengakhiri lisensi secara permanen sebelum tanggal akhirnya.  
**Aturan bisnis:** BR-PL-001, BR-PL-005 · **User story:** US-PL-006  
**Prasyarat:** Lisensi belum `TERMINATED`.  
**Alur utama:**
1. Maker mengisi alasan.
2. Alur pengajuan dijalankan dengan peringatan `FINAL_ACTION`.
3. Setelah disetujui, `LicenseTerminated` dipancarkan.

**Alur alternatif:** Produk yang sama dapat diberikan lagi sebagai lisensi baru.  
**Alur pengecualian:** Sudah diakhiri → `ERR-PL-006`.  
**Pascakondisi:** Histori lisensi lama tetap tersimpan.

### FR-LIC-008: Mulai dan Berakhir menurut Tanggal
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Sistem, Scheduler  
**Deskripsi:** Lisensi tersedia sejak awal tanggal mulai dan berhenti setelah tanggal akhir, tanpa tindakan manusia.  
**Aturan bisnis:** BR-PL-006, BR-PL-009 · **User story:** US-PL-007  
**Prasyarat:** —  
**Alur utama:**
1. Setiap pemeriksaan menghitung status efektif dari tanggal hari ini.
2. Scheduler menemukan lisensi yang status efektifnya berubah.
3. `LicenseActivated` atau `LicenseExpired` dipancarkan satu kali.

**Alur alternatif:** Scheduler terlambat → hanya event yang terlambat; keputusan tetap tepat.  
**Alur pengecualian:** —  
**Pascakondisi:** Pada MVP tidak ada masa tenggang setelah tanggal akhir (OQ-02).

### FR-LIC-009: Pengingat Berakhir
**Prioritas:** Should · **Tahap:** MVP · **Aktor:** Scheduler  
**Deskripsi:** Memberi tahu bank dan admin korporasi 30 hari dan 7 hari sebelum lisensi berakhir [P].  
**Aturan bisnis:** BR-PL-009 · **User story:** US-PL-008  
**Prasyarat:** Lisensi `ACTIVE` dan memiliki tanggal akhir.  
**Alur utama:**
1. Scheduler menemukan lisensi yang mendekati tanggal akhir.
2. `LicenseExpiring` dipancarkan satu kali untuk setiap batas dan tanggal akhir.

**Alur alternatif:** Tanggal akhir diperpanjang → pengingat dihitung ulang untuk tanggal baru.  
**Alur pengecualian:** —  
**Pascakondisi:** Isi pesan dan penerima diatur Notification.

### FR-LIC-010: Mengikuti Status Korporasi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Sistem  
**Deskripsi:** Lisensi mengikuti keadaan korporasi tanpa pengajuan tambahan.  
**Aturan bisnis:** BR-PL-008 · **User story:** US-PL-012  
**Prasyarat:** —  
**Alur utama:**
1. `CorporateRegistered` → korporasi dapat dipilih saat memberi lisensi.
2. `CorporateSuspended` → semua pemeriksaan ditolak, tetapi status lisensi tidak berubah.
3. `CorporateReactivated` → entitlement tersedia lagi.
4. `CorporateClosed` → semua lisensi diakhiri dan pengajuan terbuka menjadi `STALE`.

**Alur alternatif:** Event lama atau berulang diabaikan menurut `source_version`.  
**Alur pengecualian:** —  
**Pascakondisi:** Lisensi yang disuspensi bank tetap disuspensi setelah korporasi direaktivasi.

## 8.3 Pengajuan dan Persetujuan (Dual Control)

### FR-CHG-001: Mengajukan Perubahan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (maker)  
**Deskripsi:** Satu pengajuan mengubah satu produk pada satu korporasi.  
**Aturan bisnis:** BR-PL-001, BR-PL-011 · **User story:** US-PL-001  
**Prasyarat:** Izin `license.change.submit`.  
**Alur utama:**
1. Periksa izin ke Authority.
2. Validasi isi sesuai jenis perubahan.
3. Simpan `PENDING` dengan `base_version`, digest, dan masa berlaku 7 hari.
4. Pancarkan `LicenseChangeSubmitted`.

**Alur alternatif:** —  
**Alur pengecualian:** Masih ada pengajuan untuk korporasi dan produk itu → `ERR-PLR-009`; tidak berwenang → `ERR-PLR-007`; korporasi tidak dikenal → `ERR-PL-009`.  
**Pascakondisi:** Lisensi yang berlaku belum berubah.

### FR-CHG-002: Memeriksa Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator  
**Deskripsi:** Menampilkan perbedaan masa berlaku dan fitur, serta peringatan.  
**Aturan bisnis:** BR-PL-011 · **User story:** US-PL-002  
**Prasyarat:** Izin `license.admin.read`.  
**Alur utama:**
1. Signer membuka pengajuan.
2. Sistem menampilkan perbedaan, peringatan, dan digest.

**Alur alternatif:** Peringatan yang tersedia: `FINAL_ACTION`, `NO_END_DATE`, `FEATURE_REMOVED`, dan `PERIOD_SHORTENED`.  
**Alur pengecualian:** Tidak ada → `ERR-PLR-001`.  
**Pascakondisi:** Tidak ada perubahan data.

### FR-CHG-003: Menyetujui Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (signer)  
**Deskripsi:** Persetujuan dan perubahan lisensi terjadi dalam satu transaksi.  
**Aturan bisnis:** BR-PL-001, BR-PL-002, BR-PL-007, BR-PL-012 · **User story:** US-PL-002  
**Prasyarat:** Pengajuan `PENDING`; izin `license.change.approve`; token AAL2.  
**Alur utama:**
1. Periksa izin ke Authority.
2. Kunci pengajuan dan lisensi.
3. Periksa signer, status, masa berlaku, digest, dan `base_version`.
4. Ulangi validasi isi, terapkan perubahan, tulis histori dan outbox.

**Alur alternatif:** —  
**Alur pengecualian:** Maker sendiri → `ERR-PLR-002`; sudah diputuskan → `ERR-PLR-003`; digest berbeda → `ERR-PLR-004`; kedaluwarsa → `ERR-PLR-005`; versi berubah → `ERR-PLR-006`; AAL1 → `ERR-PLR-008`.  
**Pascakondisi:** Pemeriksaan berikutnya memakai lisensi yang baru.

### FR-CHG-004: Menolak Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator (signer)  
**Deskripsi:** Signer menolak dengan alasan.  
**Aturan bisnis:** BR-PL-001, BR-PL-012 · **User story:** US-PL-014  
**Prasyarat:** Sama dengan FR-CHG-003.  
**Alur utama:**
1. Signer mengisi alasan.
2. Status menjadi `REJECTED` dan maker diberi tahu.

**Alur alternatif:** —  
**Alur pengecualian:** Tanpa alasan → `ERR-REQUEST-003`.  
**Pascakondisi:** Lisensi yang berlaku tidak berubah.

### FR-CHG-005: Membatalkan Pengajuan
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Maker pengaju  
**Deskripsi:** Maker menarik pengajuannya sendiri.  
**Aturan bisnis:** BR-PL-011 · **User story:** US-PL-014  
**Prasyarat:** Pengajuan masih `PENDING`.  
**Alur utama:**
1. Maker memilih batalkan.
2. Status menjadi `CANCELLED`.

**Alur alternatif:** —  
**Alur pengecualian:** Bukan maker → `ERR-PLR-001`; bukan `PENDING` → `ERR-PLR-003`.  
**Pascakondisi:** Produk itu dapat diajukan lagi.

### FR-CHG-006: Kedaluwarsa dan Usang
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Scheduler, sistem  
**Deskripsi:** Pengajuan yang terlalu lama atau tidak lagi sesuai tidak dapat disetujui.  
**Aturan bisnis:** BR-PL-011 · **User story:** US-PL-014  
**Prasyarat:** Pengajuan `PENDING`.  
**Alur utama:**
1. Yang melewati 7 hari menjadi `EXPIRED`.
2. Versi lisensi berubah atau korporasi ditutup → `STALE`.

**Alur alternatif:** Lisensi yang berakhir menurut tanggal tidak mengubah versi, sehingga pengajuan perpanjangannya tetap dapat disetujui.  
**Alur pengecualian:** —  
**Pascakondisi:** Maker membuat pengajuan baru bila masih diperlukan.

## 8.4 Keputusan Entitlement

### FR-ENT-001: Memeriksa Produk
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Identity, Authentication  
**Deskripsi:** Menjawab apakah korporasi saat ini memiliki satu produk [C].  
**Aturan bisnis:** BR-PL-006, BR-PL-008, BR-PL-010 · **User story:** US-PL-010  
**Prasyarat:** Pemanggil terdaftar untuk RPC ini.  
**Alur utama:**
1. Terima `corporate_id` dan `product_code`.
2. Pastikan korporasi `ACTIVE`.
3. Hitung status efektif lisensi.
4. Kembalikan jawaban beserta alasan.

**Alur alternatif:** Tidak memiliki produk bukan galat: RPC sukses dengan `has_product = false`.  
**Alur pengecualian:** Kode tidak dikenal → `false` dengan `UNKNOWN_PRODUCT`, dan dicatat.  
**Pascakondisi:** Hanya `ACTIVE` yang dijawab `true`.

### FR-ENT-002: Memeriksa Fitur
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Transaction Module  
**Deskripsi:** Menjawab apakah korporasi saat ini memiliki satu fitur, dari produk mana pun.  
**Aturan bisnis:** BR-PL-006, BR-PL-008, BR-PL-010 · **User story:** US-PL-004, US-PL-011  
**Prasyarat:** Pemanggil terdaftar untuk RPC ini.  
**Alur utama:**
1. Terima `corporate_id` dan `feature_code`.
2. Cari lisensi `ACTIVE` yang memuat fitur itu, sebagai bawaan atau pilihan.
3. Kembalikan jawaban, alasan, dan produk sumbernya.

**Alur alternatif:** Lebih dari satu lisensi memuat fitur itu → cukup satu yang `ACTIVE`.  
**Alur pengecualian:** Kode tidak dikenal → `false` dengan `UNKNOWN_FEATURE`, dan dicatat.  
**Pascakondisi:** Transaction tetap memeriksa Authority dan Workflow secara terpisah.

## 8.5 Audit

### FR-AUD-001: Histori Lisensi
**Prioritas:** Must · **Tahap:** MVP · **Aktor:** Bank Administrator  
**Deskripsi:** Mencatat setiap perubahan lisensi beserta penyebab, maker, signer, serta keadaan sebelum dan sesudah.  
**Aturan bisnis:** BR-PL-009 · **User story:** US-PL-013  
**Prasyarat:** Izin `license.admin.read`.  
**Alur utama:**
1. Admin membuka histori satu lisensi.
2. Sistem menampilkan catatan terbaru lebih dulu.

**Alur alternatif:** Pengakhiran otomatis tampil dengan penyebab `CORPORATE_CLOSED`.  
**Alur pengecualian:** Lisensi tidak ada → `ERR-PL-001`.  
**Pascakondisi:** Hak korporasi pada tanggal tertentu dapat direkonstruksi.

## 8.6 Aturan Bisnis

| ID | Aturan | Status |
|---|---|---|
| BR-PL-001 | Setiap perubahan oleh manusia diajukan satu Bank Administrator dan disetujui Bank Administrator lain; tidak dapat dikonfigurasi | [C] |
| BR-PL-002 | Satu korporasi memiliki paling banyak satu lisensi yang belum diakhiri untuk satu produk | [P] |
| BR-PL-003 | Fitur yang dipilih harus berstatus `OPTIONAL` pada produk itu; fitur `INCLUDED` selalu ikut | [P] |
| BR-PL-004 | Produk `RETIRED` tidak dapat diberikan atau diperpanjang; lisensi yang ada berlaku sampai tanggal akhirnya | [P] |
| BR-PL-005 | `TERMINATED` bersifat final | [P] |
| BR-PL-006 | Status efektif dihitung saat ditanya, menurut tanggal di Asia/Jakarta; kedua tanggal batas termasuk | [P] |
| BR-PL-007 | Masa berlaku tidak pernah dimulai sebelum tanggal persetujuan | [P] |
| BR-PL-008 | Lisensi hanya memberi hak selama korporasi `ACTIVE`; penutupan korporasi mengakhiri semua lisensinya | [P] |
| BR-PL-009 | Setiap mulai, berakhir, dan pengingat diumumkan tepat satu kali untuk setiap masa berlaku | [P] |
| BR-PL-010 | Lisensi tidak pernah memberi izin kepada pengguna, dan izin tidak pernah menggantikan lisensi | [C] |
| BR-PL-011 | Satu pasangan korporasi dan produk memiliki paling banyak satu pengajuan `PENDING` | [P] |
| BR-PL-012 | Persetujuan dan penolakan memerlukan AAL2 | [P] |

---

# 9. User Story & Kriteria Penerimaan

Seluruh user story berada di bounded context Product License.

## US-PL-001 — Memberi Produk kepada Korporasi
**Sebagai** Bank Administrator (maker), **saya ingin** memberi produk sesuai perjanjian, **agar** korporasi dapat memakainya pada tanggal yang disepakati.

**Deskripsi:** Satu pengajuan untuk satu produk.  
**Kebutuhan:** FR-CAT-001, FR-LIC-003, FR-CHG-001  
**Aturan bisnis:** BR-PL-001, BR-PL-002, BR-PL-003, BR-PL-007  
**Dependency:** Corporate (`CorporateRegistered`), Authority

**Kriteria Penerimaan:**
- **Given** ACME `ACTIVE` dan belum memiliki `API_ACCESS`, **When** saya mengajukan lisensi 1 Januari sampai 31 Desember 2027, **Then** pengajuan `PENDING` dan `HasProduct` masih menjawab `false`.
- **Given** lisensi disetujui pada 26 Desember 2026, **When** tanggal mulai belum tiba, **Then** status efektifnya `SCHEDULED`.

**Skenario negatif:**
- Lisensi produk itu sudah ada → `ERR-PL-003`.
- Tanggal akhir sebelum tanggal mulai → `ERR-PL-004`.
- Tanpa referensi perjanjian → `ERR-PLR-010`.
- Korporasi disuspensi → `ERR-PL-007`.

## US-PL-002 — Memeriksa dan Menyetujui
**Sebagai** Bank Administrator (signer), **saya ingin** melihat perubahan lisensi sebelum menyetujui, **agar** korporasi tidak menerima hak di luar perjanjian.

**Deskripsi:** Signer mencocokkan dengan perjanjian di luar sistem.  
**Kebutuhan:** FR-CHG-002, FR-CHG-003  
**Aturan bisnis:** BR-PL-001, BR-PL-012  
**Dependency:** Authentication (AAL), Authority

**Kriteria Penerimaan:**
- **Given** pengajuan tanpa tanggal akhir, **When** saya membukanya, **Then** peringatan `NO_END_DATE` tampil.
- **Given** saya memegang AAL2 dan bukan maker, **When** saya menyetujui, **Then** lisensi diterapkan dan tercatat di histori.

**Skenario negatif:**
- Saya maker pengajuan itu → `ERR-PLR-002`.
- Korporasi ditutup sejak diajukan → `ERR-PLR-003`, karena pengajuan sudah `STALE`.

## US-PL-003 — Memperpanjang Lisensi
**Sebagai** Bank Administrator (maker), **saya ingin** mengubah tanggal akhir lisensi, **agar** layanan korporasi tidak terputus.

**Deskripsi:** Perpanjangan memakai lisensi yang sama, sehingga historinya menyatu.  
**Kebutuhan:** FR-LIC-004  
**Aturan bisnis:** BR-PL-004, BR-PL-005, BR-PL-007  
**Dependency:** —

**Kriteria Penerimaan:**
- **Given** lisensi berakhir 31 Desember, **When** perpanjangan sampai tahun berikutnya disetujui pada 20 Desember, **Then** lisensi berlanjut tanpa jeda.
- **Given** lisensi sudah berakhir 5 hari, **When** perpanjangan disetujui hari ini, **Then** masa baru dimulai hari ini dan jeda 5 hari tetap tercatat.

**Skenario negatif:**
- Tanggal akhir sudah lewat → `ERR-PL-004`.
- Lisensi sudah diakhiri → `ERR-PL-006`.

## US-PL-004 — Mengubah Fitur Lisensi
**Sebagai** Bank Administrator (maker), **saya ingin** menambah atau mencabut fitur opsional, **agar** lisensi mengikuti perubahan perjanjian.

**Deskripsi:** Fitur bawaan tidak dapat dicabut satu per satu.  
**Kebutuhan:** FR-LIC-004, FR-ENT-002  
**Aturan bisnis:** BR-PL-003  
**Dependency:** Transaction

**Kriteria Penerimaan:**
- **Given** lisensi aktif tanpa fitur opsional, **When** penambahan fitur disetujui, **Then** `CheckEntitlement` menjawab `true` untuk fitur itu.

**Skenario negatif:**
- Fitur milik produk lain → `ERR-PL-005`.
- Tidak ada yang berubah → `ERR-PL-008`.

## US-PL-005 — Menghentikan Satu Produk Sementara
**Sebagai** Bank Administrator (maker), **saya ingin** menyuspensi satu produk, **agar** produk lain milik korporasi tetap berjalan.

**Deskripsi:** Berbeda dari suspensi korporasi, yang menghentikan semuanya.  
**Kebutuhan:** FR-LIC-005, FR-LIC-006  
**Aturan bisnis:** BR-PL-005, BR-PL-008  
**Dependency:** Notification

**Kriteria Penerimaan:**
- **Given** ACME memiliki dua lisensi aktif, **When** suspensi salah satunya disetujui, **Then** hanya fitur dari lisensi itu yang tidak tersedia.
- **Given** lisensi disuspensi, **When** reaktivasi disetujui sebelum tanggal akhir, **Then** fitur yang sama tersedia lagi dengan tanggal akhir yang sama.

**Skenario negatif:**
- Menyuspensi lisensi yang sudah berakhir → `ERR-PL-006`.
- Mereaktivasi saat korporasi disuspensi → `ERR-PL-007`.

## US-PL-006 — Mengakhiri Lisensi
**Sebagai** Bank Administrator (maker), **saya ingin** mengakhiri lisensi sebelum waktunya, **agar** hak berhenti saat perjanjian diputus.

**Deskripsi:** Tidak dapat dibatalkan; pemberian ulang membuat lisensi baru.  
**Kebutuhan:** FR-LIC-007  
**Aturan bisnis:** BR-PL-002, BR-PL-005  
**Dependency:** —

**Kriteria Penerimaan:**
- **Given** lisensi aktif, **When** pengakhiran disetujui, **Then** `HasProduct` menjawab `false` dan lisensi tidak dapat direaktivasi.
- **Given** lisensi lama sudah diakhiri, **When** produk yang sama diberikan lagi, **Then** lisensi baru dibuat dengan histori sendiri.

**Skenario negatif:**
- Mengakhiri dua kali → `ERR-PL-006`.

## US-PL-007 — Lisensi Berakhir Tepat Waktu
**Sebagai** Petugas kepatuhan, **saya ingin** lisensi berhenti otomatis setelah tanggal akhir, **agar** tidak ada produk yang dipakai tanpa perjanjian.

**Deskripsi:** Tidak bergantung pada proses terjadwal.  
**Kebutuhan:** FR-LIC-008  
**Aturan bisnis:** BR-PL-006, BR-PL-009  
**Dependency:** —

**Kriteria Penerimaan:**
- **Given** tanggal akhir 31 Desember 2027, **When** diperiksa pada 31 Desember 2027 pukul 23.59 WIB, **Then** jawabannya `true`.
- **Given** lisensi yang sama dan scheduler sedang mati, **When** diperiksa pada 1 Januari 2028 pukul 00.00 WIB, **Then** jawabannya `false` dengan `LICENSE_EXPIRED`.

**Skenario negatif:**
- Scheduler berjalan dua kali → `LicenseExpired` tetap dipancarkan satu kali.

## US-PL-008 — Diingatkan sebelum Berakhir
**Sebagai** Bank Administrator / Corporate Admin, **saya ingin** diingatkan sebelum lisensi berakhir, **agar** perpanjangan sempat diproses.

**Deskripsi:** Dua pengingat: 30 hari dan 7 hari [P].  
**Kebutuhan:** FR-LIC-009  
**Aturan bisnis:** BR-PL-009  
**Dependency:** Notification

**Kriteria Penerimaan:**
- **Given** lisensi berakhir dalam 30 hari, **When** scheduler berjalan, **Then** `LicenseExpiring` dipancarkan satu kali untuk batas 30 hari.

**Skenario negatif:**
- Lisensi tanpa tanggal akhir → tidak ada pengingat.

## US-PL-009 — Melihat Produk Korporasi Saya
**Sebagai** Corporate Admin / Corporate User, **saya ingin** melihat produk dan fitur yang tersedia, **agar** saya tahu apa yang dapat dipakai dan sampai kapan.

**Deskripsi:** Admin melihat rincian lisensi; pengguna biasa hanya mendapat menu yang sesuai.  
**Kebutuhan:** FR-LIC-002  
**Aturan bisnis:** BR-PL-006, BR-PL-010  
**Dependency:** Authority

**Kriteria Penerimaan:**
- **Given** saya Corporate Admin, **When** saya membuka daftar produk, **Then** produk, fitur, dan tanggal akhirnya tampil.
- **Given** korporasi saya tidak memiliki fitur tertentu, **When** saya login, **Then** menu fitur itu tidak tampil.

**Skenario negatif:**
- Pengguna biasa membuka daftar lisensi → `ERR-PLR-007`.

## US-PL-010 — Memeriksa Produk sebelum Membuka Kapabilitas
**Sebagai** Identity Module / Authentication Module, **saya ingin** mengetahui apakah korporasi memiliki produk, **agar** API client dan faktor premium hanya dibuat untuk yang berhak.

**Deskripsi:** Hanya saat pendaftaran, tidak pada jalur login.  
**Kebutuhan:** FR-ENT-001  
**Aturan bisnis:** BR-PL-006, BR-PL-008, BR-PL-010  
**Dependency:** Identity, Authentication

**Kriteria Penerimaan:**
- **Given** ACME memiliki `API_ACCESS` yang `ACTIVE`, **When** Identity memanggil `HasProduct`, **Then** jawabannya `true`.
- **Given** lisensi itu disuspensi antara pengajuan dan penandatanganan, **When** Identity memeriksa lagi saat penandatanganan, **Then** jawabannya `false` dan Identity mengembalikan `ERR-CR-011`.

**Skenario negatif:**
- Service tidak tersedia → pendaftaran API client atau faktor premium ditolak; login tetap berjalan.
- Kode produk salah ketik → `false` dengan `UNKNOWN_PRODUCT`.

## US-PL-011 — Memeriksa Fitur Transaksi
**Sebagai** Transaction Module, **saya ingin** mengetahui apakah jenis transaksi tersedia bagi korporasi, **agar** transaksi atas produk yang tidak dilisensikan ditolak sejak awal.

**Deskripsi:** Terpisah dari pemeriksaan kewenangan pengguna.  
**Kebutuhan:** FR-ENT-002  
**Aturan bisnis:** BR-PL-006, BR-PL-008, BR-PL-010  
**Dependency:** Transaction, Authority

**Kriteria Penerimaan:**
- **Given** lisensi yang memuat `transaction.domestic_transfer` berstatus `ACTIVE`, **When** `CheckEntitlement` dipanggil, **Then** jawabannya `true` beserta kode produknya.
- **Given** pengguna memiliki `payment_maker` tetapi korporasinya tidak berlisensi, **When** pengguna membuat transfer, **Then** Transaction menolaknya karena lisensi, bukan karena izin.

**Skenario negatif:**
- Korporasi disuspensi → `false` dengan `CORPORATE_NOT_ACTIVE`.

## US-PL-012 — Mengikuti Status Korporasi
**Sebagai** Petugas operasional bank, **saya ingin** lisensi mengikuti status korporasi secara otomatis, **agar** saya tidak perlu mengubah setiap lisensi.

**Deskripsi:** Dipicu event Corporate.  
**Kebutuhan:** FR-LIC-010  
**Aturan bisnis:** BR-PL-005, BR-PL-008  
**Dependency:** Corporate

**Kriteria Penerimaan:**
- **Given** ACME disuspensi lalu direaktivasi, **When** kedua event diterapkan, **Then** lisensi yang sebelumnya aktif tersedia lagi tanpa pengajuan.
- **Given** ACME ditutup, **When** event diterapkan, **Then** semua lisensinya `TERMINATED` dengan penyebab `CORPORATE_CLOSED`.

**Skenario negatif:**
- Event yang lebih lama tiba terlambat → diabaikan.

## US-PL-013 — Mencari Lisensi dan Historinya
**Sebagai** Bank Administrator, **saya ingin** mencari lisensi dan melihat perubahannya, **agar** pertanyaan dan sengketa dapat dijawab dengan bukti.

**Deskripsi:** Histori tidak dapat diubah.  
**Kebutuhan:** FR-LIC-001, FR-AUD-001  
**Aturan bisnis:** BR-PL-006, BR-PL-009  
**Dependency:** —

**Kriteria Penerimaan:**
- **Given** lisensi pernah diperpanjang dua kali, **When** saya membuka historinya, **Then** setiap perubahan tampil dengan maker, signer, dan masa berlaku lama dan baru.

**Skenario negatif:**
- Lisensi tidak ada → `ERR-PL-001`.

## US-PL-014 — Menolak dan Membatalkan
**Sebagai** Bank Administrator, **saya ingin** menolak usulan yang keliru, atau menarik usulan saya sendiri, **agar** lisensi yang salah tidak pernah berlaku.

**Deskripsi:** Pengajuan yang tidak diputuskan akan kedaluwarsa.  
**Kebutuhan:** FR-CHG-004, FR-CHG-005, FR-CHG-006  
**Aturan bisnis:** BR-PL-001, BR-PL-011  
**Dependency:** Notification

**Kriteria Penerimaan:**
- **Given** pengajuan `PENDING`, **When** signer menolak dengan alasan, **Then** status `REJECTED` dan lisensi tidak berubah.
- **Given** pengajuan berumur lebih dari 7 hari, **When** signer mencoba menyetujui, **Then** sistem mengembalikan `ERR-PLR-005`.

**Skenario negatif:**
- Orang lain membatalkan → `ERR-PLR-001`.

## 9.1 Keterlacakan

| Kebutuhan | Prioritas | User story | Aturan bisnis |
|---|---|---|---|
| FR-CAT-001 | Must | US-PL-001 | BR-PL-004 |
| FR-LIC-001 | Must | US-PL-013 | BR-PL-006 |
| FR-LIC-002 | Must | US-PL-009 | BR-PL-006, BR-PL-010 |
| FR-LIC-003 | Must | US-PL-001 | BR-PL-001, BR-PL-002, BR-PL-003, BR-PL-004, BR-PL-007 |
| FR-LIC-004 | Must | US-PL-003, US-PL-004 | BR-PL-001, BR-PL-003, BR-PL-004, BR-PL-007 |
| FR-LIC-005 | Must | US-PL-005 | BR-PL-001, BR-PL-005, BR-PL-008 |
| FR-LIC-006 | Must | US-PL-005 | BR-PL-001, BR-PL-005 |
| FR-LIC-007 | Must | US-PL-006 | BR-PL-001, BR-PL-005 |
| FR-LIC-008 | Must | US-PL-007 | BR-PL-006, BR-PL-009 |
| FR-LIC-009 | Should | US-PL-008 | BR-PL-009 |
| FR-LIC-010 | Must | US-PL-012 | BR-PL-008 |
| FR-CHG-001 | Must | US-PL-001 | BR-PL-001, BR-PL-011 |
| FR-CHG-002 | Must | US-PL-002 | BR-PL-011 |
| FR-CHG-003 | Must | US-PL-002 | BR-PL-001, BR-PL-002, BR-PL-007, BR-PL-012 |
| FR-CHG-004 | Must | US-PL-014 | BR-PL-001, BR-PL-012 |
| FR-CHG-005 | Must | US-PL-014 | BR-PL-011 |
| FR-CHG-006 | Must | US-PL-014 | BR-PL-011 |
| FR-ENT-001 | Must | US-PL-010 | BR-PL-006, BR-PL-008, BR-PL-010 |
| FR-ENT-002 | Must | US-PL-004, US-PL-011 | BR-PL-006, BR-PL-008, BR-PL-010 |
| FR-AUD-001 | Must | US-PL-013 | BR-PL-009 |

---

# 10. Arsitektur

Gaya arsitektur, teknologi, struktur direktori, dan jaringan mengikuti §2, §3, dan §5 Konvensi Platform. Bagian ini hanya memuat hal yang khusus Product License.

## 10.1 System Context Diagram

```mermaid
flowchart LR
    BA(["Bank Administrator"])
    CA(["Corporate Admin / SysAdmin"])
    CU(["Corporate User"])
    PL["Product License Service"]
    ASK["Modul yang bertanya<br/>Identity, Authentication, Transaction"]
    CO["Corporate"]
    AZ["Authority"]
    SUP["Notification, Audit"]
    BA -->|"kelola lisensi"| PL
    CA -->|"lihat lisensi"| PL
    CU -->|"fitur untuk menu"| PL
    ASK -->|"tersedia?"| PL
    CO -->|"event status"| PL
    PL -->|"periksa izin"| AZ
    PL -->|event| SUP
```

## 10.2 Container Diagram

```mermaid
flowchart TB
    CPB["Corporate Portal BFF<br/>(Next.js)"]
    BPB["Bank Administration Portal BFF<br/>(Laravel)"]
    KG["Kong"]
    subgraph LIC["Product License Service"]
        API["Product License Service (Go)<br/>REST + gRPC + consumer + scheduler"]
        DB[("PostgreSQL<br/>license")]
    end
    RD[("Redis")]
    KF{{"Kafka"}}
    AZ["Authority Service"]
    CALL["Service pemanggil"]
    CPB --> KG
    BPB --> KG
    KG -->|REST| API
    CALL -->|gRPC| API
    API -->|gRPC| AZ
    API --> DB
    API -->|"katalog respons"| RD
    API -->|outbox relay| KF
    KF -->|"event korporasi"| API
```

Tidak ada komponen infrastruktur baru.

## 10.3 Component Diagram

```mermaid
flowchart TB
    subgraph D["delivery"]
        H["REST handler"]
        G["gRPC handler"]
        E["event consumer"]
        S["scheduler"]
    end
    subgraph U["usecase"]
        U1["pengajuan dan keputusan"]
        U2["pemeriksaan entitlement"]
        U3["pengumuman masa berlaku"]
        U4["sinkronisasi korporasi"]
    end
    subgraph M["domain"]
        M1["ProductLicense, Product"]
        M2["LicenseChangeRequest"]
        M3["EntitlementEvaluator, BusinessCalendar"]
    end
    subgraph R["repository"]
        R1["postgres"]
        R2["outbox, inbox"]
        R3["authority client"]
    end
    H --> U1
    H --> U2
    G --> U2
    E --> U4
    S --> U3
    S --> U1
    U1 --> M1
    U1 --> M2
    U2 --> M3
    U3 --> M3
    U4 --> M1
    U1 --> R1
    U1 --> R2
    U1 --> R3
    U2 --> R1
    U3 --> R1
    U3 --> R2
    U4 --> R1
    U4 --> R2
```

## 10.4 Service Dependency Diagram

```mermaid
flowchart LR
    ID["Identity"] -->|HasProduct| PL["Product License"]
    AU["Authentication"] -->|HasProduct| PL
    TX["Transaction"] -->|CheckEntitlement| PL
    PL -->|CheckPermission| AZ["Authority"]
```

Tidak ada ketergantungan melingkar: Authority tidak memanggil siapa pun secara sinkron, dan status korporasi diterima lewat event.

## 10.5 Konsistensi, Kegagalan, dan Idempotensi

| Kebutuhan | Pendekatan |
|---|---|
| Keputusan entitlement | Dihitung dari PostgreSQL primer pada setiap panggilan; pemanggil tidak menyimpan hasil di cache [P] |
| Persetujuan dan perubahan | Satu transaksi basis data; izin diperiksa sebelum transaksi dibuka |
| Status korporasi | Eventual consistency lewat event. Selama jeda, Identity tetap menolak login korporasi yang disuspensi |
| Event berulang atau terlambat | Inbox untuk `event_id`; `source_version` hanya maju |
| Scheduler ganda atau terlambat | Penanda pengumuman per lisensi ditulis bersama outbox; keputusan tidak bergantung pada scheduler |
| Authority tidak tersedia | Aksi pengelolaan ditolak (`ERR-PLR-007`); RPC keputusan tetap berjalan |
| Product License tidak tersedia | Pemanggil menolak kapabilitas berlisensi; login tidak terpengaruh (§6.2) |

---

# 11. Desain REST API dan Kontrak Internal

Kontrak respons mengikuti §7 Konvensi Platform: galat bisnis memakai HTTP 200 dan seluruh skalar bertipe string. Kecuali disebutkan lain, aturan berikut berlaku untuk semua endpoint:

- **Header:** `Authorization: Bearer <token>` ke Kong; service menerima `X-Authenticated-User`. `Content-Type: application/json` untuk body.
- **Status HTTP:** 200 untuk sukses dan galat bisnis; 401 bila konteks pengguna tidak sah; 429 dan 5xx sesuai Konvensi Platform.
- **Galat umum:** `ERR-PLR-007` dan `ERR-REQUEST-*` tidak diulang di tabel.

## 11.1 Katalog, Izin, dan Kode Galat

**Katalog awal.** Hanya `API_ACCESS` yang sudah dipakai PRD lain [C]. Sisanya usulan [P] sampai bank menetapkan daftar produknya (OQ-03).

| Produk | Nama | Fitur | Sifat | Diperiksa oleh |
|---|---|---|---|---|
| `API_ACCESS` | Akses API / host-to-host | `identity.api_client` | `INCLUDED` | Identity |
| `PREMIUM_MFA` | Faktor MFA premium | `authentication.premium_factor` | `INCLUDED` | Authentication |
| `DOMESTIC_PAYMENT` | Pembayaran domestik | `transaction.domestic_transfer` | `INCLUDED` | Transaction |
| | | `transaction.bulk_upload` | `OPTIONAL` | Transaction |

Identity dan Authentication bertanya per produk; Transaction bertanya per fitur, karena satu fitur dapat dijual dalam beberapa produk.

| Izin | Tindakan | Peran di Authority |
|---|---|---|
| `license.admin.read` | Melihat katalog, lisensi, pengajuan, dan histori | `bank_viewer`, `bank_maker`, `bank_signer` |
| `license.change.submit` | Mengajukan dan membatalkan | `bank_maker` |
| `license.change.approve` | Menyetujui dan menolak | `bank_signer` |
| `license.corporate.read` | Melihat lisensi korporasi sendiri | `corporate_admin`, `corporate_sysadmin` |

| Kode | Arti |
|---|---|
| `ERR-PL-001` | Lisensi tidak ditemukan |
| `ERR-PL-002` | Produk tidak ada atau sudah `RETIRED` |
| `ERR-PL-003` | Korporasi sudah memiliki lisensi produk ini yang belum diakhiri |
| `ERR-PL-004` | Masa berlaku tidak valid |
| `ERR-PL-005` | Fitur bukan fitur opsional produk ini |
| `ERR-PL-006` | Status lisensi tidak mengizinkan tindakan ini |
| `ERR-PL-007` | Korporasi tidak aktif |
| `ERR-PL-008` | Tidak ada perbedaan dengan lisensi yang berlaku |
| `ERR-PL-009` | Korporasi tidak dikenal |
| `ERR-PLR-001` | Pengajuan tidak ditemukan atau bukan milik pemanggil |
| `ERR-PLR-002` | Maker tidak dapat memutuskan pengajuannya sendiri |
| `ERR-PLR-003` | Pengajuan tidak lagi `PENDING` |
| `ERR-PLR-004` | Digest tidak cocok dengan isi pengajuan |
| `ERR-PLR-005` | Pengajuan kedaluwarsa |
| `ERR-PLR-006` | Pengajuan usang karena lisensi berubah |
| `ERR-PLR-007` | Tidak berwenang, atau izin tidak dapat diperiksa |
| `ERR-PLR-008` | Diperlukan MFA (AAL2) |
| `ERR-PLR-009` | Masih ada pengajuan `PENDING` untuk korporasi dan produk ini |
| `ERR-PLR-010` | Referensi perjanjian wajib diisi |

## 11.2 API Bank Administrator

Hanya menerima token ber-`aud` Bank Administration Portal. Seluruh path berawalan `/api/v1/license/admin`.

| ID | Method dan path | Tujuan | Izin | Galat khusus |
|---|---|---|---|---|
| API-PL-01 | `GET /products` | Katalog. Query: `status` | `license.admin.read` | — |
| API-PL-02 | `GET /licenses` | Daftar. Query: `corporate_id`, `product_code`, `effective_status`, `ends_before`, `page`, `page_size` (maks. 100) | `license.admin.read` | — |
| API-PL-03 | `GET /licenses/{license_id}` | Rincian lisensi | `license.admin.read` | `ERR-PL-001` |
| API-PL-04 | `GET /licenses/{license_id}/history` | Histori. Query: `page`, `page_size` | `license.admin.read` | `ERR-PL-001` |
| API-PL-05 | `POST /change-requests` | Mengajukan perubahan | `license.change.submit` | `ERR-PL-002..009`, `ERR-PLR-009`, `ERR-PLR-010` |
| API-PL-06 | `GET /change-requests` | Daftar. Query: `status`, `corporate_id`, `product_code`, `mine`, `actionable`, `page`, `page_size` | `license.admin.read` | — |
| API-PL-07 | `GET /change-requests/{request_id}` | Perbedaan, peringatan, dan digest | `license.admin.read` | `ERR-PLR-001` |
| API-PL-08 | `POST /change-requests/{request_id}/approve` | Menyetujui dan menerapkan | `license.change.approve` | `ERR-PLR-001..006`, `ERR-PLR-008`, `ERR-PL-002..007` |
| API-PL-09 | `POST /change-requests/{request_id}/reject` | Menolak. Body: `reason` | `license.change.approve` | `ERR-PLR-001..003`, `ERR-PLR-005`, `ERR-PLR-008` |
| API-PL-10 | `POST /change-requests/{request_id}/cancel` | Membatalkan. Body `{}` | `license.change.submit` | `ERR-PLR-001`, `ERR-PLR-003` |

### API-PL-03 — GET /api/v1/license/admin/licenses/{license_id}
**Response 200 (`data`):**
```json
{
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "corporate_status": "ACTIVE",
  "product_code": "DOMESTIC_PAYMENT",
  "admin_status": "GRANTED",
  "effective_status": "ACTIVE",
  "valid_from": "2027-01-01",
  "valid_until": "2027-12-31",
  "features": [
    { "code": "transaction.domestic_transfer", "inclusion": "INCLUDED" },
    { "code": "transaction.bulk_upload", "inclusion": "OPTIONAL" }
  ],
  "agreement_ref": "PKS/CM/2026/0112",
  "suspension_category": "",
  "open_request_id": "",
  "version": "1"
}
```

### API-PL-05 — POST /api/v1/license/admin/change-requests
**Isi `license` menurut `change_type`:**

| `change_type` | Isi wajib | Isi opsional |
|---|---|---|
| `GRANT_LICENSE` | `agreement_ref` | `valid_from`, `valid_until`, `optional_features` |
| `UPDATE_LICENSE` | Keadaan lengkap: `valid_until` dan `optional_features` | `agreement_ref` |
| `SUSPEND_LICENSE` | `suspension_category` | — |
| `REACTIVATE_LICENSE`, `TERMINATE_LICENSE` | Kosong (`{}`) | — |

**Validasi:** `reason` 1–500 karakter; tanggal berformat `YYYY-MM-DD` dan tidak sebelum hari ini; tanggal akhir kosong berarti tanpa batas; `base_version` `"0"` untuk `GRANT_LICENSE`.
**Request:**
```json
{
  "change_type": "GRANT_LICENSE",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "base_version": "0",
  "reason": "Perjanjian baru",
  "license": {
    "valid_from": "2027-01-01",
    "valid_until": "2027-12-31",
    "optional_features": ["transaction.bulk_upload"],
    "agreement_ref": "PKS/CM/2026/0112"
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
    "request_id": "8f0e1d2c-3b4a-4958-8776-655443322110",
    "status": "PENDING",
    "content_digest": "sha256:4c1f7a0d3b6e9c2f5a8d1b4e7c0f3a6d9b2e5c8f1a4d7b0e3c6f9a2d5b8e1c4f",
    "expires_at": "2027-01-02T08:00:00Z"
  }
}
```
**Response 200 (galat):**
```json
{
  "code": "ERR-PL-003",
  "code_client": "03",
  "title": "License Already Exists",
  "detail": "The corporate already has a license for this product.",
  "type": "https://license.bank.com/errors/ERR-PL-003",
  "instance": "/api/v1/license/admin/change-requests",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "data": { "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071" }
}
```

### API-PL-07 — GET /api/v1/license/admin/change-requests/{request_id}
**Response 200 (`data`):**
```json
{
  "request_id": "8f0e1d2c-3b4a-4958-8776-655443322111",
  "change_type": "UPDATE_LICENSE",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "status": "PENDING",
  "reason": "Perpanjangan satu tahun",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "submitted_at": "2027-12-10T02:00:00Z",
  "expires_at": "2027-12-17T02:00:00Z",
  "base_version": "1",
  "content_digest": "sha256:7b0e3c6f9a2d5b8e1c4f4c1f7a0d3b6e9c2f5a8d1b4e7c0f3a6d9b2e5c8f1a4d",
  "changes": [
    { "path": "valid_until", "change": "CHANGED", "before": "2027-12-31", "after": "2028-12-31" }
  ],
  "warnings": []
}
```

### API-PL-08 — POST /api/v1/license/admin/change-requests/{request_id}/approve
**Request:**
```json
{ "content_digest": "sha256:7b0e3c6f9a2d5b8e1c4f4c1f7a0d3b6e9c2f5a8d1b4e7c0f3a6d9b2e5c8f1a4d" }
```
**Response 200 (`data`):**
```json
{
  "request_id": "8f0e1d2c-3b4a-4958-8776-655443322111",
  "status": "APPROVED",
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "license_version": "2",
  "effective_status": "ACTIVE",
  "applied_at": "2027-12-11T03:00:00Z"
}
```

**API-PL-09 — Request:**
```json
{ "reason": "Tanggal akhir tidak sesuai perjanjian" }
```

Daftar mengembalikan `items`, `page`, `page_size`, dan `total`. API-PL-09 dan 10 mengembalikan `request_id` dan `status`.

## 11.3 API Corporate Portal

Seluruh path berawalan `/api/v1/license/me`. Korporasi diambil dari token.

| ID | Method dan path | Tujuan | Izin | Galat khusus |
|---|---|---|---|---|
| API-PL-11 | `GET /licenses` | Lisensi korporasi sendiri, tanpa `agreement_ref`, `suspension_category`, dan `open_request_id` | `license.corporate.read` | — |
| API-PL-12 | `GET /entitlements` | Fitur yang tersedia sekarang | Login saja | — |

**API-PL-12 — Response 200 (`data`):**
```json
{ "features": ["transaction.domestic_transfer", "transaction.bulk_upload"] }
```

## 11.4 Kontrak gRPC yang Disediakan (`probopass.license.v1.InternalLicenseService`)

| RPC | Pemanggil | Request | Response | Status |
|---|---|---|---|---|
| `HasProduct` | Identity, Authentication | `corporate_id`, `product_code` | `has_product`, `reason` | [C] |
| `CheckEntitlement` | Transaction | `corporate_id`, `feature_code` | `allowed`, `reason`, `product_code`, `license_version` | [P] |

Alasan bila tidak tersedia: `UNKNOWN_CORPORATE`, `CORPORATE_NOT_ACTIVE`, `UNKNOWN_PRODUCT`, `UNKNOWN_FEATURE`, `NO_LICENSE`, `LICENSE_NOT_STARTED`, `LICENSE_SUSPENDED`, `LICENSE_EXPIRED`. Untuk fitur dengan beberapa lisensi yang tidak aktif, alasan yang dikembalikan adalah yang paling dekat dengan aktif: disuspensi, belum mulai, lalu berakhir.

## 11.5 Kontrak yang Dibutuhkan

| Kontrak | Pemilik | Kebutuhan | Status |
|---|---|---|---|
| `CheckPermission` | Authority | Izin `license.*` untuk realm bank dan korporasi | [C] |
| `CorporateRegistered`, `CorporateSuspended`, `CorporateReactivated`, `CorporateClosed` | Corporate | `corporate_id`, `status`, `source_version` | [P], sudah ada di PRD Corporate |

---

# 12. Desain Basis Data

## 12.1 Prinsip Desain

- Basis data PostgreSQL khusus Product License Service; modul lain tidak mengaksesnya, dan tidak ada foreign key lintas basis data.
- Yang disimpan adalah keputusan bank dan tanggal; status efektif dan entitlement selalu dihitung.
- Tanggal memakai tipe `DATE` karena perjanjian berlaku per hari di Asia/Jakarta.
- `version` untuk optimistic locking, dan row lock saat persetujuan.

## 12.2 Kepemilikan Data

| Data | Tabel |
|---|---|
| Katalog | `products`, `product_features` |
| Lisensi | `licenses`, `license_features`, `expiry_reminders` |
| Pengajuan dan histori | `change_requests`, `license_history` |
| Proyeksi | `corporate_projections` |
| Outbox, inbox, katalog respons | `outbox`, `processed_events`, `rc_feature`, `rc_general` (§7.4 dan §9 Konvensi Platform) |

## 12.3 Definisi Tabel

### products, product_features
**Tujuan:** katalog, diisi migrasi dan hanya dibaca aplikasi.

```sql
CREATE TABLE products (
    code         VARCHAR(32) PRIMARY KEY CHECK (code ~ '^[A-Z][A-Z0-9_]+$'),
    name         VARCHAR(100) NOT NULL,
    description  TEXT NOT NULL DEFAULT '',
    status       VARCHAR(16) NOT NULL DEFAULT 'AVAILABLE' CHECK (status IN ('AVAILABLE', 'RETIRED'))
);

CREATE TABLE product_features (
    product_code  VARCHAR(32) NOT NULL REFERENCES products(code),
    feature_code  VARCHAR(64) NOT NULL CHECK (feature_code ~ '^[a-z]+\.[a-z0-9_]+$'),
    name          VARCHAR(100) NOT NULL,
    inclusion     VARCHAR(16) NOT NULL CHECK (inclusion IN ('INCLUDED', 'OPTIONAL')),
    PRIMARY KEY (product_code, feature_code),
    UNIQUE (product_code, feature_code, inclusion)
);
CREATE INDEX idx_product_features_feature ON product_features(feature_code);
```

### corporate_projections
**Tujuan:** status korporasi dari event; bukan sumber kebenaran.

```sql
CREATE TABLE corporate_projections (
    corporate_id    UUID PRIMARY KEY,
    status          VARCHAR(16) NOT NULL CHECK (status IN ('ACTIVE', 'SUSPENDED', 'CLOSED')),
    source_version  BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### licenses, license_features
**Tujuan:** hak satu korporasi atas satu produk beserta fitur opsionalnya. **Invarian:** satu lisensi yang belum diakhiri per korporasi dan produk; hanya fitur opsional milik produk itu yang dapat dipilih.

```sql
CREATE TABLE licenses (
    id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id         UUID NOT NULL REFERENCES corporate_projections(corporate_id),
    product_code         VARCHAR(32) NOT NULL REFERENCES products(code),
    admin_status         VARCHAR(16) NOT NULL DEFAULT 'GRANTED' CHECK (admin_status IN ('GRANTED', 'SUSPENDED', 'TERMINATED')),
    suspension_category  VARCHAR(32) CHECK (suspension_category IN ('COMMERCIAL', 'RISK', 'CORPORATE_REQUEST')),
    valid_from           DATE NOT NULL,
    valid_until          DATE,                      -- NULL berarti tanpa tanggal akhir
    agreement_ref        VARCHAR(128) NOT NULL,
    announced_status     VARCHAR(16),               -- status efektif terakhir yang diumumkan lewat event
    version              BIGINT NOT NULL DEFAULT 1,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    terminated_at        TIMESTAMPTZ,
    UNIQUE (id, product_code),
    CHECK (valid_until IS NULL OR valid_until >= valid_from),
    CHECK ((admin_status = 'SUSPENDED') = (suspension_category IS NOT NULL)),
    CHECK ((admin_status = 'TERMINATED') = (terminated_at IS NOT NULL))
);
CREATE UNIQUE INDEX uq_license_open ON licenses(corporate_id, product_code) WHERE admin_status <> 'TERMINATED';
CREATE INDEX idx_license_until ON licenses(valid_until) WHERE admin_status <> 'TERMINATED';

CREATE TABLE license_features (
    license_id    UUID NOT NULL,
    product_code  VARCHAR(32) NOT NULL,
    feature_code  VARCHAR(64) NOT NULL,
    inclusion     VARCHAR(16) NOT NULL DEFAULT 'OPTIONAL' CHECK (inclusion = 'OPTIONAL'),
    PRIMARY KEY (license_id, feature_code),
    FOREIGN KEY (license_id, product_code) REFERENCES licenses(id, product_code),
    FOREIGN KEY (product_code, feature_code, inclusion) REFERENCES product_features(product_code, feature_code, inclusion)
);
```

### expiry_reminders
**Tujuan:** mencegah pengingat ganda. Tanggal akhir baru menghasilkan pengingat baru.

```sql
CREATE TABLE expiry_reminders (
    license_id    UUID NOT NULL REFERENCES licenses(id),
    valid_until   DATE NOT NULL,
    days_before   INT NOT NULL CHECK (days_before > 0),
    announced_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (license_id, valid_until, days_before)
);
```

### change_requests
**Tujuan:** pengajuan dual control. **Invarian:** maker dan signer berbeda; satu `PENDING` per korporasi dan produk.

```sql
CREATE TABLE change_requests (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    change_type      VARCHAR(32) NOT NULL CHECK (change_type IN (
                         'GRANT_LICENSE', 'UPDATE_LICENSE', 'SUSPEND_LICENSE', 'REACTIVATE_LICENSE', 'TERMINATE_LICENSE')),
    corporate_id     UUID NOT NULL REFERENCES corporate_projections(corporate_id),
    product_code     VARCHAR(32) NOT NULL REFERENCES products(code),
    license_id       UUID REFERENCES licenses(id),  -- NULL untuk GRANT_LICENSE sampai disetujui
    base_version     BIGINT NOT NULL,
    before_state     JSONB NOT NULL,
    proposed_state   JSONB NOT NULL,
    content_digest   VARCHAR(80) NOT NULL,
    reason           VARCHAR(500) NOT NULL,
    status           VARCHAR(16) NOT NULL DEFAULT 'PENDING' CHECK (status IN (
                         'PENDING', 'APPROVED', 'REJECTED', 'CANCELLED', 'EXPIRED', 'STALE')),
    maker_id         UUID NOT NULL,
    submitted_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at       TIMESTAMPTZ NOT NULL,
    signer_id        UUID,
    decided_at       TIMESTAMPTZ,
    decision_reason  VARCHAR(500),
    CHECK (signer_id IS NULL OR signer_id <> maker_id),
    CHECK (status NOT IN ('APPROVED', 'REJECTED') OR signer_id IS NOT NULL),
    CHECK (status <> 'REJECTED' OR decision_reason IS NOT NULL),
    CHECK (change_type = 'GRANT_LICENSE' OR license_id IS NOT NULL),
    CHECK (status <> 'APPROVED' OR license_id IS NOT NULL)
);
CREATE UNIQUE INDEX uq_change_pending ON change_requests(corporate_id, product_code) WHERE status = 'PENDING';
CREATE INDEX idx_change_list ON change_requests(status, submitted_at DESC);
CREATE INDEX idx_change_expiry ON change_requests(expires_at) WHERE status = 'PENDING';
```

### license_history
**Tujuan:** jejak append-only setiap versi lisensi. `UPDATE` dan `DELETE` ditolak lewat hak akses basis data.

```sql
CREATE TABLE license_history (
    id            BIGSERIAL PRIMARY KEY,
    license_id    UUID NOT NULL REFERENCES licenses(id),
    version       BIGINT NOT NULL,
    cause         VARCHAR(32) NOT NULL CHECK (cause IN ('CHANGE_REQUEST', 'CORPORATE_CLOSED')),
    cause_ref     VARCHAR(128) NOT NULL,            -- request_id atau event_id
    maker_id      UUID,
    signer_id     UUID,
    before_state  JSONB NOT NULL,
    after_state   JSONB NOT NULL,
    occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (license_id, version),
    CHECK (cause <> 'CHANGE_REQUEST' OR (maker_id IS NOT NULL AND signer_id IS NOT NULL AND maker_id <> signer_id))
);
```

Mulai dan berakhir menurut tanggal tidak menulis histori, karena isi lisensinya tidak berubah; tanggalnya sudah ada pada versi yang berlaku.

## 12.4 ERD

```mermaid
erDiagram
    products ||--|{ product_features : "memuat"
    products ||--o{ licenses : "dilisensikan"
    corporate_projections ||--o{ licenses : "memiliki"
    licenses ||--o{ license_features : "memilih"
    product_features ||--o{ license_features : "dirujuk"
    licenses ||--o{ expiry_reminders : "diingatkan"
    licenses ||--o{ license_history : "mencatat"
    corporate_projections ||--o{ change_requests : "diajukan untuk"
    licenses |o--o{ change_requests : "diubah oleh"
```

## 12.5 Siklus Hidup Data dan Migrasi

- Lisensi tidak pernah dihapus; `TERMINATED` menggantikan soft delete. Fitur opsional yang dicabut dihapus dari `license_features`, dan jejaknya ada di `license_history`.
- Kode produk dan fitur tidak pernah dihapus atau dipakai ulang; produk yang tidak dijual lagi diubah menjadi `RETIRED`.
- Fitur baru didaftarkan di katalog lebih dulu, baru modul yang memeriksanya dirilis.
- Mengubah fitur `INCLUDED` langsung memengaruhi semua pemilik produk, sehingga perubahannya ditinjau Product.
- Masa simpan histori belum ditetapkan (OQ-05).

---

# 13. Domain Event

Envelope, outbox, percobaan ulang, dan inbox mengikuti §9 Konvensi Platform dengan prefiks `license.`, `source_service` `license-module`, dan `event_version` `1.0`. Kafka record key adalah `corporate_id`, sehingga urutan per korporasi terjaga.

## 13.1 Daftar Event

| ID | Event | Pemicu | Produsen | Konsumen |
|---|---|---|---|---|
| EVT-PL-01 | `LicenseGranted`, `LicenseUpdated`, `LicenseSuspended`, `LicenseReactivated`, `LicenseTerminated` | Perubahan diterapkan | ProductLicense | Audit, Notification |
| EVT-PL-02 | `LicenseActivated`, `LicenseExpired` | Tanggal mulai tiba; tanggal akhir terlewati | ProductLicense | Notification, Audit |
| EVT-PL-03 | `LicenseExpiring` | 30 dan 7 hari sebelum tanggal akhir | ProductLicense | Notification |
| EVT-PL-04 | `LicenseChangeSubmitted`, `LicenseChangeApproved`, `LicenseChangeRejected`, `LicenseChangeCancelled`, `LicenseChangeExpired`, `LicenseChangeStale` | Pengajuan dibuat atau berakhir | LicenseChangeRequest | Notification, Audit |

Lisensi yang langsung aktif saat disetujui memancarkan `LicenseGranted` dengan `effective_status` `ACTIVE`, tanpa `LicenseActivated`. Modul lain tidak boleh membangun salinan lisensi dari event untuk mengambil keputusan; keputusan selalu lewat RPC.

## 13.2 Event Lisensi (EVT-PL-01, EVT-PL-02)
**Makna Bisnis:** keadaan terbaru satu lisensi. Semuanya memakai payload yang sama dan lengkap.

```json
{
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "license_version": 1,
  "admin_status": "GRANTED",
  "effective_status": "SCHEDULED",
  "valid_from": "2027-01-01",
  "valid_until": "2027-12-31",
  "features": ["transaction.domestic_transfer", "transaction.bulk_upload"],
  "suspension_category": null,
  "cause": "CHANGE_REQUEST",
  "cause_ref": "8f0e1d2c-3b4a-4958-8776-655443322110"
}
```

Untuk EVT-PL-02, `cause` bernilai `PERIOD` dan `cause_ref` kosong; `license_version` tidak berubah.

## 13.3 LicenseExpiring
**Makna Bisnis:** lisensi akan segera berakhir dan perlu diputuskan perpanjangannya.

```json
{
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "valid_until": "2027-12-31",
  "days_before": 30
}
```

## 13.4 LicenseChange*
**Makna Bisnis:** pengajuan menunggu keputusan, atau hasil akhirnya. Hanya `LicenseChangeApproved` yang disertai event EVT-PL-01.

```json
{
  "request_id": "8f0e1d2c-3b4a-4958-8776-655443322110",
  "change_type": "GRANT_LICENSE",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "product_code": "DOMESTIC_PAYMENT",
  "license_id": "71d0a5b2-3c4e-4f60-9a1b-2c3d4e5f6071",
  "status": "APPROVED",
  "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "signer_identity_id": "5b1e0c1a-0022-4c1e-9a10-000000000022",
  "reason": "Perjanjian baru",
  "decision_reason": null
}
```

## 13.5 Event yang Dikonsumsi

| Event | Tindakan |
|---|---|
| `corporate.CorporateRegistered` | Buat proyeksi korporasi; belum ada lisensi |
| `corporate.CorporateSuspended`, `corporate.CorporateReactivated` | Perbarui status proyeksi |
| `corporate.CorporateClosed` | Akhiri semua lisensi; pengajuan terbuka menjadi `STALE` |

---

# 14. State Machine

## 14.1 Status Administratif Lisensi

```mermaid
stateDiagram-v2
    [*] --> GRANTED : Pemberian disetujui
    GRANTED --> GRANTED : Masa berlaku atau fitur diubah
    GRANTED --> SUSPENDED : Suspensi disetujui
    SUSPENDED --> SUSPENDED : Masa berlaku atau fitur diubah
    SUSPENDED --> GRANTED : Reaktivasi disetujui
    GRANTED --> TERMINATED : Diakhiri atau korporasi ditutup
    SUSPENDED --> TERMINATED : Diakhiri atau korporasi ditutup
    TERMINATED --> [*]
```

| Transisi | Guard | Efek samping |
|---|---|---|
| → `GRANTED` | Korporasi `ACTIVE`; produk `AVAILABLE`; belum ada lisensi terbuka | `LicenseGranted` |
| `GRANTED` → `SUSPENDED` | Kategori dan alasan terisi; belum berakhir | `LicenseSuspended` |
| `SUSPENDED` → `GRANTED` | Belum berakhir; korporasi `ACTIVE` | `LicenseReactivated` |
| → `TERMINATED` | Alasan terisi, atau `CorporateClosed` | `LicenseTerminated` |

**Transisi tidak sah:** semua transisi dari `TERMINATED`, dan suspensi lisensi yang sudah berakhir (`ERR-PL-006`).

## 14.2 Status Efektif Lisensi

Dihitung menurut urutan berikut; baris pertama yang cocok menjadi jawabannya:

| Urutan | Kondisi | Status efektif | Entitlement tersedia |
|---|---|---|---|
| 1 | Status administratif `TERMINATED` | `TERMINATED` | Tidak |
| 2 | Hari ini setelah tanggal akhir | `EXPIRED` | Tidak |
| 3 | Status administratif `SUSPENDED` | `SUSPENDED` | Tidak |
| 4 | Hari ini sebelum tanggal mulai | `SCHEDULED` | Tidak |
| 5 | Selain itu | `ACTIVE` | Ya, bila korporasi `ACTIVE` |

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED : Mulai di masa depan
    [*] --> ACTIVE : Mulai hari ini
    SCHEDULED --> ACTIVE : Tanggal mulai tiba
    ACTIVE --> EXPIRED : Tanggal akhir terlewati
    EXPIRED --> ACTIVE : Diperpanjang
    SCHEDULED --> SUSPENDED : Disuspensi
    ACTIVE --> SUSPENDED : Disuspensi
    SUSPENDED --> ACTIVE : Direaktivasi
    SUSPENDED --> SCHEDULED : Direaktivasi sebelum mulai
    SUSPENDED --> EXPIRED : Tanggal akhir terlewati
    EXPIRED --> SUSPENDED : Diperpanjang saat masih disuspensi
    SCHEDULED --> TERMINATED
    ACTIVE --> TERMINATED
    SUSPENDED --> TERMINATED
    EXPIRED --> TERMINATED
    TERMINATED --> [*]
```

Status korporasi sengaja tidak menjadi bagian dari status lisensi, agar terlihat apakah penyebabnya lisensi atau korporasinya.

## 14.3 Siklus Hidup Pengajuan

```mermaid
stateDiagram-v2
    [*] --> PENDING : Diajukan maker
    PENDING --> APPROVED : Disetujui signer lain
    PENDING --> REJECTED : Ditolak signer
    PENDING --> CANCELLED : Dibatalkan maker
    PENDING --> EXPIRED : Melewati 7 hari
    PENDING --> STALE : Versi lisensi berubah atau korporasi ditutup
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
    STALE --> [*]
```

| Transisi | Guard | Efek samping |
|---|---|---|
| → `APPROVED` | Signer bukan maker; izin; AAL2; digest dan versi cocok; isi masih sah | Lisensi berubah dan event ditulis dalam transaksi yang sama |
| → `REJECTED` | Signer bukan maker; izin; AAL2; alasan terisi | Maker diberi tahu |
| → `CANCELLED` | Pelaku adalah maker | — |
| → `EXPIRED`, `STALE` | Sistem | Maker diberi tahu |

**Transisi tidak sah:** semua transisi dari status akhir (`ERR-PLR-003`). `EXPIRED` pada pengajuan berbeda arti dari `EXPIRED` pada lisensi.

---

# 15. Sequence Diagram

Diagram menyederhanakan BFF dan Kong, dan menggambarkan relay outbox sebagai panah ke Kafka.

## 15.1 Memberi Lisensi

```mermaid
sequenceDiagram
    actor MK as Bank Administrator (maker)
    participant GW as BFF + Kong
    participant PL as Product License
    participant AZ as Authority
    participant DB as PostgreSQL
    participant KF as Kafka
    MK->>GW: Pilih korporasi, produk, fitur, masa berlaku
    GW->>PL: POST /license/admin/change-requests
    PL->>AZ: CheckPermission(license.change.submit)
    alt Ditolak atau tidak tersedia
        PL-->>MK: ERR-PLR-007
    else Diizinkan
        PL->>DB: Validasi korporasi, produk, fitur, lisensi terbuka
        alt Tidak sah
            PL-->>MK: ERR-PL-002 … ERR-PL-009
        else Sah
            PL->>DB: Simpan PENDING dan outbox
            PL-->>MK: request_id
            PL->>KF: LicenseChangeSubmitted
        end
    end
```

## 15.2 Menyetujui Perubahan

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant PL as Product License
    participant AZ as Authority
    participant DB as PostgreSQL
    participant KF as Kafka
    SG->>PL: GET /change-requests/{id}
    PL-->>SG: Perbedaan, peringatan, digest
    SG->>PL: POST …/approve (content_digest)
    PL->>AZ: CheckPermission(license.change.approve)
    AZ-->>PL: allowed = true
    PL->>DB: BEGIN, kunci pengajuan dan lisensi
    PL->>PL: Periksa signer, AAL2, digest, versi, isi
    alt Tidak lolos
        PL->>DB: ROLLBACK
        PL-->>SG: ERR-PLR-* / ERR-PL-*
    else Lolos
        PL->>DB: Terapkan lisensi, histori, outbox, COMMIT
        PL-->>SG: APPROVED, effective_status
        PL->>KF: LicenseChangeApproved, LicenseGranted
    end
```

## 15.3 Mulai dan Berakhir menurut Tanggal

```mermaid
sequenceDiagram
    participant TX as Transaction
    participant PL as Product License
    participant DB as PostgreSQL
    participant SC as Scheduler
    participant KF as Kafka
    Note over PL: 1 Januari 2028 pukul 00.00 WIB, tanggal akhir 31 Desember 2027
    TX->>PL: CheckEntitlement
    PL->>DB: Baca lisensi dan status korporasi
    PL-->>TX: allowed = false, LICENSE_EXPIRED
    Note over SC: Berjalan beberapa menit kemudian
    SC->>DB: Kunci lisensi yang announced_status-nya tertinggal
    SC->>DB: Tulis penanda dan outbox, COMMIT
    SC->>KF: LicenseExpired
```

## 15.4 Suspensi dan Akibatnya

```mermaid
sequenceDiagram
    actor SG as Bank Administrator (signer)
    participant PL as Product License
    participant KF as Kafka
    participant NF as Notification
    actor US as Corporate User
    participant TX as Transaction
    SG->>PL: Setujui SUSPEND_LICENSE
    PL->>PL: GRANTED menjadi SUSPENDED
    PL-->>SG: APPROVED
    PL->>KF: LicenseSuspended
    KF->>NF: Beri tahu admin korporasi
    US->>TX: Buat transfer
    TX->>PL: CheckEntitlement(transaction.domestic_transfer)
    PL-->>TX: allowed = false, LICENSE_SUSPENDED
    TX-->>US: Produk tidak tersedia
```

## 15.5 Pendaftaran API Client

```mermaid
sequenceDiagram
    actor AD as Corporate Admin
    participant ID as Identity
    participant PL as Product License
    AD->>ID: Ajukan CREATE_API_CLIENT
    ID->>PL: HasProduct(corporate_id, API_ACCESS)
    alt Tidak berlisensi
        PL-->>ID: has_product = false
        ID-->>AD: ERR-CR-011
    else Tidak ada jawaban
        ID-->>AD: Pendaftaran ditolak
    else Berlisensi
        PL-->>ID: has_product = true
        ID-->>AD: Pengajuan PENDING
        Note over ID,PL: Diperiksa sekali lagi saat penandatanganan
    end
```

## 15.6 Korporasi Ditutup

```mermaid
sequenceDiagram
    participant CO as Corporate
    participant KF as Kafka
    participant PL as Product License
    participant DB as PostgreSQL
    CO->>KF: CorporateClosed
    KF->>PL: Konsumsi (inbox, source_version)
    PL->>DB: Proyeksi CLOSED, semua pemeriksaan langsung ditolak
    PL->>DB: Akhiri lisensi, pengajuan terbuka menjadi STALE, histori, outbox
    PL->>KF: LicenseTerminated per lisensi
```

## 15.7 Tiga Pemeriksaan pada Satu Transaksi

```mermaid
sequenceDiagram
    actor US as Corporate User
    participant TX as Transaction
    participant PL as Product License
    participant AZ as Authority
    participant WF as Workflow
    US->>TX: Buat transfer
    TX->>PL: CheckEntitlement
    PL-->>TX: Korporasi berhak
    TX->>AZ: CheckTransactionAuthority
    AZ-->>TX: Pengguna berwenang, beserta limit
    TX->>WF: GetActiveConfiguration
    WF-->>TX: Penugasan dan aturan persetujuan
    TX-->>US: Transaksi menunggu persetujuan
```

Urutan ini hanya ilustrasi; PRD Transaction yang menetapkannya, termasuk apakah lisensi diperiksa lagi pada persetujuan akhir (OQ-04).

---

# 16. Desain Keamanan

## 16.1 Model Ancaman

| Ancaman | Skenario | Kontrol |
|---|---|---|
| Lisensi tanpa perjanjian | Satu admin bank memberi produk kepada korporasi tertentu | Dual control, referensi perjanjian wajib, histori, dan event Audit |
| Persetujuan sendiri | Maker mencoba menyetujui | Ditolak domain dan constraint basis data; peran maker dan signer juga dipisahkan Authority |
| Isi berubah setelah diperiksa | Signer menyetujui isi yang berbeda | Digest dan `base_version` |
| Korporasi mengubah lisensinya | Admin korporasi memanggil endpoint bank | Endpoint `/admin/*` hanya menerima token portal bank, ditambah pemeriksaan izin |
| Melihat lisensi korporasi lain | Mengganti `corporate_id` di permintaan | `corporate_id` selalu dari token; tidak ada parameternya di API korporasi |
| Melewati pemeriksaan lisensi | Memanggil fitur langsung walaupun menunya disembunyikan | Modul penyedia fitur memeriksa sendiri; menu bukan kontrol |

## 16.2 Model Akses

| Lapisan | Pertanyaan | Penegak |
|---|---|---|
| Authentication | Siapa pemanggilnya? | Authentication dan Kong |
| Authorization | Bolehkah orang ini mengelola lisensi? | Modul ini, dengan jawaban Authority (RBAC) |
| Entitlement | Bolehkah korporasi memakai fitur ini? | Modul penyedia fitur, dengan jawaban modul ini |

- **ABAC.** Tidak diperlukan pada MVP; satu-satunya atribut adalah korporasi dari token.
- **Isolasi tenant.** Setiap kueri korporasi disaring menurut `corporate_id` dari token.
- **Dual control.** Berlaku untuk kelima jenis perubahan. Satu-satunya perubahan tanpa signer adalah pengakhiran akibat penutupan korporasi, yang sudah disetujui di Corporate.

## 16.3 Perlindungan Data dan Audit

- Modul ini tidak menyimpan data pribadi. Referensi perjanjian dan alasan suspensi bersifat rahasia bisnis: tidak ditampilkan kepada korporasi dan tidak ditulis ke log.
- Enkripsi, TLS, dan identitas antar service mengikuti §5.2 Konvensi Platform; pemanggil dibatasi per RPC (§11.4).
- Jawaban "tidak tersedia" dicatat sebagai log terstruktur berisi pemanggil, kode, dan alasan.

---

# 17. Kebutuhan Non-Fungsional

Angka tanpa keterangan lain adalah target usulan [P], bukan SLA. Nilai yang belum memiliki dasar ditulis TBD.

| ID | Aspek | Kebutuhan | Target |
|---|---|---|---|
| NFR-PL-01 | Kinerja | `HasProduct`, `CheckEntitlement` | p99 < 50 ms |
| NFR-PL-02 | Kinerja | Pengajuan dan persetujuan | p99 < 500 ms |
| NFR-PL-03 | Ketersediaan | RPC keputusan; gangguannya menghentikan transaksi baru | 99,95% per bulan, setara Workflow dan Authority |
| NFR-PL-04 | Skalabilitas | Jumlah korporasi, produk, dan pemeriksaan per detik | TBD (OQ-06) |
| NFR-PL-05 | Konsistensi data | Perubahan yang di-commit terlihat pada pemeriksaan berikutnya | 100% |
| NFR-PL-06 | Keandalan | Pengumuman mulai dan berakhir dipancarkan setelah tanggalnya tiba | < 15 menit |
| NFR-PL-07 | Konsistensi data | Event status korporasi diterapkan dalam kondisi normal | < 5 detik |
| NFR-PL-08 | Keamanan | Uji penetrasi mencakup persetujuan sendiri dan akses lintas korporasi | Tidak ada temuan kritis atau tinggi yang terbuka |
| NFR-PL-09 | Auditabilitas | Setiap versi lisensi memiliki penyebab dan rujukan | 100% |
| NFR-PL-10 | Maintainability | Setiap kode produk dan fitur yang dipakai modul lain ada di katalog; diperiksa di CI | 100% |
| NFR-PL-11 | Backup, restore, dan disaster recovery | RPO, RTO, dan jadwal uji restore | TBD (OQ-07) |

## 17.1 Observabilitas Khusus Product License

| Metrik | Alert usulan |
|---|---|
| Latensi dan kegagalan RPC keputusan | Gagal > 1% dalam 5 menit |
| `UNKNOWN_PRODUCT`, `UNKNOWN_FEATURE` | Satu kejadian; biasanya kesalahan rilis |
| Pengumuman mulai atau berakhir yang tertinggal | > 15 menit |
| Lisensi yang berakhir dalam 7 hari tanpa pengajuan | Laporan harian ke Operations |
| Jeda konsumsi event | > 60 detik |

---

# 18. Risiko

| ID | Jenis | Risiko | Dampak | Kemungkinan | Mitigasi | Pemilik |
|---|---|---|---|---|---|---|
| R-01 | Bisnis | Lisensi berakhir karena perpanjangan terlambat, sehingga transaksi korporasi berhenti | Tinggi | Sedang | Dua pengingat dan laporan harian; putuskan masa tenggang (OQ-02) | Corporate Banking Operations |
| R-02 | Bisnis | Daftar produk bank belum ditetapkan | Tinggi | Tinggi | Putuskan OQ-03 sebelum implementasi Transaction | Head of Product |
| R-03 | Teknis | Gangguan modul ini menghentikan transaksi baru | Tinggi | Rendah | RPC keputusan hanya bergantung pada basis datanya sendiri; beberapa instance | Platform Engineering |
| R-04 | Integrasi | API client atau faktor premium yang sudah terdaftar tetap berjalan setelah lisensinya berakhir | Sedang | Tinggi | Putuskan OQ-01; API client belum dapat bertransaksi pada MVP | Product Owner, Security Architecture |
| R-05 | Keamanan | Lisensi disamakan dengan izin saat implementasi | Sedang | Sedang | BR-PL-010 dan uji integrasi untuk keduanya secara terpisah | QA Lead |
| R-06 | Konsistensi data | Kode fitur di modul lain berbeda dari katalog | Sedang | Sedang | Pemeriksaan CI dan alert | Platform Engineering |
| R-07 | Operasional | Korporasi baru lupa diberi produk | Sedang | Sedang | Portal menampilkan korporasi tanpa lisensi | Corporate Banking Operations |

---

# 19. Pengembangan di Masa Depan

Seluruhnya berada di bounded context Product License.

| ID | Fitur | Alasan ditunda | Yang perlu disiapkan |
|---|---|---|---|
| F-001 | Pengelolaan katalog lewat portal | Jumlah produk sedikit dan fitur baru tetap memerlukan rilis | `Product` sudah menjadi aggregate terpisah |
| F-002 | Konfigurasi khusus produk dan kuota | Belum ada modul yang membutuhkannya | Nilai konfigurasi per fitur pada lisensi, dikembalikan `CheckEntitlement` |
| F-003 | Permintaan produk dari Corporate Portal | Diproses di luar sistem dahulu | Pengajuan korporasi menjadi masukan bagi maker bank, bukan pengganti dual control |
| F-004 | Paket beberapa produk | Daftar produk belum ada (OQ-03) | Satu pengajuan dengan banyak lisensi |
| F-005 | Masa percobaan dan perpanjangan otomatis | Kebijakan komersialnya belum ada | Penyebab baru di histori |

---

# 20. Status Keputusan dan Open Questions

## 20.1 Keputusan

| ID | Keputusan | Status | Rujukan |
|---|---|---|---|
| D-01 | Product Catalog menjadi bagian service ini pada MVP, sebagai aggregate terpisah | Confirmed | §5.3 |
| D-02 | Lisensi terpisah dari izin pengguna | Confirmed | BR-PL-010 |
| D-03 | Dual control tetap: satu maker dan satu signer, ditegakkan di modul ini | Confirmed | BR-PL-001 |
| D-04 | `HasProduct` disediakan untuk Identity dan Authentication, dipakai di luar jalur login | Confirmed | §6.2 |
| D-05 | Lisensi hanya dikelola bank; korporasi hanya melihat | Proposed | §8.2 |
| D-06 | Setiap jenis transaksi memerlukan fitur berlisensi | Proposed | FR-ENT-002 |
| D-07 | Lisensi diberikan lewat pengajuan tersendiri setelah korporasi terdaftar, bukan di dalam onboarding | Pending | OQ-08 |
| D-08 | Tidak ada masa tenggang setelah lisensi berakhir | Pending | OQ-02 |

## 20.2 Keputusan Arsitektur

| ID | Keputusan | Alternatif yang tidak dipilih | Status |
|---|---|---|---|
| AD-01 | Status efektif dihitung saat ditanya | Status diubah scheduler: lisensi tetap aktif bila scheduler terlambat | Proposed |
| AD-02 | Keputusan lewat RPC, tanpa salinan di modul lain | Lisensi di token atau proyeksi: penghentian terlambat dan aturan tanggal terduplikasi | Proposed |
| AD-03 | Status korporasi diproyeksikan dari event | Memanggil Corporate pada setiap keputusan: menambah latensi dan titik kegagalan | Proposed |
| AD-04 | Satu lisensi per korporasi dan produk, diperpanjang di tempat | Lisensi baru setiap periode: histori terpecah dan masa berlaku dapat tumpang tindih | Proposed |

## 20.3 Asumsi dan Open Questions

| ID | Asumsi | Akibat bila salah |
|---|---|---|
| A-01 | "Product Licensing" di PRD Identity dan Autentikasi adalah modul ini | Relasi §6 dipetakan ulang |
| A-02 | Perjanjian komersial dikelola di luar platform | Referensi perjanjian perlu divalidasi ke sistem lain |
| A-03 | Semua korporasi memakai tanggal Asia/Jakarta | Zona waktu disimpan per korporasi |

| ID | Pertanyaan | Usulan sementara |
|---|---|---|
| OQ-01 | Apakah API client dan faktor MFA premium yang sudah terdaftar harus berhenti saat lisensinya disuspensi atau berakhir? | Faktor MFA tetap berjalan agar keamanan login tidak turun. Untuk API client, transaksinya yang ditolak lewat pemeriksaan `API_ACCESS`, saat Transaction mendukung host-to-host |
| OQ-02 | Perlukah masa tenggang setelah tanggal akhir? | Tidak; pengingat 30 dan 7 hari |
| OQ-03 | Apa daftar resmi produk dan fitur yang dijual bank, termasuk faktor MFA yang disebut premium? | Katalog §11.1 |
| OQ-04 | Bagaimana dengan transaksi yang sedang berjalan saat lisensi berhenti? | Transaksi yang sudah dibuat boleh diselesaikan; yang baru ditolak. Ditetapkan di PRD Transaction |
| OQ-05 | Berapa lama histori lisensi disimpan? | Tidak dihapus sampai diputuskan Compliance |
| OQ-06 | Berapa jumlah korporasi dan beban puncak pemeriksaan? | TBD |
| OQ-07 | Berapa target RPO dan RTO? | TBD |
| OQ-08 | Apakah produk awal ikut diajukan saat onboarding? (OQ-03 PRD Corporate) | Tidak; pengajuan tersendiri setelah `CorporateRegistered`, sehingga kegagalan lisensi tidak menahan onboarding |

## 20.4 Penyesuaian yang Dibutuhkan di PRD Lain

| PRD | Bagian | Penyesuaian |
|---|---|---|
| Authentication | §6.2 | Sebutkan `HasProduct(corporate_id, "PREMIUM_MFA")`, faktor mana yang premium, dan bahwa faktor biasa tetap dapat didaftarkan bila modul ini tidak tersedia |
| Identity | §6.2, §7.4 | Kontrak `HasProduct` sudah cocok; nama "Product Licensing" dapat disamakan menjadi Product License |
| Corporate | D-10, OQ-03 | Tutup setelah OQ-08 di dokumen ini diputuskan |
| Authority | §11.1 | Izin `license.*` ditambahkan ke katalog peran (v0.3.0) |

---

**Kendali Dokumen**

| Versi | Tanggal | Penulis | Perubahan |
|---|---|---|---|
| 0.1.0 | 2026-12-26 | Platform Architecture Team | Draf awal |

**Peninjauan Diperlukan Dari:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Persetujuan Diperlukan Dari:** Chief Architect, CISO, Head of Product — Banking Platform
