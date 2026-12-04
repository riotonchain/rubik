# RUBIK

Buku, zine, dan tulisan kiri lainnya dalam satu mesin pencarian — katalog dari
lima arsip terbuka. Baca langsung di sini atau unduh berkasnya, gratis.

All resources should be free.

## Deploy ke GitHub Pages

1. Buat repo publik di GitHub (misalnya `rubik`), lalu push isi folder ini ke
   branch `main`.
2. Di repo: Settings → Pages → Source: Deploy from a branch → Branch `main`,
   folder `/ (root)`.
3. Situs terbit di `https://<username>.github.io/rubik/`.

Situs ini statis — tidak ada backend. Favorit, progres baca, tema, dan stabilo
tersimpan di localStorage peramban masing-masing.

## Struktur

- `index.html` — seluruh aplikasi (katalog + reader + stabilo).
- `assets/teks/*.json` — teks bacaan per judul (diambil dari berkas sumber
  terbuka; judul yang teksnya belum tersedia tampil sebagai pratinjau/unduh).
