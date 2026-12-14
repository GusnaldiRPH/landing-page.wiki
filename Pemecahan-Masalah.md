# Pemecahan Masalah

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| `go` tidak dikenali di terminal | PATH belum dimuat | Tutup lalu buka lagi VS Code atau terminal |
| `git add .` tidak menambahkan apa pun | Perintah dijalankan di subfolder | Jalankan `git add -A` |
| Aplikasi gagal start, koneksi database ditolak | `DATABASE_URL` salah | Pastikan memakai string Transaction pooler `postgresql://...:6543/postgres`, bukan Project URL `https://...` |
| Tidak bisa terhubung walau string benar | Password salah atau berisi karakter khusus | Reset password database dan URL-encode karakter khusus |
| Vercel menampilkan `500 FUNCTION_INVOCATION_FAILED` | Environment variable belum diisi, atau template tidak di-embed | Buka Logs di Vercel, isi `DATABASE_URL` dan `SESSION_SECRET`, lalu Redeploy |
| Error `pattern matches no files` | Folder `web/` tidak ditemukan oleh `go:embed` | Pastikan path embed benar dan folder tidak kosong; `.gitignore` tidak boleh mengecualikannya |
| Perubahan CSS tidak tampil | Cache browser | Hard refresh dengan `Ctrl+Shift+R` |
| Login admin tidak bisa | Akun admin belum dibuat | Jalankan perintah pembuat admin yang dijelaskan di README |
| Tabel tidak sesuai kode | Skema ganda atau berbeda | Gunakan hanya berkas SQL di folder migrasi sebagai acuan |

Jika masalah belum teratasi, buat **Issue** di repositori dengan menyertakan pesan error lengkap, tetapi **tanpa password atau string koneksi**.