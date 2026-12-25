# Rimuru Assistant v3.2.8 — Changelog

Perbaikan unduhan YouTube dan perapian teks & sistem bot.

## YouTube — unduhan jalan lagi

- `.ytmp4`, `.ytmp3`, dan `.play` (audio YouTube) kini memakai **sumber unduhan baru** yang menyajikan file langsung dari servernya, jadi pesan *"Sumbernya sedang tidak bisa diakses"* tidak muncul lagi.
- Video diunduh sebagai **MP4 360p**; audio dikonversi ke **MP3 128k** dengan ffmpeg. Kartu detail menampilkan kualitas yang benar-benar dikirim.
- Sumber lama tetap jadi cadangan dengan batas waktu pendek (12 detik), sehingga saat sumber utama gagal bot tidak menggantung lama.
- Catatan: sumber gratis yang dipakai saat ini hanya menyediakan 360p. Kualitas 480/720/1080 menyusul terpisah.

## Teks & sistem dirapikan

- `.cooldown` kini ringkas: hanya aksi yang masih cooldown yang ditampilkan, sisanya *"Semua aksi siap dipakai ✅"*.
- `.cekrole` tanpa baris dobel; `.cekpoin` dapat petunjuk tukar poin; `.misi7` memakai kalimat lebih natural plus legenda ikon ✅ 🎁 ⏳ 🔒.
- `.pasar` judulnya dibetulkan menjadi **Pasar Tempest** (sebelumnya salah jadi Toko Ikan).
- Istilah Inggris diterjemahkan ke Indonesia: **Toko Pet**, **Adu Pet**, **Beri Makan**, **Pilih Kelas**, **Hasil Berburu Monster**, **Kuis**, **Kasino**, **Werewolf**, dan label `.cooldown` lainnya.
- Alias baru: `.shop`/`.toko`, `.buy`/`.beli`, `.sell`/`.jual` — nama perintah gaya Go ikut jalan.
- Command `.berburu` berdiri sendiri (sebelumnya nyasar jadi alias adventure): 12 hewan buruan, cooldown 1 jam, bonus busur +25%.

> Terimakasih sudah memakai Rimuru Assistant ❤️
