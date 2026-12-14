# Deploy ke Vercel

## Prasyarat

- `go.mod` dan `main.go` berada di **root** repositori.
- Server membaca port dari variabel `PORT`.
- Template dan berkas statis **di-embed** ke binary memakai `go:embed`, karena hanya binary hasil build yang berjalan di Vercel dan folder `web/` tidak tersedia di runtime.

## Langkah

1. Impor repositori GitHub ke Vercel.
2. Pastikan framework preset adalah **Go**.
3. Di **Settings → Environment Variables**, isi `DATABASE_URL` dan `SESSION_SECRET` (lihat [Konfigurasi Environment](Konfigurasi-Environment)).
4. Lakukan deploy. Setiap perubahan environment variable perlu **Redeploy** agar berlaku.

## Catatan

- Gunakan string **Transaction pooler** Supabase karena fungsi serverless membuka banyak koneksi singkat.
- Gunakan `SESSION_SECRET` yang berbeda dari milik lokal.
- Koneksi berumur panjang seperti SSE berisiko di serverless, sehingga pembaruan layar memakai polling.
- Cek `/healthz` setelah deploy untuk memastikan database terhubung. Endpoint ini hanya boleh menampilkan status, tidak boleh menampilkan string koneksi.