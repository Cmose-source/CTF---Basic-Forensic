# Poster yang Terlalu Berat

**Kategori:** Forensik  
**Kesulitan:** Mudah

## Cerita
Poster resmi acara dibagikan ke peserta. Ukurannya terasa sedikit lebih besar
dari poster biasa, tetapi tetap bisa dibuka tanpa masalah.

## Artefak
- `whenyh.jpg`

## Tujuan
Temukan data yang tidak seharusnya ikut tercetak di poster.

## Format flag
`SIJA{...}`

## Hint
1. Periksa apakah isi file benar-benar berhenti di akhir data gambar.
2. Data di bagian akhir file tidak langsung terbaca sebagai flag; kamu mungkin
   perlu membuka lapisan encoding-nya lebih dari sekali.
