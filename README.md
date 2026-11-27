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

## Cara mengerjakan

Setiap folder soal berisi `README.md` (cerita, tujuan, format flag, hint) dan
artefaknya. Contoh awal:

```bash
cd 01-metadata && exiftool -a -G1 duhgusti
cd ../02-appended && file whenyh.jpg
cd ../04-pcap && tshark -r capture.pcap -q -z follow,tcp,ascii,2
cd ../05-pulihkan-catatan && strings -td disk.img
cd ../06-magic-bytes && xxd -l 16 memo.jpg
cd ../07-log-sederhana && grep 'Accepted' auth.log
cd ../08-arsip-kembar && diff -r arsip arsip-cadangan
cd ../09-urutan-waktu && unzip bukti.zip && find bukti -type f -printf '%TY-%Tm-%Td %TH:%TM  %p\n' | sort
cd ../10-bukti-terkubur && binwalk disk.img
cd ../11-riwayat-browser && sqlite3 History ".tables"
```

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
