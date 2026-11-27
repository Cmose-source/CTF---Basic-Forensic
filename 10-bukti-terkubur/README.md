# Bukti Terkubur

**Kategori:** Forensik  
**Kesulitan:** Mudah–Menengah

## Cerita
Sebuah media penyimpanan disita dalam keadaan sebagian besar ruangnya sudah
dibersihkan. Pemiliknya mengaku hanya menyimpan satu catatan lama. Namun dari
kapasitas yang terpakai, tim mencurigai pernah ada berkas lain di media itu.

## Artefak
- `disk.img`

## Tujuan
Temukan berkas yang masih tertinggal di dalam image, pulihkan, lalu temukan flag
di dalamnya.

## Format flag
`SIJA{...}`

## Hint
1. Data yang "terhapus" belum tentu hilang; ada pola awal dan akhir berkas yang
   bisa dicari.
2. Setelah menemukan berkas, periksa isinya — flag tidak selalu berupa teks
   bebas.
