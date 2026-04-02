# POST /api/v1/call — Call

Memanggil method Python secara generik pada record atau model tertentu.

## Endpoint

```
POST /api/v1/call
POST /api/v1/call/{model}
POST /api/v1/call/{model}/{method}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Request Body

`Content-Type: application/json`

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo (jika tidak di URL), contoh: `res.partner` |
| `method` | string | Ya | Nama method yang dipanggil (jika tidak di URL) |
| `ids` | JSON array | Tidak | ID record yang menjadi target. Jika kosong, method dipanggil tanpa record (class method / `@api.model`) |
| `args` | JSON array | Tidak | Argumen posisional untuk method |
| `kwargs` | object | Tidak | Argumen keyword untuk method |

### Format Body

```json
{
  "ids": [1, 2],
  "args": ["arg1", "arg2"],
  "kwargs": {
    "key": "value"
  }
}
```

## Response

### 200 OK

Mengembalikan nilai apapun yang dikembalikan oleh method tersebut (JSON-serializable).

### 400 Bad Request

Parameter tidak valid atau nama method tidak diizinkan.

### 401 Unauthorized

Token tidak valid atau tidak dikirim.

### 500 Internal Server Error

Error saat eksekusi method.

## Contoh Request

```bash
# Panggil action_confirm pada sale.order
curl -X POST \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"ids": [5]}' \
  "https://odoo.cantum-ypii.com/api/v1/call/sale.order/action_confirm"
```

```bash
# Panggil name_search pada res.partner (class method)
curl -X POST \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"args": ["Azure"], "kwargs": {"limit": 5}}' \
  "https://odoo.cantum-ypii.com/api/v1/call/res.partner/name_search"
```

```bash
# Panggil method dengan model dan method di body
curl -X POST \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"model": "res.partner", "method": "name_search", "args": ["Admin"]}' \
  "https://odoo.cantum-ypii.com/api/v1/call"
```

## Catatan Penting

- Hanya method yang **tidak diawali underscore** (`_`) yang bisa dipanggil (enforced oleh `check_method_name`).
- Method private Odoo (diawali `_`) **tidak bisa** dipanggil melalui endpoint ini karena alasan keamanan.
- Nilai kembalian harus bisa diserialisasi JSON. Method yang mengembalikan recordset akan error.

## Method yang Umum Digunakan

| Method | Deskripsi |
|--------|-----------|
| `name_search` | Cari record berdasarkan nama (untuk autocomplete) |
| `action_confirm` | Konfirmasi dokumen (sale order, purchase order, dll.) |
| `action_done` | Tandai selesai |
| `copy` | Duplikasi record |
| `read_group` | Alternatif via call |

---

[← Kembali ke Index](../INDEX.md)
