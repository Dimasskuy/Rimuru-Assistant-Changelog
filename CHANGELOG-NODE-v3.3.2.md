# Rimuru Assistant v3.3.2 — Changelog

## Jadibot: nomor kamu jadi bot sendiri

- Fitur baru `.jadibot`: user terdaftar bisa menjadikan nomornya bot WhatsApp sendiri lewat pairing code.
- Sesi aktif tanpa batas waktu, maksimal **5 jadibot aktif** bersamaan (1 sesi per user).
- Atur mode per jadibot lewat `.jadibot mode <public|gconly|pconly|update|rpg|downloader> on|off`.
- Owner bisa pakai `.jadibot list`, `.jadibot kill <nomor>`, dan `.jadibot extend <nomor> <jam>`.
- `.sewa` dan `.jadibot` bisa dipakai sebelum daftar; fitur owner dan RPG admin tetap dikunci untuk jadibot.

## Wink AI: enhance foto & video

- Fitur baru `.wink` untuk meningkatkan kualitas foto/video lewat Wink AI, langsung tanpa install aplikasi tambahan.
- Default: foto pakai `quality-hd`, video pakai `super-res-video`. Pilih fitur lain lewat `.wink <fitur> [gear]`; lihat katalog di `.wink list`.
- Biaya: foto Ⓛ2, video Ⓛ5. Fitur `ai-uhd-video` dibatasi maksimal 2 detik.
- Balasan command salah sekarang lebih jelas: menyebut fitur/gear/media yang salah beserta contoh yang benar.

## Fitur yang diperbaiki

- Deteksi media balasan: foto/video yang dikirim orang lain di grup atau chat pribadi sekarang bisa diproses `.wink`, `.hd`, `.ocr`, `.removebg`, dan lainnya.
- Downloader TikTok: fallback ke SSSTik, retry SnapTik, dan URL tracking dibersihkan.
- Notifikasi premium tidak lagi loop saat baris PN dan ID kanonik terpisah.
- Label gender di UI bahasa Indonesia sekarang **Laki-laki** / **Perempuan**.

## Tampilan & bahasa

- Tombol interaktif `.menu` kembali: banner video, pilihan menu, channel, premium, dan bahasa.
- `.menu` memakai badge Ⓛ/Ⓟ, daftar perintah lebih rapat, dan `.menu rpg` dikelompokkan per topik.
- Teks Indonesia/Inggris lengkap untuk semua kategori fitur; deskripsi EN mencakup 300+ fitur.
- Statistik bot disinkronkan ke website tiap 5 menit, termasuk jumlah grup aktif nyata.

> Terimakasih sudah memakai Rimuru Assistant ❤️
