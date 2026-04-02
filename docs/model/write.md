# PUT /api/v1/write — Write

Memperbarui nilai field pada record yang sudah ada.

## Endpoint

```
PUT /api/v1/write
PUT /api/v1/write/{model}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Request Body

`Content-Type: application/json`

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo (jika tidak di URL), contoh: `res.partner` |
| `ids` | JSON array | Ya | Daftar ID record yang akan diupdate |
| `values` | object | Tidak | Map field name ke nilai baru |

### Format Body

```json
{
  "ids": [1, 2, 3],
  "values": {
    "name": "Nama Baru",
    "field_lain": "nilai baru"
  }
}
```

> **Catatan:** Semua ID dalam `ids` akan mendapatkan nilai yang **sama** dari `values`.

## Response

### 200 OK

Mengembalikan array ID record yang berhasil diupdate.

```json
[1, 2, 3]
```

### 400 Bad Request

Parameter tidak valid.

### 401 Unauthorized

Token tidak valid atau tidak dikirim.

### 500 Internal Server Error

Terjadi kesalahan (contoh: constraint dilanggar, field tidak ditemukan).

## Contoh Request

```bash
# Update nama satu record
curl -X PUT \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"ids": [42], "values": {"name": "Nama Diperbarui"}}' \
  "https://odoo.cantum-ypii.com/api/v1/write/res.partner"
```

```bash
# Update field active menjadi false (arsip) untuk beberapa record sekaligus
curl -X PUT \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"ids": [10, 11, 12], "values": {"active": false}}' \
  "https://odoo.cantum-ypii.com/api/v1/write/crm.team"
```

## Contoh Response

```json
[42]
```

## Catatan Penting

- Semua record dalam `ids` diupdate dengan nilai yang **sama**.
- Untuk update record yang berbeda-beda nilainya, lakukan request terpisah per record.
- Nilai Many2one diisi dengan **integer ID**.
- Nilai Many2many menggunakan format Command Odoo: `[[4, id]]`, `[[3, id]]`, `[[6, 0, [ids]]]`.

---

[← Kembali ke Index](../INDEX.md)
