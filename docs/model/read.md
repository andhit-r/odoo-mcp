# GET /api/v1/read — Read

Membaca nilai field dari record yang diberikan berdasarkan ID.

## Endpoint

```
GET /api/v1/read
GET /api/v1/read/{model}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Query Parameters

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo, contoh: `res.partner` |
| `ids` | JSON array | Ya | Daftar ID record yang akan dibaca |
| `fields` | JSON array | Tidak | Daftar nama field yang ingin diambil. Default semua field |

## Response

### 200 OK

Mengembalikan array of object, masing-masing berisi field yang diminta beserta `id`.

```json
[
  {
    "id": 14,
    "name": "Azure Interior",
    "active": true,
    "email": "azure.interior24@example.com"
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
# Baca field tertentu dari beberapa record
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/read/res.partner?ids=[1,2,3]&fields=[\"name\",\"email\"]"
```

```bash
# Baca semua field (hati-hati, hasilnya bisa sangat besar)
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/read/res.partner?ids=[1]"
```

## Contoh Response

```json
[
  {
    "id": 1,
    "name": "Yayasan Penyelenggaraan Ilahi Indonesia",
    "email": false
  },
  {
    "id": 2,
    "name": "Administrator",
    "email": "admin@example.com"
  }
]
```

## Perbedaan dengan search_read

| | `read` | `search_read` |
|---|---|---|
| Input | Daftar ID langsung | Domain filter |
| Use case | Sudah tahu ID-nya | Perlu filter dulu |

---

[← Kembali ke Index](../INDEX.md)
