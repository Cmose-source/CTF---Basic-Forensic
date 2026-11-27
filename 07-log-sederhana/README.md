# Jejak di Log

**Kategori:** Forensik  
**Kesulitan:** Mudah

## Cerita
Sebuah server dilaporkan sempat diakses tanpa izin. Tim memulihkan berkas log
autentikasi dari server tersebut, tetapi lognya penuh aktivitas rutin dan
percobaan login gagal dari berbagai alamat.

## Artefak
- `auth.log`

## Tujuan
Tentukan siapa yang benar-benar masuk tanpa izin dan temukan flag dari apa yang
ia jalankan.

## Format flag
`SIJA{...}`

## Hint
1. Banyak login gagal belum tentu insiden; cari login yang berhasil.
2. Perhatikan perintah yang dijalankan setelah login; ada data yang tidak
   tampil dalam bentuk aslinya.
