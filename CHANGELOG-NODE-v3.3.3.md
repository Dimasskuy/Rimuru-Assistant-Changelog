# Rimuru Assistant v3.3.3 — Changelog

## Stiker audio `.sa` kembali tampil

- `.sa` sekarang mengirim stiker audio lewat jalur native Baileys (`sendMessage` dengan `sticker` + `sound`), bukan rakitan `relayMessage` manual lagi.
- Duplikasi field `audioStickerMessage` di wire dihapus karena Baileys 7.3.0 sudah meng-encode-nya secara native.
- Audio Ogg lebih dari 30 detik dipotong ulang supaya lolos batas pengiriman stiker audio.

## Perbaikan

- `.ping`: metrik CPU dibaca dari cgroup container dan dipisahkan dari pemakaian bot.
- Jadibot: pairing code baru diminta setelah socket siap, dan grup yang juga berisi bot utama diabaikan jadibot.
- Downloader YouTube: unduhan file dari youtubeultra di-retry sampai 4x saat kena 422 sementara.
- `.menu`: tombol saluran update dihapus; tautan salurannya tetap ada di teks menu.

> Terimakasih sudah memakai Rimuru Assistant ❤️
