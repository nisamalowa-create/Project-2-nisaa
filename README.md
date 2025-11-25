# Project-2-nisaa
GAMBAR 1
https://drive.google.com/file/d/1-mxerW2UQLVjvZT7rY7-T8G0doBAci_R/view?usp=drivesdk
cd	Change Directory	Berpindah direktori/folder
mkdir ntsaa	Make Directory	Membuat folder bernama ntsaa
cd ntsaa	Change Directory	Masuk ke folder ntsaa
nano backup.sh	Text Editor	Membuat & mengedit file script backup.sh menggunakan editor nano
chmod +x backup.sh	Change Mode	Memberikan izin execute (bisa dijalankan) pada file backup.sh
mkdir project_file_management	Make Directory	Membuat folder bernama project_file_management di dalam folder saat ini
cd project_file_management	Change Directory	Masuk ke folder project_file_management
touch file{1..10}.pdf	Touch + Range Expansion	Membuat 10 file kosong bernama: <br> file1.pdf, file2.pdf, ... file10.pdf
touch file{1..10}.txt	Touch + Range Expansion	Membuat 10 file kosong format .txt: <br> file1.txt, file2.txt, ... file10.txt
cd ..	Naik 1 folder	Kembali ke direktori sebelumnya (keluar dari project_file_management)
./backup.sh	Menjalankan Script	Menjalankan script backup yang dibuat sebelumnya
Pesan Output Script	Notifikasi	Menampilkan hasil backup dan membuat file arsip .tar.gz
# Kesimpulan dari Alur Perintah

1. Membuat folder kerja


2. Membuat script backup


3. Memberi izin agar script bisa dijalankan


4. Membuat folder untuk file proyek


5. Membuat banyak file PDF & TXT secara otomatis


6. Menjalankan script untuk melakukan backup


7. Backup berhasil → menghasilkan file .tar.gz

GAMBAR 2
https://drive.google.com/file/d/1-9-luJ8jkDLWzVL0tNaHPXD-r5fpO7Dp/view?usp=drivesdk

Mendefinisikan shell yang digunakan

#!/bin/bash

 Memberitahu bahwa script dijalankan dengan Bash shell

 Menentukan folder sumber yang akan di-backup

SOURCE_DIR="/home/revalina/ntsaa/project_file_management"

 Semua file yang akan dibackup diambil dari folder ini
 Menentukan folder tujuan backup

BACKUP_DIR="/home/revalina/backup1"

→ Hasil backup akan disimpan di folder ini


---

 Membuat folder backup jika belum ada

mkdir -p "$BACKUP_DIR"

→ -p memastikan tidak error kalau folder sudah ada

 Membuat timestamp (tanggal & jam sekarang)

TIMESTAMP=$(date '+%Y%m%d_%H%M%S')

 Contoh hasil: 20251123_181122
Ini digunakan untuk nama file backup agar unik

Menentukan nama file backup

BACKUP_FILE="backup_$TIMESTAMP.tar.gz"

→ File hasil backup akan bernama:
backup_20251123_181122.tar.gz (contoh)

 Menentukan file log

LOG_FILE="$BACKUP_DIR/backup.log"

→ Semua aktivitas backup akan dicatat pada file ini

 Mencari file yang akan dibackup

FILES_TO_BACKUP=$(find "$SOURCE_DIR" -type f \( -name "*.pdf" -o -name "*.txt" \) -mtime -7)

Maksudnya:

find → mencari file

-type f → hanya file (bukan folder)

-name "*.pdf" -o -name "*.txt" → hanya file PDF atau TXT

-mtime -7 → file yang berumur kurang dari 7 hari


 Jadi script hanya backup file PDF & TXT yang baru (<7 hari)

 Mengecek apakah file ditemukan

if [ -z "$FILES_TO_BACKUP" ]; then
    echo "$TIMESTAMP - Tidak ditemukan file yang memenuhi kriteria backup." >> "$LOG_FILE"
    echo "Backup gagal: tidak ada file yang sesuai kriteria."
    exit 1
fi

Jika tidak ada file baru:

Dicatat di log bahwa backup gagal

Script berhenti

 Kesimpulan Fungsi Script

Bagian	Fungsi

Menentukan folder sumber dan tujuan	Untuk lokasi backup
Membuat timestamp	Agar nama backup unik
Seleksi file PDF/TXT terbaru	Backup hanya file penting dan terbaru
Log aktivitas backup	Bisa dicek jika ada error
