# Urutan Waktu

**Kategori:** Forensik  
**Kesulitan:** Mudah–Menengah

## Cerita
Dari sebuah laptop disita sekumpulan catatan yang isinya tampak acak dan
sebagian saling menyalin. Tim penyidik yakin catatan itu pernah dibaca atau
diubah dalam satu rentetan kejadian pada malam yang sama, tetapi urutannya
tidak tercatat di dalam teks.

## Artefak
- `bukti.zip` — kumpulan catatan dalam beberapa folder

> Ekstrak dulu arsipnya sebelum memeriksa isinya. Waktu modifikasi setiap file
> hanya tersimpan di dalam ZIP, jadi jangan ubah atau salin ulang file hasil
> ekstraksi sebelum memeriksanya.

## Tujuan
Temukan catatan yang menyimpan potongan pesan, lalu susun potongan tersebut
sesuai urutan kejadiannya menjadi satu flag.

## Format flag
`SIJA{...}`

## Hint
1. Setiap file punya metadata yang tidak terlihat saat isinya dibaca.
2. Perhatikan waktu modifikasi, bukan nama file: nama bisa menyesatkan.
