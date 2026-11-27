# Pulihkan Catatan

**Kategori:** Forensik  
**Kesulitan:** Mudah

## Cerita
Sebuah image hasil akuisisi dari media penyimpanan ditemukan saat pemeriksaan.
Pemiliknya mengaku sempat menghapus catatan sebelum perangkat diserahkan.
Katanya, catatan itu berisi pesan yang sulit ditemukan kalau hanya dilihat
sekilas — dan ia sempat meninggalkan pesan yang menyesatkan.

## Artefak
- `disk.img`

## Tujuan
Periksa image dan pulihkan catatan yang relevan, lalu temukan flag di dalamnya.

## Format flag
`SIJA{...}`

## Hint
1. Image disk dapat berisi sisa data dari catatan yang sudah dihapus.
2. Tidak semua `SIJA{...}` yang ditemukan adalah flag asli; periksa apakah
   potongannya saling menyambung.
