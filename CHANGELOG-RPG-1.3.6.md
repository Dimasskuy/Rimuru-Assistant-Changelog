# Rimuru Assistant v1.3.6 — Changelog RPG (Maintenance)

> Rilis pemeliharaan hasil audit menyeluruh modul RPG: satu pintu masuk
> baru, barang-barang yang dulu " pajangan" kini berfungsi nyata, teks
> pemain dirapikan, dan kode mati dibersihkan. Tidak ada perintah lama
> yang hilang — semua tetap jalan.

## Ringkasan rilis

- **`.daftarrpg`** — pintu masuk resmi RPG Tempest dalam satu perintah.
- **4 bangunan punya efek** (sebelumnya murni koleksi), **4 alat craft
  punya fungsi tempur/kerja**, **3 stat Point XP jadi nyata**, dan
  **psepick/psenjata** akhirnya bisa dipakai.
- **1 lubang ekonomi ditutup**: trash mining otomatis jadi Sampah yang
  bisa dijual — termasuk tumpukan lama semua pemain (migrasi otomatis).
- Teks bot dipoles total di ~100 titik: konsisten, jelas angka,
  tanpa basa-basi.
- Versi dinaikkan **1.2.5 → 1.3.6**.

---

## Baru

### `.daftarrpg` — satu pintu masuk RPG
Ketik sekali, semua beres: kalau kamu belum terdaftar sebagai user bot,
kamu langsung diarahkan ke `.daftar`; kalau sudah, akun RPG-mu dibuat
seketika lengkap dengan **paket pemula** (Sword Lv1, Armor Lv1,
25.000 Koin Tempest). Perintah ini juga bisa dipakai *sebelum* daftar —
jadi tidak ada lagi tembok "belum terdaftar" di percakapan pertama.

### Bangunan yang bekerja (`.build`)
| Bangunan | Efek |
|---|---|
| Benteng | damage diterima −0,5% per unit (maks −10%) |
| Camp Troops | hadiah uang `.adventure` +5% per unit (maks +25%) |
| Pertambangan | hasil `.mining` +5% per unit (maks +25%) |
| Rumah Sakit | bonus heal +5% per unit (maks +25%) |
| Pertanian | +1 penduduk/hari (sudah aktif dari dulu) |

### Alat yang benar-benar alat
- **Punya kapak** → menebang kayu **+25%**, durability aus dan bisa
  `.repair`.
- **Punya busur** → hasil berburu **+25%**, ikut aus.
- **Katana / pisau / weapon / tombak** → menambah damage tempur
  (kecil dan bercap; katana +5%, weapon +4%, tombak +3%, pisau +2%).
- **Pegang amunisi** (ammo / anak panah) → +2% damage — peluru di
  tangan berarti tembakan siap.

### Stat dari Point XP akhirnya nyata (`.tukarpointxp`)
- **Mana** → +damage (maks +15%)
- **Agility** → +peluang menghindar (maks +10%)
- **Intelligence** → +peluang kritis (maks +10%)

### Psepick & Psenjata (hadiah mancing emosi)
Bawa **20** salah satunya saat `.upgradealat` → dapat **+1 level
EKSTRA** untuk alatnya (20 psepick untuk pickaxe/pancingan,
20 psenjata untuk senjata). Opsional, tanpa kewajiban.

---

## Diperbaiki

- **Trash mining** kini otomatis masuk **Sampah** (bisa dijual) —
  tumpukan lama di inventori semua pemain ikut dipindahkan otomatis
  saat dibaca, tidak ada yang hilang. Transfer `.tf trash` ikut benar.
- **`.meracik troops`** tidak lagi menghancurkan 10 penduduk untuk
  hasil yang tak terpakai; biayanya sekarang String 30 + Iron 10, dan
  Archer/Shadow-nya ikut menambah damage/kritis.
- **Ramuan hero dicabut** — pet hero memang tidak bisa diperoleh dari
  jalur mana pun, ramuannya cuma membakar ramuan langka.
- **Bonus mining** (rubah/anjing/kucing) akhirnya membaca pet yang
  benar — sebelumnya membaca kolom yang tidak pernah ada.
- **`.misi7`** sebagai perintah pertama tidak lagi membingungkan
  ("sudah lewat masanya" lalu memberi paket pemula di pesan berikutnya).
- **Gelar naik otomatis** mengikuti level — profil tidak pernah lagi
  menampilkan gelar basi.
- **`.beliberlian`** jujur: membeli **Diamond** (bukan "Berlian" yang
  memang item berbeda).
- Bank pribadi bukan lagi "Brankas Guild" → kini **Brankas**, dan
  `.nabung`/`.tarik` pindah ke kelompok menu **Mulai** yang lebih masuk
  akal. Uang di bank tetap aman dari jarahan perang guild.
- Semua pesan "health/stamina kurang" dan "Limit RPG habis" kini
  menyebut solusinya (`.heal`, `.makan`, `.resto`, `.nguli`, `.cd`).

## Tutorial & bahasa bot

- Semua janji tutorial dicek satu-satu ke kode dan diselaraskan:
  gaji `.kerjajob` mengikuti **pekerjaan** (bukan level), cakupan boost
  premium lengkap (kerja, adventure, gajian, bonus, collect), `.collect`
  dua kali sehari, `.kuisquest` memberi EXP + Kristal, ikan dijual di
  `.tokoikan` dan buruan di `.pasar`, crate satuan dibuka dengan
  `.opencrate`, **Poin Tempest** akhirnya dijelaskan, mining/mancing
  diberi catatan butuh alat, dan langkah pemula jadi 4 baris yang benar.
- **21 pesan cooldown diseragamkan** jadi satu pola:
  `⏳ Masih pemulihan dari …` + waktu tunggu.
- Penutup nasihat ("yang penting…", "hadiahnya memang segini…")
  dihapus dari ~38 titik — angka hadiah bicara sendiri.
- "Maaf,", "Terima kasih sudah bermain!", "Semoga betah…", "Anda",
  pertanyaan retoris, dan campuran Inggris-Indonesia keluar dari
  kosakata bot. Satu panggilan: **kamu** (solo) / **kalian** (party
  dungeon saja). Satu istilah: **EXP**, **health**, **Limit RPG**.
- Kata pengisi yang dirotasi-rotasi ("pelan-pelan" ×38, "tanpa drama"
  ×8, dll.) dibersihkan dari narasi.

## Internal

- Kode mati terverifikasi dihapus (whitelist aksi polisi lama — aturan
  baru sudah lebih ketat: aksi harus persis hasil `.polisi cari`;
  klaim ganda redeem; tabel bonus pet klasik; helper yatim).
- ±214 field warisan diberi penanda LEGACY (pembersihan penuh menunggu
  jalur migrasi data terpisah).
- Suite tes penuh hijau + sejumlah tes baru untuk semua efek di atas;
  build, vet, dan format bersih.

---

*Catatan keseimbangan: semua bonus baru dibuat kecil dan bercap, dan
tidak mengubah harga, drop rate, atau cooldown apa pun.*
