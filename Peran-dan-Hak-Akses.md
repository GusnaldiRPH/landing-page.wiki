# Peran dan Hak Akses

| Peran | Halaman | Kemampuan |
|---|---|---|
| Pengunjung | `/` | Melihat landing page dan menu, tanpa login |
| Kasir | `/kasir` | Membuat pesanan, mencatat pembayaran, menandai selesai |
| Barista | `/kds` | Melihat pesanan stasiun bar, mengubah status |
| Dapur | `/kds` | Melihat pesanan stasiun dapur, mengubah status |
| Admin | `/admin` | Semua yang di atas, ditambah kelola menu, meja, akun staf, dan laporan |

## Autentikasi

- Staf masuk dengan username dan password.
- Password disimpan sebagai hash bcrypt, tidak pernah sebagai teks biasa.
- Sesi memakai cookie bertanda tangan dengan atribut `HttpOnly` dan `SameSite=Lax`, serta `Secure` di lingkungan produksi.
- Pesan gagal login dibuat sama untuk username salah maupun password salah.
- Akun yang dinonaktifkan tidak bisa masuk.

## Otorisasi

Middleware memeriksa peran sebelum halaman atau endpoint dijalankan. Pengguna yang belum masuk diarahkan ke halaman login, dan pengguna yang peran-nya tidak sesuai ditolak. Pemeriksaan selalu dilakukan di server, bukan hanya dengan menyembunyikan tombol di tampilan.