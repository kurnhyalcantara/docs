# Dokumen Kebutuhan Produk (Product Requirements Document)
## Modul Autentikasi — Platform Corporate Banking

**Versi Dokumen:** 1.4.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2027-01-02
**Dokumen Terkait:** `platform-conventions_id.md` (Konvensi Platform Backend), `identity-module-prd_id.md` (PRD Modul Identity), `bank-administration-portal-prd_id.md` (PRD Bank Administration Portal)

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

Modul Autentikasi adalah kapabilitas platform fondasional bagi Corporate Banking Ecosystem. Modul ini berdiri sebagai layanan mandiri yang dapat di-deploy secara independen dan bertanggung jawab atas satu perhatian yang didefinisikan secara sempit: **membuktikan bahwa suatu principal benar-benar adalah pihak yang diklaimnya, serta menerbitkan bukti yang dapat diverifikasi atas fakta tersebut kepada sistem hilir (downstream)**.

Setiap aplikasi dalam Corporate Banking Ecosystem — Bank Administration Portal, Corporate Portal, aplikasi Mobile Approval, dan Public API gateway — bergantung pada modul ini untuk menetapkan identitas pengguna dan sistem klien sebelum operasi bisnis apa pun diizinkan.

## Maksud Strategis

Autentikasi bukanlah sebuah fitur. Ia adalah kapabilitas infrastruktur yang berada pada jalur kritis setiap interaksi di dalam platform. Kegagalan pada autentikasi berarti kegagalan seluruh platform. Pelanggaran keamanan pada autentikasi berarti pelanggaran pada seluruh ekosistem perbankan. Hal ini menuntut modul dirancang dengan:

- **Nol toleransi terhadap kompromi keamanan** — setiap keputusan desain harus mengutamakan keamanan di atas kenyamanan
- **Ketersediaan operasional maksimum** — autentikasi harus lebih tangguh dibanding layanan hilir mana pun yang dilindunginya
- **Auditabilitas menyeluruh** — setiap peristiwa autentikasi harus dicatat dengan log yang imutabel dan tamper-evident
- **Kepatuhan pada standar protokol** — implementasi harus sesuai dengan OAuth 2.0 (RFC 6749), OpenID Connect 1.0, dan FIDO2 untuk menjamin interoperabilitas dan menghindari penguncian ke vendor tertentu (proprietary lock-in)

## Batas Ruang Lingkup

Modul ini **tidak** bertanggung jawab atas apa yang boleh dilakukan oleh pengguna yang telah terautentikasi. Otorisasi, peran, izin, lisensi produk, dan struktur korporasi merupakan milik bounded context yang terpisah. Modul Autentikasi menerbitkan token bertanda tangan kriptografis yang digunakan sistem hilir untuk mengambil keputusan otorisasi. Tugas modul autentikasi berakhir tepat pada saat token terverifikasi diterbitkan.

## Hasil Utama (Key Outcomes)

| Hasil | Ukuran |
|---|---|
| Mencegah akses tidak sah | Nol pelanggaran berbasis kredensial yang berhasil |
| Mendukung kepatuhan regulasi | Kepatuhan penuh terhadap PCI-DSS, ISO 27001, regulasi perbankan lokal |
| Memungkinkan akses sah tanpa hambatan | >99,5% alur login valid selesai dalam 3 detik |
| Menyediakan auditabilitas | 100% peristiwa autentikasi terekam dengan latensi di bawah satu detik |
| Mendukung ketangguhan operasional | SLA ketersediaan 99,99% |

---

# 2. Analisis Kapabilitas Bisnis

## 2.1 Mengapa Autentikasi Ada

Dalam konteks corporate banking, interaksi digital membawa konsekuensi finansial dan hukum yang signifikan. Instruksi pembayaran yang dieksekusi oleh pihak yang tidak terautentikasi atau menyamar dapat mengakibatkan kerugian finansial yang tidak dapat dipulihkan, sanksi regulator, kerusakan reputasi, dan tanggung jawab hukum.

Autentikasi ada untuk menyelesaikan satu masalah bisnis fundamental: **menetapkan keterikatan yang tepercaya antara klaim identitas digital dan identitas dunia nyata yang terverifikasi sebelum operasi bisnis yang berkonsekuensi diizinkan**.

Tanpa autentikasi:
- Setiap pemanggil dapat menyamar sebagai pengguna atau sistem mana pun
- Layanan hilir tidak memiliki identitas andal sebagai dasar keputusan otorisasi
- Jejak audit tidak dapat diatribusikan kepada pihak yang terverifikasi
- Kebutuhan regulasi untuk "know your user" tidak dapat dipenuhi

## 2.2 Kapabilitas Bisnis yang Disediakan

Autentikasi menyediakan kapabilitas platform berupa **Verifikasi Identitas dan Penerbitan Bukti**:

| Kapabilitas | Deskripsi |
|---|---|
| Verifikasi Kredensial | Memvalidasi bahwa suatu principal memiliki rahasia yang terkait dengan identitas yang diklaim |
| Tantangan Multi-Faktor | Menerapkan tantangan verifikasi berlapis yang meningkatkan tingkat jaminan (assurance level) |
| Penerbitan Bukti Autentikasi | Menghasilkan artefak yang dapat diverifikasi secara kriptografis (token) yang membuktikan keberhasilan verifikasi |
| Manajemen Siklus Hidup Sesi | Melacak dan mengatur durasi serta validitas status autentikasi yang terverifikasi |
| Penetapan Kepercayaan Perangkat | Mengikat sesi terautentikasi ke perangkat terverifikasi untuk mengurangi permukaan serangan |
| Manajemen Siklus Hidup Token | Menerbitkan, merotasi, memvalidasi, dan mencabut artefak bukti autentikasi |
| Pembentukan Jejak Audit | Memancarkan catatan peristiwa imutabel untuk setiap peristiwa autentikasi |
| Perlindungan Akun | Mendeteksi dan merespons serangan berbasis kredensial (brute force, credential stuffing) |

## 2.3 Masalah yang Diselesaikan

| Masalah | Solusi Autentikasi |
|---|---|
| Risiko penyamaran (impersonation) | Verifikasi kredensial multi-faktor |
| Eksploitasi pencurian kredensial | Token berumur pendek + rotasi refresh |
| Serangan brute force | Penguncian progresif + pembatasan laju (rate limiting) |
| Pembajakan sesi | Pengikatan perangkat + siklus hidup sesi yang aman |
| Ketidakpatuhan regulasi | Jejak audit lengkap + penegakan MFA |
| Ancaman orang dalam | Force logout + pencabutan sesi |
| Penyalahgunaan kredensial bersama | Registrasi per perangkat + deteksi anomali |

## 2.4 Kapabilitas yang Berada di Luar Autentikasi

| Kapabilitas | Bounded Context yang Tepat | Alasan |
|---|---|---|
| Apa yang boleh diakses pengguna | Authority Context | Menentukan aksi yang diizinkan terpisah dari memverifikasi identitas |
| Peran apa yang dimiliki pengguna | Authority Context | Penetapan peran adalah perhatian manajemen bisnis |
| Produk apa yang boleh dipakai korporasi | Product License Context | Lisensi adalah perhatian komersial, bukan identitas |
| Manajemen profil pengguna | Identity Context | Data pengguna dimiliki oleh Identity, bukan Authentication |
| Struktur korporasi | Corporate Management Context | Hierarki organisasi adalah domain bisnis |
| Alur kerja persetujuan | Workflow Context | Persetujuan multi-pihak adalah perhatian transaksi |
| Pemrosesan pembayaran | Payment Context | Transaksi bisnis mengikuti identitas; ia bukan pembentuk identitas |

---

# 3. Penemuan Domain (Domain Discovery)

Domain Discovery dilakukan menggunakan metodologi Event Storming, dengan menelaah perjalanan autentikasi dari perspektif setiap aktor dalam Corporate Banking Ecosystem.

## 3.1 Aktor yang Teridentifikasi

| Aktor | Tipe | Pola Interaksi |
|---|---|---|
| Bank Administrator | Manusia | Peramban web melalui Bank Administration Portal (hanya dari jaringan internal/VPN; Laravel sebagai BFF); login tanpa company code (realm internal bank) |
| Corporate User | Manusia | Peramban web melalui Corporate Portal; login dengan company code + username |
| Mobile Approver | Manusia | Aplikasi mobile native; login dengan company code + username |
| API Client (Mesin) | Sistem | Alur OAuth2 Client Credentials |
| Layanan Hilir | Sistem | Introspeksi token |
| Sistem Fraud/Risiko | Sistem | Pelanggan event (subscriber) |
| Sistem Audit | Sistem | Pelanggan event (subscriber) |
| Notification Service | Sistem | Pelanggan event (subscriber) |

## 3.2 Domain Event Utama yang Ditemukan (Mentah)

1. Percobaan login dimulai
2. Kredensial dikirimkan
3. Kredensial terverifikasi / ditolak
4. Tantangan MFA dipicu
5. Kode MFA dikirimkan
6. MFA terverifikasi / ditolak
7. Autentikasi berhasil
8. Autentikasi gagal
9. Akun terkunci
10. Sesi dibuat
11. Token diterbitkan
12. Perangkat terdaftar
13. Perangkat dipercaya
14. Sesi kedaluwarsa (idle)
15. Sesi kedaluwarsa (absolut)
16. Sesi dicabut (diprakarsai pengguna)
17. Sesi dicabut (force logout)
18. Refresh token dirotasi
19. Refresh token dicabut
20. Perubahan kata sandi diminta
21. Kata sandi diubah
22. Reset kata sandi diminta
23. Reset kata sandi selesai
24. Kata sandi kedaluwarsa
25. Akun dibuka kuncinya (otomatis atau oleh admin)
26. Perubahan kata sandi dipaksakan oleh admin

## 3.3 Command yang Teridentifikasi

| Command | Dipicu Oleh |
|---|---|
| SubmitCredentials | Pengguna |
| SubmitMFACode | Pengguna |
| RegisterDevice | Pengguna |
| RevokeDevice | Pengguna / Admin |
| LogOut | Pengguna |
| ForceLogOut | Admin |
| RefreshAccessToken | Sistem Klien |
| RequestPasswordReset | Pengguna |
| ChangePassword | Pengguna |
| ResetPassword | Pengguna (dengan token) |
| RevokeRefreshToken | Sistem / Admin |
| IntrospectToken | Layanan Hilir |
| LockAccount | Sistem (kebijakan) |
| UnlockAccount | Admin |

---

# 4. Bahasa Ubikuitas (Ubiquitous Language)

**Authentication (Autentikasi)**
Proses ketika sistem memverifikasi bahwa suatu principal (pengguna atau sistem klien) memiliki kredensial yang terkait dengan identitas yang diklaim. Autentikasi menjawab pertanyaan: *"Apakah Anda benar-benar orang yang Anda katakan?"* Ia tidak menjawab *"Apa yang boleh Anda lakukan?"*

**Identity (Identitas)**
Representasi yang stabil dan unik atas entitas dunia nyata (orang atau sistem) di dalam platform. Identity dimiliki oleh bounded context Identity. Modul Autentikasi menerima referensi identitas tetapi tidak mengelola siklus hidup identitas.

**Credential (Kredensial)**
Rahasia atau kepemilikan yang dipegang principal yang dapat digunakan untuk membuktikan kendali atas suatu Identity. Contoh: kata sandi (faktor pengetahuan), kode OTP (faktor kepemilikan), biometrik (faktor bawaan), autentikator FIDO2 (faktor kepemilikan).

**Authentication Factor (Faktor Autentikasi)**
Kategori bukti yang digunakan untuk memverifikasi identitas:
- **Knowledge (Pengetahuan)** — sesuatu yang hanya diketahui pengguna (kata sandi, PIN)
- **Possession (Kepemilikan)** — sesuatu yang hanya dimiliki pengguna (ponsel, token perangkat keras, aplikasi autentikator)
- **Inherence (Bawaan)** — sesuatu yang melekat pada diri pengguna (biometrik: sidik jari, wajah)

**Multi-Factor Authentication (MFA)**
Alur autentikasi yang mensyaratkan keberhasilan verifikasi kredensial dari dua atau lebih faktor autentikasi yang berbeda.

**OTP (One-Time Password)**
Kode numerik sekali pakai dengan batas waktu yang dikirim ke kanal out-of-band terdaftar (mis. SMS atau email) atau dihasilkan oleh aplikasi TOTP.

**TOTP (Time-based One-Time Password)**
Algoritma OTP (RFC 6238) yang menghasilkan kode 6–8 digit menggunakan rahasia bersama (shared secret) dan jendela waktu saat ini.

**FIDO2 / WebAuthn**
Standar autentikasi modern yang tahan phishing dan menggunakan kriptografi kunci publik. Autentikator menyimpan kunci privat; server hanya menyimpan kunci publik.

**Passkey**
Kredensial FIDO2 yang disinkronkan antar perangkat pengguna melalui cloud keychain. Memungkinkan autentikasi tanpa kata sandi tanpa memerlukan token perangkat keras khusus.

**Session (Sesi)**
Catatan sisi server yang merepresentasikan status autentikasi aktif dan terverifikasi untuk suatu principal. Dibuat setelah autentikasi berhasil dan diakhiri saat logout, kedaluwarsa, atau pencabutan.

**Idle Timeout**
Kebijakan kedaluwarsa sesi yang mengakhiri sesi jika tidak terdeteksi aktivitas dalam durasi yang dikonfigurasi (default: 15 menit).

**Absolute Timeout**
Kebijakan kedaluwarsa sesi yang mengakhiri sesi setelah durasi maksimum tetap terlepas dari aktivitas (default: 8 jam sejak pembuatan).

**Access Token**
Kredensial berumur pendek yang ditandatangani secara kriptografis (JWT) dan diterbitkan setelah autentikasi berhasil. Membawa klaim tentang principal yang terautentikasi. Masa berlaku umum: 5–15 menit.

**Refresh Token**
Kredensial berumur panjang dan opak (opaque) yang memungkinkan klien memperoleh Access Token baru tanpa melakukan autentikasi ulang. Tunduk pada rotasi dan pencabutan. Masa berlaku umum: beberapa jam hingga beberapa hari.

**Refresh Token Rotation**
Teknik keamanan di mana setiap penggunaan Refresh Token menerbitkan Refresh Token baru dan membatalkan yang sebelumnya.

**Token Introspection**
Kapabilitas sisi server (RFC 7662) yang memungkinkan Resource Server memvalidasi Access Token dan mengambil klaimnya secara real-time.

**Authentication Attempt (Percobaan Autentikasi)**
Satu catatan bertanda waktu atas peristiwa pengiriman kredensial, yang merekam hasil, identitas principal, IP sumber, sidik jari perangkat, user agent, dan timestamp.

**Account Lockout (Penguncian Akun)**
Kebijakan keamanan yang menonaktifkan verifikasi kredensial untuk suatu identitas secara sementara atau permanen setelah sejumlah Percobaan Autentikasi gagal dalam jendela waktu tertentu.

**Device (Perangkat)**
Endpoint komputasi yang telah didaftarkan dan secara opsional dipercaya di dalam Modul Autentikasi.

**Trusted Device (Perangkat Tepercaya)**
Perangkat yang telah berhasil menyelesaikan verifikasi perangkat dan diberikan kepercayaan lebih tinggi oleh pengguna atau administrator.

**Device Fingerprint (Sidik Jari Perangkat)**
Kumpulan atribut stabil dan spesifik perangkat yang digabungkan menjadi sebuah hash untuk mengenali perangkat yang kembali.

**Password Policy (Kebijakan Kata Sandi)**
Sekumpulan aturan yang dapat dikonfigurasi yang mengatur karakteristik kata sandi yang dapat diterima beserta siklus hidupnya.

**Password History (Riwayat Kata Sandi)**
Catatan hash kata sandi yang pernah digunakan, dipakai untuk mencegah penggunaan ulang kredensial.

**Authentication Assurance Level (AAL)**
Ukuran terstandardisasi (NIST SP 800-63B) atas tingkat keyakinan bahwa suatu peristiwa autentikasi adalah asli:
- **AAL1** — Faktor tunggal (hanya kata sandi)
- **AAL2** — Multi-faktor (kata sandi + OTP/TOTP)
- **AAL3** — Multi-faktor berbasis perangkat keras (FIDO2 dengan autentikator perangkat keras)

**Force Logout**
Tindakan administratif yang segera membatalkan seluruh Sesi aktif dan Refresh Token untuk suatu identitas.

---

# 5. Bounded Context

## 5.1 Authentication Bounded Context: Definisi

**Authentication Bounded Context** adalah domain mandiri yang bertanggung jawab untuk:

1. Memverifikasi bahwa suatu principal memiliki kredensial valid untuk identitas yang diklaim
2. Mengelola siklus hidup kredensial tersebut (kata sandi, faktor MFA)
3. Menerbitkan bukti autentikasi yang dapat diverifikasi secara kriptografis (Access Token, Refresh Token)
4. Mengelola siklus hidup sesi dan token autentikasi
5. Mencatat seluruh peristiwa autentikasi untuk kepentingan audit dan keamanan
6. Menegakkan kebijakan keamanan autentikasi (lockout, rate limiting, penegakan MFA)
7. Mengelola registrasi perangkat dan siklus hidup kepercayaannya

## 5.2 Di Dalam Authentication Bounded Context

| Perhatian | Alasan |
|---|---|
| Penyimpanan dan verifikasi kredensial | Tanggung jawab utama Authentication |
| Hashing, riwayat, dan kebijakan kata sandi | Siklus hidup kredensial berada di sini |
| Pendaftaran dan verifikasi faktor MFA | Verifikasi faktor kedua adalah perhatian autentikasi |
| Pembuatan, kedaluwarsa, dan pencabutan sesi | Sesi adalah representasi dari status terautentikasi |
| Penerbitan dan penandatanganan Access Token | Token adalah bukti hasil autentikasi |
| Siklus hidup Refresh Token | Refresh Token memperpanjang bukti autentikasi |
| Registrasi dan kepercayaan perangkat | Kepercayaan perangkat memengaruhi postur risiko autentikasi |
| Pencatatan percobaan login | Catatan percobaan mendorong lockout dan deteksi fraud |
| Penegakan kebijakan penguncian akun | Respons langsung terhadap autentikasi gagal |
| Pemancaran peristiwa autentikasi | Authentication menghasilkan domain event untuk konsumsi hilir |

## 5.3 Di Luar Authentication Bounded Context

| Perhatian | Mengapa Berada di Tempat Lain |
|---|---|
| Profil pengguna (nama, email, telepon) | Dimiliki oleh Identity Context |
| Penetapan peran | Peran adalah perhatian otorisasi bisnis |
| Evaluasi izin | Dievaluasi oleh layanan hilir menggunakan klaim dalam token |
| Struktur korporasi | Hierarki organisasi adalah domain bisnis |
| Pemeriksaan lisensi produk | Hak komersial bukan bagian dari verifikasi identitas |
| Perutean persetujuan | Workflow adalah proses bisnis |
| Pengiriman notifikasi OTP/Email | Dikirim oleh Notification Context |
| Penilaian fraud (fraud scoring) | Fraud adalah domain risiko; Authentication memancarkan event yang dilanggan Fraud |

## 5.4 Justifikasi Batasan

Keputusan arsitektural terpenting adalah pemisahan antara **Authentication** dan **Identity**. Menggabungkan keduanya menciptakan kopling yang menghambat penskalaan independen, mencampuradukkan dua perhatian berbeda dengan laju perubahan yang berbeda, dan membuat mustahil mengganti mekanisme autentikasi tanpa memengaruhi data pengguna.

---

# 6. Peta Konteks (Context Map)

## 6.1 Gambaran Relasi

```
                           ┌──────────────────────────┐
                           │   Authentication Module   │
                           │    (Core Domain)          │
                           └──────────┬───────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────────┐
          │                           │                               │
          ▼                           ▼                               ▼
  ┌───────────────┐         ┌─────────────────┐            ┌────────────────┐
  │   Identity    │         │   Notification  │            │     Audit      │
  │   Context     │         │   Context       │            │   Context      │
  │ (Upstream)    │         │ (Downstream)    │            │ (Downstream)   │
  └───────────────┘         └─────────────────┘            └────────────────┘
```

## 6.2 Relasi Konteks Secara Rinci

### Authentication ↔ Identity Context
**Relasi:** Customer/Supplier (Identity berada di Upstream). Authentication melakukan kueri ke Identity untuk me-resolve pengenal login menjadi identitas beserta statusnya, melalui Anti-Corruption Layer. Authentication mendefinisikan value object `IdentityRef` dan `LoginIdentifier` miliknya sendiri; perubahan skema Identity hanya memengaruhi adapter ACL. Kontrak lengkap ada di PRD Identity (§6.2 dan §11.5).

**Kontrak port resolusi (gRPC `probopass.identity.v1.InternalIdentityService`):**
- `resolveIdentity(LoginIdentifier) -> IdentityRef | NOT_FOUND`, dengan `LoginIdentifier` = (`realm`, `company_code`, `username`). Realm `CORPORATE` untuk `/auth/login` dan `/auth/mobile/login`; realm `BANK` (tanpa `company_code`) untuk `/auth/admin/login`.
- `resolveClient(client_id) -> IdentityRef | NOT_FOUND` untuk Client Credentials (FR-TOKEN-008); untuk API client, `IdentityRef` juga membawa `ip_allowlist`.
- `IdentityRef` berisi `identity_id`, `principal_type` (`BANK_ADMINISTRATOR`/`CORPORATE_ADMIN`/`CORPORATE_USER`/`API_CLIENT`), `corporate_id` (kosong untuk realm bank; sumber klaim `corporate_id`), dan `effective_status` (`ACTIVE`/`SUSPENDED`/`DEACTIVATED`, gabungan status identitas dan status korporasinya).
- Identity Context adalah pemilik pemetaan korporasi→pengguna dan penegak keunikan `username` di dalam satu `company_code`; Authentication tidak pernah menyimpan maupun memvalidasi sendiri pemetaan tersebut.
- Port mengembalikan `NOT_FOUND` yang sama baik korporasinya tidak ada, korporasinya sudah ditutup, penggunanya tidak ada, maupun identitasnya sudah dianonimisasi — pemanggil tidak boleh dapat membedakannya.

**Penyiapan akun:** selama FR-LOGIN-007, Authentication memanggil RPC Identity `SendPhoneVerification` dan `VerifyPhone` untuk membuktikan kepemilikan ponsel. Identity tetap pemilik nomor, kode, dan status verifikasinya.

**Tindakan keamanan akun:** sebelum menjalankan FR-LOGIN-008, Authentication memanggil `ValidateIdentities` untuk mendapatkan `principal_type` dan `corporate_id` pengguna yang dituju.

**Event:** Authentication berlangganan event siklus hidup identitas dan menindaklanjutinya (FR-SESSION-007, FR-PWD-008, FR-TOKEN-008). Sebaliknya, Identity mengonsumsi `LoginSucceeded` untuk dormansi dan untuk menandai email pengguna baru sebagai terverifikasi.

### Authentication → Notification Context
**Relasi:** Authentication berada di Upstream. Ada dua jalur pengiriman:
- **Pesan rahasia** — OTP SMS/WhatsApp (FR-MFA-004), tautan reset kata sandi (FR-PWD-004), dan kata sandi awal (FR-PWD-008) — dikirim lewat panggilan gRPC langsung `SendSecureMessage` ke Notification (gRPC internal; pemanggil dibatasi sesuai §5 Konvensi Platform). Isinya tidak pernah dimuat di event Kafka, log, maupun arsip pesan Notification. Pola yang sama dipakai Identity untuk kode verifikasi kontak (PRD Identity §16.7).
- **Pemberitahuan biasa** — peringatan keamanan, perangkat baru, lockout, force logout — dipicu event asinkron dari Kafka.

Kegagalan Notification tidak menyebabkan autentikasi gagal. `SendSecureMessage` dipanggil dengan timeout pendek dan retry terbatas; bila tetap gagal, kejadiannya dicatat dan di-alert, dan pengguna dapat meminta kirim ulang (OTP, lupa kata sandi). `client_secret` API client tidak pernah dikirim lewat Notification (FR-TOKEN-008).

### Authentication → Audit Context
**Relasi:** Authentication berada di Upstream. Seluruh peristiwa autentikasi dipancarkan secara asinkron melalui Kafka (pengiriman terjamin lewat pola outbox). Audit Context menangani penyimpanan imutabel jangka panjang dan pelaporan kepatuhan.

### Authentication ↔ Corporate Context
**Relasi:** Corporate berada di Upstream. Authentication melakukan kueri ke Corporate untuk kebijakan MFA tingkat korporasi pada saat login lewat `GetMfaPolicy(corporate_id)` (gRPC). Kebijakan di-cache (TTL pendek). Jika Corporate tidak tersedia, kebijakan paling ketat diterapkan (fail secure).

### Authentication ↔ Authority Context
**Relasi:** Authority berada di Upstream. Authentication memanggil `GetRoles` setiap kali Access Token diterbitkan atau diperbarui, dan `CheckPermission` sebelum menerbitkan `client_secret` serta sebelum tindakan keamanan akun (FR-LOGIN-008). Bila `GetRoles` gagal, token diterbitkan dengan `roles` kosong, sehingga login tetap berjalan. Bila `CheckPermission` gagal, penerbitan secret dan tindakan keamanan akun ditolak.

### Authentication ↔ Product License Context
**Relasi:** Product License berada di Upstream. Faktor premium adalah security key (FIDO2). Lisensinya diperiksa lewat `CheckEntitlement(corporate_id, "authentication.premium_factor")` hanya saat pendaftaran faktor, tidak saat login atau verifikasi MFA, sehingga login tidak bergantung pada Product License. Faktor lain tidak memerlukan lisensi. Bank Administrator tidak diperiksa karena tidak terikat korporasi.

### Authentication → Fraud/Risk Context
**Relasi:** Authentication berada di Upstream. Authentication memancarkan event `LoginSucceeded`, `LoginFailed`, `AccountLocked`, `NewDeviceRegistered`. Fraud Context dapat merespons dengan perintah Force Logout atau penguncian akun (command masuk dari Fraud).

---

# 7. Model Domain

## 7.1 Aggregate

### Aggregate 1: `AuthenticationSession`
Melindungi invarian: sebuah sesi tidak bisa sekaligus aktif dan kedaluwarsa; sesi yang telah dicabut tidak dapat diaktifkan kembali; waktu kedaluwarsa bersifat imutabel setelah pembuatan.

**Berisi:** Session ID, Identity Reference, Device Reference, AAL, Session Status (`ACTIVE`/`EXPIRED`/`REVOKED`), Timestamp Pembuatan, Timestamp Aktivitas Terakhir, Idle Timeout, Absolute Expiry, Faktor MFA yang Digunakan.

### Aggregate 2: `CredentialAggregate`
Melindungi invarian: jumlah percobaan gagal selalu konsisten dengan status lockout; kedalaman riwayat kata sandi tidak pernah melebihi maksimum kebijakan; kredensial yang terkunci tidak dapat diverifikasi.

**Berisi:** Credential ID, Identity Reference, Password Hash, Password Salt, Algoritma/Versi Kata Sandi, Password Created/Expires At, flag Force Password Change, Jumlah Percobaan Gagal, Status Lockout (`UNLOCKED`/`LOCKED_TEMPORARY`/`LOCKED_PERMANENT`), Locked At, Locked Until, Lockout History Count (penghitung kumulatif seumur hidup untuk eskalasi lockout; tidak pernah direset), Password History (koleksi entity).

### Aggregate 3: `MFAFactor`
Melindungi invarian: faktor dalam status `PENDING` tidak dapat digunakan untuk verifikasi; recovery code bersifat sekali pakai dan harus ditandai terpakai secara atomik.

**Berisi:** Factor ID, Identity Reference, Tipe Faktor (`TOTP`/`SMS_OTP`/`FIDO2`/`PASSKEY`), Status Pendaftaran (`PENDING`/`ACTIVE`/`DISABLED`/`REVOKED`), Factor Secret atau Public Key, FIDO2 Counter, Recovery Code (koleksi entity).

### Aggregate 4: `RegisteredDevice`
Melindungi invarian: perangkat yang dicabut tidak dapat dipercaya; sidik jari perangkat bersifat imutabel setelah registrasi; masa berlaku kepercayaan selalu berada di masa depan pada saat ditetapkan.

**Berisi:** Device ID, Identity Reference, Device Fingerprint, Device Name, Status Kepercayaan (`REGISTERED`/`TRUSTED`/`REVOKED`), Trust Expires At, Registered At, Last Seen At, IP Registrasi.

### Aggregate 5: `RefreshTokenFamily`
Melindungi invarian: hanya satu token dalam satu family yang boleh `ACTIVE` pada satu waktu; begitu suatu family berstatus `COMPROMISED`, seluruh token harus `REVOKED`; sebuah token hanya dapat digunakan satu kali.

**Berisi:** Family ID, Session Reference, Identity Reference, Status Family (`ACTIVE`/`REVOKED`/`COMPROMISED`), Token Chain (koleksi entity `RefreshToken` terurut).

## 7.2 Entity (di dalam Aggregate)

| Entity | Aggregate | Atribut Kunci |
|---|---|---|
| `PasswordHistoryEntry` | CredentialAggregate | hash, created_at |
| `RecoveryCode` | MFAFactor | code_hash, is_used, used_at |
| `RefreshToken` | RefreshTokenFamily | token_hash, status, issued_at, expires_at, used_at |

## 7.3 Value Object

| Value Object | Digunakan Di | Mengapa Berupa Value Object |
|---|---|---|
| `IdentityRef` | Semua aggregate | Referensi opak beserta `principal_type`, `corporate_id`, dan `effective_status` dari Identity; kesetaraan berdasarkan nilai |
| `LoginIdentifier` | Login, ACL Identity | Tuple (`company_code`, `username`) yang dinormalisasi; hanya bermakna sebagai satu kesatuan |
| `PasswordHash` | CredentialAggregate | Mengenkapsulasi logika hashing Argon2id |
| `DeviceFingerprint` | RegisteredDevice | Dihitung dari atribut; imutabel |
| `AuthenticationAssuranceLevel` | AuthenticationSession | Seperti enum; kesetaraan berdasarkan nilai |
| `TokenClaims` | Domain Service | Kumpulan klaim JWT yang imutabel |
| `IPAddress` | Login Attempt | Imutabel; kesetaraan berdasarkan nilai |

## 7.4 Domain Service

| Service | Tanggung Jawab |
|---|---|
| `CredentialVerificationService` | Memverifikasi kata sandi yang dikirimkan terhadap kredensial tersimpan melalui port hashing |
| `MFAVerificationService` | Memverifikasi assertion OTP/TOTP/FIDO2; mengelola perbandingan jendela waktu; memvalidasi counter FIDO2 |
| `TokenIssuanceService` | Membuat dan menandatangani Access Token (JWT) secara kriptografis |
| `SessionPolicyEnforcementService` | Mengevaluasi idle dan absolute timeout saat refresh dan akses sumber daya |
| `LockoutPolicyService` | Mengevaluasi apakah suatu percobaan gagal harus memicu lockout |
| `PasswordPolicyService` | Memvalidasi kata sandi yang diajukan terhadap kebijakan aktif |

## 7.5 Repository (Port)

| Repository Port | Operasi |
|---|---|
| `AuthenticationSessionRepository` | Find by ID, Find active by identity, Save, Delete |
| `CredentialRepository` | Find by identity_id, Save |
| `MFAFactorRepository` | Find by identity_id dan type, Find active by identity, Save |
| `RegisteredDeviceRepository` | Find by device_id, Find by identity_id dan fingerprint, Save |
| `RefreshTokenFamilyRepository` | Find by token_hash, Find by session_id, Save |
| `LoginAttemptRepository` | Save, Count kegagalan per identitas dalam jendela waktu |
---

# 8. Kebutuhan Fungsional

## 8.1 Login

**FR-LOGIN-001: Autentikasi Company Code/Username/Kata Sandi**
Menerima **Company Code**, **Username**, dan kata sandi. Sistem me-resolve pasangan (`company_code`, `username`) menjadi satu `identity_id` melalui Anti-Corruption Layer ke Identity Context, lalu memverifikasi kata sandi terhadap hash tersimpan menggunakan Argon2id dan mengembalikan hasil autentikasi.

**Aturan pengenal:**
- `username` **hanya unik di dalam lingkup satu `company_code`**. Dua korporasi berbeda boleh memiliki `username` yang identik. Karena itu `username` saja tidak pernah cukup untuk mengidentifikasi principal.
- `company_code` bersifat case-insensitive dan dinormalisasi (uppercase, trim) sebelum resolusi maupun sebelum dipakai sebagai kunci rate limit.
- Resolusi pengenal wajib terjadi **sebelum** verifikasi kata sandi, karena kebijakan lockout dan kebijakan MFA dievaluasi per identitas.

**Aktor tanpa korporasi (Bank Administrator):**
Bank Administrator tidak dimiliki oleh korporasi mana pun dan login lewat endpoint terpisah, `POST /api/v1/auth/admin/login` (§11.1), yang tidak memiliki field `company_code`. Endpoint ini hanya dapat dijangkau dari jaringan internal bank, sehingga pengguna korporasi tidak dapat mencapainya. Detail pembatasan jaringan dan verifikasi caller ada di §11.1. Menghilangkan `company_code` pada `POST /api/v1/auth/login` (korporasi) tetap `ERR-REQUEST-003`.

**Pencegahan enumerasi korporasi:**
`company_code` yang tidak dikenal harus menghasilkan respons, kode status, dan profil waktu yang identik dengan kata sandi salah (lihat FR-LOGIN-003). Sistem tidak boleh mengungkapkan apakah suatu korporasi terdaftar.

**Status identitas dan tipe principal (dari `IdentityRef`):**
- Hanya `effective_status = ACTIVE` yang boleh menghasilkan sesi. Untuk `SUSPENDED` atau `DEACTIVATED`, kata sandi tetap diverifikasi (agar profil waktunya identik), lalu respons selalu `ERR-LOGIN-001`; alasan sebenarnya dicatat sebagai `ACCOUNT_INACTIVE` di `LoginFailed` dan audit, tidak di respons.
- `principal_type` harus sesuai endpoint: `/auth/admin/login` hanya `BANK_ADMINISTRATOR`; `/auth/login` dan `/auth/mobile/login` hanya `CORPORATE_ADMIN` atau `CORPORATE_USER`; `API_CLIENT` tidak pernah login lewat endpoint pengguna (hanya FR-TOKEN-008). Tidak sesuai → diperlakukan seperti `NOT_FOUND`.
- `principal_type = BANK_ADMINISTRATOR` mewajibkan MFA (BR-003), bersama endpoint pemanggil (BR-013).
- `corporate_id` pada token diambil dari `IdentityRef`, tidak pernah dari input.

**FR-LOGIN-001a: Identitas Pemanggil Login**
Setiap client memiliki endpoint login sendiri (§11.1). Identitas client ditentukan oleh endpoint dan bukti identitas pemanggil, tidak pernah oleh nilai di body request:
- `/auth/login` hanya menerima BFF Corporate Portal (Next.js), dan `/auth/admin/login` hanya menerima BFF Bank Administration Portal (Laravel). Keduanya dibuktikan dengan kredensial client BFF yang diverifikasi Kong (plugin `basic-auth` dan `acl`, §5.3 Konvensi Platform); Auth Service membaca identitas client dari `X-Consumer-Username`. Request tanpa kredensial yang benar sudah ditolak Kong.
- `/auth/mobile/login` melayani Mobile Approval. `client_id`-nya diklaim sendiri dan tidak terautentikasi, sehingga penggunaannya dibatasi BR-013.
- Identitas yang ditetapkan di sini menentukan realm, klaim `aud`, dan kebijakan sesi (FR-LOGIN-006, FR-SESSION-002).

**FR-LOGIN-002: Autentikasi Email/Kata Sandi (Siap untuk Masa Depan)**
Arsitektur harus mendukung email sebagai pengenal login tanpa perubahan skema. Pencarian kredensial harus agnostik terhadap tipe pengenal: port resolusi menerima value object `LoginIdentifier` dan tidak mengasumsikan bentuk `username`. Implementasi ditunda ke Fase 2.

Karena email bersifat unik secara global, alur berbasis email pada Fase 2 boleh menghilangkan `company_code`. Aturannya ditentukan oleh tipe pengenal, bukan oleh klien: `USERNAME` mensyaratkan `company_code`, `EMAIL` tidak.

**FR-LOGIN-003: Penanganan Login Gagal**
- Menaikkan penghitung percobaan gagal pada setiap kegagalan
- Mengembalikan pesan galat generik yang tidak membedakan antara "korporasi tidak dikenal", "pengguna tidak ditemukan", dan "kata sandi salah"
- Menerapkan kebijakan lockout yang dapat dikonfigurasi setelah N kegagalan berturut-turut dalam jendela waktu (default: 5 kegagalan dalam 15 menit)
- Memancarkan domain event `LoginFailed`
- Status terkunci tidak diungkapkan kepada pemanggil yang belum membuktikan kepemilikan kata sandi: kata sandi salah selalu menghasilkan `ERR-LOGIN-001`, baik akun terkunci maupun tidak (lihat FR-LOGIN-004)

**FR-LOGIN-004: Penguncian Akun**
Dua mode penguncian:
- **Temporary Lockout:** Terkunci selama durasi yang dikonfigurasi (default: 30 menit), lalu otomatis terbuka
- **Permanent Lockout:** Terkunci tanpa batas waktu; memerlukan administrator untuk membukanya

**Pemberitahuan ke client:** Status terkunci hanya diungkapkan setelah kata sandi diverifikasi benar. Dalam kasus itu sistem mengembalikan `ERR-LOGIN-003` dengan `lockout_type` dan `locked_until` di dalam `data` (§11.1). Untuk Temporary Lockout, `locked_until` berisi waktu berakhirnya penguncian. Untuk Permanent Lockout, nilainya string kosong. Selama akun terkunci, percobaan dengan kata sandi salah tetap mendapat `ERR-LOGIN-001` (identik dengan kata sandi salah pada akun tidak terkunci) dan **tidak** menaikkan `failed_attempt_count` maupun memicu lockout baru. Hal ini mencegah penyerang yang tidak memiliki kata sandi benar menyimpulkan bahwa suatu akun ada dan sedang terkunci. Pemilik akun yang sah diberi tahu melalui notifikasi saat lockout terjadi (event `AccountLocked`), bukan melalui respons login.

Kebijakan eskalasi (dapat dikonfigurasi): Lockout pertama → Temporary (30 menit); Kedua → Temporary (2 jam); Ketiga → Permanent.

Tingkat eskalasi ditentukan oleh `lockout_history_count` pada kredensial:
- Diinisialisasi `0` saat kredensial dibuat dan dinaikkan 1 setiap kali lockout baru terpicu (apa pun tingkatnya)
- **Tidak pernah direset** — baik saat Temporary Lockout berakhir otomatis maupun saat dibuka oleh administrator; ini adalah penghitung kumulatif seumur hidup
- Tingkat dipilih berdasarkan nilai **sebelum** dinaikkan: `0` → Temporary 30 menit; `1` → Temporary 2 jam; `>= 2` → Permanent

Saat kunci dibuka (otomatis setelah `locked_until` terlewati, atau oleh administrator), `failed_attempt_count` direset ke `0` dan domain event `AccountUnlocked` dipancarkan (lihat US-003).

**FR-LOGIN-005: Audit Login**
Setiap percobaan login (berhasil maupun gagal) harus dipersistensi sebagai catatan `LoginAttempt` yang berisi: identity_id, company_code_used, username_used, timestamp, outcome, failure_reason, ip_address, user_agent, device_fingerprint, session_id (bila berhasil).

`company_code_used` dan `username_used` dicatat **dari input request** (setelah normalisasi), bukan dari data identitas hasil resolusi, sehingga tetap terisi meskipun resolusi gagal dan `identity_id` bernilai NULL. Tanpa keduanya, percobaan terhadap korporasi yang tidak ada tidak dapat diinvestigasi.

**FR-LOGIN-006: Kebijakan Sesi Simultan**
Kebijakan yang dapat dikonfigurasi: Izinkan semua sesi bersamaan; Batasi N (yang terlama dibatalkan); Sesi tunggal (sesi sebelumnya dicabut saat login baru).

**FR-LOGIN-007: Penyiapan Akun sebelum Token Terbit**
Berlaku untuk ketiga endpoint login. Bila kredensial benar tetapi akun belum siap dipakai, sistem tidak menerbitkan token. Respons berisi `authentication_result` `SETUP_REQUIRED`, `setup_token`, dan `pending_steps` yang harus diselesaikan berurutan:

| Langkah | Diperlukan bila |
|---|---|
| `CHANGE_PASSWORD` | `force_password_change` aktif (kata sandi awal atau reset oleh admin), atau kata sandi kedaluwarsa (FR-PWD-003) |
| `VERIFY_PHONE` | Ponsel belum `VERIFIED` di Identity, atau `ENROLL_MFA` diperlukan |
| `ENROLL_MFA` | MFA wajib (BR-003 atau kebijakan korporasi) dan belum ada faktor aktif |

- **Punya faktor aktif dan MFA wajib:** MFA diverifikasi lebih dulu. `SETUP_REQUIRED` baru dikembalikan oleh `/auth/mfa/verify`, sehingga kata sandi saja tidak cukup untuk menggantinya.
- **Belum punya faktor:** `VERIFY_PHONE` selalu mendahului `ENROLL_MFA`, walaupun ponsel sudah terverifikasi. Dengan begitu orang yang hanya mengetahui kata sandi tidak dapat mendaftarkan faktor miliknya.
- **`setup_token`:** opak, acak kriptografis, berlaku 30 menit, dan hanya dapat dipakai pada `/auth/setup/*`. State-nya disimpan di Redis bersama identitas client yang memulai login; request dari client lain ditolak. Token ini bukan Access Token dan tidak diterima Kong di endpoint lain.
- **Urutan:** langkah di luar urutan ditolak (`ERR-SETUP-002`).
- **Berhenti di tengah jalan:** hasil langkah yang sudah selesai tetap berlaku. Login berikutnya menghitung ulang `pending_steps` dari keadaan akun.
- **Selesai:** status identitas diperiksa ulang ke Identity. Bila masih `ACTIVE`, `setup_token` dihapus, lalu sesi dan token diterbitkan seperti login biasa. `LoginSucceeded` baru dipancarkan pada saat ini. AAL sesi adalah `AAL2` bila MFA diverifikasi atau didaftarkan dalam alur ini, selain itu `AAL1`.
- **Mobile Approval:** penyiapan akun mendahului onboarding app lock (FR-SESSION-006).

**FR-LOGIN-008: Tindakan Keamanan Akun oleh Bank Administrator**
Bank Administrator dapat melihat status keamanan akun pengguna lain dan menjalankan tiga tindakan (§11.8):

| Tindakan | Akibat | Izin |
|---|---|---|
| Logout paksa | Seluruh sesi dan Refresh Token dicabut dengan alasan `ADMIN_FORCE_LOGOUT` (FR-SESSION-003) | `auth.session.revoke` |
| Paksa ganti kata sandi | FR-PWD-007 | `auth.password.force_change` |
| Buka kunci | `lockout_status` menjadi `UNLOCKED` dan `failed_attempt_count` menjadi `0` (FR-LOGIN-004) | `auth.account.unlock` |

- **Langsung berlaku:** tidak ada pengajuan maker-signer. Dua tindakan pertama hanya mempersempit akses; buka kunci tidak memberi akses tanpa kata sandi pengguna, serta MFA bila diwajibkan.
- **Syarat:** token ber-`aud` Bank Administration Portal dengan AAL2, `reason` 1–500 karakter, dan izin yang diperiksa langsung lewat `CheckPermission` tanpa cache untuk korporasi pengguna yang dituju. Bila Identity atau Authority tidak tersedia, tindakan ditolak.
- **Target:** tidak boleh akun sendiri dan tidak berlaku untuk API client. Pada tahap ini admin korporasi tidak memiliki tindakan ini; mereka meminta bantuan bank.
- **Pengulangan:** logout paksa tanpa sesi aktif dan paksa ganti kata sandi yang sudah berlaku mengembalikan sukses tanpa efek baru.
- **Batas buka kunci:** berlaku untuk Temporary dan Permanent Lockout, paling banyak 3 kali per akun dalam 24 jam. `lockout_history_count` tidak berubah, sehingga penguncian berikutnya dapat langsung permanen lagi.
- **Tidak ikut berubah:** buka kunci tidak mengubah kata sandi, faktor MFA, maupun status suspensi di Identity.
- **Jejak:** pelaku, target, dan `reason` dicatat lewat event, dan pengguna diberi tahu.

**Jalur darurat.** Bila tidak ada Bank Administrator yang dapat membuka kunci rekannya, tim teknis menjalankan `auth-service unlock-bank-admin` di dalam container Authentication; tidak ada endpoint REST maupun gRPC untuk ini.
- Hanya berlaku untuk BANK_ADMINISTRATOR yang sedang terkunci, satu akun per perintah.
- Wajib mencantumkan nomor persetujuan tertulis dua pejabat (mis. CISO dan Head of Operations).
- Memancarkan `AccountUnlocked` dengan `unlock_source` `EMERGENCY` dan alert ke tim keamanan. Batas 3 kali per 24 jam tidak berlaku.
- Prosedur lengkapnya ditulis di runbook operasional, seperti break-glass di PRD Identity (FR-BANK-004).

## 8.2 Autentikasi Multi-Faktor

**FR-MFA-001: Tipe Faktor MFA**
- SMS OTP (Fase 1)
- TOTP melalui aplikasi autentikator (Fase 1)
- FIDO2/WebAuthn (Fase 1 untuk web, Fase 2 untuk mobile)
- Passkey (Fase 2)

**FR-MFA-002: Pendaftaran TOTP**
1. Membangkitkan shared secret acak kriptografis sepanjang 20 byte
2. Meng-encode sebagai Base32, menampilkan sebagai kode QR (URI otpauth://)
3. Mensyaratkan kode TOTP valid sebelum pendaftaran dikonfirmasi
4. Menyimpan secret dalam keadaan terenkripsi saat disimpan (at rest)
5. Membangkitkan dan menampilkan 10 recovery code sekali pakai
6. Mengubah status faktor menjadi `ACTIVE`

**FR-MFA-003: Verifikasi TOTP**
- Menerima kode 6 digit
- Memvalidasi terhadap jendela waktu saat ini dan ±1 (jendela 30 detik; mengizinkan selisih jam 30 detik)
- Menolak kode yang telah dipakai sebelumnya dalam jendela waktu yang sama (pencegahan replay)
- Melacak kegagalan TOTP berturut-turut dan menerapkan kebijakan lockout

**FR-MFA-004: SMS OTP**
- Membangkitkan kode numerik 6 digit acak kriptografis
- Menyimpan OTP dalam bentuk hash dengan masa berlaku (default: 5 menit)
- Dikirim lewat `SendSecureMessage` (gRPC) ke Notification (§6.2); kode tidak pernah dimuat di event Kafka maupun log
- Sekali pakai; dibatalkan saat digunakan atau kedaluwarsa
- Batas laju: 3 pengiriman OTP per jendela 10 menit per identitas
- Kanal pengiriman: SMS atau WhatsApp, dipilih pengguna. Keduanya mengirim kredensial yang sama: pengiriman baru di salah satu kanal membatalkan OTP sebelumnya, batas laju dihitung gabungan, dan tipe faktor tetap `SMS_OTP`

**FR-MFA-005: Pendaftaran FIDO2/WebAuthn**
- Mengikuti spesifikasi W3C WebAuthn Level 2
- Mendukung autentikator platform dan roaming
- Menyimpan public key kredensial, credential ID, dan AAGUID
- Menginisialisasi counter ke 0 saat pendaftaran
- Mensyaratkan flag user presence (UP); secara opsional flag user verification (UV)
- Faktor premium: untuk pengguna korporasi, lisensi MFA Premium diperiksa sebelum pendaftaran dimulai (§6.2). Tidak berlisensi → `ERR-MFA-012`; Product License tidak tersedia → `ERR-MFA-013`
- Security key yang sudah terdaftar tetap dapat dipakai setelah lisensi berakhir; hanya pendaftaran baru yang ditolak

**FR-MFA-006: Verifikasi FIDO2/WebAuthn**
- Membangkitkan challenge sisi server (minimum 16 byte acak)
- Memvalidasi: rpIdHash, flags (UP wajib), counter (harus > counter tersimpan)
- Memvalidasi client data JSON: challenge cocok, origin cocok, type adalah `webauthn.get`
- Memperbarui counter tersimpan saat verifikasi berhasil

**FR-MFA-007: Pemulihan MFA**
- 10 recovery code per faktor (8 karakter alfanumerik, disimpan dalam bentuk hash)
- Setiap kode bersifat sekali pakai
- Ketika tersisa kurang dari 3 kode, pengguna diminta membangkitkan ulang
- Penggunaan recovery code memancarkan event `MFARecoveryCodeUsed`

**FR-MFA-008: Siklus Hidup Pendaftaran MFA**
Status: `PENDING` → `ACTIVE` → `DISABLED` atau `REVOKED`

**FR-MFA-009: Penegakan Kebijakan MFA**
Kebijakan tingkat korporasi dapat mewajibkan MFA. Jika wajib dan pengguna belum memiliki faktor aktif, mereka harus mendaftar sebelum menyelesaikan login, lewat langkah `ENROLL_MFA` (FR-LOGIN-007).

## 8.3 Manajemen Sesi

**FR-SESSION-001: Pembuatan Sesi**
Setelah autentikasi berhasil, buat `AuthenticationSession` dengan session ID unik, referensi identitas, referensi perangkat, AAL, timestamp, idle timeout, absolute expiry, dan status `ACTIVE`.

**FR-SESSION-002: Kedaluwarsa Sesi**
Baik idle timeout maupun absolute timeout ditegakkan secara independen. Nilainya ditentukan per client saat sesi dibuat, berdasarkan endpoint login yang dipanggil, dan disimpan di `idle_timeout_secs` serta `absolute_expires_at`:

| Client | Idle timeout | Absolute timeout |
|---|---|---|
| Corporate Portal, Bank Administration Portal (web) | 15 menit | 8 jam |
| Mobile Approval (`/auth/mobile/login`) | 24 jam | 7 hari |

Sesi Mobile Approval yang panjang hanya aman karena aplikasi dikunci dengan PIN/biometrik (FR-SESSION-006). Kedaluwarsa dievaluasi secara lazy (saat refresh token) dan eager (background sweeper).

- **Lazy:** sebelum menerbitkan token baru, refresh menolak sesi yang `last_activity_at + idle_timeout_secs` atau `absolute_expires_at`-nya sudah lewat, lalu menandai sesi `EXPIRED`.
  - **Ambang sisa minimum:** refresh juga ditolak bila sisa waktu menuju `absolute_expires_at` kurang dari ambang minimum (default: 30 detik, dapat dikonfigurasi). Sesi langsung ditandai `EXPIRED` dengan alasan `SESSION_EXPIRED_ABSOLUTE`, alih-alih menerbitkan Access Token yang hampir seketika kedaluwarsa (lihat FR-TOKEN-001).
- **Eager:** sweeper berkala menandai `EXPIRED` setiap sesi `ACTIVE` yang sudah melewati salah satu batas, termasuk sesi yang client-nya tidak pernah kembali.
- **Pencabutan Access Token saat kedaluwarsa:** setiap kali sesi ditandai `EXPIRED` (lazy maupun eager), `jti` Access Token terakhir sesi tersebut (`current_at_jti`) ditambahkan ke daftar pencabutan Redis dengan TTL = sisa masa berlakunya (sama seperti FR-TOKEN-005). Dengan begitu Access Token tidak tetap berlaku hingga 15 menit setelah sesinya berakhir.
- Setiap kedaluwarsa menerbitkan `SessionRevoked` dengan alasan `SESSION_EXPIRED_IDLE` atau `SESSION_EXPIRED_ABSOLUTE` (§13.5).

**FR-SESSION-003: Pencabutan Sesi**
Dapat dicabut seketika melalui: logout yang diprakarsai pengguna, force logout oleh admin, atau peristiwa keamanan. Pencabutan langsung membatalkan seluruh Refresh Token terkait.

**FR-SESSION-004: Kueri Sesi**
Pengguna terautentikasi dapat melihat daftar sesi aktif miliknya. Bank Administrator dapat melihat jumlah sesi aktif dan mencabut seluruh sesi identitas mana pun (FR-LOGIN-008).

**FR-SESSION-005: Pembaruan Aktivitas Sesi**
Pada setiap keberhasilan refresh access token, perbarui `last_activity_at` untuk mereset penghitung idle timeout.

Pemanggilan API dengan Access Token diverifikasi di API Gateway dan **tidak** memperbarui `last_activity_at`; satu-satunya sinyal aktivitas adalah refresh. Karena idle timeout (15 menit) sama dengan masa berlaku Access Token (15 menit), client wajib melakukan **refresh proaktif**:

- Client me-refresh sebelum Access Token kedaluwarsa, pada ±80% masa berlakunya (default: menit ke-12), bukan menunggu Access Token kedaluwarsa atau respons `ERR-TOKEN-004`.
- Refresh proaktif hanya dilakukan bila ada aktivitas pengguna (input/navigasi UI) sejak refresh terakhir. Bila tidak ada aktivitas, client tidak me-refresh sehingga sesi berakhir oleh idle timeout sebagaimana mestinya; timer atau polling di latar belakang tidak boleh dihitung sebagai aktivitas.
- Pada portal web, refresh dilakukan oleh BFF (Next.js untuk Corporate Portal, Laravel untuk Bank Administration Portal). Halaman di peramban hanya mendeteksi aktivitas pengguna dan memanggil BFF; halaman tidak pernah menerima token (§16.7). Pada Mobile Approval, refresh dilakukan setiap kali app lock dibuka (FR-SESSION-006) dan secara proaktif selama aplikasi berada di foreground. Dengan idle timeout 24 jam, approver cukup membuka aplikasi sekali sehari agar sesinya tetap hidup.

**FR-SESSION-006: App Lock Mobile Approval (PIN & Biometrik)**
App lock menggantikan login ulang yang sering pada Mobile Approval; app lock **tidak** menggantikan MFA, yang tetap wajib pada setiap login penuh.

- **Onboarding wajib:** setelah login penuh pertama (kata sandi + MFA) di sebuah perangkat, aplikasi menampilkan onboarding app lock sebelum layar utama:
  1. Membuat PIN aplikasi 6 digit (wajib). PIN berupa urutan atau pengulangan (mis. `123456`, `111111`) ditolak.
  2. Mengaktifkan biometrik (Face ID / sidik jari): ditawarkan, opsional, dan dapat diaktifkan belakangan dari pengaturan. PIN tetap menjadi cadangan bila biometrik gagal.
  Bila pengguna keluar sebelum PIN selesai dibuat, aplikasi tidak menyimpan Refresh Token, sehingga pengguna harus login penuh lagi saat membuka aplikasi berikutnya. Melewati langkah biometrik tidak membatalkan onboarding.
- **Penyimpanan Refresh Token:** di secure storage platform (iOS Keychain / Android Keystore, berbasis hardware bila tersedia) dengan kontrol akses yang mewajibkan app lock dibuka sebelum token dapat dibaca. Refresh Token tidak pernah disimpan sebagai teks biasa.
- **Kapan app lock diminta:** saat aplikasi dibuka (cold start) dan saat kembali dari background setelah ≥ 5 menit (dapat dikonfigurasi).
- **PIN salah:** setelah 5 kali salah berturut-turut, aplikasi menghapus Refresh Token dan data sesi lokal; pengguna harus login penuh dan mengulang onboarding. Sesi di server berakhir oleh idle timeout, atau dapat dicabut pengguna dari daftar sesi (FR-SESSION-004).
- **Perubahan biometrik:** bila data biometrik perangkat berubah (mis. sidik jari baru ditambahkan), platform membatalkan kunci biometrik; pengguna membuka dengan PIN lalu mengaktifkan ulang biometrik.
- **Lupa PIN:** login penuh (kata sandi + MFA) lalu membuat PIN baru; data sesi lokal lama dihapus.
- **Batasan Fase 1:** PIN dan biometrik diverifikasi secara lokal di perangkat; server tidak dapat membuktikan bahwa app lock benar-benar aktif. Penguatannya (device-bound key yang hanya bisa dipakai setelah app lock dibuka dan menandatangani setiap refresh, atau app attestation) masuk F-001.

**FR-SESSION-007: Respons terhadap Event Identity**
Authentication mengonsumsi event Identity secara idempoten (`processed_events`) dan menindaklanjutinya dalam < 1 menit sejak event dipublikasikan:

| Event | Tindakan |
|---|---|
| `identity.IdentitySuspended` | Cabut seluruh sesi dan refresh token identitas (alasan `IDENTITY_SUSPENDED`); `current_at_jti` ke daftar pencabutan; invalidasi cache `IdentityRef` |
| `identity.IdentityDeactivated` | Seperti di atas (alasan `IDENTITY_DEACTIVATED`), lalu hapus kredensial, faktor MFA, dan perangkat terdaftar; untuk API client, cabut seluruh `client_secret` |
| `identity.IdentityReactivated` | Invalidasi cache; lockout tidak dibuka |
| `identity.CorporateIdentitiesSuspended` | Cabut sesi seluruh identitas korporasi tersebut per batch (alasan `CORPORATE_SUSPENDED`); invalidasi cache korporasi |
| `identity.CorporateIdentitiesReactivated` | Invalidasi cache korporasi |
| `identity.ContactVerified` | Invalidasi cache kontak; OTP berikutnya ke kontak baru |
| `identity.IdentityCreated` | FR-PWD-008 (manusia) atau FR-TOKEN-008 (API client) |

Cache `IdentityRef` di Redis diberi namespace `corporate_id` agar dapat diinvalidasi per korporasi sekaligus.

## 8.4 Manajemen Perangkat

**FR-DEVICE-001: Registrasi Perangkat**
Menangkap sidik jari perangkat saat login. Mencocokkan dengan perangkat terdaftar yang ada. Jika tidak ada yang cocok, daftarkan perangkat baru secara otomatis.

**FR-DEVICE-002: Peringatan Perangkat Baru**
Memancarkan event `NewDeviceDetected` pada perangkat yang tidak dikenali. Notification Context mengirimkan peringatan keamanan kepada pengguna.

**FR-DEVICE-003: Perangkat Tepercaya**
Pengguna dapat menandai perangkat sebagai Trusted. Kepercayaan memiliki masa berlaku (default: 30 hari). Perangkat tepercaya dapat memenuhi syarat untuk frekuensi step-up MFA yang lebih rendah sesuai kebijakan.

**FR-DEVICE-004: Pencabutan Perangkat**
Pengguna atau administrator dapat mencabut sebuah perangkat. Pencabutan langsung membatalkan seluruh sesi yang terkait dengan perangkat tersebut.

**FR-DEVICE-005: Daftar Perangkat**
Pengguna terautentikasi dapat melihat seluruh perangkat terdaftar dan mencabut salah satunya.

## 8.5 Manajemen Kata Sandi

**FR-PWD-001: Kebijakan Kata Sandi** (dapat dikonfigurasi per korporasi)
- Panjang minimum: 12 karakter
- Harus memuat: huruf besar, huruf kecil, angka, karakter khusus
- Panjang maksimum: 128 karakter (pencegahan DoS)
- Daftar blokir kata sandi umum (minimum 100.000 entri)
- Username dan company code tidak boleh terkandung di dalam kata sandi

**FR-PWD-002: Riwayat Kata Sandi**
Mencegah penggunaan ulang N kata sandi terakhir (default: 12). Entri riwayat hanya menyimpan hash.

**FR-PWD-003: Kedaluwarsa Kata Sandi**
Default: 90 hari (bank admin), 180 hari (pengguna korporasi). Peringatan pada 14, 7, 3, dan 1 hari sebelum kedaluwarsa. Saat kedaluwarsa, pengguna dipaksa mengubah kata sandi sebelum mengakses sumber daya terlindungi.

**FR-PWD-004: Lupa Kata Sandi**
1. Pengguna mengirimkan `company_code` dan `username`; sistem selalu mengembalikan respons yang sama, termasuk ketika korporasi tidak dikenal (mencegah enumerasi korporasi maupun pengguna)
2. Jika identitas ada: bangkitkan token reset sekali pakai berumur pendek (TTL 60 menit)
3. Mengirim tautan reset lewat `SendSecureMessage` (gRPC) ke Notification dengan `purpose = PASSWORD_RESET` (§6.2), lalu memancarkan `PasswordResetRequested` tanpa token untuk audit. Pengiriman dijalankan di latar setelah respons dikembalikan, agar profil waktu respons identik baik identitas ditemukan maupun tidak

- **Realm bank:** Bank Administrator memakai `/auth/admin/password/forgot` dengan `username` saja, dan identitasnya dicari dengan `realm = BANK`. `/auth/password/forgot` hanya untuk realm korporasi, sehingga jalur publik tidak dapat memicu email ke Bank Administrator.
- **Alamat tautan:** disusun dari konfigurasi per realm (Corporate Portal atau Bank Administration Portal), tidak pernah dari header atau body request. Bentuknya `https://<portal>/password/reset#token=<token>`. Bagian setelah `#` tidak dikirim peramban ke server, sehingga token tidak masuk log akses.

**FR-PWD-005: Reset Kata Sandi (melalui Reset Token)**
1. Memvalidasi token (ada, belum kedaluwarsa, belum dipakai, dan realm-nya cocok dengan pemanggil)
2. Memvalidasi kata sandi baru terhadap kebijakan dan riwayat
3. Memperbarui hash kata sandi; menandai token sebagai terpakai; mengisi ulang `password_expires_at` menurut FR-PWD-003; menghapus `force_password_change` dan `force_password_change_by`
4. Mencabut seluruh sesi aktif
5. Memancarkan `PasswordResetCompleted`

- **Realm token:** token realm bank hanya diterima dari `bank-admin-bff`; token realm korporasi hanya dari `corporate-portal-bff` atau request anonim. Bila tidak cocok, hasilnya `ERR-PWD-011`, token tidak ditandai terpakai, dan kejadiannya dicatat di log keamanan.
- **Setelah reset:** tidak ada sesi atau token yang diterbitkan. Pengguna login seperti biasa dan tetap melewati MFA atau penyiapan akun (FR-LOGIN-007).
- **Akun terkunci:** reset tidak membuka kunci akun (FR-LOGIN-004).
- **Token kedaluwarsa tanpa dipakai:** kata sandi dan masa berlakunya tidak berubah.

**FR-PWD-006: Ubah Kata Sandi (Terautentikasi)**
1. Memverifikasi kata sandi saat ini
2. Memvalidasi kata sandi baru terhadap kebijakan dan riwayat
3. Memperbarui hash; menambahkan kata sandi lama ke riwayat
4. Mencabut sesi lain (dapat dikonfigurasi; default: cabut semua kecuali sesi saat ini)
5. Memancarkan `PasswordChanged`

**FR-PWD-007: Reset Kata Sandi yang Diprakarsai Admin**
Bank Administrator dapat memaksa reset kata sandi untuk identitas mana pun kecuali dirinya sendiri, lewat `POST /auth/admin/users/{identity_id}/force-password-change` (FR-LOGIN-008). Pengguna harus menetapkan kata sandi baru pada login berikutnya.
- Menetapkan `force_password_change = TRUE`; kata sandi saat ini tetap dapat dipakai untuk login (US-007); login berikutnya mengembalikan `SETUP_REQUIRED` dengan langkah `CHANGE_PASSWORD` (FR-LOGIN-007)
- Memancarkan `AdminInitiatedPasswordReset` (sekali; tindakan berulang saat flag sudah aktif tidak memancarkan event baru)
- Menyimpan identity admin pemicu di `force_password_change_by`
- Perubahan kata sandi berikutnya memancarkan `PasswordChanged` dengan `change_type = FORCED`, `force_reason = ADMIN_RESET`, dan `forced_by` = admin pemicu; setelah itu `force_password_change` dan `force_password_change_by` dikosongkan

**FR-PWD-008: Kata Sandi Awal**
Dipicu event `identity.IdentityCreated` (PRD Identity §13.3) untuk principal manusia: CORPORATE_USER dan CORPORATE_ADMIN baru (termasuk daftar admin dari onboarding korporasi) serta BANK_ADMINISTRATOR.
1. Consumer idempoten: bila kredensial untuk `identity_id` sudah ada, event diabaikan.
2. Bangkitkan kata sandi acak 16 karakter (CSPRNG) yang memenuhi FR-PWD-001.
3. Simpan kredensial (Argon2id) dengan `force_password_change = TRUE`, `force_reason = INITIAL`, dan `password_expires_at` = sekarang + 72 jam.
4. Kirim lewat `SendSecureMessage` (gRPC) ke Notification dengan `purpose = INITIAL_CREDENTIAL`; Notification mengambil email tujuan dari Identity (`GetContactPoints`). Kata sandi tidak pernah ditulis ke log, event, atau basis data dalam bentuk polos. Pengiriman dicoba ulang dengan backoff; kegagalan permanen dicatat dan di-alert.
5. Memancarkan `InitialCredentialIssued` (tanpa kata sandi).

Aturan login dengan kata sandi awal:
- Login pertama mewajibkan ganti kata sandi sebelum token penuh diterbitkan (langkah `CHANGE_PASSWORD`, FR-LOGIN-007). `PasswordChanged` dipancarkan dengan `change_type = FORCED` dan `force_reason = INITIAL`.
- Kata sandi awal yang melewati 72 jam tidak dapat dipakai untuk login. Pengguna memakai Lupa Kata Sandi (FR-PWD-004) yang mengirim tautan reset ke email yang sama.
- Setelah ganti kata sandi, pengguna memverifikasi nomor ponselnya lewat langkah `VERIFY_PHONE` (FR-LOGIN-007; PRD Identity FR-CONTACT-004) sebelum pendaftaran MFA. Pendaftaran SMS OTP hanya memakai nomor ponsel berstatus VERIFIED dari Identity.

## 8.6 Manajemen Token

**FR-TOKEN-001: Struktur Access Token**
JWT (RFC 7519); algoritma penandatanganan per fase mengikuti FR-TOKEN-002. Klaim: `iss`, `sub` (identity_id), `aud`, `iat`, `exp` (default 15 menit, dan tidak pernah melewati `absolute_expires_at` sesi: `exp = min(iat + 15 menit, absolute_expires_at)`), `jti`, `session_id`, `aal`, `amr`, `device_id`, `roles`, `corporate_id`. Klaim `amr` (RFC 8176) berisi metode autentikasi yang dipakai pada sesi: kata sandi → `pwd`, `TOTP` → `otp`, `SMS_OTP` (kanal SMS maupun WhatsApp) → `sms`, `FIDO2` → `hwk`, `PASSKEY` → `swk`, kode pemulihan → `otp`, ditambah `mfa` bila lebih dari satu faktor dipakai. Nilainya diambil dari sesi, sehingga tetap sama setelah refresh. Token client credentials (FR-TOKEN-008) memiliki `amr` kosong (`[]`). Klaim `roles` (array string) diambil dari Authority lewat `GetRoles` setiap kali Access Token diterbitkan, termasuk saat refresh, dan kosong bila panggilan itu gagal; penggunaannya dibatasi §16.3.

`expires_in` pada response dihitung dari `exp - iat` (detik), bukan konstanta 900, agar jadwal refresh proaktif client (FR-SESSION-005) mengikuti masa berlaku yang sebenarnya. Bila `absolute_expires_at - iat` di bawah ambang sisa minimum (FR-SESSION-002), token tidak diterbitkan.

**FR-TOKEN-002: Penandatanganan Access Token**
Bertahap (lihat §16.3):
- **Fase 1 — HS256.** Secret acak minimum 32 byte (256-bit), hanya dipegang Auth Module dan API Gateway (satu-satunya verifier JWT pada Fase 1). Layanan hilir lain tidak memverifikasi JWT sendiri; bila butuh status token, gunakan introspeksi (FR-TOKEN-006). Header `kid` wajib. Rotasi secret setiap 90 hari atau segera saat insiden.
- **Fase 2 — RS256** (RSA minimum 2048-bit; RSA 4096-bit lebih disukai). Kunci publik di `/.well-known/jwks.json`. Rotasi kunci setiap 90 hari. Kunci privat berada di HSM/Vault (F-011).

**FR-TOKEN-003: Refresh Token**
Opak, acak kriptografis (minimum 32 byte). Hanya hash SHA-256 yang disimpan di sisi server. Terikat pada sesi: `expires_at` Refresh Token mengikuti `absolute_expires_at` sesinya (8 jam untuk web, 7 hari untuk Mobile Approval; FR-SESSION-002) dan tidak pernah melewatinya. Refresh Token ikut batal seketika saat sesinya berakhir, apa pun penyebabnya: kedaluwarsa idle atau absolut, logout pengguna, force logout admin, perubahan atau reset kata sandi, pencabutan perangkat, peristiwa keamanan, maupun deteksi penggunaan ulang token (FR-TOKEN-004). Seluruh token dalam family-nya dicabut, dan token yang dikirim setelahnya ditolak. Penyimpanan di Mobile Approval mengikuti FR-SESSION-006.

**FR-TOKEN-004: Rotasi Refresh Token**
Saat penukaran: validasi token, validasi sesi, tandai token lama sebagai `USED`, bangkitkan token baru, terbitkan Access Token baru.
**Identitas client:** untuk portal web, diambil dari `X-Consumer-Username` seperti saat login (FR-LOGIN-001a), bukan dari body request. Request anonim (`X-Anonymous-Consumer: true`) adalah Mobile Approval, yang mengirim `client_id`, dengan batasan BR-013.
**Pencocokan client:** sebelum status token diperiksa, identitas client dicocokkan dengan `client_id` yang tersimpan pada Refresh Token. Request anonim selalu dianggap `mobile-approval`, apa pun `client_id` yang dikirim. Request anonim untuk token portal web, atau request BFF untuk token milik client lain, ditolak dengan `ERR-TOKEN-001` tanpa menukar token maupun mengubah status token dan sesi; kejadiannya dicatat di log keamanan.
**Deteksi penggunaan ulang:** Jika token berstatus `USED` dikirimkan, cabut seluruh token family dan sesi terkait. Memancarkan `RefreshTokenFamilyCompromised`.

**FR-TOKEN-005: Pencabutan Token**
Endpoint RFC 7009.
- **Access Token:** `jti` ditambahkan ke daftar pencabutan di Redis dengan TTL = sisa masa berlaku. API Gateway dan introspeksi memeriksa daftar ini; `jti` yang terdaftar ditolak (introspeksi mengembalikan `active` = `false`). Entri hilang otomatis saat token kedaluwarsa.
- **Refresh Token:** status token diubah menjadi `REVOKED` (`revoked_at` diisi) di PostgreSQL. Family-nya ikut `REVOKED`, sesi terkait dicabut, dan `current_at_jti` sesi ditambahkan ke daftar pencabutan.
- Sesuai RFC 7009, token yang tidak dikenal atau sudah dicabut tetap mengembalikan sukses.

**FR-TOKEN-006: Introspeksi Token**
Endpoint RFC 7662. Resource server mengirimkan token; menerima status aktif dan klaimnya.

**FR-TOKEN-007: Endpoint JWKS** *(Fase 2)*
Mempublikasikan kunci publik penandatanganan di `/.well-known/jwks.json` (RFC 7517). Tidak tersedia pada Fase 1 karena HS256 tidak memiliki kunci publik.

**FR-TOKEN-008: Client Credentials dan `client_secret` API Client**
API client didaftarkan dan dikelola siklus hidupnya oleh Identity (PRD Identity FR-CLIENT-001); Authentication memegang secret-nya.
- **Saat `IdentityCreated` (`API_CLIENT`):** buat catatan kredensial client berstatus `PENDING_ISSUE`, tanpa secret.
- **Tanpa maker-signer:** penerbitan dan rotasi secret cukup oleh satu admin korporasi, karena pendaftaran client-nya sudah melalui maker-signer di Identity dan secret hanya terlihat oleh admin yang menerbitkannya.
- **Penerbitan secret:** admin korporasi memanggil `POST /api/v1/auth/clients/{client_id}/secret` (§11.7). Syarat: token AAL2, client milik korporasi pemanggil dan berstatus ACTIVE, serta izin `auth.client_secret.issue` dari Authority (`CheckPermission`, diperiksa langsung, tanpa cache). Server membangkitkan secret 32 byte acak, menyimpan hash SHA-256-nya (secret berentropi tinggi, sehingga hashing lambat tidak diperlukan), dan mengembalikan secret sekali di respons. Secret tidak dapat dibaca ulang dan tidak pernah dikirim lewat email, Notification, atau Kafka.
- **Rotasi:** memanggil endpoint yang sama saat secret sudah ada menghasilkan secret baru; secret lama tetap berlaku 24 jam (dapat dikonfigurasi) lalu dicabut. Maksimal dua secret aktif per client.
- **Penerbitan token:** `POST /api/v1/auth/oauth/token` dengan `grant_type=client_credentials` dan kredensial client via HTTP Basic. Authentication memanggil `resolveClient`; `NOT_FOUND` atau `effective_status` ≠ ACTIVE → `ERR-CLIENT-001`. Secret salah → `ERR-CLIENT-001` (generik). IP sumber (IP client tepercaya dari API Gateway) di luar `ip_allowlist` yang tidak kosong → `ERR-CLIENT-002`. Access Token: `sub` = `identity_id` client, `corporate_id`, `aud` = Public API, `roles` dari Authority (kosong untuk API client pada MVP), masa berlaku 15 menit, tanpa Refresh Token.
- Memancarkan `ClientSecretIssued` / `ClientSecretRotated` (tanpa secret). Suspensi dan penonaktifan mengikuti FR-SESSION-007.

## 8.7 Aturan Bisnis

**BR-003: MFA Wajib untuk Bank Administrator**
MFA selalu wajib untuk Bank Administrator dan tidak dapat dinonaktifkan lewat kebijakan.

**BR-013: Batasan Penggunaan `client_id`**
`client_id` yang diklaim sendiri hanya boleh dipakai untuk kebutuhan non-keamanan: kebijakan TTL Refresh Token, label `aud`, dan audit. Nilai ini tidak pernah menjadi penentu tunggal keputusan MFA wajib atau kebijakan sesi.

---

# 9. User Story & Kriteria Penerimaan

## US-001: Login Standar
**Sebagai** Corporate User, **saya ingin** masuk menggunakan Company Code, Username, dan kata sandi, **agar** saya dapat mengakses Corporate Portal.

**Kriteria Penerimaan:**
- Kredensial valid mengembalikan Access Token dan Refresh Token dalam waktu 3 detik
- Kredensial tidak valid mengembalikan galat generik (tanpa membedakan company code/username/kata sandi)
- `company_code` yang tidak dikenal mengembalikan galat dan waktu respons yang identik dengan kata sandi salah
- `username` yang sama di dua korporasi berbeda me-resolve ke identitas yang berbeda dan tidak saling memengaruhi
- Permintaan tanpa `company_code` dari klien korporasi ditolak dengan 400
- 5 kegagalan berturut-turut dalam 15 menit memicu penguncian akun; penguncian terbatas pada satu identitas dan tidak memengaruhi `username` sama di korporasi lain
- Setiap percobaan dicatat dalam log audit beserta company code, username, IP, user agent, dan timestamp

## US-002: Login dengan MFA Wajib
**Sebagai** Bank Administrator, **saya ingin** menyelesaikan MFA setelah memasukkan kata sandi, **agar** akun istimewa saya terlindungi oleh faktor kedua.

**Kriteria Penerimaan:**
- Kata sandi benar + kebijakan MFA aktif → sistem menerbitkan MFA challenge token (bukan access token penuh)
- Kode TOTP valid → Access Token penuh dengan AAL2
- Sesi MFA kedaluwarsa (jendela 10 menit) → tantangan MFA ditolak; pengguna harus mengulang login
- Tidak ada faktor MFA aktif + MFA wajib → pengguna diarahkan ke pendaftaran lewat penyiapan akun (FR-LOGIN-007)

## US-003: Pemulihan dari Penguncian Akun
**Sebagai** pengguna yang terkunci sementara, **saya ingin** dibuka kuncinya secara otomatis setelah periode penguncian, **agar** saya dapat melanjutkan akses tanpa campur tangan administrator.

**Kriteria Penerimaan:**
- Penguncian sementara dibuka otomatis setelah durasi yang dikonfigurasi
- Penguncian permanen memerlukan tindakan administrator
- Penghitung percobaan gagal direset saat kunci dibuka
- Peristiwa pembukaan kunci dicatat dalam log audit

## US-004: Pendaftaran TOTP
**Sebagai** Corporate User, **saya ingin** mendaftarkan aplikasi autentikator saya, **agar** akun saya terlindungi oleh faktor kedua.

**Kriteria Penerimaan:**
- Kode QR ditampilkan dengan URI provisioning OTP yang valid
- Pendaftaran hanya dikonfirmasi dengan mengirimkan kode TOTP valid dari QR tersebut
- 10 recovery code sekali pakai ditampilkan saat pendaftaran berhasil
- Recovery code dapat digunakan jika perangkat hilang

## US-005: Registrasi FIDO2
**Sebagai** Bank Administrator, **saya ingin** mendaftarkan security key, **agar** saya terlindungi dari serangan phishing.

**Kriteria Penerimaan:**
- Alur registrasi FIDO2 dimulai dari pengaturan keamanan
- Sistem menantang key dengan challenge acak yang dibangkitkan server
- Respons yang berhasil menyimpan kunci publik dan mengaktifkan faktor
- Faktor muncul dalam daftar faktor MFA aktif
- Pengguna korporasi tanpa lisensi MFA Premium ditolak (`ERR-MFA-012`) dan tetap dapat memakai faktor lain

## US-006: Lupa Kata Sandi
**Sebagai** pengguna yang lupa kata sandinya, **saya ingin** meresetnya melalui tautan email, **agar** saya dapat memperoleh kembali akses.

**Kriteria Penerimaan:**
- Mengirim kombinasi company code/username apa pun selalu menampilkan "jika akun tersebut ada, Anda akan menerima email"
- Tautan reset bersifat sekali pakai dan berlaku selama 60 menit
- Kata sandi baru harus memenuhi kebijakan kata sandi
- Seluruh sesi lain dibatalkan setelah reset
- Bank Administrator cukup mengisi username dan menerima tautan ke Bank Administration Portal
- Setelah reset, login berikutnya tidak meminta ganti kata sandi lagi
- Tautan reset yang kedaluwarsa tanpa dipakai tidak mengubah kata sandi yang berlaku

## US-007: Pemaksaan Ubah Kata Sandi oleh Admin
**Sebagai** Bank Administrator, **saya ingin** memaksa pengguna mengubah kata sandinya pada login berikutnya.

**Kriteria Penerimaan:**
- Pengguna tetap dapat login dengan kata sandi saat ini setelah tindakan admin
- Pengguna diarahkan ke layar ubah kata sandi sebelum mengakses sumber daya apa pun
- Pengguna tidak dapat melewati pemaksaan perubahan tersebut
- Tindakan dicatat dalam log audit

## US-008: Peringatan Perangkat Baru
**Sebagai** Corporate User, **saya ingin** menerima peringatan ketika akun saya login dari perangkat baru.

**Kriteria Penerimaan:**
- Login dari sidik jari perangkat yang belum terdaftar → notifikasi keamanan dalam 60 detik
- Notifikasi memuat nama perangkat, IP, dan perkiraan lokasi
- Pengguna dapat mencabut perangkat baru langsung dari notifikasi

## US-009: Dasbor Manajemen Sesi
**Sebagai** Corporate User, **saya ingin** melihat dan mengelola seluruh sesi aktif saya.

**Kriteria Penerimaan:**
- Daftar sesi aktif beserta nama perangkat, aktivitas terakhir, dan IP
- Setiap sesi individual dapat dicabut
- Pencabutan langsung membatalkan token terkait
- Sesi saat ini teridentifikasi dengan jelas

## US-010: Onboarding App Lock Mobile Approval
**Sebagai** Mobile Approver, **saya ingin** membuka aplikasi dengan biometrik atau PIN, **agar** saya tidak perlu login dengan kata sandi dan MFA setiap kali akan menyetujui transaksi.

**Kriteria Penerimaan:**
- Setelah login pertama di perangkat, onboarding app lock tampil sebelum layar utama dan tidak dapat dilewati
- Pembuatan PIN 6 digit wajib; PIN berupa urutan atau pengulangan ditolak
- Aktivasi biometrik ditawarkan dan dapat dilewati; dapat diaktifkan belakangan dari pengaturan
- Bila pengguna keluar sebelum PIN selesai dibuat, sesi tidak disimpan dan pengguna harus login penuh saat membuka aplikasi berikutnya
- Setelah onboarding, membuka aplikasi hanya meminta biometrik/PIN selama sesi masih berlaku (maks. 7 hari, atau 24 jam tanpa membuka aplikasi)
- 5 kali PIN salah berturut-turut menghapus sesi lokal dan mewajibkan login penuh

## US-011: Penyiapan Akun pada Login Pertama
**Sebagai** pengguna baru, **saya ingin** menyelesaikan kata sandi, verifikasi ponsel, dan MFA dalam satu alur, **agar** akun saya langsung aman dan siap dipakai.

**Kriteria Penerimaan:**
- Login dengan kata sandi awal → `SETUP_REQUIRED` dan tidak ada Access Token maupun Refresh Token
- Langkah yang dikirim di luar urutan ditolak dengan `ERR-SETUP-002` beserta langkah yang tersisa
- Setelah semua langkah selesai, sesi terbit tanpa login ulang; sesi yang mendaftarkan MFA memiliki AAL2
- Berhenti setelah ganti kata sandi, lalu login lagi dengan kata sandi baru → alur berlanjut dari verifikasi ponsel
- `setup_token` yang melewati 30 menit, sudah selesai, atau dikirim client lain → `ERR-SETUP-001`

## US-012: Membuka Kunci Akun Pengguna
**Sebagai** Bank Administrator, **saya ingin** membuka akun pengguna yang terkunci, **agar** pengguna dapat bekerja kembali.

**Kriteria Penerimaan:**
- Akun yang terkunci permanen dapat login lagi setelah dibuka, dengan kata sandi yang sama
- Membuka kunci akun sendiri ditolak dengan `ERR-ADM-004`
- Akun yang tidak terkunci menghasilkan `ERR-ADM-005`
- Percobaan keempat dalam 24 jam ditolak dengan `ERR-ADM-006` beserta `retry_after`
- Akun yang disuspensi tetap tidak dapat login setelah kuncinya dibuka
- Pelaku dan alasannya tercatat, dan pengguna menerima pemberitahuan

---

# 10. Arsitektur

## 10.1 Gaya Arsitektur
Mengikuti §2 Konvensi Platform: Hexagonal Architecture + Clean Architecture, dengan lapisan `domain`, `usecase`, `repository`, dan `delivery`. Nama service: `auth-service`.

```
┌────────────────────────────────────────────────────────────────────┐
│                    Authentication Service                          │
│                                                                    │
│  ┌──────────────┐    ┌────────────────────────────────────────┐   │
│  │   Delivery   │    │                Usecase                 │   │
│  │  (Inbound)   │───▶│               Layer                    │   │
│  │              │    │   (Use Cases / Application Services)   │   │
│  │              │    └────────────────┬───────────────────────┘   │
│  │ - REST API   │                     │                            │
│  │   (chi)      │                     │                            │
│  │ - gRPC (antar│    ┌────────────────▼───────────────────────┐   │
│  │   service &  │    │                                        │   │
│  │   streaming) │    │                                        │   │
│  │ - Event      │    │               Domain                   │   │
│  │   Consumer   │    │                Layer                   │   │
│  └──────────────┘    │   (Aggregates, Domain Services,        │   │
│                      │    Repositories [Ports], Events)       │   │
│  ┌──────────────┐    └────────────────┬───────────────────────┘   │
│  │  Repository  │                     │                            │
│  │  (Outbound)  │◀───────────────────┘                            │
│  │              │                                                  │
│  │ - PostgreSQL │                                                  │
│  │ - Redis      │                                                  │
│  │ - Kafka      │                                                  │
│  │ - Vault      │                                                  │
│  │ - Identity   │                                                  │
│  │   Client     │                                                  │
│  └──────────────┘                                                  │
└────────────────────────────────────────────────────────────────────┘
```

## 10.2 Tumpukan Teknologi

Mengikuti §3 Konvensi Platform. Pemakaian khusus Modul Autentikasi:

| Lapisan | Pemakaian |
|---|---|
| Redis 7 | Cache sesi panas, daftar pencabutan token, dan penghitung rate limit (§10.3) |
| HashiCorp Vault | Kunci penandatanganan Access Token (FR-TOKEN-002; HSM dan Transit pada Fase 2) |
| Kontrak gRPC | Package `probopass.auth.v1` di `probopass` |

## 10.3 Desain Statelessness

Seluruh container bersifat stateless. State dieksternalisasi:
- **State sesi** → PostgreSQL + Redis (Redis meng-cache sesi yang aktif/hot)
- **Daftar pencabutan token** → Redis (TTL menyesuaikan masa berlaku token)
- **State refresh token** → PostgreSQL (durabel)
- **Kunci penandatanganan** → Vault (diambil saat startup, di-cache di memori)
- **Penghitung rate limit** → Redis

## 10.4 Pola Outbox dan Inbox

Mengikuti §9 Konvensi Platform (`kingler/pkg/platform/outbox` dan `inbox`). Kafka record key diisi `identity_id` agar urutan event per identitas terjaga; bila `identity_id` null (mis. `LoginFailed` saat resolusi pengenal gagal), key dikosongkan.

## 10.5 Strategi Transport API: REST sebagai Default, gRPC untuk Antar Service dan Streaming

Aturan transport, kontrak, dan port mengikuti §4 Konvensi Platform. Bagian ini hanya memuat hal khusus Modul Autentikasi.

### 10.5.1 Pemakaian Transport

- Seluruh endpoint di §11 adalah REST, di bawah `/api/v1/auth`.
- gRPC hanya untuk RPC internal antar service (`probopass.auth.v1.InternalAuthService`) dan `service` streaming, yang dipisah satu sama lain. Kandidatnya di §10.5.3.

### 10.5.2 Server gRPC

Server gRPC tidak dijalankan sampai RPC pertama di §10.5.3 dirilis (§4.3 Konvensi Platform). Hingga saat itu, Modul Autentikasi hanya membuka port REST.

### 10.5.3 Kandidat RPC gRPC (Ilustratif)

Daftar berikut **bukan komitmen scope** rilis ini; hanya contoh kebutuhan yang membenarkan pemakaian gRPC:

| Pola | Kandidat RPC | Konsumen | Kegunaan |
|---|---|---|---|
| Unary (antar service) | `ForceLogout` | Fraud Context | Perintah logout paksa atas seluruh sesi principal ketika terdeteksi fraud (command masuk dari Fraud, lihat §6) |
| Unary (antar service) | `LockAccount` | Fraud Context | Penguncian akun atas instruksi Fraud Context |
| Server streaming | `WatchSessionRevocations` | Service konsumen stream (Fase 2, F-013), API Gateway | Mendorong notifikasi pencabutan sesi/token (logout paksa dari Fraud Context, pencabutan oleh pengguna) secara real-time tanpa polling |
| Server streaming | `WatchMfaChallenge` | Service konsumen stream (Fase 2, F-013) | Menunggu hasil persetujuan push MFA dari aplikasi Mobile Approval tanpa long-polling |
| Client streaming | `BulkRevokeSessions` | Ditunda — belum ada konsumen pada Fase 1 | Mengunggah daftar sesi/pengguna dalam jumlah besar untuk dicabut, dibalas satu ringkasan hasil. Diimplementasikan saat Bank Administration Portal membutuhkan pencabutan massal; konsumennya BFF portal tersebut |
| Bidirectional streaming | `ValidateTokens` | API Gateway | Kanal validasi/introspeksi token berlatensi rendah yang berumur panjang, mengurangi overhead per-request |

### 10.5.4 Keamanan dan Penanganan Galat Transport

Otorisasi pemanggil mengikuti §5 Konvensi Platform; penanganan galat gRPC, pengelolaan stream, dan observabilitas mengikuti §8 Konvensi Platform.

- **Port REST** — hanya Kong. BFF dan Mobile Approval memanggil seluruh endpoint lewat Kong.
- **Port gRPC** — setiap RPC hanya untuk konsumen yang tercantum untuknya di §10.5.3 (aturan desain, §5.2 Konvensi Platform).
- **Endpoint terautentikasi** membaca konteks pengguna dari `X-Authenticated-User` (§6 Konvensi Platform), sama seperti service lain.

**Route Kong dengan kredensial client BFF** (§5.3 Konvensi Platform):

| Route | Plugin | Consumer yang diizinkan |
|---|---|---|
| `POST /api/v1/auth/login` | `basic-auth` + `acl` | `corporate-portal-bff` |
| `POST /api/v1/auth/admin/login`, `POST /api/v1/auth/admin/password/forgot` | `basic-auth` + `acl` | `bank-admin-bff` |
| `POST /api/v1/auth/mfa/verify`, `POST /api/v1/auth/token/refresh`, `POST /api/v1/auth/setup/*`, `POST /api/v1/auth/password/reset` | `basic-auth` dengan consumer `anonymous` | Kedua BFF; request tanpa kredensial (Mobile Approval) diteruskan sebagai anonim |

Auth Service membaca `X-Consumer-Username` hanya di route di atas. `POST /api/v1/auth/oauth/token` dan `POST /api/v1/auth/token/introspect` tidak memakai `basic-auth` Kong: kredensial di sana milik API client dan Kong sendiri, dan diverifikasi Auth Service (FR-TOKEN-008, §11.2).

---

# 11. Desain REST API

Kontrak respons (envelope sukses, galat RFC 7807, status HTTP, field string, dan katalog kode respons) mengikuti §7 Konvensi Platform. Seluruh API diversikan di bawah `/api/v1/auth`.

- **Pengecualian status HTTP khusus modul ini:** `ERR-SESSION-002` dan `ERR-TOKEN-004` (diverifikasi lewat introspeksi token di API gateway) memakai status HTTP asli, di samping pengecualian umum di §7.1 Konvensi Platform.
- **Data tambahan galat:** mis. `lockout_type` dirender di dalam objek `data`.
- **Katalog:** katalog error dan `code_client` yang lengkap belum ditulis; sampai saat itu, kode yang berlaku adalah yang tercantum pada tiap endpoint di bagian ini.

---

## 11.1 API Login

Login sekarang terbagi ke **tiga endpoint terpisah**, satu per client pemanggil, masing-masing dengan mekanisme berbeda untuk membuktikan identitas client (lihat FR-LOGIN-001 & FR-LOGIN-001a):

| Endpoint | Pemanggil | Identitas client dibuktikan via |
|---|---|---|
| `POST /api/v1/auth/login` | BFF Corporate Portal (server Next.js), lewat Kong | Kredensial client BFF (`Authorization: Basic`), diverifikasi Kong; Auth membaca `X-Consumer-Username`. Tidak menerima field `client_id` di body. |
| `POST /api/v1/auth/admin/login` | BFF Bank Administration Portal (Laravel), lewat Kong; portal hanya dapat dijangkau dari VPN | Kredensial client BFF (`Authorization: Basic`), diverifikasi Kong; Auth membaca `X-Consumer-Username`. Tidak menerima field `client_id` di body. Tidak menerima `company_code` — resolusi selalu di realm internal bank. |
| `POST /api/v1/auth/mobile/login` | Aplikasi Mobile Approval (native, dari luar lewat API Gateway) | Field `client_id` yang diklaim sendiri — **tidak terautentikasi**. Lihat BR-013 untuk batasan penggunaannya. |

**IP client:** setiap pemanggil port REST wajib mengirim IP pengguna akhir di header `X-Client-IP` sesuai aturan §16.9. IP inilah yang dipakai untuk rate limit, audit, dan sinyal risiko.

### POST /api/v1/auth/login

**Request:**
```json
{
  "company_code": "ACME01",
  "username": "john.smith",
  "password": "S3cur3P@ssword!",
  "device_fingerprint": {
    "user_agent": "Mozilla/5.0...",
    "screen_resolution": "1920x1080",
    "timezone": "Asia/Jakarta",
    "language": "en-US",
    "platform": "Win32"
  }
}
```

**Response 200 — MFA tidak diperlukan:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "authentication_result": "COMPLETED",
    "access_token": "eyJhbGciOiJSUzI1NiIsInR...",
    "token_type": "Bearer",
    "expires_in": "900",
    "refresh_token": "dGhpcyBpcyBhIHNlY3...",
    "session_id": "sess_01H9XZ7K2...",
    "aal": "AAL1"
  }
}
```

**Response 200 — Penyiapan akun diperlukan** (`data`, FR-LOGIN-007):
```json
{
  "authentication_result": "SETUP_REQUIRED",
  "setup_token": "setup_4Kp9...",
  "setup_expires_in": "1800",
  "pending_steps": ["CHANGE_PASSWORD", "VERIFY_PHONE", "ENROLL_MFA"]
}
```

**Response 200 — MFA diperlukan:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "authentication_result": "MFA_REQUIRED",
    "mfa_session_token": "mfa_sess_7Xyz...",
    "mfa_session_expires_in": "600",
    "available_factors": ["TOTP", "SMS_OTP"],
    "masked_phone": "+62-***-****-7890"
  }
}
```

**Response 200 (code: ERR-REQUEST-003):** `company_code` tidak ada, atau format pengenal tidak valid.
**Response 200 (code: ERR-LOGIN-001):** Galat generik kredensial tidak valid — dikembalikan secara identik untuk company code tidak dikenal, username tidak dikenal, dan kata sandi salah.
**Response 200 (code: ERR-LOGIN-003):** Akun terkunci. Hanya dikembalikan setelah kata sandi diverifikasi benar; menyertakan `lockout_type` dan `locked_until` (string kosong untuk `PERMANENT`) di dalam `data`. Kata sandi salah pada akun terkunci tetap `ERR-LOGIN-001`.
**Response 429 (code: ERR-RATE-001):** Terkena rate limit (menyertakan `retry_after`, dalam detik).

**Verifikasi caller:** Endpoint ini hanya menerima request dari BFF Corporate Portal (server Next.js), dibuktikan dengan kredensial client `corporate-portal-bff` yang diverifikasi Kong (`basic-auth` + `acl`), bukan dari isi body. Identitas client yang terverifikasi inilah yang dipakai server untuk kebijakan sesi bersamaan dan klaim `aud` di JWT — lihat FR-LOGIN-001a.

### POST /api/v1/auth/admin/login

**Request:**
```json
{
  "username": "admin.jane",
  "password": "S3cur3P@ssword!",
  "device_fingerprint": {
    "user_agent": "Mozilla/5.0...",
    "screen_resolution": "1920x1080",
    "timezone": "Asia/Jakarta",
    "language": "en-US",
    "platform": "Win32"
  }
}
```

Tidak ada field `company_code`. Bank Administrator tidak dimiliki korporasi mana pun, dan resolusi selalu terjadi di realm internal bank karena endpoint ini memang khusus untuk itu.

**Response 200 — MFA diperlukan / penyiapan akun diperlukan:** sama seperti `/auth/login` di atas. `COMPLETED` tidak pernah dikembalikan endpoint ini, karena MFA selalu wajib (BR-003).
**Response 200 (code: ERR-LOGIN-001):** Galat generik kredensial tidak valid.
**Response 200 (code: ERR-LOGIN-003):** Akun terkunci. Hanya dikembalikan setelah kata sandi diverifikasi benar; menyertakan `lockout_type` dan `locked_until` di dalam `data`.
**Response 429 (code: ERR-RATE-001):** Terkena rate limit.

**Catatan MFA:** Untuk identity Bank Administrator, MFA selalu wajib (BR-003) — baik karena identity itu sendiri berstatus Bank Administrator di Identity Context, maupun karena request masuk lewat endpoint ini. Keduanya sengaja redundan (defense-in-depth, BR-013), bukan salah satunya dianggap cukup sendirian.

**Verifikasi caller:** Endpoint ini hanya menerima request dari BFF Bank Administration Portal (Laravel), dibuktikan dengan kredensial client `bank-admin-bff` yang diverifikasi Kong (`basic-auth` + `acl`). Klaim `aud` dan kebijakan sesi Bank Administrator ditentukan dari identitas tersebut. Panggilan API terautentikasi dari BFF juga melewati Kong, yang berperan sebagai verifier JWT (§16.3).

**Batas jaringan:** Portal tetap hanya dapat diakses dari jaringan internal (VPN). Pembatasan ini dan MFA wajib di atas berlaku sebagai tambahan atas verifikasi caller.

**Penyimpanan token:** Access Token dan Refresh Token disimpan di sesi sisi server Laravel dan tidak pernah dikirim ke peramban (§16.7).

### POST /api/v1/auth/mobile/login

**Request:**
```json
{
  "company_code": "ACME01",
  "username": "john.smith",
  "password": "S3cur3P@ssword!",
  "device_fingerprint": {
    "user_agent": "Mozilla/5.0...",
    "screen_resolution": "1920x1080",
    "timezone": "Asia/Jakarta",
    "language": "en-US",
    "platform": "Win32"
  },
  "client_id": "mobile-approval"
}
```

Response sama seperti `/auth/login`. `client_id` di sini **tidak terautentikasi** — cuma dipakai untuk kebutuhan non-keamanan (kebijakan TTL refresh token, label `aud`, audit) dan bukan penentu tunggal keputusan MFA-wajib/kebijakan sesi (BR-013). Kandidat pengerasan lebih lanjut: PKCE atau app attestation (§16.1).

### POST /api/v1/auth/mfa/otp/sms

Memicu pengiriman kode OTP (untuk faktor `SMS_OTP`) via SMS. Dipanggil saat `available_factors` pada respons login berisi `SMS_OTP` dan user memilih menerima kode lewat SMS.

**Request:**
```json
{
  "mfa_session_token": "mfa_sess_7Xyz..."
}
```

**Response 200:** Respons sukses standar dengan `data` `{}` — kode terkirim.
**Response 200 (code: ERR-MFA-004):** `mfa_session_token` tidak valid/kedaluwarsa.
**Response 200 (code: ERR-MFA-011):** Tidak ada nomor telepon terdaftar; channel OTP tidak tersedia.
**Response 429 (code: ERR-MFA-008):** Terlalu banyak permintaan OTP (limit dihitung gabungan dengan `/mfa/otp/wa`, lihat catatan di bawah).

### POST /api/v1/auth/mfa/otp/wa

Memicu pengiriman kode OTP yang sama via WhatsApp, sebagai alternatif kanal dari `/mfa/otp/sms`.

**Request:**
```json
{
  "mfa_session_token": "mfa_sess_7Xyz..."
}
```

**Response 200:** Respons sukses standar dengan `data` `{}` — kode terkirim.
**Response 200 (code: ERR-MFA-004):** `mfa_session_token` tidak valid/kedaluwarsa.
**Response 200 (code: ERR-MFA-011):** Tidak ada nomor telepon terdaftar; channel OTP tidak tersedia.
**Response 429 (code: ERR-MFA-008):** Terlalu banyak permintaan OTP (limit dihitung gabungan dengan `/mfa/otp/sms`).

**Catatan `/mfa/otp/sms` dan `/mfa/otp/wa`:** Kedua endpoint mengirim kode OTP yang **sama** (satu kredensial, dua kanal pengiriman) — memicu salah satunya akan menggantikan OTP pending dari kanal lainnya (hanya kode yang paling terakhir dikirim yang valid), dan rate limit "maksimal 3x per 10 menit" (`ERR-MFA-008`) dihitung gabungan lintas kedua endpoint per `identity_id`, supaya user tidak bisa mem-bypass limit dengan bergantian kanal. Saat verifikasi, `factor_type` yang dikirim ke `/mfa/verify` tetap `SMS_OTP` untuk kedua kanal — kanal pengiriman transparan terhadap proses verifikasi (lihat FR-MFA-004).

### POST /api/v1/auth/mfa/verify

**Request:**
```json
{
  "mfa_session_token": "mfa_sess_7Xyz...",
  "factor_type": "TOTP",
  "code": "482931"
}
```

**Response 200:** Respons sukses standar dengan `data` berisi access token penuh (sama seperti `/auth/login` dengan `authentication_result` `COMPLETED`) dan `aal: "AAL2"`. Bila kata sandi masih harus diganti, `data` berisi `SETUP_REQUIRED` seperti pada `/auth/login`, dengan `pending_steps` `["CHANGE_PASSWORD"]` (FR-LOGIN-007).
**Response 200 (code: ERR-MFA-001):** Kode MFA tidak valid.
**Response 200 (code: ERR-MFA-002):** Kode MFA sudah pernah dipakai.
**Response 200 (code: ERR-LOGIN-004):** MFA session token tidak valid, atau dikirim oleh client yang berbeda dari client saat login.
**Response 200 (code: ERR-MFA-004):** MFA session sudah kedaluwarsa.

**Verifikasi caller:** identitas client disimpan di state sesi MFA saat login dan dicocokkan sebelum kode diperiksa. Request anonim (Mobile Approval) untuk sesi MFA portal web, atau request BFF untuk sesi MFA milik client lain, ditolak dengan `ERR-LOGIN-004` tanpa memeriksa kode maupun mengubah state sesi MFA; kejadiannya dicatat di log keamanan.

### Penyiapan Akun: /api/v1/auth/setup/*

Dipakai setelah respons `SETUP_REQUIRED` (FR-LOGIN-007). Setiap request membawa `setup_token` di body; BFF juga mengirim kredensial client-nya seperti pada `/mfa/verify`. Kecuali `/setup/complete` dan yang disebutkan lain, respons sukses berisi `pending_steps` yang tersisa.

| Endpoint | Request (selain `setup_token`) | Isi `data` tambahan | Galat khusus |
|---|---|---|---|
| `POST /api/v1/auth/setup/password` | `new_password` | — | `ERR-PWD-001..009` |
| `POST /api/v1/auth/setup/phone/send` | — | `masked_phone` | `ERR-CONTACT-003` (`retry_after`) |
| `POST /api/v1/auth/setup/phone/verify` | `code` | — | `ERR-CONTACT-001`, `ERR-CONTACT-002`, `ERR-CONTACT-004` |
| `POST /api/v1/auth/setup/mfa/enroll` | `factor_type` (`TOTP` atau `SMS_OTP`) | TOTP: `enrollment_id`, `otpauth_uri`, `qr_code_data_url`, `expires_in` | — |
| `POST /api/v1/auth/setup/mfa/confirm` | `enrollment_id`, `code` | `factor_id`, `recovery_codes` (larik berisi 10) | `ERR-MFA-001` |
| `POST /api/v1/auth/setup/complete` | — | Sama dengan login `COMPLETED` | `ERR-SETUP-002` bila masih ada langkah |

| Kode | Arti |
|---|---|
| `ERR-SETUP-001` | `setup_token` tidak sah, kedaluwarsa, sudah selesai, atau dikirim client lain; pengguna mengulang login |
| `ERR-SETUP-002` | Langkah tidak sesuai urutan atau masih ada yang tersisa; `data.pending_steps` berisi langkah yang belum selesai |

Kedua kode berlaku di seluruh endpoint di atas dan memakai HTTP 200.

- **Kata sandi:** kata sandi lama tidak diminta lagi karena baru saja diverifikasi. Sesi lain milik identitas dicabut dan `PasswordChanged` dipancarkan dengan `change_type` `FORCED`.
- **Ponsel:** kode dibuat, dikirim, dan diperiksa Identity (`SendPhoneVerification`, `VerifyPhone`); kode `ERR-CONTACT-*` diteruskan apa adanya.
- **`SMS_OTP`:** langsung aktif saat `/setup/mfa/enroll`, karena kepemilikan ponselnya baru dibuktikan pada langkah sebelumnya. Kanal SMS atau WhatsApp dipilih setiap kali login. Faktor ini tidak memerlukan `/setup/mfa/confirm`.
- **`TOTP`:** aktif setelah `/setup/mfa/confirm`. Recovery code hanya ditampilkan sekali.
- **FIDO2:** tidak tersedia di alur ini; didaftarkan dari pengaturan keamanan setelah login.
- **Pemeriksaan client:** `setup_token` dari client yang berbeda ditolak tanpa mengubah state dan dicatat di log keamanan.

### POST /api/v1/auth/logout

**Header:** `Authorization: Bearer <access_token>`
**Request:** `{ "refresh_token": "..." }`
**Response 200:** Respons sukses standar dengan `data` `{}`.

## 11.2 API Token

### POST /api/v1/auth/token/refresh

**Request (dari BFF Corporate Portal atau BFF Bank Administration Portal):** `{ "refresh_token": "..." }` — BFF mengirim kredensial client yang sama seperti saat login (`Authorization: Basic`); Auth membaca identitas client dari `X-Consumer-Username`, bukan field body (FR-TOKEN-004).
**Request (dari Mobile Approval):** `{ "refresh_token": "...", "client_id": "mobile-approval" }`
**Response 200:** Respons sukses standar dengan `data` berisi access token baru + refresh token baru.
**Response 200 (code: ERR-TOKEN-003, penggunaan ulang terdeteksi):** Seluruh sesi dicabut; pesan galat menunjukkan adanya anomali keamanan; `code_client: "05"` (klien wajib membersihkan sesi dan redirect ke login).
**Response 200 (code: ERR-TOKEN-001/ERR-TOKEN-002):** Refresh token tidak valid, kedaluwarsa, sudah dicabut, atau milik client lain (`ERR-TOKEN-001`, FR-TOKEN-004); `code_client: "05"`.

### POST /api/v1/auth/token/revoke (RFC 7009)

**Request:** `{ "token": "...", "token_type_hint": "refresh_token" }`
**Response:** Selalu 200 (mencegah enumerasi): respons sukses standar dengan `data` `{}`.

### POST /api/v1/auth/token/introspect (RFC 7662)

**Header:** `Authorization: Basic <client_id:client_secret>`
**Request:** `{ "token": "...", "token_type_hint": "access_token" }`

**Response 200 — Aktif:**
```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {
    "active": "true",
    "sub": "identity_01H9XZ...",
    "iss": "https://auth.bank.com",
    "aud": ["corporate-portal"],
    "iat": "1719720000",
    "exp": "1719720900",
    "jti": "token_abc123...",
    "session_id": "sess_01H9XZ7K2...",
    "aal": "AAL2",
    "amr": ["pwd", "otp", "mfa"],
    "device_id": "dev_xyz789...",
    "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "roles": ["payment_maker"]
  }
}
```

**Response 200 — Tidak aktif:** respons sukses standar dengan `"data": { "active": "false" }`.

Seluruh field bertipe string, termasuk `active`, `iat`, dan `exp`, dan klaim introspeksi berada di dalam `data`, bukan di level atas. Keduanya berbeda dari RFC 7662 (boolean dan angka di level atas), sehingga verifier di API gateway harus membaca `data` dan mem-parse nilai tersebut; plugin introspeksi RFC 7662 bawaan tidak dapat dipakai tanpa penyesuaian.

### GET /.well-known/jwks.json *(Fase 2)*

Mengembalikan kunci publik penandatanganan saat ini dan sebelumnya dalam format JWK Set.

## 11.3 API MFA

### GET /api/v1/auth/mfa/factors
Menampilkan daftar faktor MFA yang terdaftar untuk pengguna terautentikasi.

### POST /api/v1/auth/mfa/totp/enroll
Mengembalikan `enrollment_id`, `otpauth_uri`, `qr_code_data_url`, `expires_in`.

### POST /api/v1/auth/mfa/totp/confirm
Mengonfirmasi pendaftaran; mengembalikan `factor_id`, `status`, `recovery_codes` (larik berisi 10).

### POST /api/v1/auth/mfa/fido2/register/begin
Mengembalikan `enrollment_id` dan `public_key_credential_creation_options`.
**Response 200 (code: ERR-MFA-012):** Korporasi tidak memiliki lisensi MFA Premium.
**Response 200 (code: ERR-MFA-013):** Lisensi tidak dapat diperiksa saat ini; dapat dicoba ulang.

### POST /api/v1/auth/mfa/fido2/register/complete
Menerima respons attestation WebAuthn. Mengembalikan `factor_id`, `status`.

### DELETE /api/v1/auth/mfa/factors/{factor_id}
Mencabut sebuah faktor MFA. Memerlukan autentikasi ulang.

## 11.4 API Perangkat

### GET /api/v1/auth/devices
Menampilkan daftar perangkat terdaftar beserta status kepercayaan, terakhir terlihat, dan IP registrasi.

### PATCH /api/v1/auth/devices/{device_id}
Memperbarui nama perangkat atau status kepercayaan.

### DELETE /api/v1/auth/devices/{device_id}
Mencabut perangkat dan seluruh sesi terkait. Mengembalikan respons sukses standar dengan `data` `{}`.

## 11.5 API Kata Sandi

### POST /api/v1/auth/password/change
**Request:** `{ "current_password": "...", "new_password": "..." }`
**Response 200:** Respons sukses standar dengan `data` `{}`.
**Response 200 (code: ERR-PWD-010):** Kata sandi saat ini salah.
**Response 200 (code: ERR-PWD-001..009):** Kata sandi baru melanggar kebijakan.

### POST /api/v1/auth/password/forgot
**Request:** `{ "company_code": "ACME01", "username": "john.smith" }`
**Response:** Selalu 200 dengan respons sukses standar dan `data` `{}` — termasuk ketika `company_code` tidak dikenal (mencegah enumerasi akun). Pesan generik ada di `detail`.

### POST /api/v1/auth/admin/password/forgot
**Request:** `{ "username": "rina.bank" }`. Body yang memuat `company_code` ditolak dengan 400, seperti pada `/auth/admin/login`.
**Response:** Sama seperti `/auth/password/forgot`, ada atau tidaknya akun.

**Verifikasi caller:** Hanya menerima kredensial client `bank-admin-bff` yang diverifikasi Kong (§10.5.4).

### POST /api/v1/auth/password/reset
**Request:** `{ "reset_token": "...", "new_password": "..." }`
**Response 200:** Respons sukses standar dengan `data` `{}`.
**Response 200 (code: ERR-PWD-011/012/013):** Reset token tidak valid (termasuk bila realm-nya tidak cocok dengan pemanggil), sudah dipakai, atau kedaluwarsa.
**Response 200 (code: ERR-PWD-001..009):** Kata sandi baru melanggar kebijakan.

## 11.6 API Sesi

### GET /api/v1/auth/sessions
Menampilkan daftar sesi aktif beserta nama perangkat, timestamp, IP, dan AAL.

### DELETE /api/v1/auth/sessions/{session_id}
Mencabut sesi tertentu (tidak dapat mencabut sesi saat ini melalui endpoint ini).

Logout paksa oleh Bank Administrator ada di §11.8.

## 11.7 API Client Credentials

### POST /api/v1/auth/oauth/token
Hanya melalui API Gateway publik (FR-TOKEN-008).
**Header:** `Authorization: Basic <client_id:client_secret>`
**Request:** `{ "grant_type": "client_credentials" }`
**Response 200:** `data` berisi `access_token`, `token_type` (`Bearer`), `expires_in`, `scope` (field standar OAuth; berisi `roles` token, dipisah spasi).
**Response 200 (code: ERR-CLIENT-001):** Client tidak dikenal, tidak aktif, atau secret salah (tidak dibedakan).
**Response 200 (code: ERR-CLIENT-002):** IP sumber tidak termasuk daftar yang diizinkan.

### POST /api/v1/auth/clients/{client_id}/secret
Dari BFF Corporate Portal, oleh admin korporasi pemilik client; token wajib AAL2.
**Request:** `{}`
**Response 200:** `data` berisi `client_id`, `client_secret` (hanya sekali ini), `issued_at`, dan `previous_secret_expires_at` (bila rotasi).
**Response 200 (code: ERR-CLIENT-003):** Client tidak ditemukan di korporasi pemanggil atau tidak aktif.
**Response 200 (code: ERR-CLIENT-004):** Diperlukan MFA (AAL2).
**Response 200 (code: ERR-CLIENT-005):** Tidak berwenang (ditolak Authority).

## 11.8 API Keamanan Akun (Bank Administrator)

Seluruh path berawalan `/api/v1/auth/admin/users/{identity_id}` dan hanya menerima token ber-`aud` Bank Administration Portal. Aturannya ada di FR-LOGIN-008.

| Method dan path | Fungsi | Izin | Galat khusus |
|---|---|---|---|
| `GET /security` | Status keamanan akun | `auth.admin.read` | `ERR-ADM-001` |
| `DELETE /sessions` | Logout paksa. Query wajib: `reason` | `auth.session.revoke` | `ERR-ADM-001`, `ERR-ADM-003`, `ERR-ADM-004` |
| `POST /force-password-change` | Wajib ganti kata sandi pada login berikutnya. Body: `reason` | `auth.password.force_change` | `ERR-ADM-001`, `ERR-ADM-003`, `ERR-ADM-004` |
| `POST /unlock` | Membuka kunci. Body: `reason` | `auth.account.unlock` | `ERR-ADM-001`, `ERR-ADM-003..006` |

`ERR-ADM-002`, `ERR-ADM-007`, dan `ERR-REQUEST-*` berlaku untuk semuanya. Seluruh kode memakai HTTP 200.

| Kode | Arti |
|---|---|
| `ERR-ADM-001` | Pengguna tidak ditemukan, belum memiliki kredensial, atau berupa API client |
| `ERR-ADM-002` | Tidak berwenang |
| `ERR-ADM-003` | Diperlukan MFA (AAL2) |
| `ERR-ADM-004` | Tidak dapat dilakukan pada akun sendiri |
| `ERR-ADM-005` | Akun tidak sedang terkunci |
| `ERR-ADM-006` | Batas buka kunci terlampaui; `data.retry_after` dalam detik |
| `ERR-ADM-007` | Pemeriksaan izin atau pengguna tidak tersedia; coba lagi |

### GET /api/v1/auth/admin/users/{identity_id}/security
**Response 200 (`data`):**
```json
{
  "identity_id": "5b1e0c1a-0001-4c1e-9a10-000000000001",
  "lockout_type": "PERMANENT",
  "locked_at": "2027-01-02T02:10:00Z",
  "locked_until": "",
  "password_expires_at": "2027-04-01T00:00:00Z",
  "force_password_change": "false",
  "mfa_factor_types": ["TOTP"],
  "active_session_count": "0"
}
```
`lockout_type` berisi `TEMPORARY`, `PERMANENT`, atau string kosong bila tidak terkunci.

### DELETE /api/v1/auth/admin/users/{identity_id}/sessions
`reason` dikirim sebagai query agar tidak bergantung pada body `DELETE`. Nilainya tidak ditulis ke log akses Kong maupun service.
**Response 200:** `data` berisi `revoked_session_count`.

### POST /api/v1/auth/admin/users/{identity_id}/force-password-change
**Request:** `{ "reason": "Permintaan unit keamanan" }`
**Response 200:** `data` berisi `force_password_change` (`"true"`).

### POST /api/v1/auth/admin/users/{identity_id}/unlock
**Request:** `{ "reason": "Pengguna menghubungi call center" }`
**Response 200:** `data` berisi `previous_lockout_type`.

---

# 12. Desain Basis Data

## 12.1 Prinsip Desain

- Skema relasional ternormalisasi (minimum 3NF)
- Tidak ada data sensitif dalam bentuk teks polos (kata sandi, secret OTP, nilai token di-hash atau dienkripsi)
- Hard delete disertai jejak audit (tanpa soft delete pada tabel yang sensitif terhadap keamanan)
- UUID sebagai primary key (mencegah enumerasi)
- Foreign key menegakkan integritas referensial

## 12.2 Definisi Tabel

### credentials

```sql
CREATE TABLE credentials (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id           UUID NOT NULL UNIQUE,
    password_hash         VARCHAR(255) NOT NULL,
    password_salt         VARCHAR(64) NOT NULL,
    password_algorithm    VARCHAR(32) NOT NULL DEFAULT 'argon2id',
    password_version      INT NOT NULL DEFAULT 1,
    password_created_at   TIMESTAMPTZ NOT NULL,
    password_expires_at   TIMESTAMPTZ,
    force_password_change BOOLEAN NOT NULL DEFAULT FALSE,
    force_password_change_by UUID,           -- identity admin yang memicu FR-PWD-007; NULL bila flag tidak aktif
    failed_attempt_count  INT NOT NULL DEFAULT 0,
    last_failed_at        TIMESTAMPTZ,
    lockout_status        VARCHAR(32) NOT NULL DEFAULT 'UNLOCKED',
    locked_at             TIMESTAMPTZ,
    locked_until          TIMESTAMPTZ,
    lockout_history_count INT NOT NULL DEFAULT 0, -- kumulatif seumur hidup; tidak pernah direset (FR-LOGIN-004)
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_credentials_identity_id ON credentials(identity_id);
CREATE INDEX idx_credentials_lockout_status ON credentials(lockout_status) WHERE lockout_status != 'UNLOCKED';
```

### password_history

```sql
CREATE TABLE password_history (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    credential_id  UUID NOT NULL REFERENCES credentials(id) ON DELETE CASCADE,
    password_hash  VARCHAR(255) NOT NULL,
    password_salt  VARCHAR(64) NOT NULL,
    algorithm      VARCHAR(32) NOT NULL,
    password_version INT NOT NULL DEFAULT 1,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_password_history_credential ON password_history(credential_id, created_at DESC);
```

### mfa_factors

```sql
CREATE TABLE mfa_factors (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id               UUID NOT NULL,
    factor_type               VARCHAR(32) NOT NULL,
    status                    VARCHAR(32) NOT NULL DEFAULT 'PENDING',
    display_name              VARCHAR(128),
    totp_secret_encrypted     VARCHAR(512),
    totp_algorithm            VARCHAR(16) DEFAULT 'SHA1',
    totp_digits               INT DEFAULT 6,
    totp_period               INT DEFAULT 30,
    phone_number_masked       VARCHAR(32),
    fido2_credential_id       BYTEA,
    fido2_public_key          BYTEA,
    fido2_aaguid              UUID,
    fido2_counter             BIGINT DEFAULT 0,
    fido2_user_present        BOOLEAN,
    fido2_user_verified       BOOLEAN,
    fido2_attestation_type    VARCHAR(64),
    enrolled_at               TIMESTAMPTZ,
    last_used_at              TIMESTAMPTZ,
    last_failed_at            TIMESTAMPTZ,
    failed_count              INT NOT NULL DEFAULT 0,
    created_at                TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at                TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_mfa_factors_identity ON mfa_factors(identity_id, status);
CREATE UNIQUE INDEX idx_mfa_fido2_credential ON mfa_factors(fido2_credential_id) WHERE fido2_credential_id IS NOT NULL;
```

### mfa_recovery_codes

```sql
CREATE TABLE mfa_recovery_codes (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    factor_id   UUID NOT NULL REFERENCES mfa_factors(id) ON DELETE CASCADE,
    code_hash   VARCHAR(255) NOT NULL,
    is_used     BOOLEAN NOT NULL DEFAULT FALSE,
    used_at     TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_mfa_recovery_codes_factor ON mfa_recovery_codes(factor_id, is_used);
```

### mfa_pending_otps

```sql
CREATE TABLE mfa_pending_otps (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id   UUID NOT NULL,
    factor_id     UUID REFERENCES mfa_factors(id),
    otp_hash      VARCHAR(255) NOT NULL,
    purpose       VARCHAR(32) NOT NULL,
    is_used       BOOLEAN NOT NULL DEFAULT FALSE,
    expires_at    TIMESTAMPTZ NOT NULL,
    attempt_count INT NOT NULL DEFAULT 0,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_mfa_otps_identity_purpose ON mfa_pending_otps(identity_id, purpose, is_used, expires_at);
```

### authentication_sessions

```sql
CREATE TABLE authentication_sessions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id         UUID NOT NULL,
    device_id           UUID REFERENCES registered_devices(id),
    status              VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    aal                 VARCHAR(8) NOT NULL DEFAULT 'AAL1',
    mfa_factors_used    JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_activity_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    idle_timeout_secs   INT NOT NULL DEFAULT 900,
    absolute_expires_at TIMESTAMPTZ NOT NULL,
    current_at_jti      VARCHAR(64),          -- jti Access Token terakhir yang diterbitkan untuk sesi ini; diperbarui saat login & refresh
    current_at_expires_at TIMESTAMPTZ,        -- exp Access Token tersebut; menentukan TTL entri daftar pencabutan
    revoked_at          TIMESTAMPTZ,
    revoke_reason       VARCHAR(64),
    creation_ip         INET NOT NULL,
    creation_user_agent TEXT
);
CREATE INDEX idx_sessions_identity_status ON authentication_sessions(identity_id, status) WHERE status = 'ACTIVE';
CREATE INDEX idx_sessions_device ON authentication_sessions(device_id) WHERE device_id IS NOT NULL;
CREATE INDEX idx_sessions_expires ON authentication_sessions(absolute_expires_at) WHERE status = 'ACTIVE';
CREATE INDEX idx_sessions_idle ON authentication_sessions(last_activity_at) WHERE status = 'ACTIVE';
```

### refresh_token_families

```sql
CREATE TABLE refresh_token_families (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id   UUID NOT NULL REFERENCES authentication_sessions(id),
    identity_id  UUID NOT NULL,
    status       VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    revoked_at   TIMESTAMPTZ,
    revoke_reason VARCHAR(64),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_rtf_session ON refresh_token_families(session_id);
CREATE INDEX idx_rtf_identity_status ON refresh_token_families(identity_id, status);
```

### refresh_tokens

```sql
CREATE TABLE refresh_tokens (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    family_id   UUID NOT NULL REFERENCES refresh_token_families(id) ON DELETE CASCADE,
    token_hash  VARCHAR(64) NOT NULL UNIQUE,
    status      VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    client_id   VARCHAR(128) NOT NULL,
    issued_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at  TIMESTAMPTZ NOT NULL,
    used_at     TIMESTAMPTZ,
    revoked_at  TIMESTAMPTZ,
    issuer_ip   INET
);
CREATE INDEX idx_refresh_tokens_hash ON refresh_tokens(token_hash);
CREATE INDEX idx_refresh_tokens_family ON refresh_tokens(family_id);
CREATE INDEX idx_refresh_tokens_expires ON refresh_tokens(expires_at) WHERE status = 'ACTIVE';
```

### registered_devices

```sql
CREATE TABLE registered_devices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id         UUID NOT NULL,
    fingerprint_hash    VARCHAR(64) NOT NULL,
    fingerprint_version INT NOT NULL DEFAULT 1,
    display_name        VARCHAR(128),
    user_agent          TEXT,
    trust_status        VARCHAR(32) NOT NULL DEFAULT 'REGISTERED',
    trust_expires_at    TIMESTAMPTZ,
    registered_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_seen_at        TIMESTAMPTZ,
    registration_ip     INET,
    revoked_at          TIMESTAMPTZ
);
CREATE INDEX idx_devices_identity ON registered_devices(identity_id, trust_status);
CREATE UNIQUE INDEX idx_devices_fingerprint ON registered_devices(identity_id, fingerprint_hash) WHERE trust_status != 'REVOKED';
```

### login_attempts

```sql
CREATE TABLE login_attempts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id         UUID,
    company_code_used   VARCHAR(64),
    username_used       VARCHAR(256) NOT NULL,
    outcome             VARCHAR(32) NOT NULL,
    failure_reason      VARCHAR(64),
    session_id          UUID REFERENCES authentication_sessions(id),
    device_id           UUID REFERENCES registered_devices(id),
    ip_address          INET NOT NULL,
    user_agent          TEXT,
    device_fingerprint  VARCHAR(64),
    attempted_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    mfa_factor_type     VARCHAR(32)
) PARTITION BY RANGE (attempted_at);

CREATE INDEX idx_login_attempts_identity ON login_attempts(identity_id, attempted_at DESC);
CREATE INDEX idx_login_attempts_company ON login_attempts(company_code_used, attempted_at DESC);
CREATE INDEX idx_login_attempts_ip ON login_attempts(ip_address, attempted_at DESC);
CREATE INDEX idx_login_attempts_outcome ON login_attempts(outcome, attempted_at DESC);
```

### password_reset_tokens

```sql
CREATE TABLE password_reset_tokens (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identity_id   UUID NOT NULL,
    realm         VARCHAR(16) NOT NULL,      -- CORPORATE / BANK
    token_hash    VARCHAR(64) NOT NULL UNIQUE,
    is_used       BOOLEAN NOT NULL DEFAULT FALSE,
    expires_at    TIMESTAMPTZ NOT NULL,
    used_at       TIMESTAMPTZ,
    requested_ip  INET,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_reset_tokens_hash ON password_reset_tokens(token_hash) WHERE NOT is_used;
CREATE INDEX idx_reset_tokens_expires ON password_reset_tokens(expires_at) WHERE NOT is_used;
```

### outbox

Skema mengikuti §9.1 Konvensi Platform. Kolom `key` diisi `identity_id` (§10.4). Tabel inbox `processed_events` mengikuti `kingler`.

## 12.3 Ringkasan Entity-Relationship

```
credentials (1) ─────────── (N) password_history
credentials (1) ─────────── (N) password_reset_tokens
mfa_factors (1) ─────────── (N) mfa_recovery_codes
mfa_factors (1) ─────────── (N) mfa_pending_otps
identity_id ─────────────── (N) mfa_factors
authentication_sessions (1) ─ (N) refresh_token_families
refresh_token_families (1) ── (N) refresh_tokens
registered_devices (1) ────── (N) authentication_sessions
authentication_sessions (1) ─ (N) login_attempts
```

---

# 13. Domain Event

Envelope mengikuti §9.5 Konvensi Platform, dengan `event_type` berprefiks `auth.` dan `source_service` `authentication-module`.

## 13.1 LoginSucceeded

**Makna Bisnis:** Principal berhasil membuktikan identitasnya. Seluruh langkah verifikasi yang dikonfigurasi telah selesai. Menjadi pemicu pembuatan sesi dan penerbitan token.
**Produsen:** CredentialAggregate
**Konsumen:** Audit, Fraud/Risk, Notification (peringatan perangkat baru)

```json
{
  "identity_id": "identity_01H9XZ...",
  "company_code": "ACME01",
  "session_id": "sess_01H9XZ...",
  "device_id": "dev_xyz789...",
  "is_new_device": false,
  "ip_address": "203.0.113.42",
  "user_agent": "Mozilla/5.0...",
  "aal": "AAL2",
  "mfa_factors_used": ["TOTP"],
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

## 13.2 LoginFailed

**Makna Bisnis:** Percobaan login tidak berhasil. Mendorong kebijakan lockout, deteksi fraud, dan pemberitahuan keamanan.
**Produsen:** CredentialAggregate
**Konsumen:** Audit, Fraud/Risk

```json
{
  "identity_id": "identity_01H9XZ...",
  "company_code": "ACME01",
  "failure_reason": "INVALID_CREDENTIALS",
  "failed_attempt_count": 3,
  "ip_address": "203.0.113.42",
  "user_agent": "Mozilla/5.0...",
  "device_fingerprint": "fp_hash_abc...",
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

`identity_id` bernilai null ketika resolusi pengenal gagal; `company_code` tetap diisi sebagaimana dikirimkan agar Fraud Context dapat mendeteksi penyisiran lintas korporasi.

Alasan kegagalan: `INVALID_CREDENTIALS`, `ACCOUNT_LOCKED`, `ACCOUNT_NOT_FOUND`, `UNKNOWN_COMPANY_CODE`, `INVALID_MFA_CODE`, `MFA_SESSION_EXPIRED`, `ACCOUNT_INACTIVE`

`UNKNOWN_COMPANY_CODE` bersifat internal: dicatat dalam event dan audit, tetapi tidak pernah tercermin dalam respons API (lihat FR-LOGIN-003).

## 13.3 AccountLocked

**Makna Bisnis:** Kredensial suatu identitas terkunci akibat pelanggaran kebijakan. Principal tidak lagi dapat melakukan autentikasi.
**Produsen:** CredentialAggregate
**Konsumen:** Audit, Fraud/Risk, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "lockout_type": "TEMPORARY",
  "locked_until": "2026-06-30T09:30:00Z",
  "trigger_ip": "203.0.113.42",
  "failed_attempt_count": 5,
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

Nilai `lockout_type`: `TEMPORARY`, `PERMANENT` (`locked_until` bernilai null). Ini adalah kontrak event publik; secara internal domain memakai `lockout_status` (`LOCKED_TEMPORARY`/`LOCKED_PERMANENT`) dan pemetaan `LOCKED_TEMPORARY → TEMPORARY`, `LOCKED_PERMANENT → PERMANENT` dilakukan saat event diserialisasi ke outbox — bukan di dalam domain.

## 13.4 SessionCreated

**Makna Bisnis:** Sesi autentikasi terverifikasi yang baru telah dibentuk.
**Produsen:** Aggregate AuthenticationSession
**Konsumen:** Audit

```json
{
  "session_id": "sess_01H9XZ...",
  "identity_id": "identity_01H9XZ...",
  "device_id": "dev_xyz789...",
  "aal": "AAL2",
  "ip_address": "203.0.113.42",
  "idle_timeout_secs": 900,
  "absolute_expires_at": "2026-06-30T17:00:00Z",
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

## 13.5 SessionRevoked

**Makna Bisnis:** Sesi aktif diakhiri secara sengaja. Seluruh token terkait menjadi tidak valid.
**Produsen:** Aggregate AuthenticationSession
**Konsumen:** Audit, layanan hilir (propagasi pencabutan)

```json
{
  "session_id": "sess_01H9XZ...",
  "identity_id": "identity_01H9XZ...",
  "revoke_reason": "USER_LOGOUT",
  "revoked_by": "identity_01H9XZ...",
  "occurred_at": "2026-06-30T10:00:00Z"
}
```

Alasan pencabutan: `USER_LOGOUT`, `ADMIN_FORCE_LOGOUT`, `PASSWORD_CHANGED`, `PASSWORD_RESET`, `DEVICE_REVOKED`, `SECURITY_EVENT`, `SESSION_EXPIRED_IDLE`, `SESSION_EXPIRED_ABSOLUTE`, `IDENTITY_SUSPENDED`, `IDENTITY_DEACTIVATED`, `CORPORATE_SUSPENDED`

## 13.6 PasswordChanged

**Makna Bisnis:** Pengguna berhasil mengubah kata sandinya. Sesi lain berpotensi terkompromi dan dicabut.
**Produsen:** CredentialAggregate
**Konsumen:** Audit, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "changed_by": "identity_01H9XZ...",
  "change_type": "FORCED",
  "force_reason": "ADMIN_RESET",
  "forced_by": "identity_admin01...",
  "sessions_revoked_count": 3,
  "occurred_at": "2026-06-30T10:00:00Z"
}
```

Tipe perubahan: `USER_INITIATED` (perubahan sukarela), `FORCED` (saat `force_password_change` aktif akibat `AdminInitiatedPasswordReset`, atau kata sandi telah kedaluwarsa).

| Field | Diisi bila | Nilai |
|---|---|---|
| `force_reason` | `change_type = FORCED` | `ADMIN_RESET` (flag `force_password_change` aktif, FR-PWD-007) atau `PASSWORD_EXPIRED` (`password_expires_at` terlewati), atau `INITIAL` (kata sandi awal, FR-PWD-008). Bila `ADMIN_RESET` dan `PASSWORD_EXPIRED` berlaku bersamaan, dipakai `ADMIN_RESET`. |
| `forced_by` | `force_reason = ADMIN_RESET` | Identity admin pemicu, diambil dari `force_password_change_by`; sama dengan `initiated_by` pada `AdminInitiatedPasswordReset` (§13.16) |

Untuk `USER_INITIATED`, kedua field dihilangkan. `changed_by` tetap berisi identity yang benar-benar menetapkan kata sandi baru.

## 13.7 PasswordResetRequested

**Makna Bisnis:** Alur reset kata sandi dimulai; tautan reset dikirim lewat `SendSecureMessage` (FR-PWD-004), bukan lewat event ini.
**Produsen:** CredentialAggregate
**Konsumen:** Audit, Fraud/Risk

**Catatan:** Token reset mentah maupun tautannya TIDAK pernah disertakan dalam payload event. `reset_token_id` hanya untuk korelasi audit; `notification_channel` mencatat kanal yang dipakai `SendSecureMessage`.

```json
{
  "identity_id": "identity_01H9XZ...",
  "reset_token_id": "token_abc...",
  "expires_at": "2026-06-30T11:00:00Z",
  "request_ip": "203.0.113.42",
  "notification_channel": "EMAIL",
  "occurred_at": "2026-06-30T10:00:00Z"
}
```

## 13.8 PasswordResetCompleted

**Makna Bisnis:** Kata sandi berhasil direset melalui alur swalayan (self-service). Seluruh sesi dicabut.
**Produsen:** CredentialAggregate
**Konsumen:** Audit, Notification

## 13.9 MFAEnabled / MFADisabled

**Makna Bisnis:** MFA diaktifkan atau dinonaktifkan. Terjadi perubahan postur keamanan.
**Produsen:** Aggregate MFAFactor
**Konsumen:** Audit, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "factor_id": "factor_abc123...",
  "factor_type": "TOTP",
  "action": "ENABLED",
  "performed_by": "identity_01H9XZ...",
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

## 13.10 DeviceRegistered

**Makna Bisnis:** Perangkat baru didaftarkan pada suatu identitas. Dapat mengindikasikan akses baru dari perangkat asing.
**Produsen:** Aggregate RegisteredDevice
**Konsumen:** Audit, Notification (peringatan keamanan), Fraud/Risk

```json
{
  "device_id": "dev_xyz789...",
  "identity_id": "identity_01H9XZ...",
  "display_name": "Chrome on Windows",
  "registration_ip": "203.0.113.42",
  "user_agent": "Mozilla/5.0...",
  "was_automatic": true,
  "occurred_at": "2026-06-30T09:00:00Z"
}
```

## 13.11 DeviceRevoked

**Makna Bisnis:** Perangkat dihapus. Seluruh sesi dari perangkat ini seketika menjadi tidak valid.
**Produsen:** Aggregate RegisteredDevice
**Konsumen:** Audit, Notification

## 13.12 RefreshTokenIssued

**Makna Bisnis:** Refresh Token baru diterbitkan. Merupakan token pertama dalam sebuah family baru (saat login).
**Produsen:** Aggregate RefreshTokenFamily
**Konsumen:** Audit

## 13.13 RefreshTokenRotated

**Makna Bisnis:** Refresh Token ditukar dengan yang baru melalui rotasi. Token sebelumnya telah terpakai.
**Produsen:** Aggregate RefreshTokenFamily
**Konsumen:** Audit

## 13.14 RefreshTokenFamilyCompromised

**Makna Bisnis:** Sebuah Refresh Token berstatus USED dikirimkan kembali — mengindikasikan kemungkinan pencurian token. Seluruh family dan sesi terkait segera dicabut. **Peristiwa kritis keamanan.**
**Produsen:** Aggregate RefreshTokenFamily
**Konsumen:** Audit (prioritas), Fraud/Risk, Notification (peringatan langsung ke pengguna)

```json
{
  "family_id": "rtf_xyz...",
  "session_id": "sess_01H9XZ...",
  "identity_id": "identity_01H9XZ...",
  "reused_token_id": "rt_abc123...",
  "suspicious_ip": "198.51.100.42",
  "tokens_revoked_count": 4,
  "occurred_at": "2026-06-30T11:00:00Z"
}
```

## 13.15 AccountUnlocked

**Makna Bisnis:** Penguncian kredensial suatu identitas telah dicabut — baik otomatis karena Temporary Lockout berakhir, maupun oleh administrator (command `UnlockAccount`). Principal dapat kembali melakukan autentikasi.
**Produsen:** CredentialAggregate
**Konsumen:** Audit, Fraud/Risk, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "unlocked_by": "identity_admin01...",
  "unlock_source": "ADMIN",
  "reason": "Pengguna menghubungi call center",
  "approval_reference": null,
  "previous_lockout_type": "PERMANENT",
  "occurred_at": "2026-06-30T12:00:00Z"
}
```

`unlock_source` berisi `AUTOMATIC`, `ADMIN`, atau `EMERGENCY` (FR-LOGIN-008). `unlocked_by` bernilai null untuk pembukaan otomatis dan darurat; `reason` bernilai null untuk pembukaan otomatis; `approval_reference` hanya terisi untuk pembukaan darurat. Notification hanya memberi tahu pengguna untuk `ADMIN` dan `EMERGENCY`. Untuk pembukaan otomatis, `occurred_at` adalah nilai `locked_until` (momen kunci benar-benar berakhir), bukan waktu terdeteksinya. `lockout_history_count` tidak berubah oleh pembukaan kunci. `previous_lockout_type` memakai nilai dan pemetaan yang sama dengan `lockout_type` pada AccountLocked (§13.3).

## 13.16 AdminInitiatedPasswordReset

**Makna Bisnis:** Administrator mewajibkan suatu identitas mengganti kata sandinya pada login berikutnya (FR-PWD-007). Kata sandi saat ini belum dibatalkan.
**Produsen:** CredentialAggregate
**Konsumen:** Audit, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "initiated_by": "identity_admin01...",
  "reason": "Permintaan unit keamanan",
  "occurred_at": "2026-06-30T12:00:00Z"
}
```

## 13.17 InitialCredentialIssued

**Makna Bisnis:** Kata sandi awal dibangkitkan dan dikirim untuk identitas baru (FR-PWD-008).
**Produsen:** CredentialAggregate
**Konsumen:** Audit

```json
{
  "identity_id": "identity_01H9XZ...",
  "expires_at": "2026-12-24T10:00:00Z",
  "delivery_status": "SENT",
  "occurred_at": "2026-12-21T10:00:00Z"
}
```

## 13.18 ClientSecretIssued / ClientSecretRotated

**Makna Bisnis:** `client_secret` API client diterbitkan atau dirotasi (FR-TOKEN-008).
**Produsen:** Client Credential
**Konsumen:** Audit, Fraud/Risk

```json
{
  "client_identity_id": "identity_01JA...",
  "client_id": "cli_8f3k...",
  "corporate_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "issued_by": "identity_01H7...",
  "previous_secret_expires_at": "2026-12-22T10:00:00Z",
  "occurred_at": "2026-12-21T10:00:00Z"
}
```

## 13.19 Event yang Dikonsumsi dari Identity

Lihat FR-SESSION-007. Envelope dan payload mengikuti PRD Identity §13. Alasan pencabutan sesi bertambah: `IDENTITY_SUSPENDED`, `IDENTITY_DEACTIVATED`, `CORPORATE_SUSPENDED` (§13.5). `force_reason` bertambah: `INITIAL` (§13.6).

## 13.20 AdminForceLogout

**Makna Bisnis:** Bank Administrator mengakhiri seluruh sesi satu identitas (FR-LOGIN-008). Dipancarkan satu kali per tindakan, di samping `SessionRevoked` untuk setiap sesi. Tidak dipancarkan bila tidak ada sesi aktif.
**Produsen:** AuthenticationSession
**Konsumen:** Audit, Notification

```json
{
  "identity_id": "identity_01H9XZ...",
  "initiated_by": "identity_admin01...",
  "reason": "Perangkat pengguna hilang",
  "revoked_session_count": 2,
  "occurred_at": "2027-01-02T03:00:00Z"
}
```

---

# 14. State Machine

## 14.1 Siklus Hidup Login

```mermaid
stateDiagram-v2
    [*] --> CredentialSubmitted : Pengguna mengirim kredensial
    CredentialSubmitted --> VerifyingCredentials : Sistem memproses

    VerifyingCredentials --> MFAChallengeIssued : Kredensial valid & MFA diperlukan
    VerifyingCredentials --> AuthenticationComplete : Kredensial valid & MFA tidak diperlukan
    VerifyingCredentials --> CredentialFailed : Kredensial tidak valid

    MFAChallengeIssued --> VerifyingMFA : Pengguna mengirim kode MFA
    MFAChallengeIssued --> MFASessionExpired : Jendela tantangan habis (10 menit)

    VerifyingMFA --> AuthenticationComplete : Kode MFA valid
    VerifyingCredentials --> SetupRequired : Kredensial valid & akun belum siap
    VerifyingMFA --> SetupRequired : Kode MFA valid & kata sandi wajib diganti
    SetupRequired --> SetupRequired : Satu langkah selesai
    SetupRequired --> AuthenticationComplete : Semua langkah selesai
    SetupRequired --> SetupExpired : 30 menit berlalu
    SetupExpired --> [*] : setup_token dibuang; pengguna mengulang login
    VerifyingMFA --> MFAFailed : Kode MFA tidak valid
    VerifyingMFA --> MFASessionExpired : Jendela tantangan habis

    CredentialFailed --> CredentialSubmitted : Pengguna mencoba lagi (di bawah ambang)
    CredentialFailed --> AccountLocked : Ambang batas terlampaui

    MFAFailed --> MFAChallengeIssued : Pengguna mencoba lagi (di bawah ambang)
    MFAFailed --> AccountLocked : Ambang batas terlampaui

    MFASessionExpired --> [*] : Sesi dibuang; pengguna harus mengulang
    AuthenticationComplete --> [*] : Access token & sesi diterbitkan
    AccountLocked --> [*] : Pengguna diberi tahu; penghitung lockout dimulai
```

## 14.2 Siklus Hidup Sesi

```mermaid
stateDiagram-v2
    [*] --> Active : Login berhasil; sesi dibuat

    Active --> Active : Aktivitas terdeteksi (idle timer direset)
    Active --> IdleExpired : Tidak ada aktivitas selama durasi idle_timeout
    Active --> AbsoluteExpired : absolute_expires_at tercapai
    Active --> Revoked : Logout oleh pengguna
    Active --> Revoked : Force logout oleh admin
    Active --> Revoked : Kata sandi diubah
    Active --> Revoked : Perangkat dicabut
    Active --> Revoked : Peristiwa keamanan terpicu

    IdleExpired --> [*] : Sesi diarsipkan; token dibatalkan
    AbsoluteExpired --> [*] : Sesi diarsipkan; token dibatalkan
    Revoked --> [*] : Sesi diarsipkan; token dibatalkan
```

## 14.3 Siklus Hidup Token

```mermaid
stateDiagram-v2
    [*] --> AccessTokenActive : Login atau refresh; AT diterbitkan
    [*] --> RefreshTokenActive : Login; RT diterbitkan

    AccessTokenActive --> AccessTokenExpired : Klaim exp tercapai (15 menit)
    AccessTokenActive --> AccessTokenRevoked : Pencabutan eksplisit

    AccessTokenExpired --> [*] : JTI dihapus dari daftar pencabutan
    AccessTokenRevoked --> [*] : JTI kedaluwarsa dari daftar pencabutan

    RefreshTokenActive --> RefreshTokenUsed : Dikirim untuk rotasi
    RefreshTokenUsed --> [*] : RT baru diterbitkan; yang lama ditandai USED

    RefreshTokenActive --> RefreshTokenRevoked : Sesi dicabut
    RefreshTokenActive --> RefreshTokenExpired : TTL habis

    RefreshTokenUsed --> FamilyCompromised : RT yang sama dikirim lagi (penggunaan ulang terdeteksi)
    FamilyCompromised --> [*] : Seluruh token family dicabut; sesi dicabut; peringatan dipancarkan
```

## 14.4 Siklus Hidup Kata Sandi

```mermaid
stateDiagram-v2
    [*] --> Active : Kata sandi dibuat/direset

    Active --> ExpiryWarning : Hari menuju kedaluwarsa <= 14
    ExpiryWarning --> ExpiryWarning : Pengingat harian dikirim
    ExpiryWarning --> Active : Pengguna mengubah kata sandi sebelum kedaluwarsa

    Active --> Expired : password_expires_at tercapai
    ExpiryWarning --> Expired : password_expires_at tercapai
    Expired --> Active : Pengguna menyelesaikan perubahan kata sandi yang dipaksakan

    Active --> Active : Pengguna mengubah kata sandi secara sukarela
    Active --> ResetRequested : Alur lupa kata sandi dimulai
    Expired --> ResetRequested : Alur lupa kata sandi dimulai
    ResetRequested --> Active : Token reset berhasil digunakan
    ResetRequested --> Active : Token kedaluwarsa & kata sandi masih berlaku
    ResetRequested --> Expired : Token kedaluwarsa & password_expires_at sudah terlewati

    Active --> LockedOut : Lockout kredensial terpicu
    LockedOut --> Active : Lockout dicabut (otomatis atau oleh admin)
```

## 14.5 Siklus Hidup Pendaftaran MFA

```mermaid
stateDiagram-v2
    [*] --> Pending : Pendaftaran dimulai

    Pending --> Active : Kode verifikasi dikonfirmasi
    Pending --> Abandoned : Jendela pendaftaran kedaluwarsa (5 menit)

    Active --> Disabled : Pengguna atau admin menonaktifkan faktor
    Active --> Revoked : Pengguna atau admin menghapus faktor
    Disabled --> Active : Diaktifkan kembali

    Abandoned --> [*] : Pendaftaran tertunda dibuang
    Revoked --> [*] : Faktor dihapus permanen
```

## 14.6 Siklus Hidup Perangkat

```mermaid
stateDiagram-v2
    [*] --> Registered : Login pertama dari perangkat

    Registered --> Trusted : Pengguna menandai perangkat sebagai tepercaya
    Trusted --> Registered : Masa kepercayaan berakhir (30 hari)

    Registered --> Revoked : Pengguna atau admin mencabut perangkat
    Trusted --> Revoked : Pengguna atau admin mencabut perangkat

    Revoked --> [*] : Catatan perangkat dipertahankan untuk audit
```

---

# 15. Sequence Diagram

## 15.1 Login Standar (Tanpa MFA)

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant BFF as BFF Portal Web (Next.js / Laravel)
    participant AS as Auth Service
    participant CR as Credentials DB
    participant ID as Identity Context
    participant SD as Session DB
    participant RD as Redis
    participant KB as Kafka (Outbox)

    U->>BFF: Login {company_code, username, password, device_fp}
    BFF->>AS: POST /auth/login lewat Kong (kredensial client BFF, X-Client-IP)
    AS->>AS: Normalisasi company_code (realm sudah ditentukan oleh endpoint yang dipanggil + X-Consumer-Username dari Kong, bukan client_id di body — lihat FR-LOGIN-001a)
    AS->>RD: Periksa rate limit untuk IP + company_code + username
    RD-->>AS: OK
    AS->>ID: resolveIdentity(company_code, username) melalui ACL
    alt Tidak ter-resolve (korporasi/pengguna tidak dikenal)
        ID-->>AS: NOT_FOUND
        AS->>AS: Jalankan verifikasi hash tiruan (waktu respons konstan)
        AS->>KB: Publikasikan LoginFailed (outbox, identity_id null)
        AS-->>BFF: 200 (ERR-LOGIN-001)
        BFF-->>U: 200 (ERR-LOGIN-001)
    else Ter-resolve
        ID-->>AS: identity_id
    end
    AS->>CR: Cari credential berdasarkan identity_id
    CR-->>AS: Catatan credential
    AS->>AS: Verifikasi hash kata sandi (Argon2id)
    alt Kata sandi tidak valid
        opt Akun tidak sedang terkunci
            AS->>CR: Naikkan failed_attempt_count
        end
        AS->>KB: Publikasikan LoginFailed (outbox)
        AS-->>BFF: 200 (ERR-LOGIN-001)
        BFF-->>U: 200 (ERR-LOGIN-001)
    else Kata sandi valid tetapi akun terkunci
        AS-->>BFF: 200 (ERR-LOGIN-003, lockout_type, locked_until)
        BFF-->>U: 200 (ERR-LOGIN-003)
    else Kata sandi valid
        AS->>AS: Evaluasi sidik jari perangkat
        AS->>SD: Buat AuthenticationSession
        AS->>SD: Buat RefreshTokenFamily + RefreshToken
        AS->>AS: Tanda tangani Access Token (JWT, HS256 Fase 1 / RS256 Fase 2)
        AS->>KB: Publikasikan LoginSucceeded + SessionCreated + RefreshTokenIssued (outbox)
        AS-->>BFF: 200 {access_token, refresh_token, session_id}
        BFF->>BFF: Buat sesi BFF (session ID baru, token disimpan di Redis)
        BFF-->>U: 200 OK + Set-Cookie session ID (tanpa token)
    end
```

**Catatan:** Diagram menggambarkan portal web. Peramban memanggil BFF portalnya, lalu BFF memanggil Auth Service lewat Kong dengan kredensial client-nya (FR-LOGIN-001a). Diagram menyederhanakan Kong. Corporate Portal memakai `/auth/login`; Bank Administration Portal memakai `/auth/admin/login` tanpa `company_code`, dan di sana MFA selalu wajib (§15.2). Mobile Approval memanggil `/auth/mobile/login` lewat API Gateway dan menerima token sendiri.

## 15.2 Login dengan MFA (TOTP)

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant BFF as BFF Portal Web (Next.js / Laravel)
    participant AS as Auth Service
    participant CR as Credentials DB
    participant MFA as MFA Store
    participant RD as Redis
    participant KB as Kafka

    U->>BFF: Login {company_code, username, password}
    BFF->>AS: POST /auth/login lewat Kong (kredensial client BFF, X-Client-IP)
    AS->>AS: Resolve (company_code, username) -> identity_id melalui ACL
    AS->>CR: Verifikasi kata sandi
    CR-->>AS: Valid
    AS->>MFA: Periksa faktor MFA aktif
    MFA-->>AS: Faktor TOTP aktif
    AS->>RD: Simpan state sesi MFA + identitas client (TTL=10 menit)
    AS-->>BFF: 200 {MFA_REQUIRED, mfa_session_token}
    BFF-->>U: Minta kode TOTP

    U->>BFF: MFA {mfa_session_token, TOTP, code}
    BFF->>AS: POST /auth/mfa/verify lewat Kong (kredensial client BFF, X-Client-IP)
    AS->>RD: Ambil state sesi MFA
    RD-->>AS: Valid (identity_id, factor_id, client)
    AS->>AS: Cocokkan client pemanggil dengan client sesi MFA (tidak cocok: ERR-LOGIN-004)
    AS->>MFA: Ambil secret faktor TOTP
    MFA-->>AS: Secret terenkripsi
    AS->>AS: Dekripsi, hitung kode TOTP yang diharapkan (jendela ±1)
    alt Kode tidak valid
        AS->>RD: Naikkan penghitung kegagalan MFA
        AS-->>BFF: 200 (ERR-MFA-001)
        BFF-->>U: 200 (ERR-MFA-001)
    else Kode valid
        AS->>RD: Hapus state sesi MFA
        AS->>AS: Buat Sesi (AAL2), tanda tangani Access Token
        AS->>KB: Publikasikan LoginSucceeded (AAL2), SessionCreated
        AS-->>BFF: 200 {access_token, refresh_token, aal: AAL2}
        BFF->>BFF: Buat sesi BFF (session ID baru, token disimpan di Redis)
        BFF-->>U: 200 OK + Set-Cookie session ID (tanpa token)
    end
```

**Catatan:** Seperti §15.1, diagram menggambarkan portal web. Mobile Approval memanggil endpoint MFA yang sama lewat API Gateway dan menerima token sendiri.

## 15.3 Logout

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant BFF as BFF Portal Web (Next.js / Laravel)
    participant AP as API Gateway
    participant AS as Auth Service
    participant SD as Session DB
    participant RD as Redis
    participant KB as Kafka

    U->>BFF: Logout (cookie sesi)
    BFF->>BFF: Ambil AT dan refresh_token dari sesi BFF
    BFF->>AP: POST /auth/logout {refresh_token} [Bearer AT]
    AP->>AS: Teruskan (AT divalidasi di gateway)
    AS->>AS: Ekstrak session_id dan jti dari Access Token
    AS->>SD: Muat Sesi berdasarkan session_id
    SD-->>AS: Sesi aktif
    AS->>SD: Cabut Sesi (REVOKED, USER_LOGOUT)
    AS->>SD: Cabut seluruh RefreshToken dalam family
    AS->>RD: Tambahkan jti ke daftar pencabutan (TTL = sisa masa berlaku AT)
    AS->>KB: Publikasikan SessionRevoked (outbox)
    AS-->>AP: 200 (00)
    AP-->>BFF: 200 (00)
    BFF->>BFF: Hapus sesi BFF, meskipun panggilan di atas gagal
    BFF-->>U: Hapus cookie, arahkan ke login
```

**Catatan:** Diagram menggambarkan portal web. Logout membawa Access Token, sehingga BFF memanggilnya lewat API Gateway yang memverifikasi JWT (§16.3). Mobile Approval memanggil API Gateway langsung dengan token miliknya dan menghapus token itu dari secure storage.

## 15.4 Penukaran Refresh Token

```mermaid
sequenceDiagram
    participant U as Peramban
    participant BFF as BFF Portal Web (Next.js / Laravel)
    participant AS as Auth Service
    participant SD as Session DB
    participant RD as Redis
    participant KB as Kafka

    U->>BFF: Request dengan cookie sesi
    BFF->>BFF: Access Token perlu di-refresh: ambil lock per sesi, baca ulang sesi
    BFF->>AS: POST /auth/token/refresh {refresh_token} lewat Kong (kredensial client BFF, X-Client-IP)
    AS->>AS: Hash token yang dikirim (SHA-256)
    AS->>SD: Cari RefreshToken berdasarkan hash
    SD-->>AS: Catatan RefreshToken
    AS->>AS: Cocokkan client pemanggil dengan client_id token (tidak cocok: ERR-TOKEN-001)

    alt Token berstatus USED (penggunaan ulang terdeteksi)
        AS->>SD: Tandai family sebagai COMPROMISED, cabut semua token
        AS->>SD: Cabut sesi terkait
        AS->>RD: Bersihkan data sesi yang di-cache
        AS->>KB: Publikasikan RefreshTokenFamilyCompromised (outbox)
        AS-->>BFF: 200 (ERR-TOKEN-003)
        BFF->>BFF: Hapus sesi BFF
        BFF-->>U: Arahkan ke login
    else Token REVOKED atau EXPIRED
        AS-->>BFF: 200 (ERR-TOKEN-002)
        BFF->>BFF: Hapus sesi BFF
        BFF-->>U: Arahkan ke login
    else Token ACTIVE
        AS->>SD: Validasi sesi berstatus ACTIVE
        AS->>SD: Tandai token saat ini sebagai USED
        AS->>SD: Buat RefreshToken baru dalam family yang sama
        AS->>SD: Perbarui last_activity_at sesi
        AS->>AS: Tanda tangani Access Token baru
        AS->>KB: Publikasikan RefreshTokenRotated (outbox)
        AS-->>BFF: 200 {access_token, refresh_token}
        BFF->>BFF: Perbarui token di sesi BFF, lepas lock
        BFF-->>U: 200 OK (cookie tidak berubah)
    end
```

**Catatan:** Diagram menggambarkan portal web. Pemicu refresh mengikuti FR-SESSION-005 dan aturan sesi BFF mengikuti §16.7. Mobile Approval mengirim `refresh_token` dan `client_id` lewat API Gateway dan menyimpan token baru sendiri (FR-SESSION-006).

## 15.5 Lupa Kata Sandi

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant AP as API Gateway
    participant AS as Auth Service
    participant CR as Credentials DB
    participant ID as Identity Context
    participant KB as Kafka
    participant NF as Notification Context

    U->>AP: POST /auth/password/forgot {company_code, username}
    AP->>AS: Teruskan permintaan
    AS->>ID: resolveIdentity(company_code, username) melalui ACL
    alt Identitas tidak ditemukan
        AS->>AS: Catat percobaan, tanpa tindakan lanjutan
    else Identitas ditemukan
        AS->>CR: Bangkitkan token reset, simpan SHA-256(token) dengan TTL=60 menit
        AS->>KB: Publikasikan PasswordResetRequested tanpa token (outbox)
        Note over AS,NF: Di latar, setelah respons dikembalikan
        AS->>NF: SendSecureMessage (gRPC, tautan reset)
        NF->>U: Email berisi tautan reset
    end
    AS-->>AP: 200 (selalu respons yang sama)
    AP-->>U: 200 "Jika akun tersebut ada, tautan reset telah dikirim"
```

**Catatan:** Untuk Bank Administrator, BFF Laravel memanggil `/auth/admin/password/forgot {username}` dan identitas dicari dengan `realm = BANK`. Langkah lainnya sama.

## 15.6 Reset Kata Sandi

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant AP as API Gateway
    participant AS as Auth Service
    participant CR as Credentials DB
    participant SD as Session DB
    participant KB as Kafka

    U->>AP: POST /auth/password/reset {reset_token, new_password}
    AP->>AS: Teruskan permintaan
    AS->>AS: Hash token yang dikirim (SHA-256)
    AS->>CR: Cari token reset berdasarkan hash
    alt Token tidak valid/kedaluwarsa/terpakai/realm tidak cocok
        AS-->>AP: 200 (ERR-PWD-011)
        AP-->>U: 200 (ERR-PWD-011)
    else Token valid
        AS->>AS: Validasi new_password (kebijakan + riwayat)
        alt Pelanggaran kebijakan
            AS-->>AP: 200 (ERR-PWD-001..009)
            AP-->>U: 200 (ERR-PWD-001..009)
        else Kebijakan terpenuhi
            AS->>CR: Perbarui hash kata sandi & masa berlaku, hapus force_password_change, tandai token terpakai, tambahkan yang lama ke riwayat
            AS->>SD: Cabut seluruh sesi untuk identitas
            AS->>KB: Publikasikan PasswordResetCompleted + SessionRevoked (outbox)
            AS-->>AP: 200 (00)
            AP-->>U: 200 (00)
        end
    end
```

## 15.7 Ubah Kata Sandi (Terautentikasi)

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant BFF as BFF Portal Web (Next.js / Laravel)
    participant AP as API Gateway
    participant AS as Auth Service
    participant CR as Credentials DB
    participant SD as Session DB
    participant KB as Kafka

    U->>BFF: Ubah kata sandi {current_password, new_password} (cookie sesi)
    BFF->>BFF: Ambil AT dari sesi BFF (refresh dulu bila perlu, §15.4)
    BFF->>AP: POST /auth/password/change {current_password, new_password} [Bearer AT]
    AP->>AS: Teruskan (AT divalidasi di gateway)
    AS->>AS: Ekstrak identity_id dari klaim AT
    AS->>CR: Muat credential, verifikasi current_password
    alt Kata sandi saat ini tidak valid
        AS->>CR: Naikkan failed_attempt_count
        AS-->>AP: 200 (ERR-PWD-010)
        AP-->>BFF: 200 (ERR-PWD-010)
        BFF-->>U: 200 (ERR-PWD-010)
    else Valid
        AS->>AS: Validasi new_password (kebijakan + riwayat)
        alt Pelanggaran kebijakan
            AS-->>AP: 200 (ERR-PWD-001..009)
            AP-->>BFF: 200 (ERR-PWD-001..009)
            BFF-->>U: 200 (ERR-PWD-001..009)
        else Sesuai
            AS->>CR: Perbarui hash, tambahkan yang lama ke riwayat
            AS->>SD: Cabut seluruh sesi KECUALI sesi saat ini
            AS->>KB: Publikasikan PasswordChanged + SessionRevoked (outbox)
            AS-->>AP: 200 (00)
            AP-->>BFF: 200 (00)
            BFF-->>U: 200 (00)
        end
    end
```

**Catatan:** Diagram menggambarkan portal web. Mobile Approval memanggil API Gateway langsung dengan Access Token miliknya.

## 15.8 Registrasi Perangkat (Otomatis, saat login)

```mermaid
sequenceDiagram
    participant AS as Auth Service
    participant DV as Device Store
    participant KB as Kafka
    participant NF as Notification Context

    AS->>AS: Hitung sidik jari perangkat dari atribut permintaan
    AS->>DV: Cari perangkat berdasarkan (identity_id, fingerprint_hash)
    alt Perangkat ditemukan
        AS->>DV: Perbarui last_seen_at
        AS->>AS: Kaitkan sesi dengan perangkat yang ada
    else Perangkat baru
        AS->>DV: Buat RegisteredDevice (REGISTERED)
        AS->>KB: Publikasikan DeviceRegistered (was_automatic=true)
        KB->>NF: Event DeviceRegistered dikonsumsi
        NF->>U: Peringatan keamanan "Perangkat baru telah masuk"
        AS->>AS: Kaitkan sesi dengan perangkat baru
    end
```

## 15.9 Force Logout (Admin)

```mermaid
sequenceDiagram
    participant A as Admin
    participant AP as API Gateway
    participant AS as Auth Service
    participant ID as Identity
    participant AZ as Authority
    participant SD as Session DB
    participant RD as Redis
    participant KB as Kafka
    participant NF as Notification Context

    A->>AP: DELETE /auth/admin/users/{identity_id}/sessions?reason=... [Bearer Admin AT]
    AP->>AS: Teruskan dengan X-Authenticated-User
    AS->>AS: Periksa aud, AAL2, dan bukan akun sendiri
    AS->>ID: ValidateIdentities (gRPC)
    AS->>AZ: CheckPermission auth.session.revoke (gRPC)
    AS->>SD: Muat seluruh sesi ACTIVE untuk identity_id
    loop Untuk setiap sesi aktif
        AS->>SD: Cabut sesi (ADMIN_FORCE_LOGOUT)
        AS->>SD: Cabut seluruh RefreshToken terkait
        AS->>RD: Tambahkan jti AT ke daftar pencabutan
    end
    AS->>KB: Publikasikan SessionRevoked + AdminForceLogout (outbox)
    KB->>NF: AdminForceLogout dikonsumsi
    NF->>Target: "Anda telah dikeluarkan oleh administrator"
    AS-->>AP: 200 (00)
    AP-->>A: 200 (00)
```

## 15.10 Penyiapan Akun pada Login Pertama

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant BFF as BFF Portal Web (Next.js / Laravel)
    participant AS as Auth Service
    participant RD as Redis
    participant ID as Identity
    participant KB as Kafka

    U->>BFF: Login dengan kata sandi awal
    BFF->>AS: POST /auth/login atau /auth/admin/login
    AS->>RD: Simpan state penyiapan + identitas client (TTL=30 menit)
    AS-->>BFF: 200 {SETUP_REQUIRED, setup_token, pending_steps}
    U->>BFF: Kata sandi baru
    BFF->>AS: POST /auth/setup/password
    AS->>KB: Publikasikan PasswordChanged (outbox)
    BFF->>AS: POST /auth/setup/phone/send
    AS->>ID: SendPhoneVerification (gRPC)
    ID-->>U: Kode lewat Notification
    U->>BFF: Kode ponsel
    BFF->>AS: POST /auth/setup/phone/verify
    AS->>ID: VerifyPhone (gRPC)
    ID-->>AS: VERIFIED
    BFF->>AS: POST /auth/setup/mfa/enroll {TOTP}
    AS-->>BFF: otpauth_uri, qr_code_data_url
    U->>BFF: Kode TOTP
    BFF->>AS: POST /auth/setup/mfa/confirm
    AS-->>BFF: recovery_codes
    BFF->>AS: POST /auth/setup/complete
    AS->>ID: ResolveIdentity (status masih ACTIVE)
    AS->>RD: Hapus state penyiapan
    AS->>KB: Publikasikan LoginSucceeded (AAL2), SessionCreated (outbox)
    AS-->>BFF: 200 {COMPLETED, access_token, refresh_token}
    BFF-->>U: Cookie sesi baru
```

**Catatan:** Kong dihilangkan agar ringkas. Mobile Approval menjalankan alur yang sama langsung lewat API Gateway, lalu melanjutkan ke onboarding app lock.

---

# 16. Desain Keamanan

## 16.1 OAuth 2.0

**Grant Type yang Didukung:**

| Grant Type | Digunakan Oleh | Catatan |
|---|---|---|
| Resource Owner Password Credentials (ROPC), client confidential | BFF Corporate Portal (`/auth/login`) | Client menerima kata sandi mentah dari user-nya sendiri, tapi identitas BFF pemanggil diverifikasi lewat kredensial client-nya (FR-LOGIN-001a), bukan dari field `client_id` yang diklaim sendiri — lihat BR-013. Fase 1. |
| Resource Owner Password Credentials (ROPC), client confidential | BFF Bank Administration Portal (`/auth/admin/login`) | Sama seperti baris Corporate Portal: BFF Laravel diverifikasi lewat kredensial client-nya. MFA selalu wajib untuk Bank Administrator (BR-003), dan portal hanya dapat diakses dari VPN. Fase 1. |
| Resource Owner Password Credentials (ROPC), client tidak terautentikasi | Mobile Approval (`/auth/mobile/login`) | Client menerima kata sandi mentah; app pemanggil cuma diidentifikasi dari `client_id` yang diklaim sendiri (belum ada autentikasi client). Fase 1, transisional — kandidat PKCE atau app attestation. |
| Authorization Code + PKCE | Mobile (kandidat, Fase 2) | Menutup celah `client_id` tak-terautentikasi pada Mobile Approval; tidak diperlukan untuk Corporate Portal dan Bank Administration Portal karena BFF keduanya sudah terautentikasi sebagai client confidential. |
| Client Credentials | Akses API mesin-ke-mesin | Klien tingkat sistem; tanpa konteks pengguna |
| Refresh Token | Semua klien | Perpanjangan masa berlaku token |

**Trade-off:** baris ROPC yang dimediasi BFF sudah bisa diterima secara jangka panjang — autentikasi client di situ nyata (kredensial client confidential), bukan sekadar diasumsikan. Baris ROPC client-tak-terautentikasi (Mobile Approval) tetap trade-off transisional, dapat diterima hanya karena keputusan MFA-wajib dan kebijakan sesi tidak lagi bergantung pada `client_id` yang diklaim sendiri (BR-013); tetap perlu diperkuat (PKCE atau app attestation), bukan dibiarkan begitu saja.

## 16.2 OpenID Connect (OIDC)

Modul Autentikasi berperan sebagai OpenID Provider (OP). Endpoint:
- ID Token: JWT berisi klaim identitas bersama Access Token
- UserInfo: `GET /oidc/userinfo`
- Discovery: `GET /.well-known/openid-configuration`
- JWKS: `GET /.well-known/jwks.json` (Fase 2)

**Mengapa OIDC dibanding solusi khusus:** Kepatuhan pada standar mengurangi hambatan integrasi dan memungkinkan federasi SSO di masa depan.

## 16.3 JWT (Access Token)

**Algoritma: HS256 pada Fase 1, RS256 (RSASSA-PKCS1-v1_5 dengan SHA-256) pada Fase 2**

**RS256 vs HS256:**
- RS256: kunci privat hanya ada di Auth Module; layanan hilir mana pun memverifikasi hanya dengan kunci publik. Tidak ada rahasia bersama yang perlu didistribusikan.
- HS256: mengharuskan berbagi rahasia penandatanganan ke setiap verifier. Satu verifier yang terkompromi membuka seluruh token.
- **Keputusan: RS256 wajib sebagai target akhir (Fase 2).**

**Pengecualian Fase 1 — HS256:**
Untuk menyederhanakan operasional awal (tanpa pengelolaan keypair, JWKS, dan Vault Transit), Fase 1 memakai HS256. Pengecualian ini hanya sah karena **API Gateway adalah satu-satunya verifier JWT**, sehingga secret dibagikan ke tepat satu pihak di luar Auth Module, bukan ke setiap layanan hilir. Syarat yang wajib dipenuhi selama Fase 1:
- Secret acak kriptografis ≥ 32 byte; tidak boleh di-commit ke repositori atau dimasukkan ke image.
- Tidak ada layanan selain API Gateway yang memverifikasi JWT secara lokal. Layanan baru yang membutuhkannya memicu percepatan migrasi ke RS256.
- Header `kid` wajib di setiap token. Verifier mengunci algoritma per `kid` dan tidak memercayai `alg` dari header token (mencegah *algorithm confusion* saat HS256 dan RS256 aktif bersamaan).

**Migrasi ke RS256 (F-011):** API Gateway dikonfigurasi menerima `kid` HS256 lama dan `kid` RS256 baru → Auth Module berpindah ke RS256 → setelah ≥ masa berlaku Access Token (15 menit) dan Restricted Token, `kid` HS256 dicabut dari Gateway dan secret dimusnahkan.

**ES256 (ECDSA P-256) merupakan alternatif yang dapat diterima** dengan tanda tangan lebih pendek dan tingkat keamanan setara. RS256 direkomendasikan pada tahap awal karena dukungan pustaka yang lebih luas.

**Ukuran Token:** Minimalkan klaim. Access Token hanya memuat nama peran (`roles`), tanpa data profil pengguna maupun izin rinci. Resource server menggunakan `identity_id` untuk melakukan kueri terhadap data otorisasi yang lebih rinci.

**Batasan klaim `roles`:** peran yang dicabut masih terbawa di Access Token lama hingga token itu kedaluwarsa (maksimal 15 menit). Karena itu `roles` hanya dipakai untuk penyaringan awal; aksi sensitif seperti maker-signer wajib diperiksa langsung ke Authority.

## 16.4 Rotasi Refresh Token & Deteksi Penggunaan Ulang

Rotasi penuh pada setiap penukaran. Deteksi penggunaan ulang berbasis family: jika token berstatus USED dikirimkan, seluruh token family dicabut dan peringatan dimunculkan. Rincian ada pada FR-TOKEN-004.

**Trade-off:** Frekuensi penulisan basis data lebih tinggi. Mitigasi: Redis untuk state RT dengan persistensi asinkron.

## 16.5 PKCE (Proof Key for Code Exchange)

Wajib untuk seluruh alur Authorization Code (RFC 7636). `code_challenge = SHA-256(code_verifier)`. Mencegah penyadapan authorization code pada klien publik. Logika validasi PKCE diimplementasikan pada Fase 1 untuk menghindari retrofit pada Fase 2.

## 16.6 Manajemen Rahasia

| Tipe Rahasia | Penyimpanan | Rotasi |
|---|---|---|
| Secret HS256 penandatangan JWT (Fase 1) | Konfigurasi rahasia Auth Module + API Gateway (tidak di repositori/image) | Setiap 90 hari atau saat insiden |
| Kunci privat penandatangan JWT (Fase 2) | Vault Transit Engine (didukung HSM) | Setiap 90 hari |
| Kredensial basis data | Vault Dynamic Secrets | Setiap 1 jam |
| Secret faktor TOTP | AES-256-GCM (kunci di Vault) | Sesuai kebutuhan |
| Client secret | Vault KV v2 | Per insiden |

Vault bersifat cloud-agnostic. Menghindari kopling ke layanan rahasia milik penyedia cloud tertentu.

## 16.7 Cookie Aman

Kedua portal web memakai pola BFF: server Next.js untuk Corporate Portal dan Laravel untuk Bank Administration Portal. Peramban tidak pernah menerima Access Token maupun Refresh Token.

- **Peramban:** hanya memegang cookie berisi session ID BFF yang opaque dan acak secara kriptografis, dengan atribut `HttpOnly` + `Secure` + `SameSite=Strict`.
  - `HttpOnly`: mencegah JS membaca session ID
  - `Secure`: hanya melalui HTTPS
  - `SameSite=Strict`: mencegah cookie terkirim pada request lintas situs
- **BFF:** menyimpan Access Token dan Refresh Token di session store sisi server (Redis) dengan kunci session ID tersebut. Token tidak boleh muncul di `localStorage`, `sessionStorage`, props client component, atau response apa pun ke peramban.

**Aturan sesi (kedua BFF):**
1. Cookie sesi hanya ditulis saat login selesai (setelah MFA dan penyiapan akun, bila diwajibkan) dan dihapus saat logout. `mfa_session_token` dan `setup_token` disimpan di sisi server; selama menunggu, peramban hanya memegang cookie pra-login terpisah berumur pendek dengan atribut yang sama. Session ID baru selalu dibuat saat login. Di Next.js, keduanya dilakukan di Route Handler atau Server Action, karena Server Component tidak dapat menulis cookie saat render.
2. Refresh token hanya memperbarui session store; cookie tidak berubah, sehingga refresh boleh terjadi saat render.
3. Refresh diserialkan per sesi dengan distributed lock, dan sesi dibaca ulang setelah lock diperoleh. Tanpa ini, request paralel dapat memicu deteksi penggunaan ulang (FR-TOKEN-004).
4. Umur cookie dan sesi yang tersimpan tidak pernah melewati `absolute_expires_at` sesi (FR-SESSION-002).
5. Bila API Gateway menolak Access Token karena sudah dicabut, atau refresh gagal dengan `code_client: "05"`, BFF menghapus sesi dan mengarahkan pengguna ke login. Dengan cara inilah pencabutan sampai ke BFF pada Fase 1; notifikasi push menyusul di F-013.

**Trade-off:** BFF menjadi stateful dan session store-nya menjadi aset sensitif yang harus dilindungi. XSS tidak lagi dapat mencuri token, tetapi masih dapat mengirim request dari peramban korban selama halaman terbuka, sehingga CSP dan output encoding tetap wajib.

## 16.8 Perlindungan CSRF

1. `SameSite=Strict` pada cookie (pertahanan utama untuk peramban modern)
2. Persyaratan header khusus (`X-Requested-With: XMLHttpRequest`) untuk panggilan API yang mengubah state
3. Parameter `state` wajib pada alur OAuth authorization code (RFC 6749 §10.12)
4. Endpoint dengan body JSON tidak rentan terhadap CSRF berbasis form HTML (ketidaksesuaian content-type)

## 16.9 Pembatasan Laju (Rate Limiting)

| Lapisan | Batas | Jendela | Kunci |
|---|---|---|---|
| API Gateway | 100 permintaan | 1 menit | Alamat IP |
| Endpoint login | 10 percobaan | 5 menit | Alamat IP |
| Endpoint login | 5 percobaan | 15 menit | Identitas + IP |
| Endpoint login | 20 percobaan | 15 menit | `company_code` + IP (penyisiran username) |
| Pengiriman ulang OTP | 3 pengiriman | 10 menit | Identitas |
| Buka kunci oleh admin | 3 tindakan | 24 jam | Identitas yang dibuka |
| Reset kata sandi | 3 permintaan | 60 menit | `company_code` + `username` (di-hash); realm bank memakai `BANK` + `username` |
| Introspeksi token | 1000 permintaan | 1 menit | client_id resource server |

Penghitung sliding window berbasis Redis. Mengembalikan `429 Too Many Requests` dengan header `Retry-After`.

**Isolasi tenant:** Setiap kunci rate limit dan lockout yang menyertakan pengenal pengguna harus mencakup `company_code`. Tanpa ini, penyerang yang menebak `username` umum (misalnya `admin`) dapat mengunci akun bernama sama di seluruh korporasi sekaligus — satu tenant dapat menyebabkan denial of service pada tenant lain.

**IP client tepercaya:** Di belakang BFF, IP koneksi yang dilihat Auth Service adalah milik BFF, bukan pengguna. Karena itu setiap "IP" di dokumen ini (rate limit, `LoginAttempt`, catatan perangkat dan sesi, sinyal risiko) berarti IP pengguna akhir, yang diteruskan sebagai berikut:
1. **Tepi:** ingress di depan tiap portal membuang `X-Client-IP` dan `X-Forwarded-For` yang diterima dari luar, lalu mengisi IP dari koneksi sebenarnya. Kong menentukan `X-Client-IP` sesuai poin 5. Bila ada load balancer di depannya, hanya rentang alamat load balancer yang dikonfigurasi yang dipercaya memberikan IP asli.
2. **BFF:** mengambil IP pengguna hanya dari ingress-nya (di Laravel, `TrustProxies` dibatasi ke ingress, tidak pernah `*`) dan mengirimkannya ke Kong sebagai `X-Client-IP`, berisi tepat satu alamat IPv4 atau IPv6. BFF juga meneruskan `User-Agent` dan `Accept-Language` peramban. Nilai dari body request atau JavaScript di peramban tidak pernah dipakai.
3. **Auth Service:** membaca `X-Client-IP` yang diteruskan Kong (port REST hanya menerima Kong, §10.5.4). Entri pertama `X-Forwarded-For` tidak pernah dipakai, karena dapat dipalsukan pengguna.
4. **Header tidak ada atau tidak valid:** request ditolak dengan `ERR-SYSTEM-001` dan di-alert. Tidak ada fallback ke IP koneksi, karena seluruh pengguna portal akan berbagi satu batas.
5. **Kong:** cara Kong mengenali BFF bergantung pada jenis endpoint:
   - **Endpoint tanpa token** (login, verifikasi MFA, penyiapan akun, refresh): BFF dikenali dari consumer `basic-auth` (§10.5.4). Untuk consumer BFF, Kong meneruskan `X-Client-IP` dan memakainya sebagai kunci rate limit; untuk request anonim, Kong mengisinya dengan IP koneksi. Login portal web juga melewati Kong, sehingga batas 100 permintaan/menit berlaku di satu tempat.
   - **Endpoint ber-Access Token:** BFF tidak mengirim kredensial Basic. `X-Client-IP` dipercaya hanya bila `aud` token adalah portal web, karena token itu hanya dipegang server BFF; selain itu (Mobile Approval, API client) Kong mengisinya dengan IP koneksi. Rate limit dihitung per pengguna (`identity_id`), bukan per IP.
   - **Risiko diterima:** pemegang token portal yang bocor dapat memalsukan `X-Client-IP`. Kebocoran token itu sendiri sudah insiden yang lebih besar.
6. **Audit:** IP pengguna dan identitas pemanggil (`client_id` BFF) dicatat bersama.

## 16.10 Sidik Jari Perangkat (Device Fingerprinting)

**Komponen Sidik Jari:** User-Agent, bahasa peramban, offset zona waktu, resolusi layar, kedalaman warna, hash canvas fingerprint, subnet IP /24, dan platform.

**Algoritma:** Kumpulkan atribut → kanonikalisasi → SHA-256 → `fingerprint_hash`. Algoritma diversikan (`fingerprint_version`).

**Privasi:** Tidak ada pengenal perangkat keras mentah yang disimpan. Sidik jari bersifat probabilistik untuk deteksi anomali, bukan pelacakan absolut.

## 16.11 Autentikasi Berbasis Risiko

**Sinyal Risiko:**

| Sinyal | Dampak Risiko |
|---|---|
| Sidik jari perangkat baru | Sedang |
| Login dari wilayah geografis baru | Sedang |
| IP berada pada daftar blokir berbahaya | Tinggi |
| Beberapa percobaan gagal sebelum berhasil | Tinggi |
| IP yang sama dengan banyak identitas gagal | Kritis |

**Skor Risiko → Tindakan:**

| Skor | Tindakan |
|---|---|
| 0–30 (Rendah) | Izinkan; tanpa verifikasi tambahan |
| 31–60 (Sedang) | Wajibkan step-up MFA |
| 61–80 (Tinggi) | Wajibkan step-up MFA + beri tahu pengguna |
| 81–100 (Kritis) | Blokir; wajibkan verifikasi out-of-band |

Fase 1: aturan statis. Fase 2: penilaian risiko berbasis ML dari Fraud Context.

## 16.12 Batas Kepercayaan

- Dari luar, satu-satunya pintu masuk adalah Kong dan kedua frontend; service backend tidak mem-publish port ke host (§5.1 Konvensi Platform)
- Container di network internal Docker saling dipercaya, tanpa enkripsi maupun verifikasi identitas antar service; risiko ini diterima karena tidak ada data nasabah asli
- Access Token divalidasi pada setiap permintaan — tidak ada state "sudah login" yang persisten di resource server
- Introspeksi token tersedia bagi layanan yang membutuhkan kesadaran pencabutan secara real-time
- Kebijakan jaringan membatasi layanan mana yang boleh memanggil Modul Autentikasi
- Endpoint admin mensyaratkan peran admin pada klaim `roles` di dalam Access Token, bukan sekadar kedekatan jaringan

## 16.13 Konteks Pengguna dari API Gateway (`X-Authenticated-User`)

Kontrak header `X-Authenticated-User` (field, aturan kepercayaan, dan propagasi antar service) mengikuti §6 Konvensi Platform. Isinya berasal dari klaim Access Token modul ini (FR-TOKEN-001), termasuk `amr` dan `roles`.

## 16.14 Ringkasan Keputusan Keamanan

| Keputusan | Pilihan | Alasan | Trade-off |
|---|---|---|---|
| Penandatanganan token | HS256 (Fase 1) → RS256 (Fase 2) | Fase 1: operasional sederhana, verifier tunggal (API Gateway). Fase 2: tidak ada rahasia bersama dengan konsumen | Fase 1: secret dipegang dua pihak; Fase 2: ukuran kunci lebih besar dibanding EC |
| Hashing kata sandi | Argon2id | Memory-hard; ketahanan terbaik terhadap serangan GPU | CPU/memori lebih tinggi per verifikasi |
| Penyimpanan Refresh Token | Sisi server (di-hash) | Dapat dicabut seketika | Perlu lookup DB pada setiap refresh |
| Rotasi Refresh Token | Rotasi penuh dengan deteksi penggunaan ulang | Mendeteksi pencurian | Lebih banyak penulisan DB |
| Keamanan cookie | HttpOnly + Secure + SameSite=Strict | Menghilangkan pencurian RT via XSS | Logout harus dari sisi server |
| Perlindungan CSRF | SameSite + header khusus | Ringan, efektif untuk peramban modern | Celah pada peramban lawas |
| Rate limiting | Sliding window Redis | Penegakan akurat dan berlatensi rendah | Ketergantungan pada ketersediaan Redis |
| Manajemen rahasia | Vault (didukung HSM untuk kunci penandatangan) | Cloud-agnostic, dapat diaudit, dapat dirotasi | Kompleksitas operasional |
| Konteks pengguna ke service domain | Header `X-Authenticated-User` (JSON) dari API Gateway | Tidak ada panggilan ke Authentication per request; service tidak memegang secret JWT | Header tidak ditandatangani, sehingga bergantung pada Kong sebagai satu-satunya pintu masuk (§5.1 Konvensi Platform) dan penghapusan header kiriman client |

---

# 17. Kebutuhan Non-Fungsional

## 17.1 Kinerja

| Metrik | Target |
|---|---|
| Latensi P95 endpoint login | < 500 ms pada batas layanan |
| Latensi P99 endpoint login | < 2000 ms (termasuk komputasi Argon2id) |
| Latensi P95 refresh token | < 100 ms (jalur cache hit Redis) |
| Latensi P95 introspeksi token | < 50 ms |
| Throughput | 1.000 permintaan login/detik berkelanjutan per instance |
| Konfigurasi Argon2id | t=3, m=65536, p=4 (~300 ms per hash pada perangkat keras target) |

Waktu hash 300 ms bersifat disengaja: membuat brute force mahal secara komputasi sekaligus tetap menjaga latensi UX yang dapat diterima.

## 17.2 Skalabilitas

- Container stateless, sehingga dapat dijalankan lebih dari satu instance tanpa perubahan kode
- Kafka dipartisi berdasarkan `identity_id` untuk pemrosesan terurut per identitas

## 17.3 Ketersediaan

| Komponen | SLA | Strategi |
|---|---|---|
| Authentication Service | 99,99% | Satu container, `restart: unless-stopped`, dan healthcheck |
| PostgreSQL | 99,99% | Satu container dengan volume persisten |
| Redis | 99,99% | Satu container; bila tidak tersedia, beralih ke mode terdegradasi di bawah |
| Kafka | 99,95% | Satu broker (mode KRaft) dengan volume persisten |

**Mode terdegradasi:** Redis tidak tersedia → beralih ke PostgreSQL (latensi lebih tinggi, tetap fungsional). Identity Context tidak tersedia → kembalikan 503 (jangan diam-diam melewati keamanan).

## 17.4 NFR Keamanan

| Kebutuhan | Standar/Detail |
|---|---|
| TLS | Minimum TLS 1.3; 1.0/1.1/1.2 dinonaktifkan |
| Manajemen sertifikat | Rotasi otomatis melalui cert-manager |
| Pemindaian kerentanan | Mingguan (Trivy + Dependabot/Snyk) |
| Uji penetrasi | Tahunan oleh pihak ketiga, OWASP Top 10 |
| Rotasi rahasia | Kredensial DB: 1 jam; kunci penandatangan: 90 hari |
| Respons insiden | < 15 menit untuk mendeteksi kompromi token melalui peringatan RefreshTokenFamilyCompromised |
| Integritas log audit | Tamper-evident, append-only dengan hash chaining |

## 17.5 Kepatuhan

| Standar | Kebutuhan | Implementasi |
|---|---|---|
| PCI-DSS v4.0 | MFA untuk seluruh akses admin (Req 8.4) | MFA wajib untuk Bank Admin Portal |
| PCI-DSS v4.0 | ID unik per pengguna (Req 8.2) | Referensi identitas per pengguna |
| PCI-DSS v4.0 | Kompleksitas dan riwayat kata sandi | Kebijakan yang dapat dikonfigurasi (Bagian 8.5) |
| ISO 27001 | Kontrol akses (A.9) | AAL + MFA |
| GDPR / Hukum Privasi Lokal | Pengumpulan data seminimal mungkin | Tidak ada PII yang tidak perlu di modul auth |
| Regulator Perbankan (lokal) | Jejak audit untuk seluruh akses | login_attempts imutabel + domain event |
| SOC 2 Type II | Kontrol ketersediaan dan keamanan | Target SLA + respons insiden |

## 17.6 Observabilitas

**Metrik (Prometheus / Grafana):**
- Tingkat keberhasilan/kegagalan login menurut alasan
- Jumlah sesi aktif
- Laju penerbitan token
- Durasi komputasi hash Argon2id (histogram)
- Laju pemicuan rate limit per endpoint
- Keberhasilan/kegagalan verifikasi MFA menurut tipe faktor
- Laju penguncian akun
- Peristiwa kompromi token family (peringatan kritis pada setiap kenaikan)

**Logging:** JSON terstruktur → ELK/Loki. Setiap permintaan dicatat dengan trace_id, identity_id, endpoint, status_code, latency_ms. Peristiwa keamanan dieskalasi ke SIEM.

**Tracing:** OpenTelemetry → Jaeger/Tempo. Distributed trace lengkap untuk alur login.

**Ambang Peringatan:**

| Peringatan | Ambang | Tingkat Keparahan |
|---|---|---|
| Tingkat kegagalan login | > 20% dalam jendela 5 menit | Warning |
| Laju penguncian akun | > 50 penguncian/menit | Critical |
| Kompromi token family | Setiap kejadian | Critical (PagerDuty) |
| Tingkat galat layanan (5xx) | > 1% dalam 1 menit | Critical |
| Latensi Redis | P99 > 50 ms | Warning |
| Kedaluwarsa sertifikat | Tersisa < 30 hari | Warning |

## 17.7 Pemulihan Bencana

| Skenario | RTO | RPO | Strategi |
|---|---|---|---|
| Kegagalan satu container | < 30 detik | 0 (stateless) | Docker memulai ulang container (`restart: unless-stopped`) |
| Kegagalan container PostgreSQL | < 1 menit | 0 | Docker memulai ulang container; data tetap di volume persisten |
| Kehilangan data total | < 4 jam | < 1 jam | PITR dari cadangan terenkripsi |

## 17.8 Strategi Pencadangan

| Data | Frekuensi | Retensi | Enkripsi |
|---|---|---|---|
| PostgreSQL | WAL berkelanjutan + base backup harian | WAL: 90 hari; snapshot: 30 hari | AES-256, kunci di Vault |
| Redis | RDB setiap 15 menit + AOF | 7 hari | Terenkripsi saat disimpan |
| Vault | Snapshot harian | 90 hari | Enkripsi native Vault |
| Topik audit Kafka | Berkelanjutan (volume persisten) | 365 hari | TLS saat transit + terenkripsi saat disimpan |

---

# 18. Risiko

## R-001: Denial of Service pada Argon2id

**Risiko:** Penyerang membanjiri endpoint login dengan pengenal unik sehingga menghabiskan CPU melalui komputasi hash.
**Kemungkinan:** Tinggi | **Dampak:** Tinggi
**Mitigasi:** Rate limiting di API Gateway sebelum komputasi hash; CAPTCHA setelah N kegagalan per IP; pemeriksaan awal yang ringan sebelum memanggil Argon2id.

## R-002: False Positive pada Rotasi Refresh Token

**Risiko:** Galat jaringan membuat klien mencoba ulang dengan token berstatus USED, memicu deteksi kompromi yang keliru dan mencabut sesi yang sah.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** Jendela toleransi 5 detik di mana token USED dapat dikirim ulang bila token baru belum sampai (server mengembalikan token baru yang sama). Percobaan ulang idempoten di sisi klien.

## R-003: Ketidaktersediaan Identity Context Memblokir Login

**Risiko:** Downtime Identity Context memblokir seluruh login yang memerlukan verifikasi identitas.
**Kemungkinan:** Sedang | **Dampak:** Tinggi
**Mitigasi:** Cache status identitas di Redis (TTL: 5 menit). Saat cache miss dan Identity tidak tersedia: kebijakan yang dapat dikonfigurasi (default: blokir login). Peringatan langsung saat Identity mengalami degradasi. Cache diinvalidasi oleh event Identity (FR-SESSION-007), sehingga suspensi dan penonaktifan tidak menunggu TTL habis. Jalur resolusi di Identity tidak bergantung pada Vault, Authority, maupun konteks lain (PRD Identity R-004).

## R-004: Kompromi Kunci Penandatangan JWT

**Risiko:** Kunci privat RSA yang terkompromi memungkinkan penerbitan token valid secara sembarang.
**Kemungkinan:** Sangat Rendah | **Dampak:** Kritis
**Mitigasi:** Penandatanganan dilakukan di dalam Vault Transit Engine (kunci privat tidak pernah berada di memori aplikasi); kemampuan rotasi kunci seketika; masa berlaku AT yang pendek (15 menit); introspeksi token untuk pencabutan real-time. *(Berlaku Fase 2; untuk Fase 1 lihat R-008.)*

## R-005: Session Fixation

**Risiko:** Penyerang mengelabui pengguna agar memakai session ID yang telah disiapkan sebelumnya, lalu membajaknya setelah autentikasi.
**Kemungkinan:** Rendah | **Dampak:** Tinggi
**Mitigasi:** Session ID selalu dibangkitkan di sisi server setelah autentikasi; acak secara kriptografis (UUID v4); token sesi MFA terpisah dari sesi final (dibuang setelah autentikasi selesai).

## R-006: Eksfiltrasi Secret TOTP melalui Kebocoran Basis Data

**Risiko:** Kebocoran basis data mengungkap secret TOTP, memungkinkan penyerang membangkitkan kode valid untuk seluruh pengguna.
**Kemungkinan:** Rendah | **Dampak:** Kritis
**Mitigasi:** Secret TOTP dienkripsi (AES-256-GCM); kunci dekripsi berada di Vault dan tidak pernah menyentuh DB; kredensial DB berumur pendek (TTL 1 jam via Vault dynamic secrets); kontrol akses tingkat baris pada `mfa_factors`.

## R-007: Integritas Log Audit yang Tidak Memadai

**Risiko:** Log audit diubah atau dihapus untuk menutupi pelanggaran keamanan.
**Kemungkinan:** Sedang | **Dampak:** Tinggi
**Mitigasi:** Peristiwa audit dipancarkan ke topik Kafka append-only bersamaan dengan penulisan DB; data Kafka disimpan 365 hari, dan write-only bagi Auth Service; hash chaining pada catatan audit (perusakan dapat terdeteksi).

## R-008: Kebocoran Secret HS256 pada Fase 1

**Risiko:** Secret HS256 dipegang oleh Auth Module dan API Gateway; kebocoran dari salah satunya memungkinkan pemalsuan Access Token dan Restricted Token yang valid.
**Kemungkinan:** Rendah | **Dampak:** Kritis
**Mitigasi:** Verifier dibatasi hanya API Gateway (tidak ada distribusi ke layanan hilir); secret ≥ 32 byte, disimpan sebagai konfigurasi rahasia dan tidak pernah di-commit; header `kid` memungkinkan rotasi seketika; masa berlaku AT pendek (15 menit); daftar pencabutan `jti` dan introspeksi tetap berlaku. Risiko ditutup oleh migrasi ke RS256 (F-011).

---

# 19. Pengembangan di Masa Depan

## Fase 2

**F-001: Alur Authorization Code + PKCE (atau app attestation) untuk Mobile Approval**
Corporate Portal dan Bank Administration Portal tidak butuh migrasi ini (§11.1/§16.1) — BFF keduanya sudah autentikasi ke Auth Service sebagai client confidential, yang sudah menutup celah `client_id` tak-terautentikasi yang dimiliki ROPC. `POST /api/v1/auth/mobile/login` (Mobile Approval) adalah satu-satunya client yang identitas app-nya belum dibuktikan secara kriptografis **dan** dapat dijangkau dari internet; perkuat lewat Authorization Code + PKCE atau app attestation platform (Play Integrity / App Attest), agar tidak lagi bergantung pada `client_id` yang diklaim sendiri di jalur itu juga. Sekaligus, ganti app lock lokal (FR-SESSION-006) dengan device-bound key: kunci privat di Secure Enclave/StrongBox yang hanya dapat dipakai setelah PIN/biometrik dan menandatangani setiap refresh, sehingga server dapat membuktikan app lock benar-benar dibuka.

**F-002: Passkey / Login Tanpa Kata Sandi**
Dukungan passkey penuh (kredensial FIDO2 yang dapat ditemukan dan disinkronkan melalui keychain platform). Pengguna login dengan biometrik tanpa kata sandi.

**F-003: Autentikasi Berbasis Risiko (ML)**
Mengganti aturan risiko statis dengan penilaian berbasis ML yang dilatih dari pola perilaku. Fraud Context menghasilkan skor risiko real-time; Authentication menyesuaikan faktor yang dibutuhkan secara dinamis.

**F-004: Autentikasi Berkelanjutan**
Sinyal verifikasi ulang berkala (entropi gerakan tetikus, ritme pengetikan) untuk sesi berhak istimewa tinggi, mewujudkan jaminan identitas berkelanjutan melampaui login awal.

**F-005: Federasi dengan Identity Provider Eksternal**
Federasi SAML 2.0 dan OIDC yang memungkinkan nasabah korporasi memakai IdP enterprise mereka sendiri (Azure AD, Okta) sebagai penyedia upstream. Modul Autentikasi berperan sebagai broker.

**F-006: Email sebagai Pengenal Login**
Mengaktifkan login email/kata sandi (arsitektur sudah mengakomodasi hal ini tanpa perubahan skema).

**F-007: MFA melalui Push Notification**
Faktor push notification mobile: Auth Module mengirim tantangan ke aplikasi Mobile Approval; pengguna menyetujui atau menolak melalui konfirmasi biometrik.

**F-008: Provisioning Hardware Security Key**
Alur kerja provisioning enterprise yang memungkinkan administrator mendaftarkan hardware key FIDO2 untuk pengguna sebelum login pertama.

**F-009: Masa Berlaku Sesi Adaptif**
Menyesuaikan masa berlaku sesi dan refresh token berdasarkan skor risiko — konteks berisiko tinggi mendapat token lebih pendek; perangkat tepercaya berisiko rendah mendapat masa berlaku lebih panjang dalam batas kebijakan.

**F-010: OpenID Connect Discovery**
Mempublikasikan dokumen `.well-known/openid-configuration` yang lengkap untuk konfigurasi otomatis klien OIDC.

**F-011: Migrasi Penandatanganan JWT dari HS256 ke RS256**
Mengganti secret HS256 Fase 1 dengan RS256 yang kunci privatnya berada di Vault Transit Engine (didukung HSM), mempublikasikan JWKS (FR-TOKEN-007), dan memungkinkan layanan hilir memverifikasi token secara lokal. Cutover berbasis `kid` sesuai §16.3; menutup R-008.

**F-012: BFF untuk Bank Administration Portal** *(dipindahkan ke Fase 1)*
Dipenuhi pada Fase 1 oleh Laravel sebagai BFF (§11.1, §16.7). Nomor ini dipertahankan agar rujukan yang sudah ada tetap valid.

**F-013: Service Konsumen Stream**
Service backend mandiri, setingkat dengan Modul Autentikasi, yang mengonsumsi `WatchSessionRevocations` dan `WatchMfaChallenge` (§10.5.3) sehingga BFF tidak memegang stream gRPC. Service ini adalah pemanggil gRPC tersendiri yang masuk daftar pemanggil `service` streaming (§5 Konvensi Platform).
- **Pencabutan sesi:** service meneruskan event pencabutan ke BFF, lalu tiap BFF menghapus sesinya sendiri; service tidak menulis ke session store milik BFF. Mekanisme ini hanya mempercepat logout. Event yang terlewat tidak boleh membuat sesi yang sudah dicabut tetap dapat dipakai: penegakannya tetap pencabutan token dan penolakan refresh (§16.7).
- **Push MFA:** bergantung pada F-007. Service hanya meneruskan status challenge (mis. `APPROVED`), tidak pernah token. BFF kemudian menyelesaikan login ke Auth Service dan membuat sesi.
- **Perlu dirancang:** nama service, kanal pengiriman ke BFF dan peramban, serta cara mengotorisasi peramban yang belum login untuk memantau challenge miliknya sendiri.

---

**Kendali Dokumen**

| Versi | Tanggal | Penulis | Perubahan |
|---|---|---|---|
| 1.0.0 | 2026-06-30 | Platform Architecture Team | Draf awal |
| 1.1.0 | 2026-12-26 | Platform Architecture Team | Menetapkan security key (FIDO2) sebagai faktor premium berlisensi; menyebut `GetMfaPolicy`, `GetRoles`, dan `CheckPermission`; nama izin penerbitan secret menjadi `auth.client_secret.issue` |
| 1.2.0 | 2027-01-02 | Platform Architecture Team | Penyiapan akun sebelum token terbit (FR-LOGIN-007, `/auth/setup/*`, `SETUP_REQUIRED`) untuk ganti kata sandi wajib, verifikasi ponsel, dan pendaftaran MFA |
| 1.3.0 | 2027-01-02 | Platform Architecture Team | Lupa kata sandi untuk Bank Administrator (`/auth/admin/password/forgot`); token reset terikat realm; reset memperbarui masa berlaku dan menghapus `force_password_change`; token reset yang kedaluwarsa tidak lagi mengubah status kata sandi |
| 1.4.0 | 2027-01-02 | Platform Architecture Team | Tindakan keamanan akun oleh Bank Administrator (FR-LOGIN-008, §11.8): logout paksa, paksa ganti kata sandi, dan buka kunci; perintah darurat `unlock-bank-admin`; `AdminForceLogout` didefinisikan; `DELETE /auth/sessions` versi admin digantikan |

**Peninjauan Diperlukan Dari:** Security Architecture, Platform Engineering, Compliance, QA Lead, Mobile Engineering Lead

**Persetujuan Diperlukan Dari:** Chief Architect, CISO, Head of Product — Banking Platform
