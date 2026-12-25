# Kebijakan Keamanan & Verifikasi — AirWave Studio

Terima kasih sudah menggunakan **AirWave Studio — by JiwanDev**. Halaman ini menjelaskan cara memastikan file yang kamu unduh benar-benar asli dan aman.

---

## 1. Sumber Unduhan Resmi

Unduh paket **AirWave Studio** **hanya** dari tautan resmi berikut:
- **GitHub Releases:** https://github.com/wans-studio/AirWave-Studio/releases
- **Website Resmi:** https://jiwandev.my.id
- **Discord Resmi:** https://discord.gg/hgDBqEQkfa

Jangan mengunduh ulang dari link tidak dikenal, media sosial pihak ketiga, atau mirror tanpa verifikasi checksum.

---

## 2. Cara Verifikasi Checksum (`SHA256`)

Setelah mengunduh paket rilis beserta `SHA256SUMS.txt`, buka **PowerShell** di folder tempat file disimpan lalu jalankan:

```powershell
Get-FileHash ".\AirWave-Studio-v1.7.0-Portable.zip" -Algorithm SHA256
```

Cocokkan nilai `Hash` yang muncul dengan baris yang sama di file **`SHA256SUMS.txt`**.  
Jika **tidak sama**, **hapus file tersebut dan jangan dijalankan**.

---

## 3. Kenapa Bisa Muncul Peringatan Windows SmartScreen / False Positive Antivirus?

- **AirWave Studio** adalah aplikasi independen gratis yang **belum menggunakan sertifikat *Code Signing* berbayar**.
- Paket installer mengekstrak file executable & alat pendukung resmi (seperti `adb.exe` dan `scrcpy.exe`), yang sering memicu deteksi heuristik / *Machine Learning false positive* pada beberapa antivirus.
- Jika ragu, gunakan paket **`Portable.zip`**, pastikan berasal dari **GitHub Releases resmi**, dan selalu cocokkan hash **`SHA256SUMS.txt`**.

---

## 4. Melaporkan Masalah Keamanan atau Bug

Jika kamu menemukan celah keamanan, file mencurigakan, atau bug penting:
- **Discord Resmi:** https://discord.gg/hgDBqEQkfa *(hubungi langsung **JiwanDev** untuk laporan sensitif)*
- **GitHub Issues:** https://github.com/wans-studio/AirWave-Studio/issues

Jangan pernah membagikan **cookie, token sesi, Stream Key YouTube, atau file login pribadi** saat mengirim laporan bug atau screenshot.
