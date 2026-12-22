<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Navgerak: navigasi samping beranimasi

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Navgerak adalah eksperimen animasi navigasi. Bilah samping bergeser masuk sementara halaman di belakangnya berputar dan mengecil, dan isinya masuk dengan animasi bertahap serta mesin ketik.

**Bentuk produk:** aplikasi Flutter satu berkas yang memperlihatkan satu teknik. Bukan produk lengkap.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Laci biasa hanya bergeser. Proyek ini mencoba memadukan transformasi dan animasi berurutan agar membuka menu terasa seperti menggeser seluruh halaman.

## Fitur

**Gerak**
- Bilah samping dengan transformasi putar dan skala pada halaman.
- Animasi berurutan dengan flutter_sequence_animation.
- Daftar yang masuk bertahap dan teks beranimasi.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | Google Fonts |
| Animasi | flutter_staggered_animations, animated_text_kit, flutter_sequence_animation |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/navgerak.git
cd navgerak
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
