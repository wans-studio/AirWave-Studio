# AirWave Studio — by JiwanDev

<p align="center">
  <img src="./images/airwave-logo.jpg" alt="Logo AirWave Studio" width="180" />
</p>

<p align="center">
  <strong>Lightweight Desktop Studio for TikTok &amp; YouTube LIVE Multistreaming</strong><br />
  <sub>Native Windows 10/11 (x64) · Built with Rust · Low RAM · Dual Canvas · Auto-Preset GPU</sub>
</p>

<p align="center">
  <a href="https://github.com/wans-studio/AirWave-Studio/releases"><strong>Releases</strong></a> ·
  <a href="./SECURITY.md"><strong>Keamanan &amp; SHA256</strong></a> ·
  <a href="https://jiwandev.my.id"><strong>Website jiwandev.my.id</strong></a> ·
  <a href="https://discord.gg/hgDBqEQkfa"><strong>Discord JiwanDev</strong></a> ·
  <a href="https://sociabuzz.com/jiwanff/tribe"><strong>Support</strong></a>
</p>

---

> [!IMPORTANT]
> **🚧 Status: Dalam Tahap Pengembangan (`v1.7.0` — Coming Soon)**  
> **AirWave Studio** saat ini masih dalam **tahap pengerjaan intensif: desain antarmuka (tema biru baru), pembaruan arsitektur, dan penambahan fitur** termasuk **Double Streaming / Multistream (TikTok + YouTube)**.  
> Paket installer & portable perdana di repo ini akan segera diunggah di halaman **[Releases](https://github.com/wans-studio/AirWave-Studio/releases)** setelah seluruh pengujian selesai.

> [!CAUTION]
> **AirWave Studio** adalah proyek independen (*unofficial client*) yang disediakan apa adanya (*"as is"*). Tidak berafiliasi dengan TikTok, ByteDance Ltd., maupun YouTube / Google LLC. Segala risiko penggunaan ditanggung oleh pengguna.

---

## ✨ Tentang AirWave Studio

**AirWave Studio — by JiwanDev** adalah aplikasi desktop Windows 10/11 (x64) ringan untuk **live streaming** dan **rekaman lokal (recording)** yang dibangun dengan **Rust**, dirancang agar tetap enteng di RAM dan ramah untuk PC spek menengah ke bawah maupun PC gaming.

*Dibangun dengan antarmuka, logo, dan pengalaman baru yang dirancang ulang agar lebih modern dan nyaman dipakai — tetap menjaga kompatibilitas data sehingga login, scene, dan engine lama (`.userdata` & `.runtime`) bisa langsung dipakai kembali saat rilis perdana tersedia.*

---

## 🗺️ Roadmap & Status Fitur

### ✅ Fondasi Fitur yang Sudah Tersedia
- **Native Rust UI** ringan & responsif untuk Windows 10/11 (x64).
- **Dual Canvas (Landscape 16:9 + Portrait 9:16)** dalam 1 scene aktif *(ketersediaan dual output TikTok bergantung pada dukungan server akun)*.
- **Auto-Preset Encoder GPU (Dual GPU Safe):** otomatis menyesuaikan generasi GPU NVIDIA (NVENC), AMD (AMF), dan Intel (QSV).
- **Recording Terpisah dari Streaming** (encoder, resolusi, FPS, dan bitrate khusus rekaman & Replay Buffer).
- **Live Feed In-Panel:** switch cepat Penonton (`👁`), Like (`👍`), dan Gift/Koin (`🪙`) tanpa pop-up menutupi preview, indikator durasi `LIVE HH:MM:SS`, **Ringkasan Sesi LIVE**, **TTS lokal**, dan pop-out transparan dengan teks tetap tajam.
- **Audio Mixer Pro:** kurva fader kubik, VU meter 60 FPS, auto-ducking khusus mic, auto-detect HDMI Audio, App Audio auto-rebind, dan Soundboard.
- **Source & Filter Lengkap:** Display/Window/Game Capture, Webcam, Media Source, Image, Scrolling Text, Browser Source, Background Blur, Chroma Key, Import OBS/Streamlabs, serta **Mirroring Android (`scrcpy` USB/Wi-Fi)**.

### 🚧 Sedang Dikerjakan di `v1.7.0`
- [ ] **Identitas & Logo Original `AirWave Studio`** (`.exe`, installer, taskbar, title bar, shortcut, splash screen).
- [ ] **Tema Biru & UI Shell Baru** (header, dock, tombol & card `Controls`, status bar, dan installer — **Live Feed tetap nyaman seperti sebelumnya**).
- [ ] **Double Streaming / Multistream (TikTok + YouTube)** lewat output RTMP/RTMPS kedua menggunakan Stream Key YouTube.
- [ ] **Notifikasi Suara & Popup Verifikasi Puzzle TikTok** (ramah single-monitor; murni notifikasi tanpa bypass/auto-solve).
- [ ] **Peningkatan Moderasi Komentar Live Feed** (penanda `(Lokal)` yang jelas + riset endpoint moderasi server).
- [ ] **Investigasi lanjutan** kualitas `720p` vs `1080p`, pelepasan capture Mic di mixer, dan riset/PoC Multi-Guest (LinkMic/RTC).

---

## 📦 Unduhan & Checksum (`SHA256`)

> Rilis perdana **`AirWave Studio`** di repo ini **belum tersedia (masih tahap build & pengujian)**. Tabel di bawah akan diisi segera setelah rilis dipublikasikan.

| Paket Rilis | Cocok Untuk | Ukuran | VirusTotal | SHA256 |
| :--- | :--- | :---: | :---: | :--- |
| **`AirWave-Studio-v1.7.0-Portable.zip`** | *(Rekomendasi)* Ekstrak & langsung jalankan | `—` | `—` | `Segera hadir` |
| **`AirWave-Studio-v1.7.0-Setup.exe`** | Instalasi normal + shortcut Desktop & Start Menu | `—` | `—` | `Segera hadir` |
| **`AirWave-Studio.exe`** *(isi paket)* | Binary utama | `—` | `—` | `Segera hadir` |
| **`SHA256SUMS.txt`** | Cek keaslian file sebelum dijalankan | `—` | `—` | `Segera hadir` |

---

## 🛡️ Keamanan & Verifikasi File

- Unduh **hanya** dari halaman resmi **[GitHub Releases AirWave Studio](https://github.com/wans-studio/AirWave-Studio/releases)**.
- Selalu cocokkan hash file dengan **`SHA256SUMS.txt`** sebelum dijalankan.
- Baca panduan lengkap di **[SECURITY.md](./SECURITY.md)**.

---

## 🌐 Komunitas & Tautan Resmi

- **GitHub Releases:** https://github.com/wans-studio/AirWave-Studio/releases
- **Discord (Laporan Bug, Saran & Diskusi):** https://discord.gg/hgDBqEQkfa
- **Website:** https://jiwandev.my.id
- **Support Kreator (SociaBuzz):** https://sociabuzz.com/jiwanff/tribe
