# Arsip Kembar

**Kategori:** Forensik  
**Kesulitan:** Mudah–Menengah

## Cerita
Sebuah organisasi menyimpan arsip laporan bulanan beserta salinan cadangannya.
Saat dilakukan audit, muncul kecurigaan bahwa salinan cadangan tidak sepenuhnya
sama dengan arsip aslinya. Banyak catatan di dalamnya tampak serupa, sehingga
membaca satu per satu justru membingungkan.

## Artefak
- `arsip/` — arsip asli, dibagi per kuartal dan bulan
- `arsip-cadangan/` — salinan cadangan dengan struktur yang sama

## Tujuan
Bandingkan kedua arsip dan temukan data yang diselipkan ke dalam salinan
cadangan. Rangkai data tersebut menjadi satu flag.

## Format flag
`SIJA{...}`

## Hint
1. Membaca semua file satu per satu tidak efisien; bandingkan kedua pohon folder
   sekaligus.
2. Perubahan kecil belum tentu penting. Ada beberapa perbedaan yang sengaja
   dibuat sebagai umpan.
