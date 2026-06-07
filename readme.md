# README

## 1. Cara Download dan Pasang dari GitHub

1. Buka repository di GitHub.
2. Klik tombol Code.
3. Pilih salah satu:
   - Download ZIP
   - Git clone
4. Jika menggunakan ZIP, ekstrak file ke folder yang Anda suka.
5. Masuk ke folder project melalui terminal.

Contoh:

```bash
git clone https://github.com/username/nama-repo.git
cd nama-repo
```

## 2. Cara Pasang Tools di Perangkat Baru

Pastikan tools berikut sudah ada:

- Git
- Python 3
- pip

Cek versi di terminal:

```bash
git --version
python3 --version
pip --version
```

Jika belum ada, instal dulu dari situs resmi.

## 3. Cara Instal Dependency agar Bisa Jalan

Gunakan virtual environment supaya aman:

```bash
cd /path/ke/project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Jika Anda menggunakan Windows PowerShell:

```powershell
cd C:\path\ke\project
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 4. Cara Menjalankan Program di Terminal

Untuk melihat help/opsi yang tersedia:

```bash
python3 l7.py -h
```

Contoh menjalankan program dengan target URL:

```bash
python3 l7.py -url https://example.com -m cc -v 5 -t 800 -s 60
```

Penjelasan parameter:

- -url   : alamat target
- -m     : mode (cc / post / head)
- -v     : jenis proxy (4 / 5 / http)
- -t     : jumlah thread
- -s     : durasi waktu dalam detik
- -down  : download proxy list
- -check : cek proxy list

## 5. Contoh Jalankan yang Sudah Diuji

Perintah berikut sudah berhasil diuji di lingkungan ini:

```bash
python3 l7.py -h
```
