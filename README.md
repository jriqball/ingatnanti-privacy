# IngatNanti 🗄️⏰

> **Save Anything. Remember What Matters.**  
> *A calm, private, offline-first personal document vault and smart reminder app for Android.*

[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20(API%2026--36)-green.svg)](https://developer.android.com)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Offline%20%7C%20Zero%20Cloud-blue.svg)](PRIVACY_POLICY.md)
[![Security](https://img.shields.io/badge/Security-AES--256--GCM%20Encrypted%20Backup-orange.svg)](PRIVACY_POLICY.md)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](#license)

---

## 📖 Overview

**IngatNanti** adalah aplikasi asisten pengingat dokumen pribadi yang dirancang dengan filosofi **"Calm Local Vault"**. 

Sering lupa tanggal jatuh tempo pajak kendaraan, batas masa berlaku SIM/KTP, jadwal perpanjangan polis asuransi, atau tenggat pembayaran tagihan penting? Cukup ambil foto dokumen Anda, dan IngatNanti akan memindai teks di dalam foto secara offline serta mengubahnya menjadi pengingat jadwal yang tepat waktu.

Aplikasi ini tidak memiliki koneksi internet, tidak menggunakan analitik pelacak, dan tidak pernah mengunggah dokumen Anda ke cloud pihak ketiga. **Data Anda adalah milik Anda sepenuhnya.**

---

## ✨ Key Features

- **🔒 100% Offline & Privasi Total**  
  Seluruh database dokumen dan jadwal disimpan secara lokal di internal sandbox perangkat pengguna menggunakan database SQLite terisolasi. Tidak ada izin akses internet (`android.permission.INTERNET` sama sekali tidak digunakan).

- **⚡ On-Device Smart OCR (Text Recognition)**  
  Ekstraksi teks otomatis berkecepatan tinggi bertenaga Google ML Kit yang bekerja sepenuhnya langsung di perangkat (offline) tanpa mengirim gambar ke server eksternal.

- **🤝 Human-in-the-Loop Review**  
  Aplikasi tidak pernah membuat reminder sepihak tanpa konfirmasi pengguna. Setiap hasil pembacaan OCR disajikan sebagai draft saran untuk ditinjau, disesuaikan, dan dikonfirmasi sebelum disimpan.

- **⏰ Smart & Exact Reminders**  
  Pengingat terjadwal deterministik (Hari H, H-1, H-3, H-7) yang terintegrasi langsung dengan Android `AlarmManager` untuk memastikan alarm tetap berbunyi tepat waktu bahkan saat perangkat dalam mode hemat daya / Doze.

- **🛡️ Encrypted Local Backup & Restore**  
  Fitur cadangan lokal mandiri terenkripsi berstandar **AES-256-GCM** dengan derivasi kunci PBKDF2 (100.000 iterasi) menggunakan kata sandi pribadi Anda.

- **🎨 Calm Local Vault Design**  
  Antarmuka modern, bersih, intuitif, ramah mata, bebas iklan yang mengganggu, serta mendukung tema Terang (Light) dan Gelap (Dark).

---

## 🔒 Privacy & Data Safety

Privasi pengguna adalah fondasi utama dari aplikasi IngatNanti.

| Aspek | Kebijakan Aplikasi |
| :--- | :--- |
| **Penyimpanan Cloud** | **Nol (Zero Cloud).** Tidak ada server backend atau pengunggahan data. |
| **Izin Internet** | **Tidak ada.** Tidak dideklarasikan dalam `AndroidManifest.xml`. |
| **Pelacak / Iklan** | **Nol.** Bebas iklan dan tanpa SDK telemetri pihak ketiga. |
| **Akses Kamera & Foto** | Hanya digunakan saat pengguna secara aktif mengambil gambar atau memilih foto dari galeri. |
| **Penghapusan Data** | Pengguna dapat menghapus dokumen apa pun atau melakukan penghapusan data total kapan saja. |

📄 Baca selengkapnya di dokumen resmi: **[Privacy Policy](PRIVACY_POLICY.md)**

---

## 📱 Application Details

- **Application ID:** `com.iqbal.ingatnanti`
- **Target OS:** Android 8.0 (API 26) hingga Android 16 (API 36)
- **Kategori:** Productivity / Tools
- **Bahasa:** Indonesia & English

---

## 📄 License & Copyright

Copyright © 2026 **Iqbal (jriqball)**. All rights reserved.  
Dokumen Privacy Policy dan informasi rilis aplikasi dapat diakses secara publik pada repositori ini.
