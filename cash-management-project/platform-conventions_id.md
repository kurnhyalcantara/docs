# Konvensi Platform Backend
## Platform Cash Management (Corporate Banking)

**Versi Dokumen:** 0.2.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2026-12-26
**Dokumen Terkait:** `authentication-module-prd_id.md` (PRD Modul Autentikasi), `identity-module-prd_id.md` (PRD Modul Identity), `bank-administration-portal-prd_id.md` (PRD Bank Administration Portal)

---

# Daftar Isi

1. Tujuan dan Cakupan
2. Arsitektur Service
3. Tumpukan Teknologi
4. Transport API
5. Jaringan dan Otorisasi Pemanggil
6. Konteks Pengguna dari API Gateway (`X-Authenticated-User`)
7. Kontrak Respons REST
8. Penanganan Galat gRPC dan Stream
9. Domain Event: Outbox dan Inbox

---

# 1. Tujuan dan Cakupan

Dokumen ini memuat aturan yang berlaku untuk **seluruh service backend** platform, antara lain Authentication, Identity, Notification, Corporate, dan Fraud/Risk. PRD tiap modul hanya memuat hal yang khusus modul itu (kontrak endpoint, RPC, event, data) dan merujuk ke dokumen ini untuk sisanya.

- PRD modul boleh menambah aturan yang lebih ketat, tetapi tidak boleh melonggarkan aturan di dokumen ini.
- Aturan yang hanya dipakai satu modul tetap ditulis di PRD modul tersebut.
- Implementasi bersama berada di `kingler` (pustaka platform), `temtem` (template service), dan `probopass` (kontrak gRPC).

# 2. Arsitektur Service

## 2.1 Gaya Arsitektur

Hexagonal Architecture (Ports and Adapters) + Clean Architecture. Setiap modul adalah microservice yang dapat di-deploy secara independen. Kode dikelompokkan per tanggung jawab, bukan per fitur: `domain`, `usecase`, `repository` (port dan adapter outbound), dan `delivery` (sisi inbound: REST, gRPC, dan consumer event, termasuk validasi input).

## 2.2 Struktur Direktori

```
<service>/
├── cmd/server/                # entrypoint (serve, migrate)
├── container/                 # composition root: wiring manual
└── internal/
    ├── domain/                # entity, invarian, error domain (murni)
    ├── usecase/               # use case — dipakai oleh seluruh adapter inbound
    ├── repository/            # port + adapter outbound (basis data, cache, Vault, client service lain, katalog kode respons)
    └── delivery/
        ├── http/              # router chi, middleware HTTP, handler REST (ditulis manual)
        ├── grpc/              # service gRPC internal + service streaming
        ├── event/             # consumer Kafka, idempoten lewat inbox kingler
        ├── dto/               # struktur input + aturan validasi (tag `validate`)
        └── mapper/            # DTO REST ↔ use case, Protobuf ↔ use case, payload event ↔ use case
```

## 2.3 Ketentuan Delivery

1. **Delivery tipis** — `delivery/http`, `delivery/grpc`, dan `delivery/event` hanya memetakan request atau event ke input use case (lewat validator `kingler` dan `mapper`) dan hasilnya kembali ke response. Tidak ada logika bisnis di delivery.
2. **Validator hanya memeriksa bentuk input** — field wajib, panjang, format, dan enum. Aturan bisnis berada di `domain`. Validasi memakai `kingler/pkg/validator`, yang membaca tag `validate` di DTO dan menghasilkan `ERR-REQUEST-003`; service tidak menulis validator sendiri. Handler REST memanggil `httpapi.PreparingRequest`, yang membaca body JSON (`ERR-REQUEST-001` bila tidak terbaca) lalu memvalidasinya. Input tanpa body JSON, seperti request gRPC dan parameter path, divalidasi langsung dengan `validator.Validate`.

## 2.4 Statelessness

Seluruh container service bersifat stateless, sehingga dapat dijalankan lebih dari satu instance. State dieksternalisasi ke PostgreSQL, Redis, atau Vault. Rincian per modul ada di PRD modul tersebut.

# 3. Tumpukan Teknologi

| Lapisan | Teknologi | Alasan |
|---|---|---|
| Runtime | Go 1.26+ | Performa tinggi, penggunaan memori rendah, deployment sebagai binary statis tunggal |
| Framework | `go-chi/chi` v5; `grpc-go` | REST ditulis manual dengan router chi, tanpa code generator; gRPC hanya untuk RPC internal antar service dan streaming (§4.1) |
| Protokol API (utama) | REST/JSON over HTTPS | Seluruh interaksi unary (request–response); paling mudah dikonsumsi BFF, aplikasi mobile, dan API gateway |
| Protokol API (sekunder) | gRPC (`grpc-go`) + Protocol Buffers v3 | Unary antar service backend (bukan BFF) dan kebutuhan streaming (server, client, bidirectional); lihat §4 |
| Tooling Kontrak | Buf (`buf lint`, `buf breaking`) | Linting dan deteksi breaking change pada kontrak `.proto` |
| Repositori Kontrak | `probopass` (`github.com/kurnhyalcantara/probopass`) | Kontrak terpusat: `.proto` untuk gRPC beserta stub Go hasil generate |
| Pustaka Platform | `kingler` (`github.com/kurnhyalcantara/kingler`) | Inisialisasi platform bersama (logger, telemetry, server gRPC, router dan middleware HTTP, PostgreSQL, Redis, Kafka, outbox/inbox), model error `apperror`, validasi input `validator`, dan katalog kode respons `errcatalog` |
| Basis Data | PostgreSQL 16 | Kepatuhan ACID, ekstensi enkripsi yang kuat |
| Cache | Redis 7 | Cache dan penghitung berlatensi rendah |
| Message Broker | Apache Kafka | Pengiriman domain event yang durabel dan terurut |
| Manajemen Rahasia | HashiCorp Vault | Integrasi HSM, rotasi rahasia, kredensial dinamis |
| API Gateway | Kong Gateway (OSS, mode DB-less dengan konfigurasi deklaratif) | Validasi token, rate limit, routing, dan `X-Authenticated-User` (§6) |
| Frontend dan BFF | Next.js (Corporate Portal), Laravel (Bank Administration Portal) | Peramban hanya berbicara dengan BFF portalnya; seluruh panggilan BFF ke backend melewati Kong (§5.3) |
| Kontainer | Docker + Docker Compose | Menjalankan seluruh service dan infrastruktur pendukung di satu mesin (§5.1) |
| Observabilitas | OpenTelemetry + Grafana Stack | Distributed tracing, metrik, agregasi log |

# 4. Transport API

Transport ditentukan oleh pola komunikasi yang dibutuhkan, bukan oleh preferensi teknologi.

## 4.1 Aturan Pemilihan Transport

| Pola Komunikasi | Transport | Keterangan |
|---|---|---|
| Unary — dipanggil BFF, aplikasi mobile, atau melalui API Gateway | **REST/JSON** | Default untuk seluruh kapabilitas. BFF hanya mengakses port REST dan **tidak boleh** memakai gRPC unary. |
| Unary — komunikasi antar service backend (service-to-service) | **gRPC** | Hanya untuk pemanggil service backend lain di network internal, bukan BFF. REST antar service backend **tidak diizinkan** (§5.2). |
| Server streaming (satu request → banyak response) | gRPC | Server mendorong rangkaian pesan ke client melalui satu stream. |
| Client streaming (banyak request → satu response) | gRPC | Client mengirim rangkaian pesan, server membalas satu ringkasan. |
| Bidirectional streaming (banyak ↔ banyak) | gRPC | Kedua pihak mengirim pesan secara independen di atas satu stream. |

**Aturan keputusan:**
1. Kebutuhan yang dikonsumsi BFF, aplikasi mobile, atau lalu lintas dari API Gateway dan dapat dipenuhi dengan satu request dan satu response **wajib** diekspos sebagai REST.
2. Kebutuhan unary yang **hanya** dikonsumsi service backend lain **wajib** diekspos sebagai gRPC unary. Bila kapabilitas yang sama juga dibutuhkan BFF, kapabilitas tersebut tetap diekspos via REST untuk BFF; keduanya dilayani oleh use case yang sama dan didefinisikan di kedua kontrak.
3. gRPC streaming dipakai bila kebutuhan secara inheren memerlukan salah satu dari tiga pola streaming di atas, siapa pun konsumennya (selama berada di network internal). Polling REST berinterval pendek yang membebani sistem merupakan sinyal bahwa kebutuhan tersebut sebaiknya dipindah ke server streaming.

## 4.2 Kontrak dan Versi

1. **REST** — kontraknya spesifikasi endpoint di §11 PRD modul. Tidak ada code generator maupun file kontrak terpisah: handler, DTO request/response, dan registrasi route ditulis manual di service. REST terversi di path (`/api/v1/<modul>/...`); perubahan yang tidak kompatibel dirilis di `/api/v2`. Tidak ada deteksi breaking change otomatis: perubahan §11 ditinjau lewat review dokumen. Kesesuaian handler dengan §11 (path, method, field request/response, status HTTP, dan kode respons) dijaga oleh test handler di CI service.
2. **gRPC** — kontraknya `.proto` di `probopass`, dengan package `probopass.<modul>.v1`; perubahan yang tidak kompatibel dirilis di package versi baru. CI menjalankan `buf lint` dan `buf breaking`. Stub Go dipublikasikan lewat module `probopass`, sehingga service tidak men-generate ulang. Kontrak gRPC tidak disimpan di repository service.
3. **Tanpa kode REST bersama** — `probopass` tidak memublikasikan kode Go untuk REST, baik type server maupun client, karena REST antar service tidak diizinkan.
4. **RPC publik tidak ada di gRPC** — kapabilitas untuk BFF tidak didefinisikan di `.proto`, dan tidak ada anotasi `google.api.http`.
5. **Pemisahan service unary dan streaming** — RPC unary antar service ditempatkan pada `service` Protobuf tersendiri (mis. `Internal<Modul>Service`), terpisah dari `service` streaming, agar otorisasi per kelompok pemanggil mudah ditegakkan.

## 4.3 Port dan Server

1. **Port terpisah** — port REST dan port gRPC dipisah, sehingga konsumen tepi dan service backend memakai pintu yang berbeda (§5.2).
2. **Server gRPC opsional** — REST tidak bergantung pada server gRPC; server gRPC hanya dijalankan bila ada RPC internal atau streaming yang dirilis.
3. **Pemisahan konsumen per port, dua arah** — port REST hanya melayani Kong; port gRPC hanya melayani service backend yang tercantum per RPC (§5.2).

# 5. Jaringan dan Otorisasi Pemanggil

## 5.1 Model Jaringan (Docker Compose)

- Seluruh service, basis data, dan infrastruktur pendukung berjalan sebagai container di Docker Compose, dalam satu network internal (`backend`).
- Hanya Kong dan kedua frontend (Next.js dan Laravel) yang mem-publish port ke host. Service backend, PostgreSQL, Redis, Kafka, dan Vault hanya membuka port di network internal (`expose`, bukan `ports`).
- Container di network internal saling dipercaya: tidak ada enkripsi maupun verifikasi identitas antar container. Ini diterima karena seluruh container dijalankan oleh satu pemilik dan tidak ada data nasabah asli. Konsekuensinya, container mana pun di network internal secara teknis dapat memanggil port REST atau gRPC service mana pun.

```yaml
# docker-compose.yml (cuplikan)
networks:
  backend: {}

services:
  kong:
    image: kong:3
    ports: ["8000:8000"]            # satu-satunya pintu masuk API dari host
    networks: [backend]
  corporate-portal:                 # Next.js (BFF Corporate Portal)
    ports: ["3000:3000"]
    networks: [backend]
  identity-svc:
    expose: ["8080", "9090"]        # REST dan gRPC, hanya di network internal
    networks: [backend]
```

## 5.2 Aturan Pemanggil

Aturan berikut adalah aturan desain. Di Docker Compose, aturan ini dijaga lewat kontrak dan review kode, bukan oleh jaringan.

- **Port REST** hanya untuk Kong. BFF dan aplikasi mobile memanggil service lewat Kong, tidak langsung.
- **REST antar service backend tidak diizinkan.** Tidak ada client REST antar service yang disediakan; kebutuhan service backend diarahkan ke `service` gRPC internal.
- **Port gRPC** hanya untuk service backend yang tercantum per RPC di PRD modul. BFF tidak memakai gRPC.

## 5.3 Kredensial Client BFF

BFF adalah OAuth confidential client: berjalan di server, sehingga aman menyimpan secret. Seluruh panggilan BFF melewati Kong, termasuk login dan refresh token di Authentication.

- **Consumer Kong.** Setiap BFF didaftarkan sebagai consumer Kong (mis. `corporate-portal-bff`, `bank-admin-bff`) dengan kredensial plugin `basic-auth`. Secret diisi lewat environment variable saat konfigurasi deklaratif Kong dimuat, tidak ditulis di file yang di-commit.
- **Route yang memakai kredensial client.** BFF mengirim `client_id` dan `client_secret` lewat header `Authorization: Basic` hanya ke route yang mengaktifkan plugin `basic-auth` (ditetapkan PRD modul). Plugin memakai `hide_credentials: true`, sehingga header itu tidak diteruskan ke service. Route seperti ini adalah route yang belum memiliki token (mis. login, verifikasi MFA, refresh). Panggilan yang membawa Access Token cukup mengirim `Authorization: Bearer`, tanpa kredensial Basic; BFF dikenali dari klaim `aud` token portal web, karena token itu hanya dipegang server BFF.
- **Route khusus satu BFF.** Sebagian route hanya boleh dipanggil satu BFF, mis. `/auth/login` hanya untuk `corporate-portal-bff`. Setiap consumer BFF dimasukkan ke grup `acl` tersendiri, dan plugin `acl` di route tersebut hanya mengizinkan grup BFF yang dituju. Kredensial yang tidak ada atau salah ditolak `basic-auth` (HTTP 401), dan consumer di luar grup itu ditolak `acl` (HTTP 403). Kedua penolakan memakai body bawaan Kong, bukan format §7, karena penyebabnya konfigurasi BFF yang salah, bukan kesalahan pengguna akhir.
- **Route bersama dengan client lain.** Aplikasi mobile tidak diberi kredensial client, karena secret bersama yang dibagikan ke semua instalasi aplikasi tidak dapat dirahasiakan (public client). Bila route yang sama dipanggil BFF dan aplikasi mobile, `basic-auth` dikonfigurasi dengan consumer `anonymous`, sehingga request tanpa kredensial diteruskan sebagai anonim. Request dengan kredensial yang salah juga diteruskan sebagai anonim, bukan ditolak; karena itu service wajib menolak request anonim untuk sesi atau token milik portal web.
- **Identitas client diteruskan Kong.** Setelah kredensial diverifikasi, Kong meneruskan `X-Consumer-Username` (dan `X-Anonymous-Consumer: true` untuk anonim). Service membaca header ini hanya di route yang memakai `basic-auth`, karena di route itu Kong selalu menimpa nilai kiriman client. Identitas ini menentukan realm, klaim `aud`, dan kebijakan sesi (PRD Autentikasi FR-LOGIN-001a). Nilai di body request tidak pernah dipakai untuk menentukannya.

# 6. Konteks Pengguna dari API Gateway (`X-Authenticated-User`)

API Gateway (Kong) memvalidasi Access Token pada setiap request (verifikasi JWT dan daftar pencabutan `jti`, atau introspeksi; lihat PRD Autentikasi FR-TOKEN-002, FR-TOKEN-005, FR-TOKEN-006), lalu meneruskan klaimnya ke service di belakangnya dalam satu header `X-Authenticated-User` berisi JSON. Header ini adalah sumber identitas pengguna bagi service domain: service tidak memverifikasi JWT sendiri (PRD Autentikasi §16.3) dan tidak memanggil Authentication untuk mengambil konteks sesi.

```
X-Authenticated-User: {"identity_id":"identity_01H9XZ...","corporate_id":"7c9e6679-7425-40de-944b-e07fc1f90ae7","session_id":"sess_01H9XZ7K2...","device_id":"dev_xyz789...","aud":["corporate-portal"],"aal":"AAL2","amr":["pwd","otp","mfa"],"roles":["payment_maker"]}
```

| Field | Sumber klaim | Keterangan |
|---|---|---|
| `identity_id` | `sub` | Wajib. Principal yang terautentikasi (pengguna atau API client) |
| `corporate_id` | `corporate_id` | Kosong untuk realm bank |
| `session_id` | `session_id` | Kosong untuk token client credentials (PRD Autentikasi FR-TOKEN-008) |
| `device_id` | `device_id` | Kosong bila token tidak terikat perangkat |
| `aud` | `aud` | Array string; audiens token, dipakai untuk membatasi endpoint per portal |
| `aal` | `aal` | `AAL1`/`AAL2`/`AAL3` |
| `amr` | `amr` | Array string, nilai RFC 8176 (PRD Autentikasi FR-TOKEN-001) |
| `roles` | `roles` | Array string; peran pengguna dari Authority. Kosong (`[]`) bila tidak ada peran |

Seluruh nilai bertipe string (kecuali `aud`, `amr`, dan `roles`, array string), sesuai konvensi kontrak §7. Field yang kosong diisi `""` (atau `[]` untuk array), bukan dihilangkan.

Ketentuan:
1. **Header dari client dibuang.** Kong menghapus `X-Authenticated-User` yang dikirim client sebelum menambahkan nilainya sendiri. Request ke endpoint yang mensyaratkan token, tetapi tokennya tidak valid, ditolak di Kong dan tidak diteruskan. Header dibuat oleh langkah custom Kong (`pre-function` atau plugin Lua kecil), karena plugin bawaan Kong OSS tidak membentuk JSON ini. Langkah yang sama juga menentukan `X-Client-IP`: dipercaya dari BFF bila `aud` token adalah portal web, selain itu diisi IP koneksi (PRD Autentikasi §16.9).
2. **Dipercaya karena hanya Kong yang menjadi pintu masuk.** Header tidak ditandatangani. Dari luar, satu-satunya jalan ke port REST service adalah Kong, karena service tidak mem-publish port ke host (§5.1). Di dalam network internal, header dipercaya apa adanya; container lain secara teknis dapat mengirim header palsu, dan risiko ini diterima (§5.1). Di `kingler`, header dibaca middleware `httpapi.AuthenticatedUser`.
3. **Header tidak sah ditolak.** Header yang tidak ada, muncul lebih dari sekali, bukan JSON yang valid, atau `identity_id`-nya kosong membuat request ditolak sebagai tidak terautentikasi (HTTP 401). Service tidak jatuh kembali ke membaca `Authorization`.
4. **Propagasi antar service.** Bila service A memanggil service B lewat gRPC dalam rangka request pengguna, A meneruskan JSON yang sama tanpa diubah sebagai metadata gRPC `x-authenticated-user`. B memercayainya karena network internal dipercaya (§5.1). Service tidak boleh membuat atau mengubah konteks pengguna sendiri.
5. **Pemrosesan asinkron.** Consumer Kafka dan job terjadwal tidak memiliki header ini. Konteks pengguna yang dibutuhkan dibawa di payload event.
6. **Kesegaran.** Isi header mencerminkan token yang divalidasi pada request itu. Token yang dicabut berhenti diteruskan begitu `jti`-nya masuk daftar pencabutan; tidak ada cache konteks sesi di service domain.

# 7. Kontrak Respons REST

## 7.1 Aturan Umum

- JSON, wajib HTTPS, terversi di path (§4.2).
- Respons dirender oleh renderer HTTP `kingler`.
- **Status HTTP:** 200 untuk seluruh respons sukses dan seluruh error bisnis (kredensial tidak valid, data tidak ditemukan, body request tidak valid, dll.). Tidak ada respons 204 No Content. Yang tetap memakai status HTTP asli: keluarga rate limit (429), error sistem (5xx), dan pengecualian lain yang ditetapkan PRD modul.
- Setiap body respons, sukses maupun galat, selalu membawa `code`, `code_client`, `title`, dan `detail` di level atas.
- **Seluruh field skalar pada request dan response bertipe string**: angka dan boolean ditulis sebagai string (mis. `"expires_in": "900"`); array dan objek tetap, dengan elemen bertipe string.
- Galat tanpa kode bisnis (kegagalan tak terduga) dikembalikan dengan `code` `ERR-SYSTEM-001` dan status HTTP asli.

## 7.2 Respons Galat

Galat mengikuti RFC 7807, tanpa field `status`. Contoh error bisnis (HTTP 200):

```json
{
  "code": "ERR-LOGIN-001",
  "code_client": "02",
  "detail": "The provided credentials are incorrect.",
  "instance": "/api/v1/auth/login",
  "title": "Invalid Credentials",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890",
  "type": "https://auth.bank.com/errors/ERR-LOGIN-001"
}
```

`type` adalah URL dasar ditambah `code` (`about:blank` bila URL dasar tidak dikonfigurasi); `title` dan `detail` berasal dari katalog kode respons (§7.4); `instance` adalah path request; `trace_id` berasal dari trace OpenTelemetry aktif atau header `X-Request-Id` dan dihilangkan bila keduanya tidak ada. Data tambahan error dirender di dalam objek `data`; `data` dihilangkan bila error tidak membawa data tambahan. `type` hanya pengenal jenis error: URL-nya tidak dijamin dapat dibuka, dan client membedakan error lewat `code`.

## 7.3 Respons Sukses

```json
{
  "code": "00",
  "code_client": "00",
  "title": "Success",
  "detail": "The request was processed successfully.",
  "data": {}
}
```

`code` dan `code_client` selalu `"00"`. `title` dan `detail` di-resolve dari katalog dengan `rc` `00`: baris `rc_feature` untuk fitur tersebut bila ada, selain itu baris umum `00` di `rc_general`. `data` berisi payload endpoint; endpoint tanpa payload mengirim `data` sebagai objek kosong `{}`. `type`, `instance`, dan `trace_id` tidak disertakan pada respons sukses.

## 7.4 Katalog Kode Respons

`title` dan `detail` tidak ditulis di kode: keduanya di-resolve dari tabel basis data service sendiri lewat `kingler/pkg/errcatalog`, yang menerima koneksi `database/sql` dan client Redis yang sudah terhubung. Nama tabel sama di semua service dan fitur:

| Urutan | Tabel | Kunci | Kolom |
|---|---|---|---|
| 1 | `rc_feature` | `rc` dan `type` (fitur, mis. `"POST /api/v1/auth/login"`) | `rc`, `type`, `title`, `description` |
| 2 | `rc_general` | `rc` | `rc`, `title`, `description` |
| 3 | – | – | Pesan fallback tetap, agar respons selalu terbentuk |

- `rc` adalah kode bisnis (mis. `ERR-LOGIN-001`) atau kode sukses `00`. Resolusi dicoba di `rc_feature` lebih dulu; bila tidak ada, jatuh ke `rc_general`.
- Bila `rc` tidak ada di kedua tabel, dipakai pesan fallback: `title` "Terjadi Kesalahan" dan `detail` "Kami belum dapat memproses permintaan Anda. Silakan coba beberapa saat lagi. Jika masih terjadi, hubungi layanan bantuan." Field `code` tetap berisi kode aslinya. Khusus kode sukses `00`, fallback-nya `title` "Berhasil" dan `detail` "Permintaan Anda berhasil diproses."
- Hasil (termasuk "tidak ditemukan") di-cache di Redis selama 10 menit (dapat dikonfigurasi) dan dipakai bersama oleh semua instance service. Kegagalan query dicatat di log, diperlakukan sebagai "tidak ditemukan" pada langkah itu, dan tidak di-cache.
- Seluruh cache katalog satu service disimpan di satu hash Redis dengan key `<service>:errcatalog` (mis. `temtem:errcatalog`), karena tiap service memiliki tabel katalognya sendiri. Setelah baris `rc_feature` atau `rc_general` diubah dan di-commit, key itu dihapus (`DEL <service>:errcatalog`) agar perubahan langsung berlaku di semua instance tanpa restart. Bila key tidak dihapus, perubahan berlaku paling lambat setelah masa cache habis.
- Bila Redis tidak dapat dijangkau atau lambat merespons, katalog dibaca langsung dari basis data; respons tidak boleh gagal karena cache.

## 7.5 Kode Umum

Kode berikut berlaku di semua service dan wajib ada di `rc_general`:

| Kode | Arti |
|---|---|
| `00` | Sukses |
| `ERR-SYSTEM-001` | Kegagalan sistem atau tak terduga |
| `ERR-REQUEST-001` | Body request tidak dapat dibaca (bukan JSON yang valid, tipe field salah, atau lebih dari 1 MB) |
| `ERR-REQUEST-003` | Field tidak valid (wajib diisi, format, panjang, atau enum); `data` berisi nama field dan aturan yang dilanggar |
| `ERR-REQUEST-*` lainnya | Galat validasi request lain; nomor kode ditetapkan di katalog bersama |

Kode khusus modul memakai prefiks modulnya (mis. `ERR-LOGIN-*`, `ERR-IDN-*`) dan dicantumkan di PRD modul.

# 8. Penanganan Galat gRPC dan Stream

- **Paritas kode galat** — use case mengembalikan error berkode bisnis (`code`, `code_client`, dan data tambahan). Interceptor `AppError` memetakannya ke gRPC status code standar (`INVALID_ARGUMENT`, `UNAUTHENTICATED`, `PERMISSION_DENIED`, `NOT_FOUND`, `ALREADY_EXISTS`, `INTERNAL`) dan melampirkan `google.rpc.ErrorInfo`: `reason` berisi `code`, sedangkan `metadata` berisi `code_client`, `feature` (nama lengkap method gRPC), dan data tambahan. Status code menentukan kategori error serta dipakai untuk metrik dan retry; keputusan bisnis pemanggil memakai `code`. Teks manusiawi (`title`, `detail`) tidak dikirim lewat gRPC: di tepi REST keduanya di-resolve dari katalog kode respons (§7.4).
- **Sukses tanpa kode** — message gRPC hanya memuat payload; `err == nil` berarti sukses.
- **Sisi pemanggil** — koneksi gRPC keluar dipasangi interceptor `ClientAppError` (`kingler`), sehingga error upstream diterima sebagai `apperror` yang sama: error bisnis tetap membawa `code`, `code_client`, dan data tambahannya, sedangkan kegagalan transport dan error sistem upstream menjadi `ERR-SYSTEM-001`. Adapter pemanggil memutuskan secara eksplisit apakah meneruskan kode upstream ke kliennya atau memetakannya ke kode sendiri; cakupan lookup katalog selalu memakai fitur milik service pemanggil.
- **Pengelolaan stream** — setiap stream wajib memiliki batas umur (max connection age), keepalive, dan batas jumlah stream konkuren per pemanggil, agar stream berumur panjang tidak menghalangi restart container maupun menghabiskan resource.
- **Observabilitas** — interceptor gRPC dan middleware HTTP OpenTelemetry dipasang untuk seluruh RPC dan endpoint; pemanggil gRPC memperoleh konteks trace lewat propagasi OpenTelemetry standar. Metrik per stream (durasi, jumlah pesan, alasan penutupan) dicatat terpisah dari metrik REST.

# 9. Domain Event: Outbox dan Inbox

## 9.1 Outbox

Setiap service memiliki tabel `outbox` sendiri di basis datanya, termasuk migrasi dan relay-nya; `kingler` hanya menyediakan skema standar dan kode relay. Service lain tidak boleh mengakses tabel ini dan hanya menerima event lewat Kafka.

1. Domain event ditulis ke tabel `outbox` dalam transaksi basis data yang sama dengan perubahan state aggregate.
2. Proses relay latar belakang membaca outbox dan mempublikasikan ke Kafka.
3. Setelah Kafka meng-acknowledge seluruh batch, kolom `sent_at` pada baris tersebut diisi.

Hal ini menjamin pengiriman at-least-once tanpa transaksi terdistribusi. Implementasinya memakai `kingler/pkg/platform/outbox`.

```sql
CREATE TABLE outbox (
    id         BIGSERIAL   PRIMARY KEY,
    event_id   UUID        NOT NULL UNIQUE,
    topic      TEXT        NOT NULL,
    key        TEXT        NOT NULL DEFAULT '',  -- Kafka record key (§9.3)
    payload    BYTEA       NOT NULL,             -- envelope event (JSON), §9.5
    headers    JSONB       NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    sent_at    TIMESTAMPTZ
);
CREATE INDEX outbox_unsent_idx ON outbox (id) WHERE sent_at IS NULL;
CREATE INDEX outbox_sent_at_idx ON outbox (sent_at) WHERE sent_at IS NOT NULL;
```

## 9.2 Relay

- Hanya satu relay yang aktif per database (leader election lewat advisory lock PostgreSQL); instance lain siaga.
- Event dipublikasikan per batch, berurutan menurut `id`.
- Bila publikasi gagal, seluruh batch tetap belum terkirim dan dicoba ulang dengan backoff. Tidak ada dead-letter, sehingga satu event yang terus gagal menahan event sesudahnya. Alert wajib dipasang pada metrik `outbox.oldest_unsent_age`; kegagalan juga dicatat di log dan metrik `outbox.publish_errors`.
- Baris yang sudah terkirim dihapus setelah 72 jam. Tabel outbox bukan arsip audit; retensi audit ada di topik Kafka.

## 9.3 Kafka Record Key

Kafka hanya menjamin urutan di dalam satu partisi, dan partisi dipilih dari hash record key. Kolom `key` diisi use case saat menulis event, dengan ID entitas yang urutan event-nya harus terjaga (mis. `identity_id`). Event dengan key yang sama selalu masuk partisi yang sama dan diproses berurutan; event dengan key berbeda tetap diproses paralel.

- Key yang dipakai tiap event ditetapkan di PRD modul.
- Bila event tidak terkait entitas yang urutannya perlu dijaga, `key` dibiarkan kosong (`''`) dan event dibagi ke partisi tanpa jaminan urutan.
- Jumlah partisi topik tidak diubah setelah topik dipakai, karena perubahan jumlah partisi memindahkan key ke partisi lain dan merusak urutan selama masa transisi.

## 9.4 Inbox (Consumer Idempoten)

Karena event yang sama dapat terkirim lebih dari sekali, setiap consumer wajib idempoten. Consumer memakai `kingler/pkg/platform/inbox`: tabel `processed_events` mencatat `event_id` yang sudah diproses, dan event dengan `event_id` yang sama diabaikan. Tabel `processed_events` berada di basis data service consumer.

## 9.5 Envelope Event

Seluruh event dipublikasikan ke Kafka dengan envelope berikut. Envelope disimpan utuh sebagai `payload` pada tabel `outbox`; `event_id` berupa UUID dan nilainya sama dengan kolom `event_id` serta header Kafka `event_id` yang dipakai consumer untuk de-duplikasi:

```json
{
  "event_id": "3f2b8c1e-9a4d-4e6b-b7c2-5d1f0a9e8c34",
  "event_type": "auth.LoginSucceeded",
  "event_version": "1.0",
  "occurred_at": "2026-06-30T09:00:00.000Z",
  "aggregate_type": "AuthenticationSession",
  "aggregate_id": "sess_01H9XZ...",
  "correlation_id": "corr_abc123...",
  "source_service": "authentication-module",
  "payload": { ... }
}
```

`event_type` berprefiks nama modul (mis. `auth.`, `identity.`). Payload tiap event ditetapkan di PRD modul.
