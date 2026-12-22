# ADR-0001: REST dengan chi, gRPC hanya untuk RPC internal dan streaming

- **Status:** Diterima (2026-12-15)
- **Tanggal:** 2026-12-15
- **Diperbarui:** 2026-12-20 — BFF Corporate Portal adalah Next.js, BFF Bank Administration Portal adalah Laravel dan masuk allowlist port REST; konsumen `WatchSessionRevocations` dan `WatchMfaChallenge` dipindah dari BFF ke service tersendiri (PRD F-013, Fase 2)
- **Diperbarui:** 2026-12-22 — REST tanpa code generator dan tanpa OpenAPI: `oapi-codegen` dan `openapi.yaml` dihapus; kontrak REST adalah spesifikasi endpoint di PRD §11, handler dan DTO ditulis manual (lihat "Keputusan atas pertanyaan terbuka" poin 1 dan 3). File ADR diganti nama dari `0001-rest-chi-openapi.md`.
- **Cakupan:** PRD Modul Autentikasi §10 (Arsitektur), dengan dampak ke §11, `kingler`, `temtem`, dan `probopass`

## Konteks

§10.5 menetapkan REST sebagai transport utama dan gRPC hanya untuk dua kebutuhan:

1. unary **antar service backend**, ditempatkan di `service` Protobuf terpisah (`InternalAuthService`) yang sengaja **tidak** diberi anotasi `google.api.http`;
2. **streaming** (mis. `WatchSessionRevocations`, `WatchMfaChallenge`).

Namun §10.5.2 mengimplementasikan REST lewat grpc-gateway: setiap endpoint REST adalah RPC gRPC beranotasi `google.api.http`, dan gateway meneruskan request ke server gRPC sendiri lewat koneksi loopback. Akibatnya:

- Seluruh RPC publik (`Login`, `Refresh`, MFA, kata sandi, dst.) **ikut ada di port gRPC**, padahal tidak ada service backend yang membutuhkannya di gRPC. Kehadirannya di gRPC murni syarat teknis grpc-gateway.
- Server gRPC **tidak dapat dinonaktifkan** dan handler REST wajib didaftarkan lewat koneksi loopback agar interceptor (pemetaan error, auth, logging) tidak terlewati (§10.5.2 poin 5).

Selama penerapan envelope respons sukses dan katalog `rc_*` (commit `docs` `ab5a10a`, `kingler` `6e197c3`, `temtem` `fe79082`), biaya pendekatan ini terlihat nyata:

| Masalah | Wujud |
|---|---|
| Kontrol HTTP tidak langsung | Envelope sukses harus disisipkan lewat `runtime.WithForwardResponseRewriter`, dengan kasus khusus `XXX_ResponseBody` dan efek samping pada route streaming (satu envelope per pesan). |
| Status HTTP diturunkan dari kode gRPC | 200 untuk error bisnis, 429, dan penghapusan 204 semuanya dipaksakan lewat `GatewayConfig` (`BusinessStatus`, `HTTPOverride`). |
| Kebocoran metadata | Header metadata gRPC diteruskan ke HTTP sebagai `Grpc-Metadata-*` kecuali disaring. |
| Loopback hop | Serialisasi ganda (JSON → proto → wire → proto → JSON) per request; jalur in-process (`RegisterXxxHandlerServer`) melewati interceptor sehingga dilarang; panggilan loopback masuk ke port gRPC sehingga harus dipastikan lolos `AuthorizationPolicy` port gRPC yang hanya mengizinkan allowlist SPIFFE ID. |
| Permukaan serangan | Setiap endpoint REST otomatis tersedia juga di port gRPC; perlindungannya bergantung sepenuhnya pada kebijakan per port. |
| Kebutuhan HTTP khas BFF | Cookie (`Set-Cookie`), header keamanan, dan rate limit per endpoint harus dikerjakan di luar model grpc-gateway (`ForwardResponseOption`, metadata header). |

## Opsi yang dipertimbangkan

### A. Tetap grpc-gateway (status quo)
- **Plus:** satu kontrak `.proto` untuk REST dan gRPC; sudah diimplementasikan dan dites di `kingler`/`temtem`.
- **Minus:** seluruh biaya pada tabel di atas tetap ada; REST selalu mengikuti batasan model gRPC.
- **Tepat bila:** sebagian besar kapabilitas memang dibutuhkan di REST **dan** gRPC sekaligus. Menurut §10.5 kondisi ini tidak berlaku.

### B. REST ditulis langsung dengan chi (diusulkan)
- REST: router `chi`, handler ditulis manual berdasarkan spesifikasi endpoint PRD §11 (tanpa code generator dan tanpa OpenAPI; lihat pembaruan 2026-12-22).
- gRPC: hanya `InternalAuthService` dan `service` streaming.
- Kedua adapter delivery memanggil use case yang sama.
- **Plus:** kontrol HTTP penuh (status, header, cookie, envelope, RFC 7807) tanpa hook; tanpa loopback; RPC publik tidak ada di port gRPC; server gRPC hanya berisi yang memang perlu gRPC.
- **Minus:** dua kontrak (spesifikasi §11 untuk REST, proto untuk gRPC); middleware lintas-transport perlu padanan HTTP; butuh mapper domain ↔ DTO REST.

### C. Connect-RPC + Vanguard
- Satu handler Connect melayani gRPC dan REST hasil transcoding anotasi `google.api.http`, in-process tanpa loopback, dengan interceptor yang sama.
- **Plus:** menghilangkan loopback dan masalah interceptor; tetap satu kontrak proto.
- **Minus:** REST tetap mengikuti model gRPC (masalah status, envelope, dan RPC publik di gRPC tetap ada); Vanguard masih v0.x, risiko kematangan untuk service autentikasi bank; migrasi `kingler` dari `grpc-go` ke Connect.

## Keputusan yang diusulkan

Opsi **B**:

1. **REST publik** (seluruh endpoint §11) diimplementasikan dengan `chi` di `delivery/http`. Kontraknya spesifikasi endpoint di PRD §11, yang menjadi sumber kebenaran REST. Handler, DTO, dan route ditulis manual tanpa code generator; kesesuaiannya dengan §11 dijaga test handler di CI service.
2. **gRPC** hanya untuk `InternalAuthService` (unary antar service) dan `service` streaming, di `delivery/grpc`. Kontraknya tetap `.proto` di `probopass`.
3. RPC publik **tidak lagi** didefinisikan di `.proto`; anotasi `google.api.http` dan grpc-gateway dihapus dari modul ini.
4. Kedua adapter memanggil use case yang sama; tidak ada logika bisnis di delivery.
5. **REST tidak boleh dipakai antar service backend.** Port REST hanya melayani konsumen tepi: BFF Corporate Portal (Next.js), BFF Bank Administration Portal (Laravel), API Gateway (Kong eksternal, termasuk introspeksi token), dan API Gateway internal (panggilan terautentikasi Bank Administration Portal). Service backend lain wajib memakai gRPC (`InternalAuthService`). Penolakannya dijelaskan di bagian "Penolakan pemanggil REST antar service".

## Konsekuensi

### Positif
- REST tidak lagi terikat model gRPC: status HTTP, envelope sukses, RFC 7807, cookie, dan header dikelola langsung.
- Tidak ada loopback; satu hop lebih sedikit per request REST, dan pertanyaan pengecualian loopback dari `AuthorizationPolicy` port gRPC hilang.
- Port gRPC hanya memuat RPC yang memang ditujukan untuk service backend dan streaming, sesuai aturan §10.5.1.
- Server gRPC menjadi opsional per deployment (bisa dimatikan bila belum ada RPC internal/streaming yang dirilis).

### Negatif
- **Dua kontrak.** Kontrak REST berada di PRD §11, bukan di `probopass`; `probopass` hanya memuat kontrak gRPC. Tidak ada lint atau deteksi breaking change otomatis untuk REST setara `buf lint`/`buf breaking`; perubahan §11 ditinjau lewat review dokumen.
- **Middleware ganda.** Request ID, logging, recovery, autentikasi, dan pemetaan error perlu versi middleware HTTP selain interceptor gRPC. Logikanya (`apperror`, `errcatalog`, aturan status) dipakai bersama; yang ganda hanya adaptornya.
- **Mapper tambahan:** domain ↔ DTO REST di samping domain ↔ proto (gRPC).
- **Kapabilitas yang dibutuhkan di kedua transport** (mis. bila kelak `GetSessionContext` juga dibutuhkan BFF) harus didefinisikan di kedua kontrak. Aturan §10.5.1 poin 2 sudah mengantisipasi ini: satu use case, dua adapter.
- **Pekerjaan migrasi** di `kingler`, `temtem`, `probopass`, dan PRD (lihat rencana di bawah).

## Rincian perubahan §10

### §10.1 Gaya Arsitektur
- Diagram: baris `REST API (gateway)` menjadi `REST API (chi)`.
- Teks: `delivery` (sisi inbound; HTTP dan gRPC) tetap, tanpa perubahan makna.

### §10.2 Tumpukan Teknologi

| Lapisan | Sekarang | Usulan |
|---|---|---|
| Framework | grpc-gateway v2 — REST diturunkan dari `.proto` | **REST:** `go-chi/chi` v5 — REST ditulis manual mengikuti PRD §11, tanpa code generator. **gRPC:** `grpc-go` |
| Tooling Kontrak | Buf (`buf lint`, `buf breaking`) | Buf untuk `.proto`; tidak ada tooling kontrak untuk REST |
| Repositori Kontrak | `probopass` — sumber kebenaran REST dan gRPC | `probopass` — hanya kontrak gRPC: `.proto` (`InternalAuthService`, streaming) beserta stub Go. Kontrak REST adalah spesifikasi endpoint di PRD §11 |
| Pustaka Platform | ... server gRPC dan gateway ... | ... server gRPC, **router dan middleware HTTP** ... |

### §10.5.2 — judul menjadi "Delivery REST dan gRPC"

Paragraf pembuka diganti:

> REST dan gRPC adalah dua adapter inbound terpisah di lapisan `delivery` yang memanggil use case yang sama. REST diimplementasikan dengan `chi`; kontraknya spesifikasi endpoint di §11, dan handler serta DTO-nya ditulis manual tanpa code generator. gRPC hanya memuat `InternalAuthService` dan `service` streaming; kontraknya `.proto` di `probopass`. Tidak ada RPC yang diekspos di kedua transport kecuali kapabilitas yang memang dibutuhkan di keduanya (§10.5.1 poin 2), dan kapabilitas seperti itu didefinisikan di kedua kontrak.

Struktur direktori:

```
internal/
└── delivery/
    ├── http/              # router chi, middleware HTTP, handler REST (ditulis manual)
    ├── grpc/              # InternalAuthService + service streaming
    ├── dto/               # struktur input + aturan validasi
    └── mapper/            # DTO REST ↔ use case, Protobuf ↔ use case
```

Ketentuan delivery:

| # | Sekarang | Usulan |
|---|---|---|
| 1 | Delivery tipis; `delivery/rest` tidak punya handler sendiri (REST = gRPC yang diterjemahkan) | **Delivery tipis** — `delivery/http` dan `delivery/grpc` hanya memetakan request ke input use case (lewat `validator` dan `mapper`) dan hasilnya kembali ke response. Tidak ada logika bisnis di delivery. |
| 2 | Kontrak terversi (`probopass.auth.v1`, `buf breaking`) | Tetap untuk `.proto`. **Ditambah:** REST terversi di path (`/api/v1/...`); perubahan tidak kompatibel dirilis di `/api/v2`; perubahan §11 ditinjau lewat review dokumen. |
| 3 | Pemisahan service unary dan streaming; `InternalAuthService` tanpa anotasi HTTP | Pemisahan `service` tetap. Kalimat soal anotasi HTTP dihapus karena modul tidak lagi memakai anotasi `google.api.http`. |
| 4 | BFF hanya lewat REST; SPIFFE ID BFF ditolak di port gRPC untuk RPC unary | **Pemisahan konsumen per port, dua arah:** port REST hanya untuk konsumen tepi (BFF, API Gateway, API Gateway internal); port gRPC unary hanya untuk service backend dalam allowlist. SPIFFE ID BFF ditolak di port gRPC unary, dan SPIFFE ID service backend ditolak di port REST (lihat "Penolakan pemanggil REST antar service"). |
| 5 | Server gRPC selalu aktif; loopback wajib | **Dihapus dan diganti:** "Port REST dan port gRPC dipisah agar kebijakan akses dapat ditetapkan per port. Server gRPC hanya dijalankan bila ada RPC internal atau streaming yang dirilis." |
| 6 | Stub client dipublikasikan lewat `probopass` | Tetap untuk gRPC. Untuk REST tidak ada kode yang dipublikasikan (tidak ada type server maupun client), karena REST tidak memakai code generator dan REST antar service tidak diizinkan. Kesesuaian handler dengan §11 dijaga test handler di CI service. |
| 7 | Kontrak respons seragam — envelope dipasang gateway REST (`middleware.GatewayOptions`) | Envelope sukses dan dokumen RFC 7807 dirender oleh **renderer HTTP `kingler`** yang dipakai handler chi. Isi kontrak (`code`, `code_client`, `title`, `detail`, `data`; seluruh skalar string) tidak berubah. Di gRPC: message hanya payload; error lewat `ErrorInfo`. |

### §10.5.1 Aturan Pemilihan Transport
- Baris "Unary — komunikasi antar service backend": transport berubah dari "REST/JSON atau gRPC" menjadi **gRPC**, dengan keterangan bahwa REST antar service backend ditolak.
- Aturan keputusan poin 2 berubah dari "boleh diekspos sebagai gRPC unary" menjadi "**wajib** diekspos sebagai gRPC unary".

### §10.5.3 Kandidat RPC gRPC
Tidak berubah oleh ADR ini. Seluruh kandidat memang RPC internal atau streaming.

### §10.5.4 Keamanan dan Penanganan Galat gRPC
- **Paritas kode galat:** kalimat "di tepi REST keduanya di-resolve dari katalog" tetap, dengan "tepi REST" kini berarti middleware/renderer HTTP, bukan gateway.
- **Observabilitas:** "interceptor OpenTelemetry" menjadi "interceptor gRPC dan middleware HTTP OpenTelemetry".
- **Poin baru, Penolakan pemanggil REST antar service:** ringkasan dari bagian di bawah.
- Judul menjadi "Keamanan dan Penanganan Galat Transport", karena kini juga memuat aturan port REST.

## Penolakan pemanggil REST antar service

REST antar service backend dilarang. Penolakannya berlapis, dengan allowlist konsumen di port REST sebagai cermin allowlist di port gRPC.

| Lapisan | Mekanisme | Respons ke pemanggil yang ditolak |
|---|---|---|
| 1. Mesh (penegakan utama) | `AuthorizationPolicy` Istio pada port REST, `action: ALLOW` hanya untuk SPIFFE ID BFF Corporate Portal, BFF Bank Administration Portal, API Gateway (Kong), dan API Gateway internal. Principal lain otomatis ditolak (default deny). Kebijakan per endpoint yang sudah ada di §11 (mis. `/auth/login` hanya BFF Corporate Portal, `/auth/admin/login` hanya BFF Bank Administration Portal) tetap berlaku di atasnya. | HTTP 403 dari Envoy (`RBAC: access denied`), bukan dokumen RFC 7807. Dapat diterima karena pemanggilnya service yang salah konfigurasi, bukan pengguna akhir. |
| 2. Aplikasi (defense in depth) | Middleware HTTP `kingler` membaca SPIFFE ID pemanggil dari header `X-Forwarded-Client-Cert` (XFCC) yang di-set sidecar, lalu mencocokkannya dengan allowlist yang sama. Sidecar wajib dikonfigurasi `forwardClientCertDetails: SANITIZE_SET` supaya XFCC dari pemanggil tidak bisa dipalsukan. XFCC yang tidak ada atau tidak cocok ditolak. | HTTP 403 (status asli, seperti keluarga 429) dengan dokumen RFC 7807, kode baru `ERR-ACCESS-001` "Caller not allowed". |
| 3. Observabilitas | Metrik penolakan RBAC Envoy dan log middleware (dengan SPIFFE ID pemanggil) di-alert. | Penolakan di produksi berarti ada service yang salah memilih transport; alert memastikannya ketahuan sebelum menjadi insiden. |
| 4. Kontrak dan proses | Spesifikasi REST di PRD §11 hanya mendeskripsikan endpoint tepi dan tidak ada client REST yang dipublikasikan untuk service backend; `kingler` tidak menyediakan client REST antar service (padanan `ClientAppError` hanya untuk gRPC). Kebutuhan baru dari service backend diarahkan ke `InternalAuthService`. | Mencegah sejak desain, sebelum ada panggilan. |

Catatan:
- `ERR-ACCESS-001` hanya dipakai lapisan 2. Kode ini perlu ditambahkan ke katalog error FRD §13 dan ke `rc_general`.
- Lapisan 2 juga melindungi saat sidecar tidak terpasang atau `AuthorizationPolicy` salah konfigurasi; karena itu middleware menolak bila XFCC tidak ada, bukan meloloskan.
- Allowlist disimpan sebagai konfigurasi service (daftar SPIFFE ID), satu sumber yang dipakai untuk men-generate `AuthorizationPolicy` dan untuk middleware, agar keduanya tidak menyimpang.
- Poin lain tidak berubah.

### Allowlist dan IP client

- Isi allowlist (`server.rest_callers`) tercantum di PRD §10.5.4, termasuk `spiffe://cluster.local/ns/bank-admin/sa/bff` untuk BFF Laravel.
- Pemanggil yang lolos allowlist wajib mengirim IP pengguna akhir di `X-Client-IP` (PRD §16.9). `kingler` perlu middleware yang membaca header ini setelah `CallerAllowlist`, dan spesifikasi §11 perlu mencantumkannya.

## Dampak di luar §10

| Area | Perubahan |
|---|---|
| PRD §11 | Kontrak tidak berubah. Kalimat yang menyebut grpc-gateway atau gateway REST disesuaikan. §11 tetap menjadi spesifikasi endpoint REST dan tidak dipindah ke file kontrak lain. |
| `kingler` | Tambah paket HTTP: router chi dengan middleware request ID, logging, recovery, auth, OTel, dan allowlist pemanggil berbasis XFCC; renderer error RFC 7807 dan envelope sukses yang memakai `apperror` + `errcatalog` (logika dari `middleware/gateway.go` dipindah, aturan `BusinessStatus`, `HTTPOverride`, `Mask` tetap). `GatewayOptions` dan `NewLoopbackClient` dideprekasi. `ClientAppError`/`UpstreamError` tetap untuk pemanggil gRPC; tidak ada padanan REST karena REST antar service dilarang. |
| `temtem` | Template `delivery/http` dengan chi dan handler yang ditulis manual menggantikan `handler/rest.go`; `container` tidak lagi membuat koneksi loopback; server gRPC opsional. |
| `probopass` | RPC publik `probopass.auth.v1.AuthService` dan anotasi `google.api.http` dihapus (breaking change di `buf breaking`); `InternalAuthService` dan service streaming tetap. Tidak ada kontrak maupun kode Go untuk REST di `probopass`. |
| Infrastruktur | `AuthorizationPolicy` allowlist port REST; `forwardClientCertDetails: SANITIZE_SET` pada sidecar; alert penolakan RBAC. |
| FRD §13 | Kode baru `ERR-ACCESS-001`. |

## Rencana migrasi

1. Setujui ADR ini; perbarui PRD §10 dan penyesuaian §11.
2. `kingler`: tambah paket HTTP (router, middleware, renderer); grpc-gateway tetap tersedia sampai konsumen pindah.
3. `temtem`: ganti contoh REST ke chi dengan handler yang ditulis manual; jadikan server gRPC opsional.
4. Modul Autentikasi: implementasikan handler HTTP dari spesifikasi §11. Karena modul belum dirilis, tidak perlu masa transisi dua jalur.
5. `probopass`: hapus `AuthService` publik setelah langkah 4 selesai.

Status pelaksanaan (2026-12-15), branch `feat/rest-chi-openapi` di tiap repositori:

Status di bawah mencatat keadaan sebelum pembaruan 2026-12-22. Pekerjaan lanjutan setelah `oapi-codegen` dan OpenAPI dihapus:

- `probopass`: hapus direktori `openapi/` (termasuk `openapi/auth/v1/openapi.yaml`), `gen/rest` (paket `authrestv1`), job regenerasi `gen/rest`, dan job `oasdiff` di CI.
- `temtem`: ganti strict server `examplerestv1` dengan handler chi dan DTO yang ditulis manual, tanpa ketergantungan ke `openapi.yaml`.

| Langkah | Hasil |
|---|---|
| 1 | PRD §10 dan §11 (ID dan EN) diperbarui. |
| 2 | `kingler`: paket `pkg/httpapi` (router chi, middleware, `Renderer`, `Envelope`, `CallerAllowlist`). `Runner` menerima `HTTPHandler`, dan `GRPCServer` jadi opsional. `NewGatewayMux`, `NewLoopbackClient`, dan `GatewayOptions` ditandai deprecated. |
| 3 | `temtem`: REST lewat `httpapi.NewRouter` dan strict server `examplerestv1`. `internal/handler` dipindah ke `internal/delivery/{http,grpc,dto,mapper}`. gRPC aktif hanya jika `server.grpc_port` > 0. Konfigurasi `server.rest_callers` dan migrasi `ERR-ACCESS-001` ditambahkan. |
| 4 | Hanya kontrak: `probopass/openapi/auth/v1/openapi.yaml`, kode Go di `gen/rest/auth/v1` (paket `authrestv1`). Endpoint yang di §11 belum rinci (faktor MFA, perangkat, sesi) ditandai `x-draft: true`. Handler HTTP dikerjakan saat repositori service Autentikasi dibuat. |
| 5 | `probopass`: `AuthService`, semua anotasi `google.api.http`, dan plugin grpc-gateway dihapus. CI menambah job regenerasi `gen/rest` dan deteksi breaking change OpenAPI (`oasdiff`). Lint OpenAPI (mis. Spectral) belum ditambahkan. |

## Keputusan atas pertanyaan terbuka

1. **Kontrak REST:** semula `openapi.yaml` di `probopass`. Diubah 2026-12-22: OpenAPI tidak dipakai. Kontrak REST adalah spesifikasi endpoint di PRD §11 modul masing-masing; `probopass` hanya memuat kontrak gRPC.
2. **Pemanggil REST antar service:** tidak diizinkan. Penolakan berlapis seperti dijelaskan di bagian "Penolakan pemanggil REST antar service"; tidak ada client REST antar service di `kingler`.
3. **Generator:** semula `oapi-codegen` (strict server, target chi). Diubah 2026-12-22: REST **tidak memakai code generator**. Handler, DTO, dan route ditulis manual mengikuti §11, dan kesesuaiannya dijaga test handler (lihat poin 1). Code generator tetap dipakai untuk stub gRPC.
4. **Bahasa:** ADR hanya dalam bahasa Indonesia. Perubahan diterapkan ke PRD versi ID dan EN.
