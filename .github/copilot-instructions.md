# Odoo MCP - Workspace Instructions

## Konfigurasi Koneksi

File `.env` tersedia secara lokal di setiap folder project koneksi (contoh: `odoo-ypii-mcp/.env`).

AI **wajib membaca file `.env` secara langsung** setiap sesi untuk mendapatkan nilai koneksi terkini. Jangan meminta pengguna menyediakan token secara manual.

| Variabel | Keterangan |
|----------|------------|
| `TOKEN` | Base64 dari `username:password` — gunakan sebagai `Authorization: Basic <TOKEN>` |
| `BASE_URL` | URL dasar server Odoo target |
| `URL_DOC` | URL dokumentasi REST API lengkap (MuK REST docs) |

### Cara Membaca `.env` di Python

```python
def load_env(path):
    env = {}
    with open(path) as f:
        for line in f:
            line = line.strip()
            if line and not line.startswith("#") and "=" in line:
                k, v = line.split("=", 1)
                env[k.strip()] = v.strip().strip('"')
    return env

# Sesuaikan path ke folder project yang aktif
env = load_env("/home/andhit-r/antum-project/odoo-ypii-mcp/.env")
TOKEN = env["TOKEN"]
BASE_URL = env["BASE_URL"].rstrip("/")
```

---

## Konfirmasi Sebelum Operasi Mutasi Data

Sebelum menjalankan operasi **create**, **write**, atau **unlink** (hapus) di Odoo melalui MCP, **wajib meminta konfirmasi** terlebih dahulu kepada pengguna.

### Prosedur Konfirmasi

1. Tampilkan API request yang akan dijalankan secara lengkap, termasuk:
   - Method yang digunakan (e.g., `create`, `write`, `unlink`)
   - Model Odoo yang dituju (e.g., `res.partner`, `sale.order`)
   - Data / parameter yang akan dikirimkan
2. Tanyakan apakah pengguna menyetujui request tersebut.
3. Hanya jalankan request **setelah pengguna memberi konfirmasi eksplisit** (misal: "ya", "lanjutkan", "ok").
4. Jika pengguna menolak atau membatalkan, jangan jalankan request.

### Format Tampilan API Request

Sebelum meminta konfirmasi, tampilkan request dalam format berikut:

```
Akan menjalankan API request berikut:

Method  : <create | write | unlink | call>
Model   : <nama model Odoo>
Params  : <data atau argumen yang akan dikirim>

Apakah Anda yakin ingin melanjutkan? (ya/tidak)
```

### Operasi yang Memerlukan Konfirmasi

| Operasi | Method MCP | Keterangan |
|---------|------------|------------|
| Membuat data baru | `create` | Membuat record baru |
| Mengedit / update data | `write` | Mengubah record yang sudah ada |
| Menghapus data | `unlink` | Menghapus record secara permanen |
| Memanggil method yang mengubah data | `call` | Bergantung pada konteks, konfirmasi jika berpotensi mengubah data |

### Operasi yang TIDAK Memerlukan Konfirmasi

Operasi baca tidak perlu konfirmasi:
- `search`
- `read`
- `search_read`
- `read_group`
- `name_search` / `name_get`
