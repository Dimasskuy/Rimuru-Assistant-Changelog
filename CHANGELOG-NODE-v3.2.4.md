# Rimuru Assistant — Changelog Migrasi ke Node.js (v3.2.4)

Dokumentasi lengkap pembaruan selama migrasi dan penyempurnaan **Rimuru Assistant** dari Go ke **Node.js (Baileys)** — mencakup port penuh sistem RPG Tempest, kartu profil dan inventory SVG murni, animasi teks edit, pembayaran sewa/premium otomatis via QRIS, pembersihan kode, serta hasil audit teknis.

---

## Ringkasan Cepat

- **Runtime**: Node.js ≥22.5 (ESM, `node:sqlite`, Baileys)
- **Arsitektur Kartu**: SVG murni → PNG (`ffmpeg` / `librsvg`) — tanpa `@napi-rs/canvas`, ringan untuk RAM VPS
- **RPG Tempest**: 6 modul perintah, katalog lengkap, database SQLite 8 tabel, sistem pasangan terpisah dari `.profile`
- **Kualitas Kode**: 2.685 komentar kode dibersihkan, audit optimasi `@ponytail`, 0 bentrok trigger lintas 87 file fitur (468 trigger unik)
- **Arsip Rilis Terbaru**: `rimuru-node-source-final-v24.zip`

---

## 1. Porting Penuh RPG Tempest ke Node.js

Seluruh logika inti RPG dari sumber Go telah dipindahkan ke `src/features/rpg/` dan `src/db/rpg.js`:

- **Database SQLite (`src/db/rpg.js`)**: 8 tabel idempoten (`rpg_players`, `rpg_inventory`, `rpg_guilds`, `rpg_guild_members`, `rpg_claims`, `rpg_redeem_codes`, `rpg_cooldowns`, `rpg_pets`) lengkap dengan 21 helper CRUD, transaksi saldo, dan integrasi ke `src/db/index.js`.
- **Utilitas Inti (`src/features/rpg/_core.js`)**: `smallCaps`, `formatCoin`, `formatDur`, `formatCooldownLeft`, `xpForLevel`, `findLevel`, `canLevelUp`, `rankForLevel`, `applyXp`, `checkRegistered`, `checkNotJailed`, `sleep`, dan engine animasi **`runRpgSequence`**.
- **Katalog RPG (`src/features/rpg/_catalog.js`)**: 106 item, 5 kategori toko, 8 resep crafting, 21 item konsumsi, 17 pekerjaan, jalur 7 hari, 12 pet, crate, dan hadiah harian.
- **6 Modul Command RPG**:
  - `core.js`: `.daftarrpg`, `.profilerpg`, `.toprpg`, `.tutorialrpg`, `.daily`, `.weekly`, `.monthly`, `.claim`, `.redeem`, `.addredeem`, `.addrpgbal`.
  - `economy.js`: `.dompet`, `.bank`, `.deposit`, `.tarik`, `.tf`, `.shoprpg`, `.buyrpg`, `.sellrpg`, `.inv`, `.craft`, `.use`, `.opencrate`, `.coinflip`, `.slotrpg`.
  - `gameplay.js`: `.adventure`, `.workrpg`, `.mining`, `.nebang`, `.mancing`, `.crime`, `.jail`, `.bebas`, `.duel`, `.pet`, `.liga`, `.jalur`.
  - `guild.js`: `.guild`, `.createguild`, `.joinguild`, `.leaveguild`, `.guildkick`, `.guildwar`.
  - `extras.js`: `.misi`, `.exchange`, `.listjob`, `.pilihjob`, `.listcrate`.
  - `social.js`: `.rpginfo`, `.setjobtitle`, `.setlokasirpg`, `.addrpgitem`, `.setlevelrpg`, `.resetrpg`, serta fitur pasangan RPG (`.tembak`, `.terima`, `.tolak`, `.putus`).
- **Leaderboard (`src/services/cards/toprpg.js`)**: kartu peringkat landscape `1200×675` berbasis SVG murni.
- **Metadata Menu (`src/features/general/menu.js`)**: deskripsi kategori RPG dirapikan.

---

## 2. Pembaruan Kartu `.profilerpg` (Gaya Asli Go v2)

File: `src/services/cards/rpg-profile-go.js`

- Tetap mempertahankan tampilan tenang matte dark slate seperti versi Go favorit, ditingkatkan menjadi kartu rounded `#131F27` di atas kanvas `#0C141A`.
- **Aksen & Badge Tier**: garis aksen tipis di bagian atas serta pill tier dengan lebar dinamis (`Free`, `Premium`, `Owner`) dan verified badge emas/biru di samping nama untuk `Premium` & `Owner`.
- **Maskot Rimuru Slime**: dibuat ulang dengan gradasi tubuh, radial glow, kilap ganda, bayangan pijakan dua lapis, mata berkilau, dan blush tipis.
- **Tata Letak Informasi**: label `Prestasi` dalam pill rapi, progress bar EXP dengan persentase (`0%`–`100%`), bar Health & Stamina, panel `DOMPET` (`Koin Tempest`, `Diamond`, `Kristal Sihir`, `Permata Jura`), serta footer 3 kolom (`Limit RPG`, `Guild`, `Pasangan`).
- **Caption Teks Baru**: diperbarui ke gaya `smallCaps` + bullet `- ` dengan info nyata (`Job`, `Lokasi`, `Guild`, `Pasangan`, `Tas`, `Total Aset`, bar EXP `▓`/`░`, dan status penjara).
- Kartu klasik `.profile` (`src/services/cards/rpg-profile.js`) tetap utuh dan terpisah dari `.profilerpg`.

---

## 3. Pemisahan Data Pasangan `.profile` vs `.profilerpg` & Command Baru

- `.profile` (`src/features/general/profile.js`) **hanya** membaca `user?.partner` dari tabel `users`.
- `.profilerpg` (`src/features/rpg/core.js`) **hanya** membaca `rpg_players.state.pasangan` (tidak pernah fallback ke `users.partner`).
- Ditambahkan `pasangan: ''` di `DEFAULT_STATE` pada `src/db/rpg.js`, serta penyesuaian pembacaan `titlein` & `location` dari `player?.state`.
- **Command pasangan khusus RPG** (`src/features/rpg/social.js`):
  - `.tembak @user` (alias: `nyatakan`, `lamar`) — kirim lamaran RPG (batas waktu 5 menit, antrean dibatasi maks 500 entri untuk keamanan RAM).
  - `.terima` (alias: `terimacinta`, `terimarpg`) — terima lamaran aktif dan simpan dua arah di `rpg_players.state.pasangan`.
  - `.tolak` (alias: `tolakcinta`) — tolak lamaran aktif.
  - `.putus` (alias: `cerai`, `ikhlas`) — akhiri hubungan RPG dan kosongkan `state.pasangan` kedua pemain.

---

## 4. Animasi Teks Edit RPG (`runRpgSequence`)

File: `src/features/rpg/_core.js`, `src/features/rpg/gameplay.js`, `src/features/rpg/economy.js`

- Dibuat helper terpusat **`sleep()`** dan **`runRpgSequence()`** yang mengirim pesan awal, mengedit pesan bertahap dengan progress bar (`▓▓▓░░`) sesuai jeda aman WhatsApp, lalu menampilkan hasil akhir.
- Dilengkapi fallback otomatis: jika socket menolak `edit` atau pesan tidak mengembalikan `key`, hasil akhir langsung dikirim sebagai pesan baru.
- Diterapkan pada 9 command aksi utama:
  - **Gameplay**: `.adventure`, `.workrpg`, `.mining`, `.nebang`, `.mancing`, `.crime`.
  - **Ekonomi & Minigame**: `.opencrate`, `.coinflip`, `.slotrpg`.

---

## 5. Kartu Inventory RPG Landscape (`.inv`)

File aktif: `src/services/cards/rpg-inventory-unslop.js` (versi grid alternatif tetap tersedia di `src/services/cards/rpg-inventory.js`).

- Desain editorial asimetris (**lebar tetap `1280px`**) dengan palet grafit matte `#111315` / `#16191D`, teks `#ECECE8`, dan satu aksen kuningan lembut `#D4A74A`.
- **Sidebar kiri (`328px`)**: identitas pemain, tier dot, Level, bar Health & Stamina, angka besar `Total jumlah item`, `Jenis tersimpan`, `Kategori terisi`, dan `Koin Tempest`.
- **Area kanan (2 kolom beralur hairline)**: mengelompokkan seluruh item ke 6 kategori (`01 Material dan batu`, `02 Crate dan gacha`, `03 Buah dan konsumsi`, `04 Alat dan senjata`, `05 Pet dan makanan`, `06 Lainnya`) dengan angka mono rata kanan.
- **Tampil Lengkap Tanpa Potong**: tinggi kartu otomatis menyesuaikan jumlah item pemain sehingga semua item terlihat utuh (batas aman tinggi `2400px` untuk menjaga RAM VPS).
- Perbaikan klasifikasi item: `Emas`, `Emerald`, `Berlian`, `Diamond`, `Crystal`, dan `Gems` selalu masuk `Material dan batu`.
- Footer diperbarui menjadi `Rimuru Assistant` (menghapus label kaku).
- Fallback otomatis ke teks biasa apabila render gambar gagal di server.

---

## 6. Fitur Umum: `.ping` & `.sewa` QRIS Otomatis

- **`.ping` (`src/features/general/ping.js`)**: dirombak ke gaya `smallCaps` + bullet `- ` + bar `▓`/`░` dengan metrik live CPU (delta 120ms), RAM (cgroup/OS), disk (`statfsSync`), ukuran DB SQLite, waktu WIB, serta top 3 fitur terpopuler (tanpa `play_audio`). Query `COUNT(*)` SQL digabung agar lebih ringan.
- **`.sewa` (`src/features/general/sewa.js`)**: terhubung ke database order mandiri (`src/db/orders.js`) lengkap dengan invoice gambar QRIS (`src/assets/qris.png` hasil crop bersih `720×736`), buffer QRIS di-memoize, teks katalog awal lebih santai fokus benefit (harga masuk ke dropdown list), dan notifikasi DM owner untuk `.accprem` / `.tolakprem` / `.accsewa` / `.tolaksewa`.

---

## 7. Pembersihan Kode & Optimasi `@ponytail`

- **Pembersihan komentar**: 2.685 komentar (`//` dan `/* ... */`) dihapus dari 203 file JS menggunakan lexer JS asli agar source bersih dan siap rilis.
- **Optimasi `@ponytail`**:
  - Penambahan `safeJsonParse()` pada `src/db/channels.js` dan `src/db/groups.js` untuk mencegah crash akibat JSON rusak.
  - Memoisasi `qris.png` di `src/features/general/sewa.js`.
  - Penggabungan query SQL `COUNT(*)` di `src/features/general/ping.js`.
  - Reuse helper `smallCaps` langsung dari `src/features/rpg/_core.js` di `ping.js` dan `sewa.js`.

---

## 8. Hasil Audit & Uji End-to-End (Non-Live)

- **Bug ditemukan & diperbaiki**: alias `'accept'` pada `.terima` (`src/features/rpg/social.js`) sempat bentrok lintas file dengan `src/features/group/acc.js`. Diubah menjadi `['terimacinta', 'terimarpg']`.
- **Audit bentrok global**: 87 file fitur, **468 trigger unik**, **0 bentrok lintas file**.
- **Validasi sintaks**: `190 / 190` file `.js`/`.mjs` di `src/` lulus `node --check`.
- **Kontrak database RPG**: `17 / 17` method `db.*` yang dipanggil oleh fitur RPG tersedia di `src/db/*.js` (0 hilang).
- **Format & Unit Test**: `node scripts/format-check.mjs` lulus; `node --test tests/rpg-port.test.js` **12 / 12 lulus**.
- **Render Pipeline SVG → PNG**: `.profilerpg` dan `.inv` berhasil dirender via `ffmpeg` / `librsvg` tanpa error.
- **Integritas Arsip**: `rimuru-node-source-final-v24.zip` (271 file, 2.167,0 KB, `testzip=None`).

### Catatan Deploy VPS
- Koneksi WhatsApp live (Baileys) dan suite SQLite asli (`node:sqlite`) membutuhkan **Node.js ≥22.5** serta `npm install`. Jalankan `npm test` sekali di VPS setelah instalasi dependensi.
