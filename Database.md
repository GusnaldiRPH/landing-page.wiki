# Database

Database memakai PostgreSQL di Supabase. Skema dan data awal ada di `internal/database/migrations/` dan menjadi **satu-satunya sumber kebenaran** struktur data. Jangan membuat tabel dengan cara lain.

## Tabel

| Tabel | Fungsi |
|---|---|
| `users` | Akun staf (kasir, barista, dapur, admin) dengan password ter-hash |
| `categories` | Kategori menu |
| `menu_items` | Daftar menu, harga, dan stasiun (bar atau dapur) |
| `option_groups` | Kelompok pilihan, misalnya gula atau susu |
| `options` | Pilihan di dalam kelompok |
| `menu_item_option_groups` | Menghubungkan menu dengan kelompok pilihan |
| `dining_tables` | Daftar meja |
| `orders` | Data pesanan, nomor antrean, dan status |
| `order_items` | Item dalam pesanan, dengan harga saat dipesan |
| `order_item_options` | Pilihan yang dipilih untuk tiap item |
| `payments` | Pembayaran dan metodenya |
| `order_status_logs` | Riwayat perubahan status |
| `daily_counters` | Penghitung nomor antrean per hari |

Ada juga fungsi `next_order_number(tanggal)` untuk menghasilkan nomor antrean harian secara atomik, sehingga tidak ada dua pesanan dengan nomor sama.

## Prinsip Desain

- **Uang disimpan sebagai bilangan bulat rupiah**, bukan desimal, agar tidak ada selisih pembulatan.
- **Harga disalin ke item pesanan** saat pesanan dibuat, sehingga mengubah harga menu tidak mengubah pesanan lama.
- **Total dihitung di server**, tidak pernah dipercaya dari kiriman browser.
- **Row Level Security aktif** di semua tabel tanpa kebijakan publik, dan hak akses `anon` serta `authenticated` dicabut. Hanya backend yang mengakses data.
- **Pesanan tidak dihapus**, hanya dibatalkan dengan alasan, agar laporan tetap utuh.

## Cara Menjalankan Skema

1. Buka Supabase → **SQL Editor**.
2. Jalankan `001_init.sql`, lalu `002_seed.sql`.
3. Periksa di **Table Editor** bahwa tabel sudah terbentuk.

Perubahan skema berikutnya dibuat sebagai berkas migrasi baru (`003_...`, dan seterusnya), bukan dengan mengedit berkas lama yang sudah dijalankan.