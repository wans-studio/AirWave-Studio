# AirWave Studio — by JiwanDev

<p align="center">
  <img src="./image/airwave-logo.jpg" alt="Logo AirWave Studio" width="160" />
</p>

<p align="center">
  <strong>Studio Live Streaming Desktop All-in-One yang Super Ringan untuk Windows 10/11 (x64)</strong><br />
  <sub>Dibangun dengan Rust Native · Dual Canvas 16:9 + 9:16 · Live Ganda TikTok &amp; YouTube · AirWave Deck (PNGTuber, Auto Rank, Interaksi Game, Music Request, Alert Donasi) · 100% Gratis</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Versi-v1.0.0-2563EB?style=for-the-badge" alt="Versi v1.0.0" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A?style=for-the-badge&logo=windows" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Engine-Rust%20Native-EA580C?style=for-the-badge&logo=rust" alt="Rust Native" />
  <img src="https://img.shields.io/badge/SHA256-Verified-16A34A?style=for-the-badge&logo=virustotal" alt="SHA256 Verified" />
  <img src="https://img.shields.io/badge/Harga-100%25%20Gratis-0EA5E9?style=for-the-badge" alt="Gratis" />
</p>

<p align="center">
  <a href="https://github.com/wans-studio/AirWave-Studio/releases/latest"><strong>Download v1.0.0</strong></a> ·
  <a href="#-pembaruan-di-v100"><strong>Update v1.0.0</strong></a> ·
  <a href="#-seberapa-ringan-airwave-studio"><strong>Performa</strong></a> ·
  <a href="#-fitur-lengkap"><strong>Fitur Lengkap</strong></a> ·
  <a href="#-galeri-tampilan-aplikasi"><strong>Galeri UI</strong></a> ·
  <a href="#-unduhan--checksum-sha256-resmi"><strong>Checksum &amp; VirusTotal</strong></a> ·
  <a href="./SECURITY.md"><strong>Keamanan</strong></a>
</p>

<p align="center">
  <img src="./image/app-dual-canvas.png" alt="AirWave Studio Dual Canvas 16:9 dan 9:16" width="100%" />
</p>

---

> [!NOTE]
> **Rilis Resmi `v1.0.0` (Windows x64 — 100% Gratis)**  
> Di versi **`v1.0.0`** ini telah dilakukan berbagai **perbaikan bug (*bug fixes*)**, **penyempurnaan fitur**, serta **peningkatan stabilitas dan performa** agar pengalaman live streaming semakin lancar, ringan, dan nyaman. Pengguna **`v1.0.0.beta`** dapat langsung memperbarui ke **`v1.0.0`** lewat menu **Pengaturan → Pembaruan** di dalam aplikasi.

> [!CAUTION]
> **Disclaimer:** **AirWave Studio** adalah perangkat lunak independen (*unofficial client*) yang disediakan apa adanya (*"as is"*). Tidak berafiliasi dengan TikTok / ByteDance Ltd., YouTube / Google LLC, Moonton, Garena, atau penerbit game/layanan mana pun. Segala risiko penggunaan akun dan siaran sepenuhnya menjadi tanggung jawab pengguna.

---

## 🆕 Pembaruan di `v1.0.0`

- **Perbaikan Bug (*Bug Fixes*):** Sejumlah bug yang ditemukan pada versi beta telah diperbaiki untuk meningkatkan keandalan saat siaran, perekaman, dan pengelolaan adegan.
- **Penyempurnaan Fitur:** Beberapa fitur utama dan interaksi studio telah disempurnakan agar lebih responsif, akurat, dan mudah digunakan.
- **Stabilitas & Performa:** Optimasi kestabilan aplikasi untuk pemakaian sesi live jangka panjang di Windows 10/11 (x64).

---

## ⚡ Seberapa Ringan AirWave Studio?

Banyak streamer harus membuka 4–5 aplikasi terpisah sekaligus (aplikasi live, overlay pihak ketiga, aplikasi PNGTuber, alat baca komentar/TTS, dan pemutar request lagu) yang membuat RAM penuh dan FPS game anjlok.

**AirWave Studio** menggabungkan semuanya ke dalam **satu aplikasi Rust native** — tanpa shell berat berbasis Electron/Chromium di antarmuka utama — sehingga tetap enteng dipakai di laptop/PC spek menengah ke bawah maupun PC gaming.

| Aspek Efisiensi | Detail di AirWave Studio `v1.0.0` |
| :--- | :--- |
| **Arsitektur UI** | **Rust Native Windows (x64)** — startup cepat, responsif, tanpa overhead browser Electron di UI utama |
| **Ukuran Paket Portable** | Hanya **`30.51 MB`** (`AirWave-Studio-v1.0.0-Windows-x64-Portable.zip`) — ekstrak langsung jalan |
| **Ukuran Binary Utama** | Hanya **`40.94 MB`** (`AirWave-Studio.exe`) |
| **Ukuran Setup Installer** | **`218.08 MB`** — **All-in-One offline-ready**, sudah terbundel komponen pendukung (FFmpeg, Android Mirroring `scrcpy/ADB`, & iOS AirPlay) |
| **Mode Eco (Hemat Resource)** | Terukur memangkas beban **CPU media hingga ~38.8%** dan lebih hemat RAM saat pratinjau dijeda |
| **Beban Engine Media (Uji Lokal)** | Simulasi lokal 1 tujuan hanya ~**42.2 MiB RAM** (~**36.6 MiB** di Mode Eco), 2 tujuan ~**54.6 MiB RAM** dengan **0 frame drop** |
| **Encoder GPU Otomatis** | **Auto-Preset GPU (Dual-GPU Safe)** untuk **NVIDIA (NVENC)**, **AMD (AMF)**, dan **Intel (QSV)** + **Benchmark Otomatis** sebelum live |
| **Perlindungan Memori** | **Memory Guard** bawaan menjaga kestabilan sesi live berjam-jam |
| **Pemantau Real-Time** | Bar status tetap (tidak bergeser) menampilkan **CPU, GPU, RAM, FPS, Bitrate Audio/Video**, serta **Kecepatan Internet Download (`↓`) & Upload (`↑`)** |

### 💻 Spesifikasi Minimum yang Disarankan
- **OS:** Windows 10 (64-bit, 1903+) atau Windows 11 (64-bit)
- **CPU:** Intel Core i3 / AMD Ryzen 3 (atau setara 4-thread ke atas)
- **RAM:** Minimum 4 GB (disarankan 8 GB+ jika sambil bermain game berat)
- **GPU:** DirectX 11 / GPU terintegrasi atau diskrit (NVIDIA / AMD / Intel dengan dukungan hardware encoder lebih direkomendasikan)
- **Penyimpanan:** ±350 MB ruang kosong untuk instalasi penuh beserta komponen

---

## ✨ Fitur Lengkap

### 🎥 1. Kanvas Fleksibel & Pusat Siaran Live Ganda
- **3 Mode Kanvas Instan:** **16:9 Lanskap**, **9:16 Vertikal**, dan **Dua Output (Dual Canvas 16:9 + 9:16)** sekaligus dalam satu adegan (*scene*).
- **Mode Studio (Preview → Program):** Atur tata letak adegan di pratinjau terlebih dahulu sebelum klik **Cut** ke layar siaran.
- **Pusat Siaran Live Ganda:** Siaran serentak ke **TikTok LIVE + YouTube LIVE** dengan kolom **Judul Siaran** dan **Kategori** yang terpisah untuk masing-masing platform, ditambah dukungan **Custom RTMP**.
- **Rekaman Lokal & Clip LIVE (Replay Buffer):** Rekam video lokal berbarengan dengan siaran atau simpan momen clutch secara instan.
- **Filter Properti Visual:** Atur **Koreksi Warna**, **Sudut Melengkung**, **Bingkai**, **Chroma Key (Green Screen)**, dan **Background Blur** langsung dari properti sumber.

### 💬 2. Multi-Chat Terpadu & 10 Tema Komentar
- **Chat TikTok & YouTube dalam 1 Panel:** Pantau komentar, jumlah penonton, like, dan gift dari dua platform tanpa pindah jendela.
- **10 Tema Komentar Siap Pakai + Custom CSS:** Pratinjau tema langsung tampil di kartu (*Standard, Pop Comic, Tactical HUD, Cyber Cut, Emerald Wave, Sakura Petal, Arcade Pixel, Royal Aura,* dll.).
- **Tombol Link LIVE 2 Platform:** Salin atau buka tautan siaran langsung **TikTok LIVE** dan **YouTube LIVE** dalam satu klik dari ikon tautan di panel chat.
- **Pop-Out Chat Transparan:** Jendela komentar melayang yang tajam dan ramah single-monitor.

### 🎛️ 3. AirWave Deck — Pusat Overlay & Interaksi Streamer
Semua alat interaksi penonton ada di panel **AirWave Deck** dengan kolom pencarian cepat dan jendela pop-up mandiri per fitur:
- **Avatar Reaktif (PNGTuber):** 20+ karakter bawaan (**10 Anime & Kartun** seperti Naruto, Sakura, Sasuke, Kakashi, Nobita, Doraemon, Luffy, Tanjiro, Gojo, Pikachu + **10 Klasik AirWave**), plus upload gambar sendiri — bereaksi otomatis saat **Bicara, Teriak, dan Tidur** mengikuti mikrofon!
- **Auto Rank MLBB, Free Fire & PUBG (OCR Lokal):** Deteksi otomatis perubahan **Rank, Bintang, Win/Lose, dan Win Streak** langsung dari area layar game lengkap dengan **logo rank asli** dan **10 tema overlay** per game.
- **Skor Win/Lose, Win Streak & Antrean Mabar:** Overlay khusus streamer *push rank* / *open mabar* dengan 10 variasi bentuk tema.
- **Interaksi Game Langsung & Gift-to-Keystroke:** Hubungkan gift/follow penonton langsung ke aksi dalam game (**Minecraft, GTA, Roblox,** dll. — misal *Mawar → Spawn TNT/Creeper*, *Galaxy → Petir*) atau kirim tombol keyboard otomatis.
- **Music Request & Lirik LIVE:** Penonton cukup ketik `!play <judul lagu>` di chat (mendukung folder lokal, pencarian YouTube `yt-dlp` tanpa iklan, serta integrasi pemutar eksternal seperti **Auvalys / Spotify**), lengkap dengan **10 tema kartu lagu** dan overlay lirik.
- **Alert Donasi & Widget Interaktif:** Dukungan alert donasi, **Subathon Timer**, **Target Like**, **Target Pengikut**, **Top 5 Pengirim Gift**, **Top 5 Like**, **Gift Combo**, **Floating Likes**, **TTS Baca Komentar (ID/EN)**, **Counter**, dan **Timer Challenge**.

### 🎚️ 4. Mixer Audio Pro & Mirroring HP
- **Mixer Audio 6 Trek:** Kontrol terpisah Desktop Audio & Mic/Aux, kurva fader halus, VU meter 60 FPS, **Peredam Bising (Noise Suppression)**, **Kompresor**, **Auto-Ducking Mic**, sinkronisasi jeda audio, dan **Soundboard**.
- **Mirroring Android & iPhone Terbundel:** Mirror layar **Android via USB/Wi-Fi (`scrcpy`)** dan **iPhone/iPad via AirPlay (`UxPlay`)** langsung sebagai sumber video di kanvas.

### 🔔 5. Keamanan Koneksi & Auto-Updater
- **Deteksi Internet Terputus Otomatis:** Indikator `↓ Download` & `↑ Upload` berubah merah, memunculkan banner peringatan di studio, serta membunyikan **notifikasi suara peringatan** saat sinyal terputus — dan bunyi konfirmasi saat internet kembali tersambung.
- **Pembaruan Otomatis dari GitHub Releases:** Cek dan pasang versi baru langsung dari dalam aplikasi (`Pengaturan → Pembaruan`).

---

## 🖼️ Galeri Tampilan Aplikasi

| Tampilan Utama Lanskap (16:9) | Pusat Siaran — Live Ganda (TikTok + YouTube) |
| :---: | :---: |
| ![Tampilan Utama Lanskap](./image/app-landscape.png) | ![Pusat Siaran Live Ganda](./image/app-broadcast-dual.png) |

| Multi-Chat & 10 Tema Komentar | Mixer Audio Pro & 6 Trek |
| :---: | :---: |
| ![Multi-Chat & 10 Tema Komentar](./image/app-multichat.png) | ![Mixer Audio Pro](./image/app-audio-mixer.png) |

| Avatar Reaktif PNGTuber (20+ Karakter) | Auto Rank MLBB & Free Fire (OCR Otomatis) |
| :---: | :---: |
| ![Avatar Reaktif PNGTuber](./image/app-pngtuber.png) | ![Auto Rank MLBB](./image/app-auto-rank.png) |

| Interaksi Game Langsung (Gift → Aksi) | Music Request & 10 Tema Kartu |
| :---: | :---: |
| ![Interaksi Game Langsung](./image/app-game-interact.png) | ![Music Request](./image/app-music-request.png) |

---

## 📦 Unduhan & Checksum (`SHA256`) Resmi

Selalu unduh **AirWave Studio `v1.0.0`** hanya dari halaman **[GitHub Releases resmi](https://github.com/wans-studio/AirWave-Studio/releases/latest)** dan cocokkan hash `SHA-256` berikut sebelum dijalankan:

| Paket Rilis (`v1.0.0`) | Kegunaan | Ukuran | Cek VirusTotal | SHA-256 |
| :--- | :--- | :---: | :---: | :--- |
| **`AirWave-Studio-v1.0.0-Windows-x64-Setup.exe`** | *(Rekomendasi)* Installer lengkap all-in-one + shortcut & komponen terbundel | `218.08 MB` | [Cek di VirusTotal](https://www.virustotal.com/gui/file/a17eca722e04adeacada196edff7921345a3a1dde89b04a97293f4e348fc2fd6) | `a17eca722e04adeacada196edff7921345a3a1dde89b04a97293f4e348fc2fd6` |
| **`AirWave-Studio-v1.0.0-Windows-x64-Portable.zip`** | Versi ultra-ringan, ekstrak langsung jalankan tanpa instalasi | `30.51 MB` | [Cek di VirusTotal](https://www.virustotal.com/gui/file/74d954badb86743101a982d5f80dcbab0328e4498d5797067675c63bde670c04) | `74d954badb86743101a982d5f80dcbab0328e4498d5797067675c63bde670c04` |
| **`AirWave-Studio.exe`** *(di dalam paket)* | Binary utama aplikasi | `40.94 MB` | [Cek di VirusTotal](https://www.virustotal.com/gui/file/5d8848ae0f6629a54f0697caaab584db64963c462cbb05b22ba363b4590475bb) | `5d8848ae0f6629a54f0697caaab584db64963c462cbb05b22ba363b4590475bb` |
| **`SHA256SUMS.txt`** | Daftar hash resmi untuk verifikasi keaslian file | `311 B` | Tersedia di Release Assets | Cocokkan dengan 3 baris di atas |

<details>
<summary><strong>🔍 Arsip Tangkapan Layar Hasil Scan VirusTotal Rilis Sebelumnya (0 Deteksi)</strong></summary>
<br />
<p><em>Arsip pemindaian VirusTotal dari rilis perdana v1.0.0.beta (0/68 Setup, 0/64 Portable, 0/60 SHA256SUMS). Untuk v1.0.0, klik tautan <strong>Cek di VirusTotal</strong> pada tabel di atas atau unggah langsung file resmi untuk verifikasi mandiri.</em></p>
<img src="./image/virustotal-setup.png" alt="Arsip VirusTotal Setup 0/68 Clean" width="100%" />
<br /><br />
<img src="./image/virustotal-portable.png" alt="Arsip VirusTotal Portable 0/64 Clean" width="100%" />
<br /><br />
<img src="./image/virustotal-sha256.png" alt="Arsip VirusTotal SHA256SUMS 0/60 Clean" width="100%" />
</details>

> 📖 Baca panduan lengkap verifikasi hash `SHA256`, penjelasan Windows SmartScreen, dan pelaporan keamanan di **[SECURITY.md](./SECURITY.md)**.

---

## 🚀 Cara Instalasi Cepat

1. Buka halaman resmi **[GitHub Releases AirWave Studio](https://github.com/wans-studio/AirWave-Studio/releases/latest)**.
2. Pilih paket yang sesuai:
   - **Installer (`Setup.exe`):** Jalankan installer, centang komponen yang dibutuhkan (FFmpeg, Android Mirroring, iOS Mirroring), lalu klik pasang.
   - **Portable (`Portable.zip`):** Ekstrak ke folder pilihan (misalnya `D:\AirWave-Studio\`), lalu jalankan `AirWave-Studio.exe`.
3. *(Disarankan)* Cocokkan hash file yang kamu unduh dengan `SHA256SUMS.txt` menggunakan PowerShell:
   ```powershell
   Get-FileHash ".\AirWave-Studio-v1.0.0-Windows-x64-Setup.exe" -Algorithm SHA256
   ```
4. Buka **AirWave Studio**, atur sumber/overlay kamu, jalankan **Benchmark Otomatis** di **Pengaturan**, dan langsung mulai siaran!

---

## 🌐 Komunitas & Tautan Resmi

- **GitHub Releases (Unduhan Resmi):** https://github.com/wans-studio/AirWave-Studio/releases
- **Discord Komunitas (Laporan Bug, Saran & Diskusi):** https://discord.gg/hgDBqEQkfa
- **Website Resmi:** https://jiwandev.my.id
- **Dukung Developer (SociaBuzz):** https://sociabuzz.com/jiwanff/tribe
