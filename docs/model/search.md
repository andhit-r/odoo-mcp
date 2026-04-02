# GET /api/v1/search — Search

Mencari record yang sesuai dengan domain filter dan mengembalikan daftar ID.

## Endpoint

```
GET /api/v1/search
GET /api/v1/search/{model}
GET /api/v1/search/{model}/{order}
GET /api/v1/search/{model}/{limit}/{order}
GET /api/v1/search/{model}/{limit}/{offset}/{order}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Query Parameters

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo, contoh: `res.partner` |
| `domain` | JSON array | Tidak | Filter domain Odoo. Default `[]` |
| `count` | boolean | Tidak | Jika `true`, mengembalikan jumlah record, bukan daftar ID |
| `limit` | integer | Tidak | Maksimum jumlah record yang dikembalikan |
| `offset` | integer | Tidak | Lewati sejumlah record pertama |
| `order` | string | Tidak | Urutan hasil, contoh: `name asc` |

### Format Domain

Domain ditulis sebagai JSON array. Operator yang tersedia: `=`, `!=`, `>`, `>=`, `<`, `<=`, `like`, `ilike`, `in`, `not in`.

```json
["&", ["is_company", "=", true], ["active", "=", true]]
```

Operator logika prefix:
- `&` — AND (default)
- `|` — OR
- `!` — NOT

## Response

### 200 OK

Mengembalikan array ID record yang sesuai.

```json
[1, 2, 3]
```

Jika `count=true`:

```json
42
```

### 400 Bad Request

Request tidak valid (syntax domain salah, dsb.).

### 401 Unauthorized

Token tidak valid atau tidak dikirim.

### 500 Internal Server Error

Terjadi kesalahan di sisi server.

## Contoh Request

```bash
# Cari semua perusahaan (is_company = true)
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/search/res.partner?domain=[['is_company','=',true]]"
```

```bash
# Cari dengan limit dan order
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/search/res.partner/10/name%20asc?domain=[]"
```

```bash
# Hitung jumlah record
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/search/res.partner?count=true"
```

## Contoh Response

```json
[1, 3, 7, 14, 21]
```

---

[← Kembali ke Index](../INDEX.md)
