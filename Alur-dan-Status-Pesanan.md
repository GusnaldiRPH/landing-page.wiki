# Alur dan Status Pesanan

## Alur Singkat

1. Pelanggan melihat menu atau layar display.
2. Kasir mencatat pesanan dan pilihan (gula, susu, catatan).
3. Sistem menghitung total dan memberi nomor antrean harian.
4. Pelanggan memilih metode pembayaran dan membayar.
5. Pesanan muncul di layar stasiun terkait (bar dan/atau dapur).
6. Barista atau koki menandai pesanan siap.
7. Nomor antrean tampil di layar display, pelanggan mengambil pesanan.
8. Kasir menandai selesai.

Sistem memakai pola **bayar dulu**, sehingga pesanan baru diteruskan ke dapur setelah pembayaran tercatat.

## Status Pesanan

| Status | Arti |
|---|---|
| `menunggu_pembayaran` | Pesanan tercatat, belum dibayar |
| `dibayar` | Pembayaran diterima, menunggu diproses |
| `diproses` | Sedang dibuat oleh bar atau dapur |
| `siap` | Siap diambil pelanggan |
| `selesai` | Sudah diterima pelanggan |
| `dibatalkan` | Dibatalkan, wajib disertai alasan |

Urutan normalnya: `menunggu_pembayaran → dibayar → diproses → siap → selesai`. Status tidak boleh melompat atau mundur sembarangan, dan setiap perubahan dicatat di `order_status_logs` beserta siapa yang mengubahnya.

## Pembatalan

Pesanan yang dibatalkan harus punya alasan. Pembatalan setelah pembayaran ditangani sebagai pembatalan dengan catatan, bukan penghapusan data.

## Layar Display

Layar display dan layar stasiun memperbarui data secara berkala (polling), bukan koneksi terus-menerus. Pendekatan ini dipilih karena lebih stabil di Vercel yang berbasis fungsi serverless.