# Dokumen Kebutuhan Produk (Product Requirements Document)
## Modul Workflow — Platform Cash Management (Corporate Banking)

**Versi Dokumen:** 0.3.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2027-01-02
**Dokumen Terkait:** `platform-conventions_id.md` (Konvensi Platform Backend), `authentication-module-prd_id.md` (PRD Modul Autentikasi), `identity-module-prd_id.md` (PRD Modul Identity), `bank-administration-portal-prd_id.md` (PRD Bank Administration Portal)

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

Modul Workflow adalah sumber kebenaran tunggal atas **kebijakan persetujuan transaksi setiap korporasi**: siapa yang boleh menjadi Maker, Checker, dan Signer, berapa persetujuan yang dibutuhkan, dan pada rentang nominal berapa. Modul ini mengelola kebijakan tersebut sebagai konfigurasi berversi, memastikan setiap perubahannya disetujui oleh orang kedua, lalu menyediakannya kepada Transaction Module.

Modul Workflow menjawab "persetujuan apa yang **disyaratkan**". Transaction Module menjawab "persetujuan apa yang **sudah diberikan**" untuk satu transaksi. Pemisahan ini adalah batas terpenting di dokumen ini.

## Maksud Strategis

Konfigurasi persetujuan adalah kontrol yang melindungi dana korporasi. Satu orang yang dapat melonggarkannya sendirian dapat melewati seluruh kontrol transaksi. Karena itu modul dirancang dengan:

- **Dual control administratif yang tetap** — setiap perubahan yang berlaku diajukan satu orang dan disetujui tepat satu orang lain. Aturan ini sama untuk admin korporasi dan admin bank, dan tidak dapat dikonfigurasi
- **Versi yang tidak dapat diubah** — setiap perubahan menghasilkan versi baru; transaksi berjalan tetap memakai versi yang mengikatnya
- **Konfigurasi tanpa perubahan kode** — korporasi mengatur matrix sendiri di dalam batas yang ditetapkan bank
- **Konfigurasi yang selalu dapat dijalankan** — quorum yang mustahil tercapai ditolak sebelum berlaku
- **Auditabilitas** — setiap versi dapat ditelusuri ke pengaju, penyetuju, alasan, dan isi yang disetujui

## Batas Ruang Lingkup

Modul ini **tidak** membuat, menyetujui, atau mengeksekusi transaksi, tidak menyimpan status persetujuan transaksi, tidak mencatat identitas, dan tidak memiliki permission. Tugasnya berakhir pada penyediaan konfigurasi yang sah dan stabil.

## Hasil Utama (Key Outcomes)

| Hasil | Ukuran |
|---|---|
| Tidak ada konfigurasi yang berlaku tanpa dual control | 100% versi `ACTIVE` memiliki pengaju dan penyetuju yang berbeda |
| Perubahan konfigurasi tidak memengaruhi transaksi berjalan | 0 perubahan isi pada versi yang pernah diajukan |
| Konfigurasi aktif selalu dapat dijalankan | 0 versi aktif dengan quorum yang mustahil tercapai pada saat aktivasi |
| Korporasi mandiri mengatur persetujuannya | Perubahan matrix dan penugasan tidak memerlukan rilis aplikasi |

## Cara Membaca Status Kebutuhan

| Label | Arti |
|---|---|
| **[C]** Confirmed | Kebutuhan yang telah ditetapkan |
| **[A]** Assumption | Asumsi sementara agar analisis dapat berjalan |
| **[P]** Proposed | Usulan desain yang masih dapat berubah saat peninjauan |
| **[OQ]** Open Question | Keputusan bisnis yang belum ada; dirinci di §20 |
| **[F]** Future | Tidak tersedia pada Fase 1 |

---

# 2. Analisis Kapabilitas Bisnis

## 2.1 Mengapa Workflow Configuration Dibutuhkan

Setiap korporasi memiliki kebijakan otorisasi sendiri. Satu korporasi cukup dengan satu Signer untuk pembayaran gaji, sedangkan korporasi lain mensyaratkan dua direktur untuk transfer di atas nominal tertentu. Bank tidak dapat menuliskan semua variasi ini di kode aplikasi.

Workflow ada untuk menyelesaikan satu masalah bisnis: **menerjemahkan kebijakan otorisasi setiap korporasi menjadi konfigurasi yang terkendali, dapat dijalankan, dan dapat dibuktikan**.

Tanpa Workflow:
- setiap variasi persetujuan membutuhkan perubahan kode dan rilis;
- semua jenis transaksi dan nominal diperlakukan sama, sehingga kontrol terlalu longgar atau terlalu berat;
- pemisahan tugas bergantung pada disiplin pengguna, bukan sistem;
- satu admin dapat menurunkan syarat persetujuan tanpa diketahui;
- auditor tidak dapat mengetahui aturan yang berlaku saat suatu transaksi dibuat.

## 2.2 Kapabilitas Bisnis yang Disediakan

| Kapabilitas | Deskripsi | Realisasi di model domain |
|---|---|---|
| Workflow Definition | Struktur dan batas workflow per tipe transaksi, dikelola bank | Aggregate `WorkflowDefinition` |
| Workflow Configuration | Kebijakan persetujuan milik satu korporasi | Aggregate `WorkflowConfiguration` |
| Approval Matrix | Aturan per rentang nominal beserta tahap dan quorum | Entity di dalam versi konfigurasi |
| Role Assignment | Penugasan pengguna sebagai Maker, Checker, Signer | Entity di dalam versi konfigurasi |
| Approval Policy | Aturan kombinasi peran | Value object di dalam versi, bukan aggregate |
| Workflow Versioning | Versi, versi aktif, dan perbandingan | Entity `ConfigurationVersion` |
| Configuration Approval | Pengajuan dan keputusan perubahan | Aggregate `AdministrativeApproval` |
| Workflow Snapshot | Salinan isi versi yang stabil untuk transaksi | Representasi baca dari satu versi |
| Configuration History | Jejak perubahan dan keputusan | Catatan append-only |

## 2.3 Masalah yang Diselesaikan

| Masalah | Dampak | Solusi Workflow |
|---|---|---|
| Kebijakan persetujuan berbeda per korporasi | Kustomisasi kode yang mahal dan lambat | Konfigurasi per korporasi, tipe transaksi, dan mata uang |
| Risiko transaksi berbeda menurut nominal | Kontrol tidak sebanding dengan risiko | Aturan per rentang nominal |
| Pembuat transaksi menyetujui transaksinya sendiri | Fraud internal | Maker tidak boleh menjadi Checker, dan tidak boleh menjadi Signer pada transaksi yang sama |
| Admin melonggarkan kontrol sendirian | Seluruh kontrol transaksi dapat dilewati | Dual control administratif |
| Quorum tidak dapat dicapai | Transaksi macet | Validasi keterjangkauan quorum sebelum pengajuan dan persetujuan |
| Aturan berubah di tengah transaksi | Sengketa dan hasil audit yang tidak konsisten | Transaksi terikat pada versi yang tidak dapat diubah |
| Pengguna yang ditugaskan dinonaktifkan | Transaksi kehilangan penyetuju | Deteksi quorum berisiko dan pemberitahuan ke admin |

## 2.4 Kapabilitas yang Berada di Luar Workflow

| Kapabilitas | Pemilik | Alasan |
|---|---|---|
| Identitas dan status pengguna | Identity Module | Keberadaan pengguna berubah karena peristiwa kepegawaian, bukan kebijakan persetujuan |
| Permission dan peran administratif | Authority Module | Hak melakukan aksi berlaku lintas modul |
| Data rekening | Account Module | Rekening memiliki siklus hidup sendiri |
| Kredensial, MFA, sesi, token | Authentication Module | Pembuktian identitas |
| Pembuatan, status persetujuan, dan eksekusi transaksi | Transaction Module | Status satu transaksi adalah proses transaksi; Workflow hanya menetapkan syaratnya |
| Pengiriman email, SMS, notifikasi | Notification Module | Workflow hanya memancarkan event |
| Penyimpanan audit jangka panjang | Audit Module | Workflow menyimpan histori konfigurasinya dan memancarkan event |

---

# 3. Penemuan Domain (Domain Discovery)

Domain Discovery memakai metodologi Event Storming dengan menelaah perjalanan konfigurasi, dari penetapan definition oleh bank sampai konfigurasi dipakai transaksi.

## 3.1 Aktor yang Teridentifikasi

| Aktor | Tipe | Tanggung Jawab dan Pola Interaksi |
|---|---|---|
| Corporate Admin | Manusia | Corporate Portal (melalui BFF). Menyusun konfigurasi, matrix, dan penugasan; mengajukan perubahan; melihat histori. Bertindak sebagai maker administratif |
| Corporate SysAdmin | Manusia | Corporate Portal (melalui BFF). Memeriksa, menyetujui, atau menolak pengajuan. Bertindak sebagai signer administratif |
| Bank Administrator | Manusia | Bank Administration Portal (melalui BFF). Mengelola Workflow Definition dengan maker-signer sesama Bank Administrator |
| Transaction Module | Sistem | Mengambil konfigurasi lewat gRPC; berlangganan event aktivasi |
| Authority Module | Sistem | Menjawab pemeriksaan izin |
| Identity Module | Sistem | Memvalidasi referensi pengguna; memancarkan perubahan status identitas |
| Account Module | Sistem | Tidak berinteraksi pada Fase 1; diperlukan bila aturan per rekening diadopsi (F-001) |
| Notification Module, Audit Module | Sistem | Pelanggan event |
| Scheduler Workflow | Sistem internal | Menandai pengajuan yang kedaluwarsa |

**Corporate SysAdmin [C].** SysAdmin adalah peran di Authority dengan izin `workflow.config.approve`, bukan tipe principal baru. Di Identity, Corporate Admin dan Corporate SysAdmin sama-sama bertipe `CORPORATE_ADMIN`.

**Kemampuan lain SysAdmin.** Di modul ini SysAdmin hanya dapat melihat konfigurasi beserta histori dan memutuskan pengajuan. Kemampuan di modul lain ditentukan oleh PRD modul tersebut.

## 3.2 Domain Event Utama yang Ditemukan (Mentah)

1. Definition diajukan, disetujui, ditolak
2. Definition diaktifkan / dinonaktifkan
3. Konfigurasi dibuat
4. Draf versi dibuat (baru atau disalin)
5. Approval matrix diubah
6. Penugasan diubah
7. Kebijakan kombinasi peran diubah
8. Draf dibuang
9. Pengajuan dibuat (aktivasi atau penonaktifan)
10. Pengajuan disetujui
11. Pengajuan ditolak
12. Pengajuan dibatalkan
13. Pengajuan kedaluwarsa
14. Pengajuan menjadi usang
15. Versi diaktifkan
16. Versi lama digantikan
17. Konfigurasi dinonaktifkan
18. Quorum konfigurasi aktif berisiko / pulih kembali

§13 menetapkan event mana yang dipublikasikan dan mana yang tetap internal.

## 3.3 Command yang Teridentifikasi

| Command | Aktor |
|---|---|
| `SubmitDefinitionChange` | Bank Administrator (maker) |
| `CreateWorkflowConfiguration` | Corporate Admin |
| `CreateDraftVersion` | Corporate Admin |
| `ConfigureApprovalMatrix` | Corporate Admin |
| `AssignTransactionalRoles` | Corporate Admin |
| `ValidateVersion` | Corporate Admin |
| `DiscardDraft` | Corporate Admin |
| `SubmitVersion` | Corporate Admin |
| `SubmitDeactivation` | Corporate Admin |
| `ApproveChange` / `RejectChange` | Corporate SysAdmin (konfigurasi); Bank Administrator lain (definition) |
| `CancelChange` | Maker administratif yang mengajukan |
| `ExpireChanges` | Scheduler |
| `UpdateAssigneeStatus` | Sistem, dari event Identity |

Tidak ada command `ActivateWorkflowConfiguration`: aktivasi adalah akibat langsung dari persetujuan (§8.5), sehingga tidak dapat dijalankan terpisah.

## 3.4 Proses Bisnis

| Proses | Mulai | Langkah | Selesai |
|---|---|---|---|
| Pengelolaan konfigurasi | Korporasi membutuhkan kebijakan baru | Buat konfigurasi atau draf versi, atur matrix, atur penugasan, validasi | Draf lolos validasi |
| Pengajuan perubahan | Draf siap | Corporate Admin mengajukan dengan alasan; isi dibekukan; digest dihitung | Pengajuan `PENDING` |
| Persetujuan perubahan | Pengajuan `PENDING` | SysAdmin memeriksa isi dan perbedaan, lalu menyetujui atau menolak | Pengajuan diputuskan |
| Aktivasi konfigurasi | Pengajuan disetujui | Dalam transaksi basis data yang sama: versi menjadi `ACTIVE`, versi lama `SUPERSEDED` | Event aktivasi terbit |
| Konsumsi konfigurasi | Transaksi dibuat | Transaction Module mengambil versi aktif, mengikat transaksi ke versi itu, dan memilih aturan nominal | Transaksi membawa `version_id` |

---

# 4. Bahasa Ubikuitas (Ubiquitous Language)

| Istilah | Definisi |
|---|---|
| **Workflow** | Rangkaian persetujuan yang disyaratkan sebelum suatu transaksi boleh dieksekusi |
| **Workflow Definition** | Kerangka milik bank untuk satu tipe transaksi: tahap yang tersedia, batas quorum, jumlah aturan maksimum, dan mata uang |
| **Workflow Configuration** | Kebijakan persetujuan milik satu korporasi untuk satu tipe transaksi dan satu mata uang, di dalam batas Definition |
| **Workflow Version / Configuration Version** | Satu revisi lengkap dari Workflow Configuration, bernomor urut. Kedua istilah bermakna sama; dokumen ini memakai "versi" |
| **Workflow Step** | Sinonim tahap persetujuan. Dokumen ini memakai "tahap" (Approval Stage) |
| **Approval Matrix** | Kumpulan seluruh Approval Rule dalam satu versi |
| **Approval Rule** | Satu baris matrix: rentang nominal beserta tahap dan quorum yang berlaku |
| **Approval Stage** | Satu tahap dalam aturan, untuk satu peran (`CHECKER` atau `SIGNER`) |
| **Approval Policy** | Ketentuan yang berlaku untuk seluruh versi. Fase 1: apakah satu orang boleh menjadi Checker dan Signer pada transaksi yang sama |
| **Approval Sequence** | Urutan tahap: Checker, lalu Signer |
| **Sequential Approval** | Tahap berikutnya baru terbuka setelah quorum tahap sebelumnya terpenuhi |
| **Parallel Approval** | Beberapa orang dalam satu tahap dapat menyetujui tanpa urutan. Berlaku di dalam tahap, tidak antartahap |
| **Approval Quorum** | Jumlah persetujuan dari orang berbeda yang menyelesaikan satu tahap |
| **Minimum Approval** | Batas bawah quorum per tahap yang ditetapkan Definition |
| **Maker** | Peran transaksional: membuat dan mengajukan transaksi |
| **Checker / Verifier** | Peran transaksional: memeriksa transaksi |
| **Signer / Approver** | Peran transaksional: memberi persetujuan akhir |
| **Role Assignment** | Penetapan seorang pengguna pada satu peran transaksional, untuk semua aturan atau aturan tertentu |
| **Administrative Dual Control** | Kontrol tetap atas perubahan konfigurasi dan definition: satu maker administratif, satu signer administratif yang berbeda, satu kali persetujuan |
| **Configuration Approval** | Penerapan Administrative Dual Control pada Workflow Configuration |
| **Active Configuration** | Konfigurasi yang memiliki satu versi `ACTIVE` |
| **Workflow Snapshot** | Isi lengkap satu versi yang diajukan, disajikan kepada konsumen beserta digest-nya |
| **Transaction Reference** | `version_id`, `content_digest`, dan `rule_code` yang disimpan Transaction Module pada transaksinya |

## 4.1 Istilah yang Mudah Tertukar

| Pasangan | Perbedaan |
|---|---|
| Definition vs. Configuration | Definition adalah **batas** yang ditetapkan bank untuk semua korporasi. Configuration adalah **pilihan** satu korporasi di dalam batas itu |
| Administrative Approval vs. Transaction Approval | Yang pertama menyetujui perubahan **aturan**, dimiliki Workflow, dan selalu satu signer. Yang kedua menyetujui **transaksi**, dimiliki Transaction Module, dan mengikuti matrix |
| Administrative Role vs. Transactional Role | Corporate Admin dan SysAdmin mengelola aturan dan tidak bertransaksi. Maker, Checker, dan Signer bertransaksi dan tidak mengelola aturan |
| Version vs. Snapshot | Version adalah entity dengan status yang dapat berubah (mis. `ACTIVE` menjadi `SUPERSEDED`). Snapshot adalah isi version, yang tidak pernah berubah setelah diajukan |
| Sequence vs. Quorum | Sequence menentukan **tahap mana lebih dulu**. Quorum menentukan **berapa orang** per tahap |

Untuk mencegah kerancuan, "Maker" dan "Signer" tanpa keterangan selalu berarti peran transaksional. Pada dual control, dokumen ini menulis "maker administratif" dan "signer administratif".

---

# 5. Bounded Context

## 5.1 Workflow Bounded Context: Definisi

**Workflow Bounded Context** bertanggung jawab untuk:

1. Mengelola Workflow Definition per tipe transaksi
2. Mengelola Workflow Configuration per korporasi, termasuk matrix, kebijakan, dan penugasan
3. Memastikan versi yang berlaku sah dan dapat dijalankan
4. Menegakkan dual control administratif
5. Menjaga versi tetap tidak berubah dan dapat ditelusuri
6. Menyediakan kontrak konfigurasi bagi Transaction Module

## 5.2 Di Dalam Workflow Bounded Context

| Perhatian | Alasan |
|---|---|
| Workflow Definition | Menetapkan batas yang dipakai memvalidasi konfigurasi |
| Approval Matrix, tahap, quorum, kebijakan | Inti kebijakan persetujuan |
| Penugasan peran transaksional | Dibutuhkan untuk membuktikan quorum dapat dicapai; harus konsisten dengan matrix |
| Versi dan snapshot | Hanya pemilik isi yang dapat menjamin isinya tidak berubah |
| Pengajuan dan persetujuan perubahan | Harus atomik dengan aktivasi versi |
| Histori konfigurasi | Bagian dari siklus hidup konfigurasi |

## 5.3 Di Luar Workflow Bounded Context

| Perhatian | Pemilik | Hubungan dengan Workflow |
|---|---|---|
| Identitas pengguna | Identity Module | Workflow menyimpan `identity_id` dan memvalidasinya |
| Permission pengguna | Authority Module | Dasar pemeriksaan kewenangan administratif; permission transaksi diperiksa Transaction Module |
| Data rekening | Account Module | Referensi hanya bila aturan per rekening diadopsi (F-001) |
| Status persetujuan dan eksekusi transaksi | Transaction Module | Memakai konfigurasi untuk menjalankan persetujuan |
| Autentikasi | Authentication Module | Menyediakan konteks pemanggil yang diteruskan gateway |

## 5.4 Justifikasi Batasan

**Business ownership.** Kebijakan persetujuan dimiliki admin korporasi dan batasnya dimiliki bank. Transaksi dimiliki pengguna operasional. Pemiliknya berbeda, begitu juga kepentingannya.

**Data ownership.** Tidak ada modul lain yang membutuhkan hak tulis atas matrix, versi, atau penugasan. Konsumen cukup membaca snapshot.

**Lifecycle ownership.** Konfigurasi berubah beberapa kali setahun; transaksi berubah status dalam hitungan menit. Menyatukannya mengikat kedua siklus tanpa manfaat.

**Business invariants.** Keterjangkauan quorum bergantung pada matrix, penugasan, dan kebijakan sekaligus. Ketiganya harus berada dalam satu batas konsistensi.

**Independensi perubahan dan deployment.** Aturan baru dapat ditambahkan tanpa merilis Transaction Module selama kontrak snapshot tetap kompatibel.

**Kontrak integrasi.** Permukaannya sempit: dua RPC baca dan dua event. Ini tanda batas yang sehat.

**Dual control administratif berada di Workflow [C].** Persetujuan dan aktivasi harus terjadi dalam satu transaksi basis data. Bila dipisah ke service lain, pengajuan dapat berstatus disetujui sementara versinya belum aktif.

**Perbedaan dengan PRD Identity.** PRD Identity (§2.4, §5.3, §5.4) semula menyebut persetujuan transaksi dan limit sebagai milik Workflow Context. Dokumen ini mempersempitnya: Workflow memiliki **kebijakan** persetujuan, Transaction Module memiliki **pelaksanaannya** [C]. Limit korporasi dimiliki Corporate dan limit per pengguna dimiliki Authority; PRD Identity v0.2.0 sudah disesuaikan.

---

# 6. Peta Konteks (Context Map)

## 6.1 Gambaran Relasi

```mermaid
flowchart TB
    BFF["Corporate Portal BFF<br/>Bank Administration Portal BFF"]
    GW["API Gateway (Kong)<br/>konteks dari Authentication Module"]
    WF["Workflow Module<br/>(bounded context utama)"]
    AZ["Authority Module<br/>(upstream)"]
    ID["Identity Module<br/>(upstream)"]
    TX["Transaction Module<br/>(downstream)"]
    NF["Notification Module<br/>(downstream)"]
    AU["Audit Module<br/>(downstream)"]
    AC["Account Module<br/>(Fase lanjut)"]

    BFF -->|REST| GW
    GW -->|REST + X-Authenticated-User| WF
    WF -->|gRPC: periksa izin| AZ
    WF -->|gRPC: validasi pengguna| ID
    ID -->|event status identitas| WF
    TX -->|gRPC: ambil konfigurasi| WF
    WF -->|event aktivasi| TX
    WF -->|event pengajuan dan keputusan| NF
    WF -->|seluruh integration event| AU
    WF -.->|validasi rekening, F-001| AC
```

## 6.2 Relasi Konteks Secara Rinci

### Workflow → Transaction
**Relasi:** Customer/Supplier dengan Workflow sebagai Upstream, disajikan sebagai Open Host Service. Published Language-nya adalah Workflow Snapshot (§11.6).
**Sinkron:** `GetActiveConfiguration` dan `GetConfigurationVersion` lewat gRPC.
**Asinkron:** `WorkflowConfigurationActivated` dan `WorkflowConfigurationDeactivated` untuk invalidasi cache.
**Konsistensi:** kuat saat transaksi dibuat (dibaca dari Workflow); selanjutnya isi versi tidak berubah sehingga tidak perlu sinkronisasi.
**Bila Workflow tidak tersedia:** transaksi baru tidak dapat dibuat (fail closed). Transaksi yang sudah terikat tetap berjalan dengan snapshot yang telah disimpan Transaction Module.

### Authority → Workflow
**Relasi:** Authority sebagai Upstream; Workflow memakai Anti-Corruption Layer (`AuthorityPort`).
**Sinkron:** `CheckPermission(identity_id, action, corporate_id, attributes)`, kontrak yang sama dengan yang dipakai Identity (§6.2 PRD Identity). Pemeriksaan massal memakai `CheckPermissions` (§11.4 PRD Authority).
**Konsistensi:** hasil tidak di-cache agar pencabutan hak langsung berlaku.
**Bila Authority tidak tersedia:** aksi ditolak (fail secure) dengan galat yang dapat dicoba ulang. RPC untuk Transaction Module tidak terpengaruh.

### Identity → Workflow
**Relasi:** Identity sebagai Upstream; Workflow memakai Anti-Corruption Layer (`IdentityPort`).
**Sinkron:** `ValidateIdentities` memvalidasi sekumpulan `identity_id` saat draf divalidasi, diajukan, dan disetujui.
**Asinkron:** `identity.IdentitySuspended`, `identity.IdentityReactivated`, dan `identity.IdentityDeactivated` memperbarui status pengguna yang ditugaskan.
**Bila Identity tidak tersedia:** pengajuan dan persetujuan ditolak dengan galat yang dapat dicoba ulang; penyuntingan draf tetap berjalan.

### Authentication → Workflow
**Relasi:** tidak langsung. Kong meneruskan `X-Authenticated-User` (§6 Konvensi Platform). Workflow tidak memanggil Authentication dan tidak memverifikasi JWT.

### Workflow → Notification
**Relasi:** Workflow sebagai Upstream lewat event. Notification memberi tahu calon signer administratif, maker administratif, dan admin bila quorum berisiko. Kegagalan notifikasi tidak membatalkan perubahan.

### Workflow → Audit
**Relasi:** Workflow sebagai Upstream. Seluruh integration event dikirim ke Kafka lewat outbox.

### Portal BFF → Workflow
**Relasi:** BFF memanggil REST lewat Kong. BFF menggabungkan `identity_id` dari Workflow dengan nama pengguna dari REST Identity; Workflow tidak menyimpan maupun mengembalikan nama.

## 6.3 Kontrak yang Dibutuhkan Workflow

| Kebutuhan | Pemilik kontrak | Input | Output minimum | Status |
|---|---|---|---|---|
| Pemeriksaan izin | Authority | pengguna, aksi, korporasi, atribut | izinkan / tolak | [P] Mengikuti kontrak yang dirujuk PRD Identity |
| Pemeriksaan izin massal | Authority | daftar pengguna, aksi, korporasi, atribut | izinkan / tolak per pengguna | [P] `CheckPermissions`, §11.4 PRD Authority; hanya untuk peringatan |
| Validasi pengguna massal | Identity | daftar `identity_id` | `principal_type`, `corporate_id`, status efektif per pengguna | [P] `ValidateIdentities`, §11.5 PRD Identity |
| Event status identitas | Identity | — | `identity_id`, status | [C] Sudah ada di PRD Identity |
| Validasi rekening | Account | daftar `account_id`, korporasi | sah / tidak per rekening | [F] F-001 |

---

# 7. Model Domain

## 7.1 Aggregate

Evaluasi kandidat:

| Kandidat | Keputusan | Alasan |
|---|---|---|
| `WorkflowDefinition` | Aggregate | Pemilik, siklus hidup, dan batas konsistensinya berbeda dari konfigurasi |
| `WorkflowConfiguration` | Aggregate | Menjaga satu versi aktif dan satu versi terbuka per konfigurasi |
| `ApprovalPolicy` | Value object | Tidak memiliki identitas dan hanya bermakna di dalam satu versi |
| `ConfigurationApproval` | Aggregate `AdministrativeApproval` | Siklus hidupnya berbeda dari versi. Dinamai umum karena juga melayani perubahan definition |

### Aggregate 1: `WorkflowDefinition`
**Tujuan:** menetapkan struktur dan batas workflow satu tipe transaksi.
**Tanggung jawab:** menyimpan versi definition dan memberi batas untuk validasi konfigurasi.
**Entity:** `DefinitionVersion`, `DefinitionStage`.
**Value object:** `TransactionType`, `QuorumRange`, `Currency`.
**Invarian:**
- satu definition per tipe transaksi;
- paling banyak satu versi `ACTIVE`;
- tahap Fase 1 selalu `CHECKER` (urutan 1) dan `SIGNER` (urutan 2);
- `1 ≤ min_quorum ≤ max_quorum` pada setiap tahap;
- isi versi tidak berubah setelah diajukan.

**Siklus hidup:** §14.3. **Repository:** `WorkflowDefinitionRepository`.

### Aggregate 2: `WorkflowConfiguration`
**Tujuan:** menyimpan kebijakan persetujuan satu korporasi untuk satu tipe transaksi dan mata uang.
**Tanggung jawab:** menjaga versi, matrix, dan penugasan tetap konsisten.
**Entity:** `ConfigurationVersion`, `ApprovalRule`, `ApprovalStage`, `WorkflowAssignment`.
**Value object:** `CorporateId`, `AmountRange`, `ApprovalQuorum`, `ApprovalPolicy`, `ContentDigest`, `VersionNumber`.
**Invarian:**
- unik per (`corporate_id`, tipe transaksi, mata uang);
- paling banyak satu versi `ACTIVE`;
- paling banyak satu versi terbuka (`DRAFT` atau `PENDING_APPROVAL`);
- hanya versi `DRAFT` yang isinya dapat diubah;
- versi hanya dapat diajukan bila lolos seluruh aturan validasi (§8.4, FR-MTX-006).

**Siklus hidup:** §14.1. **Repository:** `WorkflowConfigurationRepository`.

### Aggregate 3: `AdministrativeApproval`
**Tujuan:** menegakkan dual control administratif.
**Tanggung jawab:** mencatat pengajuan, pengaju, keputusan, dan penyetuju.
**Entity:** tidak ada.
**Value object:** `ApprovalSubject` (jenis, ID, versi), `ContentDigest`, `DecisionReason`.
**Invarian:**
- hanya pengajuan `PENDING` yang dapat diputuskan;
- penyetuju atau penolak berbeda dari pengaju;
- keputusan tepat satu kali oleh satu orang;
- penolakan selalu membawa alasan;
- satu subjek hanya memiliki satu pengajuan `PENDING`.

**Siklus hidup:** §14.2. **Repository:** `AdministrativeApprovalRepository`.

Persetujuan mengubah `AdministrativeApproval` dan aggregate subjeknya dalam satu transaksi basis data. Ini pengecualian sadar dari anjuran "satu aggregate per transaksi": bila dibuat eventual, ada jeda ketika pengajuan sudah disetujui tetapi aturan lama masih berlaku.

## 7.2 Entity (di dalam Aggregate)

| Entity | Pemilik | Atribut Kunci |
|---|---|---|
| `DefinitionVersion` | WorkflowDefinition | version_no, status, max_rules, supported_currencies |
| `DefinitionStage` | WorkflowDefinition | sequence, role, min_quorum, max_quorum |
| `ConfigurationVersion` | WorkflowConfiguration | version_no, status, definition_version_id, source_version_id, policy, revision, content_digest |
| `ApprovalRule` | WorkflowConfiguration | rule_code, amount_range |
| `ApprovalStage` | WorkflowConfiguration | sequence, role, quorum |
| `WorkflowAssignment` | WorkflowConfiguration | identity_id, role, cakupan (semua aturan atau satu aturan) |

`WorkflowStep` tidak dipakai karena sama dengan `ApprovalStage`. `ConfigurationApprovalHistory` tidak menjadi entity: keputusan sudah tersimpan di `AdministrativeApproval`, sedangkan jejak perubahan adalah catatan append-only.

## 7.3 Value Object

| Value Object | Keterangan |
|---|---|
| `CorporateId`, `IdentityId` | Referensi opak ke konteks lain |
| `TransactionType` | Kode tipe transaksi. `FeatureCode` tidak dipakai agar hanya ada satu kunci penentu workflow |
| `AmountRange` | Batas bawah eksklusif dan batas atas inklusif; batas atas boleh kosong (tanpa batas) |
| `ApprovalQuorum` | Bilangan bulat ≥ 1 |
| `QuorumRange` | Quorum minimum dan maksimum dari definition |
| `ApprovalPolicy` | `allow_checker_as_signer` |
| `TransactionalRole` | `MAKER` / `CHECKER` / `SIGNER` |
| `VersionNumber` | Bilangan naik per konfigurasi; boleh berlubang |
| `ContentDigest` | SHA-256 atas isi kanonis versi (§16.5) |

`ApprovalThreshold` digantikan `AmountRange`. `ApprovalSequence` cukup diwakili atribut `sequence`. `TransactionLimit` tidak diadopsi: batas atas aturan terakhir membatasi nominal korporasi, sedangkan limit per pengguna dimiliki Authority.

## 7.4 Domain Service

| Service | Tanggung Jawab |
|---|---|
| `VersionValidationService` | Memeriksa versi terhadap definition dan aturan §8.4, termasuk keterjangkauan quorum |
| `AdministrativeApprovalService` | Menerapkan keputusan ke subjek secara atomik, termasuk pemeriksaan ulang |
| `VersionComparisonService` | Menghitung perbedaan dua versi |
| `QuorumHealthService` | Menghitung ulang keterjangkauan quorum versi aktif berdasarkan pengguna yang masih aktif |

## 7.5 Repository (Port)

| Port | Operasi |
|---|---|
| `WorkflowDefinitionRepository` | Find by transaction type, Find version, List, Save |
| `WorkflowConfigurationRepository` | Find by ID (dengan row lock), Find active by korporasi + tipe transaksi + mata uang, Find version, List by korporasi, Save |
| `AdministrativeApprovalRepository` | Find by ID (dengan row lock), Find pending by subject, List, List expired, Save |
| `ConfigurationHistoryRepository` | Append, List by konfigurasi, List penyunting versi |
| `AssigneeStatusRepository` | Upsert, Find by identity IDs, Find konfigurasi aktif yang memakai suatu identitas |

| Port ke konteks lain | Operasi |
|---|---|
| `AuthorityPort` | `CheckPermission`, `CheckPermissions` (massal) |
| `IdentityPort` | `ValidateIdentities` |
| `EventPublisherPort` | Tulis integration event ke outbox |

## 7.6 Domain Event

Event diterbitkan aggregate saat state berubah. Event yang diperlukan modul lain menjadi integration event; sisanya hanya ditulis ke histori. Daftar lengkap ada di §13.

---

# 8. Kebutuhan Fungsional

## 8.1 Workflow Definition Management

**FR-DEF-001: Definition Tingkat Platform [P]**
Definition berlaku untuk semua korporasi dan dikelola Bank Administrator. Variasi per korporasi hanya dinyatakan lewat Workflow Configuration. Tidak ada definition khusus satu korporasi.

**FR-DEF-002: Isi Definition [P]**
Setiap definition memuat tipe transaksi, nama, deskripsi, tahap (peran, urutan, quorum minimum dan maksimum), jumlah aturan maksimum, dan mata uang yang didukung.

**FR-DEF-003: Batas Definition dan Configuration**

| Ditentukan di Definition | Ditentukan di Configuration |
|---|---|
| Tipe transaksi dan mata uang yang tersedia | Tipe transaksi dan mata uang yang dipakai |
| Tahap dan urutannya | Tidak dapat diubah |
| Quorum minimum dan maksimum per tahap | Quorum aktual di dalam batas itu |
| Jumlah aturan maksimum | Rentang nominal |
| — | Penugasan pengguna dan kebijakan kombinasi peran |

**FR-DEF-004: Perubahan Definition [C]**
Pembuatan, perubahan, dan penonaktifan definition diajukan satu Bank Administrator dan disetujui Bank Administrator lain (§8.5). Usulan diajukan utuh; tidak ada draf tersimpan untuk definition.

**FR-DEF-005: Dampak Perubahan Definition [P]**
- Versi konfigurasi yang sudah `ACTIVE` tetap berlaku walau definition berubah.
- Draf dan pengajuan berikutnya divalidasi terhadap definition terbaru.
- Konfigurasi aktif yang tidak lagi memenuhi definition terbaru ditandai `needs_review` saat dibaca admin.
- Menonaktifkan definition mencegah konfigurasi dan pengajuan aktivasi baru, tetapi tidak menghentikan konfigurasi aktif.

## 8.2 Workflow Configuration Management

**FR-CFG-001: Membuat Konfigurasi [C]**
Corporate Admin memilih tipe transaksi dan mata uang dari definition aktif. Sistem membuat konfigurasi beserta versi `DRAFT` pertama. Bila kombinasi yang sama sudah ada → `ERR-WFL-002`.

**FR-CFG-002: Mengubah Konfigurasi [C]**
Perubahan selalu dilakukan pada draf versi baru. Versi aktif tidak pernah disunting. Draf baru menyalin versi aktif secara default, atau versi lain yang dipilih.

**FR-CFG-003: Penyuntingan Draf [P]**
Setiap penyuntingan membawa `revision` terakhir yang dibaca. Bila berbeda dari nilai tersimpan → `ERR-WFL-005`, dan tidak ada data yang ditimpa.

**FR-CFG-004: Validasi Draf [C]**
Draf dapat divalidasi kapan saja tanpa mengajukan. Hasilnya memuat `violations` (menghalangi pengajuan) dan `warnings` (tidak menghalangi).

**FR-CFG-005: Membuang Draf [P]**
Corporate Admin dapat membuang draf. Status versi menjadi `WITHDRAWN`; datanya tidak dihapus.

**FR-CFG-006: Menonaktifkan Konfigurasi [C]**
Penonaktifan melalui dual control. Setelah disetujui, versi aktif menjadi `INACTIVE` dan transaksi baru untuk kombinasi itu tidak dapat dibuat. Transaksi yang sudah terikat tetap berjalan.

**FR-CFG-007: Melihat Konfigurasi [C]**
Corporate Admin dan SysAdmin dapat melihat daftar, detail, versi, dan histori konfigurasi korporasinya.

## 8.3 Transactional Role Assignment

**FR-ROLE-001: Penugasan [C]**
Corporate Admin menugaskan pengguna sebagai Maker, Checker, atau Signer pada draf. Workflow hanya menyimpan `identity_id`, peran, dan cakupan.

**FR-ROLE-002: Cakupan [P]**
Checker dan Signer dapat ditugaskan untuk semua aturan atau aturan tertentu, misalnya direktur hanya untuk nominal besar. Maker selalu berlaku untuk semua aturan.

**FR-ROLE-003: Kombinasi Peran**

| Kombinasi | Dalam satu versi | Pada transaksi yang sama | Status |
|---|---|---|---|
| Maker + Checker | Dilarang | Dilarang | [C] |
| Checker + Signer | Diizinkan | Sesuai kebijakan `allow_checker_as_signer` | [C] / kebijakan [P] |
| Maker + Signer | Diizinkan | Dilarang | [C] |

Larangan pada tingkat versi ditegakkan Workflow. Larangan pada tingkat transaksi dicantumkan di snapshot dan ditegakkan Transaction Module, karena hanya Transaction Module yang mengetahui siapa pembuat transaksi.

**FR-ROLE-004: Pengguna yang Sah [P]**
Pengguna harus bertipe `CORPORATE_USER`, milik korporasi yang sama, dan berstatus efektif aktif. `CORPORATE_ADMIN` tidak dapat ditugaskan, sejalan dengan BR-IDN-006 PRD Identity. API client sebagai Maker masih OQ-06.

**FR-ROLE-005: Penugasan dan Permission [P]**
Penugasan bukan permission. Agar dapat bertindak, pengguna memerlukan keduanya: permission di Authority dan penugasan di versi yang mengikat transaksi. Transaction Module memeriksa keduanya saat aksi dilakukan. Bila pengguna yang ditugaskan belum memiliki permission, validasi draf memberi peringatan `PERMISSION_MISSING`.

**FR-ROLE-006: Perubahan Status Pengguna [P]**
Saat pengguna disuspensi atau dinonaktifkan, versi aktif tidak diubah. Workflow menghitung ulang quorum. Bila ada aturan yang tidak lagi dapat dipenuhi, konfigurasi ditandai `AT_RISK` dan admin diberi tahu. Perbaikannya tetap lewat versi baru dan dual control.

## 8.4 Approval Matrix Management

**FR-MTX-001: Aturan Berbasis Nominal [C]**
Matrix terdiri atas satu atau lebih aturan. Aturan berlaku bila `min_amount < nominal ≤ max_amount`. `max_amount` kosong berarti tanpa batas atas.

**FR-MTX-002: Tahap Berurutan [C]**
Setiap aturan memiliki tahap Checker lalu Signer. Tahap Signer baru terbuka setelah quorum Checker terpenuhi. Kemungkinan meniadakan tahap Checker masih OQ-01.

**FR-MTX-003: Quorum per Tahap [C]**
Setiap tahap memiliki quorum. Persetujuan dihitung dari orang yang berbeda dan dapat diberikan tanpa urutan di dalam tahap.

**FR-MTX-004: Kondisi Selesai [P]**
Persetujuan transaksi selesai bila quorum tahap terakhir pada aturan yang berlaku terpenuhi.

**FR-MTX-005: Kondisi Ditolak [P]**
Satu penolakan dari Checker atau Signer pada tahap yang sedang terbuka menolak transaksi. Snapshot menyatakannya sebagai `rejection_policy: ANY_REJECT`. Kebijakan lain masih OQ-02.

**FR-MTX-006: Aturan Validasi [P]**

| Kode | Pelanggaran |
|---|---|
| `RULE_GAP` | Aturan pertama tidak mulai dari 0, atau ada celah antaraturan |
| `RULE_OVERLAP` | Rentang nominal tumpang tindih, atau aturan tanpa batas atas bukan yang terakhir |
| `RULE_COUNT_EXCEEDED` | Jumlah aturan melebihi `max_rules` |
| `STAGE_MISMATCH` | Tahap tidak sesuai definition |
| `QUORUM_OUT_OF_RANGE` | Quorum di luar batas definition |
| `MAKER_MISSING` | Tidak ada Maker |
| `MAKER_IS_CHECKER` | Pengguna yang sama menjadi Maker dan Checker |
| `ASSIGNEE_INVALID` | Pengguna tidak memenuhi FR-ROLE-004 |
| `QUORUM_UNREACHABLE` | Quorum tidak dapat dicapai untuk sedikitnya satu Maker |

| Kode | Peringatan |
|---|---|
| `UPPER_LIMIT_SET` | Aturan terakhir memiliki batas atas; nominal di atasnya tidak dapat diproses |
| `NO_SPARE_APPROVER` | Jumlah pengguna tepat sama dengan quorum; satu orang berhalangan membuat transaksi macet |
| `PERMISSION_MISSING` | Pengguna belum memiliki permission transaksi di Authority |

**FR-MTX-007: Keterjangkauan Quorum [P]**
Untuk setiap aturan, misalkan `C` himpunan Checker, `S` himpunan Signer, serta `qc` dan `qs` quorum masing-masing. Untuk **setiap** Maker `m`, seluruh syarat berikut harus terpenuhi:

1. `|C| ≥ qc`
2. `|S \ {m}| ≥ qs`
3. bila `allow_checker_as_signer` bernilai false: `|C ∪ (S \ {m})| ≥ qc + qs`

Contoh: quorum Signer 2 dengan Signer {A, B} gagal bila A juga Maker, karena transaksi buatan A hanya menyisakan B.

**FR-MTX-008: Kebutuhan Wajib dan Enhancement**

| Fase 1 | Fase lanjut |
|---|---|
| Tahap berurutan Checker → Signer | Beberapa tingkat Signer (F-002) |
| Quorum dan persetujuan tanpa urutan di dalam tahap | Tahap yang berjalan bersamaan (F-003) |
| Aturan per tipe transaksi dan nominal | Aturan per rekening (F-001) dan kondisi lain (F-004) |

## 8.5 Configuration Approval (Dual Control Administratif)

**FR-APV-001: Bentuk Dual Control [C]**
Satu maker administratif, satu signer administratif yang berbeda, satu kali persetujuan. Tidak ada matrix, quorum, maupun pengaturan. Bentuk ini sama untuk kedua lingkup:

| Lingkup | Subjek | Maker administratif | Signer administratif |
|---|---|---|---|
| Korporasi | Aktivasi versi, penonaktifan konfigurasi | Corporate Admin | Corporate SysAdmin |
| Bank | Pembuatan, perubahan, penonaktifan definition | Bank Administrator | Bank Administrator lain |

**FR-APV-002: Pengajuan [C]**
1. Periksa izin pengaju ke Authority.
2. Untuk aktivasi, validasi versi (FR-MTX-006) dan referensi pengguna ke Identity.
3. Tolak bila subjek masih memiliki pengajuan `PENDING` (`ERR-WFA-010`).
4. Hitung `content_digest`. Untuk aktivasi, bekukan isi versi dan ubah statusnya menjadi `PENDING_APPROVAL`; untuk penonaktifan, versi aktif tidak berubah.
5. Simpan pengajuan `PENDING` dengan alasan, versi aktif saat itu (`base_version_id`), dan batas waktu.

**FR-APV-003: Pemeriksaan [C]**
Signer administratif melihat isi lengkap yang diajukan, perbedaan terhadap versi aktif, alasan, pengaju, peringatan validasi, dan digest.

**FR-APV-004: Persetujuan [C]**
1. Token signer wajib AAL2 atau lebih tinggi (`ERR-WFA-009`) [P].
2. Periksa izin ke Authority tanpa cache, lalu validasi ulang pengguna ke Identity.
3. Dalam satu transaksi basis data: kunci subjek dan pengajuan, lalu pastikan status `PENDING`, belum kedaluwarsa, signer sah (FR-APV-005), dan digest cocok.
4. Validasi ulang isi terhadap definition terbaru dan pastikan versi aktif masih sama dengan `base_version_id`. Bila tidak → pengajuan `STALE`, versi `WITHDRAWN`, `ERR-WFA-006`.
5. Bila ada pengguna yang tidak lagi sah → `ERR-WFL-007`; pengajuan tetap `PENDING` sehingga dapat disetujui bila pengguna aktif kembali, ditolak, atau dibatalkan.
6. Terapkan perubahan (FR-VER-002 atau FR-CFG-006), tulis histori dan outbox, lalu commit.

Penonaktifan melewati pemeriksaan pengguna dan definition pada langkah 2, 4, dan 5, agar konfigurasi yang sudah tidak memenuhi syarat tetap dapat dihentikan. Pemeriksaan `base_version_id` tetap berlaku.

**FR-APV-005: Larangan Self-Approval [C]**
Pengaju tidak dapat menyetujui atau menolak pengajuannya sendiri. Orang yang pernah menyunting versi tersebut juga tidak dapat menyetujuinya, agar penyunting tidak meminjam nama rekan sebagai pengaju [P].

**FR-APV-006: Penolakan [C]**
Penolakan wajib membawa alasan. Versi yang diajukan untuk aktivasi menjadi `REJECTED`; penolakan penonaktifan membiarkan versi tetap aktif. Corporate Admin dapat membuat draf baru yang menyalin versi itu.

**FR-APV-007: Pembatalan dan Kedaluwarsa [P]**
Pengaju dapat membatalkan pengajuannya selama masih `PENDING`. Pengajuan yang melewati 7 hari menjadi `EXPIRED`. Pada keduanya versi yang diajukan untuk aktivasi menjadi `WITHDRAWN`; versi aktif tidak berubah.

**FR-APV-008: Idempotensi [P]**
Persetujuan ulang oleh signer yang sama dengan digest yang sama atas pengajuan yang sudah `APPROVED` mengembalikan hasil semula tanpa efek baru. Permintaan lain atas pengajuan yang sudah diputuskan → `ERR-WFA-003`.

## 8.6 Workflow Versioning

**FR-VER-001: Pembuatan Versi [C]**
Nomor versi diberikan saat draf dibuat dan terus naik. Nomor dapat berlubang karena draf dapat dibuang atau ditolak.

**FR-VER-002: Aktivasi [C]**
Persetujuan langsung mengaktifkan versi. Dalam transaksi yang sama versi aktif sebelumnya menjadi `SUPERSEDED`. Tidak ada saat ketika dua versi aktif, atau ketika konfigurasi yang diperbarui tidak memiliki versi aktif.

**FR-VER-003: Imutabilitas [C]**
Isi versi yang pernah diajukan tidak dapat diubah atau dihapus. Hanya statusnya yang dapat berubah.

**FR-VER-004: Kembali ke Versi Lama [P]**
Rollback dilakukan dengan menyalin versi lama ke draf baru lalu mengajukannya. Versi lama tidak diaktifkan ulang, sehingga pengguna yang sudah tidak sah atau definition yang berubah tetap tersaring dan jejak persetujuannya lengkap.

**FR-VER-005: Perbandingan [C]**
Sistem menampilkan aturan, quorum, penugasan, dan kebijakan yang ditambah, dihapus, atau diubah antara dua versi pada konfigurasi yang sama.

**FR-VER-006: Perubahan Bersamaan [P]**

| Situasi | Perilaku |
|---|---|
| Dua admin menyunting draf yang sama | Penyimpanan kedua ditolak lewat `revision` (`ERR-WFL-005`) |
| Admin membuat draf saat versi terbuka sudah ada | `ERR-WFL-006` dengan `version_id` yang terbuka |
| Admin ingin mengubah versi yang sedang diajukan | Batalkan pengajuan, lalu buat draf dari versi itu |
| Persetujuan dan pembatalan bersamaan | Row lock; yang pertama menang, yang kedua `ERR-WFA-003` |
| Penonaktifan diajukan saat ada draf | Diizinkan; draf baru dapat diajukan setelah penonaktifan diputuskan |

## 8.7 Transaction Module Integration

**FR-INT-001: Penentuan Workflow [C]**
Workflow ditentukan oleh `corporate_id`, tipe transaksi, dan mata uang. Mata uang sebagai kunci adalah usulan [P] agar tidak diperlukan konversi kurs (OQ-03).

**FR-INT-002: Mengambil Konfigurasi Aktif [C]**
`GetActiveConfiguration` mengembalikan snapshot lengkap versi aktif. Bila tidak ada → `ERR-WFL-008`, dan transaksi tidak boleh dibuat. Tidak ada kebijakan default.

**FR-INT-003: Pengikatan Versi [C]**
Transaksi terikat pada versi aktif saat dibuat dan menyimpan `version_id`, `content_digest`, serta `rule_code`. Ikatan versi tidak pernah berpindah. Bila nominal diubah sebelum diajukan, `rule_code` dipilih ulang dari versi yang sama.

**FR-INT-004: Mengambil Versi Tertentu [C]**
`GetConfigurationVersion` mengembalikan snapshot versi yang pernah aktif, apa pun statusnya sekarang. Versi yang belum pernah aktif tidak disajikan (`ERR-WFL-001`).

**FR-INT-005: Pemilihan Aturan [P]**
Transaction Module memilih satu-satunya aturan yang memenuhi FR-MTX-001. Bila nominal melebihi seluruh aturan, transaksi ditolak.

**FR-INT-006: Pola Konsumsi [P]**

| Opsi | Konsistensi | Penilaian |
|---|---|---|
| gRPC pada setiap kebutuhan | Kuat | Sederhana, tetapi menambah ketergantungan pada setiap aksi persetujuan |
| Proyeksi penuh lewat event | Eventual | Tahan gangguan, tetapi transaksi dapat memakai aturan yang baru saja diganti |
| REST internal | — | Tidak diizinkan §4.1 Konvensi Platform |
| **gRPC + cache per versi + event** | Kuat saat pembuatan | **Dipilih** |

Rinciannya:
- isi versi boleh disimpan konsumen tanpa batas waktu karena tidak berubah;
- penunjuk versi aktif dibaca langsung; bila di-cache, TTL paling lama 60 detik dan dihapus saat event aktivasi atau penonaktifan diterima (OQ-04);
- bila Workflow tidak dapat dijangkau dan cache sudah habis, transaksi baru ditolak.

## 8.8 Histori dan Audit

**FR-AUD-001: Histori Konfigurasi [C]**
Setiap pembuatan, penyuntingan, pengajuan, keputusan, dan perubahan status dicatat dengan pelaku, waktu, versi, dan ringkasan perubahan. Catatan tidak dapat diubah atau dihapus.

**FR-AUD-002: Pengiriman ke Audit [P]**
Pengajuan, keputusan, aktivasi, dan penonaktifan dipublikasikan sebagai event. Penyuntingan draf hanya disimpan di histori Workflow karena belum berdampak.

**FR-AUD-003: Retensi [OQ]**
Versi yang pernah aktif, pengajuan, dan histori disimpan sedikitnya selama transaksi yang merujuknya disimpan. Lama waktunya masih OQ-07; sampai diputuskan, tidak ada penghapusan.

## 8.9 Aturan Bisnis

| ID | Aturan | Status |
|---|---|---|
| BR-WFL-001 | Konfigurasi dan definition hanya berubah melalui satu maker administratif dan satu signer administratif yang berbeda | [C] |
| BR-WFL-002 | Dual control administratif tidak dapat dikonfigurasi, dinonaktifkan, atau dilewati | [C] |
| BR-WFL-003 | Corporate Admin mengajukan; Corporate SysAdmin menyetujui atau menolak | [C] |
| BR-WFL-004 | Penyunting suatu versi tidak dapat menyetujui versi itu | [P] |
| BR-WFL-005 | Penolakan wajib memiliki alasan | [C] |
| BR-WFL-006 | Pengguna tidak dapat menjadi Maker dan Checker dalam versi yang sama | [C] |
| BR-WFL-007 | Maker suatu transaksi tidak dapat menjadi Signer pada transaksi itu | [C] |
| BR-WFL-008 | Checker dapat menjadi Signer; pada transaksi yang sama mengikuti kebijakan versi | [C] |
| BR-WFL-009 | Urutan persetujuan transaksi adalah Maker, Checker, Signer | [C] |
| BR-WFL-010 | Isi versi tidak dapat berubah setelah diajukan | [C] |
| BR-WFL-011 | Satu konfigurasi memiliki paling banyak satu versi aktif dan satu versi terbuka | [P] |
| BR-WFL-012 | Persetujuan dan aktivasi terjadi dalam satu transaksi basis data | [C] |
| BR-WFL-013 | Perubahan konfigurasi tidak memengaruhi transaksi yang sudah terikat | [C] |
| BR-WFL-014 | Versi dengan quorum yang tidak dapat dicapai tidak boleh diajukan atau diaktifkan | [P] |
| BR-WFL-015 | Tanpa konfigurasi aktif, transaksi tidak dapat dibuat | [P] |
| BR-WFL-016 | Peran transaksional hanya dapat diberikan kepada `CORPORATE_USER` aktif di korporasi yang sama | [P] |
| BR-WFL-017 | Korporasi pemanggil ditentukan dari konteks token, tidak pernah dari body request | [C] |
| BR-WFL-018 | Izin administratif diperiksa ke Authority tanpa cache dan ditolak bila Authority tidak tersedia | [C] |

---

# 9. User Story & Kriteria Penerimaan

## US-WFL-001 — Membuat Konfigurasi Workflow
**As a** Corporate Admin, **I want** membuat konfigurasi untuk satu tipe transaksi, **so that** korporasi dapat menetapkan kebijakan persetujuannya.

**Actor:** Corporate Admin
**Description:** Memulai konfigurasi baru dari definition yang disediakan bank.
**Preconditions:** definition aktif; admin memiliki izin `workflow.config.manage`.
**Main Flow:**
1. Admin memilih tipe transaksi dan mata uang.
2. Sistem membuat konfigurasi dan versi 1 berstatus `DRAFT`.

**Alternative Flow:** kombinasi sudah ada → `ERR-WFL-002`; definition tidak aktif → `ERR-WFL-003`.
**Business Rules:** BR-WFL-011, BR-WFL-017.
**Acceptance Criteria:**
- **Given** belum ada konfigurasi untuk transfer domestik IDR, **When** admin membuatnya, **Then** versi 1 berstatus `DRAFT` dan belum tersedia bagi Transaction Module.
- **Given** konfigurasi yang sama sudah ada, **When** admin membuatnya lagi, **Then** sistem mengembalikan `ERR-WFL-002` dan tidak ada data baru.

## US-WFL-002 — Mengubah Konfigurasi Workflow
**As a** Corporate Admin, **I want** mengubah konfigurasi lewat draf versi baru, **so that** kebijakan yang berlaku tidak terganggu selama perubahan disiapkan.

**Actor:** Corporate Admin
**Description:** Menyiapkan versi baru berdasarkan versi yang ada.
**Preconditions:** konfigurasi ada; tidak ada versi terbuka.
**Main Flow:**
1. Admin membuat draf dari versi aktif.
2. Admin mengubah isi draf.
3. Sistem menyimpan perubahan dan menaikkan `revision`.

**Alternative Flow:** versi terbuka sudah ada → `ERR-WFL-006`; `revision` tertinggal → `ERR-WFL-005`.
**Business Rules:** BR-WFL-010, BR-WFL-011.
**Acceptance Criteria:**
- **Given** versi 3 aktif, **When** admin membuat draf, **Then** versi 4 berisi salinan versi 3 dan versi 3 tetap aktif.
- **Given** dua admin membaca `revision` 5, **When** keduanya menyimpan, **Then** hanya yang pertama berhasil dan yang kedua menerima `ERR-WFL-005`.

## US-WFL-003 — Mengatur Approval Matrix
**As a** Corporate Admin, **I want** menetapkan quorum per rentang nominal, **so that** transaksi berisiko tinggi mendapat kontrol lebih ketat.

**Actor:** Corporate Admin
**Description:** Menyusun aturan nominal beserta quorum Checker dan Signer.
**Preconditions:** versi berstatus `DRAFT`.
**Main Flow:**
1. Admin menetapkan aturan, tahap, dan quorum.
2. Sistem menyimpan matrix.
3. Admin menjalankan validasi.

**Alternative Flow:** ada celah atau tumpang tindih → validasi mengembalikan `RULE_GAP` atau `RULE_OVERLAP`; aturan yang dihapus masih dipakai penugasan → `ERR-WFL-009`.
**Business Rules:** BR-WFL-009, BR-WFL-014.
**Acceptance Criteria:**
- **Given** aturan 0–100 juta dan aturan di atas 100 juta, **When** nominal tepat 100 juta, **Then** aturan pertama yang berlaku.
- **Given** aturan 0–100 juta dan 200 juta ke atas, **When** divalidasi, **Then** hasilnya memuat `RULE_GAP`.
- **Given** quorum di atas maksimum definition, **When** divalidasi, **Then** hasilnya memuat `QUORUM_OUT_OF_RANGE`.

## US-WFL-004 — Menetapkan Transactional Roles
**As a** Corporate Admin, **I want** menugaskan Maker, Checker, dan Signer, **so that** hanya orang yang ditunjuk yang dihitung dalam persetujuan.

**Actor:** Corporate Admin
**Description:** Menetapkan pengguna per peran dan cakupannya.
**Preconditions:** versi `DRAFT`; pengguna terdaftar di Identity.
**Main Flow:**
1. Admin memilih pengguna, peran, dan cakupan.
2. Sistem menyimpan penugasan.
3. Validasi memeriksa pengguna, kombinasi peran, dan quorum.

**Alternative Flow:** pengguna dari korporasi lain atau tidak aktif → `ASSIGNEE_INVALID`; Identity tidak tersedia saat validasi → `ERR-WFA-011`.
**Business Rules:** BR-WFL-006, BR-WFL-007, BR-WFL-008, BR-WFL-016.
**Acceptance Criteria:**
- **Given** pengguna A adalah Maker, **When** A juga ditugaskan sebagai Checker, **Then** validasi memuat `MAKER_IS_CHECKER`.
- **Given** quorum Signer 2 dan Signer hanya A dan B, **When** A juga Maker, **Then** validasi memuat `QUORUM_UNREACHABLE`.
- **Given** pengguna B menjadi Checker dan Signer, **When** kebijakan mengizinkan dan quorum terpenuhi, **Then** validasi berhasil.

## US-WFL-005 — Mengajukan Konfigurasi
**As a** Corporate Admin, **I want** mengajukan draf untuk disetujui, **so that** kebijakan baru dapat berlaku secara terkendali.

**Actor:** Corporate Admin
**Description:** Membekukan draf dan meminta keputusan SysAdmin.
**Preconditions:** versi `DRAFT`; izin `workflow.config.submit`.
**Main Flow:**
1. Admin mengisi alasan dan mengajukan.
2. Sistem memvalidasi, membekukan isi, dan membuat pengajuan `PENDING`.
3. SysAdmin diberi tahu.

**Alternative Flow:** validasi gagal → `ERR-WFL-007` dengan daftar pelanggaran; ada pengajuan lain → `ERR-WFA-010`; Authority tidak tersedia → `ERR-WFA-008`.
**Business Rules:** BR-WFL-001, BR-WFL-003, BR-WFL-010, BR-WFL-014.
**Acceptance Criteria:**
- **Given** draf sah, **When** diajukan, **Then** versi menjadi `PENDING_APPROVAL` dan versi aktif lama tetap berlaku.
- **Given** versi `PENDING_APPROVAL`, **When** admin menyuntingnya, **Then** sistem mengembalikan `ERR-WFL-004`.

## US-WFL-006 — Memeriksa Pengajuan
**As a** Corporate SysAdmin, **I want** melihat perubahan terhadap versi aktif, **so that** saya mengetahui dampak sebelum memutuskan.

**Actor:** Corporate SysAdmin
**Description:** Meninjau isi dan perbedaan pengajuan.
**Preconditions:** pengajuan ada di korporasi yang sama; izin `workflow.config.approve`.
**Main Flow:**
1. SysAdmin membuka daftar pengajuan.
2. SysAdmin membuka detail dan melihat isi, perbedaan, alasan, peringatan, dan pengaju.

**Alternative Flow:** pengajuan milik korporasi lain → `ERR-WFA-001`.
**Business Rules:** BR-WFL-017, BR-WFL-018.
**Acceptance Criteria:**
- **Given** quorum Signer berubah dari 2 menjadi 1, **When** detail dibuka, **Then** nilai sebelum dan sesudah terlihat.
- **Given** pengajuan versi pertama, **When** detail dibuka, **Then** seluruh isi ditampilkan sebagai tambahan.

## US-WFL-007 — Menyetujui Konfigurasi
**As a** Corporate SysAdmin, **I want** menyetujui pengajuan yang benar, **so that** kebijakan baru langsung berlaku.

**Actor:** Corporate SysAdmin
**Description:** Memberi persetujuan tunggal yang sekaligus mengaktifkan versi.
**Preconditions:** pengajuan `PENDING`; token AAL2; bukan pengaju atau penyunting.
**Main Flow:**
1. SysAdmin menyetujui dengan digest dari detail yang dilihat.
2. Sistem memeriksa ulang izin, pengguna, dan isi.
3. Versi menjadi `ACTIVE` dan versi lama `SUPERSEDED`.

**Alternative Flow:** pengaju sendiri → `ERR-WFA-002`; digest berbeda → `ERR-WFA-004`; kedaluwarsa → `ERR-WFA-005`; usang → `ERR-WFA-006`; pengguna tidak lagi sah → `ERR-WFL-007`.
**Business Rules:** BR-WFL-001 sampai BR-WFL-004, BR-WFL-012, BR-WFL-018.
**Acceptance Criteria:**
- **Given** pengajuan versi 4 sah, **When** SysAdmin menyetujui, **Then** versi 4 aktif dan versi 3 `SUPERSEDED` pada saat yang sama.
- **Given** pengaju juga memiliki izin SysAdmin, **When** ia menyetujui pengajuannya, **Then** sistem mengembalikan `ERR-WFA-002`.
- **Given** izin SysAdmin baru dicabut, **When** ia menyetujui dengan token lama, **Then** sistem mengembalikan `ERR-WFA-007`.
- **Given** persetujuan sudah berhasil, **When** permintaan yang sama terkirim ulang, **Then** hasil semula dikembalikan tanpa event baru.

## US-WFL-008 — Menolak Konfigurasi
**As a** Corporate SysAdmin, **I want** menolak dengan alasan, **so that** Corporate Admin tahu apa yang harus diperbaiki.

**Actor:** Corporate SysAdmin
**Description:** Menolak pengajuan tanpa mengubah kebijakan yang berlaku.
**Preconditions:** pengajuan `PENDING`; bukan pengaju.
**Main Flow:**
1. SysAdmin mengisi alasan dan menolak.
2. Pengajuan dan versi menjadi `REJECTED`.
3. Pengaju diberi tahu.

**Alternative Flow:** alasan kosong → `ERR-REQUEST-003`; sudah diputuskan → `ERR-WFA-003`.
**Business Rules:** BR-WFL-003, BR-WFL-005.
**Acceptance Criteria:**
- **Given** pengajuan `PENDING`, **When** ditolak dengan alasan, **Then** versi aktif tidak berubah dan alasan terlihat oleh pengaju.
- **Given** versi ditolak, **When** admin membuat draf dari versi itu, **Then** isi lama tersalin ke versi baru.

## US-WFL-009 — Melihat Histori Konfigurasi
**As a** Corporate Admin, **I want** melihat versi dan riwayat keputusan, **so that** perubahan kebijakan dapat dipertanggungjawabkan.

**Actor:** Corporate Admin, Corporate SysAdmin
**Description:** Menelusuri siapa mengubah apa, kapan, dan siapa yang menyetujui.
**Preconditions:** izin `workflow.config.read`.
**Main Flow:**
1. Pengguna membuka histori konfigurasi.
2. Pengguna membandingkan dua versi.

**Alternative Flow:** konfigurasi korporasi lain → `ERR-WFL-001`.
**Business Rules:** BR-WFL-010, BR-WFL-017.
**Acceptance Criteria:**
- **Given** versi 4 menggantikan versi 3, **When** histori dibuka, **Then** pengaju, penyetuju, alasan, dan waktu aktivasi terlihat.
- **Given** dua versi dipilih, **When** dibandingkan, **Then** hanya bagian yang berbeda ditampilkan.

## US-WFL-010 — Mendapatkan Konfigurasi Aktif
**As a** Transaction Module, **I want** mengambil konfigurasi aktif, **so that** transaksi baru memakai kebijakan yang berlaku.

**Actor:** Transaction Module
**Description:** Membaca snapshot untuk satu korporasi, tipe transaksi, dan mata uang.
**Preconditions:** pemanggil adalah service internal yang diizinkan.
**Main Flow:**
1. Transaction Module memanggil `GetActiveConfiguration`.
2. Workflow mengembalikan snapshot versi aktif.

**Alternative Flow:** tidak ada versi aktif → `ERR-WFL-008`; Workflow tidak tersedia → transaksi baru ditolak.
**Business Rules:** BR-WFL-015.
**Acceptance Criteria:**
- **Given** versi 4 aktif, **When** RPC dipanggil, **Then** respons memuat `version_id`, digest, aturan, tahap, penugasan, dan kebijakan.
- **Given** konfigurasi dinonaktifkan, **When** RPC dipanggil, **Then** respons `ERR-WFL-008`.

## US-WFL-011 — Memakai Versi yang Stabil
**As a** Transaction Module, **I want** tetap memakai versi yang mengikat transaksi, **so that** aturan tidak berubah di tengah proses.

**Actor:** Transaction Module
**Description:** Membaca kembali versi lama setelah versi baru aktif.
**Preconditions:** transaksi menyimpan `version_id`.
**Main Flow:**
1. Transaction Module memanggil `GetConfigurationVersion` dengan `version_id`.
2. Workflow mengembalikan snapshot yang sama seperti saat transaksi dibuat.

**Alternative Flow:** `version_id` tidak dikenal atau belum pernah aktif → `ERR-WFL-001`.
**Business Rules:** BR-WFL-010, BR-WFL-013.
**Acceptance Criteria:**
- **Given** transaksi terikat versi 3, **When** versi 4 diaktifkan, **Then** transaksi tetap memakai quorum versi 3.
- **Given** versi 3 `SUPERSEDED`, **When** diambil kembali, **Then** `content_digest` sama dengan yang tersimpan di transaksi.

## US-WFL-012 — Menonaktifkan Konfigurasi
**As a** Corporate Admin, **I want** menonaktifkan konfigurasi yang tidak dipakai, **so that** tipe transaksi itu tidak dapat dibuat lagi.

**Actor:** Corporate Admin, Corporate SysAdmin
**Description:** Menghentikan pemakaian konfigurasi untuk transaksi baru.
**Preconditions:** ada versi aktif; tidak ada pengajuan `PENDING`.
**Main Flow:**
1. Admin mengajukan penonaktifan dengan alasan.
2. SysAdmin menyetujui.
3. Versi aktif menjadi `INACTIVE`.

**Alternative Flow:** ditolak → versi tetap aktif; tidak ada versi aktif → `ERR-WFL-008`.
**Business Rules:** BR-WFL-001, BR-WFL-013, BR-WFL-015.
**Acceptance Criteria:**
- **Given** penonaktifan masih `PENDING`, **When** transaksi dibuat, **Then** konfigurasi masih berlaku.
- **Given** penonaktifan disetujui, **When** transaksi lama diproses, **Then** transaksi itu tetap dapat diselesaikan.

## US-WFL-013 — Membatalkan Pengajuan
**As a** Corporate Admin, **I want** membatalkan pengajuan saya, **so that** kesalahan dapat diperbaiki sebelum diputuskan.

**Actor:** Corporate Admin
**Description:** Menarik pengajuan yang belum diputuskan.
**Preconditions:** pengajuan `PENDING` milik pemanggil.
**Main Flow:**
1. Admin membatalkan pengajuan.
2. Pengajuan menjadi `CANCELLED` dan versi `WITHDRAWN`.

**Alternative Flow:** bukan pengaju → `ERR-WFA-007`; sudah diputuskan → `ERR-WFA-003`.
**Business Rules:** BR-WFL-010, BR-WFL-011.
**Acceptance Criteria:**
- **Given** pengajuan dibatalkan, **When** admin membuat draf dari versi itu, **Then** draf baru berisi salinannya.
- **Given** pengajuan berumur lebih dari 7 hari, **When** scheduler berjalan, **Then** statusnya `EXPIRED` dan konfigurasi dapat diubah lagi.

## US-WFL-014 — Mengelola Workflow Definition
**As a** Bank Administrator, **I want** menetapkan batas workflow per tipe transaksi, **so that** semua korporasi memenuhi kontrol minimum bank.

**Actor:** Bank Administrator (maker dan signer administratif)
**Description:** Membuat, mengubah, atau menonaktifkan definition.
**Preconditions:** token Bank Administration Portal; izin `workflow.definition.submit` atau `workflow.definition.approve`.
**Main Flow:**
1. Bank Administrator mengajukan isi definition lengkap.
2. Bank Administrator lain memeriksa dan menyetujui.
3. Versi definition menjadi `ACTIVE`.

**Alternative Flow:** pengaju menyetujui sendiri → `ERR-WFA-002`; batas quorum tidak sah → `ERR-WFL-007`.
**Business Rules:** BR-WFL-001, BR-WFL-002.
**Acceptance Criteria:**
- **Given** quorum minimum Signer dinaikkan menjadi 2, **When** disetujui, **Then** pengajuan konfigurasi baru dengan quorum 1 ditolak.
- **Given** konfigurasi aktif memakai quorum 1, **When** definition berubah, **Then** konfigurasi tetap berlaku dan ditandai `needs_review`.

## US-WFL-015 — Mengetahui Quorum yang Berisiko
**As a** Corporate Admin, **I want** diberi tahu saat quorum tidak lagi dapat dicapai, **so that** transaksi tidak macet tanpa diketahui.

**Actor:** Sistem, Corporate Admin
**Description:** Mendeteksi dampak perubahan status pengguna terhadap versi aktif.
**Preconditions:** pengguna ditugaskan pada versi aktif.
**Main Flow:**
1. Identity memancarkan penonaktifan pengguna.
2. Workflow menghitung ulang quorum.
3. Bila tidak tercapai, konfigurasi ditandai `AT_RISK` dan admin diberi tahu.

**Alternative Flow:** quorum masih tercapai → tidak ada pemberitahuan; pengguna diaktifkan kembali → status pulih menjadi `HEALTHY`.
**Business Rules:** BR-WFL-010, BR-WFL-014.
**Acceptance Criteria:**
- **Given** quorum Signer 2 dengan dua Signer, **When** satu dinonaktifkan, **Then** admin menerima pemberitahuan dan versi aktif tidak berubah.
- **Given** event yang sama diterima dua kali, **When** diproses, **Then** hanya satu pemberitahuan terbit.

---

# 10. Arsitektur

Gaya arsitektur, teknologi, struktur direktori, deployment, dan observabilitas mengikuti §2, §3, dan §5 Konvensi Platform. Bagian ini hanya memuat kebutuhan khusus Workflow.

## 10.1 Kebutuhan Khusus

| Kebutuhan | Usulan [P] | Alasan dan trade-off |
|---|---|---|
| Kedaluwarsa pengajuan | Job internal dengan leader election lewat advisory lock PostgreSQL, sama seperti Identity (§10.2 PRD Identity) | Hanya satu instance yang bekerja. Batas waktu tetap diperiksa saat persetujuan, sehingga keterlambatan job tidak membuka celah |
| Imutabilitas versi | Ditegakkan di domain dan trigger basis data | Trigger menambah logika di basis data, tetapi melindungi dari kesalahan kode dan skrip manual |
| Serialisasi kanonis | JSON Canonicalization Scheme (RFC 8785) | Digest harus sama untuk isi yang sama, tanpa bergantung pada urutan field |
| Panggilan ke modul lain | Dilakukan sebelum transaksi basis data dibuka | Lock tidak ditahan selama menunggu jaringan. Ada jeda singkat antara pemeriksaan dan commit; diterima karena Transaction Module memeriksa ulang pengguna saat aksi |

## 10.2 Statelessness

Seluruh state berada di PostgreSQL. Redis hanya dipakai katalog kode respons (§7.4 Konvensi Platform). Snapshot tidak di-cache di Workflow pada Fase 1; kebutuhan ini ditinjau setelah ada hasil uji beban.

## 10.3 Transport

| Kebutuhan | Transport | Pemanggil |
|---|---|---|
| Pengelolaan konfigurasi dan keputusan | REST (§11.2–§11.4) | Corporate Portal BFF lewat Kong |
| Pengelolaan definition | REST (§11.5) | Bank Administration Portal BFF lewat Kong |
| `GetActiveConfiguration`, `GetConfigurationVersion` | gRPC `InternalWorkflowService` (§11.6) | Transaction Module |
| Pemeriksaan izin, validasi pengguna | gRPC keluar | Workflow sebagai klien |

---

# 11. Desain REST API dan Kontrak Internal

Kontrak respons mengikuti §7 Konvensi Platform: galat bisnis memakai HTTP 200 dan seluruh skalar bertipe string. Prefiks REST adalah `/api/v1/workflow`, mengikuti pola `/api/v1/<modul>` (§4.2 Konvensi Platform). Korporasi dan pemanggil diambil dari `X-Authenticated-User`.

## 11.1 Izin dan Kode Galat

| Izin | Diberikan kepada |
|---|---|
| `workflow.config.read` | Corporate Admin, Corporate SysAdmin |
| `workflow.config.manage` | Corporate Admin |
| `workflow.config.submit` | Corporate Admin |
| `workflow.config.approve` | Corporate SysAdmin |
| `workflow.definition.read` | Corporate Admin, Corporate SysAdmin, Bank Administrator |
| `workflow.definition.submit` | Bank Administrator |
| `workflow.definition.approve` | Bank Administrator |

| Kode | Arti |
|---|---|
| `ERR-WFL-001` | Konfigurasi atau versi tidak ditemukan (atau di luar korporasi pemanggil) |
| `ERR-WFL-002` | Konfigurasi untuk tipe transaksi dan mata uang ini sudah ada |
| `ERR-WFL-003` | Definition tidak ditemukan atau tidak aktif |
| `ERR-WFL-004` | Versi bukan `DRAFT` sehingga tidak dapat diubah atau diajukan |
| `ERR-WFL-005` | `revision` tertinggal; data telah diubah pihak lain |
| `ERR-WFL-006` | Konfigurasi masih memiliki versi terbuka |
| `ERR-WFL-007` | Validasi gagal; rincian di `data.violations` |
| `ERR-WFL-008` | Tidak ada versi aktif |
| `ERR-WFL-009` | Aturan yang dihapus masih dirujuk penugasan |
| `ERR-WFA-001` | Pengajuan tidak ditemukan (atau di luar lingkup pemanggil) |
| `ERR-WFA-002` | Pengaju tidak dapat memutuskan pengajuannya sendiri, atau penyunting tidak dapat menyetujui versi yang disuntingnya |
| `ERR-WFA-003` | Pengajuan tidak lagi `PENDING` |
| `ERR-WFA-004` | Digest tidak cocok dengan isi yang diajukan |
| `ERR-WFA-005` | Pengajuan kedaluwarsa |
| `ERR-WFA-006` | Pengajuan usang karena definition atau versi aktif berubah |
| `ERR-WFA-007` | Tidak berwenang untuk aksi ini |
| `ERR-WFA-008` | Pemeriksaan izin tidak tersedia; coba lagi |
| `ERR-WFA-009` | Diperlukan MFA (AAL2) |
| `ERR-WFA-010` | Subjek masih memiliki pengajuan `PENDING` |
| `ERR-WFA-011` | Validasi pengguna tidak tersedia; coba lagi |

Setiap endpoint dapat mengembalikan `ERR-WFA-007`, `ERR-WFA-008`, dan `ERR-REQUEST-*`; ketiganya tidak diulang di bawah.

## 11.2 API Definition dan Konfigurasi (Corporate Portal)

| Method dan URL | Deskripsi | Izin | Galat khusus |
|---|---|---|---|
| `GET /api/v1/workflow/definitions` | Daftar definition aktif beserta batasnya | `workflow.definition.read` | — |
| `GET /api/v1/workflow/definitions/{transaction_type}` | Detail definition aktif | `workflow.definition.read` | `ERR-WFL-003` |
| `GET /api/v1/workflow/configurations` | Daftar konfigurasi. Query: `transaction_type`, `currency`, `status`, `page`, `page_size` | `workflow.config.read` | — |
| `POST /api/v1/workflow/configurations` | Membuat konfigurasi dan draf pertama | `workflow.config.manage` | `ERR-WFL-002`, `ERR-WFL-003` |
| `GET /api/v1/workflow/configurations/{configuration_id}` | Detail, versi aktif, versi terbuka, `health`, `needs_review` | `workflow.config.read` | `ERR-WFL-001` |
| `POST /api/v1/workflow/configurations/{configuration_id}/deactivate` | Mengajukan penonaktifan. Body: `reason` | `workflow.config.submit` | `ERR-WFL-001`, `ERR-WFL-008`, `ERR-WFA-010` |
| `GET /api/v1/workflow/configurations/{configuration_id}/history` | Histori. Query: `page`, `page_size` | `workflow.config.read` | `ERR-WFL-001` |

Aktor: Corporate Admin untuk seluruh endpoint; Corporate SysAdmin untuk endpoint `GET`.

### POST /api/v1/workflow/configurations
**Validasi:** `transaction_type` wajib; `currency` wajib, kode ISO 4217 yang didukung definition.
**Request:**
```json
{ "transaction_type": "DOMESTIC_TRANSFER", "currency": "IDR" }
```
**Response 200:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
    "version_id": "a1c9b7de-3b52-4a7e-8f55-0c7f0f6e2b01",
    "version_no": "1",
    "status": "DRAFT",
    "revision": "1"
  }
}
```

## 11.3 API Versi, Matrix, dan Penugasan (Corporate Portal)

Seluruh path di bawah berawalan `/api/v1/workflow/configurations/{configuration_id}`.

| Method dan URL | Deskripsi | Izin | Galat khusus |
|---|---|---|---|
| `GET /versions` | Daftar versi | `workflow.config.read` | `ERR-WFL-001` |
| `POST /versions` | Membuat draf. Body: `source_version_id` (opsional, default versi aktif) | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFL-003`, `ERR-WFL-006` |
| `GET /versions/{version_id}` | Isi lengkap versi | `workflow.config.read` | `ERR-WFL-001` |
| `PUT /versions/{version_id}/approval-matrix` | Mengganti seluruh matrix dan kebijakan draf | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFL-004`, `ERR-WFL-005`, `ERR-WFL-009` |
| `PUT /versions/{version_id}/assignments` | Mengganti seluruh penugasan draf | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFL-004`, `ERR-WFL-005` |
| `POST /versions/{version_id}/validate` | Memvalidasi tanpa mengubah data | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFA-011` |
| `POST /versions/{version_id}/discard` | Membuang draf. Body: `revision` | `workflow.config.manage` | `ERR-WFL-001`, `ERR-WFL-004`, `ERR-WFL-005` |
| `POST /versions/{version_id}/submit` | Mengajukan draf. Body: `revision`, `reason` | `workflow.config.submit` | `ERR-WFL-001`, `ERR-WFL-003..005`, `ERR-WFL-007`, `ERR-WFA-010`, `ERR-WFA-011` |
| `GET /versions/{version_id}/diff` | Perbandingan. Query: `against` (`version_id`) | `workflow.config.read` | `ERR-WFL-001` |

Matrix dan penugasan diganti utuh, bukan per baris, agar draf tidak tersimpan setengah jadi dan `revision` cukup satu. Isi yang belum lengkap tetap boleh disimpan; kelengkapan diperiksa saat validasi dan pengajuan.

### PUT …/versions/{version_id}/approval-matrix
**Validasi:** `rule_code` unik (maks. 16 karakter); nominal desimal maks. 2 angka di belakang koma; `max_amount` lebih besar dari `min_amount` atau `""` untuk tanpa batas; `quorum` bilangan bulat ≥ 1.
**Request:**
```json
{
  "revision": "1",
  "policy": { "allow_checker_as_signer": "true" },
  "rules": [
    {
      "rule_code": "R1",
      "min_amount": "0.00",
      "max_amount": "100000000.00",
      "stages": [
        { "sequence": "1", "role": "CHECKER", "quorum": "1" },
        { "sequence": "2", "role": "SIGNER", "quorum": "1" }
      ]
    },
    {
      "rule_code": "R2",
      "min_amount": "100000000.00",
      "max_amount": "",
      "stages": [
        { "sequence": "1", "role": "CHECKER", "quorum": "1" },
        { "sequence": "2", "role": "SIGNER", "quorum": "2" }
      ]
    }
  ]
}
```
**Response 200:** `data` berisi `version_id` dan `revision` terbaru.

### PUT …/versions/{version_id}/assignments
**Validasi:** `role` salah satu dari `MAKER`, `CHECKER`, `SIGNER`; `rule_codes` kosong berarti semua aturan dan wajib kosong untuk `MAKER`; `rule_codes` harus ada di matrix; tidak ada pasangan pengguna dan peran yang berulang.
**Request:**
```json
{
  "revision": "2",
  "assignments": [
    { "identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001", "role": "MAKER", "rule_codes": [] },
    { "identity_id": "5b1e0c1a-0002-4c1e-9a10-000000000002", "role": "CHECKER", "rule_codes": [] },
    { "identity_id": "5b1e0c1a-0003-4c1e-9a10-000000000003", "role": "SIGNER", "rule_codes": [] },
    { "identity_id": "5b1e0c1a-0004-4c1e-9a10-000000000004", "role": "SIGNER", "rule_codes": ["R2"] }
  ]
}
```
**Response 200:** `data` berisi `version_id` dan `revision` terbaru.

### POST …/versions/{version_id}/submit
**Validasi:** `reason` wajib, 1–500 karakter.
**Request:**
```json
{ "revision": "3", "reason": "Transfer di atas 100 juta wajib dua Signer" }
```
**Response 200:** `data` berisi `approval_id`, `status` (`PENDING`), `content_digest`, dan `expires_at`.
**Response 200 (galat validasi):**
```json
{
  "code": "ERR-WFL-007",
  "code_client": "07",
  "title": "Configuration Not Valid",
  "detail": "The workflow configuration does not meet the requirements.",
  "type": "https://workflow.bank.com/errors/ERR-WFL-007",
  "instance": "/api/v1/workflow/configurations/7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10/versions/a1c9b7de-3b52-4a7e-8f55-0c7f0f6e2b01/submit",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "data": {
    "violations": [
      {
        "code": "QUORUM_UNREACHABLE",
        "rule_code": "R2",
        "role": "SIGNER",
        "maker_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001"
      }
    ]
  }
}
```

## 11.4 API Pengajuan Perubahan (Corporate Portal)

| Method dan URL | Deskripsi | Aktor dan izin | Galat khusus |
|---|---|---|---|
| `GET /api/v1/workflow/approvals` | Daftar pengajuan. Query: `status`, `mine`, `actionable`, `page`, `page_size` | Admin, SysAdmin; `workflow.config.read` | — |
| `GET /api/v1/workflow/approvals/{approval_id}` | Isi, perbedaan, peringatan, dan digest | Admin, SysAdmin; `workflow.config.read` | `ERR-WFA-001` |
| `POST /api/v1/workflow/approvals/{approval_id}/approve` | Menyetujui dan langsung menerapkan | SysAdmin; `workflow.config.approve` | `ERR-WFA-001..006`, `ERR-WFA-009`, `ERR-WFA-011`, `ERR-WFL-007` |
| `POST /api/v1/workflow/approvals/{approval_id}/reject` | Menolak. Body: `reason` (1–500 karakter) | SysAdmin; `workflow.config.approve` | `ERR-WFA-001..003`, `ERR-WFA-005`, `ERR-WFA-009` |
| `POST /api/v1/workflow/approvals/{approval_id}/cancel` | Membatalkan | Pengaju; `workflow.config.submit` | `ERR-WFA-001`, `ERR-WFA-003` |

Keputusan ditempatkan di resource pengajuan, bukan di `/configurations/{id}/approve`, karena satu konfigurasi memiliki banyak pengajuan sepanjang waktu dan persetujuan harus menunjuk pengajuan yang dilihat signer.

### GET /api/v1/workflow/approvals/{approval_id}
**Response 200 (`data`):**
```json
{
  "approval_id": "c4e2a7b0-52d1-4f0c-8a77-3f1d2e9b6a20",
  "subject_type": "CONFIGURATION",
  "action": "ACTIVATE_VERSION",
  "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "base_version_id": "a1c9b7de-3b52-4a7e-8f55-0c7f0f6e2b01",
  "status": "PENDING",
  "reason": "Transfer di atas 100 juta wajib dua Signer",
  "submitted_by": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "submitted_at": "2026-12-25T03:00:00Z",
  "expires_at": "2027-01-01T03:00:00Z",
  "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f",
  "changes": [
    {
      "path": "rules.R2.stages.SIGNER.quorum",
      "change": "MODIFIED",
      "before": "1",
      "after": "2"
    }
  ],
  "warnings": [ { "code": "NO_SPARE_APPROVER", "rule_code": "R2", "role": "SIGNER" } ]
}
```

### POST /api/v1/workflow/approvals/{approval_id}/approve
**Request:**
```json
{ "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f" }
```
**Response 200 (`data`):**
```json
{
  "approval_id": "c4e2a7b0-52d1-4f0c-8a77-3f1d2e9b6a20",
  "status": "APPROVED",
  "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "version_status": "ACTIVE",
  "activated_at": "2026-12-25T04:10:00Z"
}
```

## 11.5 API Bank Administrator

Hanya menerima token ber-`aud` Bank Administration Portal.

| Method dan URL | Deskripsi | Izin | Galat khusus |
|---|---|---|---|
| `GET /api/v1/workflow/admin/definitions` | Daftar definition, termasuk yang tidak aktif | `workflow.definition.read` | — |
| `GET /api/v1/workflow/admin/definitions/{definition_id}/versions` | Versi definition | `workflow.definition.read` | `ERR-WFL-003` |
| `POST /api/v1/workflow/admin/definition-changes` | Mengajukan pembuatan, perubahan, atau penonaktifan | `workflow.definition.submit` | `ERR-WFL-003`, `ERR-WFL-007`, `ERR-WFA-010` |
| `GET /api/v1/workflow/admin/approvals` dan `/{approval_id}` | Daftar dan detail pengajuan definition. Query daftar: `status`, `mine`, `actionable`, `page`, `page_size` (maks. 100) | `workflow.definition.read` | `ERR-WFA-001` |
| `POST /api/v1/workflow/admin/approvals/{approval_id}/approve` | Menyetujui; body sama dengan §11.4 | `workflow.definition.approve` | `ERR-WFA-001..006`, `ERR-WFA-009` |
| `POST /api/v1/workflow/admin/approvals/{approval_id}/reject` | Menolak dengan alasan | `workflow.definition.approve` | `ERR-WFA-001..003`, `ERR-WFA-005`, `ERR-WFA-009` |
| `POST /api/v1/workflow/admin/approvals/{approval_id}/cancel` | Membatalkan oleh pengaju | `workflow.definition.submit` | `ERR-WFA-001`, `ERR-WFA-003` |

### POST /api/v1/workflow/admin/definition-changes
**Validasi:** `action` salah satu dari `CREATE`, `UPDATE`, `DEACTIVATE`; `definition` wajib untuk `CREATE` dan `UPDATE`; `transaction_type` tidak dapat diubah.
**Request:**
```json
{
  "action": "CREATE",
  "reason": "Peluncuran transfer domestik",
  "definition": {
    "transaction_type": "DOMESTIC_TRANSFER",
    "name": "Transfer Domestik",
    "description": "Persetujuan transfer antarbank domestik",
    "max_rules": "10",
    "supported_currencies": ["IDR"],
    "stages": [
      { "sequence": "1", "role": "CHECKER", "min_quorum": "1", "max_quorum": "5" },
      { "sequence": "2", "role": "SIGNER", "min_quorum": "1", "max_quorum": "5" }
    ]
  }
}
```
**Response 200:** `data` berisi `approval_id`, `status` (`PENDING`), `content_digest`, dan `expires_at`.

### GET /api/v1/workflow/admin/approvals
Hanya memuat pengajuan definition (`subject_type` `DEFINITION`). Pengajuan konfigurasi milik korporasi tidak pernah muncul di sini.

| Query | Arti |
|---|---|
| `status` | Salah satu status pengajuan |
| `mine` | `"true"`: diajukan oleh pemanggil |
| `actionable` | `"true"`: `PENDING`, belum kedaluwarsa, bukan diajukan pemanggil, dan pemanggil memegang `workflow.definition.approve` |

- Tanpa izin `workflow.definition.approve`, `actionable=true` menghasilkan daftar kosong, bukan galat.
- Urutan: `expires_at` terdekat bila `actionable=true`; selain itu `submitted_at` terbaru.

**Response 200 (`data`):**
```json
{
  "items": [
    {
      "approval_id": "d5f3b8c1-63e2-4a1d-9b88-4a2e3f0c7b31",
      "action": "ACTIVATE_VERSION",
      "definition_id": "8e1a7b63-7a1f-4c1c-8b64-2d3a8a7a2b21",
      "transaction_type": "DOMESTIC_TRANSFER",
      "status": "PENDING",
      "reason": "Menambah batas aturan",
      "submitted_by": "5b1e0c1a-0021-4c1e-9a10-000000000021",
      "submitted_at": "2027-01-02T03:00:00Z",
      "expires_at": "2027-01-09T03:00:00Z"
    }
  ],
  "page": "1",
  "page_size": "20",
  "total": "1"
}
```

### GET /api/v1/workflow/admin/approvals/{approval_id}
Berisi perbedaan terhadap versi aktif. `base_version_id` kosong untuk definition baru.

**Response 200 (`data`):**
```json
{
  "approval_id": "d5f3b8c1-63e2-4a1d-9b88-4a2e3f0c7b31",
  "subject_type": "DEFINITION",
  "action": "ACTIVATE_VERSION",
  "definition_id": "8e1a7b63-7a1f-4c1c-8b64-2d3a8a7a2b21",
  "version_id": "a7c9d2e3-8b75-4c20-9e3f-0d4b6f8c2a15",
  "base_version_id": "b2d0c8ef-4c63-4b8f-9a66-1d8a1a7f3c12",
  "transaction_type": "DOMESTIC_TRANSFER",
  "status": "PENDING",
  "reason": "Menambah batas aturan",
  "submitted_by": "5b1e0c1a-0021-4c1e-9a10-000000000021",
  "submitted_at": "2027-01-02T03:00:00Z",
  "expires_at": "2027-01-09T03:00:00Z",
  "content_digest": "sha256:7c1d4e9a2b5f8036c9e2d5a8b1f4e7c0a3d6b9e2f5c8a1d4b7e0c3f6a9d2b5e8",
  "changes": [
    { "path": "max_rules", "change": "MODIFIED", "before": "10", "after": "20" }
  ],
  "warnings": []
}
```

## 11.6 Kontrak gRPC Internal (`probopass.workflow.v1.InternalWorkflowService`)

Terpisah dari REST Corporate Portal dan hanya untuk Transaction Module.

| RPC | Request | Response | Galat |
|---|---|---|---|
| `GetActiveConfiguration` | `corporate_id`, `transaction_type`, `currency` | `WorkflowSnapshot` | `ERR-WFL-008` |
| `GetConfigurationVersion` | `version_id`, `corporate_id` | `WorkflowSnapshot` | `ERR-WFL-001` |

`corporate_id` pada RPC kedua wajib cocok dengan pemilik versi. Bila tidak, hasilnya sama dengan versi tidak ditemukan.

**Isi `WorkflowSnapshot` (digambarkan sebagai JSON):**
```json
{
  "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "version_no": 2,
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "transaction_type": "DOMESTIC_TRANSFER",
  "currency": "IDR",
  "activated_at": "2026-12-25T04:10:00Z",
  "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f",
  "policy": {
    "allow_checker_as_signer": true,
    "allow_maker_as_signer": false,
    "rejection_policy": "ANY_REJECT"
  },
  "maker_identity_ids": ["5b1e0c1a-0001-4c1e-9a10-000000000001"],
  "rules": [
    {
      "rule_code": "R1",
      "min_amount": "0.00",
      "max_amount": "100000000.00",
      "stages": [
        {
          "sequence": 1,
          "role": "CHECKER",
          "quorum": 1,
          "identity_ids": ["5b1e0c1a-0002-4c1e-9a10-000000000002"]
        },
        {
          "sequence": 2,
          "role": "SIGNER",
          "quorum": 1,
          "identity_ids": ["5b1e0c1a-0003-4c1e-9a10-000000000003"]
        }
      ]
    },
    {
      "rule_code": "R2",
      "min_amount": "100000000.00",
      "max_amount": "",
      "stages": [
        {
          "sequence": 1,
          "role": "CHECKER",
          "quorum": 1,
          "identity_ids": ["5b1e0c1a-0002-4c1e-9a10-000000000002"]
        },
        {
          "sequence": 2,
          "role": "SIGNER",
          "quorum": 2,
          "identity_ids": [
            "5b1e0c1a-0003-4c1e-9a10-000000000003",
            "5b1e0c1a-0004-4c1e-9a10-000000000004"
          ]
        }
      ]
    }
  ]
}
```

`allow_maker_as_signer` selalu `false` pada Fase 1. Nilainya tetap dikirim agar aturan BR-WFL-007 tertulis di kontrak, bukan hanya di dokumen. Snapshot tidak memuat status versi karena status dapat berubah.

---

# 12. Desain Basis Data

## 12.1 Prinsip Desain

- Basis data PostgreSQL khusus Workflow Service; modul lain tidak mengaksesnya.
- 3NF, UUID sebagai primary key, foreign key hanya antartabel Workflow.
- Tidak ada hard delete pada versi, pengajuan, dan histori.
- `revision` untuk optimistic locking draf; row lock pada konfigurasi dan pengajuan saat keputusan.
- Invarian yang dapat dinyatakan sebagai constraint ditegakkan di basis data sebagai lapisan kedua.

## 12.2 Kepemilikan Data

| Kandidat | Keputusan |
|---|---|
| Workflow Definition | `workflow_definitions`, `workflow_definition_versions`, `workflow_definition_stages` |
| Workflow Configuration dan Version | `workflow_configurations`, `workflow_configuration_versions` |
| Approval Matrix, Workflow Step | `approval_rules`, `approval_stages` |
| Approval Policy | Kolom di `workflow_configuration_versions`; belum perlu tabel |
| Workflow Assignment | `workflow_assignments` |
| Configuration Approval | `administrative_approvals` |
| Configuration History | `configuration_history` |
| Status pengguna yang ditugaskan | `assignee_statuses`, proyeksi minimum dari Identity |
| Outbox, Inbox, katalog respons | `outbox`, `processed_events`, `rc_feature`, `rc_general` sesuai §7.4 dan §9 Konvensi Platform |

## 12.3 Definisi Tabel

### workflow_definitions, workflow_definition_versions, workflow_definition_stages
**Tujuan:** batas workflow per tipe transaksi beserta versinya.
**Invarian yang didukung:** satu definition per tipe transaksi; satu versi aktif; satu pengajuan terbuka.

```sql
CREATE TABLE workflow_definitions (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_type  VARCHAR(64) NOT NULL UNIQUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE workflow_definition_versions (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    definition_id         UUID NOT NULL REFERENCES workflow_definitions(id),
    version_no            INT NOT NULL,
    status                VARCHAR(20) NOT NULL,   -- PENDING_APPROVAL / ACTIVE / SUPERSEDED / INACTIVE / REJECTED / WITHDRAWN
    name                  VARCHAR(128) NOT NULL,
    description           TEXT NOT NULL DEFAULT '',
    max_rules             INT NOT NULL CHECK (max_rules >= 1),
    supported_currencies  CHAR(3)[] NOT NULL CHECK (cardinality(supported_currencies) >= 1),
    content_digest        VARCHAR(80) NOT NULL,
    created_by            UUID NOT NULL,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    activated_at          TIMESTAMPTZ,
    UNIQUE (definition_id, version_no)
);
CREATE UNIQUE INDEX uq_definition_active ON workflow_definition_versions(definition_id) WHERE status = 'ACTIVE';
CREATE UNIQUE INDEX uq_definition_open ON workflow_definition_versions(definition_id) WHERE status = 'PENDING_APPROVAL';

CREATE TABLE workflow_definition_stages (
    definition_version_id  UUID NOT NULL REFERENCES workflow_definition_versions(id),
    sequence               INT NOT NULL CHECK (sequence >= 1),
    role                   VARCHAR(16) NOT NULL CHECK (role IN ('CHECKER', 'SIGNER')),
    min_quorum             INT NOT NULL CHECK (min_quorum >= 1),
    max_quorum             INT NOT NULL,
    PRIMARY KEY (definition_version_id, sequence),
    UNIQUE (definition_version_id, role),
    CHECK (max_quorum >= min_quorum)
);
```

### workflow_configurations
**Tujuan:** identitas konfigurasi milik satu korporasi. Baris ini dikunci saat versi diajukan, disetujui, atau dinonaktifkan.
**Invarian yang didukung:** unik per korporasi, tipe transaksi, dan mata uang.

```sql
CREATE TABLE workflow_configurations (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id     UUID NOT NULL,                              -- referensi ke konteks korporasi, bukan foreign key
    definition_id    UUID NOT NULL REFERENCES workflow_definitions(id),
    currency         CHAR(3) NOT NULL,
    last_version_no  INT NOT NULL DEFAULT 0,
    health           VARCHAR(16) NOT NULL DEFAULT 'HEALTHY',     -- HEALTHY / AT_RISK
    created_by       UUID NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (corporate_id, definition_id, currency)
);
```

### workflow_configuration_versions
**Tujuan:** satu revisi lengkap beserta status dan kebijakannya.
**Invarian yang didukung:** satu versi aktif, satu versi terbuka, digest wajib setelah diajukan.

```sql
CREATE TABLE workflow_configuration_versions (
    id                       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    configuration_id         UUID NOT NULL REFERENCES workflow_configurations(id),
    version_no               INT NOT NULL,
    status                   VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
                             -- DRAFT / PENDING_APPROVAL / ACTIVE / SUPERSEDED / INACTIVE / REJECTED / WITHDRAWN
    definition_version_id    UUID NOT NULL REFERENCES workflow_definition_versions(id),
    source_version_id        UUID REFERENCES workflow_configuration_versions(id),
    allow_checker_as_signer  BOOLEAN NOT NULL DEFAULT TRUE,
    revision                 INT NOT NULL DEFAULT 1,
    content_digest           VARCHAR(80),
    created_by               UUID NOT NULL,
    created_at               TIMESTAMPTZ NOT NULL DEFAULT now(),
    submitted_at             TIMESTAMPTZ,
    activated_at             TIMESTAMPTZ,
    closed_at                TIMESTAMPTZ,
    UNIQUE (configuration_id, version_no),
    CHECK (status IN ('DRAFT', 'WITHDRAWN') OR content_digest IS NOT NULL),
    CHECK (status NOT IN ('ACTIVE', 'SUPERSEDED', 'INACTIVE') OR activated_at IS NOT NULL)
);
CREATE UNIQUE INDEX uq_version_active ON workflow_configuration_versions(configuration_id) WHERE status = 'ACTIVE';
CREATE UNIQUE INDEX uq_version_open ON workflow_configuration_versions(configuration_id)
    WHERE status IN ('DRAFT', 'PENDING_APPROVAL');
```

### approval_rules, approval_stages
**Tujuan:** approval matrix.
**Invarian yang didukung:** kode aturan unik per versi, rentang sah, satu tahap per peran. Celah dan tumpang tindih diperiksa di domain karena draf boleh belum lengkap.

```sql
CREATE TABLE approval_rules (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id  UUID NOT NULL REFERENCES workflow_configuration_versions(id),
    rule_code   VARCHAR(16) NOT NULL,
    min_amount  NUMERIC(20,2) NOT NULL CHECK (min_amount >= 0),   -- eksklusif
    max_amount  NUMERIC(20,2),                                    -- inklusif; NULL = tanpa batas
    UNIQUE (version_id, rule_code),
    UNIQUE (version_id, id),
    CHECK (max_amount IS NULL OR max_amount > min_amount)
);

CREATE TABLE approval_stages (
    rule_id   UUID NOT NULL REFERENCES approval_rules(id),
    sequence  INT NOT NULL CHECK (sequence >= 1),
    role      VARCHAR(16) NOT NULL CHECK (role IN ('CHECKER', 'SIGNER')),
    quorum    INT NOT NULL CHECK (quorum >= 1),
    PRIMARY KEY (rule_id, sequence),
    UNIQUE (rule_id, role)
);
```

### workflow_assignments
**Tujuan:** penugasan pengguna. `rule_id` kosong berarti semua aturan.
**Invarian yang didukung:** tidak ada penugasan ganda; Maker selalu untuk semua aturan; aturan berasal dari versi yang sama.

```sql
CREATE TABLE workflow_assignments (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id   UUID NOT NULL REFERENCES workflow_configuration_versions(id),
    identity_id  UUID NOT NULL,                                   -- referensi ke Identity, bukan foreign key
    role         VARCHAR(16) NOT NULL CHECK (role IN ('MAKER', 'CHECKER', 'SIGNER')),
    rule_id      UUID,
    FOREIGN KEY (version_id, rule_id) REFERENCES approval_rules(version_id, id),
    UNIQUE NULLS NOT DISTINCT (version_id, identity_id, role, rule_id),
    CHECK (role <> 'MAKER' OR rule_id IS NULL)
);
CREATE INDEX idx_assignments_identity ON workflow_assignments(identity_id);
```

### administrative_approvals
**Tujuan:** pengajuan dan keputusan dual control administratif untuk korporasi dan bank.
**Invarian yang didukung:** pengaju berbeda dari pemutus; satu pengajuan `PENDING` per subjek; penolakan memiliki alasan.

```sql
CREATE TABLE administrative_approvals (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_type              VARCHAR(16) NOT NULL,      -- CONFIGURATION / DEFINITION
    action                    VARCHAR(24) NOT NULL,      -- ACTIVATE_VERSION / DEACTIVATE
    corporate_id              UUID,                      -- NULL untuk DEFINITION
    configuration_id          UUID REFERENCES workflow_configurations(id),
    configuration_version_id  UUID REFERENCES workflow_configuration_versions(id),
    definition_id             UUID REFERENCES workflow_definitions(id),
    definition_version_id     UUID REFERENCES workflow_definition_versions(id),
    base_version_id           UUID,                      -- versi aktif saat diajukan; NULL bila belum ada
    content_digest            VARCHAR(80) NOT NULL,
    reason                    VARCHAR(500) NOT NULL,
    status                    VARCHAR(16) NOT NULL DEFAULT 'PENDING',
                              -- PENDING / APPROVED / REJECTED / CANCELLED / EXPIRED / STALE
    submitted_by              UUID NOT NULL,
    submitted_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at                TIMESTAMPTZ NOT NULL,
    decided_by                UUID,
    decided_at                TIMESTAMPTZ,
    decision_reason           VARCHAR(500),
    CHECK (
        (subject_type = 'CONFIGURATION' AND corporate_id IS NOT NULL
            AND configuration_id IS NOT NULL AND configuration_version_id IS NOT NULL
            AND definition_id IS NULL AND definition_version_id IS NULL)
        OR
        (subject_type = 'DEFINITION' AND corporate_id IS NULL
            AND definition_id IS NOT NULL AND definition_version_id IS NOT NULL
            AND configuration_id IS NULL AND configuration_version_id IS NULL)
    ),
    CHECK (status NOT IN ('APPROVED', 'REJECTED')
           OR (decided_by IS NOT NULL AND decided_by <> submitted_by)),
    CHECK (status <> 'REJECTED' OR decision_reason IS NOT NULL)
);
CREATE UNIQUE INDEX uq_approval_pending_configuration ON administrative_approvals(configuration_id)
    WHERE status = 'PENDING' AND configuration_id IS NOT NULL;
CREATE UNIQUE INDEX uq_approval_pending_definition ON administrative_approvals(definition_id)
    WHERE status = 'PENDING' AND definition_id IS NOT NULL;
CREATE INDEX idx_approval_corporate ON administrative_approvals(corporate_id, status, submitted_at DESC);
CREATE INDEX idx_approval_expiry ON administrative_approvals(expires_at) WHERE status = 'PENDING';
```

### configuration_history
**Tujuan:** jejak append-only, juga sumber daftar penyunting untuk BR-WFL-004.
**Invarian yang didukung:** `UPDATE` dan `DELETE` ditolak lewat hak akses basis data.

```sql
CREATE TABLE configuration_history (
    id                BIGSERIAL PRIMARY KEY,
    configuration_id  UUID NOT NULL REFERENCES workflow_configurations(id),
    version_id        UUID REFERENCES workflow_configuration_versions(id),
    approval_id       UUID REFERENCES administrative_approvals(id),
    action            VARCHAR(32) NOT NULL,
    actor_id          UUID,                              -- NULL untuk sistem
    summary           JSONB NOT NULL DEFAULT '{}',
    occurred_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_history_configuration ON configuration_history(configuration_id, id DESC);
CREATE INDEX idx_history_version ON configuration_history(version_id);
```

Histori definition tidak memerlukan tabel sendiri: definition tidak memiliki draf, sehingga versi dan pengajuannya sudah memuat seluruh jejak.

### assignee_statuses
**Tujuan:** status terakhir pengguna yang pernah ditugaskan, untuk menghitung quorum versi aktif. Bukan salinan data identitas.

```sql
CREATE TABLE assignee_statuses (
    identity_id  UUID PRIMARY KEY,
    eligible     BOOLEAN NOT NULL,
    source_at    TIMESTAMPTZ NOT NULL,                   -- occurred_at event terakhir atau waktu validasi
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## 12.4 Ringkasan Entity-Relationship

```mermaid
erDiagram
    workflow_definitions ||--o{ workflow_definition_versions : memiliki
    workflow_definition_versions ||--|{ workflow_definition_stages : memiliki
    workflow_definitions ||--o{ workflow_configurations : membatasi
    workflow_configurations ||--|{ workflow_configuration_versions : memiliki
    workflow_configuration_versions ||--o{ approval_rules : memiliki
    approval_rules ||--o{ approval_stages : memiliki
    workflow_configuration_versions ||--o{ workflow_assignments : memiliki
    approval_rules |o--o{ workflow_assignments : membatasi
    workflow_configurations ||--o{ administrative_approvals : diajukan
    workflow_definitions ||--o{ administrative_approvals : diajukan
    workflow_configurations ||--o{ configuration_history : mencatat
```

## 12.5 Cross-Service Reference

| Referensi | Pemilik | Cara validasi |
|---|---|---|
| `corporate_id` | Konteks korporasi | Diambil dari konteks token yang sudah divalidasi gateway; tidak pernah dari input pengguna |
| `identity_id` | Identity Module | `ValidateIdentities` saat validasi, pengajuan, dan persetujuan; status selanjutnya dari event |
| `account_id` | Account Module | Tidak disimpan pada Fase 1; bila F-001 diadopsi, divalidasi lewat gRPC saat pengajuan dan persetujuan |
| `transaction_type` | Kode disepakati dengan Transaction Module | Harus cocok dengan definition; sumber resmi daftar kode masih OQ-08. `feature_code` tidak dipakai |

Tidak satu pun referensi tersebut menjadi foreign key lintas basis data.

## 12.6 Versioning dan Snapshot

- Versi yang pernah diajukan disimpan selamanya sampai kebijakan retensi diputuskan (OQ-07).
- Trigger menolak perubahan isi (`approval_rules`, `approval_stages`, `workflow_assignments`, dan kolom isi versi) bila versi bukan `DRAFT`.
- Snapshot dibentuk dari tabel relasional saat dibaca. Tidak ada salinan JSON kedua yang dapat berbeda isi; `content_digest` membuktikan hasilnya sama dengan yang disetujui.
- Setiap versi terhubung ke pengajuan yang mengaktifkannya lewat `administrative_approvals.configuration_version_id`.
- Transaction Module menyimpan `version_id`, `content_digest`, dan `rule_code`, bukan nomor versi, karena nomor versi hanya unik di dalam satu konfigurasi.

---

# 13. Domain Event

Envelope mengikuti §9.5 Konvensi Platform dengan prefiks `workflow.`, `source_service` `workflow-module`, dan `event_version` `1.0`. Event ditulis ke outbox dalam transaksi yang sama dengan perubahan state (§9.1 Konvensi Platform); tanpa itu, versi dapat aktif tanpa Transaction Module mengetahuinya. Kafka record key adalah `configuration_id` atau `definition_id`, sehingga event satu konfigurasi selalu berurutan.

**Idempotensi:** pengiriman bersifat at-least-once. Konsumen menyaring `event_id` lewat inbox (§9.4 Konvensi Platform).

## 13.1 Integration Event dan Event Internal

| Event | Jenis | Konsumen |
|---|---|---|
| `WorkflowChangeSubmitted` | Integration | Notification, Audit |
| `WorkflowChangeApproved`, `WorkflowChangeRejected`, `WorkflowChangeCancelled`, `WorkflowChangeExpired`, `WorkflowChangeStale` | Integration | Notification, Audit |
| `WorkflowConfigurationActivated` | Integration | Transaction, Audit |
| `WorkflowConfigurationDeactivated` | Integration | Transaction, Audit |
| `WorkflowDefinitionActivated`, `WorkflowDefinitionDeactivated` | Integration | Audit |
| `WorkflowConfigurationHealthChanged` | Integration | Notification, Audit |
| `WorkflowConfigurationCreated`, `DraftVersionCreated`, `ApprovalMatrixChanged`, `WorkflowAssignmentChanged`, `DraftDiscarded` | Internal | Histori Workflow |

Penyuntingan draf tidak dipublikasikan karena belum memengaruhi siapa pun. `WorkflowConfigurationSubmitted`, `…Approved`, dan `…Rejected` pada usulan awal digabung menjadi keluarga `WorkflowChange*` agar konfigurasi dan definition memakai satu kontrak.

## 13.2 WorkflowChangeSubmitted
**Makna Bisnis:** perubahan diajukan dan menunggu keputusan; belum berlaku.
**Pemicu:** `SubmitVersion`, `SubmitDeactivation`, `SubmitDefinitionChange`
**Produsen:** AdministrativeApproval

```json
{
  "approval_id": "c4e2a7b0-52d1-4f0c-8a77-3f1d2e9b6a20",
  "subject_type": "CONFIGURATION",
  "action": "ACTIVATE_VERSION",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "subject_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "subject_version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "transaction_type": "DOMESTIC_TRANSFER",
  "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f",
  "submitted_by": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "reason": "Transfer di atas 100 juta wajib dua Signer",
  "expires_at": "2027-01-01T03:00:00Z"
}
```

## 13.3 WorkflowChangeApproved / Rejected / Cancelled / Expired / Stale
**Makna Bisnis:** hasil akhir pengajuan. Hanya `Approved` yang disertai perubahan pada subjek.
**Pemicu:** keputusan signer administratif, pembatalan, scheduler, atau pemeriksaan ulang saat persetujuan
**Produsen:** AdministrativeApproval

```json
{
  "approval_id": "c4e2a7b0-52d1-4f0c-8a77-3f1d2e9b6a20",
  "subject_type": "CONFIGURATION",
  "action": "ACTIVATE_VERSION",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "subject_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "subject_version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "submitted_by": "5b1e0c1a-0010-4c1e-9a10-000000000010",
  "decided_by": "5b1e0c1a-0020-4c1e-9a10-000000000020",
  "decision_reason": ""
}
```

`decided_by` kosong untuk `Expired` dan `Stale`.

## 13.4 WorkflowConfigurationActivated
**Makna Bisnis:** versi baru berlaku untuk transaksi yang dibuat setelahnya.
**Pemicu:** persetujuan aktivasi
**Produsen:** WorkflowConfiguration

```json
{
  "configuration_id": "7d0f6a52-6f0e-4f0b-9a53-1c2f7f6f1a10",
  "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
  "transaction_type": "DOMESTIC_TRANSFER",
  "currency": "IDR",
  "version_id": "f0b8c1d2-7a64-4b1f-8d2e-9c3a5e7b1f04",
  "version_no": 2,
  "previous_version_id": "a1c9b7de-3b52-4a7e-8f55-0c7f0f6e2b01",
  "content_digest": "sha256:4f8a1c0e7b2d9f6a3c5e8b1d4a7f0c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0f",
  "activated_at": "2026-12-25T04:10:00Z"
}
```

Event tidak memuat matrix. Konsumen mengambilnya lewat `GetConfigurationVersion`, sehingga hanya ada satu bentuk kontrak snapshot.

## 13.5 WorkflowConfigurationDeactivated
**Makna Bisnis:** tidak ada transaksi baru yang boleh dibuat untuk kombinasi ini.
**Pemicu:** persetujuan penonaktifan
**Produsen:** WorkflowConfiguration
**Payload:** `configuration_id`, `corporate_id`, `transaction_type`, `currency`, `version_id`, `deactivated_at`.

## 13.6 WorkflowDefinitionActivated / WorkflowDefinitionDeactivated
**Makna Bisnis:** batas workflow untuk satu tipe transaksi berubah atau ditarik.
**Pemicu:** persetujuan perubahan definition
**Produsen:** WorkflowDefinition
**Payload:** `definition_id`, `definition_version_id`, `transaction_type`, `version_no`, `occurred_at`.

## 13.7 WorkflowConfigurationHealthChanged
**Makna Bisnis:** quorum versi aktif tidak lagi dapat dicapai, atau sudah pulih.
**Pemicu:** perubahan status pengguna yang ditugaskan, atau aktivasi versi baru
**Produsen:** WorkflowConfiguration
**Payload:** `configuration_id`, `corporate_id`, `version_id`, `health` (`AT_RISK`/`HEALTHY`), `affected_rule_codes`. Hanya terbit saat nilai `health` berubah.

## 13.8 Event yang Dikonsumsi Workflow

| Event | Produsen | Tindakan Workflow |
|---|---|---|
| `identity.IdentitySuspended` | Identity | Tandai pengguna tidak memenuhi syarat; hitung ulang quorum |
| `identity.IdentityDeactivated` | Identity | Sama seperti di atas |
| `identity.IdentityReactivated` | Identity | Tandai pengguna memenuhi syarat; hitung ulang quorum |

Event dengan `occurred_at` lebih lama dari `source_at` diabaikan. Penutupan korporasi tidak ditangani khusus: seluruh identitasnya dinonaktifkan Identity, sehingga tidak ada pengguna yang dapat bertransaksi [A].

---

# 14. State Machine

## 14.1 Siklus Hidup Versi Konfigurasi

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Admin membuat draf
    DRAFT --> DRAFT : Admin menyunting
    DRAFT --> WITHDRAWN : Admin membuang draf
    DRAFT --> PENDING_APPROVAL : Admin mengajukan dan validasi lolos
    PENDING_APPROVAL --> ACTIVE : SysAdmin menyetujui
    PENDING_APPROVAL --> REJECTED : SysAdmin menolak
    PENDING_APPROVAL --> WITHDRAWN : Dibatalkan, kedaluwarsa, atau usang
    ACTIVE --> SUPERSEDED : Versi baru disetujui
    ACTIVE --> INACTIVE : Penonaktifan disetujui
    REJECTED --> [*]
    WITHDRAWN --> [*]
    SUPERSEDED --> [*]
    INACTIVE --> [*]
```

| Transisi | Pelaku | Kondisi |
|---|---|---|
| → `DRAFT` | Corporate Admin | Tidak ada versi terbuka; definition aktif |
| `DRAFT` → `PENDING_APPROVAL` | Corporate Admin | Validasi lolos; tidak ada pengajuan lain |
| `DRAFT` → `WITHDRAWN` | Corporate Admin | — |
| `PENDING_APPROVAL` → `ACTIVE` | Corporate SysAdmin | FR-APV-004 terpenuhi |
| `PENDING_APPROVAL` → `REJECTED` | Corporate SysAdmin | Alasan diisi |
| `PENDING_APPROVAL` → `WITHDRAWN` | Pengaju atau sistem | Batal, kedaluwarsa, atau usang |
| `ACTIVE` → `SUPERSEDED` | Sistem | Dalam transaksi aktivasi versi baru |
| `ACTIVE` → `INACTIVE` | Corporate SysAdmin | Penonaktifan disetujui |

**`APPROVED` tidak menjadi status versi.** Persetujuan langsung mengaktifkan versi, sehingga status itu tidak akan pernah terlihat. `APPROVED` tetap ada pada siklus pengajuan. Bila aktivasi terjadwal diadopsi (F-005), status ini dapat ditambahkan.

**Status akhir tidak dapat dibuka kembali.** Melanjutkan dari versi mana pun selalu menghasilkan draf baru.

## 14.2 Siklus Hidup Pengajuan (AdministrativeApproval)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Maker administratif mengajukan
    PENDING --> APPROVED : Signer administratif menyetujui
    PENDING --> REJECTED : Signer administratif menolak dengan alasan
    PENDING --> CANCELLED : Pengaju membatalkan
    PENDING --> EXPIRED : Melewati 7 hari
    PENDING --> STALE : Definition atau versi aktif berubah
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
    STALE --> [*]
```

Siklus ini terpisah dari versi karena penonaktifan juga memerlukan pengajuan tanpa membuat versi baru. Pengajuan penonaktifan yang ditolak, dibatalkan, atau kedaluwarsa tidak mengubah versi aktif.

## 14.3 Siklus Hidup Versi Definition

Sama dengan §14.1 tanpa `DRAFT`: usulan langsung dimulai dari `PENDING_APPROVAL`. Maker dan signer administratifnya adalah dua Bank Administrator yang berbeda.

Workflow Module tidak memiliki state machine transaksi.

---

# 15. Sequence Diagram

Kong dan BFF dihilangkan dari sebagian diagram agar ringkas; seluruh panggilan portal tetap melewatinya.

## 15.1 Membuat Konfigurasi

```mermaid
sequenceDiagram
    actor CA as Corporate Admin
    participant BFF as Corporate Portal BFF
    participant GW as Kong
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant DB as Workflow DB

    CA->>BFF: Pilih tipe transaksi dan mata uang
    BFF->>GW: POST /workflow/configurations
    GW->>WF: Teruskan dengan X-Authenticated-User
    WF->>AZ: CheckPermission(workflow.config.manage)
    AZ-->>WF: ALLOW
    WF->>DB: Baca definition aktif
    alt definition tidak aktif
        WF-->>BFF: ERR-WFL-003
    else kombinasi sudah ada
        WF-->>BFF: ERR-WFL-002
    else valid
        WF->>DB: Simpan konfigurasi, versi 1 DRAFT, dan histori
        WF-->>BFF: configuration_id, version_id, revision
    end
    BFF-->>CA: Tampilkan hasil
```

## 15.2 Mengubah Approval Matrix

```mermaid
sequenceDiagram
    actor CA as Corporate Admin
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant ID as Identity Module
    participant DB as Workflow DB

    CA->>WF: POST /versions (salin versi aktif)
    WF->>AZ: CheckPermission(workflow.config.manage)
    AZ-->>WF: ALLOW
    WF->>DB: Simpan draf versi 2
    WF-->>CA: version_id, revision 1
    CA->>WF: PUT /approval-matrix (revision 1)
    WF->>AZ: CheckPermission(workflow.config.manage)
    AZ-->>WF: ALLOW
    WF->>DB: Ganti matrix bila revision masih 1
    alt revision berbeda
        WF-->>CA: ERR-WFL-005
    else berhasil
        WF-->>CA: revision 2
    end
    CA->>WF: POST /validate
    WF->>AZ: CheckPermission(workflow.config.manage)
    AZ-->>WF: ALLOW
    WF->>ID: ValidateIdentities(daftar identity_id)
    ID-->>WF: Tipe, korporasi, dan status
    WF->>AZ: CheckPermissions(peran transaksi)
    AZ-->>WF: Hasil per pengguna
    WF-->>CA: violations dan warnings
```

## 15.3 Mengajukan Konfigurasi

```mermaid
sequenceDiagram
    actor CA as Corporate Admin
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant ID as Identity Module
    participant DB as Workflow DB
    participant KF as Kafka
    participant NF as Notification Module

    CA->>WF: POST /versions/{id}/submit (revision, reason)
    WF->>AZ: CheckPermission(workflow.config.submit)
    AZ-->>WF: ALLOW
    WF->>ID: ValidateIdentities(daftar identity_id)
    ID-->>WF: Tipe, korporasi, dan status
    WF->>WF: Validasi matrix, peran, dan quorum
    alt ada pelanggaran
        WF-->>CA: ERR-WFL-007 dengan violations
    else valid
        WF->>DB: BEGIN, kunci konfigurasi
        WF->>DB: Versi PENDING_APPROVAL, simpan digest
        WF->>DB: Pengajuan PENDING, histori, outbox
        WF->>DB: COMMIT
        WF-->>CA: approval_id, content_digest
        DB-->>KF: Relay WorkflowChangeSubmitted
        KF-->>NF: Beri tahu Corporate SysAdmin
    end
```

## 15.4 Menyetujui Konfigurasi

```mermaid
sequenceDiagram
    actor SA as Corporate SysAdmin
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant ID as Identity Module
    participant DB as Workflow DB

    SA->>WF: GET /approvals/{id}
    WF->>AZ: CheckPermission(workflow.config.read)
    AZ-->>WF: ALLOW
    WF-->>SA: Isi, perbedaan, peringatan, digest
    SA->>WF: POST /approvals/{id}/approve (digest, AAL2)
    WF->>AZ: CheckPermission(workflow.config.approve) tanpa cache
    AZ-->>WF: ALLOW
    WF->>ID: ValidateIdentities(daftar identity_id)
    ID-->>WF: Tipe, korporasi, dan status
    WF->>DB: BEGIN, kunci konfigurasi dan pengajuan
    alt pengaju atau penyunting
        WF->>DB: ROLLBACK
        WF-->>SA: ERR-WFA-002
    else digest berbeda
        WF->>DB: ROLLBACK
        WF-->>SA: ERR-WFA-004
    else definition atau versi aktif berubah
        WF->>DB: Pengajuan STALE, versi WITHDRAWN, COMMIT
        WF-->>SA: ERR-WFA-006
    else sah
        WF->>DB: Terapkan aktivasi (15.6)
        WF-->>SA: APPROVED, versi ACTIVE
    end
```

## 15.5 Menolak Konfigurasi

```mermaid
sequenceDiagram
    actor SA as Corporate SysAdmin
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant DB as Workflow DB
    participant KF as Kafka
    participant NF as Notification Module

    SA->>WF: POST /approvals/{id}/reject (reason, AAL2)
    WF->>AZ: CheckPermission(workflow.config.approve) tanpa cache
    AZ-->>WF: ALLOW
    WF->>DB: BEGIN, kunci konfigurasi dan pengajuan
    alt pengaju sendiri
        WF->>DB: ROLLBACK
        WF-->>SA: ERR-WFA-002
    else sah
        WF->>DB: Pengajuan REJECTED, versi REJECTED
        WF->>DB: Histori, outbox, COMMIT
        WF-->>SA: REJECTED
        DB-->>KF: Relay WorkflowChangeRejected
        KF-->>NF: Beri tahu pengaju beserta alasan
    end
```

## 15.6 Aktivasi Konfigurasi

```mermaid
sequenceDiagram
    participant UC as Use Case Persetujuan
    participant DB as Workflow DB
    participant RL as Outbox Relay
    participant KF as Kafka
    participant TX as Transaction Module

    Note over UC,DB: Satu transaksi basis data
    UC->>DB: Versi lama ACTIVE menjadi SUPERSEDED
    UC->>DB: Versi baru PENDING_APPROVAL menjadi ACTIVE
    UC->>DB: Pengajuan menjadi APPROVED
    UC->>DB: Tulis histori
    UC->>DB: Outbox WorkflowChangeApproved dan WorkflowConfigurationActivated
    UC->>DB: COMMIT
    RL->>DB: Baca outbox yang belum terkirim
    RL->>KF: Publikasikan event
    KF-->>TX: WorkflowConfigurationActivated
    TX->>TX: Hapus cache penunjuk versi aktif
```

## 15.7 Transaction Module Mengambil Konfigurasi

```mermaid
sequenceDiagram
    actor MK as Maker
    participant TX as Transaction Module
    participant WF as Workflow Service
    participant DB as Workflow DB

    MK->>TX: Buat transaksi
    TX->>WF: GetActiveConfiguration(korporasi, tipe, mata uang)
    WF->>DB: Baca versi ACTIVE
    alt tidak ada versi aktif
        WF-->>TX: ERR-WFL-008
        TX-->>MK: Transaksi tidak dapat dibuat
    else ada
        WF-->>TX: WorkflowSnapshot
        TX->>TX: Pastikan pemanggil terdaftar sebagai Maker
        TX->>TX: Pilih aturan sesuai nominal
        TX->>TX: Simpan version_id, content_digest, rule_code
        TX-->>MK: Transaksi dibuat
    end
```

## 15.8 Versi Baru dan Transaksi Berjalan

```mermaid
sequenceDiagram
    participant T1 as Transaksi Lama
    participant TX as Transaction Module
    participant WF as Workflow Service
    actor SA as Corporate SysAdmin
    participant T2 as Transaksi Baru

    T1->>TX: Dibuat saat versi 3 aktif
    TX->>WF: GetActiveConfiguration
    WF-->>TX: Snapshot versi 3
    Note over T1,TX: Terikat pada versi 3
    SA->>WF: Setujui versi 4
    WF->>WF: Versi 4 ACTIVE, versi 3 SUPERSEDED
    WF-->>TX: Event WorkflowConfigurationActivated
    T1->>TX: Persetujuan Signer
    TX->>WF: GetConfigurationVersion(versi 3) bila tidak ada di cache
    WF-->>TX: Snapshot versi 3 dengan digest yang sama
    TX-->>T1: Dievaluasi dengan aturan versi 3
    T2->>TX: Dibuat setelah aktivasi
    TX->>WF: GetActiveConfiguration
    WF-->>TX: Snapshot versi 4
    TX-->>T2: Terikat pada versi 4
```

## 15.9 Perubahan Definition oleh Bank

```mermaid
sequenceDiagram
    actor BM as Bank Administrator (maker)
    actor BS as Bank Administrator (signer)
    participant WF as Workflow Service
    participant AZ as Authority Module
    participant DB as Workflow DB

    BM->>WF: POST /admin/definition-changes
    WF->>AZ: CheckPermission(workflow.definition.submit)
    AZ-->>WF: ALLOW
    WF->>DB: Versi definition PENDING_APPROVAL dan pengajuan
    WF-->>BM: approval_id
    BS->>WF: POST /admin/approvals/{id}/approve (digest, AAL2)
    WF->>AZ: CheckPermission(workflow.definition.approve) tanpa cache
    AZ-->>WF: ALLOW
    WF->>DB: Pastikan signer berbeda dari maker
    WF->>DB: Versi definition ACTIVE, versi lama SUPERSEDED, outbox
    WF-->>BS: APPROVED
```

---

# 16. Desain Keamanan

## 16.1 Model Ancaman

| Ancaman | Contoh | Kontrol Utama |
|---|---|---|
| Admin melonggarkan kontrol sendirian | Menurunkan quorum menjadi 1 lalu menyetujuinya | BR-WFL-001; dijaga lagi oleh constraint `decided_by <> submitted_by` |
| Penyunting memakai rekan sebagai pengaju | A menyusun, B mengajukan, A menyetujui | BR-WFL-004 |
| Isi berubah setelah dilihat signer | Draf diganti sebelum persetujuan | Isi dibekukan saat diajukan; digest wajib cocok |
| Hak yang dicabut masih dipakai | SysAdmin yang diberhentikan memakai token lama | Pemeriksaan Authority tanpa cache |
| Akses lintas korporasi | Menebak `configuration_id` korporasi lain | Setiap query dibatasi `corporate_id` dari token |
| Akun SysAdmin diambil alih | Penyerang memegang kata sandi | AAL2 pada keputusan; pengajuan tetap membutuhkan orang lain |
| Versi lama diubah langsung di basis data | Skrip manual | Trigger imutabilitas dan `content_digest` yang disimpan transaksi |
| Kolusi admin dan SysAdmin | Keduanya setuju melemahkan aturan | Batas minimum definition; notifikasi dan audit (R-01) |

## 16.2 Isolasi Korporasi

- `corporate_id` diambil dari `X-Authenticated-User`. Nilai pada body atau query portal diabaikan.
- Data korporasi lain diperlakukan sebagai tidak ditemukan, agar keberadaannya tidak terungkap.
- Pengguna yang ditugaskan divalidasi berada di korporasi yang sama.
- RPC internal mewajibkan `corporate_id` dan memeriksa kecocokannya.

## 16.3 Autentikasi dan Otorisasi

| Tanggung jawab | Pemilik |
|---|---|
| Membuktikan identitas, MFA, dan token | Authentication Module |
| Meneruskan konteks pemanggil | Kong (§6 Konvensi Platform) |
| Menetapkan siapa memiliki izin | Authority Module |
| Menegakkan izin, dual control, dan invarian | Workflow Service |

Workflow tidak membuat mekanisme autentikasi dan tidak menyimpan permission. `roles` di token tidak menjadi dasar keputusan karena dapat tertinggal dari Authority. Endpoint `/admin/*` hanya menerima token Bank Administration Portal, sedangkan endpoint korporasi hanya menerima token yang memiliki `corporate_id`.

## 16.4 Separation of Duties

- **Administratif:** pengaju dan penyunting tidak dapat menyetujui. Satu orang tidak dapat memegang izin Corporate Admin dan SysAdmin sekaligus (BR-AZ-017 PRD Authority); pemeriksaan di sini tetap dilakukan sebagai lapisan kedua.
- **Transaksional:** Maker tidak menjadi Checker; Maker tidak menjadi Signer pada transaksi yang sama.
- **Antara keduanya:** `CORPORATE_ADMIN` tidak dapat diberi peran transaksional, sehingga pengatur aturan tidak pernah menjadi pelaku transaksi.

Korporasi memerlukan sedikitnya satu Corporate Admin dan satu Corporate SysAdmin yang berbeda orang. Bila tidak, tidak ada perubahan yang dapat disetujui; penanganannya masih OQ-09.

## 16.5 Integritas Versi

- `content_digest` adalah SHA-256 atas JSON kanonis (RFC 8785) yang memuat ID konfigurasi, ID versi, ID versi definition, kebijakan, aturan, tahap, dan penugasan yang diurutkan. Untuk penonaktifan, digest dihitung atas aksi, ID konfigurasi, dan ID versi aktif.
- Signer administratif mengirim digest yang dilihatnya; ketidakcocokan menggagalkan persetujuan.
- Transaction Module dapat membandingkan digest tersimpan dengan snapshot yang diambil kembali.
- Digest mendeteksi perubahan, tetapi bukan tanda tangan digital: pihak yang menguasai basis data dapat mengganti isi dan digest sekaligus. Salinan digest di transaksi dan Audit membuat perubahan itu terdeteksi.

## 16.6 Idempotensi dan Konkurensi

Keputusan memakai row lock dan perubahan status bersyarat dari `PENDING`, sehingga dua keputusan tidak dapat sama-sama berhasil. Pengiriman ulang ditangani FR-APV-008. Penyuntingan draf memakai `revision`.

## 16.7 Validasi Input dan Auditabilitas

Bentuk input divalidasi di delivery; aturan bisnis di domain (§2.3 Konvensi Platform). Validasi di portal hanya untuk kenyamanan. Setiap percobaan yang ditolak karena izin, self-approval, atau digest dicatat di log keamanan dengan pelaku dan subjek. Workflow hanya menyimpan `identity_id`, tanpa nama atau kontak pengguna.

---

# 17. Kebutuhan Non-Fungsional

Seluruh angka di bagian ini adalah **target usulan [P]**, bukan SLA. Angka final memerlukan volume transaksi dan jumlah korporasi yang belum tersedia (OQ-10). Aspek operasional mengikuti Konvensi Platform.

| Aspek | Kebutuhan | Target usulan |
|---|---|---|
| Ketersediaan | RPC untuk Transaction Module berada di jalur pembuatan transaksi | 99,95% per bulan |
| Kinerja | `GetActiveConfiguration` dan `GetConfigurationVersion` | p99 < 50 ms |
| Kinerja | Baca REST | p99 < 300 ms |
| Kinerja | Pengajuan dan persetujuan, termasuk panggilan Authority dan Identity | p99 < 1 detik |
| Skalabilitas | Service stateless; beban utama adalah baca snapshot | Bertambah lewat instance |
| Keandalan | Kegagalan Kafka tidak membatalkan aktivasi; event menyusul lewat outbox | Event terkirim < 5 detik dalam kondisi normal |
| Konsistensi | Aktivasi langsung terlihat oleh pembaca langsung | Paling lama 60 detik bagi konsumen yang memakai cache |
| Keamanan | Uji penetrasi mencakup self-approval, akses lintas korporasi, dan perubahan versi | Tidak ada temuan kritis atau tinggi yang terbuka |
| Auditabilitas | Setiap versi aktif dapat ditelusuri ke pengaju dan penyetuju | 100% |
| Integritas data | Digest snapshot sama dengan digest yang disetujui | 100%; diperiksa berkala |
| Maintainability | Kontrak gRPC kompatibel mundur di dalam `v1` | `buf breaking` lolos |
| Deployability | Dapat dirilis tanpa merilis modul lain | Migrasi basis data kompatibel dengan versi sebelumnya |

## 17.1 Observabilitas Khusus Workflow

| Metrik | Alert usulan |
|---|---|
| Umur pengajuan `PENDING` tertua | — (dasbor) |
| Jumlah konfigurasi `AT_RISK` | — (dasbor dan notifikasi admin) |
| Percobaan self-approval | Kenaikan tidak wajar |
| `ERR-WFL-008` pada RPC aktif | Kenaikan mendadak setelah aktivasi atau penonaktifan |
| Digest tidak cocok pada pemeriksaan integritas | Satu kejadian |
| Umur outbox tertua | > 60 detik |

---

# 18. Risiko

## R-01: Kolusi atau Kelalaian Signer Administratif
**Risiko:** SysAdmin menyetujui konfigurasi yang melemahkan kontrol.
**Kemungkinan:** Sedang | **Dampak:** Tinggi
**Mitigasi:** batas minimum definition, tampilan perbedaan dan peringatan, serta event ke Audit. Dual control tidak mencegah dua orang yang bersekongkol; risiko sisa ini diterima.

## R-02: Kesalahan Konfigurasi Approval Matrix
**Risiko:** quorum atau rentang yang keliru membuat transaksi macet atau terlalu longgar.
**Kemungkinan:** Sedang | **Dampak:** Tinggi
**Mitigasi:** validasi celah, tumpang tindih, dan keterjangkauan quorum; peringatan `NO_SPARE_APPROVER` dan `UPPER_LIMIT_SET`; simulasi pada fase lanjut (F-007).

## R-03: Transaksi Berjalan Kehilangan Penyetuju
**Risiko:** pengguna pada versi lama dinonaktifkan. Versi tidak dapat diubah, sehingga transaksi yang terikat tidak dapat mencapai quorum.
**Kemungkinan:** Sedang | **Dampak:** Sedang
**Mitigasi:** pemberitahuan `AT_RISK` untuk versi aktif. Transaksi yang terikat pada versi `SUPERSEDED` tidak terpantau Workflow; Transaction Module perlu menyediakan pembatalan dan pembuatan ulang. Penanganannya masih OQ-11.

## R-04: Konflik Perubahan Konfigurasi
**Risiko:** dua admin saling menimpa perubahan.
**Kemungkinan:** Sedang | **Dampak:** Rendah
**Mitigasi:** satu versi terbuka, `revision`, dan satu pengajuan `PENDING` per konfigurasi.

## R-05: Persetujuan oleh Pihak yang Tidak Berwenang
**Risiko:** izin yang keliru di Authority memungkinkan orang yang salah menyetujui.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** pemeriksaan langsung tanpa cache, larangan self-approval yang tidak bergantung pada izin, dan AAL2.

## R-06: Inkonsistensi Versi di Konsumen
**Risiko:** Transaction Module memakai penunjuk versi aktif yang sudah usang.
**Kemungkinan:** Rendah | **Dampak:** Sedang
**Mitigasi:** pembacaan langsung saat transaksi dibuat; TTL cache maksimum; versi yang dipakai selalu tercatat di transaksi.

## R-07: Workflow Tidak Tersedia
**Risiko:** transaksi baru tidak dapat dibuat.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** beberapa instance; transaksi yang sudah terikat tetap berjalan; fail closed dipilih karena transaksi tanpa kebijakan lebih berbahaya daripada penundaan.

## R-08: Event Terlambat atau Berulang
**Risiko:** gangguan Kafka menunda invalidasi cache atau pemberitahuan.
**Kemungkinan:** Sedang | **Dampak:** Rendah
**Mitigasi:** outbox, inbox, TTL cache, dan alert umur outbox.

## R-09: Ketergantungan Sinkron pada Authority dan Identity
**Risiko:** gangguan salah satunya menghentikan pengajuan dan persetujuan.
**Kemungkinan:** Sedang | **Dampak:** Rendah
**Mitigasi:** galat yang dapat dicoba ulang; jalur transaksi tidak bergantung pada keduanya lewat Workflow.

## R-10: Kontrak Identity Belum Dibangun
**Risiko:** `ValidateIdentities` sudah ada di PRD Identity, tetapi belum dibangun, sehingga implementasi Workflow dapat tertunda.
**Kemungkinan:** Sedang | **Dampak:** Sedang
**Mitigasi:** bangun RPC itu di Identity sebelum Workflow memerlukannya.

---

# 19. Pengembangan di Masa Depan

Fase 1 sudah mencakup persetujuan berbasis nominal, tahap Checker dan Signer yang berurutan, serta persetujuan tanpa urutan di dalam satu tahap.

| ID | Fitur | Keterangan |
|---|---|---|
| F-001 | Aturan per rekening | Kebijakan berbeda per rekening sumber; memerlukan kontrak Account Module |
| F-002 | Beberapa tingkat Signer | Misalnya manajer lalu direktur; skema `sequence` sudah siap |
| F-003 | Tahap paralel | Beberapa tahap berjalan bersamaan |
| F-004 | Conditional workflow dan routing dinamis | Kondisi selain nominal, misalnya penerima baru |
| F-005 | Aktivasi terjadwal | Versi disetujui sekarang dan berlaku pada tanggal tertentu |
| F-006 | Delegasi sementara | Pengganti selama cuti, dengan masa berlaku dan dual control |
| F-007 | Simulasi | Melihat aturan dan penyetuju yang berlaku untuk nominal contoh sebelum mengajukan |
| F-008 | Kebijakan berbasis waktu | Batas waktu persetujuan atau aturan di luar jam kerja |
| F-009 | Kelompok pengguna | Penugasan per kelompok, bukan per orang |
| F-010 | Keputusan lewat Mobile Approval | SysAdmin menyetujui dari aplikasi mobile |

---

# 20. Status Keputusan dan Open Questions

## 20.1 Keputusan yang Telah Ditetapkan

| Keputusan | Rujukan |
|---|---|
| Corporate SysAdmin adalah peran di Authority, bukan tipe principal | §3.1 |
| Workflow memiliki kebijakan; Transaction Module menjalankan persetujuan transaksi | §5.4 |
| Maker tidak boleh menjadi Signer pada transaksi yang sama | BR-WFL-007 |
| Matrix Fase 1: tahap berurutan, quorum per tahap, aturan per tipe transaksi dan nominal | §8.4 |
| Versi langsung aktif saat disetujui | FR-VER-002 |
| Dual control administratif tetap: satu maker dan satu signer, untuk korporasi dan bank | BR-WFL-001, BR-WFL-002 |

## 20.2 Asumsi

| ID | Asumsi | Akibat bila salah |
|---|---|---|
| A-01 | Terkonfirmasi: "Authorization" pada PRD Identity sebelumnya adalah Authority Module; PRD Identity v0.2.0 memakai nama Authority | — |
| A-02 | Identity memancarkan `IdentityDeactivated` untuk setiap identitas saat korporasi ditutup | Workflow perlu berlangganan event korporasi |
| A-03 | Bank Administrator mengelola definition lewat Bank Administration Portal | Endpoint §11.5 perlu disesuaikan |

## 20.3 Open Questions

| ID | Pertanyaan | Usulan sementara |
|---|---|---|
| OQ-01 | Bolehkah korporasi meniadakan tahap Checker? | Tidak; quorum Checker minimum 1 |
| OQ-02 | Apakah satu penolakan langsung menolak transaksi? | Ya (`ANY_REJECT`) |
| OQ-03 | Apakah konfigurasi dibuat per mata uang, atau nominal dikonversi ke IDR? | Per mata uang |
| OQ-04 | Berapa lama konsumen boleh memakai penunjuk versi aktif dari cache? | Paling lama 60 detik |
| OQ-05 | Siapa pemilik limit transaksi per pengguna? | **Ditutup:** Authority untuk limit per pengguna, Corporate untuk limit korporasi |
| OQ-06 | Bolehkah API client (host-to-host) menjadi Maker? | Tidak pada Fase 1 |
| OQ-07 | Berapa lama versi, pengajuan, dan histori disimpan? | Tidak dihapus sampai diputuskan |
| OQ-08 | Siapa pemilik daftar resmi kode tipe transaksi? | Transaction Module |
| OQ-09 | Bila korporasi tidak memiliki SysAdmin aktif, bolehkah bank mengubah konfigurasinya? | Tidak pada Fase 1; SysAdmin dipulihkan lewat Identity dan Authority |
| OQ-10 | Berapa jumlah korporasi, konfigurasi, dan transaksi puncak? | Belum ada; target §17 bersifat usulan |
| OQ-11 | Bagaimana transaksi yang kehilangan penyetuju diselesaikan? | Dibatalkan dan dibuat ulang di Transaction Module |

---

**Kendali Dokumen**

| Versi | Tanggal | Penulis | Perubahan |
|---|---|---|---|
| 0.1.0 | 2026-12-25 | Platform Architecture Team | Draf awal |
| 0.2.0 | 2026-12-26 | Platform Architecture Team | Menutup OQ-05; merujuk `CheckPermissions` dan `ValidateIdentities`; menyesuaikan §16.4 dengan pemisahan peran di Authority |
| 0.3.0 | 2027-01-02 | Platform Architecture Team | Menuliskan query, urutan, dan isi respons `GET /admin/approvals` untuk pengajuan definition |

**Peninjauan Diperlukan Dari:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Persetujuan Diperlukan Dari:** Chief Architect, CISO, Head of Product — Banking Platform
