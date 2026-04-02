# GET /api/v1/search_read — Search Read

Melakukan pencarian dengan domain filter sekaligus membaca field yang diminta dalam satu request.

## Endpoint

```
GET /api/v1/search_read
GET /api/v1/search_read/{model}
GET /api/v1/search_read/{model}/{order}
GET /api/v1/search_read/{model}/{limit}/{order}
GET /api/v1/search_read/{model}/{limit}/{offset}/{order}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Query Parameters

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo, contoh: `res.partner` |
| `domain` | JSON array | Tidak | Filter domain Odoo. Default `[]` |
| `fields` | JSON array | Tidak | Daftar field yang ingin diambil. Default semua field |
| `limit` | integer | Tidak | Maksimum jumlah record yang dikembalikan |
| `offset` | integer | Tidak | Lewati sejumlah record pertama (untuk pagination) |
| `order` | string | Tidak | Urutan hasil, contoh: `name asc`, `create_date desc` |

### Format Domain

```json
["|", ["is_company", "=", true], ["parent_id", "=", false]]
```

## Response

### 200 OK

Mengembalikan array of object berisi field yang diminta.

```json
[
  {
    "id": 14,
    "name": "Azure Interior",
    "active": true
  },
  {
    "id": 7,
    "name": "Brandon Freeman",
    "active": true
  }
]
```

### 400 Bad Request

Parameter tidak valid.

### 401 Unauthorized

Token tidak valid atau tidak dikirim.

### 500 Internal Server Error

Terjadi kesalahan di sisi server.

## Contoh Request

```bash
# Ambil semua school dengan field name dan code
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/search_read/school?fields=[\"name\",\"code\"]"
```

```bash
# Dengan domain, limit, dan order
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/search_read/res.partner/10/name%20asc?domain=[['is_company','=',true]]&fields=[\"name\",\"email\"]"
```

```bash
# Pagination: halaman ke-2 (offset 10, limit 10)
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/search_read/res.partner/10/10/name%20asc"
```

## Contoh Response

```json
[
  {
    "id": 12,
    "name": "KB-TK Cor Yesu",
    "code": "SEKOLAH-1"
  },
  {
    "id": 13,
    "name": "KB-TK Kebon Dalem",
    "code": "SEKOLAH-2"
  }
]
```

---

[← Kembali ke Index](../INDEX.md)
