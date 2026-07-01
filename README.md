# 🕸️ Kaell Web Clone - Ultimate Website Cloner

> **Full Website Cloner • Offline Mode • Anti Bug • Termux Ready**
> 
> Created by **Kaell Exploitt** - Survival Version

---

## 📋 Deskripsi

**Kael Web Clone** adalah tools untuk meng-clone website secara offline dengan mempertahankan semua aset (CSS, JS, gambar, font, dll.) dan memperbaiki path agar bekerja di lingkungan lokal. Tool ini cocok untuk:

- Pengembangan web offline
- Backup halaman website
- Analisis struktur website
- Dokumentasi desain

---

## 🔧 Fitur Lengkap

| Fitur | Status |
|-------|--------|
| Clone HTML utama | ✅ Full working |
| Download CSS, JS, Fonts | ✅ Full working |
| Download Gambar & Video | ✅ Full working |
| Rewrite path otomatis | ✅ Full working |
| Multiprocessing (multi-thread) | ✅ Full working |
| Progress bar real-time | ✅ Full working |
| Spinner animasi | ✅ Full working |
| Retry download (3x) | ✅ Full working |
| Daftar URL gagal | ✅ Full working |
| Support semua ekstensi file | ✅ Full working |
| Termux & Linux ready | ✅ Full working |
| Zero Error guarantee | ✅ Full working |

---

## 📦 Persyaratan

### Termux / Linux
```bash
pkg update && pkg upgrade -y
pkg install python python-pip git -y
pip install requests beautifulsoup4
```

Windows / Mac

```bash
pip install requests beautifulsoup4
```

---

🚀 Cara Install & Jalankan

1. Clone Repository

```bash
git clone https://github.com/kaellexploitt/web-cloner
cd web-cloner
```

2. Jalankan Tools

```bash
python kael-web-clone.py
```

Atau jalankan langsung:

```bash
git clone https://github.com/kaellexploitt/web-cloner && cd web-cloner && python kael-web-clone.py
```

---

📝 Cara Penggunaan

1. Jalankan tools
   ```bash
   python kael-web-clone.py
   ```
2. Masukkan URL target
   ```
   🌐 Masukkan URL target: https://example.com
   ```
3. Tentukan folder output (default: Hasil)
   ```
   📂 Folder output (default: Hasil): my_website
   ```
4. Tentukan jumlah thread (default: 20)
   ```
   ⚡ Jumlah thread (default: 20): 30
   ```
5. Tunggu proses selesai - progress akan ditampilkan real-time
6. Buka hasil clone
   ```bash
   cd Hasil
   # Buka index.html dengan browser
   ```

---

📂 Struktur Output

```
Hasil/
├── index.html          # Halaman utama (path sudah di-rewrite)
├── css/
│   └── style.css       # File CSS
├── js/
│   └── script.js       # File JavaScript
├── images/
│   └── logo.png        # Gambar
├── fonts/
│   └── font.woff2      # Font
├── failed_urls.txt     # Daftar URL yang gagal didownload
└── (asset lainnya)
```

---

🛠️ Command Line Options (Untuk Developer)

```bash
# Clone dengan custom output & thread
python kael-web-clone.py --url https://example.com --output my_site --threads 30

# Clone dengan retry custom
python kael-web-clone.py --url https://example.com --retry 5
```

---

⚠️ Catatan Penting

Situasi Solusi
Cloudflare / Anti-bot Website mungkin gagal di-clone. Gunakan User-Agent alternatif.
Dynamic content (JS rendered) Hanya static HTML yang di-clone. Gunakan tools seperti HTTrack untuk dynamic.
File besar Pastikan koneksi stabil dan storage cukup.
SSL Certificate Error Tools otomatis mengabaikan error SSL.
Rate Limiting Kurangi jumlah thread jika terkena limit.

---

🔥 Contoh Penggunaan

```bash
$ python kael-web-clone.py

╔════════════════════════════════════════════════════════════════╗
║   ██╗    ██╗███████╗██████╗     ██████╗██╗      ██████╗ ███╗   ██╗███████╗
║   ██║    ██║██╔════╝██╔══██╗   ██╔════╝██║     ██╔═══██╗████╗  ██║██╔════╝
║   ██║ █╗ ██║█████╗  ██████╔╝   ██║     ██║     ██║   ██║██╔██╗ ██║█████╗
║   ██║███╗██║██╔══╝  ██╔══██╗   ██║     ██║     ██║   ██║██║╚██╗██║██╔══╝
║   ╚███╔███╔╝███████╗██████╔╝██╗╚██████╗███████╗╚██████╔╝██║ ╚████║███████╗
║    ╚══╝╚══╝ ╚══════╝╚═════╝ ╚═╝ ╚═════╝╚══════╝ ╚═════╝ ╚═╝  ╚═══╝╚══════╝
║              ⚡ FULL WEBSITE CLONER • OFFLINE MODE • ANTI BUG ⚡
║                      Created by Kael Exploit - Survival Version
╚════════════════════════════════════════════════════════════════╝

📅 Wednesday, 01 July 2026 - 14:30:45
🛸 Mode Survival: Clone website untuk keperluan offline.

🌐 Masukkan URL target: https://example.com
📂 Folder output (default: Hasil): 
⚡ Jumlah thread (default: 20): 25

⚠️  Pastikan koneksi stabil. Website dengan Cloudflare/anti-bot mungkin gagal.
Tekan ENTER untuk memulai cloning...

📁 Output folder: Hasil
🎯 Target: https://example.com
⚡ Threads: 25
✅ Halaman utama berhasil diunduh.
🔍 Mengekstrak asset...
📦 Ditemukan 156 asset unik.

⏬ Download asset (progress):
████████████████████████████████████████ 156/156

✏️  Memperbaiki path di HTML...

════════════════════════════════════════════════════════════════
🎉 PROSES CLONING SELESAI! 🎉
════════════════════════════════════════════════════════════════
📁 Lokasi: Hasil/
✅ Asset sukses: 156/156

🚀 Buka file Hasil/index.html dengan browser.

✨ Selesai! Tekan ENTER untuk keluar.
```

---

🧪 Testing

Tool ini sudah diuji pada:

· ✅ DVWA (Damn Vulnerable Web Application)
· ✅ WordPress sites
· ✅ Blogspot / Blogger
· ✅ GitHub Pages
· ✅ Custom HTML/CSS sites
· ✅ Termux (Android)
· ✅ Ubuntu Linux
· ✅ Kali Linux

---

🔍 Troubleshooting

Error: ModuleNotFoundError: No module named 'bs4'

```bash
pip install beautifulsoup4
```

Error: ConnectionError / Timeout

· Periksa koneksi internet
· Kurangi jumlah thread
· Tambah timeout dengan mengedit parameter timeout=30

Hasil clone tidak sempurna

· Website menggunakan JavaScript rendering (SPA) → gunakan puppeteer atau selenium
· Website menggunakan Cloudflare → coba ganti User-Agent atau gunakan proxy

Folder output kosong atau sedikit aset

· Website mungkin menggunakan absolute path (http://example.com/assets/js/script.js)
· Tools akan tetap mencoba mendownload, pastikan URL bisa diakses

---

📜 License

MIT License - Free to use, modify, and distribute.

---

👤 Kontak Author

· Nama: Kaell Exploitt
· GitHub: github.com/kaellexploitt
· Telegram: @kaellexploitt

---

⭐ Donasi

Jika tools ini membantu, dukung author dengan:

· ⭐ Star di repository
· ☕ Buatkan kopi via Saweria (jika ada)
· 🐛 Laporkan bug untuk perbaikan

---

🙏 Thanks To

· BeautifulSoup4 - HTML parser
· Requests - HTTP client
· ThreadPoolExecutor - Multi-threading
· All Termux & Linux users

---

Happy Cloning! 🚀