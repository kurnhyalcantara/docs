# Dokumen Kebutuhan Produk (Product Requirements Document)
## Modul Identity — Platform Cash Management (Corporate Banking)

**Versi Dokumen:** 0.4.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2027-01-02
**Dokumen Terkait:** `platform-conventions_id.md` (Konvensi Platform Backend), `authentication-module-prd_id.md` (PRD Modul Autentikasi), `bank-administration-portal-prd_id.md` (PRD Bank Administration Portal)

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
11. Desain REST API
12. Desain Basis Data
13. Domain Event
14. State Machine
15. Sequence Diagram
16. Desain Keamanan
17. Kebutuhan Non-Fungsional
18. Risiko
19. Pengembangan di Masa Depan

---

# 1. Ringkasan Eksekutif

Modul Identity adalah sumber kebenaran tunggal (single source of truth) atas **siapa saja yang ada** di dalam Platform Cash Management: pengguna korporasi, pengguna internal bank, dan sistem klien (API client) milik korporasi. Modul ini berdiri sebagai layanan mandiri yang dapat di-deploy secara independen dan bertanggung jawab atas satu perhatian: **mencatat, menjaga keunikan, dan mengelola siklus hidup identitas setiap principal, serta menyediakan referensi identitas yang tepercaya kepada konteks lain**.

Modul Autentikasi membuktikan bahwa seseorang *adalah* identitas tertentu; Modul Identity menentukan identitas mana yang *ada*, milik korporasi mana, dan apakah identitas itu masih boleh dipakai. Setiap login, setiap klaim `sub` dan `corporate_id` di dalam token, dan setiap tujuan pengiriman OTP bergantung pada data yang dimiliki modul ini.

## Maksud Strategis

Dalam cash management, satu identitas yang salah dibuat, tidak dinonaktifkan tepat waktu, atau kontaknya diubah tanpa kendali dapat dipakai untuk mengalihkan dana korporasi. Hal ini menuntut modul dirancang dengan:

- **Dual control pada setiap perubahan** — tidak ada satu orang pun yang dapat membuat, mengubah, atau menonaktifkan identitas sendirian; setiap perubahan melalui alur **maker-signer**. Untuk admin korporasi awal, persetujuannya terjadi di Corporate saat onboarding (FR-BANK-001)
- **Self-service korporasi** — admin korporasi mengelola penggunanya sendiri tanpa bergantung pada bank, sehingga pergantian karyawan korporasi segera tercermin di platform
- **Ketersediaan pada jalur login** — resolusi identitas berada di jalur kritis setiap login; modul harus setangguh Modul Autentikasi
- **Perlindungan data pribadi** — data identitas adalah data pribadi menurut UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP); pengumpulan, penyimpanan, akses, dan penghapusannya harus dapat dipertanggungjawabkan
- **Auditabilitas menyeluruh** — setiap perubahan identitas tercatat lengkap dengan siapa maker-nya, siapa signer-nya, nilai sebelum dan sesudah

## Batas Ruang Lingkup

Modul ini **tidak** memverifikasi kredensial, tidak menerbitkan token, dan tidak menentukan apa yang boleh dilakukan suatu identitas. Kredensial dan MFA milik Modul Autentikasi; peran, izin, limit transaksi, dan matriks persetujuan transaksi milik konteks otorisasi dan workflow; struktur korporasi dan rekening milik Corporate Context. Tugas Modul Identity berakhir pada keberadaan, atribut, dan status identitas.

## Hasil Utama (Key Outcomes)

| Hasil | Ukuran |
|---|---|
| Tidak ada identitas yang dibuat atau diubah tanpa dual control | 100% perubahan identitas memiliki maker dan signer yang berbeda dan tercatat |
| Pengguna yang keluar dari korporasi segera kehilangan akses | Penonaktifan berlaku pada login berikutnya dan memicu force logout dalam < 1 menit setelah ditandatangani |
| Korporasi mandiri dalam mengelola pengguna | ≥ 95% perubahan pengguna korporasi diselesaikan oleh admin korporasi tanpa tiket ke bank |
| Login tidak terhambat oleh resolusi identitas | Latensi p99 `ResolveIdentity` < 20 ms; ketersediaan 99,99% |
| Kepatuhan pelindungan data pribadi | 100% akses ke data pribadi sensitif tercatat; permintaan penghapusan diproses sesuai SLA UU PDP |

---

# 2. Analisis Kapabilitas Bisnis

## 2.1 Mengapa Identity Ada

Platform cash management melayani banyak korporasi, dan setiap korporasi memiliki puluhan hingga ratusan pengguna dengan wewenang berbeda atas rekening dan transaksi. Bank tidak mengenal karyawan korporasi secara langsung; korporasilah yang tahu siapa yang baru bergabung, siapa yang pindah jabatan, dan siapa yang keluar.

Identity ada untuk menyelesaikan satu masalah bisnis fundamental: **menjaga daftar principal yang sah per korporasi tetap akurat, unik, dan terkendali, sehingga setiap konteks lain dapat mengandalkan satu referensi identitas yang sama**.

Tanpa Identity:
- Authentication tidak tahu apakah `company_code` + `username` merujuk ke orang yang masih bekerja di korporasi itu
- Mantan karyawan tetap memiliki akses sampai seseorang di bank menyadarinya
- Kontak tujuan OTP dapat diubah oleh satu orang, membuka jalan pengambilalihan akun
- Peran, limit, dan persetujuan transaksi tidak memiliki subjek yang stabil untuk diikat
- Jejak audit tidak dapat menjawab "siapa yang memberi orang ini akses, dan siapa yang menyetujuinya"

## 2.2 Kapabilitas Bisnis yang Disediakan

Identity menyediakan kapabilitas platform berupa **Registri Principal dan Tata Kelola Siklus Hidup Identitas**:

| Kapabilitas | Deskripsi |
|---|---|
| Registri Identitas | Mencatat setiap principal (pengguna korporasi, pengguna bank, API client) dengan pengenal unik dan stabil (`identity_id`) |
| Resolusi Identitas | Menerjemahkan pengenal login (`company_code` + `username`, atau `client_id`) menjadi referensi identitas beserta statusnya, untuk Authentication |
| Tata Kelola Siklus Hidup | Mengelola pembuatan, suspensi, reaktivasi, penonaktifan, dan anonimisasi identitas |
| Dual Control (Maker-Signer) | Memastikan setiap perubahan identitas diusulkan oleh satu pihak (maker) dan ditandatangani oleh pihak lain (signer) sebelum berlaku |
| Manajemen Profil dan Kontak | Menyimpan data profil serta kontak terverifikasi (email, nomor ponsel) yang dipakai sebagai kanal OTP dan notifikasi |
| Registri API Client | Mencatat sistem klien korporasi (ERP, treasury, host-to-host) beserta pemilik, korporasi, dan statusnya |
| Pengendalian Dormansi | Menyuspensi identitas yang tidak dipakai melebihi batas waktu kebijakan |
| Pembentukan Jejak Audit | Memancarkan event imutabel untuk setiap perubahan identitas, termasuk maker, signer, dan nilai sebelum/sesudah |

## 2.3 Masalah yang Diselesaikan

| Masalah | Solusi Identity |
|---|---|
| Penyalahgunaan wewenang oleh satu admin | Maker-signer wajib; maker tidak dapat menandatangani permintaannya sendiri |
| Pengambilalihan akun lewat perubahan kontak | Perubahan email/ponsel melalui maker-signer dan wajib diverifikasi di kontak baru sebelum aktif |
| Akses mantan karyawan yang tertinggal | Penonaktifan self-service oleh korporasi; event memicu force logout di Authentication |
| Akun tidak terpakai menjadi celah | Suspensi dormansi otomatis berdasarkan login terakhir |
| Penyamaran antar korporasi | Keunikan `username` per `company_code`; identitas di korporasi berbeda tidak pernah tertukar |
| Penggunaan ulang username mantan pengguna | Username tidak dapat dipakai ulang di korporasi yang sama, termasuk setelah penonaktifan |
| Ketergantungan korporasi pada bank untuk hal rutin | Self-service admin korporasi; bank hanya untuk onboarding awal dan kondisi darurat |
| Ketidakpatuhan pelindungan data pribadi | Klasifikasi data, enkripsi kolom sensitif, log akses, dan anonimisasi setelah masa retensi |

## 2.4 Kapabilitas yang Berada di Luar Identity

| Kapabilitas | Bounded Context yang Tepat | Alasan |
|---|---|---|
| Verifikasi kata sandi, MFA, sesi, token | Authentication Context | Membuktikan kendali atas identitas berbeda dari mencatat identitas |
| Penyimpanan `client_secret` API client | Authentication Context | Secret adalah kredensial; Identity hanya mencatat keberadaan dan status client |
| Penguncian akun akibat gagal login | Authentication Context | Lockout adalah respons terhadap percobaan autentikasi, bukan status identitas |
| Peran dan izin (termasuk hak admin maker/signer) | Authority Context | Menentukan aksi yang diizinkan terpisah dari keberadaan identitas |
| Limit transaksi | Corporate Context (limit korporasi), Authority Context (limit per pengguna) | Batas nominal adalah kebijakan korporasi dan kewenangan pengguna |
| Matriks persetujuan transaksi | Workflow Context | Persetujuan transaksi finansial berbasis nominal adalah proses bisnis transaksi |
| Registrasi korporasi, `company_code`, rekening | Corporate Management Context | Korporasi adalah entitas bisnis tersendiri dengan siklus hidupnya sendiri |
| Produk yang boleh dipakai korporasi (mis. Fund Transfer) | Product License Context | Hak komersial bukan atribut identitas |
| Pengiriman email/SMS | Notification Context | Identity hanya menyediakan kontak dan memancarkan event |
| Penilaian fraud | Fraud/Risk Context | Fraud dapat memerintahkan suspensi, tetapi penilaiannya di luar Identity |
| Penyimpanan audit jangka panjang | Audit Context | Identity memancarkan event; Audit menyimpan dan melaporkan |

---

# 3. Penemuan Domain (Domain Discovery)

Domain Discovery dilakukan menggunakan metodologi Event Storming, dengan menelaah perjalanan siklus hidup identitas dari perspektif setiap aktor, mulai dari onboarding korporasi oleh bank sampai pengguna keluar dari korporasi.

## 3.1 Aktor yang Teridentifikasi

| Aktor | Tipe | Pola Interaksi |
|---|---|---|
| Bank Administrator | Manusia | Bank Administration Portal (VPN, melalui BFF Laravel). Mendaftarkan admin korporasi pertama lewat onboarding di Corporate, mengelola pengguna realm bank, dan bertindak atas nama korporasi pada kondisi darurat (bank-assisted). Bertindak sebagai maker atau signer di sisi bank |
| Admin Korporasi — Maker | Manusia | Corporate Portal (melalui BFF Next.js). Mengusulkan pembuatan, perubahan, suspensi, reaktivasi, dan penonaktifan pengguna serta API client korporasinya |
| Admin Korporasi — Signer | Manusia | Corporate Portal atau aplikasi Mobile Approval. Meninjau lalu menandatangani atau menolak permintaan dari maker di korporasi yang sama |
| Corporate User | Manusia | Corporate Portal / Mobile Approval. Melihat profilnya sendiri dan memverifikasi kontak baru; tidak dapat mengubah identitasnya sendiri secara langsung |
| API Client (Mesin) | Sistem | Didaftarkan oleh admin korporasi; diresolusi oleh Authentication saat alur OAuth2 Client Credentials |
| Authentication Service | Sistem | Memanggil `ResolveIdentity` / `ResolveClient` (gRPC) di setiap login; berlangganan event siklus hidup identitas; memancarkan `LoginSucceeded` yang dipakai Identity untuk dormansi |
| Corporate Management Service | Sistem | Membuat admin korporasi awal lewat `CreateInitialAdmins`; sumber `company_code`, status korporasi, dan kebijakan administrasi korporasi; event dikonsumsi Identity |
| Authority Service | Sistem | Menjawab `CheckPermission` dari Identity pada setiap aksi maker-signer; berlangganan event siklus hidup identitas |
| Notification Service | Sistem | Pelanggan event Identity (undangan, verifikasi kontak, permintaan menunggu tanda tangan); membaca kontak lewat `GetContactPoints` |
| Sistem Fraud/Risiko | Sistem | Mengirim perintah suspensi identitas; berlangganan event Identity |
| Sistem Audit | Sistem | Pelanggan event (subscriber) |
| Scheduler Internal | Sistem | Memicu evaluasi dormansi, kedaluwarsa permintaan, dan anonimisasi setelah masa retensi |

## 3.2 Domain Event Utama yang Ditemukan (Mentah)

1. Korporasi didaftarkan (dari Corporate Context)
2. Onboarding korporasi beserta daftar admin korporasi awal diusulkan di Corporate oleh Bank Administrator (maker bank)
3. Onboarding korporasi ditandatangani di Corporate oleh Bank Administrator (signer bank); Corporate meminta Identity membuat adminnya, lalu kata sandi awal tiap admin dikirim
4. Permintaan perubahan identitas diajukan (maker)
5. Permintaan perubahan identitas ditandatangani (signer)
6. Permintaan perubahan identitas ditolak
7. Permintaan perubahan identitas dibatalkan oleh maker
8. Permintaan perubahan identitas kedaluwarsa
9. Permintaan perubahan identitas usang (target berubah sejak permintaan diajukan)
10. Identitas dibuat
11. Profil identitas diubah
12. Perubahan kontak diminta
13. Kontak baru terverifikasi
14. Verifikasi kontak kedaluwarsa
15. Identitas disuspensi (admin, fraud, atau dormansi)
16. Identitas direaktivasi
17. Identitas dinonaktifkan
18. Identitas dianonimisasi setelah masa retensi
19. API client didaftarkan
20. API client disuspensi / direaktivasi / dicabut
21. Login berhasil tercatat (dari Authentication; memperbarui waktu login terakhir)
22. Identitas terdeteksi dorman
23. Korporasi disuspensi / ditutup (dari Corporate Context)
24. Tindakan bank-assisted dilakukan atas nama korporasi

## 3.3 Command yang Teridentifikasi

| Command | Dipicu Oleh |
|---|---|
| SubmitChangeRequest | Admin Korporasi (Maker) / Bank Administrator (Maker) |
| SignChangeRequest | Admin Korporasi (Signer) / Bank Administrator (Signer) |
| RejectChangeRequest | Admin Korporasi (Signer) / Bank Administrator (Signer) |
| CancelChangeRequest | Maker pengaju |
| ExpireChangeRequest | Sistem (scheduler) |
| CreateIdentity | Sistem (hasil permintaan yang ditandatangani) |
| UpdateProfile | Sistem (hasil permintaan yang ditandatangani) |
| RequestContactChange | Sistem (hasil permintaan yang ditandatangani) |
| VerifyContact | Corporate User (pemilik kontak baru) |
| SuspendIdentity | Sistem (hasil permintaan) / Fraud Context / Sistem (dormansi) |
| ReactivateIdentity | Sistem (hasil permintaan yang ditandatangani) |
| DeactivateIdentity | Sistem (hasil permintaan yang ditandatangani) |
| AnonymizeIdentity | Sistem (scheduler retensi) |
| RegisterApiClient | Sistem (hasil permintaan yang ditandatangani) |
| RevokeApiClient | Sistem (hasil permintaan yang ditandatangani) / Fraud Context |
| ResolveIdentity | Authentication Service |
| ResolveClient | Authentication Service |
| GetContactPoints | Notification Service |
| RecordLastLogin | Sistem (konsumsi event `LoginSucceeded`) |

Perubahan identitas oleh manusia tidak pernah dilakukan langsung: manusia hanya mengajukan, menandatangani, menolak, atau membatalkan Permintaan Perubahan; command pada identitas dijalankan sistem ketika permintaan ditandatangani.

---

# 4. Bahasa Ubikuitas (Ubiquitous Language)

**Identity (Identitas)**
Representasi yang stabil dan unik atas entitas dunia nyata (orang atau sistem) di dalam platform, dikenali oleh `identity_id` yang tidak pernah berubah dan tidak pernah dipakai ulang. Satu orang yang menjadi pengguna di dua korporasi memiliki dua identitas terpisah.

**Principal**
Pihak yang dapat diautentikasi: orang (pengguna korporasi atau pengguna bank) atau sistem (API client). Setiap principal memiliki tepat satu identitas.

**Principal Type (Tipe Principal)**
Klasifikasi identitas yang tidak dapat diubah setelah dibuat:
- **BANK_ADMINISTRATOR** — pengguna internal bank di realm bank; tidak terikat korporasi; MFA selalu wajib di Authentication (BR-003 PRD Autentikasi)
- **CORPORATE_ADMIN** — pengguna korporasi yang mengelola pengguna lain di korporasinya; hak maker/signer-nya ditetapkan di Authority Context. Tidak boleh menjalankan transaksi cash management (segregation of duties); orang yang juga bertransaksi memerlukan identitas CORPORATE_USER terpisah dengan email dan nomor ponsel yang berbeda (lihat Contact Point)
- **CORPORATE_USER** — pengguna korporasi yang menjalankan operasi cash management (membuat, menyetujui, melepas transaksi)
- **API_CLIENT** — sistem milik korporasi yang memanggil Public API lewat OAuth2 Client Credentials

**Realm**
Ruang nama tempat pengenal login unik. Realm korporasi ditentukan oleh `company_code`; realm bank tidak memiliki `company_code` dan hanya berisi BANK_ADMINISTRATOR.

**Company Code**
Kode korporasi yang dimasukkan pengguna saat login. Dimiliki dan diterbitkan oleh Corporate Context; Identity menyimpan proyeksinya untuk resolusi dan keunikan.

**Username**
Pengenal login seorang pengguna di dalam satu realm. Unik per `company_code` (tidak peka huruf besar/kecil setelah normalisasi), tidak dapat diubah, dan tidak pernah dipakai ulang di korporasi yang sama, termasuk setelah identitas pemiliknya dinonaktifkan.

**Client ID**
Pengenal publik API client, dibangkitkan sistem dan unik secara global. Pasangan rahasianya (`client_secret`) disimpan dan diverifikasi oleh Authentication, bukan oleh Identity.

**Identity Status (Status Identitas)**
Keadaan siklus hidup identitas yang dimiliki Identity:
- **ACTIVE** — boleh diautentikasi
- **SUSPENDED** — sementara tidak boleh diautentikasi; dapat direaktivasi. Selalu membawa alasan (`ADMIN`, `FRAUD`, `DORMANT`). Suspensi korporasi tidak mengubah status identitas; dampaknya tercermin di Effective Status
- **DEACTIVATED** — permanen tidak boleh diautentikasi; data disimpan selama masa retensi
- **ANONYMIZED** — data pribadi telah dihapus setelah masa retensi; hanya `identity_id` dan jejak non-pribadi yang tersisa

**Suspension vs. Lockout**
Suspensi adalah keputusan tata kelola yang dimiliki Identity (admin, fraud, dormansi). Lockout adalah respons keamanan atas gagal login yang dimiliki Authentication. Keduanya independen: membuka lockout tidak mengaktifkan identitas yang disuspensi, dan reaktivasi tidak membuka lockout.

**Effective Status (Status Efektif)**
Status yang dikembalikan kepada Authentication: status identitas digabung dengan status korporasinya, diambil yang paling membatasi. Pengguna ACTIVE di korporasi yang disuspensi memiliki status efektif SUSPENDED.

**Change Request (Permintaan Perubahan)**
Usulan perubahan atas satu identitas (atau pembuatan identitas baru) yang diajukan maker dan belum berlaku sampai ditandatangani signer. Membawa nilai sebelum dan sesudah, alasan, serta versi target pada saat diajukan.

**Maker**
Pihak yang mengajukan Permintaan Perubahan. Maker tidak dapat menandatangani permintaannya sendiri.

**Signer**
Pihak yang menandatangani atau menolak Permintaan Perubahan. Signer harus berbeda dari maker, berada di realm/korporasi yang sama dengan target (kecuali bank-assisted), dan tidak boleh menjadi subjek permintaan itu sendiri.

**Maker-Signer (Dual Control)**
Prinsip bahwa setiap perubahan identitas memerlukan dua orang berbeda: satu mengusulkan, satu menandatangani. Berlaku untuk admin korporasi maupun Bank Administrator.

**Stale Request (Permintaan Usang)**
Permintaan Perubahan yang targetnya telah berubah setelah permintaan diajukan. Permintaan usang tidak dapat ditandatangani; maker harus mengajukan ulang berdasarkan data terkini. Karena satu target hanya boleh memiliki satu permintaan yang menunggu tanda tangan (lihat Pending Request Lock), permintaan menjadi usang hanya oleh perubahan dari sistem: suspensi Fraud, dormansi, atau event korporasi.

**Pending Request Lock (Kunci Permintaan Tertunda)**
Invarian bahwa satu target (identitas atau API client) hanya boleh memiliki satu Permintaan Perubahan berstatus menunggu tanda tangan. Pengajuan permintaan kedua atas target yang sama ditolak sampai permintaan pertama ditandatangani, ditolak, dibatalkan, atau kedaluwarsa.

**Bank-Assisted Action (Tindakan Bantuan Bank)**
Perubahan identitas korporasi yang dilakukan Bank Administrator atas surat permintaan resmi korporasi. Selalu tersedia bagi setiap korporasi, tetapi hanya dengan surat tersebut, yang nomor referensinya wajib dicatat pada permintaan. Tetap maker-signer di sisi bank (maker dan signer sama-sama Bank Administrator).

**Contact Point (Kontak)**
Alamat email atau nomor ponsel milik identitas yang dipakai sebagai kanal OTP dan notifikasi. Kontak baru berstatus **UNVERIFIED** sampai pemiliknya membuktikan kendali atasnya; hanya kontak **VERIFIED** yang dipakai untuk OTP. Nomor ponsel dan email masing-masing wajib unik secara global di antara identitas yang belum dinonaktifkan (ACTIVE atau SUSPENDED), termasuk lintas korporasi. Saat identitas dinonaktifkan, kontaknya dilepas, sehingga orang yang sama dapat didaftarkan ulang di korporasi lain dengan kontak yang sama. Email bersama (mis. `finance@korporasi.co.id`) tidak diperbolehkan, karena email menerima kata sandi awal dan tautan reset kata sandi, dan disiapkan sebagai pengenal login Fase 2 (FR-LOGIN-002 PRD Autentikasi).

**Contact Verification (Verifikasi Kontak)**
Pembuktian bahwa pemilik identitas menguasai kontak baru, melalui kode atau tautan sekali pakai yang dikirim ke kontak tersebut.

**Dormancy (Dormansi)**
Kondisi identitas yang tidak berhasil login selama periode kebijakan (default 90 hari). Identitas dorman disuspensi dengan alasan `DORMANT` dan hanya dapat direaktivasi lewat maker-signer.

**Last Login (Login Terakhir)**
Waktu login berhasil terakhir suatu identitas, diperbarui dari event `LoginSucceeded` milik Authentication. Dipakai hanya untuk dormansi dan tampilan admin.

**Retention Period (Masa Retensi)**
Jangka waktu data identitas yang dinonaktifkan disimpan sebelum dianonimisasi, mengikuti kebijakan retensi bank.

**Minimum Admin Rule (Aturan Admin Minimum)**
Invarian bahwa setiap korporasi aktif memiliki paling sedikit dua identitas CORPORATE_ADMIN berstatus ACTIVE, agar maker-signer tetap mungkin dijalankan. Bila korporasi tidak dapat memenuhinya, perubahan pengguna korporasi itu dilakukan lewat Bank-Assisted Action.

**Identity Reference (`IdentityRef`)**
Referensi opak ke suatu identitas yang dipakai konteks lain. Konteks lain tidak boleh menyimpan salinan data profil sebagai sumber kebenaran.

---

# 5. Bounded Context

## 5.1 Identity Bounded Context: Definisi

**Identity Bounded Context** adalah domain mandiri yang bertanggung jawab untuk:

1. Mencatat setiap principal di platform dengan `identity_id` yang unik dan stabil
2. Menjaga keunikan pengenal login (`username` per `company_code`, `client_id` global)
3. Mengelola siklus hidup identitas (ACTIVE, SUSPENDED, DEACTIVATED, ANONYMIZED)
4. Menegakkan maker-signer pada setiap perubahan identitas oleh manusia
5. Menyimpan profil dan kontak terverifikasi serta menyediakannya kepada konteks yang berhak
6. Menyediakan resolusi identitas kepada Authentication pada jalur login
7. Memancarkan event siklus hidup identitas untuk konsumsi hilir
8. Menegakkan kebijakan pelindungan data pribadi atas data identitas

## 5.2 Di Dalam Identity Bounded Context

| Perhatian | Alasan |
|---|---|
| Registri identitas dan `identity_id` | Tanggung jawab utama Identity |
| Pemetaan identitas → korporasi dan keunikan `username` per `company_code` | Ditetapkan sebagai milik Identity oleh PRD Autentikasi (§6.2) |
| Tipe principal (termasuk penanda Bank Administrator) | Klasifikasi melekat pada identitas, dibutuhkan Authentication untuk BR-003 |
| Status identitas, suspensi, reaktivasi, penonaktifan | Siklus hidup identitas |
| Permintaan perubahan dan maker-signer | Isi permintaan adalah data identitas (termasuk data pribadi) yang harus diterapkan secara atomik bersama pemeriksaan invarian |
| Profil (nama, jabatan, nomor identitas) dan kontak | Data pengguna dimiliki Identity (PRD Autentikasi §2.4) |
| Verifikasi kontak | Kontak yang belum terbukti tidak boleh menjadi kanal OTP |
| Registri API client (pemilik, korporasi, status) | API client adalah principal; keberadaannya adalah fakta identitas |
| Dormansi | Keputusan status identitas berdasarkan pemakaian |
| Retensi dan anonimisasi | Identity adalah pemilik data pribadi pengguna |
| Pemancaran event identitas | Identity menghasilkan domain event untuk konsumsi hilir |

## 5.3 Di Luar Identity Bounded Context

| Perhatian | Mengapa Berada di Tempat Lain |
|---|---|
| Kata sandi, faktor MFA, `client_secret` | Kredensial dimiliki Authentication |
| Lockout akibat gagal login | Respons keamanan atas percobaan autentikasi |
| Sesi, token, perangkat | Status terautentikasi dimiliki Authentication |
| Hak admin maker vs. signer, peran transaksi | Izin dimiliki dan dievaluasi Authority; Identity hanya menanyakannya |
| Matriks persetujuan transaksi | Workflow Context |
| Limit transaksi | Corporate Context (limit korporasi), Authority Context (limit per pengguna) |
| Data korporasi, `company_code`, rekening | Corporate Management Context |
| Lisensi produk | Product License Context |
| Pengiriman email/SMS | Notification Context |
| Penyimpanan audit imutabel jangka panjang | Audit Context |

## 5.4 Justifikasi Batasan

**Identity terpisah dari Authentication.** Keputusan ini sudah ditetapkan PRD Autentikasi (§5.4) dan dipertahankan di sini: siapa yang ada berubah karena peristiwa bisnis (karyawan masuk/keluar), sedangkan cara membuktikan identitas berubah karena peristiwa keamanan (lockout, rotasi kredensial). Keduanya memiliki laju perubahan, pemilik, dan regulasi yang berbeda.

**Maker-signer identitas berada di Identity, bukan di Workflow Context.** Workflow Context dirancang untuk persetujuan transaksi finansial berbasis nominal dan matriks persetujuan. Perubahan identitas memiliki aturan yang berbeda (signer tidak boleh menjadi subjek, aturan admin minimum, permintaan usang) yang hanya dapat diperiksa terhadap data identitas, dan permintaan berisi data pribadi yang tidak boleh keluar dari Identity. Menempatkannya di Identity menjaga penerapan perubahan tetap atomik dalam satu transaksi basis data.

**Tipe principal di Identity, hak admin di Authority.** Identity hanya tahu bahwa seseorang adalah CORPORATE_ADMIN, cukup untuk menegakkan aturan admin minimum. Apakah admin itu boleh menjadi maker atau signer (tidak keduanya, BR-AZ-017 PRD Authority) ditetapkan di Authority Context. Identity menanyakannya secara sinkron ke Authority setiap kali permintaan diajukan, ditandatangani, atau ditolak, bukan membaca `roles` di access token. Alasannya: access token berlaku hingga 15 menit, sehingga hak signer yang dicabut masih akan terbawa di token lama; untuk dual control di cash management, pencabutan hak harus langsung berlaku. Ketergantungan ini hanya ada pada aksi maker-signer yang frekuensinya rendah, tidak pada jalur login.

**API client di Identity, secret di Authentication.** API client adalah principal seperti pengguna manusia: ia milik korporasi, memiliki penanggung jawab, dan perlu disuspensi saat korporasi meminta. Rahasianya adalah kredensial, sehingga dibangkitkan, disimpan, dan dirotasi oleh Authentication.

**Dormansi di Identity, catatan login di Authentication.** Authentication tetap pemilik catatan percobaan login; Identity hanya menyimpan satu nilai turunan (login terakhir) dari event `LoginSucceeded` untuk memutuskan status.

---

# 6. Peta Konteks (Context Map)

## 6.1 Gambaran Relasi

```
                     ┌──────────────────────────┐
                     │    Corporate Management   │
                     │       (Upstream)          │
                     └────────────┬─────────────┘
                                  │ event korporasi (ACL + proyeksi lokal)
                                  ▼
 ┌──────────────┐   OHS/PL  ┌──────────────────────────┐   event   ┌──────────────────┐
 │Authentication│◄─────────►│      Identity Module      │◄─────────►│    Authority     │
 │ (Customer)   │ gRPC+event│      (Core Domain)        │CheckPerm. │  (dua arah)      │
 └──────────────┘           └──┬─────────┬─────────┬───┘           └──────────────────┘
                               │         │         │
          event + GetContact   │   event │         │ event / perintah suspensi
                               ▼         ▼         ▼
                     ┌──────────────┐ ┌───────┐ ┌──────────────┐
                     │ Notification │ │ Audit │ │  Fraud/Risk  │
                     │ (Downstream) │ │       │ │              │
                     └──────────────┘ └───────┘ └──────────────┘

  Corporate Portal BFF / Bank Administration Portal BFF ──► REST Identity (melalui API Gateway internal)
```

## 6.2 Relasi Konteks Secara Rinci

### Identity → Authentication
**Relasi:** Customer/Supplier dengan Identity sebagai Upstream (Supplier), disajikan sebagai Open Host Service dengan Published Language. Authentication mengonsumsinya melalui Anti-Corruption Layer miliknya sendiri (`IdentityRef`, `LoginIdentifier`), sehingga perubahan skema Identity tidak merambat ke Authentication.

**Kontrak resolusi (sinkron, gRPC internal):**
- `ResolveIdentity(company_code, username) -> IdentityRef | NOT_FOUND` untuk realm korporasi; `ResolveIdentity(realm = BANK, username)` untuk realm bank.
- `ResolveClient(client_id) -> IdentityRef | NOT_FOUND` untuk alur Client Credentials.
- `IdentityRef` berisi `identity_id`, `principal_type`, `corporate_id` (kosong untuk realm bank), dan `effective_status`. `corporate_id` inilah sumber klaim `corporate_id` di access token.
- `NOT_FOUND` identik baik korporasinya tidak ada, penggunanya tidak ada, maupun identitasnya sudah dianonimisasi. Identitas SUSPENDED atau DEACTIVATED tetap dikembalikan beserta statusnya; Authentication yang menyeragamkan respons kepada pengguna agar tidak membuka enumerasi.

**Tindakan keamanan akun:** Authentication memanggil `ValidateIdentities` untuk mengetahui tipe principal dan korporasi pengguna yang dituju sebelum memeriksa izin Bank Administrator (FR-LOGIN-008 PRD Autentikasi).

**Event (asinkron, Kafka):** Authentication berlangganan `IdentitySuspended`, `IdentityDeactivated`, `IdentityReactivated`, dan `ContactVerified`; keempatnya juga berlaku untuk API client (`principal_type = API_CLIENT`). Suspensi dan penonaktifan memicu force logout serta pencabutan refresh token; perubahan kontak terverifikasi menjadi kanal OTP berikutnya. Cache status di Authentication (TTL 5 menit, R-003 PRD Autentikasi) diinvalidasi oleh event ini, sehingga penonaktifan tidak menunggu TTL habis.

**Arah sebaliknya:** Identity berlangganan `LoginSucceeded` dari Authentication hanya untuk memperbarui login terakhir (dormansi). Identity tidak pernah memanggil Authentication secara sinkron.

**Kata sandi awal:** saat permintaan pembuatan identitas ditandatangani, Identity memancarkan `IdentityCreated`. Authentication mengonsumsinya, membangkitkan kata sandi awal untuk identitas tersebut, lalu meneruskannya ke Notification Context untuk dikirim ke kontak pengguna baru. Identity tidak pernah melihat kata sandi itu. Ini berlaku untuk:
- CORPORATE_USER (atau CORPORATE_ADMIN tambahan) baru, ketika signer admin korporasi menandatangani permintaan pembuatan pengguna;
- daftar CORPORATE_ADMIN awal suatu korporasi, ketika Corporate memanggil `CreateInitialAdmins` setelah onboarding ditandatangani di Corporate. Satu panggilan memuat beberapa admin baru; setiap admin menerima kata sandi awalnya sendiri.

Detail alur ini (pembangkitan, masa berlaku 72 jam, dan wajib ganti pada login pertama) dirinci di PRD Autentikasi (FR-PWD-008).

### Corporate Management → Identity
**Relasi:** Customer/Supplier dengan Corporate sebagai Upstream. Identity tidak memanggil Corporate pada jalur login: Identity memelihara proyeksi lokal `company_code → corporate_id, status korporasi, kebijakan administrasi` dari event `CorporateRegistered`, `CorporateUpdated`, `CorporateSuspended`, `CorporateReactivated`, dan `CorporateClosed`, melalui Anti-Corruption Layer. Suspensi korporasi mengubah status efektif seluruh identitasnya tanpa mengubah status masing-masing identitas; penutupan korporasi memicu penonaktifan seluruh identitasnya.

Kebijakan administrasi yang dibaca dari Corporate: jumlah signer yang dibutuhkan (Fase 1: satu) dan periode dormansi bila korporasi memakai nilai di luar default (90 hari).

**Admin awal (sinkron, gRPC):** Corporate memanggil `ValidateInitialAdmins` saat onboarding diajukan dan disetujui, lalu `CreateInitialAdmins` setelah disetujui (FR-BANK-001). Data pribadi admin tidak pernah melewati Kafka.

**Rekonsiliasi:** Identity membandingkan proyeksinya dengan `ListCorporates` di Corporate setiap hari.

### Identity → Workflow
**Relasi:** Identity berada di Upstream. Workflow memanggil `ValidateIdentities` (gRPC) untuk memeriksa sekumpulan pengguna yang ditugaskan, dan berlangganan `IdentitySuspended`, `IdentityReactivated`, dan `IdentityDeactivated`.

### Identity ↔ Authority
**Relasi:** Dua arah.
Nama "Authorization" pada versi sebelumnya merujuk ke modul yang sama.
- **Event (Identity Upstream):** Authority berlangganan `IdentityCreated`, `IdentitySuspended`, `IdentityReactivated`, `IdentityDeactivated`, `IdentityAnonymized`, dan `BreakGlassBootstrapExecuted` untuk memelihara proyeksi identitas, menahan atau membersihkan kewenangan, dan mengizinkan bootstrap peran bank.
- **Pemeriksaan izin (Authority Upstream, Customer/Supplier):** Identity memanggil `CheckPermission(identity_id, action, corporate_id)` (gRPC internal) melalui Anti-Corruption Layer pada setiap `SubmitChangeRequest`, `SignChangeRequest`, dan `RejectChangeRequest`, dengan aksi seperti `identity.request.submit` dan `identity.request.sign`. Hasil tidak di-cache, agar pencabutan hak maker/signer langsung berlaku.
- **Pemeriksaan maker/signer terakhir:** Identity memanggil `CheckAdminRemoval(identity_id)` sebelum admin disuspensi atau dinonaktifkan (FR-LIFE-005), karena hanya Authority yang mengetahui pembagian peran.
- **Bila Authority tidak tersedia:** aksi maker-signer ditolak (fail secure) dengan galat yang dapat dicoba ulang. Resolusi identitas untuk login tidak terpengaruh karena tidak bergantung pada Authority.
- `roles` di access token tetap dapat dipakai API Gateway untuk penyaringan kasar (mis. hanya token dengan peran admin yang boleh mencapai endpoint admin Identity), tetapi bukan dasar keputusan maker-signer.

### Identity → Notification
**Relasi:** Identity berada di Upstream. Event `ChangeRequestSubmitted` (pemberitahuan ke signer), pengiriman kata sandi awal dari Authentication (dipicu `IdentityCreated`), `ContactChangeRequested` (pemberitahuan ke kontak lama), dan perubahan status memicu notifikasi. Notification membaca kontak melalui `GetContactPoints(identity_id, purpose)` (gRPC), yang hanya mengembalikan kontak VERIFIED kecuali untuk `purpose = INITIAL_CREDENTIAL` (email pengguna baru yang belum terverifikasi). Kode verifikasi kontak tidak pernah ditaruh di Kafka: Identity mengirimnya lewat panggilan gRPC langsung ke Notification (`SendSecureMessage`), sama seperti OTP, tautan reset, dan kata sandi awal dari Authentication (§6.2 PRD Autentikasi). Kegagalan notifikasi tidak membatalkan perubahan identitas.

### Identity → Audit
**Relasi:** Identity berada di Upstream. Seluruh event identitas dipancarkan melalui pola outbox ke Kafka dengan key `identity_id`. Event membawa maker, signer, alasan, dan nilai sebelum/sesudah; data pribadi sensitif ditulis sebagai versi tersamar (masked).

### Fraud/Risk ↔ Identity
**Relasi:** Identity berada di Upstream untuk event (Fraud berlangganan event perubahan kontak dan penonaktifan sebagai sinyal risiko). Fraud dapat mengirim perintah `SuspendIdentity` dengan alasan `FRAUD`; perintah ini satu-satunya perubahan identitas tanpa maker-signer, karena harus berlaku seketika. Reaktivasi dari suspensi `FRAUD` hanya dapat dilakukan oleh Bank Administrator (maker-signer bank), bukan oleh admin korporasi.

### Portal BFF → Identity
**Relasi:** Corporate Portal BFF (Next.js) dan Bank Administration Portal BFF (Laravel) memanggil REST Identity melalui API Gateway internal dengan access token pengguna. Identity menentukan identitas, realm, dan korporasi pemanggil dari klaim token (`sub`, `corporate_id`, `aud`), tidak pernah dari body request; izin maker/signer diperiksa ke Authority seperti di atas. Tidak ada endpoint Identity yang dapat dijangkau dari internet tanpa melalui gateway.

---

# 7. Model Domain

## 7.1 Aggregate

### Aggregate 1: `Identity`
Melindungi invarian:
- `principal_type`, `realm`, `corporate_id`, dan `username` tidak berubah setelah identitas dibuat
- transisi status hanya mengikuti §14.1; DEACTIVATED dan ANONYMIZED bersifat final
- SUSPENDED selalu membawa tepat satu alasan
- reaktivasi dari alasan `FRAUD` hanya boleh berasal dari permintaan bank
- setiap perubahan menaikkan `version` tepat satu kali (dasar deteksi permintaan usang)

**Berisi:** Identity ID, Principal Type (`BANK_ADMINISTRATOR`/`CORPORATE_ADMIN`/`CORPORATE_USER`/`API_CLIENT`), Realm (`BANK`/`CORPORATE`), Corporate ID (kosong untuk realm bank), Username (kosong untuk API client), Status (`ACTIVE`/`SUSPENDED`/`DEACTIVATED`/`ANONYMIZED`), Status Reason, Version, Last Login At, Profile (entity), Contact Points (koleksi entity), API Client Detail (entity, hanya untuk `API_CLIENT`).

### Aggregate 2: `ChangeRequest`
Melindungi invarian:
- hanya permintaan berstatus `PENDING` yang dapat ditandatangani, ditolak, atau dibatalkan
- signer berbeda dari maker dan bukan subjek permintaan
- hanya maker pengaju yang dapat membatalkan
- permintaan yang melewati `expires_at` tidak dapat ditandatangani
- `target_version` tidak berubah setelah diajukan
- permintaan bank-assisted selalu membawa `request_letter_ref`

**Berisi:** Request ID, Request Type, Realm, Corporate ID, Target Identity ID (kosong untuk pembuatan), Target Version, Payload Before, Payload After, Reason, Maker Identity ID, Signer Identity ID, Status (`PENDING`/`SIGNED`/`REJECTED`/`CANCELLED`/`EXPIRED`/`STALE`), Decision Reason, Bank Assisted, Request Letter Ref, Expires At, Submitted At, Decided At.

### Aggregate 3: `CorporateAdministration`
Aggregate konsistensi untuk aturan lintas identitas dalam satu realm (satu korporasi, atau realm bank). Tidak disimpan sebagai tabel tersendiri; dimuat dari proyeksi korporasi dan hitungan identitas dengan row lock pada baris proyeksi.

Melindungi invarian:
- paling sedikit dua admin berstatus ACTIVE per realm: CORPORATE_ADMIN untuk korporasi, BANK_ADMINISTRATOR untuk realm bank (Minimum Admin Rule), kecuali perubahan dari bank-assisted, Fraud, dormansi, atau event korporasi
- `username` unik dan tidak pernah dipakai ulang dalam realm
- identitas baru hanya dapat dibuat di korporasi berstatus ACTIVE

**Berisi:** Corporate ID, Company Code, Corporate Status, Required Signers, Dormancy Days, Active Admin Count.

## 7.2 Entity (di dalam Aggregate)

| Entity | Aggregate | Atribut Kunci |
|---|---|---|
| `Profile` | Identity | full_name, position, national_id (terenkripsi, opsional), national_id_type |
| `ContactPoint` | Identity | contact_type (`EMAIL`/`PHONE`), value (terenkripsi), status (`UNVERIFIED`/`VERIFIED`/`SUPERSEDED`/`EXPIRED`/`RELEASED`), verified_at |
| `ContactVerification` | Identity | contact_point_id, code_hash, expires_at, attempt_count, send_count |
| `ApiClientDetail` | Identity | client_id, name, description, technical_contact_identity_id, ip_allowlist |

## 7.3 Value Object

| Value Object | Digunakan Di | Mengapa Berupa Value Object |
|---|---|---|
| `IdentityRef` | Resolusi, event, konteks lain | Referensi opak beserta `principal_type`, `corporate_id`, `effective_status`; kesetaraan berdasarkan nilai |
| `LoginIdentifier` | Resolusi | Tuple (`realm`, `company_code`, `username`) yang dinormalisasi; hanya bermakna sebagai satu kesatuan |
| `Username` | Identity | Format dan normalisasi (huruf kecil, trim) dienkapsulasi; imutabel |
| `EmailAddress` / `PhoneNumber` | ContactPoint | Normalisasi (email huruf kecil; ponsel format E.164) dan validasi format dienkapsulasi |
| `StatusReason` | Identity | Enum (`ADMIN`/`FRAUD`/`DORMANT`); kesetaraan berdasarkan nilai |
| `EffectiveStatus` | Resolusi | Dihitung dari status identitas dan status korporasi; tidak disimpan |
| `ChangePayload` | ChangeRequest | Nilai sebelum/sesudah yang imutabel setelah diajukan |
| `RequestLetterRef` | ChangeRequest | Nomor surat permintaan resmi korporasi untuk bank-assisted |
| `CidrBlock` | ApiClientDetail | Rentang IP terstandar; imutabel |

## 7.4 Domain Service

| Service | Tanggung Jawab |
|---|---|
| `ChangeRequestPolicyService` | Memeriksa aturan maker-signer (maker ≠ signer, signer bukan subjek, realm/korporasi sama atau bank-assisted, kunci permintaan tertunda, kedaluwarsa, usang) |
| `ChangeApplicationService` | Menerapkan permintaan yang ditandatangani ke aggregate `Identity` dalam satu transaksi, termasuk pemeriksaan ulang invarian `CorporateAdministration` |
| `IdentityResolutionService` | Menormalisasi `LoginIdentifier`, mencari identitas, dan menghitung `EffectiveStatus` |
| `ContactVerificationService` | Membangkitkan dan memverifikasi kode verifikasi kontak; menerapkan batas percobaan dan pengiriman ulang |
| `DormancyPolicyService` | Menentukan identitas yang melewati periode dormansi |
| `RetentionPolicyService` | Menentukan identitas yang telah melewati masa retensi dan menganonimisasinya |
| `UniquenessService` | Memeriksa keunikan `username` per realm (termasuk tombstone) serta email dan ponsel global |

## 7.5 Repository (Port)

| Repository Port | Operasi |
|---|---|
| `IdentityRepository` | Find by ID, Find by LoginIdentifier, Find by client_id, List by corporate dan filter, Save (dengan optimistic lock `version`) |
| `ChangeRequestRepository` | Find by ID, Find pending by target, List by corporate/realm dan status, Save |
| `CorporateProjectionRepository` | Find by company_code, Find by corporate_id (dengan row lock), Upsert dari event |
| `ContactPointRepository` | Find active by type dan value hash, Save |
| `UsernameTombstoneRepository` | Exists, Save |

Port outbound ke konteks lain:

| Port | Adapter | Operasi |
|---|---|---|
| `AuthorityPort` | gRPC ke Authority | `CheckPermission(identity_id, action, corporate_id, attributes)`, `CheckAdminRemoval(identity_id)` |
| `SecureMessagingPort` | gRPC ke Notification | `SendSecureMessage(identity_id, contact_point, template, params)` untuk kode verifikasi |
| `EventPublisherPort` | Outbox → Kafka | Publikasi domain event |

---

# 8. Kebutuhan Fungsional

## 8.1 Registri dan Resolusi Identitas

**FR-IDN-001: Pengenal Identitas**
Setiap identitas memperoleh `identity_id` (UUID) saat dibuat. `identity_id` tidak pernah berubah, tidak pernah dipakai ulang, dan tetap ada setelah anonimisasi. `identity_id` inilah nilai klaim `sub` pada access token.

**FR-IDN-002: Tipe Principal dan Realm**
- `BANK_ADMINISTRATOR` hanya ada di realm `BANK` dan tidak memiliki `corporate_id`.
- `CORPORATE_ADMIN`, `CORPORATE_USER`, dan `API_CLIENT` hanya ada di realm `CORPORATE` dan wajib memiliki `corporate_id`.
- Tipe principal tidak dapat diubah. Mengubah seseorang dari admin menjadi pengguna transaksi (atau sebaliknya) dilakukan dengan menonaktifkan identitas lama dan membuat identitas baru.
- CORPORATE_ADMIN tidak boleh menjalankan transaksi cash management. Identity memastikannya lewat `principal_type`; penegakan di layanan transaksi dilakukan oleh Authority dan layanan hilir berdasarkan tipe tersebut.

**FR-IDN-003: Aturan Username**
- 3–64 karakter: huruf, angka, titik, garis bawah, tanda hubung; diawali huruf atau angka.
- Dinormalisasi menjadi huruf kecil dan di-trim sebelum disimpan, dicari, maupun dibandingkan.
- Unik per realm: per `company_code` untuk realm korporasi, dan global untuk realm bank.
- Tidak dapat diubah dan tidak pernah dipakai ulang di realm yang sama, termasuk setelah identitas pemiliknya dinonaktifkan atau dianonimisasi. Setelah anonimisasi, keunikan dijaga lewat tombstone berupa HMAC username.
- API client tidak memiliki username; pengenalnya adalah `client_id`.

**FR-IDN-004: Resolusi Identitas untuk Login**
`ResolveIdentity(realm, company_code, username)` (gRPC, hanya Authentication) mengembalikan `IdentityRef` atau `NOT_FOUND`.
- `company_code` dan `username` dinormalisasi sebelum pencarian. Untuk realm `BANK`, `company_code` diabaikan.
- `IdentityRef` berisi `identity_id`, `principal_type`, `corporate_id` (kosong untuk realm bank), dan `effective_status`.
- `NOT_FOUND` dikembalikan secara identik bila korporasi tidak dikenal, korporasi berstatus CLOSED, username tidak ada, atau identitas sudah ANONYMIZED. Pemanggil tidak dapat membedakan keempatnya.
- Identitas SUSPENDED dan DEACTIVATED dikembalikan beserta `effective_status`-nya; Authentication menyeragamkan respons kepada pengguna.
- Resolusi dilayani dari basis data Identity tanpa memanggil konteks lain.

**FR-IDN-005: Resolusi API Client**
`ResolveClient(client_id)` mengembalikan `IdentityRef` untuk `principal_type = API_CLIENT` beserta `ip_allowlist`, atau `NOT_FOUND`. Aturan `NOT_FOUND` dan `effective_status` sama dengan FR-IDN-004.

**FR-IDN-006: Status Efektif**
`effective_status` dihitung saat resolusi:

| Status identitas | Status korporasi | Status efektif |
|---|---|---|
| ACTIVE | ACTIVE | ACTIVE |
| ACTIVE | SUSPENDED | SUSPENDED |
| SUSPENDED | apa pun | SUSPENDED |
| DEACTIVATED | apa pun | DEACTIVATED |

Untuk realm bank, status efektif sama dengan status identitas. Hanya `ACTIVE` yang boleh lanjut ke verifikasi kredensial di Authentication.

**FR-IDN-007: Kueri Identitas oleh Admin**
- Admin korporasi dapat melihat daftar dan detail identitas di korporasinya sendiri, dengan filter tipe principal, status, dan pencarian nama/username.
- Bank Administrator yang memegang izin `identity.admin.read` dapat melihat identitas realm bank dan identitas korporasi mana pun, beserta API client dan permintaan perubahannya (§11.4).
- Nomor identitas (NIK/paspor) ditampilkan tersamar secara default; menampilkan nilai lengkap memerlukan aksi eksplisit yang tercatat di audit (`SensitiveDataViewed`).

## 8.2 Maker-Signer

**FR-CR-001: Tipe Permintaan**

| Tipe | Target | Diajukan oleh |
|---|---|---|
| `CREATE_IDENTITY` | Identitas baru (CORPORATE_ADMIN, CORPORATE_USER, atau BANK_ADMINISTRATOR) | Admin korporasi (untuk korporasinya), Bank Administrator (realm bank atau bank-assisted) |
| `UPDATE_PROFILE` | Identitas manusia | Sama seperti di atas |
| `CHANGE_CONTACT` | Identitas manusia | Sama seperti di atas |
| `SUSPEND_IDENTITY` | Identitas atau API client | Sama seperti di atas |
| `REACTIVATE_IDENTITY` | Identitas atau API client berstatus SUSPENDED | Sama seperti di atas; khusus alasan `FRAUD` hanya Bank Administrator |
| `DEACTIVATE_IDENTITY` | Identitas atau API client | Sama seperti di atas |
| `CREATE_API_CLIENT` | API client baru | Admin korporasi, Bank Administrator (bank-assisted) |
| `UPDATE_API_CLIENT` | API client | Admin korporasi, Bank Administrator (bank-assisted) |

**FR-CR-002: Pengajuan Permintaan (Maker)**
1. Identity menentukan identitas, realm, dan korporasi maker dari klaim token (`sub`, `corporate_id`), bukan dari body.
2. Identity memanggil `CheckPermission(maker, "identity.request.submit", corporate_id, {request_type, target_principal_type})` ke Authority. Ditolak → `ERR-CR-007`. Authority tidak tersedia → `ERR-CR-008` (dapat dicoba ulang).
3. Validasi payload sesuai tipe (format, keunikan sementara, keberadaan target, transisi status valid).
4. Kunci permintaan tertunda: bila target sudah memiliki permintaan `PENDING` → `ERR-CR-012`. Untuk `CREATE_IDENTITY`, kunci berlaku pada pasangan (realm, username) yang diusulkan.
5. Simpan dengan status `PENDING`, `target_version` = versi target saat ini, dan `expires_at` = sekarang + 7 hari.
6. Pancarkan `ChangeRequestSubmitted`.

**FR-CR-003: Penandatanganan (Signer)**
1. Token signer wajib ber-AAL2 atau lebih tinggi; bila tidak → `ERR-CR-009` (step-up MFA).
2. `CheckPermission(signer, "identity.request.sign", corporate_id, {request_type, target_principal_type})`; hasil tidak di-cache.
3. Pemeriksaan `ChangeRequestPolicyService`: status `PENDING` (`ERR-CR-004`), belum kedaluwarsa (`ERR-CR-006`), signer ≠ maker (`ERR-CR-002`), signer bukan subjek (`ERR-CR-003`), signer berada di realm/korporasi yang sama kecuali bank-assisted (`ERR-CR-007`).
4. Bandingkan `payload_digest` yang dikirim signer dengan digest payload tersimpan (§16.6); berbeda → `ERR-CR-005`. Lalu bandingkan `target_version` dengan versi target saat ini. Berbeda → permintaan ditandai `STALE`, `ChangeRequestStale` dipancarkan, dan signer menerima `ERR-CR-005`.
5. Dalam satu transaksi: kunci baris proyeksi korporasi, periksa ulang invarian (keunikan, Minimum Admin Rule, korporasi ACTIVE), terapkan perubahan, naikkan `version` target, set status `SIGNED`, tulis event ke outbox.
6. Pelanggaran invarian pada langkah 5 → transaksi dibatalkan, permintaan tetap `PENDING`, signer menerima kode galat invarian (mis. `ERR-IDN-006`). Maker dapat membatalkan dan mengajukan ulang.

**FR-CR-004: Penolakan dan Pembatalan**
- Signer dapat menolak permintaan `PENDING` dengan alasan wajib (`RejectChangeRequest`); pemeriksaan izin dan AAL sama dengan penandatanganan.
- Maker pengaju dapat membatalkan permintaannya sendiri selama masih `PENDING`.
- Keduanya melepaskan kunci permintaan tertunda.

**FR-CR-005: Kedaluwarsa**
Scheduler menandai permintaan `PENDING` yang melewati `expires_at` (default 7 hari) sebagai `EXPIRED` dan memancarkan `ChangeRequestExpired`.

**FR-CR-006: Permintaan Usang akibat Perubahan Sistem**
Perubahan dari sistem (suspensi Fraud, dormansi, penutupan korporasi) menaikkan `version` target. Permintaan `PENDING` atas target tersebut tidak langsung diubah; ia menjadi `STALE` saat ada yang mencoba menandatanganinya (FR-CR-003 langkah 4). Penonaktifan target oleh sistem langsung menandai permintaan `PENDING`-nya sebagai `STALE`.

**FR-CR-007: Jumlah Signer**
Fase 1: tepat satu signer per permintaan. Kolom `required_signers` di proyeksi korporasi disiapkan untuk multi-signer (F-002) dan saat ini selalu bernilai 1.

**FR-CR-008: Jejak Permintaan**
Setiap permintaan menyimpan maker, signer, waktu, alasan, kanal (portal/mobile), serta nilai sebelum dan sesudah. Data pribadi di dalam payload dienkripsi di tingkat kolom (§12.1). Permintaan tidak pernah dihapus selama masa retensi identitas targetnya.

## 8.3 Siklus Hidup Identitas

**FR-LIFE-001: Pembuatan Identitas**
Saat `CREATE_IDENTITY` ditandatangani: identitas dibuat berstatus `ACTIVE`, email disimpan `UNVERIFIED`, ponsel disimpan `UNVERIFIED`, lalu `IdentityCreated` dipancarkan. Authentication mengonsumsi event ini untuk membangkitkan dan mengirim kata sandi awal (lihat §6.2). Identitas belum dapat dipakai sebelum kata sandi awal diterima, karena Authentication belum memiliki kredensial untuknya.

**FR-LIFE-002: Suspensi**
- Oleh admin (`SUSPEND_IDENTITY`, alasan `ADMIN`) lewat maker-signer.
- Oleh Fraud Context (`SuspendIdentity` gRPC, alasan `FRAUD`), langsung tanpa maker-signer; wajib membawa `case_ref` dari Fraud.
- Oleh dormansi (alasan `DORMANT`, FR-DORM-001).
- Identitas yang sudah SUSPENDED tidak dapat disuspensi lagi dengan alasan berbeda, kecuali `FRAUD` yang selalu menimpa alasan lain (alasan sebelumnya disimpan di riwayat).
- Memancarkan `IdentitySuspended`; Authentication melakukan force logout dan mencabut refresh token.

**FR-LIFE-003: Reaktivasi**
- Lewat `REACTIVATE_IDENTITY` (maker-signer).
- Alasan `FRAUD`: hanya permintaan dari Bank Administrator. Admin korporasi yang mengajukan → `ERR-CR-007`.
- Alasan `ADMIN` dan `DORMANT`: admin korporasi atau bank-assisted.
- Reaktivasi tidak membuka lockout di Authentication.
- Memancarkan `IdentityReactivated`.

**FR-LIFE-004: Penonaktifan**
- Lewat `DEACTIVATE_IDENTITY` (maker-signer), atau otomatis saat korporasi ditutup (`CorporateClosed`).
- Final: identitas DEACTIVATED tidak dapat diaktifkan kembali. Orang yang sama yang kembali harus dibuatkan identitas baru dengan username baru.
- Kontak identitas berubah menjadi `RELEASED` sehingga email dan ponselnya dapat dipakai identitas lain.
- Permintaan `PENDING` atas identitas ini ditandai `STALE`.
- Memancarkan `IdentityDeactivated`; Authentication mencabut seluruh sesi, refresh token, kredensial, dan faktor MFA identitas tersebut.

**FR-LIFE-005: Minimum Admin Rule**
`SUSPEND_IDENTITY` atau `DEACTIVATE_IDENTITY` atas admin (CORPORATE_ADMIN, atau BANK_ADMINISTRATOR untuk realm bank) ditolak dengan `ERR-IDN-006` bila akan menyisakan kurang dari dua admin ACTIVE di realm tersebut. Pengecualian, karena tidak dapat ditunda: bank-assisted, suspensi Fraud, suspensi dormansi, dan penutupan korporasi. Bila pengecualian membuat korporasi memiliki kurang dari dua admin aktif, Identity memancarkan `AdminDeficitDetected` agar operasional bank menghubungi korporasi.

Aturan yang sama melindungi pembagian peran: admin yang menjadi maker atau signer aktif terakhir di realm-nya tidak dapat disuspensi atau dinonaktifkan. Karena peran dimiliki Authority, Identity memanggil `CheckAdminRemoval` saat pengajuan dan sekali lagi saat penandatanganan, sebelum transaksi basis data dimulai.
- Jawaban `LAST_MAKER` atau `LAST_SIGNER` → `ERR-IDN-006`. Penggantinya diberi peran lebih dulu, atau korporasi memakai bank-assisted.
- Authority tidak tersedia → `ERR-CR-008` (dapat dicoba ulang).
- Pengecualiannya sama dengan di atas; pada pengecualian, `CheckAdminRemoval` tidak dipanggil.
- Dua perubahan yang ditandatangani hampir bersamaan masih dapat lolos sebelum Authority menerima event yang pertama. Authority mendeteksinya sebagai `AT_RISK` dan memberi tahu bank.

**FR-LIFE-006: Dampak Status Korporasi**
- `CorporateSuspended`: status identitas tidak berubah; status efektif seluruh identitas korporasi menjadi SUSPENDED. Identity memancarkan `CorporateIdentitiesSuspended` (satu event per korporasi, bukan per identitas) agar Authentication melakukan force logout massal.
- `CorporateReactivated`: status efektif kembali mengikuti status identitas; dipancarkan `CorporateIdentitiesReactivated`.
- `CorporateClosed`: seluruh identitas korporasi dinonaktifkan oleh sistem (FR-LIFE-004).

## 8.4 Profil dan Kontak

**FR-PROFILE-001: Data Profil**
- Wajib: nama lengkap, jabatan, email, nomor ponsel.
- Opsional: nomor identitas (NIK atau paspor) beserta jenisnya, hanya bila diminta korporasi atau regulasi. Disimpan terenkripsi.
- Tanggal lahir dan data pribadi lain di luar daftar ini tidak dikumpulkan.
- API client tidak memiliki profil manusia; ia memiliki nama, deskripsi, dan penanggung jawab teknis (FR-CLIENT-001).

**FR-PROFILE-002: Perubahan Profil**
Seluruh perubahan profil melalui `UPDATE_PROFILE` (maker-signer). Pengguna tidak dapat mengubah profilnya sendiri secara langsung; ia dapat melihat profilnya lewat `GET /api/v1/identity/me`.

**FR-CONTACT-001: Keunikan Kontak**
Email dan nomor ponsel masing-masing unik secara global di antara kontak berstatus `UNVERIFIED` atau `VERIFIED` milik identitas ACTIVE atau SUSPENDED. Pencarian keunikan memakai HMAC nilai yang dinormalisasi (blind index), bukan nilai polos. Email bersama ditolak oleh aturan keunikan ini. Tidak ada pengecualian untuk orang yang sama: kontak milik CORPORATE_ADMIN tidak dapat dipakai untuk membuat CORPORATE_USER, sehingga orang yang memegang kedua identitas wajib memiliki email dan ponsel berbeda untuk masing-masing. Kontak baru dapat dipakai identitas lain setelah identitas pemegangnya dinonaktifkan (status kontak `RELEASED`).

**FR-CONTACT-002: Perubahan Kontak**
1. Maker mengajukan `CHANGE_CONTACT` (email, ponsel, atau keduanya); signer menandatangani.
2. Kontak baru disimpan `UNVERIFIED`; kontak lama tetap `VERIFIED` dan tetap menjadi kanal OTP.
3. Identity membangkitkan kode 6 digit untuk kontak baru dan mengirimnya lewat `SendSecureMessage` ke Notification. Kode tidak pernah dimuat di event Kafka.
4. Identity memancarkan `ContactChangeRequested`; Notification mengirim pemberitahuan "kontak Anda sedang diubah" ke kontak lama.
5. Pemilik identitas login seperti biasa (MFA OTP tetap ke kontak lama) lalu memasukkan kode di portal.
6. Kode benar → kontak baru `VERIFIED`, kontak lama `SUPERSEDED`, `ContactVerified` dipancarkan.
7. Tidak diverifikasi dalam 7 hari → kontak baru `EXPIRED`, kontak lama tetap berlaku, `ContactChangeExpired` dipancarkan.

**FR-CONTACT-003: Aturan Kode Verifikasi**
- 6 digit acak kriptografis; hanya hash-nya yang disimpan.
- Berlaku 30 menit sejak dikirim.
- Maksimal 5 percobaan salah per kode; setelah itu kode batal dan pengguna harus meminta kode baru.
- Pengiriman ulang: maksimal 5 kali per perubahan kontak, jeda minimal 60 detik.
- Hanya dapat dimasukkan oleh pemilik identitas dalam sesi terautentikasi (`sub` token = identitas pemilik kontak), atau lewat Authentication selama penyiapan akun (FR-CONTACT-004).

**FR-CONTACT-004: Kontak Pengguna Baru**
- Email pengguna baru menjadi `VERIFIED` saat penyiapan akunnya selesai (dari event `LoginSucceeded`, yang baru dipancarkan setelah seluruh langkah selesai), karena kata sandi awal hanya dikirim ke email itu.
- Ponsel pengguna baru diverifikasi pada login pertama, setelah ganti kata sandi wajib dan sebelum pendaftaran MFA, dengan kode yang sama seperti FR-CONTACT-003.
- Selama penyiapan akun pengguna belum memiliki Access Token, sehingga tidak dapat memanggil `/me/contacts/*`. Authentication yang meminta dan memeriksa kode lewat RPC `SendPhoneVerification` dan `VerifyPhone` (§11.5), setelah kata sandi pengguna terbukti benar (FR-LOGIN-007 PRD Autentikasi).
- Bila ponsel sudah `VERIFIED`, kedua RPC tetap mengirim dan memeriksa kode sebagai bukti kepemilikan; status kontak tidak berubah dan `ContactVerified` tidak dipancarkan lagi.

**FR-CONTACT-005: Penyediaan Kontak ke Notification**
`GetContactPoints(identity_id, purpose)` (gRPC, hanya Notification dan Authentication) mengembalikan kontak `VERIFIED`. Pengecualian: `purpose = INITIAL_CREDENTIAL` dan `PASSWORD_RESET` mengembalikan email `UNVERIFIED` untuk identitas yang belum pernah login, agar pengguna yang kata sandi awalnya kedaluwarsa tetap dapat menerima tautan reset. Identitas DEACTIVATED atau ANONYMIZED tidak mengembalikan kontak apa pun.

## 8.5 API Client

**FR-CLIENT-001: Pendaftaran API Client**
- Lewat `CREATE_API_CLIENT` (maker-signer) oleh admin korporasi atau bank-assisted.
- Data: nama (unik per korporasi), deskripsi, penanggung jawab teknis (identitas CORPORATE_ADMIN atau CORPORATE_USER ACTIVE di korporasi yang sama), dan daftar CIDR IP yang diizinkan (opsional).
- Pendaftaran API client tidak memerlukan lisensi produk.
- `client_id` dibangkitkan sistem saat ditandatangani (`cli_` + 24 karakter acak), unik global.
- `IdentityCreated` dengan `principal_type = API_CLIENT` dipancarkan. Pembangkitan dan penyerahan `client_secret` menjadi tanggung jawab Authentication: secret ditampilkan sekali di Corporate Portal kepada admin korporasi, tidak pernah dikirim lewat email atau Kafka (FR-TOKEN-008 PRD Autentikasi).

**FR-CLIENT-002: Perubahan API Client**
Nama, deskripsi, penanggung jawab teknis, dan daftar CIDR diubah lewat `UPDATE_API_CLIENT`. Penegakan daftar CIDR dilakukan Authentication saat penerbitan token Client Credentials; nilai terbarunya diperoleh dari `ResolveClient`.

**FR-CLIENT-003: Siklus Hidup API Client**
Suspensi, reaktivasi, dan penonaktifan API client mengikuti FR-LIFE-002 s.d. FR-LIFE-004. Dormansi tidak berlaku untuk API client pada Fase 1. Bila penanggung jawab teknis dinonaktifkan, API client tetap aktif tetapi ditandai `technical_contact_missing` dan dipancarkan `ApiClientOwnerMissing` agar admin korporasi menunjuk penanggung jawab baru.

## 8.6 Onboarding, Realm Bank, dan Bantuan Bank

**FR-BANK-001: Admin Korporasi Awal**
Onboarding diajukan dan ditandatangani di Corporate (PRD Corporate FR-ONB-001 dan FR-ONB-002). Identity tidak mengulang maker-signer; ia hanya melayani dua RPC dari Corporate.
1. `ValidateInitialAdmins` memeriksa format dan keunikan username, email, dan ponsel, lalu mengembalikan seluruh pelanggaran (`ref`, `field`, `reason`). Pemeriksaan ini tidak memesan apa pun.
2. `CreateInitialAdmins` mensyaratkan korporasi sudah diproyeksikan (bila belum → `CORPORATE_NOT_PROJECTED`, dapat dicoba ulang) dan ACTIVE, paling sedikit dua CORPORATE_ADMIN, serta maker dan signer bank yang berbeda.
3. Seluruh admin dibuat dalam satu transaksi; satu gagal (mis. email bukan unik) → semua batal dan pelanggarannya dikembalikan.
4. `IdentityCreated` dipancarkan per admin; Authentication mengirim kata sandi awal ke masing-masing.
5. `onboarding_id` adalah kunci idempotensi: panggilan ulang setelah berhasil mengembalikan `identity_id` yang sama. Panggilan yang ditolak tidak disimpan, sehingga `onboarding_id` yang sama dapat dipakai lagi setelah datanya diperbaiki.
6. Hanya satu onboarding per korporasi (`ERR-IDN-008`); penambahan admin berikutnya lewat `CREATE_IDENTITY` oleh admin korporasi atau bank-assisted.
7. Nomor dokumen, maker, dan signer dari Corporate disimpan sebagai bukti persetujuan.

**FR-BANK-002: Pengelolaan Realm Bank**
BANK_ADMINISTRATOR dibuat, diubah, disuspensi, dan dinonaktifkan lewat maker-signer oleh Bank Administrator lain. Minimum Admin Rule berlaku untuk realm bank.

**FR-BANK-003: Bantuan Bank (Bank-Assisted)**
- Bank Administrator dapat mengajukan permintaan apa pun atas identitas korporasi mana pun dengan `bank_assisted = true` dan `request_letter_ref` wajib (tanpa itu → `ERR-CR-010`).
- Maker dan signer sama-sama Bank Administrator.
- Boleh melanggar Minimum Admin Rule (FR-LIFE-005).
- Bank Administrator hanya dapat menandatangani, menolak, atau membatalkan permintaan yang dibuat Bank Administrator. Permintaan yang dibuat admin korporasi hanya dapat dibacanya.
- Permintaan bank-assisted terlihat oleh admin korporasi bersangkutan (read-only) dan memicu notifikasi ke seluruh admin aktif korporasi itu.

**FR-BANK-004: Break-Glass Bootstrap**
- Perintah administratif `identity-service bootstrap-bank-admins`, dijalankan di dalam container Identity (`docker compose exec`); tidak ada endpoint REST maupun gRPC untuk ini.
- Hanya dapat berjalan bila realm bank memiliki kurang dari dua BANK_ADMINISTRATOR ACTIVE.
- Admin yang terkunci karena gagal login tetap berstatus ACTIVE, sehingga prosedur ini tidak berlaku bagi mereka. Kuncinya dibuka lewat perintah darurat Authentication (FR-LOGIN-008 PRD Autentikasi).
- Membuat tepat dua BANK_ADMINISTRATOR sekaligus; wajib mencantumkan nomor persetujuan tertulis dua pejabat (mis. CISO dan Head of Operations).
- Memancarkan `BreakGlassBootstrapExecuted` dan alert ke tim keamanan.
- Kedua identitas belum memiliki peran. Bootstrap dilanjutkan di Authority dengan perintah `bootstrap-bank-roles`, yang memberi satu orang peran maker dan satu orang lainnya peran signer (PRD Authority).
- Prosedur lengkap (dual custody, penyimpanan persetujuan) ditulis di runbook operasional.

## 8.7 Dormansi dan Retensi

**FR-DORM-001: Dormansi**
- `last_login_at` diperbarui dari `LoginSucceeded` (consumer idempoten; nilai hanya maju).
- Scheduler harian menyuspensi identitas manusia ACTIVE dengan `last_login_at` (atau `created_at` bila belum pernah login) lebih lama dari periode dormansi (default 90 hari; dapat ditimpa per korporasi lewat proyeksi korporasi), dengan alasan `DORMANT`.
- Notifikasi peringatan dikirim 14 hari sebelum dormansi (`DormancyWarning`).
- Tidak berlaku untuk API client pada Fase 1.

**FR-RET-001: Retensi dan Anonimisasi**
- Identitas DEACTIVATED disimpan selama masa retensi (default 10 tahun sejak penonaktifan, mengacu UU No. 8/1997 tentang Dokumen Perusahaan; dikonfirmasi Compliance).
- Setelah masa retensi, scheduler menganonimisasi: profil, kontak, dan nilai data pribadi di payload permintaan dihapus; username diganti tombstone HMAC; `identity_id`, tipe, korporasi, dan riwayat status (tanpa data pribadi) dipertahankan.
- Memancarkan `IdentityAnonymized`.

**FR-RET-002: Permintaan Subjek Data (UU PDP)**
Permintaan penghapusan dari pengguna aktif diproses sebagai `DEACTIVATE_IDENTITY` oleh admin korporasi; data tetap disimpan selama masa retensi atas dasar kewajiban hukum, lalu dianonimisasi. Permintaan akses data pribadi dilayani lewat `GET /api/v1/identity/me`.

## 8.8 Aturan Bisnis

| ID | Aturan |
|---|---|
| BR-IDN-001 | Tidak ada perubahan identitas oleh manusia tanpa maker-signer. Pengecualian: suspensi oleh Fraud Context, dan pembuatan admin korporasi awal yang maker-signernya sudah dilakukan di Corporate (FR-BANK-001) |
| BR-IDN-002 | Maker tidak dapat menandatangani permintaannya sendiri; signer tidak boleh menjadi subjek permintaan |
| BR-IDN-003 | Satu target hanya boleh memiliki satu permintaan `PENDING` |
| BR-IDN-004 | Penandatanganan mensyaratkan AAL2 dan pemeriksaan izin langsung ke Authority tanpa cache |
| BR-IDN-005 | Tipe principal, realm, korporasi, dan username tidak dapat diubah; username tidak pernah dipakai ulang di realm yang sama |
| BR-IDN-006 | CORPORATE_ADMIN tidak boleh menjalankan transaksi cash management |
| BR-IDN-007 | Setiap realm memiliki paling sedikit dua admin ACTIVE, termasuk sedikitnya satu maker dan satu signer (FR-LIFE-005), kecuali akibat bank-assisted, Fraud, dormansi, atau penutupan korporasi |
| BR-IDN-008 | Reaktivasi dari suspensi `FRAUD` hanya oleh Bank Administrator |
| BR-IDN-009 | Email dan ponsel unik secara global di antara identitas ACTIVE/SUSPENDED, tanpa pengecualian untuk orang yang sama; email bersama tidak diperbolehkan; kontak dilepas saat identitas dinonaktifkan |
| BR-IDN-010 | Hanya kontak `VERIFIED` yang dipakai untuk OTP; kontak baru diverifikasi oleh pemiliknya dalam sesi terautentikasi atau selama penyiapan akun |
| BR-IDN-011 | Kode verifikasi dan kata sandi awal tidak pernah dimuat di event Kafka |
| BR-IDN-012 | Bank-assisted selalu tersedia dan selalu mensyaratkan nomor surat permintaan resmi korporasi |
| BR-IDN-013 | Identitas korporasi menentukan korporasinya dari klaim token pemanggil, tidak pernah dari body request |

---

# 9. User Story & Kriteria Penerimaan

## US-001: Menambah Pengguna Transaksi Baru
**Sebagai** admin korporasi (maker), **saya ingin** mengajukan pengguna baru, **agar** karyawan baru dapat menjalankan transaksi setelah disetujui admin lain.

**Kriteria Penerimaan:**
- Pengajuan dengan username, nama, jabatan, email, dan ponsel valid menghasilkan permintaan `PENDING`
- Username yang pernah dipakai di korporasi yang sama (termasuk milik pengguna nonaktif) ditolak
- Email atau ponsel yang dipakai identitas aktif lain (di korporasi mana pun) ditolak
- Admin signer menerima notifikasi permintaan menunggu tanda tangan
- Pengguna belum ada (tidak dapat login) sebelum permintaan ditandatangani

## US-002: Menandatangani Permintaan
**Sebagai** admin korporasi (signer), **saya ingin** meninjau nilai sebelum dan sesudah lalu menandatangani, **agar** perubahan berlaku dengan dual control.

**Kriteria Penerimaan:**
- Detail permintaan menampilkan maker, waktu, alasan, dan perbandingan nilai sebelum/sesudah
- Menandatangani permintaan sendiri ditolak (`ERR-CR-002`)
- Menandatangani permintaan yang subjeknya diri sendiri ditolak (`ERR-CR-003`)
- Token tanpa MFA (AAL1) diminta step-up (`ERR-CR-009`)
- Hak signer yang baru dicabut di Authority langsung membuat penandatanganan ditolak
- Setelah ditandatangani, pengguna baru menerima kata sandi awal di email

## US-003: Menolak atau Membatalkan Permintaan
**Sebagai** admin korporasi, **saya ingin** menolak (sebagai signer) atau membatalkan (sebagai maker) permintaan, **agar** usulan yang keliru tidak berlaku.

**Kriteria Penerimaan:**
- Penolakan wajib menyertakan alasan dan terlihat oleh maker
- Hanya maker pengaju yang dapat membatalkan
- Setelah ditolak atau dibatalkan, permintaan baru atas target yang sama dapat diajukan

## US-004: Menonaktifkan Karyawan yang Keluar
**Sebagai** admin korporasi, **saya ingin** menonaktifkan pengguna yang keluar, **agar** ia segera kehilangan akses.

**Kriteria Penerimaan:**
- Setelah ditandatangani, sesi aktif pengguna dicabut dalam < 1 menit
- Login berikutnya dengan username tersebut gagal
- Username tidak dapat dipakai lagi di korporasi yang sama
- Email dan ponselnya dapat dipakai untuk identitas lain
- Menonaktifkan admin yang menyisakan kurang dari dua admin aktif ditolak (`ERR-IDN-006`)
- Menonaktifkan satu-satunya maker atau signer aktif juga ditolak (`ERR-IDN-006`)

## US-005: Mengganti Nomor Ponsel
**Sebagai** pengguna korporasi, **saya ingin** nomor ponsel baru saya dipakai untuk OTP, **agar** saya tetap dapat login setelah ganti nomor.

**Kriteria Penerimaan:**
- Perubahan diajukan maker dan ditandatangani signer; pengguna tidak dapat mengubahnya sendiri
- Kode verifikasi dikirim ke nomor baru; pemberitahuan dikirim ke nomor lama
- OTP login tetap ke nomor lama sampai nomor baru terverifikasi
- Kode hanya dapat dimasukkan setelah pengguna login
- Kode salah 5 kali membatalkan kode; kode berlaku 30 menit
- Tidak diverifikasi dalam 7 hari → perubahan kedaluwarsa, nomor lama tetap berlaku

## US-006: Login Pertama Pengguna Baru
**Sebagai** pengguna baru, **saya ingin** menyiapkan akun saya pada login pertama, **agar** akun saya aman sejak awal.

**Kriteria Penerimaan:**
- Login dengan kata sandi awal dari email membuka penyiapan akun; email menjadi terverifikasi setelah seluruh langkahnya selesai
- Pengguna wajib mengganti kata sandi sebelum melanjutkan
- Pengguna wajib memverifikasi nomor ponsel sebelum pendaftaran MFA
- Kata sandi awal yang melewati masa berlakunya tidak dapat dipakai

## US-007: Mendaftarkan API Client
**Sebagai** admin korporasi, **saya ingin** mendaftarkan sistem ERP kami sebagai API client, **agar** ERP dapat memanggil Public API.

**Kriteria Penerimaan:**
- Penanggung jawab teknis harus pengguna aktif di korporasi yang sama
- Setelah ditandatangani, `client_id` diterbitkan dan terlihat di daftar API client
- Daftar CIDR yang diubah berlaku pada penerbitan token berikutnya

## US-008: Onboarding Korporasi oleh Bank
**Sebagai** Bank Administrator, **saya ingin** mendaftarkan admin awal korporasi baru, **agar** korporasi dapat mengelola penggunanya sendiri.

**Kriteria Penerimaan:**
- Onboarding diajukan dan ditandatangani di Corporate; Identity menerima `CreateInitialAdmins`
- Permintaan dengan kurang dari dua admin ditolak
- Korporasi yang belum diproyeksikan menghasilkan `CORPORATE_NOT_PROJECTED` dan dapat dicoba ulang
- Seluruh admin dibuat bersamaan atau tidak sama sekali
- Setiap admin menerima kata sandi awalnya sendiri
- Onboarding kedua untuk korporasi yang sama ditolak
- Panggilan ulang dengan `onboarding_id` yang sama tidak membuat admin kedua kalinya

## US-009: Bantuan Bank
**Sebagai** Bank Administrator, **saya ingin** mereset admin korporasi atas surat resmi, **agar** korporasi yang kehilangan admin dapat beroperasi kembali.

**Kriteria Penerimaan:**
- Permintaan tanpa nomor surat ditolak (`ERR-CR-010`)
- Maker dan signer sama-sama Bank Administrator
- Seluruh admin aktif korporasi menerima notifikasi
- Permintaan terlihat di riwayat korporasi dengan penanda bank-assisted

## US-010: Suspensi oleh Fraud
**Sebagai** analis fraud (melalui Fraud Context), **saya ingin** menyuspensi identitas seketika, **agar** dana tidak dapat dialihkan selama investigasi.

**Kriteria Penerimaan:**
- Suspensi berlaku tanpa maker-signer, dengan `case_ref` wajib
- Sesi pengguna dicabut dalam < 1 menit
- Admin korporasi tidak dapat mereaktivasi; hanya Bank Administrator
- Permintaan `PENDING` atas identitas tersebut menjadi usang saat ditandatangani

## US-011: Dormansi
**Sebagai** petugas kepatuhan, **saya ingin** akun yang tidak dipakai disuspensi otomatis, **agar** akun terlantar tidak menjadi celah.

**Kriteria Penerimaan:**
- Pengguna tanpa login selama 90 hari disuspensi dengan alasan `DORMANT`
- Peringatan dikirim 14 hari sebelumnya
- Reaktivasi lewat maker-signer admin korporasi
- API client tidak terkena dormansi

## US-012: Melihat Profil Sendiri
**Sebagai** pengguna korporasi, **saya ingin** melihat data pribadi yang disimpan tentang saya, **agar** saya dapat memastikan kebenarannya.

**Kriteria Penerimaan:**
- Menampilkan nama, jabatan, email dan ponsel (beserta status verifikasi), dan tipe principal
- Nomor identitas ditampilkan tersamar
- Tidak ada aksi ubah langsung; tersedia petunjuk menghubungi admin korporasi

---

# 10. Arsitektur

## 10.1 Gaya Arsitektur
Mengikuti §2 Konvensi Platform: Hexagonal Architecture (Ports and Adapters) + Clean Architecture, microservice yang dapat di-deploy secara independen, dengan lapisan `domain`, `usecase`, `repository`, dan `delivery`.

```
┌────────────────────────────────────────────────────────────────────┐
│                        Identity Service                            │
│                                                                    │
│  ┌──────────────┐    ┌────────────────────────────────────────┐   │
│  │   Delivery   │───▶│                Usecase                 │   │
│  │  (Inbound)   │    └────────────────┬───────────────────────┘   │
│  │ - REST (chi) │                     │                            │
│  │ - gRPC       │    ┌────────────────▼───────────────────────┐   │
│  │   (internal) │    │                Domain                  │   │
│  │ - Event      │    │  (Identity, ChangeRequest,             │   │
│  │   Consumer   │    │   CorporateAdministration, Events)     │   │
│  │ - Scheduler  │    └────────────────┬───────────────────────┘   │
│  └──────────────┘                     │                            │
│  ┌──────────────┐                     │                            │
│  │  Repository  │◀───────────────────┘                            │
│  │  (Outbound)  │                                                  │
│  │ - PostgreSQL │  - Authority client (gRPC)                       │
│  │ - Kafka      │  - Notification client (gRPC)                    │
│  │ - Vault      │                                                  │
│  └──────────────┘                                                  │
└────────────────────────────────────────────────────────────────────┘
```

## 10.2 Tumpukan Teknologi

Mengikuti §3 Konvensi Platform: Go, `go-chi/chi` v5 untuk REST (ditulis manual, tanpa code generator), `grpc-go` untuk RPC internal, kontrak di `probopass` (package `probopass.identity.v1`), pustaka platform `kingler`, PostgreSQL 16, Redis 7, Kafka, Vault, Kong, Docker Compose, OpenTelemetry. Tambahan khusus Identity:

| Lapisan | Teknologi | Alasan |
|---|---|---|
| Enkripsi kolom | Vault Transit Engine (envelope encryption) | Data pribadi (NIK, email, ponsel, payload permintaan) dienkripsi di aplikasi; kunci tidak pernah berada di basis data |
| Blind index | HMAC-SHA256 dengan kunci dari Vault | Pencarian keunikan email, ponsel, dan tombstone username tanpa menyimpan nilai polos yang dapat dicari |
| Scheduler | Job internal dengan leader election (advisory lock PostgreSQL) | Kedaluwarsa permintaan, dormansi, retensi; hanya satu instance yang menjalankan |

## 10.3 Desain Statelessness

Seluruh container stateless:
- **Identitas, permintaan, kontak, proyeksi korporasi** → PostgreSQL
- **Penghitung rate limit verifikasi kontak** → Redis
- **Kunci enkripsi dan HMAC** → Vault (kunci HMAC di-cache di memori; enkripsi lewat Transit)
- Resolusi identitas dilayani langsung dari PostgreSQL; cache resolusi berada di sisi Authentication (R-003 PRD Autentikasi)

## 10.4 Pola Outbox dan Inbox

Mengikuti §9 Konvensi Platform (`kingler/pkg/platform/outbox` dan `inbox`). Kafka record key diisi `identity_id`; untuk event tingkat korporasi (`CorporateIdentitiesSuspended`, `AdminDeficitDetected`) diisi `corporate_id`. Consumer event dari Corporate Context dan Authentication idempoten berdasarkan `event_id` (tabel `processed_events`). Proyeksi korporasi hanya menerima event dengan versi lebih baru dari yang tersimpan, agar event yang datang tidak berurutan tidak menimpa status terbaru.

## 10.5 Transport API

Aturan transport, kontrak, dan port mengikuti §4 Konvensi Platform:

| Kebutuhan | Transport | Pemanggil |
|---|---|---|
| Kueri identitas, pengajuan/penandatanganan permintaan, verifikasi kontak | REST (§11) | Corporate Portal BFF dan Bank Administration Portal BFF via API Gateway internal; Mobile Approval via API Gateway publik (hanya kueri permintaan, tanda tangan, dan tolak) |
| `ResolveIdentity`, `ResolveClient` | gRPC `InternalIdentityService` | Authentication |
| `GetContactPoints` | gRPC `InternalIdentityService` | Notification, Authentication |
| `SendPhoneVerification`, `VerifyPhone` | gRPC `InternalIdentityService` | Authentication |
| `SuspendIdentity` | gRPC `InternalIdentityService` | Fraud/Risk |
| `ValidateInitialAdmins`, `CreateInitialAdmins` | gRPC `InternalIdentityService` | Corporate |
| `ValidateIdentities` | gRPC `InternalIdentityService` | Workflow, Authentication |
| `CheckPermission`, `CheckAdminRemoval`, `ListCorporates`, `SendSecureMessage` | gRPC keluar | Identity sebagai klien |

- Port REST hanya untuk Kong; port gRPC hanya untuk Authentication, Notification, Corporate, Workflow, dan Fraud/Risk. Pemanggil per RPC: `ResolveIdentity`/`ResolveClient` hanya Authentication; `GetContactPoints` hanya Notification dan Authentication; `SendPhoneVerification`/`VerifyPhone` hanya Authentication; `SuspendIdentity` hanya Fraud/Risk; `ValidateInitialAdmins`/`CreateInitialAdmins` hanya Corporate; `ValidateIdentities` hanya Workflow dan Authentication. Ini aturan desain (§5.2 Konvensi Platform); di Docker Compose tidak ada penegakan di jaringan, sehingga container mana pun di network internal secara teknis dapat memanggil RPC mana pun.
- Identitas pemanggil REST berasal dari header `X-Authenticated-User` yang diteruskan API Gateway (§6 Konvensi Platform); Identity menolak request tanpa header yang sah.
- Penanganan galat, paritas kode, dan observabilitas mengikuti §8 Konvensi Platform.

---

# 11. Desain REST API

Kontrak respons mengikuti §7 Konvensi Platform, dengan prefiks `/api/v1/identity`. Semua endpoint mensyaratkan access token; korporasi dan identitas pemanggil diambil dari `X-Authenticated-User` (§6 Konvensi Platform).

## Katalog Kode Galat Identity

| Kode | Arti |
|---|---|
| `ERR-IDN-001` | Identitas tidak ditemukan (atau di luar korporasi pemanggil) |
| `ERR-IDN-002` | Username sudah dipakai atau pernah dipakai di realm ini |
| `ERR-IDN-003` | Email sudah dipakai identitas aktif lain |
| `ERR-IDN-004` | Nomor ponsel sudah dipakai identitas aktif lain |
| `ERR-IDN-005` | Transisi status tidak valid |
| `ERR-IDN-006` | Melanggar Minimum Admin Rule, atau target adalah maker/signer aktif terakhir |
| `ERR-IDN-007` | Korporasi tidak aktif atau belum terdaftar |
| `ERR-IDN-008` | Korporasi sudah pernah di-onboard |
| `ERR-CR-001` | Permintaan tidak ditemukan |
| `ERR-CR-002` | Maker tidak dapat menandatangani permintaannya sendiri |
| `ERR-CR-003` | Signer adalah subjek permintaan |
| `ERR-CR-004` | Permintaan tidak lagi berstatus PENDING |
| `ERR-CR-005` | Permintaan usang; target telah berubah |
| `ERR-CR-006` | Permintaan kedaluwarsa |
| `ERR-CR-007` | Tidak berwenang untuk aksi ini |
| `ERR-CR-008` | Pemeriksaan izin tidak tersedia; coba lagi |
| `ERR-CR-009` | Diperlukan MFA (AAL2) untuk aksi ini |
| `ERR-CR-010` | Bank-assisted mensyaratkan nomor surat permintaan |
| `ERR-CR-012` | Target masih memiliki permintaan yang menunggu tanda tangan |
| `ERR-CONTACT-001` | Kode verifikasi salah |
| `ERR-CONTACT-002` | Kode verifikasi kedaluwarsa atau dibatalkan |
| `ERR-CONTACT-003` | Batas pengiriman ulang tercapai atau terlalu cepat |
| `ERR-CONTACT-004` | Tidak ada verifikasi kontak yang tertunda |

Galat validasi request memakai keluarga umum `ERR-REQUEST-*` (§7.5 Konvensi Platform).

## 11.1 API Identitas Korporasi (Admin Korporasi)

### GET /api/v1/identity/users
Daftar identitas di korporasi pemanggil. Query: `principal_type`, `status`, `q` (nama/username), `page`, `page_size`. Mengembalikan `identity_id`, `username`, `principal_type`, `status`, `status_reason`, `full_name`, `position`, `last_login_at`, `has_pending_request`.

### GET /api/v1/identity/users/{identity_id}
Detail identitas, termasuk kontak (tersamar sebagian) beserta status verifikasinya dan riwayat status. Identitas di luar korporasi pemanggil → `ERR-IDN-001`.

### POST /api/v1/identity/users/{identity_id}/national-id/reveal
Menampilkan nomor identitas lengkap. Memerlukan izin `identity.pii.reveal`; tercatat sebagai `SensitiveDataViewed`.

### GET /api/v1/identity/api-clients
### GET /api/v1/identity/api-clients/{identity_id}
Daftar dan detail API client korporasi pemanggil: `client_id`, nama, deskripsi, penanggung jawab teknis, daftar CIDR, status.

## 11.2 API Permintaan Perubahan

### POST /api/v1/identity/change-requests
**Request (contoh `CREATE_IDENTITY`):**
```json
{
  "request_type": "CREATE_IDENTITY",
  "reason": "Karyawan baru divisi treasury",
  "payload": {
    "principal_type": "CORPORATE_USER",
    "username": "budi.santoso",
    "full_name": "Budi Santoso",
    "position": "Treasury Staff",
    "email": "budi.santoso@acme.co.id",
    "phone": "+6281234567890"
  }
}
```
**Request (contoh `DEACTIVATE_IDENTITY`):** `{ "request_type": "DEACTIVATE_IDENTITY", "target_identity_id": "…", "reason": "Resign per 2026-12-31" }`
**Response 200:** `data` berisi `request_id`, `status` (`PENDING`), `expires_at`.
**Response 200 (galat):** `ERR-CR-007`, `ERR-CR-008`, `ERR-CR-012`, `ERR-IDN-002..007`, `ERR-REQUEST-*`.

### GET /api/v1/identity/change-requests
Daftar permintaan di korporasi pemanggil. Query: `status`, `request_type`, `mine` (yang saya ajukan), `signable` (yang boleh saya tanda tangani: bukan milik saya dan bukan tentang saya).

### GET /api/v1/identity/change-requests/{request_id}
Detail permintaan beserta `payload_before`, `payload_after`, `payload_digest`, maker, signer, alasan, dan penanda bank-assisted.

### POST /api/v1/identity/change-requests/{request_id}/sign
**Request:** `{ "payload_digest": "sha256:9f2c…" }` — digest dari detail permintaan yang ditampilkan kepada signer (§16.6); tidak cocok → `ERR-CR-005`.
**Response 200:** `data` berisi `request_id`, `status` (`SIGNED`), dan `identity_id` (untuk pembuatan identitas atau API client), serta `client_id` untuk API client.
**Response 200 (galat):** `ERR-CR-002..009`, `ERR-IDN-002..007`.

### POST /api/v1/identity/change-requests/{request_id}/reject
**Request:** `{ "reason": "Data jabatan salah" }`
**Response 200:** `data` berisi `request_id`, `status` (`REJECTED`).

### POST /api/v1/identity/change-requests/{request_id}/cancel
**Response 200:** `data` berisi `request_id`, `status` (`CANCELLED`). Bukan maker pengaju → `ERR-CR-007`.

Endpoint `GET` daftar/detail permintaan, `sign`, dan `reject` juga dapat diakses dari Mobile Approval melalui API Gateway publik.

## 11.3 API Profil Sendiri dan Verifikasi Kontak

### GET /api/v1/identity/me
Profil pemanggil: nama, jabatan, tipe principal, korporasi, kontak beserta status verifikasi, dan apakah ada perubahan kontak yang menunggu verifikasi.

### POST /api/v1/identity/me/contacts/verify
**Request:** `{ "contact_type": "PHONE", "code": "482913" }`
**Response 200:** `data` berisi `contact_type`, `status` (`VERIFIED`).
**Response 200 (galat):** `ERR-CONTACT-001`, `ERR-CONTACT-002`, `ERR-CONTACT-004`.

### POST /api/v1/identity/me/contacts/resend
**Request:** `{ "contact_type": "PHONE" }`
**Response 200:** `data` `{}`. Melebihi batas → `ERR-CONTACT-003` dengan `retry_after` di `data`.

## 11.4 API Bank Administrator

Hanya dapat dijangkau dari Bank Administration Portal BFF melalui API Gateway internal; token wajib ber-`aud` Bank Administration Portal.

- **Izin:** seluruh endpoint `GET` memerlukan `identity.admin.read`; pengajuan dan pembatalan `identity.request.submit`; tanda tangan dan penolakan `identity.request.sign`. Tanpa izin → `ERR-CR-007`; Authority tidak tersedia → `ERR-CR-008`.
- **Daftar** mengembalikan `items`, `page`, `page_size` (maks. 100), dan `total`.

### GET /api/v1/identity/admin/users/{identity_id}
Detail satu identitas di realm bank atau korporasi mana pun. Isinya sama dengan detail di §11.1, ditambah `realm`, `corporate_id` (kosong untuk realm bank), `version`, dan `open_request_id` (kosong bila tidak ada permintaan `PENDING`). Kontak dan nomor identitas tersamar. Tidak ditemukan → `ERR-IDN-001`.

### POST /api/v1/identity/admin/users/{identity_id}/national-id/reveal
Sama seperti §11.1 untuk identitas mana pun. Memerlukan izin `identity.pii.reveal`; tercatat sebagai `SensitiveDataViewed`.

### GET /api/v1/identity/admin/corporates/{corporate_id}/api-clients
### GET /api/v1/identity/admin/corporates/{corporate_id}/api-clients/{identity_id}
Daftar dan detail API client satu korporasi, dengan isi yang sama seperti §11.1. API client milik korporasi lain → `ERR-IDN-001`.

### GET /api/v1/identity/admin/corporates/{corporate_id}/users
### GET /api/v1/identity/admin/corporates/{corporate_id}/change-requests
Sama seperti §11.1 dan §11.2 untuk korporasi tertentu.

### GET /api/v1/identity/admin/bank-users
Daftar BANK_ADMINISTRATOR.

### GET /api/v1/identity/admin/change-requests
Daftar permintaan lintas korporasi dan realm bank, diurutkan dari `expires_at` terdekat. Query: `realm` (`BANK`, `CORPORATE`), `corporate_id`, `status`, `request_type`, `mine`, `signable`, `page`, `page_size`. `signable` hanya memuat permintaan `PENDING` yang dibuat Bank Administrator lain dan bukan tentang pemanggil.

**Response 200 (`data`):**
```json
{
  "items": [
    {
      "request_id": "b2f6c1d4-7e35-4a09-9c81-0d4e5f6a7b08",
      "request_type": "CHANGE_CONTACT",
      "realm": "CORPORATE",
      "corporate_id": "0c7a4e18-9b3d-4a52-8c16-2f5d7e9a1b30",
      "target_identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
      "status": "PENDING",
      "bank_assisted": "true",
      "maker_identity_id": "5b1e0c1a-0021-4c1e-9a10-000000000021",
      "submitted_at": "2027-01-02T02:00:00Z",
      "expires_at": "2027-01-09T02:00:00Z"
    }
  ],
  "page": "1",
  "page_size": "20",
  "total": "1"
}
```

### GET /api/v1/identity/admin/change-requests/{request_id}
Sama seperti detail di §11.2, ditambah `realm`, `corporate_id`, `bank_assisted`, dan `request_letter_ref`. Selama permintaan `PENDING`, email dan ponsel yang diajukan ditampilkan lengkap agar signer dapat mencocokkannya dengan surat; setelah diputuskan, keduanya tersamar. Nomor identitas selalu tersamar. Tidak ditemukan → `ERR-CR-001`.

### POST /api/v1/identity/admin/change-requests
Sama seperti §11.2, ditambah:
- `corporate_id` wajib untuk target korporasi;
- `bank_assisted` (`"true"`) dan `request_letter_ref` wajib untuk perubahan atas identitas korporasi.

### POST /api/v1/identity/admin/change-requests/{request_id}/sign | /reject | /cancel
Sama seperti §11.2, tetapi hanya untuk permintaan yang dibuat Bank Administrator. Permintaan yang dibuat admin korporasi → `ERR-CR-007`.

## 11.5 Kontrak gRPC Internal (`probopass.identity.v1.InternalIdentityService`)

| RPC | Pemanggil | Request | Response |
|---|---|---|---|
| `ResolveIdentity` | Authentication | `realm`, `company_code`, `username` | `identity_id`, `principal_type`, `corporate_id`, `effective_status`; atau galat `NOT_FOUND` |
| `ResolveClient` | Authentication | `client_id` | `identity_id`, `corporate_id`, `effective_status`, `ip_allowlist`; atau `NOT_FOUND` |
| `GetContactPoints` | Notification, Authentication | `identity_id`, `purpose` | daftar `contact_type`, `value`, `status` |
| `SendPhoneVerification` | Authentication | `identity_id` | `masked_phone`; atau `ERR-CONTACT-003` dengan `retry_after` |
| `VerifyPhone` | Authentication | `identity_id`, `code` | `status` (`VERIFIED`); atau `ERR-CONTACT-001`, `ERR-CONTACT-002`, `ERR-CONTACT-004` |
| `SuspendIdentity` | Fraud/Risk | `identity_id`, `case_ref`, `note` | `identity_id`, `status`, `status_reason` |
| `ValidateInitialAdmins` | Corporate | `company_code`, `admins[]` (`ref`, username, profil, email, ponsel) | `violations[]` (`ref`, `field`, `reason`) |
| `CreateInitialAdmins` | Corporate | `onboarding_id`, `corporate_id`, `admins[]`, `reference_document`, `maker_identity_id`, `signer_identity_id` | `ref` → `identity_id`; atau `violations[]`, `CORPORATE_NOT_PROJECTED` (dapat dicoba ulang), `ERR-IDN-007`, `ERR-IDN-008` |
| `ValidateIdentities` | Workflow, Authentication | `identity_ids[]` | per identitas: `principal_type`, `corporate_id`, `effective_status`; atau `NOT_FOUND` |

---

# 12. Desain Basis Data

## 12.1 Prinsip Desain

- Mengikuti §12.1 PRD Autentikasi: 3NF, UUID sebagai primary key, foreign key untuk integritas.
- Data pribadi dienkripsi di aplikasi (Vault Transit, kolom `*_enc`); kolom pencarian memakai HMAC (`*_hmac`), bukan nilai polos.
- Tidak ada hard delete pada identitas dan permintaan; data pribadi dihapus lewat anonimisasi (FR-RET-001).
- Optimistic locking lewat kolom `version` pada `identities`.

## 12.2 Definisi Tabel

### corporate_projection

```sql
CREATE TABLE corporate_projection (
    corporate_id        UUID PRIMARY KEY,
    company_code        VARCHAR(32) NOT NULL UNIQUE,   -- dinormalisasi (uppercase, trim)
    status              VARCHAR(16) NOT NULL,          -- ACTIVE / SUSPENDED / CLOSED
    required_signers    INT NOT NULL DEFAULT 1,        -- Fase 1 selalu 1 (FR-CR-007)
    dormancy_days       INT NOT NULL DEFAULT 90,
    onboarded_at        TIMESTAMPTZ,                   -- diisi saat CreateInitialAdmins berhasil
    source_version      BIGINT NOT NULL,               -- versi event Corporate terakhir yang diterapkan
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### identities

```sql
CREATE TABLE identities (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    principal_type      VARCHAR(32) NOT NULL,          -- BANK_ADMINISTRATOR / CORPORATE_ADMIN / CORPORATE_USER / API_CLIENT
    realm               VARCHAR(16) NOT NULL,          -- BANK / CORPORATE
    corporate_id        UUID REFERENCES corporate_projection(corporate_id),
    username            VARCHAR(64),                   -- dinormalisasi; NULL untuk API client dan setelah anonimisasi
    status              VARCHAR(16) NOT NULL DEFAULT 'ACTIVE',
    status_reason       VARCHAR(16),                   -- ADMIN / FRAUD / DORMANT; hanya saat SUSPENDED
    status_changed_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version             BIGINT NOT NULL DEFAULT 1,
    last_login_at       TIMESTAMPTZ,
    created_by_request  UUID,                          -- NULL untuk break-glass dan admin korporasi awal
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deactivated_at      TIMESTAMPTZ,
    anonymized_at       TIMESTAMPTZ,
    CHECK ((realm = 'BANK') = (corporate_id IS NULL)),
    CHECK ((status = 'SUSPENDED') = (status_reason IS NOT NULL))
);
CREATE UNIQUE INDEX uq_identities_corp_username ON identities(corporate_id, username) WHERE realm = 'CORPORATE' AND username IS NOT NULL;
CREATE UNIQUE INDEX uq_identities_bank_username ON identities(username) WHERE realm = 'BANK' AND username IS NOT NULL;
CREATE INDEX idx_identities_corp_status ON identities(corporate_id, principal_type, status);
CREATE INDEX idx_identities_dormancy ON identities(last_login_at) WHERE status = 'ACTIVE' AND principal_type <> 'API_CLIENT';
CREATE INDEX idx_identities_retention ON identities(deactivated_at) WHERE status = 'DEACTIVATED';
```

### identity_status_history

```sql
CREATE TABLE identity_status_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id     UUID NOT NULL REFERENCES identities(id),
    from_status     VARCHAR(16),
    to_status       VARCHAR(16) NOT NULL,
    reason          VARCHAR(16),
    source          VARCHAR(32) NOT NULL,              -- CHANGE_REQUEST / FRAUD / DORMANCY / CORPORATE_EVENT / BREAK_GLASS / ONBOARDING
    source_ref      VARCHAR(128),                      -- request_id, case_ref, onboarding_id, atau event_id
    changed_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_status_history_identity ON identity_status_history(identity_id, changed_at DESC);
```

### identity_profiles

```sql
CREATE TABLE identity_profiles (
    identity_id         UUID PRIMARY KEY REFERENCES identities(id),
    full_name_enc       BYTEA,                         -- NULL setelah anonimisasi
    position_enc        BYTEA,
    national_id_type    VARCHAR(16),                   -- NIK / PASSPORT; opsional
    national_id_enc     BYTEA,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### contact_points

```sql
CREATE TABLE contact_points (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id     UUID NOT NULL REFERENCES identities(id),
    contact_type    VARCHAR(8) NOT NULL,               -- EMAIL / PHONE
    value_enc       BYTEA,                             -- NULL setelah anonimisasi
    value_hmac      BYTEA NOT NULL,                    -- blind index nilai ternormalisasi
    status          VARCHAR(16) NOT NULL,              -- UNVERIFIED / VERIFIED / SUPERSEDED / EXPIRED / RELEASED
    verified_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- Keunikan global (BR-IDN-009): satu nilai hanya boleh dipegang satu kontak yang masih berlaku
CREATE UNIQUE INDEX uq_contact_active_value ON contact_points(contact_type, value_hmac) WHERE status IN ('UNVERIFIED', 'VERIFIED');
CREATE INDEX idx_contact_identity ON contact_points(identity_id, contact_type, status);
```

Selama perubahan kontak tertunda, satu identitas memiliki dua kontak berlaku untuk tipe yang sama (lama `VERIFIED`, baru `UNVERIFIED`); keduanya memiliki nilai berbeda, sehingga tidak bertentangan dengan indeks unik.

### contact_verifications

```sql
CREATE TABLE contact_verifications (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_point_id UUID NOT NULL REFERENCES contact_points(id),
    code_hash        VARCHAR(255) NOT NULL,
    code_expires_at  TIMESTAMPTZ NOT NULL,             -- 30 menit sejak kirim
    attempt_count    INT NOT NULL DEFAULT 0,           -- maks. 5 per kode
    send_count       INT NOT NULL DEFAULT 1,           -- maks. 5 per perubahan
    last_sent_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    change_expires_at TIMESTAMPTZ NOT NULL,            -- 7 hari sejak permintaan ditandatangani
    verified_at      TIMESTAMPTZ
);
CREATE UNIQUE INDEX uq_verification_contact ON contact_verifications(contact_point_id);
```

### api_clients

```sql
CREATE TABLE api_clients (
    identity_id                   UUID PRIMARY KEY REFERENCES identities(id),
    client_id                     VARCHAR(32) NOT NULL UNIQUE,
    name                          VARCHAR(128) NOT NULL,
    description                   TEXT,
    technical_contact_identity_id UUID REFERENCES identities(id),
    technical_contact_missing     BOOLEAN NOT NULL DEFAULT FALSE,
    ip_allowlist                  CIDR[] NOT NULL DEFAULT '{}',
    updated_at                    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Keunikan nama per korporasi ditegakkan di aplikasi saat penandatanganan (di bawah row lock proyeksi korporasi).

### change_requests

```sql
CREATE TABLE change_requests (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_type        VARCHAR(32) NOT NULL,
    realm               VARCHAR(16) NOT NULL,
    corporate_id        UUID REFERENCES corporate_projection(corporate_id),
    target_identity_id  UUID REFERENCES identities(id),   -- NULL untuk pembuatan
    lock_key            VARCHAR(160) NOT NULL,             -- identity_id atau realm+username yang diusulkan
    target_version      BIGINT,
    payload_before_enc  BYTEA,
    payload_after_enc   BYTEA NOT NULL,
    payload_summary     JSONB NOT NULL,                    -- field yang berubah tanpa nilai data pribadi, untuk daftar dan audit
    reason              TEXT NOT NULL,
    maker_identity_id   UUID NOT NULL REFERENCES identities(id),
    maker_channel       VARCHAR(16) NOT NULL,              -- CORPORATE_PORTAL / BANK_PORTAL
    signer_identity_id  UUID REFERENCES identities(id),
    signer_channel      VARCHAR(16),                       -- CORPORATE_PORTAL / BANK_PORTAL / MOBILE
    status              VARCHAR(16) NOT NULL DEFAULT 'PENDING',
    decision_reason     TEXT,
    bank_assisted       BOOLEAN NOT NULL DEFAULT FALSE,
    request_letter_ref  VARCHAR(128),
    submitted_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at          TIMESTAMPTZ NOT NULL,
    decided_at          TIMESTAMPTZ,
    CHECK (NOT bank_assisted OR request_letter_ref IS NOT NULL)
);
-- Pending Request Lock (BR-IDN-003)
CREATE UNIQUE INDEX uq_change_requests_pending_lock ON change_requests(lock_key) WHERE status = 'PENDING';
CREATE INDEX idx_change_requests_corp_status ON change_requests(corporate_id, status, submitted_at DESC);
CREATE INDEX idx_change_requests_expiry ON change_requests(expires_at) WHERE status = 'PENDING';
CREATE INDEX idx_change_requests_status_expiry ON change_requests(status, expires_at, id);   -- daftar lintas korporasi (§11.4)
```

### corporate_onboardings

```sql
CREATE TABLE corporate_onboardings (
    onboarding_id       UUID PRIMARY KEY,                  -- kunci idempotensi dari Corporate
    corporate_id        UUID NOT NULL UNIQUE REFERENCES corporate_projection(corporate_id),
    result              JSONB NOT NULL,                    -- ref → identity_id
    reference_document  VARCHAR(128) NOT NULL,
    maker_identity_id   UUID NOT NULL REFERENCES identities(id),
    signer_identity_id  UUID NOT NULL REFERENCES identities(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (maker_identity_id <> signer_identity_id)
);
```

Baris hanya ditulis bila seluruh admin berhasil dibuat, dalam transaksi yang sama.

### username_tombstones

```sql
CREATE TABLE username_tombstones (
    realm_key       VARCHAR(64) NOT NULL,              -- 'BANK' atau corporate_id
    username_hmac   BYTEA NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (realm_key, username_hmac)
);
```

### outbox dan processed_events
Mengikuti §9.1 Konvensi Platform (`outbox`) dan tabel inbox `kingler` (`processed_events`).

## 12.3 Ringkasan Entity-Relationship

```
corporate_projection (1) ──── (N) identities
identities (1) ─────────────── (1) identity_profiles
identities (1) ─────────────── (N) contact_points
contact_points (1) ─────────── (0..1) contact_verifications
identities (1) ─────────────── (0..1) api_clients
identities (1) ─────────────── (N) identity_status_history
identities (1) ─────────────── (N) change_requests (sebagai target, maker, atau signer)
corporate_projection (1) ──── (N) change_requests
```

---

# 13. Domain Event

Envelope mengikuti §9.5 Konvensi Platform, dengan `event_type` berprefiks `identity.` dan `source_service` `identity-module`. Payload tidak pernah memuat nilai data pribadi lengkap: email dan ponsel ditulis tersamar (`b***@acme.co.id`, `+62812****7890`), nomor identitas tidak pernah dimuat.

## 13.1 ChangeRequestSubmitted
**Makna Bisnis:** Maker mengusulkan perubahan identitas; perubahan belum berlaku.
**Produsen:** ChangeRequest
**Konsumen:** Notification (pemberitahuan ke calon signer), Audit

```json
{
  "request_id": "cr_01JF…",
  "request_type": "CREATE_IDENTITY",
  "realm": "CORPORATE",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "target_identity_id": null,
  "maker_identity_id": "identity_01H9…",
  "bank_assisted": false,
  "changed_fields": ["username", "full_name", "position", "email", "phone"],
  "expires_at": "2026-12-28T09:00:00Z",
  "occurred_at": "2026-12-21T09:00:00Z"
}
```

## 13.2 ChangeRequestSigned / ChangeRequestRejected / ChangeRequestCancelled / ChangeRequestExpired / ChangeRequestStale
**Makna Bisnis:** Keputusan atas permintaan. Hanya `ChangeRequestSigned` yang diikuti perubahan identitas (event identitas di bawah dipancarkan dalam transaksi yang sama).
**Produsen:** ChangeRequest
**Konsumen:** Notification (pemberitahuan ke maker), Audit

```json
{
  "request_id": "cr_01JF…",
  "request_type": "DEACTIVATE_IDENTITY",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "target_identity_id": "identity_01H9…",
  "maker_identity_id": "identity_01H7…",
  "signer_identity_id": "identity_01H8…",
  "decision_reason": null,
  "bank_assisted": false,
  "request_letter_ref": null,
  "occurred_at": "2026-12-21T10:00:00Z"
}
```

## 13.3 IdentityCreated
**Makna Bisnis:** Principal baru ada di platform.
**Produsen:** Identity
**Konsumen:** Authentication (pembangkitan kata sandi awal atau `client_secret`), Authority (penugasan peran), Audit

```json
{
  "identity_id": "identity_01H9…",
  "principal_type": "CORPORATE_USER",
  "realm": "CORPORATE",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "username": "budi.santoso",
  "client_id": null,
  "request_id": "cr_01JF…",
  "maker_identity_id": "identity_01H7…",
  "signer_identity_id": "identity_01H8…",
  "occurred_at": "2026-12-21T10:00:00Z"
}
```

## 13.4 IdentityProfileUpdated
**Makna Bisnis:** Data profil berubah.
**Produsen:** Identity
**Konsumen:** Audit
Payload: `identity_id`, `changed_fields`, `request_id`, maker, signer.

## 13.5 ContactChangeRequested / ContactVerified / ContactChangeExpired
**Makna Bisnis:** Siklus perubahan kontak. `ContactVerified` berarti kanal OTP berubah.
**Produsen:** Identity
**Konsumen:** Notification (pemberitahuan ke kontak lama), Authentication (`ContactVerified`: invalidasi cache kontak), Fraud/Risk (sinyal risiko), Audit

```json
{
  "identity_id": "identity_01H9…",
  "contact_type": "PHONE",
  "masked_new_value": "+62812****7890",
  "masked_old_value": "+62813****1122",
  "request_id": "cr_01JF…",
  "occurred_at": "2026-12-21T10:05:00Z"
}
```

## 13.6 IdentitySuspended
**Makna Bisnis:** Identitas sementara tidak boleh diautentikasi.
**Produsen:** Identity
**Konsumen:** Authentication (force logout, pencabutan refresh token, invalidasi cache), Authority, Notification, Audit

```json
{
  "identity_id": "identity_01H9…",
  "principal_type": "CORPORATE_USER",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "reason": "FRAUD",
  "source": "FRAUD",
  "source_ref": "case_7781",
  "occurred_at": "2026-12-21T11:00:00Z"
}
```

## 13.7 IdentityReactivated
**Makna Bisnis:** Identitas kembali boleh diautentikasi.
**Produsen:** Identity
**Konsumen:** Authentication (invalidasi cache), Notification, Audit
Payload: `identity_id`, `previous_reason`, `request_id`, maker, signer, `bank_assisted`.

## 13.8 IdentityDeactivated
**Makna Bisnis:** Identitas berakhir secara permanen.
**Produsen:** Identity
**Konsumen:** Authentication (pencabutan sesi, token, kredensial, faktor MFA), Authority (pembersihan peran), Audit
Payload: `identity_id`, `principal_type`, `corporate_id`, `source` (`CHANGE_REQUEST`/`CORPORATE_EVENT`), `source_ref`.

## 13.9 IdentityAnonymized
**Makna Bisnis:** Data pribadi identitas telah dihapus setelah masa retensi.
**Produsen:** Identity
**Konsumen:** Authority, Audit, konteks lain yang menyimpan salinan tampilan nama
Payload: `identity_id`, `occurred_at`.

## 13.10 CorporateIdentitiesSuspended / CorporateIdentitiesReactivated
**Makna Bisnis:** Status efektif seluruh identitas satu korporasi berubah karena status korporasi.
**Produsen:** CorporateAdministration
**Konsumen:** Authentication (force logout massal, invalidasi cache per korporasi), Audit
Payload: `corporate_id`, `corporate_event_id`. Key Kafka: `corporate_id`.

## 13.11 AdminDeficitDetected
**Makna Bisnis:** Realm memiliki kurang dari dua admin aktif.
**Produsen:** CorporateAdministration
**Konsumen:** Notification (operasional bank), Audit
Payload: `realm`, `corporate_id`, `active_admin_count`, `cause`.

## 13.12 DormancyWarning
**Makna Bisnis:** Identitas akan disuspensi karena dormansi dalam 14 hari.
**Produsen:** Identity
**Konsumen:** Notification
Payload: `identity_id`, `dormant_at`.

## 13.13 ApiClientOwnerMissing
**Makna Bisnis:** Penanggung jawab teknis API client tidak lagi aktif.
**Produsen:** Identity
**Konsumen:** Notification (admin korporasi), Audit
Payload: `identity_id` (API client), `client_id`, `corporate_id`, `former_contact_identity_id`.

## 13.14 SensitiveDataViewed
**Makna Bisnis:** Nomor identitas lengkap ditampilkan kepada seorang admin.
**Produsen:** Identity
**Konsumen:** Audit
Payload: `viewer_identity_id`, `subject_identity_id`, `field`, `channel`.

## 13.15 BreakGlassBootstrapExecuted
**Makna Bisnis:** Bank Administrator dibuat di luar maker-signer lewat prosedur darurat.
**Produsen:** Identity (perintah administratif)
**Konsumen:** Audit, Notification (tim keamanan)
Payload: `created_identity_ids`, `approval_refs`, `operator`, `host`.

## 13.16 Event yang Dikonsumsi Identity

| Event | Produsen | Tindakan Identity |
|---|---|---|
| `auth.LoginSucceeded` | Authentication | Perbarui `last_login_at`; login pertama → email `VERIFIED` |
| `corporate.CorporateRegistered` / `CorporateUpdated` | Corporate | Upsert proyeksi korporasi |
| `corporate.CorporateSuspended` / `CorporateReactivated` | Corporate | Perbarui status proyeksi; pancarkan §13.10 |
| `corporate.CorporateClosed` | Corporate | Nonaktifkan seluruh identitas korporasi (FR-LIFE-004) |

---

# 14. State Machine

## 14.1 Siklus Hidup Identitas

```mermaid
stateDiagram-v2
    [*] --> Active : CREATE_IDENTITY / CREATE_API_CLIENT ditandatangani, CreateInitialAdmins, atau break-glass

    Active --> Suspended : SUSPEND_IDENTITY ditandatangani (ADMIN)
    Active --> Suspended : Perintah Fraud (FRAUD)
    Active --> Suspended : Melewati periode dormansi (DORMANT)
    Suspended --> Suspended : Perintah Fraud menimpa alasan lain (FRAUD)

    Suspended --> Active : REACTIVATE_IDENTITY ditandatangani (FRAUD hanya oleh bank)

    Active --> Deactivated : DEACTIVATE_IDENTITY ditandatangani / korporasi ditutup
    Suspended --> Deactivated : DEACTIVATE_IDENTITY ditandatangani / korporasi ditutup

    Deactivated --> Anonymized : Masa retensi berakhir
    Anonymized --> [*]
```

Status efektif tidak memiliki state sendiri: dihitung dari status di atas dan status korporasi (FR-IDN-006).

## 14.2 Siklus Hidup Permintaan Perubahan

```mermaid
stateDiagram-v2
    [*] --> Pending : Maker mengajukan

    Pending --> Signed : Signer menandatangani; invarian terpenuhi; versi target sama
    Pending --> Pending : Penandatanganan gagal karena invarian (mis. Minimum Admin Rule)
    Pending --> Rejected : Signer menolak (alasan wajib)
    Pending --> Cancelled : Maker membatalkan
    Pending --> Expired : 7 hari berlalu
    Pending --> Stale : Versi target berubah (terdeteksi saat tanda tangan) / target dinonaktifkan sistem

    Signed --> [*] : Perubahan diterapkan
    Rejected --> [*]
    Cancelled --> [*]
    Expired --> [*]
    Stale --> [*] : Maker dapat mengajukan ulang
```

## 14.3 Siklus Hidup Kontak

```mermaid
stateDiagram-v2
    [*] --> Unverified : Identitas dibuat / CHANGE_CONTACT ditandatangani

    Unverified --> Verified : Kode benar dalam sesi pemilik / login pertama (email)
    Unverified --> Expired : 7 hari tanpa verifikasi

    Verified --> Superseded : Kontak baru dengan tipe sama terverifikasi
    Verified --> Released : Identitas dinonaktifkan
    Unverified --> Released : Identitas dinonaktifkan

    Superseded --> [*]
    Expired --> [*]
    Released --> [*] : Nilai dapat dipakai identitas lain; dihapus saat anonimisasi
```

## 14.4 Proyeksi Status Korporasi

```mermaid
stateDiagram-v2
    [*] --> Active : CorporateRegistered
    Active --> Suspended : CorporateSuspended (status efektif identitas = SUSPENDED)
    Suspended --> Active : CorporateReactivated
    Active --> Closed : CorporateClosed (seluruh identitas dinonaktifkan)
    Suspended --> Closed : CorporateClosed
    Closed --> [*]
```

---

# 15. Sequence Diagram

## 15.1 Pembuatan Admin Korporasi Awal

```mermaid
sequenceDiagram
    participant CO as Corporate (worker onboarding)
    participant ID as Identity Service
    participant KB as Kafka
    participant AS as Auth Service
    participant NF as Notification

    Note over CO: Onboarding sudah ditandatangani di Corporate
    CO->>ID: CreateInitialAdmins(onboarding_id, corporate_id, admins[2+]) [gRPC]
    alt onboarding_id sudah pernah berhasil
        ID-->>CO: ref → identity_id yang tersimpan
    else Korporasi belum diproyeksikan
        ID-->>CO: CORPORATE_NOT_PROJECTED (coba lagi)
    else Ada pelanggaran
        ID-->>CO: violations[], tidak ada admin dibuat
    else Valid
        ID->>ID: Lock proyeksi korporasi, buat seluruh CORPORATE_ADMIN (satu transaksi), set onboarded_at
        ID->>KB: IdentityCreated × N (outbox)
        ID-->>CO: ref → identity_id
        KB->>AS: IdentityCreated
        AS->>AS: Bangkitkan kata sandi awal
        AS->>NF: SendSecureMessage (gRPC, kata sandi awal ke email)
        NF->>NF: Kirim email ke tiap admin
    end
```

Setelah itu Corporate memberi peran awal lewat Authority (PRD Corporate §15.3).

## 15.2 Menambah Pengguna Korporasi (Maker-Signer)

```mermaid
sequenceDiagram
    participant MK as Admin Maker
    participant SG as Admin Signer
    participant ID as Identity Service
    participant AZ as Authority
    participant KB as Kafka
    participant AS as Auth Service
    participant NF as Notification

    MK->>ID: POST /identity/change-requests (CREATE_IDENTITY)
    ID->>AZ: CheckPermission(maker, submit)
    AZ-->>ID: ALLOW
    ID->>ID: Validasi, cek kunci permintaan tertunda (realm+username)
    ID->>KB: ChangeRequestSubmitted
    ID-->>MK: 200 (PENDING)
    KB->>NF: Beri tahu calon signer

    SG->>ID: POST /identity/change-requests/{id}/sign [AAL2]
    ID->>AZ: CheckPermission(signer, sign) — tanpa cache
    AZ-->>ID: ALLOW
    alt signer = maker / signer = subjek / kedaluwarsa
        ID-->>SG: 200 (ERR-CR-002 / 003 / 006)
    else versi target berubah
        ID->>KB: ChangeRequestStale
        ID-->>SG: 200 (ERR-CR-005)
    else valid
        ID->>ID: Transaksi: cek ulang keunikan, buat identitas ACTIVE, kontak UNVERIFIED
        ID->>KB: ChangeRequestSigned + IdentityCreated
        ID-->>SG: 200 (SIGNED, identity_id)
        KB->>AS: IdentityCreated → kata sandi awal via Notification
    end
```

## 15.3 Resolusi Identitas saat Login

```mermaid
sequenceDiagram
    participant AS as Auth Service
    participant RD as Redis (cache Auth)
    participant ID as Identity Service
    participant DB as Identity DB

    AS->>RD: Cari IdentityRef (company_code, username)
    alt cache hit (TTL 5 menit)
        RD-->>AS: IdentityRef
    else cache miss
        AS->>ID: ResolveIdentity(CORPORATE, company_code, username) [gRPC]
        ID->>DB: Proyeksi korporasi by company_code + identitas by username
        alt tidak ada / korporasi CLOSED / ANONYMIZED
            ID-->>AS: NOT_FOUND
        else ada
            ID->>ID: effective_status = paling membatasi(identitas, korporasi)
            ID-->>AS: identity_id, principal_type, corporate_id, effective_status
            AS->>RD: Simpan (TTL 5 menit)
        end
    end
    Note over AS: Hanya effective_status = ACTIVE yang lanjut ke verifikasi kata sandi
```

## 15.4 Perubahan dan Verifikasi Kontak

```mermaid
sequenceDiagram
    participant MK as Admin Maker
    participant SG as Admin Signer
    participant U as Pengguna (Budi)
    participant ID as Identity Service
    participant NF as Notification
    participant AS as Auth Service
    participant KB as Kafka

    MK->>ID: CHANGE_CONTACT (ponsel baru)
    SG->>ID: sign [AAL2]
    ID->>ID: Kontak baru UNVERIFIED, kontak lama tetap VERIFIED
    ID->>NF: SendSecureMessage (kode 6 digit ke ponsel baru)
    ID->>KB: ContactChangeRequested
    KB->>NF: Pemberitahuan ke ponsel lama

    U->>AS: Login (MFA OTP ke ponsel lama)
    AS-->>U: Token AAL2
    U->>ID: POST /identity/me/contacts/verify (kode)
    alt kode benar & belum kedaluwarsa
        ID->>ID: Baru VERIFIED, lama SUPERSEDED
        ID->>KB: ContactVerified
        KB->>AS: Invalidasi cache kontak
        ID-->>U: 200 (VERIFIED)
    else salah
        ID-->>U: 200 (ERR-CONTACT-001), percobaan +1
    end
```

## 15.5 Login Pertama Pengguna Baru

```mermaid
sequenceDiagram
    participant U as Pengguna Baru
    participant AS as Auth Service
    participant ID as Identity Service
    participant NF as Notification
    participant KB as Kafka

    U->>AS: Login dengan kata sandi awal
    AS->>ID: ResolveIdentity
    ID-->>AS: ACTIVE
    AS-->>U: SETUP_REQUIRED, setup_token
    U->>AS: Ganti kata sandi
    U->>AS: Minta kode verifikasi ponsel
    AS->>ID: SendPhoneVerification
    ID->>NF: SendSecureMessage (kode ke ponsel)
    U->>AS: Kode verifikasi ponsel
    AS->>ID: VerifyPhone
    ID->>KB: ContactVerified
    ID-->>AS: VERIFIED
    U->>AS: Pendaftaran MFA (TOTP/SMS ke ponsel terverifikasi)
    U->>AS: Selesaikan penyiapan
    AS->>KB: LoginSucceeded
    KB->>ID: Login pertama → email VERIFIED, last_login_at diisi
```

## 15.6 Penonaktifan dan Force Logout

```mermaid
sequenceDiagram
    participant SG as Admin Signer
    participant ID as Identity Service
    participant KB as Kafka
    participant AS as Auth Service
    participant AZ as Authority

    SG->>ID: sign DEACTIVATE_IDENTITY [AAL2]
    ID->>ID: Cek Minimum Admin Rule (bila target admin)
    ID->>AZ: CheckAdminRemoval(target) (bila target admin)
    AZ-->>ID: Boleh, atau LAST_MAKER / LAST_SIGNER
    ID->>ID: Status DEACTIVATED, kontak RELEASED, permintaan PENDING lain → STALE
    ID->>KB: ChangeRequestSigned + IdentityDeactivated
    ID-->>SG: 200 (SIGNED)
    KB->>AS: IdentityDeactivated
    AS->>AS: Cabut sesi, refresh token, kredensial, faktor MFA, invalidasi cache
    KB->>AZ: IdentityDeactivated → bersihkan peran
```

## 15.7 Suspensi oleh Fraud

```mermaid
sequenceDiagram
    participant FR as Fraud/Risk
    participant ID as Identity Service
    participant KB as Kafka
    participant AS as Auth Service

    FR->>ID: SuspendIdentity(identity_id, case_ref) [gRPC]
    ID->>ID: Status SUSPENDED (FRAUD), version +1
    ID->>KB: IdentitySuspended
    ID-->>FR: SUSPENDED
    KB->>AS: Force logout + invalidasi cache
    Note over ID: Reaktivasi hanya lewat REACTIVATE_IDENTITY oleh Bank Administrator
```

## 15.8 Evaluasi Dormansi

```mermaid
sequenceDiagram
    participant SC as Scheduler (leader)
    participant ID as Identity Service
    participant KB as Kafka

    SC->>ID: Jalankan evaluasi harian
    ID->>ID: Cari identitas ACTIVE (bukan API client) dengan last_login_at < sekarang - (dormancy_days - 14)
    ID->>KB: DormancyWarning (untuk yang tepat 14 hari lagi)
    ID->>ID: Yang melewati dormancy_days → SUSPENDED (DORMANT), per batch
    ID->>KB: IdentitySuspended (per identitas)
    ID->>KB: AdminDeficitDetected (bila admin korporasi < 2)
```

## 15.9 Suspensi dan Penutupan Korporasi

```mermaid
sequenceDiagram
    participant CO as Corporate Context
    participant KB as Kafka
    participant ID as Identity Service
    participant AS as Auth Service

    CO->>KB: CorporateSuspended
    KB->>ID: Konsumsi (idempoten, cek source_version)
    ID->>ID: Proyeksi korporasi → SUSPENDED
    ID->>KB: CorporateIdentitiesSuspended (key corporate_id)
    KB->>AS: Force logout seluruh identitas korporasi, invalidasi cache

    CO->>KB: CorporateClosed
    KB->>ID: Konsumsi
    ID->>ID: Proyeksi → CLOSED, nonaktifkan seluruh identitas (per batch)
    ID->>KB: IdentityDeactivated × N
```

## 15.10 Break-Glass Bootstrap

```mermaid
sequenceDiagram
    participant OP as Operator (dual custody)
    participant ID as Identity Service (container)
    participant KB as Kafka
    participant AS as Auth Service
    participant SEC as Tim Keamanan

    OP->>ID: identity-service bootstrap-bank-admins --approval-ref … (2 admin)
    ID->>ID: Pastikan BANK_ADMINISTRATOR ACTIVE < 2
    ID->>ID: Buat 2 BANK_ADMINISTRATOR
    ID->>KB: IdentityCreated × 2 + BreakGlassBootstrapExecuted
    KB->>AS: Kata sandi awal via Notification
    KB->>SEC: Alert break-glass
```

---

# 16. Desain Keamanan

## 16.1 Model Ancaman

| Ancaman | Contoh | Kontrol Utama |
|---|---|---|
| Penyalahgunaan oleh satu admin | Admin membuat pengguna fiktif untuk melepas transaksi | Maker-signer wajib (BR-IDN-001), signer ≠ maker (BR-IDN-002) |
| Kolusi maker dan signer | Dua admin mengganti ponsel pengguna ke nomor penyerang | Verifikasi kontak baru hanya dalam sesi pemilik (BR-IDN-010); pemberitahuan ke kontak lama; sinyal ke Fraud |
| Pengambilalihan akun admin | Penyerang memegang kata sandi admin lalu menandatangani permintaan | Tanda tangan mensyaratkan AAL2 (BR-IDN-004); permintaan masih butuh admin kedua |
| Hak signer yang sudah dicabut masih dipakai | Admin yang dicabut haknya menandatangani dengan token lama | `CheckPermission` langsung tanpa cache (BR-IDN-004) |
| Signer menandatangani sesuatu yang berbeda dari yang ia lihat | Payload berubah antara ditampilkan dan ditandatangani | Payload imutabel; `payload_digest` wajib dikirim saat tanda tangan (§16.6) |
| Enumerasi identitas | Mencoba `company_code`/username untuk menemukan akun | `NOT_FOUND` seragam (FR-IDN-004); respons login diseragamkan Authentication |
| Enumerasi kontak lintas korporasi | Admin korporasi A mengecek apakah suatu email terdaftar di korporasi lain | Galat keunikan generik dan pembatasan laju (§16.5) |
| Kebocoran data pribadi | Dump basis data atau log | Enkripsi kolom, blind index HMAC, larangan data pribadi di log (§16.4) |
| Penyalahgunaan break-glass | Operator membuat Bank Administrator di luar prosedur | Hanya bila admin bank < 2, persetujuan dua pejabat, alert keamanan (§16.8) |
| Pemanggil internal palsu | Service lain memanggil `SuspendIdentity` atau `ResolveIdentity` | Risiko diterima: network internal Docker dipercaya dan tidak ada data nasabah asli (§5.1 Konvensi Platform). `SuspendIdentity` tetap dicatat di audit beserta `case_ref` |

## 16.2 Dual Control dan Segregation of Duties

- Setiap perubahan identitas oleh manusia memerlukan dua orang berbeda (BR-IDN-001, BR-IDN-002); tidak ada peran "super admin" korporasi yang dapat melewatinya.
- Signer tidak boleh menjadi subjek permintaan, sehingga admin tidak dapat menyetujui perubahan atas dirinya sendiri.
- CORPORATE_ADMIN tidak dapat bertransaksi (BR-IDN-006) dan kontaknya tidak dapat dipakai untuk identitas CORPORATE_USER (BR-IDN-009), sehingga pengelola pengguna dan pelaku transaksi selalu dapat dibedakan.
- Jalur tanpa maker-signer di Identity hanya tiga: suspensi Fraud (hanya mempersempit akses), break-glass (hanya bila realm bank tidak dapat berfungsi), dan admin korporasi awal (maker-signernya sudah dilakukan di Corporate).

## 16.3 Autentikasi Pemanggil dan Otorisasi

- **REST:** hanya dari API Gateway publik/internal (§5 Konvensi Platform). Identitas pemanggil dari header `X-Authenticated-User` (§6 Konvensi Platform): `identity_id`, `corporate_id`, `aud`, `aal`. Endpoint `/api/v1/identity/admin/*` hanya menerima token ber-`aud` Bank Administration Portal dan `principal_type` BANK_ADMINISTRATOR (diperiksa ulang lewat basis data Identity, bukan hanya dari token).
- **gRPC:** pemanggil per RPC (§10.5), sebagai aturan desain tanpa penegakan di jaringan. `SuspendIdentity` hanya dari Fraud/Risk; `ResolveIdentity`/`ResolveClient` hanya dari Authentication; `GetContactPoints` hanya dari Notification dan Authentication; `SendPhoneVerification`/`VerifyPhone` hanya dari Authentication; `ValidateInitialAdmins`/`CreateInitialAdmins` hanya dari Corporate; `ValidateIdentities` hanya dari Workflow dan Authentication.
- **Otorisasi aksi:** `CheckPermission` ke Authority untuk ajukan, tanda tangan, tolak, tampilkan nomor identitas, dan seluruh pembacaan di `/admin/*` (`identity.admin.read`). Fail secure bila Authority tidak tersedia.
- **Status pemanggil:** pemanggil yang identitasnya tidak lagi ACTIVE ditolak walau tokennya masih berlaku, karena Identity memeriksa status pemanggil di basis datanya sendiri pada setiap aksi tulis.

## 16.4 Pelindungan Data Pribadi

| Data | Klasifikasi | Penyimpanan | Tampilan |
|---|---|---|---|
| Nomor identitas (NIK/paspor) | Data pribadi spesifik/sensitif | Terenkripsi (Vault Transit) | Tersamar; nilai lengkap hanya lewat aksi `reveal` yang diaudit |
| Email, nomor ponsel | Data pribadi | Terenkripsi + HMAC blind index | Tersamar sebagian di daftar; lengkap di detail untuk admin korporasi yang sama. Untuk Bank Administrator: tersamar di detail identitas, lengkap hanya di detail permintaan yang masih `PENDING` |
| Nama lengkap, jabatan | Data pribadi | Terenkripsi | Ditampilkan kepada admin korporasi yang sama dan Bank Administrator |
| Username, `identity_id`, status | Data operasional | Polos | Ditampilkan |

- Kunci enkripsi dan kunci HMAC terpisah, keduanya dikelola Vault. Rotasi kunci enkripsi tahunan dengan re-wrap; rotasi kunci HMAC memerlukan pembangunan ulang blind index dan direncanakan sebagai operasi terkendali.
- Resolusi identitas tidak memerlukan dekripsi (username dan status tersimpan polos), sehingga gangguan Vault tidak memblokir login.
- Log aplikasi, trace, dan event tidak boleh memuat nilai data pribadi lengkap; middleware logging menyamarkan field yang dikenal (email, phone, national_id).
- Payload permintaan perubahan dienkripsi; `payload_summary` hanya memuat nama field yang berubah.
- Akses Bank Administrator ke data korporasi tercatat sebagai event audit.

## 16.5 Pencegahan Enumerasi

- Resolusi login: `NOT_FOUND` seragam untuk korporasi tidak dikenal, korporasi CLOSED, username tidak ada, dan identitas ANONYMIZED (FR-IDN-004).
- Keunikan username: galat `ERR-IDN-002` hanya mengungkap username di korporasi pemanggil sendiri, yang memang dapat dilihat admin tersebut.
- Keunikan email/ponsel lintas korporasi: `ERR-IDN-003`/`ERR-IDN-004` tidak menyebut korporasi pemegang dan tidak membedakan apakah pemegangnya di korporasi yang sama atau lain. Kegagalan keunikan dibatasi 10 per maker per jam; melewati batas memicu alert ke Fraud/Risk.

## 16.6 Integritas Permintaan Perubahan

- Payload permintaan imutabel setelah diajukan.
- Detail permintaan (`GET /change-requests/{id}`) mengembalikan `payload_digest` (SHA-256 atas payload kanonik). Saat tanda tangan, signer wajib mengirim `payload_digest` yang ia lihat; tidak cocok → `ERR-CR-005`. Ini mengikat tanda tangan pada isi yang benar-benar ditampilkan.
- Penerapan perubahan, perubahan status permintaan, dan penulisan event terjadi dalam satu transaksi basis data.

## 16.7 Kode Verifikasi dan Kanal Aman

- Kode verifikasi dibangkitkan dengan CSPRNG, disimpan sebagai hash, dan dikirim langsung ke Notification lewat gRPC `SendSecureMessage`, tidak lewat Kafka (BR-IDN-011).
- Kode hanya dapat dipakai oleh pemilik identitas dalam sesi terautentikasi; percobaan dan pengiriman ulang dibatasi (FR-CONTACT-003).
- Notification tidak menyimpan isi pesan aman di log maupun arsip pesan.

## 16.8 Kontrol Break-Glass

- Perintah hanya tersedia di image Identity dan dijalankan lewat `docker compose exec` oleh pemilik mesin.
- Prasyarat diperiksa di dalam perintah (admin bank ACTIVE < 2) dan tidak dapat dilewati dengan flag.
- Setiap eksekusi menghasilkan `BreakGlassBootstrapExecuted`, alert critical ke tim keamanan, dan wajib ditinjau dalam 1 hari kerja.

## 16.9 Pembatasan Laju

| Operasi | Batas | Kunci |
|---|---|---|
| Pengajuan permintaan | 60 per jam | maker |
| Kegagalan keunikan email/ponsel | 10 per jam | maker |
| Verifikasi kode kontak | 5 percobaan per kode | kontak |
| Kirim ulang kode | 5 per perubahan, jeda 60 detik | kontak |
| `reveal` nomor identitas | 20 per hari | admin |
| `ResolveIdentity` | Tanpa batas per pemanggil; dilindungi kapasitas dan rate limit login di Authentication | – |

Penghitung disimpan di Redis; bila Redis tidak tersedia, operasi verifikasi kontak dan `reveal` ditolak (fail secure), sedangkan pengajuan permintaan tetap berjalan.

## 16.10 Ringkasan Keputusan Keamanan

| Keputusan | Pilihan | Alasan | Trade-off |
|---|---|---|---|
| Dual control | Maker-signer di Identity untuk semua perubahan | Tidak ada perubahan identitas oleh satu orang | Perubahan butuh dua admin; korporasi kecil bergantung pada bantuan bank |
| Otorisasi signer | `CheckPermission` sinkron tanpa cache | Pencabutan hak berlaku seketika | Ketergantungan pada Authority untuk aksi maker-signer |
| Tingkat jaminan tanda tangan | AAL2 wajib | Kata sandi admin yang bocor tidak cukup untuk menandatangani | Step-up MFA menambah langkah |
| Perubahan kontak | Verifikasi oleh pemilik dalam sesi terautentikasi | Menutup skenario kolusi maker-signer | Pengguna yang kehilangan ponsel lama butuh bantuan bank |
| Data pribadi | Enkripsi kolom + blind index HMAC | Dump basis data tidak membuka data pribadi | Kompleksitas rotasi kunci HMAC |
| Kode dan kata sandi awal | Kanal gRPC langsung, bukan Kafka | Topik Kafka dibaca banyak konsumen dan diretensi lama | Pengiriman sinkron perlu retry di pemanggil |

---

# 17. Kebutuhan Non-Fungsional

## 17.1 Kinerja

| Metrik | Target |
|---|---|
| Latensi P99 `ResolveIdentity` / `ResolveClient` | < 20 ms |
| Latensi P95 `GetContactPoints` | < 30 ms |
| Latensi P95 kueri REST (daftar/detail) | < 300 ms |
| Latensi P95 pengajuan dan tanda tangan permintaan | < 500 ms (termasuk `CheckPermission`) |
| Throughput resolusi | 2.000 resolusi/detik berkelanjutan per instance |
| Penonaktifan → force logout | < 1 menit dari tanda tangan sampai sesi dicabut (p99) |

## 17.2 Skalabilitas

- Container stateless, sehingga dapat dijalankan lebih dari satu instance tanpa perubahan kode.
- Kafka dipartisi berdasarkan `identity_id` (atau `corporate_id` untuk event tingkat korporasi).
- Operasi massal (dormansi, penutupan korporasi, anonimisasi) dijalankan per batch 500 identitas agar tidak mengunci tabel dan tidak membanjiri Authentication.

## 17.3 Ketersediaan

| Komponen | SLA | Strategi |
|---|---|---|
| Identity Service (jalur resolusi) | 99,99% | Satu container, `restart: unless-stopped`, dan healthcheck |
| Identity Service (REST admin) | 99,9% | Sama; boleh terdegradasi saat dependensi tidak tersedia |
| PostgreSQL | 99,99% | Satu container dengan volume persisten |

**Mode terdegradasi:**

| Dependensi tidak tersedia | Dampak |
|---|---|
| Authority | Pengajuan/tanda tangan/tolak ditolak dengan `ERR-CR-008`; resolusi dan kueri tetap berjalan |
| Corporate | Rekonsiliasi harian tertunda; proyeksi lokal tetap dipakai |
| Vault | Resolusi tetap berjalan; tampilan profil dan perubahan yang menyentuh data terenkripsi gagal |
| Notification | Perubahan tetap diterapkan; kode verifikasi dapat dikirim ulang setelah pulih |
| Kafka | Event tertahan di outbox; force logout tertunda, dibatasi TTL cache Authentication (5 menit) |
| Redis | Verifikasi kontak dan `reveal` ditolak; aksi lain tidak terpengaruh |

## 17.4 NFR Keamanan

Mengikuti §17.4 PRD Autentikasi (TLS 1.3, cert-manager, pemindaian kerentanan mingguan, uji penetrasi tahunan, log audit tamper-evident), ditambah:

| Kebutuhan | Detail |
|---|---|
| Rotasi kunci enkripsi data pribadi | Tahunan, dengan re-wrap |
| Tinjauan break-glass | Setiap eksekusi ditinjau dalam 1 hari kerja |
| Uji kontrol maker-signer | Masuk lingkup uji penetrasi tahunan (bypass maker-signer, IDOR lintas korporasi) |

## 17.5 Kepatuhan

| Standar/Regulasi | Kebutuhan | Implementasi |
|---|---|---|
| UU No. 27/2022 (PDP) | Minimisasi data, keamanan, hak subjek data, retensi | FR-PROFILE-001, §16.4, FR-RET-001/002 |
| POJK No. 11/POJK.03/2022 (Penyelenggaraan TI Bank Umum) | Manajemen akses pengguna, jejak audit | Maker-signer, event audit, riwayat status |
| UU No. 8/1997 (Dokumen Perusahaan) | Retensi dokumen 10 tahun | Default masa retensi FR-RET-001 (dikonfirmasi Compliance) |
| PCI-DSS v4.0 Req 8.2.1 | ID unik per pengguna | `identity_id`, username tidak dipakai ulang |
| PCI-DSS v4.0 Req 8.2.4 | Penambahan/perubahan/penghapusan ID diotorisasi | Maker-signer dengan jejak lengkap |
| PCI-DSS v4.0 Req 8.2.6 | Akun tidak aktif dinonaktifkan dalam 90 hari | Dormansi default 90 hari (FR-DORM-001) |
| ISO/IEC 27001:2022 A.5.16, A.5.18 | Manajemen identitas dan hak akses | Siklus hidup identitas, Authority terpisah |

## 17.6 Observabilitas

**Metrik:**
- Jumlah permintaan per tipe dan status; umur permintaan `PENDING`
- Rasio penolakan dan permintaan usang
- Latensi dan hasil `ResolveIdentity` (ditemukan / NOT_FOUND / tidak aktif)
- Latensi dan ketersediaan `CheckPermission`
- Jumlah verifikasi kontak gagal dan kedaluwarsa
- Jumlah suspensi per alasan; jumlah korporasi dengan admin < 2
- `outbox.oldest_unsent_age`, lag konsumer `LoginSucceeded` dan event Corporate

**Ambang Peringatan:**

| Peringatan | Ambang | Tingkat Keparahan |
|---|---|---|
| P99 `ResolveIdentity` | > 50 ms selama 5 menit | Critical |
| Error rate `ResolveIdentity` | > 0,5% dalam 1 menit | Critical |
| `CheckPermission` gagal | > 5% dalam 5 menit | Warning |
| Umur outbox tertua | > 60 detik | Critical |
| Lag konsumer `LoginSucceeded` | > 1 jam | Warning (dan menahan evaluasi dormansi, R-009) |
| Break-glass dieksekusi | Setiap kejadian | Critical |
| Suspensi dormansi dalam satu run | > 2% identitas aktif | Critical (run dihentikan, R-009) |
| `AdminDeficitDetected` | Setiap kejadian | Warning |

## 17.7 Pemulihan Bencana dan Pencadangan

Mengikuti §17.7 dan §17.8 PRD Autentikasi. Cadangan PostgreSQL Identity terenkripsi dengan kunci di Vault; pemulihan cadangan tidak membuka data pribadi tanpa akses ke kunci Vault Transit. Anonimisasi yang sudah dijalankan tetap berlaku setelah pemulihan: job anonimisasi dijalankan ulang segera setelah restore untuk identitas yang melewati masa retensi.

---

# 18. Risiko

## R-001: Kolusi Maker dan Signer

**Risiko:** Dua admin korporasi bersekongkol membuat pengguna fiktif atau mengubah data pengguna.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** Perubahan kontak tetap butuh pemiliknya (BR-IDN-010); pemberitahuan ke kontak lama; event ke Fraud/Risk; pengguna baru tetap butuh peran dari Authority yang memiliki kontrolnya sendiri; tinjauan akses berkala (F-004).

## R-002: Pengambilalihan Akun Admin Korporasi

**Risiko:** Penyerang menguasai akun admin dan mengajukan atau menandatangani permintaan.
**Kemungkinan:** Sedang | **Dampak:** Tinggi
**Mitigasi:** AAL2 untuk tanda tangan; permintaan tetap memerlukan admin kedua; seluruh admin korporasi menerima pemberitahuan permintaan; Fraud dapat menyuspensi seketika.

## R-003: Enumerasi Kontak Lintas Korporasi

**Risiko:** Admin korporasi memakai galat keunikan untuk mengetahui apakah suatu email/ponsel terdaftar di platform.
**Kemungkinan:** Sedang | **Dampak:** Sedang
**Mitigasi:** Galat generik tanpa menyebut korporasi; batas 10 kegagalan per maker per jam; alert ke Fraud/Risk (§16.5).

## R-004: Ketidaktersediaan Identity Memblokir Login

**Risiko:** Gangguan Identity membuat Authentication tidak dapat me-resolve identitas.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** Cache 5 menit di Authentication (R-003 PRD Autentikasi); jalur resolusi tanpa dependensi ke Vault, Authority, maupun konteks lain; SLA 99,99%.

## R-005: Ketidaktersediaan Authority Menghentikan Maker-Signer

**Risiko:** Admin tidak dapat mengajukan atau menandatangani saat Authority terganggu, termasuk menonaktifkan pengguna yang keluar.
**Kemungkinan:** Rendah | **Dampak:** Sedang
**Mitigasi:** Galat dapat dicoba ulang; alert; untuk kebutuhan mendesak, Fraud/Risk dapat menyuspensi identitas tanpa melewati Authority.

## R-006: Kebocoran Basis Data

**Risiko:** Dump basis data Identity bocor.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** Data pribadi terenkripsi dengan kunci di Vault; blind index memakai HMAC berkunci sehingga tidak dapat dibalik dengan kamus email/ponsel tanpa kunci.

## R-007: Korporasi Kehilangan Seluruh Admin

**Risiko:** Admin korporasi keluar atau disuspensi sehingga maker-signer tidak dapat berjalan.
**Kemungkinan:** Sedang | **Dampak:** Sedang
**Mitigasi:** Minimum Admin Rule; `AdminDeficitDetected` ke operasional bank; bank-assisted dengan surat resmi.

## R-008: Event Terlambat Menunda Force Logout

**Risiko:** Gangguan Kafka atau outbox membuat pengguna yang dinonaktifkan tetap memiliki sesi.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** Outbox at-least-once dengan alert umur outbox > 60 detik; batas atas tertunda adalah TTL cache Authentication (5 menit) untuk login baru, dan masa berlaku access token (15 menit) untuk sesi yang sedang berjalan.

## R-009: Suspensi Dormansi Massal yang Keliru

**Risiko:** Konsumer `LoginSucceeded` tertinggal atau mati, sehingga `last_login_at` basi dan evaluasi dormansi menyuspensi banyak pengguna aktif.
**Kemungkinan:** Sedang | **Dampak:** Tinggi
**Mitigasi:** Evaluasi tidak dijalankan bila lag konsumer > 1 jam; run berhenti bila suspensi melebihi 2% identitas aktif; suspensi dormansi dapat dibatalkan massal oleh Bank Administrator lewat runbook.

## R-010: Proyeksi Korporasi Tidak Sinkron

**Risiko:** Event Corporate hilang atau tidak berurutan sehingga status atau `company_code` di Identity keliru.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** Event berversi (`source_version`), konsumer idempoten, rekonsiliasi harian terhadap Corporate Context dengan alert bila ada selisih.

---

# 19. Pengembangan di Masa Depan

## Fase 2

**F-001: Unggah Pengguna Massal**
Admin korporasi mengunggah daftar pengguna (CSV) sebagai satu permintaan berisi banyak identitas, ditandatangani sekali oleh signer.

**F-002: Multi-Signer**
Jumlah signer per tipe permintaan dapat dikonfigurasi per korporasi (`required_signers` > 1), misalnya dua signer untuk pembuatan admin baru.

**F-003: Dormansi API Client**
Dormansi API client berdasarkan waktu penerbitan token Client Credentials terakhir dari Authentication.

**F-004: Tinjauan Akses Berkala (Recertification)**
Admin korporasi mengonfirmasi daftar pengguna aktif secara berkala (mis. per kuartal); pengguna yang tidak dikonfirmasi diajukan untuk suspensi.

**F-005: Verifikasi Nomor Identitas ke Dukcapil**
Validasi NIK terhadap data kependudukan saat pembuatan identitas, bila korporasi atau regulasi mewajibkan.

**F-006: Sinkronisasi Direktori Bank**
BANK_ADMINISTRATOR diprovisikan dari direktori internal bank (mis. Active Directory/SCIM); penonaktifan pegawai bank otomatis menonaktifkan identitasnya.

**F-007: Provisioning SCIM untuk Korporasi**
Korporasi besar menyinkronkan pengguna dari IdP-nya sendiri lewat SCIM 2.0, dengan tetap mempertahankan maker-signer di sisi korporasi.

**F-008: Email sebagai Pengenal Login**
Dukungan resolusi berbasis email untuk F-006 PRD Autentikasi; keunikan email global (BR-IDN-009) sudah menjadi prasyaratnya.

---

**Kendali Dokumen**

| Versi | Tanggal | Penulis | Perubahan |
|---|---|---|---|
| 0.1.0 | 2026-12-21 | Platform Architecture Team | Draf awal |
| 0.2.0 | 2026-12-26 | Platform Architecture Team | Admin awal dibuat lewat `CreateInitialAdmins` dari Corporate, menggantikan `ONBOARD_CORPORATE`; lisensi API client dihapus; maker/signer terakhir dilindungi lewat `CheckAdminRemoval`; menambah `ValidateIdentities`; nama Authorization menjadi Authority |
| 0.3.0 | 2027-01-02 | Platform Architecture Team | Endpoint admin bank untuk detail identitas, API client, serta daftar dan detail permintaan lintas korporasi; izin `identity.admin.read`; RPC `SendPhoneVerification` dan `VerifyPhone` untuk penyiapan akun; `LoginSucceeded` dipancarkan di akhir login pertama; tautan reset boleh dikirim ke email pengguna yang belum pernah login |
| 0.4.0 | 2027-01-02 | Platform Architecture Team | Authentication menjadi pemanggil `ValidateIdentities` untuk tindakan keamanan akun; menjelaskan bahwa break-glass tidak berlaku bagi admin yang terkunci |

**Peninjauan Diperlukan Dari:** Security Architecture, Platform Engineering, Compliance (Pelindungan Data Pribadi), Corporate Banking Operations, QA Lead

**Persetujuan Diperlukan Dari:** Chief Architect, CISO, Data Protection Officer, Head of Product — Banking Platform
