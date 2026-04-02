# POST /api/v1/create — Create

Membuat record baru pada model yang ditentukan.

## Endpoint

```
POST /api/v1/create
POST /api/v1/create/{model}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Request Body

`Content-Type: application/json`

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo (jika tidak di URL), contoh: `res.partner` |
| `values` | object | Tidak | Map field name ke nilai yang akan diisi |

### Format Body

```json
{
  "values": {
    "name": "Nama Record Baru",
    "field_lain": "nilai"
  }
}
```

> **Catatan:** Field wajib (`required=True`) di model harus selalu disertakan di `values`.

## Response

### 200 OK

Mengembalikan array ID dari record yang baru dibuat.

```json
[42]
```

### 400 Bad Request

Parameter tidak valid atau field required tidak diisi.

### 401 Unauthorized

Token tidak valid atau tidak dikirim.

### 500 Internal Server Error

Terjadi kesalahan (contoh: constraint unique dilanggar, field required kosong).

## Contoh Request

```bash
# Buat operating unit baru
curl -X POST \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"values": {"name": "Sekolah Baru", "code": "SKB-01", "partner_id": 1}}' \
  "https://odoo.cantum-ypii.com/api/v1/create/operating.unit"
```

```bash
# Buat CRM team baru
curl -X POST \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"values": {"name": "Tim Penjualan Baru"}}' \
  "https://odoo.cantum-ypii.com/api/v1/create/crm.team"
```

## Contoh Response

```json
[17]
```

## Catatan Penting

- Nilai Many2one diisi dengan **integer ID**, bukan nama.
- Nilai Many2many / One2many menggunakan format **Command Odoo**: `[[4, id]]` (tambah), `[[3, id]]` (hapus), `[[6, 0, [id1, id2]]]` (set ulang).
- Jika berhasil, record langsung tersimpan di database.

---

[← Kembali ke Index](../INDEX.md)
