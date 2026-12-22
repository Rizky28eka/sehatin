<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Sehatin: aplikasi janji temu dan chat rumah sakit

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Sehatin adalah aplikasi pasien rumah sakit. Setelah splash, masuk, atau daftar, pasien melihat dokter dan terapis di beranda, membuat janji temu, memeriksa jadwal, mengobrol dengan petugas, dan mengubah pengaturan.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan dokter contoh, bukan layanan medis.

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

Aplikasi kesehatan butuh layar yang tenang dan mudah dibaca bagi orang yang mungkin sedang sakit. Proyek ini melatih alur janji temu, daftar pesan, dan layar chat dengan gelembung chat khusus.

## Fitur

**Akses**
- Splash, masuk, dan daftar.

**Layanan**
- Beranda dengan dokter dan terapis.
- Layar janji temu dan jadwal.
- Daftar pesan dan chat dengan gelembung khusus.
- Pengaturan.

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
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.3 <4.0.0`) |
| Antarmuka | intl, Google Fonts, responsive_sizer |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.3 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/sehatin.git
cd sehatin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
