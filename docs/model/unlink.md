# DELETE /api/v1/unlink — Delete

Menghapus record secara permanen dari database.

## Endpoint

```
DELETE /api/v1/unlink
DELETE /api/v1/unlink/{model}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Request Body

`Content-Type: application/json`

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo (jika tidak di URL), contoh: `res.partner` |
| `ids` | JSON array | Ya | Daftar ID record yang akan dihapus |

### Format Body

```json
{
  "ids": [1, 2, 3]
}
```

## Response

### 200 OK

Mengembalikan `true` jika penghapusan berhasil.

```json
true
```

### 400 Bad Request

Parameter tidak valid.

### 401 Unauthorized

Token tidak valid atau tidak dikirim.

### 500 Internal Server Error

Terjadi kesalahan, misalnya record tidak bisa dihapus karena masih direferensikan oleh record lain.

## Contoh Request

```bash
# Hapus satu record
curl -X DELETE \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"ids": [42]}' \
  "https://odoo.cantum-ypii.com/api/v1/unlink/res.partner"
```

```bash
# Hapus beberapa record sekaligus
curl -X DELETE \
  -H "Authorization: Basic <token>" \
  -H "Content-Type: application/json" \
  -d '{"ids": [10, 11, 12]}' \
  "https://odoo.cantum-ypii.com/api/v1/unlink/crm.team"
```

## Contoh Response

```json
true
```

## Peringatan

> **HATI-HATI:** Penghapusan bersifat **permanen** dan tidak bisa di-undo.
>
> Sebaiknya gunakan `write` dengan `{"active": false}` untuk mengarsipkan record, bukan menghapusnya.

## Error Umum

Jika record masih direferensikan oleh model lain, Odoo akan mengembalikan error:

```json
{
  "name": "odoo.exceptions.UserError",
  "message": "The operation cannot be completed: another model requires the record being deleted."
}
```

Solusi: hapus atau arsipkan record yang mereferensikan terlebih dahulu.

---

[← Kembali ke Index](../INDEX.md)
