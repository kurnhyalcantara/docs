# Dokumen Kebutuhan Produk (Product Requirements Document)
## Bank Administration Portal — Platform Cash Management (Corporate Banking)

**Versi Dokumen:** 0.4.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2027-01-02
**Dokumen Terkait:** `platform-conventions_id.md` (Konvensi Platform Backend), `authentication-module-prd_id.md` (PRD Modul Autentikasi), `identity-module-prd_id.md` (PRD Modul Identity), `authority-module-prd_id.md` (PRD Modul Authority), `corporate-module-prd_id.md` (PRD Modul Corporate), `product-license-module-prd_id.md` (PRD Modul Product License), `workflow-module-prd_id.md` (PRD Modul Workflow)

---

# Daftar Isi

1. Ringkasan Eksekutif
2. Analisis Kapabilitas Bisnis
3. Penemuan Pengguna dan Alur Kerja
4. Bahasa Ubikuitas (Ubiquitous Language)
5. Batas Tanggung Jawab Portal
6. Peta Integrasi Modul
7. Arsitektur Informasi
8. Kebutuhan Fungsional
9. User Story & Kriteria Penerimaan
10. Arsitektur
11. Integrasi API
12. Sesi dan State
13. Telemetri dan Jejak Aktivitas UI
14. State Layar
15. Sequence Diagram
16. Desain Keamanan
17. Kebutuhan Non-Fungsional
18. Risiko
19. Pengembangan di Masa Depan
20. Status Keputusan dan Open Questions

---

# 1. Ringkasan Eksekutif

Bank Administration Portal adalah aplikasi web tempat Bank Administrator menjalankan seluruh pekerjaan administratif bank atas platform cash management: mendaftarkan korporasi, mengelola pengguna dan kewenangannya, memberi lisensi produk, mengelola workflow definition, serta memeriksa dan memutuskan pengajuan.

Dokumen ini berfokus pada **front-end**: layar, perilaku antarmuka, sesi, dan koneksi ke API. Portal terdiri atas antarmuka di peramban (React) dan server Laravel yang berperan sebagai backend-for-frontend (BFF). Aturan bisnis tetap berada di PRD modul masing-masing dan hanya dirujuk di sini.

## Latar Belakang dan Masalah

Enam PRD modul sudah menetapkan endpoint bagi Bank Administrator, tetapi belum ada dokumen yang menetapkan cara manusia memakainya. Setiap modul memiliki alur pengajuan sendiri dengan istilah dan kode galat yang sedikit berbeda. Tanpa rancangan bersama, signer harus membuka beberapa layar yang tidak seragam untuk menemukan pekerjaannya, dan perbedaan itu dapat berujung pada persetujuan yang keliru.

## Prinsip Solusi

- **Portal menampilkan, modul memutuskan** — tidak ada aturan bisnis, izin, atau status pengajuan yang ditetapkan portal
- **Satu pola untuk semua pengajuan** — mengajukan, memeriksa, dan memutuskan terlihat sama di semua modul
- **Signer menyetujui yang dilihatnya** — digest yang dikirim selalu berasal dari layar yang dibaca signer
- **Token tidak pernah sampai ke peramban** — peramban hanya memegang cookie sesi
- **Gagal sebagian, bukan seluruhnya** — gangguan satu modul hanya mematikan bagian layar milik modul itu

## Batas Ruang Lingkup

Portal **tidak** menyimpan data bisnis, tidak memiliki mesin persetujuan sendiri, tidak memutuskan izin, tidak memakai gRPC atau Kafka, dan tidak melayani pengguna korporasi. Corporate Portal dan Mobile Approval adalah aplikasi terpisah.

## Target Pengguna

| Pengguna | Peran di Authority | Kebutuhan |
|---|---|---|
| Maker bank | `bank_maker` | Mengajukan perubahan dengan cepat dan tahu apa yang terjadi pada pengajuannya |
| Signer bank | `bank_signer` | Menemukan pengajuan yang menunggu, memahami perbedaannya, lalu memutuskan |
| Pemeriksa bank | `bank_viewer` | Mencari data dan histori tanpa dapat mengubah apa pun |
| Petugas data pribadi | `bank_pii_viewer` | Membuka nomor identitas lengkap bila diperlukan |

## Hasil Utama (Key Outcomes)

| Hasil | Ukuran |
|---|---|
| Seluruh pekerjaan MVP dapat dilakukan tanpa alat lain | 100% endpoint pada §11 memiliki layar |
| Signer tidak menyetujui isi yang tidak dilihatnya | 100% persetujuan mengirim digest dari layar yang ditampilkan |
| Token tidak bocor ke peramban | 0 token pada respons, penyimpanan, atau log peramban |
| Gangguan satu modul tidak menghentikan pekerjaan lain | Layar modul lain tetap dapat dipakai |

## Cara Membaca Status Kebutuhan

| Label | Arti |
|---|---|
| **[C]** Confirmed | Kebutuhan yang telah ditetapkan, termasuk kontrak yang sudah tertulis di PRD lain |
| **[A]** Assumption | Asumsi sementara agar analisis dapat berjalan |
| **[P]** Proposed | Usulan desain yang masih dapat berubah saat peninjauan |
| **[OQ]** Open Question | Keputusan bisnis yang belum ada; dirinci di §20 |
| **[F]** Future | Tidak tersedia pada MVP; dirinci di §19 |

Pernyataan tanpa label di bagian desain (§7, §10–§17) berstatus [P]. Kode `G-xx` menunjuk celah kontrak di PRD lain yang dirinci di §20.4.

---

# 2. Analisis Kapabilitas Bisnis

## 2.1 Hierarki Kapabilitas

```
Bank Administration Portal
├── Akses
│   ├── Login, MFA, dan sesi
│   └── Keamanan akun sendiri
├── Persetujuan
│   ├── Kotak masuk lintas modul
│   └── Pemeriksaan dan keputusan
├── Pengelolaan Korporasi
│   ├── Registrasi, draf, dan onboarding
│   ├── Data, kebijakan, limit, dan siklus hidup
│   └── Lisensi produk
├── Pengelolaan Pengguna
│   ├── Pengguna bank
│   ├── Bantuan bank untuk pengguna korporasi
│   └── Peran dan kewenangan
├── Pengaturan Platform
│   └── Workflow definition
└── Penelusuran
    └── Histori per korporasi, pengguna, dan lisensi
```

## 2.2 Klasifikasi dan Prioritas

| Kapabilitas | Modul sumber | Prioritas | Alasan |
|---|---|---|---|
| Login, MFA, dan sesi | Authentication | Must | Prasyarat seluruh layar |
| Kotak masuk dan keputusan | Semua modul pengajuan | Must | Tanpa keputusan, tidak ada perubahan yang berlaku |
| Registrasi dan onboarding korporasi | Corporate | Must | Awal dari setiap hubungan nasabah |
| Lisensi produk | Product License | Must | Tanpa lisensi, produk tidak dapat dipakai |
| Pengguna bank dan perannya | Identity, Authority | Must | Menjaga tersedianya maker dan signer |
| Bantuan bank | Identity, Authority | Must | Jalan pemulihan korporasi yang tidak dapat mengelola dirinya |
| Workflow definition | Workflow | Must | Prasyarat konfigurasi workflow korporasi |
| Draf pengajuan | Corporate | Should | Registrasi panjang; modul lain belum memiliki draf |
| Keamanan akun sendiri | Authentication | Should | Mengelola faktor MFA, perangkat, dan sesi |

## 2.3 Kapabilitas yang Berada di Luar Portal

| Kapabilitas | Pemilik |
|---|---|
| Dual control, digest, kedaluwarsa, dan status pengajuan | Modul pemilik pengajuan |
| Keputusan izin | Authority |
| Penerbitan dan pencabutan token | Authentication |
| Konfigurasi workflow, matrix, dan penugasan per korporasi | Corporate Portal; bank tidak mengubahnya pada Fase 1 (OQ-09 PRD Workflow) |
| Bootstrap admin dan peran bank pertama | Perintah operasional di Identity dan Authority, tanpa layar |
| Pengiriman email, SMS, dan WhatsApp | Notification |
| Penyimpanan audit lintas modul | Audit; layar terpadu masuk §19 |

---

# 3. Penemuan Pengguna dan Alur Kerja

## 3.1 Aktor yang Teridentifikasi

| Aktor | Tipe | Interaksi dengan portal |
|---|---|---|
| Bank Administrator (maker) | Manusia | Mengisi form, menyimpan draf, mengajukan, dan membatalkan |
| Bank Administrator (signer) | Manusia | Memeriksa, menyetujui, dan menolak |
| Bank Administrator (viewer) | Manusia | Mencari dan membaca |
| Kong | Sistem | Satu-satunya jalur portal ke modul |
| Modul backend | Sistem | Menyediakan data dan menegakkan aturan |
| Notification | Sistem | Mengirim email yang dapat memuat tautan ke portal |

## 3.2 Alur Kerja Utama

| ID | Alur | Dimulai oleh | Selesai saat |
|---|---|---|---|
| AK-01 | Registrasi korporasi | Maker mengisi form atau membuka draf | Onboarding `COMPLETED` |
| AK-02 | Perbaikan onboarding | Onboarding `ACTION_REQUIRED` | Onboarding dilanjutkan |
| AK-03 | Perubahan korporasi | Maker membuka detail korporasi | Pengajuan diputuskan |
| AK-04 | Pemberian lisensi | Korporasi `ACTIVE` | Lisensi diterapkan |
| AK-05 | Penambahan pengguna bank | Maker mengajukan identitas | Identitas ditandatangani **dan** perannya disetujui |
| AK-06 | Bantuan bank | Surat resmi korporasi diterima | Pengajuan diputuskan |
| AK-07 | Perubahan workflow definition | Maker mengajukan isi lengkap | Pengajuan diputuskan |
| AK-08 | Pemeriksaan harian | Signer membuka kotak masuk | Tidak ada pengajuan yang menunggu |

AK-05 memerlukan dua pengajuan di dua modul, karena identitas dan peran dimiliki modul yang berbeda. Portal menampilkannya sebagai dua langkah yang berurutan dan tidak menyebut pengguna siap dipakai sebelum keduanya selesai.

## 3.3 Kebutuhan Antarmuka yang Ditemukan

| Temuan | Akibat pada rancangan |
|---|---|
| Registrasi memuat data korporasi, kebijakan, limit, dan admin awal | Form bertahap dengan draf |
| Perubahan dikirim sebagai keadaan lengkap | Form selalu diisi dari data yang berlaku, bukan kosong |
| Pengajuan kedaluwarsa dalam 7 hari | Kotak masuk diurutkan menurut batas waktu |
| Satu subjek hanya boleh memiliki satu pengajuan `PENDING` | Layar detail menampilkan pengajuan terbuka dan menonaktifkan tombol ubah |
| Modul hanya menyimpan `identity_id` maker dan signer | Nama diambil dari daftar dan detail pengguna di Identity |
| Cookie `SameSite=Strict` tidak terkirim dari tautan email | Diperlukan halaman pengantar (§12.4) |

---

# 4. Bahasa Ubikuitas (Ubiquitous Language)

| Istilah | Definisi | Bukan |
|---|---|---|
| **Portal** | Antarmuka peramban beserta BFF Laravel | Corporate Portal |
| **BFF** | Server Laravel yang memegang token, memanggil Kong, dan menyusun data layar | Service domain |
| **Layar** | Satu halaman dengan satu alamat dan satu tujuan, diberi kode `SCR-xx` | Komponen |
| **View Model** | Bentuk data yang disiapkan BFF untuk satu layar | Model domain modul |
| **Pengajuan** | Sebutan tunggal di UI untuk change request, permintaan perubahan, dan administrative approval | Transaksi |
| **Kotak Masuk** | Daftar gabungan pengajuan dari semua modul | Notifikasi |
| **Perbedaan** | Nilai sebelum dan sesudah yang dikembalikan modul | Perbandingan hasil hitungan portal |
| **Digest** | Sidik isi pengajuan yang dihitung modul | Tanda tangan digital |
| **Sesi Portal** | Catatan di Redis yang memegang token, ditunjuk oleh cookie | `AuthenticationSession` |
| **Sesi Pra-Login** | Catatan berumur pendek selama menunggu MFA | Sesi Portal |

## 4.1 Penyeragaman Istilah Antar Modul

Kontrak API tidak diubah; BFF memetakannya ke satu istilah.

| Di UI | Identity | Corporate, Authority, Product License | Workflow |
|---|---|---|---|
| Pengajuan | `change-requests` | `change-requests` | `approvals` |
| ID pengajuan | `request_id` | `request_id` | `approval_id` |
| Setujui | `/sign` | `/approve` | `/approve` |
| Disetujui | `SIGNED` | `APPROVED` | `APPROVED` |
| Digest | `payload_digest` | `content_digest` | `content_digest` |
| Perbedaan | `payload_before`, `payload_after` | `changes` | `changes` |
| Pengaju | Maker | `maker_identity_id` | `submitted_by` |
| Menunggu saya | `signable` | `actionable` | `actionable` |

---

# 5. Batas Tanggung Jawab Portal

## 5.1 Definisi

| Aspek | Isi |
|---|---|
| Tujuan | Membuat kapabilitas administratif modul dapat dipakai manusia secara aman dan seragam |
| Dimiliki | Layar, navigasi, view model, Sesi Portal, pemetaan galat, dan telemetri UI |
| Tidak dimiliki | Korporasi, identitas, peran, lisensi, definition, dan pengajuan |
| Penyimpanan | Redis untuk sesi dan cache singkat; tanpa basis data bisnis |

## 5.2 Di Dalam dan di Luar Portal

| Di dalam | Di luar | Pemilik |
|---|---|---|
| Menyembunyikan tombol yang tidak dapat dipakai | Menolak aksi yang tidak diizinkan | Modul, lewat Authority |
| Memeriksa format isian sebelum dikirim | Memeriksa keunikan dan aturan bisnis | Modul |
| Menampilkan perbedaan | Menghitung perbedaan, peringatan, dan digest | Modul |
| Menggabungkan daftar pengajuan untuk dibaca | Mengubah status pengajuan | Modul |
| Memperbarui token sebelum kedaluwarsa | Menentukan umur sesi dan token | Authentication |

## 5.3 Justifikasi Batasan

- **Tanpa mesin persetujuan di portal.** Setiap modul menyimpan pengajuan dan menerapkannya dalam satu transaksi basis data (AD-03 PRD Corporate). Persetujuan kedua di portal akan membuat perubahan dapat disetujui tetapi tidak berlaku.
- **Tanpa tabel peran di portal.** Salinan peran akan tertinggal dari Authority. Peran hanya dibaca untuk menyusun menu.
- **Tanpa basis data bisnis.** Data yang disalin akan usang dan menambah tempat penyimpanan data pribadi.

---

# 6. Peta Integrasi Modul

## 6.1 Gambaran Relasi

```mermaid
flowchart LR
    B["Peramban<br/>React"]
    L["BFF Laravel"]
    R[("Redis<br/>sesi dan cache")]
    K["Kong"]
    AU["Authentication"]
    ID["Identity"]
    AZ["Authority"]
    CO["Corporate"]
    PL["Product License"]
    WF["Workflow"]

    B -- "Cookie sesi, HTTPS, VPN" --> L
    L --> R
    L -- "REST" --> K
    K --> AU
    K --> ID
    K --> AZ
    K --> CO
    K --> PL
    K --> WF
```

Portal selalu berada di sisi hilir: portal menyesuaikan diri dengan kontrak modul dan tidak memaksa modul mengikuti kebutuhan satu layar. Kebutuhan yang belum terpenuhi dicatat sebagai celah di §20.4.

## 6.2 Relasi per Modul

### Portal → Authentication
Login lewat `/auth/admin/login`, verifikasi MFA, refresh, logout, kata sandi, faktor MFA, perangkat, dan sesi. BFF membuktikan dirinya sebagai `bank-admin-bff` (§5.3 Konvensi Platform). Aturan sesi BFF mengikuti §16.7 PRD Autentikasi. **Bila tidak tersedia:** tidak ada login baru; sesi yang ada bertahan sampai Access Token-nya habis.

### Portal → Identity
Pengguna bank, pengguna korporasi, dan pengajuan identitas (§11.4 PRD Identity). Perubahan atas identitas korporasi selalu berupa bantuan bank. **Bila tidak tersedia:** nama maker dan signer diganti `identity_id`; layar lain tetap berjalan.

### Portal → Authority
Peran, kewenangan, pengajuan kewenangan, dan status keterkelolaan (§11.3 PRD Authority). Peran juga dipakai menyusun menu. **Bila tidak tersedia:** modul lain menolak aksi pengajuan dan keputusan secara fail secure; portal menampilkan pesan yang dapat dicoba ulang.

### Portal → Corporate
Korporasi, onboarding, pengajuan, dan draf (§11.2 PRD Corporate). **Bila tidak tersedia:** nama korporasi pada layar lain diganti `corporate_id`.

### Portal → Product License
Katalog, lisensi, dan pengajuan lisensi (§11.2 PRD Product License). **Bila tidak tersedia:** hanya tab lisensi yang gagal.

### Portal → Workflow
Hanya workflow definition dan pengajuannya (§11.5 PRD Workflow). Daftar tipe transaksi pada form limit juga diambil dari definition. **Bila tidak tersedia:** form limit tidak dapat diajukan, karena tipe transaksinya tidak dapat dipastikan.

### Notification → Portal
Tidak ada panggilan langsung. Email dapat memuat tautan ke layar pengajuan, yang dibuka lewat halaman pengantar (§12.4).

---

# 7. Arsitektur Informasi

## 7.1 Navigasi

```
Beranda (Kotak Masuk)
Korporasi
├── Daftar Korporasi ── Detail: Ringkasan │ Kebijakan & Limit │ Onboarding │ Lisensi │ Pengguna │ Histori
├── Registrasi Baru
└── Draf Saya
Pengguna Bank
Lisensi
├── Semua Lisensi
└── Katalog Produk
Workflow Definition
Akun Saya: Profil │ Keamanan
```

Menu mengikuti pekerjaan, bukan pembagian service. Lisensi dan pengguna sebuah korporasi dapat dibuka dari detail korporasinya.

## 7.2 Daftar Layar

| ID | Layar | Alamat | Izin untuk melihat | Modul |
|---|---|---|---|---|
| SCR-01 | Login | `/login` | — | Authentication |
| SCR-02 | Verifikasi MFA | `/login/mfa` | Sesi Pra-Login | Authentication |
| SCR-03 | Penyiapan akun pertama | `/login/setup` | Sesi Pra-Login | Authentication |
| SCR-04 | Lupa dan reset kata sandi | `/password/*` | — | Authentication |
| SCR-05 | Kotak Masuk | `/` | Salah satu izin baca | Semua |
| SCR-06 | Detail pengajuan | `/requests/{module}/{id}` | Izin baca modulnya | Semua |
| SCR-07 | Daftar korporasi | `/corporates` | `corporate.admin.read` | Corporate |
| SCR-08 | Detail korporasi | `/corporates/{id}` | `corporate.admin.read` | Corporate, Product License, Identity, Authority |
| SCR-09 | Registrasi korporasi | `/corporates/new` | `corporate.change.submit` | Corporate, Workflow |
| SCR-10 | Draf saya | `/corporates/drafts` | `corporate.change.submit` | Corporate |
| SCR-11 | Form perubahan korporasi | `/corporates/{id}/change/{type}` | `corporate.change.submit` | Corporate, Workflow |
| SCR-12 | Pengguna bank | `/bank-users` | `identity.admin.read` | Identity, Authority |
| SCR-13 | Detail pengguna | `/users/{id}` | `identity.admin.read` | Identity, Authority, Authentication |
| SCR-14 | Form identitas | `/users/new`, `/users/{id}/change/{type}` | `identity.request.submit` | Identity |
| SCR-15 | Form kewenangan | `/users/{id}/authority` | `authority.change.submit` | Authority |
| SCR-16 | Daftar lisensi dan katalog | `/licenses`, `/licenses/products` | `license.admin.read` | Product License |
| SCR-17 | Detail dan form lisensi | `/licenses/{id}`, `/licenses/new` | `license.admin.read`; form: `license.change.submit` | Product License |
| SCR-18 | Workflow definition | `/workflow-definitions` | `workflow.definition.read` | Workflow |
| SCR-19 | Form definition | `/workflow-definitions/new`, `/{id}/change` | `workflow.definition.submit` | Workflow |
| SCR-20 | Akun saya | `/account` | Login saja | Authentication, Identity |

Pada SCR-12 dan SCR-13, bagian kewenangan tetap memerlukan `authority.admin.read`. Peran `bank_viewer`, `bank_maker`, dan `bank_signer` memiliki kedua izin itu. Panel keamanan akun di SCR-13 memerlukan `auth.admin.read`.

## 7.3 View Model Bersama

| View model | Isi | Sumber |
|---|---|---|
| `RequestSummary` | Modul, ID, jenis, subjek, korporasi, pengaju, waktu, batas waktu, status seragam | Daftar pengajuan tiap modul |
| `RequestDetail` | `RequestSummary` ditambah alasan, rujukan, perbedaan, peringatan, digest, dan aksi yang mungkin | Detail pengajuan tiap modul |
| `PersonRef` | `identity_id` dan nama bila tersedia | Identity |
| `CorporateRef` | `corporate_id`, Company Code, nama legal, status | Corporate |
| `Viewer` | `identity_id`, nama, peran, daftar izin untuk tampilan | Authority, Identity |
| `UiError` | Kode, kategori (§11.9), pesan, field, `trace_id` | Galat modul |

## 7.4 Komponen Bersama

| Komponen | Kegunaan | Ketentuan |
|---|---|---|
| Tabel data | Semua daftar | Filter dan halaman tersimpan di URL agar dapat dibagikan dan kembali dengan tombol mundur |
| Tampilan perbedaan | SCR-06 | Sebelum dan sesudah berdampingan; jenis perubahan ditandai teks dan ikon, tidak hanya warna |
| Panel keputusan | SCR-06 | Setujui, tolak dengan alasan, atau batalkan; selalu memuat ringkasan akibat |
| Spanduk peringatan | SCR-06 | Setiap kode peringatan modul memiliki kalimat (§11.8) |
| Form bertahap | SCR-09 | Langkah dapat dikunjungi ulang; galat server ditempelkan ke langkahnya |
| Input nominal | Limit | Disimpan sebagai string desimal; pemisah ribuan hanya tampilan |
| Lencana status | Semua | Satu kamus status untuk seluruh portal (§14.3) |
| Penanda pengajuan terbuka | Layar detail | Tautan ke pengajuan `PENDING`; tombol ubah nonaktif beserta alasannya |
| Dialog sesi | Semua | Peringatan sebelum sesi berakhir |

---

# 8. Kebutuhan Fungsional

Prioritas: **Must** wajib untuk MVP, **Should** diharapkan pada MVP, **Could** dapat ditunda. Kebutuhan di luar MVP ada di §19. "Sumber" menunjuk kebutuhan di PRD modul yang ditampilkan.

## 8.1 Akses dan Sesi

### FR-SES-001: Login
**Prioritas:** Must · **Layar:** SCR-01 · **Sumber:** FR-LOGIN-001, FR-LOGIN-003, FR-LOGIN-004 PRD Autentikasi  
**Deskripsi:** Bank Administrator login dengan username dan kata sandi, tanpa Company Code.  
**Alur utama:**
1. Pengguna mengisi kredensial; peramban mengirimnya ke BFF.
2. BFF memanggil `/auth/admin/login` dengan kredensial client dan `X-Client-IP`.
3. Hasil `MFA_REQUIRED` membuat Sesi Pra-Login dan membuka SCR-02; hasil `SETUP_REQUIRED` membuka SCR-03.

**Alur pengecualian:** `ERR-LOGIN-001` → satu pesan umum tanpa menyebut bagian yang salah; `ERR-LOGIN-003` → jenis penguncian dan waktu terbukanya; `ERR-RATE-001` → hitung mundur `retry_after`. Hasil `COMPLETED` tanpa MFA ditolak BFF dan dicatat sebagai kejadian keamanan, karena MFA selalu wajib (BR-003 PRD Autentikasi).  
**Pascakondisi:** Belum ada Sesi Portal sebelum MFA selesai.

### FR-SES-002: Verifikasi MFA
**Prioritas:** Must · **Layar:** SCR-02 · **Sumber:** FR-MFA-003, FR-MFA-004, FR-MFA-007 PRD Autentikasi  
**Deskripsi:** Pengguna memilih faktor dari `available_factors` lalu memasukkan kode.  
**Alur utama:**
1. TOTP: pengguna langsung memasukkan kode.
2. OTP: pengguna memilih SMS atau WhatsApp, lalu memasukkan kode yang dikirim ke `masked_phone`.
3. BFF memanggil `/auth/mfa/verify`, membuat Sesi Portal dengan ID baru, dan menghapus Sesi Pra-Login.

**Alur alternatif:** Hasil `SETUP_REQUIRED` berarti kata sandi wajib diganti; SCR-03 terbuka sebelum Sesi Portal dibuat.

**Alur pengecualian:** `ERR-MFA-001` dan `ERR-MFA-002` → dapat dicoba lagi; `ERR-MFA-004` dan `ERR-LOGIN-004` → kembali ke SCR-01; `ERR-MFA-008` → tombol kirim ulang dinonaktifkan; `ERR-MFA-011` → kanal OTP disembunyikan.  
**Pascakondisi:** Pengguna masuk ke layar yang semula dituju, atau ke Kotak Masuk.

### FR-SES-003: Penyiapan Akun Pertama
**Prioritas:** Must · **Layar:** SCR-03 · **Sumber:** FR-LOGIN-007, FR-PWD-007, FR-PWD-008, FR-MFA-002 PRD Autentikasi; FR-CONTACT-004 PRD Identity  
**Deskripsi:** Pengguna menyelesaikan langkah di `pending_steps` secara berurutan sebelum sesi dibuat. Admin baru melewati ketiganya: kata sandi, ponsel, dan MFA [C]. Pengguna yang hanya wajib mengganti kata sandi melihat satu langkah.  
**Alur utama:**
1. Ganti kata sandi; aturan kata sandi tampil sejak awal.
2. Masukkan kode verifikasi ponsel.
3. Daftarkan TOTP dengan kode QR, atau pilih OTP.
4. Untuk TOTP, simpan 10 recovery code yang ditampilkan satu kali, lalu konfirmasi sudah menyimpannya.
5. BFF memanggil `/auth/setup/complete`, membuat Sesi Portal, dan membuka Kotak Masuk.

**Alur alternatif:** Pengguna keluar di tengah jalan → login berikutnya melanjutkan langkah yang belum selesai; kepemilikan ponsel dibuktikan lagi bila MFA belum terdaftar.  
**Alur pengecualian:** `ERR-SETUP-001` → kembali ke SCR-01; `ERR-SETUP-002` → langkah disesuaikan dengan `data.pending_steps`; `ERR-CONTACT-001..004` → galat tampil di field kode, dan kirim ulang mengikuti `retry_after`; `ERR-PWD-001..009` → aturan yang dilanggar ditandai.  
**Pascakondisi:** `setup_token` hanya berada di Sesi Pra-Login dan tidak pernah dikirim ke peramban.

### FR-SES-004: Menjaga dan Mengakhiri Sesi
**Prioritas:** Must · **Layar:** Semua · **Sumber:** FR-SESSION-002, FR-SESSION-005, FR-TOKEN-004 PRD Autentikasi  
**Deskripsi:** Sesi berlanjut selama pengguna aktif dan berakhir tepat waktu bila tidak.  
**Alur utama:**
1. Peramban mencatat input dan navigasi, lalu memberi tahu BFF paling sering satu kali per menit.
2. BFF me-refresh pada ±80% umur Access Token hanya bila ada aktivitas sejak refresh terakhir.
3. Dua menit sebelum sesi berakhir karena idle, dialog menawarkan untuk melanjutkan.
4. Sepuluh menit sebelum batas absolut 8 jam, pengguna diingatkan untuk menyimpan pekerjaannya.

**Alur alternatif:** Logout mencabut sesi di Authentication dan menghapus Sesi Portal; semua tab kembali ke SCR-01.  
**Alur pengecualian:** `code_client` `"05"` atau token ditolak Kong → Sesi Portal dihapus dan SCR-01 tampil dengan alasan yang netral.  
**Pascakondisi:** Pembaruan otomatis di latar belakang tidak pernah memperpanjang sesi.

### FR-SES-005: Lupa dan Ganti Kata Sandi
**Prioritas:** Must · **Layar:** SCR-04, SCR-20 · **Sumber:** FR-PWD-003 sampai FR-PWD-006 PRD Autentikasi  
**Deskripsi:** Pengguna mengganti kata sandinya, atau meresetnya lewat tautan email.  
**Alur utama:**
1. Pengguna mengisi username; portal selalu menampilkan pesan yang sama, ada atau tidaknya akun. Pesan itu menyebut bahwa tautan hanya terbuka lewat VPN.
2. Tautan reset membuka form kata sandi baru. Halaman membaca token dari bagian setelah `#`, langsung menghapusnya dari bilah alamat, lalu mengirimnya ke BFF bersama kata sandi baru.
3. Setelah berhasil, pengguna login kembali dan tetap melewati MFA atau penyiapan akun.

**Alur pengecualian:** `ERR-PWD-001..009` → aturan yang dilanggar ditandai di form; `ERR-PWD-010` → kata sandi saat ini salah; `ERR-PWD-011..013` → tawarkan meminta tautan baru.  
**Pascakondisi:** Token reset tidak masuk log, telemetri, atau riwayat peramban.

### FR-SES-006: Keamanan Akun Sendiri
**Prioritas:** Should · **Layar:** SCR-20 · **Sumber:** FR-SESSION-004, FR-DEVICE-004, FR-DEVICE-005, US-005 PRD Autentikasi  
**Deskripsi:** Pengguna melihat profil, faktor MFA, perangkat, dan sesi aktifnya, serta dapat mencabutnya.  
**Alur utama:**
1. Setiap bagian memuat datanya sendiri.
2. Sesi saat ini ditandai dan hanya dapat diakhiri lewat logout.
3. Pendaftaran security key memakai WebAuthn; origin-nya adalah alamat portal.

**Ketergantungan:** Login memakai security key belum memiliki kontrak (G-06), sehingga tombol pendaftarannya baru ditampilkan setelah celah itu ditutup.

## 8.2 Navigasi

### FR-NAV-001: Menu Sesuai Izin
**Prioritas:** Must · **Layar:** Semua · **Sumber:** FR-ROL-003 PRD Authority  
**Deskripsi:** Menu dan tombol hanya tampil bila pengguna memegang izinnya.  
**Alur utama:**
1. Setelah login, BFF memanggil `GET /authority/me` dan memakai `permissions` untuk menentukan menu dan tombol.
2. Hasilnya disimpan di Sesi Portal dan diperbarui setiap refresh token.

**Alur alternatif:** Authority tidak tersedia → menu minimal (Beranda, Akun Saya, dan logout) dengan keterangan dan tombol muat ulang; tidak disangka pengguna tanpa peran.  
**Alur pengecualian:** Peran kosong → halaman "Akun Anda belum memiliki peran" dengan tombol muat ulang dan logout.  
**Pascakondisi:** Membuka alamat secara langsung tetap menghasilkan penolakan dari modul bila izinnya tidak ada.

### FR-NAV-002: Membuka Tautan Langsung
**Prioritas:** Must · **Layar:** Semua  
**Deskripsi:** Setiap layar memiliki alamat tetap yang dapat dibuka dari email atau dibagikan antar admin.  
**Alur utama:**
1. Tautan email membuka halaman pengantar (§12.4).
2. Bila belum login, tujuan disimpan dan dibuka setelah MFA.

**Alur pengecualian:** Tujuan di luar daftar alamat portal → diabaikan dan Kotak Masuk dibuka.

## 8.3 Kotak Masuk dan Keputusan

### FR-INB-001: Kotak Masuk Lintas Modul
**Prioritas:** Must · **Layar:** SCR-05 · **Sumber:** Endpoint daftar pengajuan di kelima modul  
**Deskripsi:** Menampilkan pengajuan dari Corporate, Identity, Authority, Product License, dan Workflow di satu tempat.  
**Alur utama:**
1. BFF memanggil kelima daftar secara paralel dengan batas waktu masing-masing.
2. Tab "Menunggu Saya" memakai filter `actionable`; tab "Pengajuan Saya" memakai `mine`.
3. Tampilan gabungan memuat paling banyak 20 pengajuan per modul, diurutkan dari batas waktu terdekat.
4. Untuk melihat semuanya, pengguna memilih satu modul dan memakai halaman milik modul itu.

**Alur alternatif:** Modul yang tidak diizinkan bagi pengguna tidak dipanggil.  
**Alur pengecualian:** Satu modul gagal → daftar lain tetap tampil dengan keterangan modul yang tidak dapat dimuat, agar daftar kosong tidak disangka tidak ada pekerjaan.

### FR-INB-002: Memeriksa Pengajuan
**Prioritas:** Must · **Layar:** SCR-06 · **Sumber:** FR-CHG-002 PRD Corporate, Authority, dan Product License; FR-APV-003 PRD Workflow; FR-CR-008 PRD Identity  
**Deskripsi:** Menampilkan pengajuan dengan susunan yang sama untuk semua modul.  
**Alur utama:**
1. Bagian atas: jenis, subjek, status, pengaju, dan batas waktu.
2. Peringatan modul tampil sebelum perbedaan.
3. Perbedaan dikelompokkan per bagian, misalnya kebijakan dan limit.
4. Alasan dan nomor dokumen rujukan dapat disalin.

**Alur alternatif:** Registrasi tidak memiliki nilai sebelum, sehingga ditampilkan sebagai data baru. Pengajuan kewenangan juga menampilkan izin yang bertambah dan berkurang.  
**Alur pengecualian:** Path perbedaan yang belum dikenal portal tetap ditampilkan apa adanya dan tidak pernah disembunyikan.

### FR-INB-003: Menyetujui
**Prioritas:** Must · **Layar:** SCR-06 · **Sumber:** FR-CHG-003 PRD Corporate, Authority, dan Product License; FR-CR-003 PRD Identity; FR-APV-004 PRD Workflow  
**Deskripsi:** Signer menyetujui isi yang sedang dilihatnya.  
**Alur utama:**
1. Signer menekan setujui dan membaca ringkasan akibatnya.
2. Peramban mengirim digest yang dimuat bersama layar; BFF meneruskannya tanpa mengambil ulang.
3. Hasil dan waktu penerapannya ditampilkan.

**Alur alternatif:** Pengajuan dengan `FINAL_ACTION` meminta signer mengetik Company Code atau kode produk sebelum tombol aktif.  
**Alur pengecualian:** Digest tidak cocok atau usang → keputusan dibatalkan, layar dimuat ulang, dan signer membaca dari awal; sudah diputuskan → keputusan yang ada ditampilkan; maker sendiri → tombol memang tidak tampil, dan penolakan modul tetap dijelaskan.  
**Pascakondisi:** Tidak ada persetujuan massal pada MVP.

### FR-INB-004: Menolak dan Membatalkan
**Prioritas:** Must · **Layar:** SCR-06 · **Sumber:** FR-CHG-004 dan FR-CHG-005 PRD Corporate, Authority, dan Product License; FR-CR-004 PRD Identity; FR-APV-006 dan FR-APV-007 PRD Workflow  
**Deskripsi:** Signer menolak dengan alasan; maker membatalkan pengajuannya sendiri.  
**Alur utama:**
1. Alasan penolakan wajib, 1–500 karakter.
2. Maker melihat alasan itu di detail pengajuannya.
3. Dari pengajuan yang ditolak, dibatalkan, kedaluwarsa, atau usang, maker dapat membuka form baru yang terisi dari data terkini ditambah usulannya.

**Alur pengecualian:** Pengajuan sudah diputuskan → status terbaru ditampilkan.

## 8.4 Korporasi

### FR-CRP-001: Mencari dan Melihat Korporasi
**Prioritas:** Must · **Layar:** SCR-07, SCR-08 · **Sumber:** FR-REG-004, FR-PRF-001, FR-AUD-001 PRD Corporate  
**Deskripsi:** Mencari menurut nama, Company Code, CIF, status, atau status onboarding, lalu membuka detailnya.  
**Alur utama:**
1. Filter berlaku tanpa memuat ulang halaman dan tersimpan di URL.
2. Detail memuat tab; setiap tab mengambil datanya sendiri saat dibuka.

**Alur alternatif:** Korporasi `SUSPENDED` atau `CLOSED` menampilkan spanduk status di semua tab.  
**Alur pengecualian:** `ERR-CORP-001` → halaman tidak ditemukan.

### FR-CRP-002: Registrasi Korporasi
**Prioritas:** Must · **Layar:** SCR-09 · **Sumber:** FR-REG-001, FR-ONB-001 PRD Corporate  
**Deskripsi:** Form lima langkah: data korporasi, kebijakan, limit, admin awal, lalu tinjauan.  
**Alur utama:**
1. Setiap langkah memeriksa format isiannya: NPWP 16 digit, ponsel E.164, dan nominal dengan paling banyak dua angka desimal.
2. Langkah admin awal meminta sedikitnya satu `corporate_admin` dan satu `corporate_sysadmin` yang berbeda orang.
3. Langkah tinjauan menampilkan seluruh isian, alasan, dan nomor dokumen.
4. Setelah diajukan, detail pengajuan terbuka.

**Alur alternatif:** Limit boleh kosong; portal menjelaskan bahwa transaksi akan ditolak sampai limit ditetapkan (BR-CORP-010 PRD Corporate).  
**Alur pengecualian:** `ERR-CORP-006` → setiap `data.violations` ditempelkan ke baris admin menurut `ref`; `ERR-CORP-002` dan `ERR-CORP-003` → ditempelkan ke Company Code dan NPWP.

### FR-CRP-003: Draf
**Prioritas:** Should · **Layar:** SCR-09, SCR-10, SCR-11 · **Sumber:** FR-CHG-007 PRD Corporate  
**Deskripsi:** Maker menyimpan isian ke Corporate dan melanjutkannya nanti.  
**Alur utama:**
1. Draf disimpan dengan tombol simpan dan setiap berpindah langkah.
2. Waktu simpan terakhir ditampilkan.
3. Pengajuan menyertakan `draft_id` dan `draft_revision`.

**Alur pengecualian:** `ERR-CCR-013` → draf diubah di tab atau perangkat lain; pengguna memilih memuat versi terbaru atau menyimpan isiannya sebagai draf baru. Isian tidak pernah ditimpa diam-diam.  
**Pascakondisi:** Isian tidak disimpan di `localStorage` karena memuat data pribadi.

### FR-CRP-004: Memantau Onboarding
**Prioritas:** Must · **Layar:** SCR-08 · **Sumber:** FR-ONB-003, FR-ONB-004 PRD Corporate  
**Deskripsi:** Menampilkan kemajuan pembuatan admin dan penetapan perannya.  
**Alur utama:**
1. Selama status `WAITING_IDENTITY` atau `WAITING_AUTHORITY`, layar memperbarui diri setiap 10 detik dan berhenti setelah 5 menit.
2. `ACTION_REQUIRED` menampilkan langkah yang gagal, penyebab, dan admin yang terkait.
3. Maker memilih melanjutkan, atau memperbaiki admin awal lewat pengajuan `CORRECT_INITIAL_ADMINS`.

**Alur alternatif:** Perbaikan admin awal hanya ditawarkan bila `failed_step` adalah `IDENTITY`.  
**Alur pengecualian:** `ERR-CORP-007` → status terbaru dimuat ulang.

### FR-CRP-005: Mengajukan Perubahan Korporasi
**Prioritas:** Must · **Layar:** SCR-11 · **Sumber:** FR-PRF-002, FR-LIF-001 sampai FR-LIF-003, FR-LIM-001, FR-POL-001 PRD Corporate  
**Deskripsi:** Satu form untuk setiap tipe: data, kebijakan, limit, suspensi, reaktivasi, dan penutupan.  
**Alur utama:**
1. Form terisi dari data yang berlaku.
2. Sebelum diajukan, maker melihat bagian yang diubahnya.
3. Seluruh keadaan dikirim, bukan hanya yang berubah.

**Alur alternatif:** Suspensi menjelaskan bahwa login seluruh pengguna korporasi akan terhenti. Penutupan menjelaskan bahwa tindakan ini final.  
**Alur pengecualian:** `ERR-CCR-010` → tautan ke pengajuan yang masih terbuka; `ERR-CORP-010` → tidak ada perubahan yang dikirim.

## 8.5 Pengguna dan Kewenangan

### FR-USR-001: Melihat Pengguna
**Prioritas:** Must · **Layar:** SCR-08, SCR-12, SCR-13 · **Sumber:** FR-IDN-007 PRD Identity; FR-ROL-002 PRD Authority  
**Deskripsi:** Menampilkan pengguna bank, atau pengguna satu korporasi, beserta status dan perannya.  
**Alur utama:**
1. Daftar identitas menentukan barisnya; peran dari Authority digabungkan menurut `identity_id`.
2. Detail menampilkan identitas dan kewenangan sebagai dua bagian terpisah.

**Alur alternatif:** Status keterkelolaan dari `/scopes` menandai korporasi yang kekurangan maker atau signer.  
**Alur pengecualian:** Authority gagal → kolom peran menampilkan "tidak dapat dimuat", bukan "tanpa peran"; `ERR-IDN-001` → halaman tidak ditemukan.

### FR-USR-002: Mengajukan Perubahan Identitas
**Prioritas:** Must · **Layar:** SCR-14 · **Sumber:** FR-CR-001, FR-CR-002, FR-BANK-002, FR-BANK-003 PRD Identity  
**Deskripsi:** Membuat, mengubah, menyuspensi, mengaktifkan kembali, atau menonaktifkan identitas.  
**Alur utama:**
1. Untuk pengguna korporasi, portal menandai form sebagai bantuan bank dan mewajibkan nomor surat.
2. Form menjelaskan bahwa admin korporasi akan diberi tahu.
3. Pengajuan dikirim ke Identity.

**Alur alternatif:** Setelah identitas bank ditandatangani, portal menampilkan langkah berikutnya: mengajukan perannya. Langkah itu dapat dijalankan setelah Authority mengenal identitas tersebut.  
**Alur pengecualian:** `ERR-IDN-002..004` → ditempelkan ke field terkait; `ERR-IDN-006` → dijelaskan bahwa realm akan kehilangan admin minimumnya; `ERR-CR-012` → ada pengajuan terbuka.

### FR-USR-003: Membuka Nomor Identitas
**Prioritas:** Should · **Layar:** SCR-13 · **Sumber:** FR-IDN-007 PRD Identity  
**Deskripsi:** Pemegang `identity.pii.reveal` membuka nomor lengkap dengan aksi eksplisit.  
**Alur utama:**
1. Pengguna diberi tahu bahwa tindakannya dicatat.
2. Nomor tampil selama 30 detik, lalu disamarkan kembali.

**Pascakondisi:** Nomor tidak masuk cache, telemetri, atau riwayat peramban.

### FR-USR-004: Mengajukan Perubahan Kewenangan
**Prioritas:** Must · **Layar:** SCR-15 · **Sumber:** FR-ASG-001, FR-ASG-003, FR-LIM-001 PRD Authority  
**Deskripsi:** Menetapkan peran dan limit sebagai keadaan lengkap.  
**Alur utama:**
1. Form memuat kewenangan yang berlaku beserta `version`-nya.
2. Peran yang ditawarkan disaring menurut tipe principal.
3. Limit hanya tampil untuk `CORPORATE_USER`.
4. `version` yang dimuat dikirim sebagai `base_version`.

**Alur alternatif:** Akses rekening ditampilkan tanpa dapat diubah dan dikirim kembali apa adanya, karena daftar rekening belum tersedia (G-08). Tanpa pengiriman kembali, akses itu akan terhapus.  
**Alur pengecualian:** `ERR-AZ-011` → maker dan signer tidak boleh digabung; `ERR-AZ-006` → `data.missing_function` disebutkan; `ERR-AZ-010` → identitas belum dikenal Authority, coba beberapa saat lagi; `ERR-ACR-003` → tidak dapat mengubah kewenangan sendiri.

### FR-USR-005: Status Keamanan dan Logout Paksa
**Prioritas:** Should · **Layar:** SCR-13 · **Sumber:** FR-LOGIN-008, FR-SESSION-003 PRD Autentikasi  
**Deskripsi:** Panel "Keamanan akun" menampilkan status akun, dan admin dapat mengakhiri seluruh sesi pengguna. Tindakan ini langsung berlaku, tanpa pengajuan.  
**Alur utama:**
1. Panel memuat status kunci, masa berlaku kata sandi, faktor MFA, dan jumlah sesi aktif.
2. Tombol logout paksa membuka dialog yang menyebut nama pengguna dan akibatnya, serta meminta alasan.
3. Setelah berhasil, status dimuat ulang dan jumlah sesi yang dicabut ditampilkan.

**Alur alternatif:** Tombol ketiga tindakan hanya tampil bila pengguna memegang izinnya, dan tidak tampil pada akun sendiri maupun API client.  
**Alur pengecualian:** Panel gagal dimuat → keterangan "tidak dapat dimuat" tanpa menghalangi bagian lain; `ERR-ADM-001` → pengguna belum memiliki kredensial; `ERR-ADM-007` → tawarkan coba lagi.

### FR-USR-006: Paksa Ganti Kata Sandi
**Prioritas:** Should · **Layar:** SCR-13 · **Sumber:** FR-LOGIN-008, FR-PWD-007 PRD Autentikasi  
**Deskripsi:** Admin mewajibkan pengguna mengganti kata sandi pada login berikutnya.  
**Alur utama:**
1. Dialog menjelaskan bahwa kata sandi saat ini masih dapat dipakai untuk login dan sesi yang aktif tidak berakhir, lalu meminta alasan.
2. Setelah berhasil, panel menampilkan "wajib ganti kata sandi".

**Alur alternatif:** Bila kewajiban itu sudah berlaku, tombolnya dinonaktifkan dengan keterangan.

### FR-USR-007: Membuka Kunci Akun
**Prioritas:** Must · **Layar:** SCR-13 · **Sumber:** FR-LOGIN-008, FR-LOGIN-004 PRD Autentikasi  
**Deskripsi:** Admin membuka akun yang terkunci sementara atau permanen, termasuk akun sesama Bank Administrator.  
**Alur utama:**
1. Tombol hanya aktif bila akun sedang terkunci.
2. Dialog menyebut jenis penguncian dan mengingatkan admin untuk memastikan identitas peminta, lalu meminta alasan.
3. Setelah berhasil, status dimuat ulang.

**Alur alternatif:** Bila akun juga disuspensi, dialog menjelaskan bahwa pengguna tetap tidak dapat login.  
**Alur pengecualian:** `ERR-ADM-005` → muat ulang status; `ERR-ADM-006` → tampilkan waktu tunggu dari `retry_after`; `ERR-ADM-004` → jelaskan bahwa admin lain diperlukan.

## 8.6 Lisensi

### FR-LCS-001: Melihat Katalog dan Lisensi
**Prioritas:** Must · **Layar:** SCR-08, SCR-16, SCR-17 · **Sumber:** FR-CAT-001, FR-LIC-001, FR-AUD-001 PRD Product License  
**Deskripsi:** Mencari lisensi menurut korporasi, produk, status efektif, atau tanggal akhir.  
**Alur utama:**
1. Status efektif ditampilkan dari modul dan tidak dihitung ulang di portal.
2. Filter siap pakai "berakhir dalam 30 hari" memakai `ends_before`.

**Alur alternatif:** Bila korporasi tidak `ACTIVE`, status korporasi tampil di samping status lisensi.  
**Alur pengecualian:** `ERR-PL-001` → halaman tidak ditemukan.

### FR-LCS-002: Mengajukan Perubahan Lisensi
**Prioritas:** Must · **Layar:** SCR-17 · **Sumber:** FR-LIC-003 sampai FR-LIC-007 PRD Product License  
**Deskripsi:** Memberi, mengubah, memperpanjang, menyuspensi, mengaktifkan kembali, atau mengakhiri lisensi.  
**Alur utama:**
1. Produk `RETIRED` dan produk yang sudah dimiliki tidak dapat dipilih.
2. Fitur bawaan tampil tercentang dan terkunci; fitur opsional dapat dipilih.
3. Tanggal dipilih menurut Asia/Jakarta; tanggal akhir kosong ditulis sebagai "tanpa batas".

**Alur pengecualian:** `ERR-PL-003` → tautan ke lisensi yang ada lewat `data.license_id`; `ERR-PL-004` → ditempelkan ke tanggal; `ERR-PLR-010` → referensi perjanjian wajib.

## 8.7 Workflow Definition

### FR-WFD-001: Melihat Definition
**Prioritas:** Must · **Layar:** SCR-18 · **Sumber:** FR-DEF-001, FR-DEF-002 PRD Workflow  
**Deskripsi:** Menampilkan definition per tipe transaksi, termasuk yang tidak aktif, beserta versinya.  
**Alur utama:**
1. Tahap ditampilkan berurutan dengan batas quorum masing-masing.
2. Versi sebelumnya dapat dibuka untuk dibaca.

**Alur pengecualian:** `ERR-WFL-003` → halaman tidak ditemukan.

### FR-WFD-002: Mengajukan Perubahan Definition
**Prioritas:** Must · **Layar:** SCR-19 · **Sumber:** FR-DEF-004, FR-DEF-005 PRD Workflow  
**Deskripsi:** Membuat, mengubah, atau menonaktifkan definition dengan isi lengkap.  
**Alur utama:**
1. Tipe transaksi tidak dapat diubah setelah dibuat.
2. Form menjelaskan bahwa konfigurasi yang sudah aktif tetap berlaku.
3. Pengajuan dikirim dengan alasan.

**Alur alternatif:** Tidak ada draf di server; portal memperingatkan bila pengguna meninggalkan form yang sudah diisi.  
**Alur pengecualian:** `ERR-WFL-007` → setiap pelanggaran ditempelkan ke tahap terkait; `ERR-WFA-010` → tautan ke pengajuan terbuka.

## 8.8 Aturan Bisnis

Aturan berikut adalah aturan perilaku portal. Aturan bisnis domain tetap di PRD modul.

| ID | Aturan | Status |
|---|---|---|
| BR-BAP-001 | Portal tidak pernah menjadi penentu izin; penolakan modul selalu berlaku | [C] |
| BR-BAP-002 | Access Token dan Refresh Token tidak pernah dikirim ke peramban | [C] |
| BR-BAP-003 | Persetujuan selalu memakai digest dari layar yang ditampilkan, tidak pernah dari pengambilan ulang oleh BFF | [P] |
| BR-BAP-004 | Permintaan yang mengubah data tidak pernah diulang otomatis | [P] |
| BR-BAP-005 | Kegagalan memuat selalu dibedakan dari data kosong | [P] |
| BR-BAP-006 | Pembaruan di latar belakang tidak dihitung sebagai aktivitas pengguna | [C] |
| BR-BAP-007 | Nominal tidak pernah diubah menjadi bilangan floating-point | [P] |
| BR-BAP-008 | Waktu ditampilkan dalam Asia/Jakarta dengan keterangan WIB | [P] |
| BR-BAP-009 | Data pribadi tidak ditulis ke URL, log, telemetri, atau penyimpanan peramban | [P] |
| BR-BAP-010 | Nilai yang tidak dikenal portal (status, peringatan, path) ditampilkan apa adanya, tidak disembunyikan | [P] |
| BR-BAP-011 | Setiap pengajuan atas pengguna korporasi ditandai bantuan bank dan mewajibkan nomor surat | [C] |

---

# 9. User Story & Kriteria Penerimaan

## US-BAP-001 — Masuk ke Portal
**Sebagai** Bank Administrator, **saya ingin** login dengan kata sandi dan MFA, **agar** hanya saya yang dapat memakai akun saya.

**Kebutuhan:** FR-SES-001, FR-SES-002

**Kriteria Penerimaan:**
- **Given** kredensial benar, **When** saya memasukkan kode TOTP yang sah, **Then** Kotak Masuk terbuka dan cookie sesi baru dibuat.
- **Given** saya sudah login, **When** saya memeriksa penyimpanan dan respons di peramban, **Then** tidak ada Access Token atau Refresh Token.

**Skenario negatif:**
- Username atau kata sandi salah → pesan yang sama untuk keduanya.
- Langkah MFA dibiarkan lebih dari 10 menit → kembali ke login.

## US-BAP-002 — Tetap Masuk Selama Bekerja
**Sebagai** Bank Administrator, **saya ingin** sesi berlanjut selama saya bekerja, **agar** isian saya tidak hilang.

**Kebutuhan:** FR-SES-004

**Kriteria Penerimaan:**
- **Given** saya mengisi form selama 20 menit tanpa berpindah halaman, **When** saya mengajukan, **Then** pengajuan berhasil tanpa login ulang.
- **Given** saya meninggalkan komputer dengan layar onboarding yang memperbarui diri, **When** 15 menit berlalu, **Then** sesi tetap berakhir.

**Skenario negatif:**
- Dua tab me-refresh bersamaan → hanya satu refresh terkirim ke Authentication dan sesi tidak dicabut.

## US-BAP-003 — Menemukan Pekerjaan
**Sebagai** signer, **saya ingin** melihat semua pengajuan yang menunggu saya di satu tempat, **agar** tidak ada yang kedaluwarsa.

**Kebutuhan:** FR-INB-001

**Kriteria Penerimaan:**
- **Given** ada pengajuan di Corporate dan Product License, **When** saya membuka Kotak Masuk, **Then** keduanya tampil, diurutkan dari batas waktu terdekat.
- **Given** Product License tidak tersedia, **When** saya membuka Kotak Masuk, **Then** pengajuan Corporate tetap tampil dan ada keterangan bahwa pengajuan lisensi tidak dapat dimuat.

**Skenario negatif:**
- Pengajuan yang saya buat sendiri → tidak ada di tab "Menunggu Saya".

## US-BAP-004 — Menyetujui dengan Yakin
**Sebagai** signer, **saya ingin** melihat perbedaan dan peringatan sebelum menyetujui, **agar** saya tahu akibat keputusan saya.

**Kebutuhan:** FR-INB-002, FR-INB-003

**Kriteria Penerimaan:**
- **Given** pengajuan mematikan MFA wajib, **When** saya membukanya, **Then** peringatan `MFA_WEAKENED` tampil sebagai kalimat di atas perbedaan.
- **Given** isi yang saya lihat masih sama, **When** saya menyetujui, **Then** digest dari layar itu dikirim dan hasilnya tampil.

**Skenario negatif:**
- Digest tidak cocok → tidak ada yang disetujui dan isi terbaru dimuat untuk dibaca ulang.
- Signer lain sudah memutuskan → keputusan itu ditampilkan, bukan galat umum.

## US-BAP-005 — Mendaftarkan Korporasi
**Sebagai** maker, **saya ingin** mengisi registrasi bertahap dan menyimpannya, **agar** saya dapat menunggu dokumen yang belum lengkap.

**Kebutuhan:** FR-CRP-002, FR-CRP-003

**Kriteria Penerimaan:**
- **Given** saya baru mengisi dua langkah, **When** saya menyimpan dan membukanya besok, **Then** isian saya kembali seperti semula.
- **Given** email admin kedua sudah dipakai, **When** saya mengajukan, **Then** galat tampil di email admin kedua dan isian lain tetap ada.

**Skenario negatif:**
- Draf yang sama diubah di tab lain → saya diminta memilih, dan tidak ada isian yang hilang.

## US-BAP-006 — Menyelesaikan Onboarding
**Sebagai** maker, **saya ingin** tahu mengapa onboarding berhenti, **agar** saya dapat memperbaikinya.

**Kebutuhan:** FR-CRP-004

**Kriteria Penerimaan:**
- **Given** onboarding `ACTION_REQUIRED` pada langkah Identity, **When** saya membuka tab onboarding, **Then** admin dan field yang ditolak disebutkan beserta pilihan memperbaikinya.

**Skenario negatif:**
- Onboarding sudah dilanjutkan admin lain → status terbaru tampil.

## US-BAP-007 — Menambah Admin Bank
**Sebagai** maker, **saya ingin** dituntun membuat identitas lalu perannya, **agar** admin baru benar-benar dapat bekerja.

**Kebutuhan:** FR-USR-002, FR-USR-004

**Kriteria Penerimaan:**
- **Given** identitas sudah ditandatangani, **When** saya membuka detailnya, **Then** portal menampilkan bahwa perannya belum ada dan menawarkan pengajuan peran.

**Skenario negatif:**
- Memilih `bank_maker` dan `bank_signer` sekaligus → ditolak di form, dan modul tetap menolak bila dikirim.

## US-BAP-008 — Membantu Korporasi
**Sebagai** maker, **saya ingin** mengubah pengguna korporasi atas surat resmi, **agar** korporasi yang kehilangan adminnya dapat pulih.

**Kebutuhan:** FR-USR-002, FR-USR-004, FR-USR-005, FR-USR-006, FR-USR-007

**Kriteria Penerimaan:**
- **Given** saya membuka pengguna korporasi, **When** saya mengajukan perubahan, **Then** nomor surat wajib diisi dan form ditandai sebagai bantuan bank.
- **Given** pengguna memiliki akses rekening, **When** perubahan perannya disetujui, **Then** akses rekeningnya tidak berubah.
- **Given** akun pengguna terkunci permanen, **When** saya membuka kuncinya dengan alasan, **Then** pengguna dapat login lagi tanpa pengajuan.

**Skenario negatif:**
- Tanpa nomor surat → tidak dapat diajukan.

## US-BAP-009 — Memberi dan Memperpanjang Lisensi
**Sebagai** maker, **saya ingin** melihat lisensi yang segera berakhir, **agar** layanan korporasi tidak terputus.

**Kebutuhan:** FR-LCS-001, FR-LCS-002

**Kriteria Penerimaan:**
- **Given** ada lisensi yang berakhir 20 hari lagi, **When** saya memilih "berakhir dalam 30 hari", **Then** lisensi itu tampil dan dapat langsung diperpanjang.

**Skenario negatif:**
- Produk sudah dimiliki → portal menawarkan membuka lisensi yang ada.

## US-BAP-010 — Mengatur Workflow Definition
**Sebagai** maker, **saya ingin** mengubah batas workflow per tipe transaksi, **agar** kontrol minimum bank terpenuhi.

**Kebutuhan:** FR-WFD-001, FR-WFD-002

**Kriteria Penerimaan:**
- **Given** saya menaikkan quorum minimum, **When** saya mengajukan, **Then** portal menjelaskan bahwa konfigurasi aktif tidak langsung berubah.

**Skenario negatif:**
- Meninggalkan form yang sudah diisi → peringatan tampil lebih dulu.

## US-BAP-011 — Bekerja Sesuai Peran
**Sebagai** viewer, **saya ingin** hanya melihat yang dapat saya pakai, **agar** saya tidak mencoba tindakan yang akan ditolak.

**Kebutuhan:** FR-NAV-001

**Kriteria Penerimaan:**
- **Given** saya hanya memegang `bank_viewer`, **When** saya membuka detail korporasi, **Then** tidak ada tombol ubah, setujui, atau batalkan.

**Skenario negatif:**
- Saya membuka alamat form secara langsung → halaman tidak berwenang, dan modul tetap menolak bila permintaan dikirim.

## 9.1 Keterlacakan

| Kebutuhan | Prioritas | User story | Aturan |
|---|---|---|---|
| FR-SES-001 | Must | US-BAP-001 | BR-BAP-002 |
| FR-SES-002 | Must | US-BAP-001 | BR-BAP-002 |
| FR-SES-003 | Must | US-BAP-007 | BR-BAP-009 |
| FR-SES-004 | Must | US-BAP-002 | BR-BAP-006 |
| FR-SES-005 | Must | US-BAP-001 | BR-BAP-009 |
| FR-SES-006 | Should | US-BAP-001 | BR-BAP-002 |
| FR-NAV-001 | Must | US-BAP-011 | BR-BAP-001 |
| FR-NAV-002 | Must | US-BAP-003 | BR-BAP-009 |
| FR-INB-001 | Must | US-BAP-003 | BR-BAP-005 |
| FR-INB-002 | Must | US-BAP-004 | BR-BAP-010 |
| FR-INB-003 | Must | US-BAP-004 | BR-BAP-003, BR-BAP-004 |
| FR-INB-004 | Must | US-BAP-004 | BR-BAP-004 |
| FR-CRP-001 | Must | US-BAP-005 | BR-BAP-005 |
| FR-CRP-002 | Must | US-BAP-005 | BR-BAP-004, BR-BAP-007 |
| FR-CRP-003 | Should | US-BAP-005 | BR-BAP-009 |
| FR-CRP-004 | Must | US-BAP-006 | BR-BAP-006 |
| FR-CRP-005 | Must | US-BAP-005 | BR-BAP-004, BR-BAP-007 |
| FR-USR-001 | Must | US-BAP-007, US-BAP-008 | BR-BAP-005 |
| FR-USR-002 | Must | US-BAP-007, US-BAP-008 | BR-BAP-011 |
| FR-USR-003 | Should | US-BAP-008 | BR-BAP-009 |
| FR-USR-004 | Must | US-BAP-007, US-BAP-008 | BR-BAP-007, BR-BAP-011 |
| FR-USR-005 | Should | US-BAP-008 | BR-BAP-001 |
| FR-USR-006 | Should | US-BAP-008 | BR-BAP-001 |
| FR-USR-007 | Must | US-BAP-008 | BR-BAP-001 |
| FR-LCS-001 | Must | US-BAP-009 | BR-BAP-008 |
| FR-LCS-002 | Must | US-BAP-009 | BR-BAP-004, BR-BAP-008 |
| FR-WFD-001 | Must | US-BAP-010 | BR-BAP-010 |
| FR-WFD-002 | Must | US-BAP-010 | BR-BAP-004 |

---

# 10. Arsitektur

Jaringan, Kong, dan kontrak respons mengikuti Konvensi Platform. Struktur service Go (§2 Konvensi Platform) tidak berlaku bagi portal; penggantinya ada di §10.3.

## 10.1 Gaya Arsitektur

Portal adalah satu aplikasi Laravel yang menyajikan halaman React lewat Inertia. Rute, sesi, dan otorisasi tampilan berada di server; React menangani interaksi. Peramban tidak pernah memanggil Kong atau modul, dan tidak ada API publik milik portal.

```mermaid
flowchart TB
    subgraph Peramban
        P["Halaman React"]
        C["Komponen bersama"]
    end
    subgraph Laravel["BFF Laravel"]
        M["Middleware: sesi, CSRF, refresh token"]
        H["Controller per layar"]
        V["Penyusun view model"]
        A["Client API per modul"]
    end
    R[("Redis")]
    K["Kong"]
    P --> C
    P -- "Inertia, cookie sesi" --> M
    M --> H
    H --> V
    V --> A
    M --> R
    A --> K
```

## 10.2 Tumpukan Teknologi

| Lapisan | Teknologi | Alasan |
|---|---|---|
| BFF | Laravel (PHP) | Sudah ditetapkan di §3 Konvensi Platform |
| Penghubung UI | Inertia | Halaman React tanpa membuat API terpisah untuk peramban |
| UI | React dan TypeScript | Form bertahap dan tampilan perbedaan membutuhkan interaksi yang kaya [C] |
| Build | Vite | Bawaan Laravel |
| Tabel dan form | TanStack Table, React Hook Form, Zod | Tipe dan validasi format di satu tempat |
| Gaya | Tailwind CSS dengan komponen berbasis Radix UI | Aksesibilitas dasar sudah ditangani |
| Sesi dan cache | Redis 7 | Sama dengan platform |
| Pengujian | Pest, Vitest, Testing Library, Playwright, axe | Dari unit sampai alur penuh |
| Observabilitas | OpenTelemetry | Satu trace dari portal sampai modul |

Versi ditetapkan saat repositori dibuat, yaitu rilis stabil yang masih didukung pada saat itu.

## 10.3 Struktur Direktori

```
app/
  Http/Controllers/{Auth,Inbox,Corporate,User,License,Workflow,Account}/
  Http/Middleware/            # EnsurePortalSession, RefreshAccessToken, SecurityHeaders
  Integrations/
    Kong/                     # Client HTTP dasar: header, batas waktu, envelope, galat
    {Authentication,Identity,Authority,Corporate,ProductLicense,Workflow}/
                              # Client, DTO, Mapper per modul
  Requests/                   # RequestSummary, RequestDetail, adapter pengajuan per modul
  Session/                    # Sesi Portal, kunci refresh, Sesi Pra-Login
resources/js/
  pages/                      # Satu folder per layar
  components/                 # Komponen bersama (§7.4)
  lib/                        # Format uang, tanggal, kamus status dan galat
  locales/{id,en}/
tests/{Feature,Contract,Browser}/
```

Pengajuan dari kelima modul ditangani lewat satu antarmuka adapter (`list`, `get`, `approve`, `reject`, `cancel`). Modul baru cukup menambah satu adapter dan kamusnya.

## 10.4 Aturan Client API

| Aturan | Nilai |
|---|---|
| Alamat | Hanya Kong, lewat konfigurasi lingkungan |
| Header | `Authorization: Bearer` (atau `Basic` pada rute tanpa token, §5.3 Konvensi Platform), `X-Client-IP`, `X-Request-Id`, `traceparent`, `User-Agent` dan `Accept-Language` pengguna |
| Batas waktu | Sambungan 2 detik; baca 5 detik; tulis 15 detik |
| Pengulangan | `GET` diulang satu kali untuk galat jaringan, 502, dan 503; permintaan tulis tidak pernah diulang |
| Penentu sukses | `code` sama dengan `"00"`, bukan status HTTP, karena galat bisnis memakai HTTP 200 |
| Tipe data | DTO mengubah string menjadi tipe yang tepat; nominal tetap string |
| Paralel | Panggilan yang tidak saling bergantung dikirim bersamaan |

**Hasil tulis yang tidak pasti.** Bila permintaan tulis melewati batas waktu, portal tidak menyatakan gagal. Portal menampilkan "status belum dapat dipastikan", lalu memeriksa daftar pengajuan atau detailnya. Pengajuan ganda dicegah modul, karena satu subjek hanya boleh memiliki satu pengajuan `PENDING`.

## 10.5 Deployment

- Satu container `bank-admin-portal` di `docker-compose`, ditambah ingress yang hanya dapat dijangkau dari VPN bank.
- Aplikasi stateless; seluruh state ada di Redis, sehingga instance dapat ditambah.
- Secret `bank-admin-bff` diisi lewat environment variable, tidak ditulis di repositori.
- Aset peramban diberi nama menurut isinya dan disajikan dari origin yang sama; tidak ada CDN pihak ketiga.
- Setelah rilis, Inertia mendeteksi perubahan versi aset dan memuat ulang halaman pada navigasi berikutnya, bukan saat form sedang diisi.

---

# 11. Integrasi API

Bagian ini memetakan layar ke endpoint. Bentuk request, response, dan aturan validasinya ada di §11 PRD modul dan tidak disalin. Seluruh endpoint dipanggil BFF lewat Kong.

## 11.1 Authentication

Rujukan: §11.1–§11.6 dan §11.8 PRD Autentikasi. Prefiks `/api/v1/auth`.

| Layar | Endpoint | Galat yang ditangani khusus |
|---|---|---|
| SCR-01 | `POST /admin/login` | `ERR-LOGIN-001`, `ERR-LOGIN-003`, `ERR-RATE-001` |
| SCR-02 | `POST /mfa/otp/sms`, `POST /mfa/otp/wa` | `ERR-MFA-004`, `ERR-MFA-008`, `ERR-MFA-011` |
| SCR-02 | `POST /mfa/verify` | `ERR-MFA-001`, `ERR-MFA-002`, `ERR-MFA-004`, `ERR-LOGIN-004` |
| SCR-03 | `POST /setup/password` | `ERR-SETUP-001`, `ERR-SETUP-002`, `ERR-PWD-001..009` |
| SCR-03 | `POST /setup/phone/send`, `POST /setup/phone/verify` | `ERR-SETUP-001`, `ERR-SETUP-002`, `ERR-CONTACT-001..004` |
| SCR-03 | `POST /setup/mfa/enroll`, `POST /setup/mfa/confirm`, `POST /setup/complete` | `ERR-SETUP-001`, `ERR-SETUP-002`, `ERR-MFA-001` |
| SCR-04 | `POST /admin/password/forgot` | `ERR-RATE-001` |
| SCR-04 | `POST /password/reset` | `ERR-PWD-001..009`, `ERR-PWD-011..013` |
| Semua | `POST /token/refresh` | `ERR-TOKEN-001..003` |
| Semua | `POST /logout` | — |
| SCR-20 | `POST /password/change` | `ERR-PWD-001..010` |
| SCR-20 | `GET /mfa/factors`, `POST /mfa/totp/enroll`, `POST /mfa/totp/confirm`, `DELETE /mfa/factors/{factor_id}` | — |
| SCR-20 | `POST /mfa/fido2/register/begin`, `POST /mfa/fido2/register/complete` | — |
| SCR-20 | `GET /devices`, `PATCH /devices/{device_id}`, `DELETE /devices/{device_id}` | — |
| SCR-20 | `GET /sessions`, `DELETE /sessions/{session_id}` | — |
| SCR-13 | `GET /admin/users/{identity_id}/security` | `ERR-ADM-001`, `ERR-ADM-007` |
| SCR-13 | `DELETE /admin/users/{identity_id}/sessions`, `POST /admin/users/{identity_id}/force-password-change` | `ERR-ADM-001..004`, `ERR-ADM-007` |
| SCR-13 | `POST /admin/users/{identity_id}/unlock` | `ERR-ADM-001..007` |

`POST /admin/login`, `POST /mfa/verify`, `POST /setup/*`, `POST /admin/password/forgot`, `POST /password/reset`, dan `POST /token/refresh` memakai kredensial client `bank-admin-bff`.

## 11.2 Corporate

Rujukan: §11.2 PRD Corporate. Prefiks `/api/v1/corporate/admin`.

| Layar | Endpoint | ID | Izin |
|---|---|---|---|
| SCR-07 | `GET /corporates` | API-CORP-01 | `corporate.admin.read` |
| SCR-08, SCR-11 | `GET /corporates/{corporate_id}` | API-CORP-02 | `corporate.admin.read` |
| SCR-08 | `GET /corporates/{corporate_id}/history` | API-CORP-03 | `corporate.admin.read` |
| SCR-08 | `GET /corporates/{corporate_id}/onboarding` | API-CORP-04 | `corporate.admin.read` |
| SCR-08 | `POST /corporates/{corporate_id}/onboarding/resume` | API-CORP-05 | `corporate.change.submit` |
| SCR-09, SCR-11 | `POST /change-requests` | API-CORP-06 | `corporate.change.submit` |
| SCR-05 | `GET /change-requests` | API-CORP-07 | `corporate.admin.read` |
| SCR-06 | `GET /change-requests/{request_id}` | API-CORP-08 | `corporate.admin.read` |
| SCR-06 | `POST /change-requests/{request_id}/approve` | API-CORP-09 | `corporate.change.approve` |
| SCR-06 | `POST /change-requests/{request_id}/reject` | API-CORP-10 | `corporate.change.approve` |
| SCR-06 | `POST /change-requests/{request_id}/cancel` | API-CORP-11 | `corporate.change.submit` |
| SCR-09, SCR-10, SCR-11 | `/change-request-drafts` (buat, daftar, baca, simpan, buang) | API-CORP-13..17 | `corporate.change.submit` |

## 11.3 Identity

Rujukan: §11.3 dan §11.4 PRD Identity. Prefiks `/api/v1/identity`.

| Layar | Endpoint | Izin |
|---|---|---|
| SCR-12 | `GET /admin/bank-users` | `identity.admin.read` |
| SCR-08 | `GET /admin/corporates/{corporate_id}/users` | `identity.admin.read` |
| SCR-08 | `GET /admin/corporates/{corporate_id}/api-clients` dan `/{identity_id}` | `identity.admin.read` |
| SCR-08 | `GET /admin/corporates/{corporate_id}/change-requests` | `identity.admin.read` |
| SCR-13, SCR-14 | `GET /admin/users/{identity_id}` | `identity.admin.read` |
| SCR-13 | `POST /admin/users/{identity_id}/national-id/reveal` | `identity.pii.reveal` |
| SCR-05 | `GET /admin/change-requests` | `identity.admin.read` |
| SCR-06 | `GET /admin/change-requests/{request_id}` | `identity.admin.read` |
| SCR-14 | `POST /admin/change-requests` | `identity.request.submit` |
| SCR-06 | `POST /admin/change-requests/{request_id}/sign`, `/reject` | `identity.request.sign` |
| SCR-06 | `POST /admin/change-requests/{request_id}/cancel` | `identity.request.submit` |
| SCR-20 | `GET /me`, `POST /me/contacts/verify`, `POST /me/contacts/resend` | Login saja |

Pengajuan yang dibuat admin korporasi dapat dibaca, tetapi tombol keputusannya tidak ditampilkan. Email dan ponsel yang diajukan tampil lengkap hanya selama pengajuan `PENDING`.

## 11.4 Authority

Rujukan: §11.2 dan §11.3 PRD Authority. Prefiks `/api/v1/authority/admin`, kecuali `GET /me`.

| Layar | Endpoint | ID | Izin |
|---|---|---|---|
| Semua | `GET /api/v1/authority/me` | API-AZ-01 | Login saja |
| SCR-15 | `GET /roles` | API-AZ-12 | `authority.admin.read` |
| SCR-08, SCR-12 | `GET /users` | API-AZ-13 | `authority.admin.read` |
| SCR-13, SCR-15 | `GET /users/{identity_id}` dan `/history` | API-AZ-14 | `authority.admin.read` |
| SCR-08, SCR-12 | `GET /scopes` | API-AZ-15 | `authority.admin.read` |
| SCR-15 | `POST /change-requests` | API-AZ-16 | `authority.change.submit` |
| SCR-05, SCR-06 | `GET /change-requests` dan `/{request_id}` | API-AZ-17 | `authority.admin.read` |
| SCR-06 | `POST /change-requests/{request_id}/approve`, `/reject`, `/cancel` | API-AZ-18 | `authority.change.approve`, `authority.change.submit` |

API-AZ-18 hanya berlaku untuk pengajuan yang dibuat bank. Pengajuan yang dibuat admin korporasi dapat dibaca, tetapi tombol keputusannya tidak ditampilkan.

## 11.5 Product License

Rujukan: §11.2 PRD Product License. Prefiks `/api/v1/license/admin`.

| Layar | Endpoint | ID | Izin |
|---|---|---|---|
| SCR-16, SCR-17 | `GET /products` | API-PL-01 | `license.admin.read` |
| SCR-08, SCR-16 | `GET /licenses` | API-PL-02 | `license.admin.read` |
| SCR-17 | `GET /licenses/{license_id}` dan `/history` | API-PL-03, API-PL-04 | `license.admin.read` |
| SCR-17 | `POST /change-requests` | API-PL-05 | `license.change.submit` |
| SCR-05, SCR-06 | `GET /change-requests` dan `/{request_id}` | API-PL-06, API-PL-07 | `license.admin.read` |
| SCR-06 | `POST /change-requests/{request_id}/approve`, `/reject` | API-PL-08, API-PL-09 | `license.change.approve` |
| SCR-06 | `POST /change-requests/{request_id}/cancel` | API-PL-10 | `license.change.submit` |

## 11.6 Workflow

Rujukan: §11.5 PRD Workflow. Prefiks `/api/v1/workflow/admin`.

| Layar | Endpoint | Izin |
|---|---|---|
| SCR-09, SCR-11, SCR-15, SCR-18 | `GET /definitions` | `workflow.definition.read` |
| SCR-18 | `GET /definitions/{definition_id}/versions` | `workflow.definition.read` |
| SCR-19 | `POST /definition-changes` | `workflow.definition.submit` |
| SCR-05, SCR-06 | `GET /approvals` dan `/{approval_id}` | `workflow.definition.read` |
| SCR-06 | `POST /approvals/{approval_id}/approve`, `/reject` | `workflow.definition.approve` |
| SCR-06 | `POST /approvals/{approval_id}/cancel` | `workflow.definition.submit` |

## 11.7 Pemetaan Galat Pengajuan

| Keadaan | Identity | Corporate | Authority | Product License | Workflow | Perilaku portal |
|---|---|---|---|---|---|---|
| Tidak ditemukan | `ERR-CR-001` | `ERR-CCR-001` | `ERR-ACR-001` | `ERR-PLR-001` | `ERR-WFA-001` | Halaman tidak ditemukan |
| Maker sendiri | `ERR-CR-002` | `ERR-CCR-002` | `ERR-ACR-002` | `ERR-PLR-002` | `ERR-WFA-002` | Jelaskan bahwa signer harus orang lain |
| Signer adalah subjek | `ERR-CR-003` | — | `ERR-ACR-003` | — | — | Jelaskan bahwa signer lain diperlukan |
| Sudah diputuskan | `ERR-CR-004` | `ERR-CCR-003` | `ERR-ACR-004` | `ERR-PLR-003` | `ERR-WFA-003` | Muat ulang dan tampilkan keputusannya |
| Digest tidak cocok | `ERR-CR-005` | `ERR-CCR-004` | `ERR-ACR-005` | `ERR-PLR-004` | `ERR-WFA-004` | Muat ulang dan minta baca ulang |
| Usang | `ERR-CR-005` | `ERR-CCR-006` | `ERR-ACR-007` | `ERR-PLR-006` | `ERR-WFA-006` | Tawarkan pengajuan baru kepada maker |
| Kedaluwarsa | `ERR-CR-006` | `ERR-CCR-005` | `ERR-ACR-006` | `ERR-PLR-005` | `ERR-WFA-005` | Tawarkan pengajuan baru kepada maker |
| Tidak berwenang | `ERR-CR-007` | `ERR-CCR-007` | `ERR-ACR-008` | `ERR-PLR-007` | `ERR-WFA-007` | Jelaskan dan perbarui daftar izin |
| Izin tidak dapat diperiksa | `ERR-CR-008` | `ERR-CCR-008` | — | `ERR-PLR-007` | `ERR-WFA-008` | Tawarkan coba lagi |
| Perlu AAL2 | `ERR-CR-009` | `ERR-CCR-009` | `ERR-ACR-009` | `ERR-PLR-008` | `ERR-WFA-009` | Minta login ulang dengan MFA |
| Masih ada pengajuan | `ERR-CR-012` | `ERR-CCR-010` | `ERR-ACR-010` | `ERR-PLR-009` | `ERR-WFA-010` | Tautan ke pengajuan terbuka |
| Nomor surat kosong | `ERR-CR-010` | — | `ERR-ACR-011` | — | — | Tandai field nomor surat |

Identity memakai satu kode untuk digest tidak cocok dan usang. Portal memuat ulang detailnya, lalu membedakannya dari status pengajuan. Product License memakai satu kode untuk tidak berwenang dan izin yang tidak dapat diperiksa, sehingga pesannya menyebut kedua kemungkinan.

## 11.8 Kamus Peringatan

| Kode | Modul | Kalimat di layar |
|---|---|---|
| `MFA_WEAKENED` | Corporate | Kewajiban MFA untuk korporasi ini akan dimatikan |
| `NO_LIMITS` | Corporate, Authority | Belum ada limit; transaksi akan ditolak |
| `LIMIT_REMOVED` | Corporate | Ada limit yang dihapus; transaksi jenis itu akan ditolak |
| `FINAL_ACTION` | Corporate, Product License | Tindakan ini tidak dapat dibatalkan |
| `NO_ACCOUNTS` | Authority | Pengguna belum memiliki akses rekening |
| `LIMIT_RAISED` | Authority | Limit pengguna dinaikkan |
| `ADMIN_ROLE_GRANTED` | Authority | Pengguna akan menjadi admin |
| `NO_END_DATE` | Product License | Lisensi berlaku tanpa batas waktu |
| `FEATURE_REMOVED` | Product License | Ada fitur yang tidak akan tersedia lagi |
| `PERIOD_SHORTENED` | Product License | Masa berlaku menjadi lebih pendek |

Kode yang belum ada di kamus tetap ditampilkan beserta kodenya (BR-BAP-010).

## 11.9 Kategori Galat Umum

| Kategori | Pemicu | Perilaku portal |
|---|---|---|
| Validasi | `ERR-REQUEST-003` | Ditempelkan ke field menurut `data`; fokus pindah ke galat pertama |
| Aturan bisnis | Kode modul lain | Pesan di atas form; isian tetap ada |
| Sesi berakhir | HTTP 401, `code_client` `"05"` | Login ulang, lalu kembali ke layar semula |
| Batas laju | HTTP 429 | Hitung mundur sebelum dapat mencoba lagi |
| Gangguan modul | HTTP 5xx, batas waktu | Bagian layar itu menampilkan tombol coba lagi dan `trace_id` |
| Salah konfigurasi | HTTP 401 atau 403 dari `basic-auth` atau `acl` Kong | Pesan gangguan umum dan alert ke tim portal |

Teks galat dipilih portal menurut `code` agar tersedia dalam dua bahasa. Bila `code` belum ada di kamus, `title` dan `detail` dari modul dipakai.

---

# 12. Sesi dan State

## 12.1 Penyimpanan di Redis

| Kunci | Isi | Umur |
|---|---|---|
| `bap:prelogin:{id}` | `mfa_session_token` atau `setup_token`, faktor yang tersedia, langkah tersisa, tujuan setelah login | 10 menit untuk MFA (`mfa_session_expires_in`); 30 menit untuk penyiapan akun (`setup_expires_in`) |
| `bap:session:{id}` | Access Token, Refresh Token, waktu kedaluwarsa, `session_id`, `identity_id`, peran, izin, waktu aktivitas terakhir | Sampai batas absolut sesi, paling lama 8 jam |
| `bap:refresh-lock:{id}` | Kunci agar hanya satu refresh berjalan per sesi | 20 detik |
| `bap:cache:{kelompok}:{kunci}` | Data rujukan (§12.3) | Sesuai kelompok |

Isi token dienkripsi dengan kunci aplikasi sebelum ditulis ke Redis. Redis untuk portal memakai kredensial tersendiri. Bila Redis tidak tersedia, portal menolak login dan permintaan baru; tidak ada cadangan berupa token di cookie.

## 12.2 Cookie

| Cookie | Isi | Atribut |
|---|---|---|
| `__Host-bap_prelogin` | ID Sesi Pra-Login | `HttpOnly`, `Secure`, `SameSite=Strict`, umur sama dengan Sesi Pra-Login |
| `__Host-bap_session` | ID Sesi Portal | `HttpOnly`, `Secure`, `SameSite=Strict`, tidak melewati batas absolut |

Cookie pra-login terpisah dari cookie sesi, sehingga aturan §16.7 PRD Autentikasi tetap terpenuhi: cookie sesi baru ditulis setelah MFA dan penyiapan akun selesai, dan ID-nya selalu baru.

## 12.3 State di Peramban dan Cache

| Data | Tempat | Aturan |
|---|---|---|
| Filter, halaman, dan tab | URL | Tanpa data pribadi; pencarian nama pengguna dikirim lewat body ke BFF |
| Isian form | Memori halaman | Hilang saat tab ditutup; draf hanya di Corporate |
| Katalog produk, katalog peran | Cache Redis | 5 menit |
| Tipe transaksi dari definition | Cache Redis | 5 menit |
| Nama korporasi dan nama pengguna | Cache Redis | 1 menit |
| Pengajuan, kewenangan, status, dan limit | Tidak di-cache | Selalu diambil dari modul |

Halaman ber-sesi dikirim dengan `Cache-Control: no-store`, sehingga tombol mundur setelah logout tidak menampilkan data.

## 12.4 Tautan dari Email

Cookie `SameSite=Strict` tidak dikirim saat portal dibuka dari aplikasi email berbasis web, sehingga pengguna yang sudah login akan terlihat belum login. Tautan email karena itu menuju `/open?to=<alamat>`: halaman tanpa data yang memindahkan pengguna ke tujuannya dari dalam origin portal, sehingga cookie ikut terkirim. Nilai `to` hanya diterima bila berupa path pada daftar layar §7.2.

---

# 13. Telemetri dan Jejak Aktivitas UI

Portal tidak memancarkan domain event dan tidak terhubung ke Kafka. Bukti siapa mengubah apa berada di histori modul. Telemetri berikut hanya untuk memahami pemakaian dan gangguan.

| Event | Dipancarkan saat | Atribut |
|---|---|---|
| `portal.login_completed` | Sesi Portal dibuat | Jenis faktor |
| `portal.session_ended` | Sesi berakhir | Penyebab: logout, idle, absolut, dicabut |
| `portal.screen_viewed` | Layar dibuka | `SCR-xx`, lama muat |
| `portal.request_submitted` | Pengajuan diterima modul | Modul, jenis |
| `portal.request_decided` | Keputusan diterima modul | Modul, keputusan, lama pengajuan dibuka |
| `portal.digest_mismatch` | Digest ditolak | Modul |
| `portal.api_failed` | Panggilan gagal | Modul, endpoint, `code`, `trace_id` |
| `portal.unknown_value` | Nilai tidak dikenal ditampilkan | Jenis dan nilai |
| `portal.mfa_bypass_rejected` | Login tanpa MFA diterima dari Authentication | — (kejadian keamanan) |

**Ketentuan:**
- Atribut hanya memuat kode dan ID; tanpa nama, email, nomor, isi form, atau alasan.
- `identity_id` hanya ada di log server, tidak di telemetri peramban.
- Telemetri dikirim ke origin portal sendiri; tidak ada alat analitik pihak ketiga.
- `X-Request-Id` dan `traceparent` menghubungkan satu klik sampai ke modul. `trace_id` ditampilkan pada galat agar dapat disebutkan kepada tim dukungan.

---

# 14. State Layar

## 14.1 Siklus Hidup Bagian Layar

```mermaid
stateDiagram-v2
    [*] --> Memuat
    Memuat --> Terisi : Data diterima
    Memuat --> Kosong : Berhasil tanpa data
    Memuat --> Galat : Gagal atau batas waktu
    Memuat --> TidakBerwenang : Ditolak modul
    Galat --> Memuat : Coba lagi
    Terisi --> Memuat : Filter berubah atau dimuat ulang
```

| State | Tampilan |
|---|---|
| Memuat | Kerangka halaman setelah 300 ms; isi lama tetap tampil saat memuat ulang |
| Kosong | Penjelasan dan langkah berikutnya; dibedakan antara belum ada data dan filter tanpa hasil |
| Galat | Pesan, tombol coba lagi, dan `trace_id`; bagian lain tetap berjalan |
| Tidak berwenang | Izin yang diperlukan, tanpa mengungkap isi data |

## 14.2 Siklus Hidup Form Pengajuan

```mermaid
stateDiagram-v2
    [*] --> Mengisi
    Mengisi --> Meninjau : Format valid
    Meninjau --> Mengisi : Kembali
    Meninjau --> Mengirim : Ajukan
    Mengirim --> Diajukan : Kode 00
    Mengirim --> Mengisi : Galat validasi atau aturan
    Mengirim --> TidakPasti : Batas waktu
    TidakPasti --> Diajukan : Pengajuan ditemukan
    TidakPasti --> Meninjau : Pengajuan tidak ada
    Diajukan --> [*]
```

Selama `Mengirim`, tombol dinonaktifkan. Pengguna yang meninggalkan form pada `Mengisi` atau `Meninjau` diberi peringatan.

## 14.3 Kamus Status Pengajuan

| Status di UI | Identity | Modul lain | Aksi yang mungkin |
|---|---|---|---|
| Menunggu keputusan | `PENDING` | `PENDING` | Signer: setujui, tolak. Maker: batalkan |
| Disetujui | `SIGNED` | `APPROVED` | Buka subjek |
| Ditolak | `REJECTED` | `REJECTED` | Maker: ajukan ulang |
| Dibatalkan | `CANCELLED` | `CANCELLED` | Maker: ajukan ulang |
| Kedaluwarsa | `EXPIRED` | `EXPIRED` | Maker: ajukan ulang |
| Usang | `STALE` | `STALE` | Maker: ajukan ulang |

## 14.4 Siklus Hidup Sesi Portal

```mermaid
stateDiagram-v2
    [*] --> PraLogin : Kata sandi benar
    PraLogin --> Penyiapan : SETUP_REQUIRED
    PraLogin --> Aktif : MFA selesai
    PraLogin --> [*] : 10 menit berlalu
    Penyiapan --> Aktif : Semua langkah selesai
    Penyiapan --> [*] : 30 menit berlalu
    Aktif --> Aktif : Refresh karena ada aktivitas
    Aktif --> Peringatan : 2 menit sebelum idle habis
    Peringatan --> Aktif : Lanjutkan
    Peringatan --> Berakhir : Tidak ada respons
    Aktif --> Berakhir : Logout, dicabut, atau batas absolut
    Berakhir --> [*]
```

Sesi yang berakhir saat form terisi membuka dialog login ulang di atas halaman, sehingga isian di memori tetap ada selama tab tidak ditutup. Isian hanya dipakai lagi bila pengguna yang login adalah orang yang sama.

---

# 15. Sequence Diagram

Kong dihilangkan dari sebagian diagram agar ringkas; seluruh panggilan BFF tetap melewatinya.

## 15.1 Login dengan MFA

```mermaid
sequenceDiagram
    actor U as Bank Administrator
    participant W as Peramban
    participant L as BFF Laravel
    participant R as Redis
    participant A as Authentication
    U->>W: Username dan kata sandi
    W->>L: POST /login
    L->>A: POST /auth/admin/login (Basic, X-Client-IP)
    A-->>L: MFA_REQUIRED, mfa_session_token
    L->>R: Simpan Sesi Pra-Login
    L-->>W: Cookie pra-login, buka SCR-02
    U->>W: Kode TOTP
    W->>L: POST /login/mfa
    L->>A: POST /auth/mfa/verify (Basic)
    A-->>L: Access Token, Refresh Token
    L->>R: Hapus Sesi Pra-Login, simpan Sesi Portal
    L-->>W: Cookie sesi baru, buka Kotak Masuk
```

## 15.2 Refresh Bersamaan

```mermaid
sequenceDiagram
    participant T1 as Permintaan 1
    participant T2 as Permintaan 2
    participant R as Redis
    participant A as Authentication
    T1->>R: Ambil kunci refresh
    R-->>T1: Diperoleh
    T2->>R: Ambil kunci refresh
    R-->>T2: Menunggu
    T1->>A: POST /auth/token/refresh (Basic)
    A-->>T1: Token baru
    T1->>R: Simpan token, lepaskan kunci
    T2->>R: Kunci diperoleh, baca ulang sesi
    R-->>T2: Token sudah baru, tanpa refresh
```

## 15.3 Kotak Masuk

```mermaid
sequenceDiagram
    actor S as Signer
    participant L as BFF Laravel
    participant C as Corporate
    participant I as Identity
    participant Z as Authority
    participant P as Product License
    participant F as Workflow
    S->>L: Buka Kotak Masuk
    par Paralel, batas 5 detik per modul
        L->>C: GET /change-requests?actionable=true
    and
        L->>I: GET /admin/change-requests?signable=true
    and
        L->>Z: GET /change-requests?actionable=true
    and
        L->>P: GET /change-requests?actionable=true
    and
        L->>F: GET /admin/approvals?actionable=true
    end
    P--xL: Batas waktu
    L->>L: Seragamkan, gabungkan, urutkan menurut expires_at
    L-->>S: Empat modul tampil, satu ditandai gagal dimuat
```

## 15.4 Memeriksa dan Menyetujui

```mermaid
sequenceDiagram
    actor S as Signer
    participant W as Peramban
    participant L as BFF Laravel
    participant C as Corporate
    S->>W: Buka pengajuan
    W->>L: GET /requests/corporate/{id}
    L->>C: GET /change-requests/{id}
    C-->>L: changes, warnings, content_digest D1
    L-->>W: Perbedaan, peringatan, D1
    S->>W: Setujui
    W->>L: POST dengan D1
    L->>C: POST /change-requests/{id}/approve (D1)
    alt Digest cocok
        C-->>L: APPROVED
        L-->>W: Hasil dan waktu penerapan
    else ERR-CCR-004 atau ERR-CCR-006
        C-->>L: Galat
        L-->>W: Muat ulang, minta baca ulang
    end
```

## 15.5 Registrasi dengan Draf

```mermaid
sequenceDiagram
    actor M as Maker
    participant L as BFF Laravel
    participant C as Corporate
    M->>L: Selesai langkah 1
    L->>C: POST /change-request-drafts
    C-->>L: draft_id, revision 1
    M->>L: Selesai langkah 2
    L->>C: PUT /change-request-drafts/{id} (revision 1)
    C-->>L: revision 2
    M->>L: Ajukan
    L->>C: POST /change-requests (isi lengkap, draft_id, draft_revision 2)
    alt Admin awal ditolak
        C-->>L: ERR-CORP-006, violations
        L-->>M: Galat di baris admin terkait
    else Diterima
        C-->>L: request_id, PENDING
        L-->>M: Detail pengajuan
    end
```

---

# 16. Desain Keamanan

## 16.1 Model Ancaman

| Ancaman | Contoh | Kontrol |
|---|---|---|
| Pencurian token | XSS membaca token | Token hanya di server (BR-BAP-002); cookie `HttpOnly` |
| XSS | Nama korporasi memuat skrip | Escaping React, larangan `dangerouslySetInnerHTML`, dan CSP |
| CSRF | Situs lain memicu persetujuan | `SameSite=Strict`, token CSRF Laravel, dan `X-Requested-With` |
| Session fixation | ID sesi ditanam sebelum login | ID baru setelah MFA; cookie pra-login terpisah |
| Clickjacking | Portal dibingkai situs lain | `frame-ancestors 'none'` |
| Persetujuan atas isi yang berbeda | Isi berubah setelah dibaca | Digest dari layar (BR-BAP-003) |
| Open redirect | `/open?to=` menuju situs lain | Hanya path pada daftar layar |
| IP palsu | `X-Forwarded-For` dikirim penyerang | `TrustProxies` hanya ingress; `X-Client-IP` tunggal (§16.9 PRD Autentikasi) |
| Kebocoran lewat URL atau log | Nama pengguna pada query | BR-BAP-009 |
| Dependensi berbahaya | Paket npm atau Composer disusupi | Lockfile, pemindaian di CI, dan tanpa skrip pihak ketiga |

XSS tetap dapat mengirim permintaan atas nama pengguna selama halaman terbuka. Karena itu CSP wajib, dan dual control di modul menjadi lapisan terakhir.

## 16.2 Header Keamanan

| Header | Nilai |
|---|---|
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'nonce-…'; style-src 'self' 'nonce-…'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'self'; object-src 'none'` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `no-referrer` |
| `Permissions-Policy` | Kamera, mikrofon, dan lokasi dimatikan; WebAuthn hanya untuk origin portal |
| `Cache-Control` | `no-store` untuk halaman ber-sesi |

`img-src data:` diperlukan untuk kode QR TOTP (`qr_code_data_url`).

## 16.3 Otorisasi

| Lapisan | Tugas |
|---|---|
| Ingress | Hanya menerima jaringan VPN bank |
| Kong | Memvalidasi token dan membatasi laju |
| BFF | Memastikan sesi ada; menyembunyikan yang tidak dapat dipakai |
| Modul dan Authority | Keputusan izin yang sebenarnya |

BFF tidak memverifikasi tanda tangan JWT: pada Fase 1 secret HS256 hanya dipegang Authentication dan Kong. BFF hanya membaca token yang diterimanya langsung dari Authentication.

## 16.4 Data Pribadi

- Data pribadi hanya dimuat pada layar yang membutuhkannya; daftar tidak memuat kontak.
- Kontak dan nomor identitas tampil tersamar sesuai respons modul.
- Recovery code dan nomor identitas lengkap tidak pernah disimpan portal.
- Props Inertia hanya memuat field yang dipakai layar, karena seluruh props dapat dibaca dari peramban.

---

# 17. Kebutuhan Non-Fungsional

Angka tanpa keterangan lain adalah target usulan [P], bukan SLA. Nilai yang belum memiliki dasar ditulis TBD.

| ID | Aspek | Kebutuhan | Target |
|---|---|---|---|
| NFR-BAP-01 | Kinerja | Largest Contentful Paint pada jaringan kantor | p75 < 2,5 detik |
| NFR-BAP-02 | Kinerja | Interaction to Next Paint | p75 < 200 ms |
| NFR-BAP-03 | Kinerja | Waktu tambahan BFF di luar waktu modul | p95 < 100 ms |
| NFR-BAP-04 | Kinerja | Kotak Masuk, termasuk satu modul yang lambat | Tampil ≤ 6 detik |
| NFR-BAP-05 | Kinerja | JavaScript awal setelah kompresi | < 250 KB |
| NFR-BAP-06 | Ketersediaan | Portal pada jam kerja bank | 99,9% per bulan |
| NFR-BAP-07 | Keandalan | Satu modul mati tidak menggagalkan layar modul lain | 100% skenario uji |
| NFR-BAP-08 | Aksesibilitas | WCAG 2.2 level AA; seluruh alur dapat dijalankan dengan keyboard | Tanpa pelanggaran serius di axe |
| NFR-BAP-09 | Kompatibilitas | Chrome, Edge, dan Firefox dua versi terakhir; lebar layar mulai 1280 px, tetap terbaca pada 768 px | 100% alur Must |
| NFR-BAP-10 | Bahasa | Indonesia (bawaan) dan Inggris | 100% teks portal |
| NFR-BAP-11 | Keamanan | Uji penetrasi mencakup XSS, CSRF, sesi, dan pengambilan token | Tanpa temuan kritis atau tinggi yang terbuka |
| NFR-BAP-12 | Skalabilitas | Jumlah Bank Administrator yang aktif bersamaan | TBD (OQ-03) |

## 17.1 Strategi Pengujian

| Lapisan | Cakupan |
|---|---|
| Unit | Format uang dan tanggal, kamus status dan galat, serta mapper DTO |
| Komponen | Tampilan perbedaan, panel keputusan, dan form, termasuk state galat |
| Kontrak | Contoh JSON dari §11 PRD modul dijadikan fixture client API; perubahan contoh yang tidak cocok menggagalkan CI |
| Feature | Controller dengan Kong tiruan: refresh bersamaan, batas waktu, dan modul yang gagal |
| Alur penuh | Playwright untuk AK-01 sampai AK-08 dengan dua pengguna berbeda |
| Keamanan | Pemeriksaan bahwa tidak ada token pada respons, serta pemeriksaan header |
| Aksesibilitas | axe pada setiap layar; uji pembaca layar manual untuk SCR-06 dan SCR-09 |

## 17.2 Observabilitas Khusus Portal

| Metrik | Alert usulan |
|---|---|
| Kegagalan panggilan per modul | > 5% dalam 5 menit |
| `portal.mfa_bypass_rejected` | Setiap kejadian |
| `ERR-TOKEN-003` pada refresh | Setiap kejadian; menandakan kunci refresh gagal atau token dicuri |
| Penolakan `basic-auth` atau `acl` | Setiap kejadian |
| Galat JavaScript yang tidak ditangani | Kenaikan setelah rilis |
| Redis tidak terjangkau | > 30 detik |

---

# 18. Risiko

| ID | Jenis | Risiko | Dampak | Kemungkinan | Mitigasi | Pemilik |
|---|---|---|---|---|---|---|
| R-01 | Integrasi | Celah kontrak yang tersisa (§20.4) terlambat ditutup sehingga login dengan security key tidak tersedia | Sedang | Rendah | Tutup G-06 sebelum pendaftaran security key dibuka | Chief Architect |
| R-02 | Keamanan | Signer menyetujui tanpa membaca | Tinggi | Sedang | Peringatan di atas perbedaan; konfirmasi khusus untuk tindakan final; tanpa persetujuan massal | Corporate Banking Operations |
| R-03 | Teknis | Kontrak modul berubah tanpa deteksi otomatis (§4.2 Konvensi Platform) | Sedang | Sedang | Uji kontrak dari contoh JSON dan telemetri `portal.unknown_value` | Platform Engineering |
| R-04 | Keamanan | Session store bocor | Tinggi | Rendah | Token dienkripsi, kredensial terpisah, dan pencabutan massal di Authentication | Security Architecture |
| R-05 | Teknis | Dua refresh bersamaan mencabut seluruh sesi | Sedang | Sedang | Kunci per sesi dan baca ulang (§15.2) | Platform Engineering |
| R-06 | Operasional | Daftar yang gagal dimuat disangka kosong | Tinggi | Sedang | BR-BAP-005 | QA Lead |
| R-07 | Operasional | Tim harus menguasai PHP dan TypeScript sekaligus | Sedang | Sedang | BFF dijaga tipis; logika tampilan di TypeScript | Platform Engineering |
| R-08 | Operasional | Aturan bisnis perlahan ditulis ulang di portal | Sedang | Sedang | Validasi portal dibatasi pada format; ditinjau saat review kode | Chief Architect |

---

# 19. Pengembangan di Masa Depan

| ID | Fitur | Alasan ditunda | Yang perlu disiapkan |
|---|---|---|---|
| F-001 | Pencarian audit lintas modul | PRD Audit belum ada | Histori per subjek tetap menjadi jalan utama |
| F-002 | Pembaruan langsung tanpa memuat ulang | Service konsumen stream belum ada (F-013 PRD Autentikasi) | Kotak Masuk dan onboarding sudah terpisah dari cara datanya diperbarui |
| F-003 | Persetujuan massal | Bertentangan dengan pemeriksaan per pengajuan | Keputusan risiko dari Security Architecture |
| F-004 | Mengubah akses rekening | PRD Account Management belum ada (G-08) | Form kewenangan sudah menampung data rekening |
| F-005 | Ekspor daftar ke CSV | Kebijakan data pribadi pada berkas ekspor belum ada | — |
| F-006 | Draf di semua modul | Hanya Corporate yang memiliki API draf | Komponen draf tidak terikat ke Corporate |
| F-007 | Dasbor ringkasan | Belum ada endpoint agregat | — |
| F-008 | Design system bersama Corporate Portal | Corporate Portal belum dirancang | Komponen §7.4 tidak memuat logika bank |

---

# 20. Status Keputusan dan Open Questions

## 20.1 Keputusan

| ID | Keputusan | Status | Rujukan |
|---|---|---|---|
| D-01 | Portal memakai Laravel sebagai BFF | Confirmed | §3 Konvensi Platform |
| D-02 | UI memakai Inertia, React, dan TypeScript | Confirmed | §10.2 |
| D-03 | Pengajuan dan persetujuan tetap di modul; portal tidak memiliki mesin persetujuan | Confirmed | §5.3 |
| D-04 | Seluruh panggilan melewati Kong dengan REST | Confirmed | §4.1 dan §5.2 Konvensi Platform |
| D-05 | Celah kontrak dicatat di dokumen ini; PRD modul diubah setelah rinciannya disetujui | Confirmed | §20.4 |
| D-06 | Satu kotak masuk untuk semua modul | Proposed | FR-INB-001 |
| D-07 | Tanpa persetujuan massal pada MVP | Proposed | FR-INB-003 |
| D-08 | Dua bahasa, dengan Indonesia sebagai bawaan | Proposed | NFR-BAP-10 |

## 20.2 Keputusan Arsitektur

| ID | Keputusan | Alternatif yang tidak dipilih | Status |
|---|---|---|---|
| AD-01 | Inertia dan React | Livewire atau Filament: cepat untuk CRUD, terbatas untuk form bertahap dan tampilan perbedaan | Confirmed |
| AD-02 | Penggabungan kotak masuk saat dibaca | Menyalin pengajuan ke portal: data usang dan data pribadi berlipat | Proposed |
| AD-03 | Portal tanpa basis data bisnis | Tabel peran dan audit lokal: sumber kebenaran ganda | Proposed |
| AD-04 | Sesi Pra-Login terpisah dari Sesi Portal | Satu sesi sejak halaman login: bertentangan dengan §16.7 PRD Autentikasi | Proposed |

## 20.3 Asumsi dan Open Questions

| ID | Asumsi | Akibat bila salah |
|---|---|---|
| A-01 | Bank Administrator bekerja dari komputer di jaringan VPN | Tata letak ponsel harus dirancang |
| A-02 | `GET /authority/admin/roles` memuat izin setiap peran | SCR-15 hanya menampilkan nama peran tanpa daftar izinnya; menu tidak terpengaruh karena memakai `GET /authority/me` |
| A-03 | Notification dapat memuat tautan portal di email pengajuan | Signer hanya mengandalkan Kotak Masuk |

| ID | Pertanyaan | Usulan sementara |
|---|---|---|
| OQ-01 | Apakah bank memiliki panduan merek dan design system? | Memakai tema netral yang dapat diganti |
| OQ-02 | Perlukah signer login ulang sebelum tindakan final? | Tidak; sesi admin bank selalu AAL2 |
| OQ-03 | Berapa jumlah Bank Administrator dan yang aktif bersamaan? | TBD |
| OQ-04 | Siapa yang membuka akun Bank Administrator yang terkunci permanen? | Ditutup: maker atau signer bank lain (FR-USR-007); bila semuanya terkunci, perintah darurat di FR-LOGIN-008 PRD Autentikasi |

## 20.4 Penyesuaian yang Dibutuhkan di PRD Lain

G-01 sampai G-05, G-07, dan G-09 sudah diterapkan pada 2027-01-02:

| ID | PRD | Bagian | Penyesuaian | Diterapkan di |
|---|---|---|---|---|
| G-01 | Identity | §11.4 | Endpoint admin bank untuk detail identitas, detail dan daftar pengajuan lintas korporasi serta realm bank, API client, dan pembukaan nomor identitas | Identity v0.3.0 |
| G-02 | Identity, Authority | §11.4; §11.1 | Izin baca identitas `identity.admin.read` untuk `bank_viewer`, `bank_maker`, dan `bank_signer` | Identity v0.3.0, Authority v0.5.0 |
| G-03 | Authority | FR-ROL-003, §11.2 | `GET /me` menerima token Bank Administration Portal dan mengembalikan `permissions` | Authority v0.6.0 |
| G-04 | Authentication, Identity | FR-LOGIN-007, §11.1; §11.5 | Respons `SETUP_REQUIRED`, endpoint `/auth/setup/*`, serta RPC `SendPhoneVerification` dan `VerifyPhone` | Authentication v1.2.0, Identity v0.3.0 |
| G-05 | Authentication | FR-PWD-004, FR-PWD-005, §11.5 | `POST /admin/password/forgot` untuk realm bank, token reset terikat realm, dan alamat tautan per portal | Authentication v1.3.0 |
| G-07 | Authentication, Authority, Identity | FR-LOGIN-008, §11.8; §11.1; §11.5 | Status keamanan akun, logout paksa, paksa ganti kata sandi, buka kunci, dan izinnya | Authentication v1.4.0, Authority v0.7.0, Identity v0.4.0 |
| G-09 | Workflow | §11.5 | Query `status`, `mine`, `actionable`, `page`, dan `page_size` pada `GET /admin/approvals` | Workflow v0.3.0 |

Celah berikut masih terbuka. Kolom "Menghalangi" menunjukkan kebutuhan yang tidak dapat diselesaikan sebelum celahnya ditutup.

| ID | PRD | Bagian | Penyesuaian yang dibutuhkan | Menghalangi |
|---|---|---|---|---|
| G-06 | Authentication | §11.1 | Tambah endpoint challenge dan verifikasi FIDO2 saat login; `/mfa/verify` hanya mencontohkan `code` | FR-SES-006 |
| G-08 | Account Management | PRD belum ada | Sediakan daftar rekening korporasi | F-004 |

---

**Kendali Dokumen**

| Versi | Tanggal | Penulis | Perubahan |
|---|---|---|---|
| 0.1.0 | 2027-01-02 | Platform Architecture Team | Draf awal |
| 0.2.0 | 2027-01-02 | Platform Architecture Team | G-01, G-02, dan G-04 ditutup: alur penyiapan akun, endpoint Identity untuk admin bank, dan izin `identity.admin.read` |
| 0.3.0 | 2027-01-02 | Platform Architecture Team | G-03, G-05, dan G-09 ditutup: menu dari `GET /authority/me`, lupa kata sandi realm bank, dan filter pengajuan Workflow |
| 0.4.0 | 2027-01-02 | Platform Architecture Team | G-07 dan OQ-04 ditutup: panel keamanan akun, logout paksa, paksa ganti kata sandi, dan buka kunci (FR-USR-005 sampai FR-USR-007) |

**Peninjauan Diperlukan Dari:** Security Architecture, Platform Engineering, Corporate Banking Operations, Compliance, QA Lead

**Persetujuan Diperlukan Dari:** Chief Architect, CISO, Head of Product — Banking Platform
