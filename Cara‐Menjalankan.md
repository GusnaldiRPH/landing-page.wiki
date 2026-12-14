# Cara Menjalankan

## Kebutuhan

- Go (versi sesuai `go.mod`)
- Git
- Akun Supabase dengan project yang sudah dibuat dan skemanya sudah dijalankan
- Editor kode, misalnya VS Code dengan ekstensi Go

## Langkah

1. Kloning repositori:

   ```bash
   git clone https://github.com/GusnaldiRPH/landing-page.git
   cd landing-page
   ```

2. Salin contoh konfigurasi, lalu isi nilainya (lihat halaman [Konfigurasi Environment](Konfigurasi-Environment)):

   ```bash
   cp .env.example .env
   ```

   Di PowerShell: `Copy-Item .env.example .env`

3. Unduh dependensi:

   ```bash
   go mod tidy
   ```

4. Jalankan aplikasi:

   ```bash
   go run .
   ```

5. Buka `http://localhost:8080` untuk landing page dan `http://localhost:8080/healthz` untuk memeriksa status aplikasi dan koneksi database.

## Menjalankan Tes

```bash
go test ./...
```

Tes dirancang tetap berjalan tanpa koneksi PostgreSQL.

## Membuat Akun Admin

Akun admin tidak disimpan di berkas SQL. Buat lewat perintah khusus yang meminta password saat dijalankan, lalu menyimpannya dengan bcrypt. Nama perintah dan cara pakainya dijelaskan di `README.md`.