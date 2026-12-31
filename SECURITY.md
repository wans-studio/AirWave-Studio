# Kebijakan Keamanan & Verifikasi — AirWave Studio

Terima kasih sudah menggunakan **AirWave Studio — by JiwanDev**. Dokumen ini menjelaskan sumber unduhan resmi, hasil pemindaian keamanan **VirusTotal**, cara verifikasi checksum **`SHA256`**, serta prosedur pelaporan masalah keamanan.

---

## 1. Sumber Unduhan Resmi

Unduh paket **AirWave Studio** **hanya** melalui tautan resmi berikut:
- **GitHub Releases:** https://github.com/wans-studio/AirWave-Studio/releases
- **Website Resmi:** https://jiwandev.my.id
- **Discord Resmi:** https://discord.gg/hgDBqEQkfa

Jangan pernah mengunduh ulang dari tautan tidak dikenal, grup/media sosial pihak ketiga, atau *mirror* yang tidak disertai verifikasi checksum resmi.

---

## 2. Checksum Resmi (`SHA256`) & Hasil VirusTotal — `v1.0.0.beta`

Seluruh paket rilis **`v1.0.0.beta`** telah dipindai melalui **VirusTotal** dengan hasil **0 deteksi** sebelum dipublikasikan:

| Nama File | Ukuran | VirusTotal | SHA-256 |
| :--- | :---: | :---: | :--- |
| **`AirWave-Studio-v1.0.0.beta-Windows-x64-Setup.exe`** | `217.94 MB` | [**`0 / 68` Bersih**](https://www.virustotal.com/gui/file/6d7cab7686046a4786aa627468e8deef5eba440db5da61cf9556d5294ff1d3f9) | `6d7cab7686046a4786aa627468e8deef5eba440db5da61cf9556d5294ff1d3f9` |
| **`AirWave-Studio-v1.0.0.beta-Windows-x64-Portable.zip`** | `30.37 MB` | [**`0 / 64` Bersih**](https://www.virustotal.com/gui/file/cbe03b70e160809e465259c4e9337bf99a136a64ed26e1ee6cf31a85228a2a6c) | `cbe03b70e160809e465259c4e9337bf99a136a64ed26e1ee6cf31a85228a2a6c` |
| **`SHA256SUMS.txt`** | `321 B` | [**`0 / 60` Bersih**](https://www.virustotal.com/gui/file/28b88d6948a8703c03023bf3069df5fac8b43e8847ec404cf0f9771c9ed33969) | `28b88d6948a8703c03023bf3069df5fac8b43e8847ec404cf0f9771c9ed33969` |
| **`AirWave-Studio.exe`** *(isi paket)* | `40.66 MB` | Verifikasi via `SHA256SUMS.txt` | `114f94634d25c60bc607c2aec6a205ceca0a2f89216a142b0a64838125b2ac2f` |

### Bukti Tangkapan Layar VirusTotal

<details>
<summary>Lihat bukti scan VirusTotal untuk Setup.exe (0/68), Portable.zip (0/64), dan SHA256SUMS.txt (0/60)</summary>

#### `AirWave-Studio-v1.0.0.beta-Windows-x64-Setup.exe` (`0 / 68`)
![VirusTotal Setup](./image/virustotal-setup.png)

#### `AirWave-Studio-v1.0.0.beta-Windows-x64-Portable.zip` (`0 / 64`)
![VirusTotal Portable](./image/virustotal-portable.png)

#### `SHA256SUMS.txt` (`0 / 60`)
![VirusTotal SHA256SUMS](./image/virustotal-sha256.png)

</details>

---

## 3. Cara Verifikasi Checksum (`SHA256`) di Windows

Setelah mengunduh paket rilis beserta `SHA256SUMS.txt`, buka **PowerShell** di folder tempat file disimpan lalu jalankan salah satu perintah berikut:

```powershell
# Untuk paket Setup Installer:
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AirWave-Studio-v1.0.0.beta-Windows-x64-Setup.exe"

# Untuk paket Portable ZIP:
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AirWave-Studio-v1.0.0.beta-Windows-x64-Portable.zip"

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
  4. Gunakan paket **`Portable.zip`** (`30.37 MB`) jika ingin menjalankan tanpa installer.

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

Sertakan versi aplikasi (misalnya `v1.0.0.beta`), versi Windows, langkah reproduksi, dan tangkapan layar yang sudah disensor dari informasi pribadi.
