# Rimuru Assistant v3.3.2 — Changelog

## Jadibot: nomor kamu jadi bot sendiri

- Fitur baru `.jadibot`: user terdaftar sekarang bisa menjadikan nomor WhatsApp-nya bot sendiri.
- Sesi aktif tanpa batas waktu, maksimal **5 jadibot aktif** bersamaan (1 sesi per user).
- Atur mode per jadibot lewat `.jadibot mode <public|gconly|pconly|update|rpg|downloader> on|off`.
- Owner bisa pakai `.jadibot list`, `.jadibot kill <nomor>`, dan `.jadibot extend <nomor> <jam>`.
- `.sewa` dan `.jadibot` bisa dipakai sebelum daftar; fitur owner dan admin RPG tetap dikunci untuk jadibot.

## Wink AI: enhance foto & video

- Fitur baru `.wink` untuk meningkatkan kualitas foto/video lewat Wink AI.
- Default: foto pakai `quality-hd`, video pakai `super-res-video`. Pilih fitur lain lewat `.wink <fitur> [gear]`; lihat katalog di `.wink list`.
- Biaya: foto Ⓛ2, video Ⓛ5. Fitur `ai-uhd-video` maksimal 2 detik.
- Pesan kesalahan sekarang lebih jelas beserta contoh command yang benar.

## Fitur yang diperbaiki

- Foto/video yang dikirim orang lain di grup atau chat pribadi sekarang bisa diproses `.wink`, `.hd`, `.ocr`, `.removebg`, dan lainnya.
- Downloader TikTok lebih stabil untuk link dengan pelacak.
- Notifikasi premium tidak lagi berulang saat data premium terpisah.
- Label gender di UI bahasa Indonesia sekarang **Laki-laki** / **Perempuan**.

## Tampilan & bahasa

- Tombol interaktif `.menu` kembali: banner video, pilihan menu, channel, premium, dan bahasa.
- `.menu` memakai badge Ⓛ/Ⓟ, daftar perintah lebih rapat, dan `.menu rpg` dikelompokkan per topik.
- Teks Indonesia/Inggris lengkap untuk semua kategori fitur.

> Terimakasih sudah memakai Rimuru Assistant ❤️
