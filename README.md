# STEMBAYO CTF — Soal Forensik (Pemula)

Sepuluh soal forensik bertingkat, mulai dari yang paling mudah. Setiap soal
memiliki folder sendiri berisi artefak dan deskripsi tantangannya.

| # | Folder | Judul | Konsep | Kesulitan |
|---|--------|-------|--------|-----------|
| 1 | `01-metadata/` | Jejak di Foto | Metadata EXIF | Mudah |
| 2 | `02-appended/` | Poster yang Terlalu Berat | Data setelah akhir file | Mudah |
| 3 | `04-pcap/` | Percakapan Jaringan | Analisis PCAP / HTTP stream | Mudah–Menengah |
| 4 | `05-pulihkan-catatan/` | Pulihkan Catatan | Pemulihan data terhapus | Mudah |
| 5 | `06-magic-bytes/` | Nama yang Menipu | Magic bytes / signature file | Mudah |
| 6 | `07-log-sederhana/` | Jejak di Log | Analisis log + encoding | Mudah |
| 7 | `08-arsip-kembar/` | Arsip Kembar | Perbandingan pohon folder | Mudah–Menengah |
| 8 | `09-urutan-waktu/` | Urutan Waktu | Timeline waktu modifikasi | Mudah–Menengah |
| 9 | `10-bukti-terkubur/` | Bukti Terkubur | File carving | Mudah–Menengah |
| 10 | `11-riwayat-browser/` | Jejak Pencarian | Artefak peramban (SQLite) | Mudah–Menengah |

## Format flag
Semua flag berformat `SIJA{...}`.

## Struktur

```
01-metadata/         duhgusti + README.md
02-appended/         whenyh.jpg + README.md
04-pcap/             capture.pcap + README.md
05-pulihkan-catatan/ disk.img + README.md
06-magic-bytes/      memo.jpg + README.md
07-log-sederhana/    auth.log + README.md
08-arsip-kembar/     arsip/ + arsip-cadangan/ + README.md
09-urutan-waktu/     bukti.zip + README.md
10-bukti-terkubur/   disk.img + README.md
11-riwayat-browser/  History + README.md
```

> Materi panitia (write-up, builder, dan panduan internal) sengaja tidak
> disertakan dalam repositori ini.
# CTF---Basic-Forensic
