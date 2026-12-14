# Alur Kerja Git

Proyek dikerjakan berdua dengan pembagian: satu orang di sisi backend (`internal/`, `main.go`, migrasi) dan satu orang di sisi tampilan (`web/`).

## Aturan

1. Branch `main` harus selalu bisa dijalankan.
2. Satu fitur satu branch, dengan nama seperti `feat/auth`, `feat/menu-crud`, atau `fix/healthz`.
3. Merge ke `main` lewat Pull Request, bukan push langsung.
4. Jika perlu mengubah folder milik rekan, bicarakan dulu.
5. Berkas rahasia (`.env`) tidak pernah di-commit.

## Langkah Harian

```bash
git checkout main
git pull
git checkout -b feat/nama-fitur
# ... bekerja ...
git add -A
git commit -m "feat: deskripsi singkat"
git push -u origin feat/nama-fitur
```

Setelah itu buka Pull Request di GitHub, minta rekan meninjau, lalu merge dan hapus branch.

## Pesan Commit

Gunakan awalan: `feat:` fitur baru, `fix:` perbaikan, `refactor:` perapian tanpa ubah perilaku, `docs:` dokumentasi, `test:` tes.

## Kontrak API

Agar sisi tampilan bisa bekerja sebelum backend selesai, bentuk endpoint dan JSON ditulis lebih dulu di `docs/api.md`. Perubahan kontrak diberi tahu ke rekan sebelum di-merge.