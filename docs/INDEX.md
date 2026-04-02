# MuK REST API — Model Endpoints

Dokumentasi endpoint kategori **Model** dari MuK REST API for Odoo.

Server: `https://odoo.cantum-ypii.com`  
Versi API: `1.0.0 (OAS3)`  
Sumber: `controllers/models.py`

---

## Daftar Endpoint

### Read (GET)

| Method | Endpoint | Deskripsi | File |
|--------|----------|-----------|------|
| `GET` | `/api/v1/search/{model}` | Cari record, kembalikan daftar ID | [search.md](model/search.md) |
| `GET` | `/api/v1/name/{model}` | Ambil display name dari daftar ID | [name.md](model/name.md) |
| `GET` | `/api/v1/read/{model}` | Baca field dari record by ID | [read.md](model/read.md) |
| `GET` | `/api/v1/search_read/{model}` | Cari dan baca sekaligus | [search_read.md](model/search_read.md) |
| `GET` | `/api/v1/read_group/{model}` | Baca data dengan pengelompokan | [read_group.md](model/read_group.md) |

### Write (POST / PUT / DELETE)

| Method | Endpoint | Deskripsi | File |
|--------|----------|-----------|------|
| `POST` | `/api/v1/create/{model}` | Buat record baru | [create.md](model/create.md) |
| `PUT` | `/api/v1/write/{model}` | Update record yang sudah ada | [write.md](model/write.md) |
| `DELETE` | `/api/v1/unlink/{model}` | Hapus record secara permanen | [unlink.md](model/unlink.md) |
| `POST` | `/api/v1/call/{model}/{method}` | Panggil method Python secara generik | [call.md](model/call.md) |

---

## Autentikasi

Semua endpoint di atas **wajib** menggunakan autentikasi. Tersedia dua cara:

### Basic Auth

Encode `username:password` atau `username:api_key` dengan Base64:

```bash
# Contoh dengan curl
curl -H "Authorization: Basic <base64_token>" https://odoo.cantum-ypii.com/api/v1/...
```

### OAuth2

Gunakan Bearer token setelah mendapatkan access token melalui flow OAuth2.

```bash
curl -H "Authorization: Bearer <access_token>" https://odoo.cantum-ypii.com/api/v1/...
```

---

## Response Codes Umum

| Code | Deskripsi |
|------|-----------|
| `200` | Sukses |
| `400` | Bad Request — parameter tidak valid atau syntax domain salah |
| `401` | Unauthorized — token tidak valid atau tidak dikirim |
| `500` | Internal Server Error — error di sisi server Odoo |

---

## Format Domain Odoo

Domain adalah JSON array yang digunakan untuk filter data. Operator prefix:
- `&` — AND (default jika tidak ditulis)
- `|` — OR
- `!` — NOT

```json
["&", ["active", "=", true], ["|", ["is_company", "=", true], ["parent_id", "=", false]]]
```

Operator perbandingan: `=`, `!=`, `>`, `>=`, `<`, `<=`, `like`, `ilike`, `in`, `not in`, `child_of`.

---

## Alur Umum Penggunaan

```
1. Cari ID record        →  GET /search/{model}?domain=[...]
2. Baca detail record    →  GET /read/{model}?ids=[...]&fields=[...]
3. Buat record baru      →  POST /create/{model}  + body values
4. Update record         →  PUT /write/{model}    + body ids + values
5. Hapus record          →  DELETE /unlink/{model} + body ids
6. Panggil method        →  POST /call/{model}/{method} + body ids + args
```

Atau gunakan `search_read` untuk langkah 1+2 sekaligus.
