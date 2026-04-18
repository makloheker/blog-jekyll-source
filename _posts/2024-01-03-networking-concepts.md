---
layout: post
title: "Basic Networking Concepts"
date: 2024-01-03
categories: networking
excerpt: "How data moves across the wire: IP, TCP/UDP and the OSI Model."
image: "./assets/img/gambar3.jpg"
---

## Bagaimana Komputer Berbicara

Jaringan adalah praktik pengangkutan dan pertukaran data antar node melalui media bersama dalam suatu sistem informasi.

### Alamat IP

Setiap perangkat di jaringan memerlukan pengenal unik, yang dikenal sebagai alamat IP.

- **IPv4:** alamat 32-bit (misalnya, 192.168.1.1).
- **IPv6:** alamat 128-bit, dikembangkan untuk menggantikan IPv4 ketika alamat habis.

### TCP vs UDP

Data dikirim dalam bentuk paket. Ada dua cara utama untuk mengirimkannya:

1. **TCP (Transmission Control Protocol):** Berorientasi koneksi. Menjamin pengiriman. Bayangkan seperti surat resmi; Anda mendapatkan tanda terima bahwa surat telah sampai. Digunakan untuk penelusuran web (HTTP), email.
2. **UDP (User Datagram Protocol):** Tanpa koneksi. Mengirim data tanpa memeriksa apakah data telah sampai. Lebih cepat tetapi kurang andal. Digunakan untuk Streaming, Game, VoIP.

### Model OSI

Model Interkoneksi Sistem Terbuka (OSI) menjelaskan tujuh lapisan yang digunakan sistem komputer untuk berkomunikasi melalui jaringan. Model ini mencakup tujuh lapisan, mulai dari lapisan Fisik (kabel) hingga lapisan Aplikasi (peramban web).
