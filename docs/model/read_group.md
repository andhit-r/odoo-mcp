# GET /api/v1/read_group — Read Group

Mengelompokkan record berdasarkan field tertentu dan menghitung agregasi.

## Endpoint

```
GET /api/v1/read_group
GET /api/v1/read_group/{model}
GET /api/v1/read_group/{model}/{orderby}
GET /api/v1/read_group/{model}/{limit}/{orderby}
GET /api/v1/read_group/{model}/{limit}/{offset}/{orderby}
```

## Auth

Wajib. Basic Auth atau OAuth2.

## Query Parameters

| Parameter | Tipe | Wajib | Deskripsi |
|-----------|------|-------|-----------|
| `model` | string | Ya | Nama model Odoo, contoh: `res.partner` |
| `domain` | JSON array | Ya | Filter domain Odoo |
| `fields` | JSON array | Ya | Field yang diambil atau diagregasi (contoh: `["name", "amount_total:sum"]`) |
| `groupby` | JSON array | Ya | Field yang dijadikan group by |
| `limit` | integer | Tidak | Maksimum jumlah grup |
| `offset` | integer | Tidak | Lewati sejumlah grup pertama |
| `orderby` | string | Tidak | Urutan hasil |
| `lazy` | boolean | Tidak | Jika `true` (default), hanya group pertama yang diekspansi |

### Format Fields dengan Agregasi

```json
["name", "amount_total:sum", "qty:avg"]
```

Operator agregasi yang tersedia: `sum`, `avg`, `min`, `max`, `count`.

## Response

### 200 OK

Mengembalikan array of object, setiap object mewakili satu grup beserta `__domain` dan field agregasi.

```json
[
  {
    "__domain": [
      "&",
      ["parent_id", "=", false],
      ["is_company", "=", true]
    ],
    "parent_id": false,
    "parent_id_count": 12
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
# Kelompokkan partner berdasarkan country_id
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/read_group/res.partner?domain=[]&fields=[\"name\",\"country_id\"]&groupby=[\"country_id\"]"
```

```bash
# Kelompokkan school berdasarkan grade_type_id
curl -X GET \
  -H "Authorization: Basic <token>" \
  "https://odoo.cantum-ypii.com/api/v1/read_group/school?domain=[]&fields=[\"name\",\"grade_type_id\"]&groupby=[\"grade_type_id\"]"
```

## Contoh Response

```json
[
  {
    "__domain": [["grade_type_id", "=", 6]],
    "grade_type_id": [6, "TK"],
    "grade_type_id_count": 3
  },
  {
    "__domain": [["grade_type_id", "=", 7]],
    "grade_type_id": [7, "SD"],
    "grade_type_id_count": 4
  }
]
```

---

[← Kembali ke Index](../INDEX.md)
