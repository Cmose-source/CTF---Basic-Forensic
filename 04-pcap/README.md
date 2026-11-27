# Percakapan Jaringan

**Kategori:** Forensik
**Kesulitan:** Mudah–Menengah

## Cerita
Tim menerima tangkapan lalu lintas jaringan dari sebuah komputer yang diduga
mengirim laporan ke server internal. Sebagian besar lalu lintas tampak biasa.

## Artefak
- `capture.pcap`

## Tujuan
Temukan flag yang dikirim dalam percakapan jaringan.

## Format flag
`SIJA{...}`

## Hint
1. Cari paket yang benar-benar membawa konten, bukan hanya koneksi.
2. Coba ikuti HTTP stream pada percakapan yang menarik.
