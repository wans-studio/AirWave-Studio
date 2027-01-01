# Kebijakan Keamanan & Verifikasi — AirWave Studio

Terima kasih sudah menggunakan **AirWave Studio — by JiwanDev**. Dokumen ini menjelaskan sumber unduhan resmi, checksum **`SHA256`** rilis **`v1.0.0`**, cara verifikasi keaslian file di Windows, serta prosedur pelaporan masalah keamanan.

---

## 1. Sumber Unduhan Resmi

Unduh paket **AirWave Studio** **hanya** melalui tautan resmi berikut:
- **GitHub Releases:** https://github.com/wans-studio/AirWave-Studio/releases
- **Website Resmi:** https://jiwandev.my.id
- **Discord Resmi:** https://discord.gg/hgDBqEQkfa

Jangan pernah mengunduh ulang dari tautan tidak dikenal, grup/media sosial pihak ketiga, atau *mirror* yang tidak disertai verifikasi checksum resmi.

---

## 2. Checksum Resmi (`SHA256`) — `v1.0.0`

| Nama File | Ukuran | VirusTotal | SHA-256 |
| :--- | :---: | :---: | :--- |
| **`AirWave-Studio-v1.0.0-Windows-x64-Setup.exe`** | `218.08 MB` | [Cek di VirusTotal](https://www.virustotal.com/gui/file/a17eca722e04adeacada196edff7921345a3a1dde89b04a97293f4e348fc2fd6) | `a17eca722e04adeacada196edff7921345a3a1dde89b04a97293f4e348fc2fd6` |
| **`AirWave-Studio-v1.0.0-Windows-x64-Portable.zip`** | `30.51 MB` | [Cek di VirusTotal](https://www.virustotal.com/gui/file/74d954badb86743101a982d5f80dcbab0328e4498d5797067675c63bde670c04) | `74d954badb86743101a982d5f80dcbab0328e4498d5797067675c63bde670c04` |
| **`AirWave-Studio.exe`** *(isi paket)* | `40.94 MB` | [Cek di VirusTotal](https://www.virustotal.com/gui/file/5d8848ae0f6629a54f0697caaab584db64963c462cbb05b22ba363b4590475bb) | `5d8848ae0f6629a54f0697caaab584db64963c462cbb05b22ba363b4590475bb` |
| **`SHA256SUMS.txt`** | `311 B` | Tersedia di Release Assets | Cocokkan dengan 3 entri di atas |

<details>
<summary>Arsip tangkapan layar scan VirusTotal rilis sebelumnya (v1.0.0.beta: 0/68, 0/64, 0/60)</summary>

#### Setup Installer (`0 / 68`)
![VirusTotal Setup](./image/virustotal-setup.png)

#### Portable ZIP (`0 / 64`)
![VirusTotal Portable](./image/virustotal-portable.png)

#### SHA256SUMS.txt (`0 / 60`)
![VirusTotal SHA256SUMS](./image/virustotal-sha256.png)

</details>

---

## 3. Cara Verifikasi Checksum (`SHA256`) di Windows

Setelah mengunduh paket rilis beserta `SHA256SUMS.txt`, buka **PowerShell** di folder tempat file disimpan lalu jalankan salah satu perintah berikut:

```powershell
# Untuk paket Setup Installer:
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AirWave-Studio-v1.0.0-Windows-x64-Setup.exe"

# Untuk paket Portable ZIP:
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AirWave-Studio-v1.0.0-Windows-x64-Portable.zip"

# Untuk binary utama setelah diekstrak/dipasang:
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AirWave-Studio.exe"
```

Cocokkan nilai `Hash` yang tampil (tidak sensitif huruf besar/kecil) dengan baris yang sesuai pada **`SHA256SUMS.txt`** atau tabel di atas.  
Jika **berbeda**, **hentikan pemasangan, hapus file tersebut, dan jangan dijalankan**.

---

## 4. Pembaruan Otomatis & Verifikasi Komponen

- Fitur **Pembaruan Aplikasi** di menu **Pengaturan → Pembaruan** hanya mengambil rilis resmi dari repositori `https://github.com/wans-studio/AirWave-Studio/releases`.
- Komponen tambahan yang diunduh/diperbarui melalui menu **Komponen** (seperti FFmpeg, `scrcpy/ADB`, dan `UxPlay`) diverifikasi integritas **SHA-256** sebelum dipasang.

---

## 5. Penjelasan Windows SmartScreen & False Positive Antivirus

- **AirWave Studio** adalah perangkat lunak independen gratis yang **belum menggunakan sertifikat *Code Signing* komersial berbayar**. Oleh karena itu, Windows SmartScreen dapat menampilkan peringatan *"Windows protected your PC"* pada rilis baru hingga reputasi file terbentuk.
- Paket **Setup Installer** menyertakan alat pendukung resmi (seperti `ffmpeg.exe`, `scrcpy.exe`, `adb.exe`, dan `uxplay`) untuk memudahkan instalasi offline; sebagian mesin antivirus terkadang memberi peringatan heuristik (*false positive*) terhadap installer tidak bertanda tangan.
- Jika ragu:
  1. Pastikan file berasal dari **[GitHub Releases resmi](https://github.com/wans-studio/AirWave-Studio/releases)**.
  2. Verifikasi **SHA-256** dengan **`SHA256SUMS.txt`**.
  3. Periksa ulang hash file secara mandiri di **VirusTotal**.
  4. Gunakan paket **`Portable.zip`** (`30.51 MB`) jika ingin menjalankan tanpa installer.

---

## 6. Perlindungan Privasi & Data Sensitif Pengguna

- Profil, tata letak adegan, dan pengaturan disimpan secara lokal di folder `.userdata` milik **AirWave Studio** (terisolasi dari proyek atau aplikasi lain).
- **Jangan pernah membagikan** `Stream Key` (TikTok/YouTube/RTMP), cookie login, token sesi, QR login, file backup profil, atau log mentah saat mengirim laporan bug atau screenshot ke publik.

---

## 7. Melaporkan Kerentanan Keamanan atau Bug

Jika kamu menemukan celah keamanan, file distribusi yang mencurigakan, atau bug kritis:
- **Laporan Privat GitHub:** Gunakan menu **Security → Advisories → Report a vulnerability** di repositori `wans-studio/AirWave-Studio` (jika aktif).
- **Discord Resmi:** https://discord.gg/hgDBqEQkfa *(hubungi langsung **JiwanDev** untuk laporan keamanan sensitif — hindari memublikasikan detail eksploitasi di kanal umum)*.
- **GitHub Issues (Bug non-sensitif):** https://github.com/wans-studio/AirWave-Studio/issues

Sertakan versi aplikasi (misalnya `v1.0.0`), versi Windows, langkah reproduksi, dan tangkapan layar yang sudah disensor dari informasi pribadi.
