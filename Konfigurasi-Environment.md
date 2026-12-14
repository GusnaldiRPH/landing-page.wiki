# Konfigurasi Environment

Aplikasi dikonfigurasi lewat variabel environment. Saat pengembangan lokal, nilainya dibaca dari berkas `.env`. Berkas ini **tidak boleh** masuk ke Git (sudah ada di `.gitignore`).

| Variabel | Wajib | Keterangan |
|---|---|---|
| `PORT` | Tidak | Port server. Default 8080. Di Vercel diisi otomatis, jangan diatur manual. |
| `DATABASE_URL` | Ya | String koneksi PostgreSQL dari Supabase. |
| `SESSION_SECRET` | Ya | Kunci acak untuk menandatangani cookie sesi. Minimal 32 karakter. |

## DATABASE_URL

Gunakan string dari Supabase: **Connect → Transaction pooler** (port `6543`), bentuknya:

```text
postgresql://postgres.<ref-project>:<PASSWORD>@aws-0-<region>.pooler.supabase.com:6543/postgres
```

Perhatian:

- Ini **bukan** Project URL (`https://xxxx.supabase.co`).
- Ganti `<PASSWORD>` dengan password database. Jika mengandung karakter khusus, ubah ke bentuk URL-encoded.
- Salin host dari dashboard, jangan menebak.

## SESSION_SECRET

Buat nilai acak, misalnya di PowerShell:

```powershell
[guid]::NewGuid().ToString("N") + [guid]::NewGuid().ToString("N")
```

Gunakan nilai **berbeda** untuk lokal dan produksi.

## Yang Tidak Dipakai

Aplikasi terhubung langsung ke PostgreSQL dari sisi server, sehingga **anon key** dan **service_role key** Supabase tidak dipakai. Jangan pernah menaruh kunci tersebut di repositori atau di kode tampilan.