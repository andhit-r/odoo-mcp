# GET /api/v1/name — Names

Mengambil nama dari record berdasarkan daftar ID yang diberikan (memanggil `name_get()` pada record).

## Endpoint

```
GET /api/v1/name
GET /api/v1/name/{model}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Query Parameters

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo, contoh: `res.partner` |
| `ids` | JSON array | Ya | Daftar ID record yang dicari namanya |

## Response

### 200 OK

Mengembalikan array of tuple `[id, display_name]`.

```json
[
  [1, "YourCompany"],
  [3, "Azure Interior"],
  [7, "Brandon Freeman"]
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
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/name/res.partner?ids=[1,3,7]"
```

## Contoh Response

```json
[
  [1, "Yayasan Penyelenggaraan Ilahi Indonesia"],
  [3, "Mitchell Admin"]
]
```

---

[← Kembali ke Index](../INDEX.md)
