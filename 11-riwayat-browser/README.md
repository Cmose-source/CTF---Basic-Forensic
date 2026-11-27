# Jejak Pencarian

**Kategori:** Forensik  
**Kesulitan:** Mudah–Menengah

## Cerita
Sebuah laptop diserahkan untuk diperiksa. Penggunanya mengaku hanya memakai
komputer itu untuk pekerjaan kantor dan tidak pernah membuka hal yang
mencurigakan. Dari perangkat tersebut tim berhasil menyalin satu berkas riwayat
peramban.

## Artefak
- `History` — basis data riwayat peramban (SQLite)

## Tujuan
Selidiki riwayat peramban dan temukan catatan yang tidak seharusnya dibuka.
Rangkai temuan tersebut menjadi satu flag.

## Format flag
`SIJA{...}`

## Hint
1. Berkas ini bukan teks biasa; kenali formatnya sebelum membacanya.
2. Peramban mencatat lebih dari sekadar alamat situs. Urutan kunjungan juga
   tersimpan.
