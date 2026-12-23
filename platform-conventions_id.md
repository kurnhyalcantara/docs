# Konvensi Platform Backend
## Platform Cash Management (Corporate Banking)

**Versi Dokumen:** 0.1.0
**Klasifikasi:** Internal — Rahasia
**Status:** Draf untuk Peninjauan
**Tanggal:** 2026-12-23
**Dokumen Terkait:** `authentication-module-prd_id.md` (PRD Modul Autentikasi), `identity-module-prd_id.md` (PRD Modul Identity), `adr/0001-rest-chi-grpc-internal.md`

---

# Daftar Isi

1. Tujuan dan Cakupan
2. Arsitektur Service
3. Tumpukan Teknologi
4. Transport API
5. Otorisasi Pemanggil di Mesh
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
        ├── dto/               # struktur input + aturan validasi
        ├── validator/         # validasi input → error berkode bisnis
        └── mapper/            # DTO REST ↔ use case, Protobuf ↔ use case, payload event ↔ use case
```

## 2.3 Ketentuan Delivery

1. **Delivery tipis** — `delivery/http`, `delivery/grpc`, dan `delivery/event` hanya memetakan request atau event ke input use case (lewat `delivery/validator` dan `mapper`) dan hasilnya kembali ke response. Tidak ada logika bisnis di delivery.
2. **Validator hanya memeriksa bentuk input** — field wajib, panjang, format, dan enum. Aturan bisnis berada di `domain`.

## 2.4 Statelessness

Seluruh pod bersifat stateless. State dieksternalisasi ke PostgreSQL, Redis, atau Vault. Rincian per modul ada di PRD modul tersebut.

# 3. Tumpukan Teknologi

| Lapisan | Teknologi | Alasan |
|---|---|---|
| Runtime | Go 1.26+ | Performa tinggi, penggunaan memori rendah, deployment sebagai binary statis tunggal |
| Framework | `go-chi/chi` v5; `grpc-go` | REST ditulis manual dengan router chi, tanpa code generator; gRPC hanya untuk RPC internal antar service dan streaming (lihat ADR-0001) |
| Protokol API (utama) | REST/JSON over HTTPS | Seluruh interaksi unary (request–response); paling mudah dikonsumsi BFF, aplikasi mobile, dan API gateway |
| Protokol API (sekunder) | gRPC (`grpc-go`) + Protocol Buffers v3 | Unary antar service backend (bukan BFF) dan kebutuhan streaming (server, client, bidirectional); lihat §4 |
| Tooling Kontrak | Buf (`buf lint`, `buf breaking`) | Linting dan deteksi breaking change pada kontrak `.proto` |
| Repositori Kontrak | `probopass` (`github.com/kurnhyalcantara/probopass`) | Kontrak terpusat: `.proto` untuk gRPC beserta stub Go hasil generate |
| Pustaka Platform | `kingler` (`github.com/kurnhyalcantara/kingler`) | Inisialisasi platform bersama (logger, telemetry, server gRPC, router dan middleware HTTP, PostgreSQL, Redis, Kafka, outbox/inbox), model error `apperror`, dan katalog kode respons `errcatalog` |
| Basis Data | PostgreSQL 16 | Kepatuhan ACID, ekstensi enkripsi yang kuat |
| Cache | Redis 7 (Cluster) | Cache dan penghitung berlatensi rendah |
| Message Broker | Apache Kafka | Pengiriman domain event yang durabel dan terurut |
| Manajemen Rahasia | HashiCorp Vault | Integrasi HSM, rotasi rahasia, kredensial dinamis |
| Service Mesh | Istio | mTLS, manajemen trafik, observabilitas |
| Kontainer | Docker + Kubernetes | Deployment cloud-native, penskalaan horizontal |
| Observabilitas | OpenTelemetry + Grafana Stack | Distributed tracing, metrik, agregasi log |

# 4. Transport API

Transport ditentukan oleh pola komunikasi yang dibutuhkan, bukan oleh preferensi teknologi.

## 4.1 Aturan Pemilihan Transport

| Pola Komunikasi | Transport | Keterangan |
|---|---|---|
| Unary — dipanggil BFF, aplikasi mobile, atau melalui API Gateway | **REST/JSON** | Default untuk seluruh kapabilitas. BFF hanya mengakses port REST dan **tidak boleh** memakai gRPC unary. |
| Unary — komunikasi antar service backend (service-to-service) | **gRPC** | Hanya untuk pemanggil service backend lain di dalam mesh, bukan BFF. REST antar service backend **tidak diizinkan** dan ditolak di port REST (§5.2). |
| Server streaming (satu request → banyak response) | gRPC | Server mendorong rangkaian pesan ke client melalui satu stream. |
| Client streaming (banyak request → satu response) | gRPC | Client mengirim rangkaian pesan, server membalas satu ringkasan. |
| Bidirectional streaming (banyak ↔ banyak) | gRPC | Kedua pihak mengirim pesan secara independen di atas satu stream. |

**Aturan keputusan:**
1. Kebutuhan yang dikonsumsi BFF, aplikasi mobile, atau lalu lintas dari API Gateway dan dapat dipenuhi dengan satu request dan satu response **wajib** diekspos sebagai REST.
2. Kebutuhan unary yang **hanya** dikonsumsi service backend lain **wajib** diekspos sebagai gRPC unary. Bila kapabilitas yang sama juga dibutuhkan BFF, kapabilitas tersebut tetap diekspos via REST untuk BFF; keduanya dilayani oleh use case yang sama dan didefinisikan di kedua kontrak.
3. gRPC streaming dipakai bila kebutuhan secara inheren memerlukan salah satu dari tiga pola streaming di atas, siapa pun konsumennya (selama berada di dalam mesh). Polling REST berinterval pendek yang membebani sistem merupakan sinyal bahwa kebutuhan tersebut sebaiknya dipindah ke server streaming.

## 4.2 Kontrak dan Versi

1. **REST** — kontraknya spesifikasi endpoint di §11 PRD modul. Tidak ada code generator maupun file kontrak terpisah: handler, DTO request/response, dan registrasi route ditulis manual di service. REST terversi di path (`/api/v1/<modul>/...`); perubahan yang tidak kompatibel dirilis di `/api/v2`. Tidak ada deteksi breaking change otomatis: perubahan §11 ditinjau lewat review dokumen. Kesesuaian handler dengan §11 (path, method, field request/response, status HTTP, dan kode respons) dijaga oleh test handler di CI service.
2. **gRPC** — kontraknya `.proto` di `probopass`, dengan package `probopass.<modul>.v1`; perubahan yang tidak kompatibel dirilis di package versi baru. CI menjalankan `buf lint` dan `buf breaking`. Stub Go dipublikasikan lewat module `probopass`, sehingga service tidak men-generate ulang. Kontrak gRPC tidak disimpan di repository service.
3. **Tanpa kode REST bersama** — `probopass` tidak memublikasikan kode Go untuk REST, baik type server maupun client, karena REST antar service tidak diizinkan.
4. **RPC publik tidak ada di gRPC** — kapabilitas untuk BFF tidak didefinisikan di `.proto`, dan tidak ada anotasi `google.api.http`.
5. **Pemisahan service unary dan streaming** — RPC unary antar service ditempatkan pada `service` Protobuf tersendiri (mis. `Internal<Modul>Service`), terpisah dari `service` streaming, agar otorisasi per kelompok pemanggil mudah ditegakkan.

## 4.3 Port dan Server

1. **Port terpisah** — port REST dan port gRPC dipisah agar kebijakan akses dapat ditetapkan per port (§5).
2. **Server gRPC opsional** — REST tidak bergantung pada server gRPC; server gRPC hanya dijalankan bila ada RPC internal atau streaming yang dirilis.
3. **Pemisahan konsumen per port, dua arah** — port REST hanya melayani konsumen tepi (BFF, API Gateway publik, API Gateway internal); port gRPC hanya melayani service backend yang diizinkan per RPC.

# 5. Otorisasi Pemanggil di Mesh

## 5.1 SPIFFE ID

Seluruh komunikasi antar service memakai mTLS Istio. Sertifikat setiap pod memuat identitas service dalam format SPIFFE (`spiffe://cluster.local/ns/<namespace>/sa/<service-account>`). Otorisasi pemanggil memakai identitas ini, bukan IP atau header yang dikirim pemanggil. SPIFFE ID menjawab **service mana** yang memanggil; identitas pengguna dibawa terpisah (§6).

## 5.2 Port REST

Port REST hanya menerima konsumen tepi. Penolakan berlapis:

1. **Mesh** — `AuthorizationPolicy` Istio pada port REST hanya mengizinkan SPIFFE ID dalam allowlist port REST modul (default deny). Pemanggil lain mendapat HTTP 403 dari Envoy.
2. **Aplikasi (defense in depth)** — middleware `kingler` `httpapi.CallerAllowlist` membaca SPIFFE ID pemanggil dari header `X-Forwarded-Client-Cert` (sidecar dikonfigurasi `forwardClientCertDetails: SANITIZE_SET`) dan menolak pemanggil di luar allowlist, termasuk bila header tidak ada, dengan HTTP 403 dan `ERR-ACCESS-001`.
3. **Observabilitas** — penolakan dicatat di metrik dan log beserta SPIFFE ID pemanggil, dan di-alert.
4. **Kontrak** — tidak ada client REST antar service yang disediakan; kebutuhan service backend diarahkan ke `service` gRPC internal.

Allowlist disimpan di satu konfigurasi service (`server.rest_callers`) yang dipakai untuk men-generate `AuthorizationPolicy` dan dibaca middleware, agar keduanya tidak menyimpang. Isi allowlist dan kebijakan per endpoint (mis. endpoint login yang hanya boleh dipanggil satu BFF) ditetapkan di PRD modul.

## 5.3 Port gRPC

1. **Hanya internal mesh** — endpoint gRPC tidak diekspos ke internet maupun aplikasi mobile.
2. **Penegakan di mesh saja, per RPC** — otorisasi port gRPC hanya ditegakkan `AuthorizationPolicy` Istio, tanpa pemeriksaan ulang di aplikasi. Kebijakannya default deny, dan setiap RPC (path `/probopass.<modul>.v1.<Service>/<Method>`) hanya mengizinkan SPIFFE ID konsumen yang tercantum untuknya di PRD modul. BFF tidak pernah diizinkan. Pemanggil yang ditolak mendapat `PERMISSION_DENIED` dari Envoy.
3. **Kebijakan dibuat bersama RPC-nya** — selama belum ada RPC internal atau streaming yang dirilis, server gRPC tidak dijalankan (§4.3) dan tidak ada kebijakan gRPC yang dikelola. Kebijakan untuk sebuah RPC wajib ada sebelum RPC itu dirilis, karena kepercayaan metadata `x-authenticated-user` (§6 poin 4) bergantung padanya.

# 6. Konteks Pengguna dari API Gateway (`X-Authenticated-User`)

API Gateway (Kong) memvalidasi Access Token pada setiap request (verifikasi JWT dan daftar pencabutan `jti`, atau introspeksi; lihat PRD Autentikasi FR-TOKEN-002, FR-TOKEN-005, FR-TOKEN-006), lalu meneruskan klaimnya ke service di belakangnya dalam satu header `X-Authenticated-User` berisi JSON. Header ini adalah sumber identitas pengguna bagi service domain: service tidak memverifikasi JWT sendiri (PRD Autentikasi §16.3) dan tidak memanggil Authentication untuk mengambil konteks sesi.

```
X-Authenticated-User: {"identity_id":"identity_01H9XZ...","corporate_id":"corp_abc123...","session_id":"sess_01H9XZ7K2...","device_id":"dev_xyz789...","aud":["corporate-portal"],"aal":"AAL2","amr":["pwd","otp","mfa"],"scope":"read:payments write:payments"}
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
| `scope` | `scope` | Dipisah spasi |

Seluruh nilai bertipe string (kecuali `aud` dan `amr`, array string), sesuai konvensi kontrak §7. Field yang kosong diisi `""`, bukan dihilangkan.

Ketentuan:
1. **Header dari client dibuang.** Kong menghapus `X-Authenticated-User` yang dikirim client sebelum menambahkan nilainya sendiri. Request ke endpoint yang mensyaratkan token, tetapi tokennya tidak valid, ditolak di Kong dan tidak diteruskan.
2. **Dipercaya hanya dari API Gateway.** Header tidak ditandatangani, sehingga service hanya memercayainya bila pemanggil langsungnya API Gateway, dibuktikan lewat SPIFFE ID dengan allowlist port REST (§5.2). Di `kingler`, middleware `httpapi.AuthenticatedUser` dipasang setelah `CallerAllowlist`.
3. **Header tidak sah ditolak.** Header yang tidak ada, muncul lebih dari sekali, bukan JSON yang valid, atau `identity_id`-nya kosong membuat request ditolak sebagai tidak terautentikasi (HTTP 401). Service tidak jatuh kembali ke membaca `Authorization`.
4. **Propagasi antar service.** Bila service A memanggil service B lewat gRPC dalam rangka request pengguna, A meneruskan JSON yang sama tanpa diubah sebagai metadata gRPC `x-authenticated-user`. B memercayainya hanya karena `AuthorizationPolicy` RPC tersebut membatasi pemanggilnya ke service backend yang diizinkan (§5.3). Service tidak boleh membuat atau mengubah konteks pengguna sendiri.
5. **Pemrosesan asinkron.** Consumer Kafka dan job terjadwal tidak memiliki header ini. Konteks pengguna yang dibutuhkan dibawa di payload event.
6. **Kesegaran.** Isi header mencerminkan token yang divalidasi pada request itu. Token yang dicabut berhenti diteruskan begitu `jti`-nya masuk daftar pencabutan; tidak ada cache konteks sesi di service domain.

# 7. Kontrak Respons REST

## 7.1 Aturan Umum

- JSON, wajib HTTPS, terversi di path (§4.2).
- Respons dirender oleh renderer HTTP `kingler`.
- **Status HTTP:** 200 untuk seluruh respons sukses dan seluruh error bisnis (kredensial tidak valid, data tidak ditemukan, body request tidak valid, dll.). Tidak ada respons 204 No Content. Yang tetap memakai status HTTP asli: `ERR-ACCESS-001` (403, §5.2), keluarga rate limit (429), error sistem (5xx), dan pengecualian lain yang ditetapkan PRD modul.
- Setiap body respons, sukses maupun galat, selalu membawa `code`, `code_client`, `title`, dan `detail` di level atas.
- **Seluruh field skalar pada request dan response bertipe string**: angka dan boolean ditulis sebagai string (mis. `"expires_in": "900"`); array dan objek tetap, dengan elemen bertipe string.
- Galat tanpa kode bisnis (kegagalan tak terduga) dikembalikan dengan `code` `ERR-SYSTEM-001` dan status HTTP asli.

## 7.2 Respons Galat

Galat mengikuti RFC 7807, tanpa field `status`. Contoh error bisnis (HTTP 200):

```json
{
  "type": "https://auth.bank.com/errors/ERR-LOGIN-001",
  "title": "Invalid Credentials",
  "detail": "The provided credentials are incorrect.",
  "instance": "/api/v1/auth/login",
  "code": "ERR-LOGIN-001",
  "code_client": "02",
  "trace_id": "a3f9b2c1-1234-5678-abcd-ef1234567890"
}
```

`type` adalah URL dasar ditambah `code` (`about:blank` bila URL dasar tidak dikonfigurasi); `title` dan `detail` berasal dari katalog kode respons (§7.4); `instance` adalah path request; `trace_id` berasal dari trace OpenTelemetry aktif atau header `X-Request-Id` dan dihilangkan bila keduanya tidak ada. Data tambahan error dirender di dalam objek `data`; `data` dihilangkan bila error tidak membawa data tambahan.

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

`title` dan `detail` tidak ditulis di kode: keduanya di-resolve dari tabel basis data service sendiri lewat `kingler/pkg/errcatalog`, yang menerima koneksi `database/sql` yang sudah terhubung. Nama tabel sama di semua service dan fitur:

| Urutan | Tabel | Kunci | Kolom |
|---|---|---|---|
| 1 | `rc_feature` | `rc` dan `type` (fitur, mis. `"POST /api/v1/auth/login"`) | `rc`, `type`, `title`, `description` |
| 2 | `rc_general` | `rc` | `rc`, `title`, `description` |
| 3 | – | – | Pesan bawaan yang menyebut kode, agar respons selalu terbentuk |

- `rc` adalah kode bisnis (mis. `ERR-LOGIN-001`) atau kode sukses `00`. Resolusi dicoba di `rc_feature` lebih dulu; bila tidak ada, jatuh ke `rc_general`.
- Hasil (termasuk "tidak ditemukan") di-cache di memori selama 10 menit (dapat dikonfigurasi). Kegagalan query dicatat di log, diperlakukan sebagai "tidak ditemukan" pada langkah itu, dan tidak di-cache.
- Kode yang disamarkan (di-mask) ke client tetap dicatat dengan kode aslinya di log.

## 7.5 Kode Umum

Kode berikut berlaku di semua service dan wajib ada di `rc_general`:

| Kode | Arti |
|---|---|
| `00` | Sukses |
| `ERR-SYSTEM-001` | Kegagalan sistem atau tak terduga |
| `ERR-ACCESS-001` | Pemanggil tidak diizinkan di port REST (HTTP 403, §5.2) |
| `ERR-REQUEST-*` | Galat validasi request (field wajib, format, panjang); nomor kode ditetapkan di katalog bersama |

Kode khusus modul memakai prefiks modulnya (mis. `ERR-LOGIN-*`, `ERR-IDN-*`) dan dicantumkan di PRD modul.

# 8. Penanganan Galat gRPC dan Stream

- **Paritas kode galat** — use case mengembalikan error berkode bisnis (`code`, `code_client`, dan data tambahan). Interceptor `AppError` memetakannya ke gRPC status code standar (`INVALID_ARGUMENT`, `UNAUTHENTICATED`, `PERMISSION_DENIED`, `RESOURCE_EXHAUSTED`, `INTERNAL`, dst.) dan membawa `code`, `code_client`, serta data tambahan di `google.rpc.ErrorInfo` (`reason` dan `metadata`). Teks manusiawi (`title`, `detail`) tidak dikirim lewat gRPC: di tepi REST keduanya di-resolve dari katalog kode respons (§7.4).
- **Sukses tanpa kode** — message gRPC hanya memuat payload; `err == nil` berarti sukses.
- **Sisi pemanggil** — koneksi gRPC keluar dipasangi interceptor `ClientAppError` (`kingler`), sehingga error upstream diterima sebagai `apperror` yang sama: error bisnis tetap membawa `code`, `code_client`, dan data tambahannya, sedangkan kegagalan transport dan error sistem upstream menjadi `ERR-SYSTEM-001`. Adapter pemanggil memutuskan secara eksplisit apakah meneruskan kode upstream ke kliennya atau memetakannya ke kode sendiri; cakupan lookup katalog selalu memakai fitur milik service pemanggil.
- **Pengelolaan stream** — setiap stream wajib memiliki batas umur (max connection age), keepalive, dan batas jumlah stream konkuren per pemanggil, agar stream berumur panjang tidak menghalangi rolling deployment maupun menghabiskan resource pod.
- **Observabilitas** — interceptor gRPC dan middleware HTTP OpenTelemetry dipasang untuk seluruh RPC dan endpoint; pemanggil gRPC memperoleh konteks trace lewat propagasi OpenTelemetry standar. Metrik per stream (durasi, jumlah pesan, alasan penutupan) dicatat terpisah dari metrik REST.

# 9. Domain Event: Outbox dan Inbox

## 9.1 Outbox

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

- Hanya satu relay yang aktif per database (leader election lewat advisory lock PostgreSQL); replika lain siaga.
- Event dipublikasikan per batch, berurutan menurut `id`.
- Bila publikasi gagal, seluruh batch tetap belum terkirim dan dicoba ulang dengan backoff. Tidak ada dead-letter, sehingga satu event yang terus gagal menahan event sesudahnya. Alert wajib dipasang pada metrik `outbox.oldest_unsent_age`; kegagalan juga dicatat di log dan metrik `outbox.publish_errors`.
- Baris yang sudah terkirim dihapus setelah 72 jam. Tabel outbox bukan arsip audit; retensi audit ada di topik Kafka.

## 9.3 Kafka Record Key

Kafka hanya menjamin urutan di dalam satu partisi, dan partisi dipilih dari hash record key. Kolom `key` diisi use case saat menulis event, dengan ID entitas yang urutan event-nya harus terjaga (mis. `identity_id`). Event dengan key yang sama selalu masuk partisi yang sama dan diproses berurutan; event dengan key berbeda tetap diproses paralel.

- Key yang dipakai tiap event ditetapkan di PRD modul.
- Bila event tidak terkait entitas yang urutannya perlu dijaga, `key` dibiarkan kosong (`''`) dan event dibagi ke partisi tanpa jaminan urutan.
- Jumlah partisi topik tidak diubah setelah topik dipakai, karena perubahan jumlah partisi memindahkan key ke partisi lain dan merusak urutan selama masa transisi.

## 9.4 Inbox (Consumer Idempoten)

Karena event yang sama dapat terkirim lebih dari sekali, setiap consumer wajib idempoten. Consumer memakai `kingler/pkg/platform/inbox`: tabel `processed_events` mencatat `event_id` yang sudah diproses, dan event dengan `event_id` yang sama diabaikan.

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
