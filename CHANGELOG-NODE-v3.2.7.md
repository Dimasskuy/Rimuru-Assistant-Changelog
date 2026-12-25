# Rimuru Assistant v3.2.7 — Changelog

Rilis **parity RPG penuh**: seluruh command kanonik RPG versi Go kini tersedia di Node.js.
Total command RPG baru: **100+**, suite test **269 → 429 hijau**.

## Guild

- Command baru: `.guildstaff`, `.guildpromote`, `.guilddemote`, `.guildinvite`, `.guildaccept`, `.guilddecline`, `.guildterimaundangan`, `.guildbubar`, `.guildlist`, `.guilddonate`, `.guildupgrade`.
- Perang guild: `.guildserang`, `.guildterimaperang`, `.guildwarpause`, `.guildpanduan`, `.guilddetail`, `.guildlistanggota`.
- `.guildwar` kini **deklarasi pending** seperti Go — guild lawan yang menerima lewat `.guildterimaperang` atau menolak lewat `.guildwarpause`. Biaya deklarasi 50.000 tidak kembali.
- Gabung guild memakai alur permintaan: `.joinguild` mengirim permintaan, owner/staff menerima dengan `.guildaccept` atau menolak dengan `.guilddecline`.

## Kerja & Ekonomi Harian

- Kerja: `.mulung`, `.kencan`, `.berdagang`, `.berbisnis`, `.nyawer`, `.ojek`, `.roket`, `.taxi`, `.ngepet`, `.work`, `.nguli`, `.hourly`, `.bonus`, `.collect`, `.gajian`, `.kupon`, `.misiharian`.
- Pekerjaan: `.lamarkerja`, `.kerjajob`, `.job`, `.ngaji`.
- Info: `.cooldown` (alias `.cd`), `.cekpoin`, `.cekrole`.

## Crafting, Toko & Transfer

- Crafting: `.build`, `.upgradealat`, `.repair`, `.meracik`, `.cook`.
- Kanal toko: `.pasar`, `.resto`, `.tokoikan`, `.tokosenjata`.
- Lain-lain: `.buygift`, `.dokter`, `.hutang`, `.mentransfer`.

## Hadiah & Klaim

- `.misi7` — **Jalur Pendatang**: 7 misi hari pertama pemain baru dengan hadiah otomatis (koin, crystal, limit RPG, gelar "Pendatang Tempest Sejati").
- `.freegift` — tukar kode gift dari `.buygift` (24 jam sekali).
- `.premgift` — paket khusus user premium (24 jam, efektif 18 jam untuk premium).
- `.airdrop` — cari kotak airdrop di grup (1 jam sekali).
- `.listkode` / `.hapuskode` — kelola kode redeem (owner).

## Latihan, Pet & Combat

- Latihan: `.berlatih`, `.selectskill`, `.buyattack`, `.buydefense`, `.buyspeed`, `.buystrength`, `.attacktitan`.
- Pet: `.battlepet`, `.feeding`, `.petshop`, `.fightkucing`, `.fightkyubi`, `.fightnaga`, `.fightphoenix`, `.fightgriffin`, `.fightcentaur`.
- Combat: `.bertarung`, `.kill`, `.membunuh`, `.hitman`, `.koboy`, `.werewolfrpg`.
- Kriminal: `.maling`, `.copet`, `.polisi`, `.listpenjara`, `.bansos`, `.bebaskan`.
- Judi: `.judi`, `.casino`, `.casinopvp`, `.judipvp`.
- Gather & quest: `.berkebun`, `.buah`, `.hunter`, `.nambang`, `.dungeon`, `.kuisquest`.

## YouTube

- `.akunyt` — lihat akun YouTube RPG.
- `.buatakunyt` / `.hapusakunyt` — buat atau hapus channel.
- `.ytlive` — live streaming: subs, viewers, like, donasi, dan milestone **Silver / Gold / Diamond Play Button**.

## Menu & Perbaikan

- Menu RPG dirapikan: grup baru **Kriminal & Penjara**, **PvP & Petarung**, dan **Judi**; grup lama dilengkapi command baru.
- Perbaikan bug: cek owner guild tidak membaca `ownerJid` sehingga seluruh perintah khusus owner guild selalu gagal — sudah diperbaiki.
- Perbaikan bug: beberapa command baru belum masuk daftar fitur sehingga tidak bisa dipanggil — sudah lengkap.
- Kolom `yt_*` dan tabel `rpg_gift_codes` ditambahkan dengan migrasi otomatis yang aman untuk database lama.
