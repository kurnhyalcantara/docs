# docs

Kumpulan dokumen produk dan arsitektur, dikelompokkan per proyek. Setiap proyek memiliki folder sendiri.

## Cash Management Project

Rancangan platform cash management untuk nasabah korporasi (corporate banking). Folder: [`cash-management-project/`](cash-management-project/)

| Dokumen | Isi | Bahasa |
|---|---|---|
| Konvensi Platform Backend | Aturan bersama seluruh service: arsitektur, transport API, Kong, konteks pengguna, format respons, galat, dan domain event | [ID](cash-management-project/platform-conventions_id.md) · [EN](cash-management-project/platform-conventions_en.md) |
| PRD Modul Autentikasi | Login, MFA, sesi, token, kata sandi, dan perangkat | [ID](cash-management-project/authentication-module-prd_id.md) · [EN](cash-management-project/authentication-module-prd_en.md) |
| PRD Modul Identity | Pendaftaran dan siklus hidup identitas, kontak, serta persetujuan maker-signer | [ID](cash-management-project/identity-module-prd_id.md) · [EN](cash-management-project/identity-module-prd_en.md) |
| PRD Modul Workflow | Kebijakan persetujuan transaksi per korporasi: approval matrix, peran Maker/Checker/Signer, versi konfigurasi, dan dual control administratif | [ID](cash-management-project/workflow-module-prd_id.md) · [EN](cash-management-project/workflow-module-prd_en.md) |
| PRD Modul Corporate | Registrasi, onboarding, siklus hidup, limit, dan kebijakan korporasi | [ID](cash-management-project/corporate-module-prd_id.md) · [EN](cash-management-project/corporate-module-prd_en.md) |
| PRD Modul Authority | Peran, izin, limit pengguna, dan kewenangan rekening | [ID](cash-management-project/authority-module-prd_id.md) · [EN](cash-management-project/authority-module-prd_en.md) |
| PRD Modul Product License | Katalog produk dan lisensi per korporasi | [ID](cash-management-project/product-license-module-prd_id.md) · [EN](cash-management-project/product-license-module-prd_en.md) |
| PRD Bank Administration Portal | Front-end bagi Bank Administrator: layar, sesi BFF, dan integrasi ke API seluruh modul | [ID](cash-management-project/bank-administration-portal-prd_id.md) · [EN](cash-management-project/bank-administration-portal-prd_en.md) |

Mulai dari Konvensi Platform, lalu baca PRD modul yang dibutuhkan. PRD hanya memuat hal yang khusus modulnya dan merujuk ke Konvensi Platform untuk sisanya.

Semua dokumen masih berstatus **draf untuk peninjauan**.

### Repositori terkait

| Repositori | Peran |
|---|---|
| `kingler` | Pustaka platform yang dipakai semua service |
| `temtem` | Template service |
| `probopass` | Kontrak gRPC (`.proto`) dan stub Go |

## Aturan penulisan

- **Dua bahasa.** Setiap dokumen memiliki versi Indonesia (`_id.md`) dan Inggris (`_en.md`) dengan struktur dan nomor bagian yang sama. Ubah keduanya dalam commit yang sama.
- **Satu tempat untuk satu aturan.** Aturan yang berlaku untuk semua service ditulis di Konvensi Platform. Aturan yang hanya dipakai satu modul ditulis di PRD modul tersebut.
- **Rujukan memakai nomor bagian**, misalnya "§7.2 Konvensi Platform". Bila nomor bagian berubah, perbarui juga semua rujukannya.
- **Proyek baru** dibuat di folder tersendiri dan ditambahkan ke README ini.
