# Rimuru Assistant v1.2.5 — Changelog RPG (Full)

> Update besar v1.2.5: **game RPG kembali** ke Rimuru Assistant, dirombak
> penuh dengan tema **Tempest**. Dokumen ini adalah changelog lengkap
> khusus RPG — semua yang hidup, semua yang berubah, dan semua catatan
> keseimbangan di baliknya.

## Ringkasan rilis

- **150 fitur RPG baru** tampil di menu (`.menu rpg`), total bot sekarang
  **287 fitur** yang terlihat user.
- Tema dunia dirombak jadi Tempest: mata uang, gelar, dungeon, dan
  istilah RPG lama diganti identitas Rimuru.
- Ekonomi dibangun ulang dari nol: satu tabel harga global, hierarki
  harga mengikuti nilai barang dunia nyata, anti-arbitrase di semua
  jalur beli/jual/craft/crate.
- **Limit RPG terpisah** dari limit fitur biasa (dua kolam), jadi main
  game tidak memakan kuota harian fitur lain, dan sebaliknya.
- Premium mendapat boost RPG penuh dan bebas limit di kedua kolam.
- Redeem diganti sistem kode buatan owner dengan kedaluwarsa; semua kode
  statis warisan versi lama dipensiunkan.
- Guild jadi pencapaian kolektif jangka menengah: buat guild
  **10.000.000 Koin Tempest**, upgrade bertahap jadi sink endgame
  ratusan juta.
- Progresi dirancang **lama tamat**: target endgame (pet tier atas,
  max stat, guild max, gelar tertinggi) berada di kisaran ratusan jam
  bermain, bukan hitungan hari.
- **76 aksi RPG beranimasi proses** lewat edit pesan bertahap, output
  teks RPG dirombak total, tutorial didesain ulang, 34 nama perintah
  dibuat lebih gampang ditebak (nama lama tetap alias), dan perang
  guild sekarang berkabar lewat DM.

---

## Dunia Tempest

RPG lama hasil gabungan dua source klasik dirombak temanya secara
menyeluruh, bukan sekadar ganti nama perintah:

- **Koin Tempest** — mata uang utama (pengganti money).
- **Kristal Sihir** — kristal untuk ramuan dan crafting (pengganti
  crystal), bisa dibeli 3.000 / dijual 1.000.
- **Permata Jura** — permata dari misi (pengganti gems), ditukar
  **10 Permata Jura = 1 Diamond** lewat `.tukargems`.
- **Labirin Tempest** — nama dungeon/petualangan utama.
- **Gelar Tempest** — tangga gelar dari level, puncaknya
  **Tangan Kanan Raja Iblis** di level 1001. Cek gelar sendiri dengan
  `.cekrole`.
- **Poin Tempest** — poin hasil penukaran Koin Tempest dan sebaliknya
  (`.koinkepoin`, `.poinkekoin`, `.cekpoin`), serta point XP yang
  bisa ditukar jadi stat lewat `.tukarpointxp`.
- Mata uang mati warisan source lama (coin, chip, saldo, litecoin,
  eris) **dihapus total** — tidak ada lagi saldo yatim yang tidak bisa
  dipakai. Gold dilebur ke **Emas**, petFood dilebur ke makanan pet,
  rock dilebur ke batu.
- Semua teks RPG dirombak total tampilannya (detail di bagian
  Pengalaman main di bawah), tanpa bingkai kotak warisan source lama.
- Perintah jorok warisan source lama tidak ikut dibawa.

## Profil, inventaris, dan papan peringkat

- `.profilerpg` — profil RPG lengkap: level, gelar, stat tempur,
  Limit RPG, dan Limit Fitur tampil dua-duanya.
- `.inv` — satu inventaris untuk semuanya. Seksi lama
  `.karung`/`.kulkas`/`.kandang`/`.kolam` digabung ke sini; 12 pet
  katalog tampil semua, crate dan gardenboxs tampil dan terhitung di
  total box.
- `.balance` dan `.dompet` — saldo Koin Tempest, XP, Diamond, limit.
- `.toprpg` — papan peringkat pemain RPG.
- `.cooldown` — status cooldown semua aksi, sinkron dengan boost
  premium.
- Pemain lama yang sudah terdaftar sebelum update langsung bisa main:
  baris RPG dibuat otomatis, tidak perlu daftar ulang.

## Limit dua kolam

Perubahan struktural terbesar di v1.2.5:

- **Kolam Limit Fitur** — kuota fitur biasa seperti sebelumnya.
- **Kolam Limit RPG** — kuota khusus game, bawaan **100 aksi/hari**.
- Aksi RPG (kerja, bertualang, misi, dan sejenisnya) memotong
  **1 Limit RPG**. Perintah info/lihat (profil, inventaris, menu)
  gratis. Judi gratis limit.
- Bonus limit dari klaim RPG masuk ke kolam RPG, bukan kolam fitur —
  main game tidak lagi mencetak kuota fitur biasa, dan fitur biasa
  tidak menghabiskan jatah main.
- Menu RPG menandai aksi berbayar dengan badge **"1 limit RPG"**,
  jadi biaya terlihat sebelum perintah dijalankan.
- Kartu "Limit RPG Habis" mengarahkan ke `.profilerpg` tempat Limit
  RPG sebenarnya ditampilkan.
- Limit RPG tambahan bisa dibeli di `.shop` dan didapat dari klaim
  berkala, misi harian, dan airdrop.

## Premium di RPG

Premium sekarang punya nilai nyata di dalam game:

- **EXP +50%** dan **Koin Tempest +25%** dari hadiah sistem.
- **Cooldown aksi −25%** — semua cooldown RPG lebih cepat, dan
  tampilan `.cooldown` ikut sinkron.
- **Bebas limit di kedua kolam** — Limit Fitur dan Limit RPG sama-sama
  tidak terpotong.
- **Konten eksklusif**: `.premgift` berkala khusus premium, crate tier
  premium, dan pet premium tema Tempest (Slime dan Serigala Tempest).
- Penanda premium tampil di profil dan `.toprpg`.
- Boost hanya berlaku untuk hadiah sistem. Hasil jual, transfer masuk,
  kemenangan PvP, rampasan, pembayaran judi, dan bansos **tidak**
  di-boost — ekonomi antar-pemain tetap konservatif, uang tidak
  dicetak dari udara.
- **Tidak ada premium gratis dalam bentuk apa pun** — tidak ada trial,
  tidak ada hadiah premium dari RPG. Premium tetap produk berbayar;
  yang terlihat di game adalah konten eksklusif terkunci dan
  perbandingan hasil, bukan pemberian cuma-cuma.

## Redeem buatan owner

Sistem redeem lama (21 kode statis dari repo publik lama) **pensiun
total**. Penggantinya:

- Owner membuat kode sendiri lewat bot, menentukan hadiahnya
  (Koin Tempest/EXP/limit/item), masa berlakunya, dan batas
  pemakainya.
- Owner bisa melihat daftar kode aktif dan menonaktifkan kode kapan
  saja.
- `.redeem <kode>` untuk user: kode kedaluwarsa ditolak dengan pesan
  jelas, satu user hanya bisa menukar kode yang sama sekali.
- Kode statis warisan donor di `.freegift` dan `.premgift` juga
  dihapus pada fix pra-deploy — tidak ada lagi kode bawaan yang bisa
  ditebak dari contoh teks.

## Ekonomi dan hierarki harga

Seluruh harga RPG sekarang satu sumber kebenaran: satu tabel harga
global dipakai `.shop`, `.pasar`, `.tokoikan`, `.tokosenjata`, `.resto`,
crafting, dan crate. Tidak ada lagi harga beda antar-toko untuk barang
yang sama.

Prinsipnya: **hierarki harga mengikuti nilai barang dunia nyata**, dan
semua jalur anti-arbitrase (harga jual selalu di bawah harga beli,
crafting dan crate adalah sink, bukan mesin uang).

Tangga permata dan logam:

| Barang | Beli | Jual |
|---|---:|---:|
| Diamond | 100.000 | 20.000 |
| Emerald | 75.000 | 15.000 |
| Berlian | 50.000 | 10.000 |
| Emas | 40.000 | 10.000 |
| Kristal Sihir | 3.000 | 1.000 |

- **Diamond adalah barang mewah**: beli 100.000, jual 20.000. Diamond
  terkonsumsi nyata di crafting, upgrade alat, dan bangunan — bukan
  pajangan beli-jual rugi.
- **Emas langka**: `.nambang` hanya berpeluang 20% memberi 1–5 emas
  per aksi. Emas terkonsumsi di `.meracik`. Jalur lain yang dulu
  menghujani emas/diamond (petualangan, tambang sesi) diskalakan
  turun pada fix pra-deploy supaya kelangkaan ini nyata.
- Senjata `.tokosenjata` ditata ulang tangganya: senjata tradisional di
  dasar, sniper berjenjang sampai Barrett M82 di puncak 2.500.000,
  dan senjata memberi bobot damage nyata di pertarungan
  (+5% per tier, maks +25%) — bukan sink pajangan.
- Material (bensin, iron, string, coal, kayu, batu) dihargai berjenjang
  sesuai kelangkaan.
- Crate EV ditata monoton mengikuti tier (common sampai legendary):
  tier lebih mahal selalu lebih layak, tidak ada lagi crate murah yang
  mengalahkan crate mahal. Gardenboxs dan boxs diseimbangkan dan
  diberi sumber yang jelas (loot dungeon).
- Penukaran poin memakai fee dua arah yang jelas; `.tukargems`
  10 Permata Jura = 1 Diamond memberi muara nyata untuk permata misi.
- Transfer antar-pemain (`.tf`) tidak bisa ke diri sendiri dan saldo
  dicek sebelum berpindah.

## Kerja dan penghasilan

Jalur penghasilan harian dibuat banyak, tapi semua diseimbangkan ke
satu patokan sehat (`.kerja` ±96.000 Koin Tempest/jam untuk free):

- `.kerja` — kerja cepat: ojek, pedagang, dokter, petani, montir,
  kuli, polisi.
- Pekerjaan tetap berjenjang: `.lamarkerja` sesuai level, `.job`
  info pekerjaan, `.kerjajob` bekerja dengan bayaran naik mengikuti
  tier (youtuber sampai trader/dokter/hunter di level tinggi).
- `.work` klasik berhadiah crate dan material, `.nguli` upah harian,
  `.mulung` kumpulkan botol/kaleng/kardus, `.berdagang` berdua,
  `.berbisnis` berempat.
- Profesi mini-game: `.ojek`, `.taxi`, `.roket`, `.ngaji`, `.dokter`,
  `.kencan`, `.nyawer`, dan akun YouTube RPG (`.buatakunyt`,
  `.ytlive` dengan subscriber, donasi, dan play button).
- `.ngepet` tetap ada sebagai judi kecil berisiko: sekarang mensyaratkan
  saldo minimum dan nilai harapannya negatif — untung-untungan, bukan
  faucet.
- Klaim berkala lengkap: `.hourly`, `.daily`, `.weekly`, `.monthly`,
  `.yearly`, `.bonus`, `.collect`, `.gajian`, `.misiharian`,
  `.airdrop`. Nominalnya wajar terhadap patokan, cooldown-nya benar.

## Gathering dan sumber daya

- `.mining` dan `.nambang` — coal, emas langka, diamond, tiketcoin,
  crate, dengan syarat health dan biaya stamina.
- `.tambang` — mini-game sesi 51 area pertambangan, cooldown 60 menit,
  hasil diskalakan supaya satu sesi setara patokan penghasilan, bukan
  puluhan kali lipat.
- `.chop`/`.nebang` — kayu dan material hutan.
- `.berburu` — 12 jenis hewan ke kandang, dijual di `.pasar`.
- `.hunter` — lawan monster acak, menang atau mati.
- `.mancing` — mode emosi dan mode bertingkat; ikan dijual di
  `.tokoikan` dan `.pasar`.
- `.berkebun` — tanam 5 bibit, panen buah (`.buah` untuk stok);
  ekonomi kebun diseimbangkan supaya tidak lagi menghukum pemain.
- Alat punya level dan durability: `.upgradealat` upgrade, `.repair`
  perbaiki, `.craft` buat alat dari bahan, `.build` bangun bangunan
  dari kayu dan batu, `.meracik` ramuan/potion/string, `.cook` masak,
  `.eat` makan, `.heal` potion.
- Health dan stamina sekarang ber-cap 100 — tidak bisa ditumpuk tanpa
  batas lewat makan/heal berulang.

## Petualangan, dungeon, dan misi

- `.adventure` — bertualang melawan monster **Labirin Tempest**
  (perlu pedang, armor, health minimal 80). Cooldown berlaku juga saat
  kalah, tidak ada retry gratis.
- `.berpetualang` — perjalanan ke area acak dengan hadiah perjalanan;
  emas/diamond dari jalur ini kini langka sesuai spek, bonus limit
  tidak lagi mencetak limit neto.
- `.dungeon` — masuk bersama sampai 4 pemain, taklukkan ruangan,
  loot termasuk boxs dan berlian sejati, point XP untuk
  `.tukarpointxp`.
- `.misi` — misi berperingkat F sampai SSS berhadiah EXP, Kristal
  Sihir, dan Permata Jura. Reroll misi dibatasi (maks 3 per 30 menit)
  supaya peringkat SSS tidak bisa di-farming dengan buang-ambil
  berulang.
- `.kuisquest` — kuis berhadiah EXP dan Kristal Sihir; hadiah kristal
  diskalakan ke nilai jualnya supaya kuis setara aktivitas lain,
  bukan faucet terbesar di game.

## Pertarungan, class, dan PvP

- **12 class tempur** lewat `.selectskill` (barbarian, bard, cleric,
  druid, fighter, monk, paladin, ranger, rogue, sorcerer, warlock,
  wizard) — masing-masing memberi efek nyata di pertarungan: damage,
  pertahanan, kritikal, atau hadiah. Stat tempur benar-benar dibaca
  rumus damage, bukan angka pajangan.
- Stat bisa dilatih (`.berlatih`, biaya stamina, kini ber-cooldown dan
  ber-cap) atau dibeli (`.buyattack`, `.buydefense`, `.buyspeed`,
  `.buystrength` — 25.000 per poin, batas beli 500 per stat; max
  semua stat = sink endgame ±50.000.000).
- `.duel` dengan terima/tolak eksplisit, `.bertarung` taruhan yang
  disepakati dua pihak — hadiah PvP adalah **transfer dari saldo
  lawan**, sistem tidak mencetak uang dari pertarungan.
- Adu pet per spesies (`.fightkucing`, `.fightphoenix`,
  `.fightgriffin`, `.fightkyubi`, `.fightnaga`, `.fightcentaur`) dan
  `.battlepet` umum.
- `.attacktitan`, `.koboy` kejar penjahat 5 langkah, `.werewolfrpg`
  permainan grup, `.kill` berhadiah besar cooldown 7 hari,
  `.hitman` khusus level 10 ke atas.
- **Perlindungan anti-rampasan** (fix pra-deploy): serangan paksa
  tanpa persetujuan kini dibatasi cooldown **per target** dan cap
  rampasan — adu pet maks 50.000 per target per jam, `.membunuh`
  curi maks 25.000 dengan proteksi target 4 jam, `.guildserang`
  punya roll pertahanan dan cooldown 6 jam. Satu pemain tidak bisa
  lagi dikuras berulang oleh rotasi penyerang.
- `.berdagang` ber-cooldown per partner (8 jam) menutup farming akun
  alt ke akun utama.

## Pet

- 12 pet katalog di `.petshop`, dari Kucing sampai Phonix
  (10.000.000) dan tier atas 5.000.000 (Kuda, Griffin, Kyubi, Naga,
  Centaur) — semuanya tampil di `.inv`.
- `.feeding` memberi makan pet: EXP pet naik, level naik, dan
  kekuatan `.battlepet` membaca EXP pet itu — pet yang dirawat
  benar-benar lebih kuat.
- `.ramuan` menaikkan level pet.
- Pet premium tema Tempest (Slime dan Serigala Tempest) sebagai
  konten eksklusif premium.
- Koleksi semua 12 pet = ±56.000.000, target jangka panjang yang
  disengaja.

## Guild

Guild dirombak jadi pencapaian kolektif, bukan pembelian impulsif:

- **Buat guild: 10.000.000 Koin Tempest** (`.guildbuat`) — sekitar
  104 jam patokan penghasilan solo, atau patungan 3–4 anggota
  1–2 minggu. Cukup mahal untuk terasa prestisius, cukup terjangkau
  untuk rivalitas cepat hidup.
- Keanggotaan lengkap: `.guildgabung` (menunggu diterima),
  `.guildinvite`, `.guildaccept`, `.guilddecline`,
  `.guildterimaundangan`, `.guildkeluar`, `.guildkick`, staff
  (`.guildstaff`, `.guildpromote`, `.guilddemote`), daftar dan info
  (`.guildlist`, `.guildinfo`, `.myguild`).
- `.guilddonate` — donasi ke kas guild. Kas guild adalah kas bersama
  untuk kebanggaan guild; upgrade dibayar dari Koin Tempest pribadi
  pemanggil, dan tutorial guild menyatakannya terus terang.
- **`.guildupgrade` bertahap cap 10 per atribut** — sink lama-tamat
  utama: level (dasar 2.500.000, kumulatif Lv5 25.000.000, Lv10
  112.500.000), attack, guardian, harta, eliksir. Semua jalur ke
  titik 5 = 63.250.000 kolektif; semua max = 252.750.000.
- `.guildwar` deklarasi perang antar-guild (50.000), terima/tolak
  deklarasi, `.guildserang` serang guild lain dengan pertahanan dan
  cooldown.
- `.guildbubar` membubarkan guild kini wajib konfirmasi eksplisit;
  biaya buat dan kas hangus, dinyatakan di depan.
- `.guildpanduan` — panduan guild di dalam bot.
- State guild yang menggantung kini menyembuhkan diri (self-heal),
  tidak lagi mengunci pemain di luar guild selamanya.

## Kriminal dan hukum

- `.merampok` (maks 25.000, target minimal 50.000), `.maling` bank
  cooldown 7 hari, `.copet` di grup, `.bansos` korupsi 50/50
  cooldown 1 jam, `.membunuh` dan `.hitman` di jalur PvP.
- Sisi hukumnya hidup: `.polisi` mini-game khusus job polisi
  (sekarang benar-benar mensyaratkan pekerjaan polisi),
  `.penjara` memenjarakan pemain 1 jam, `.cekpenjara`,
  `.listpenjara`, `.bebaskan` — semua khusus polisi.
- `.hutang` untuk cek hutang RPG.

## Judi

Judi ikut kembali, dengan nilai harapan yang sehat untuk rumah —
tidak ada judi melawan sistem yang EV-nya positif:

- `.judi` dan `.casino` — roll melawan bot, peluang menang 45%,
  menang dibayar 2× taruhan.
- `.slot` — tiga simbol sama dibayar 3×, dua sama taruhan kembali.
- `.coinflip` — tebak lempar koin, tepat dibayar 2×.
- `.casinopvp` — duel casino antar-pemain, pot 2× taruhan.
- `.judipvp` — taruhan antar-pemain (Koin Tempest/Diamond/Emas/
  Berlian), skor spin tertinggi mengambil taruhan.
- Input judi divalidasi ketat: taruhan negatif, nol, bukan angka, dan
  melebihi saldo ditolak rapi tanpa menyentuh saldo.
- Judi gratis Limit RPG.

## Pengalaman main: animasi proses dan output teks

RPG-nya tidak cuma kembali, cara mainnya juga dirombak supaya terasa
hidup di WhatsApp:

- **Animasi proses edit pesan bertahap untuk 76 aksi RPG.** Kerja,
  petualangan, dungeon, mancing, nambang, judi, gacha, klaim, sampai
  `.ytlive` sekarang menampilkan prosesnya dulu lewat pesan yang
  diedit bertahap, baru hasil akhir. Contoh `.kerja dokter`: pasien
  masuk, diperiksa, ditangani, lalu hasil dan bayarannya muncul.
  `.slot` reel-nya berhenti satu-satu. Hasil dan hadiah ditentukan
  sekali di awal, animasi hanya menampilkan jalannya, jadi tidak ada
  hadiah dobel dan cooldown/limit tidak berubah.
- Aksi lihat-lihat (profil, inventaris, toko, daftar) tetap langsung
  tampil tanpa animasi, dan transaksi instan konfirmasinya diperkaya
  isinya. Error, usage, dan limit habis juga langsung, tidak dibuat
  menunggu.
- **Rombak total output teks RPG.** Semua permukaan RPG sekarang
  memakai bahasa format WhatsApp yang sama: judul dan seksi tebal
  ber-emoji dengan napas antar kelompok, nilai penting tebal,
  perintah yang bisa diketik tampil monospace, petunjuk tampil
  sebagai kutipan. Profil tidak lagi tembok bullet datar, inventaris
  berseksi jelas, dan 347 pesan error/usage disapu supaya enak dibaca
  di HP.
- **34 nama perintah RPG diganti jadi lebih gampang ditebak**,
  misalnya `.profilfile` menjadi `.profilerpg`, `.createguild`
  menjadi `.guildbuat`, `.questgame` menjadi `.kuisquest`. Semua nama
  lama tetap jalan sebagai alias, jadi kebiasaan lama tidak putus.
- **Notifikasi DM perang guild.** Deklarasi perang masuk DM owner
  guild lawan lengkap cara terima/tolaknya, hasil perang dan
  penolakan masuk DM owner penyerang. Guild tidak terikat grup, jadi
  guild dari grup berbeda tetap bisa perang lewat satu database yang
  sama.

## Tutorial dan pintu masuk

- `.tutorial` — panduan RPG Tempest berbab di dalam bot, terdaftar
  sebagai fitur; menu utama menunjuk ke sini untuk pemain baru.
  Tampilannya didesain ulang: tiga langkah pemula di depan
  (`.daily`, `.kerja kuli`, `.profilerpg`), daftar bab satu baris per
  bab lengkap perintahnya, isi bab paragraf mengalir dengan navigasi
  bab sebelum/berikutnya. Parser-nya toleran cara ngetik orang:
  `.tutorial bab 1`, `.tutorial bab1`, `.tutorial klaim`, dan
  `.tutorial berikutnya` semua jalan.
- `.menu rpg` — 150 fitur RPG dengan badge biaya limit.
- Angka menu jujur: yang tampil dihitung yang tampil (287 total /
  150 RPG), fitur owner/system tersembunyi tidak digembungkan ke
  angka publik.

## Catatan keseimbangan pra-deploy

Sebelum rilis, RPG diaudit dua lapis (audit internal atas kode +
auditor kedua) dan semua temuan wajib + yang disarankan diperbaiki
sebelum deploy. Ringkasannya, tanpa detail eksploitasi:

- Faucet yang dulu jauh di atas patokan penghasilan (kuis kristal,
  petualangan, tambang sesi, gift premium, ngepet, misi reroll,
  polisi tanpa job) diskalakan ulang ke kisaran patokan
  `.kerja` ±96.000/jam; rantai faucet gabungan terukur
  96.000–115.000/jam untuk free.
- Akar masalahnya satu pola: item lama yang dulu tidak bisa dijual
  kini punya nilai jual, tapi hadiah lamanya belum diskalakan —
  sekarang sudah, di semua jalur.
- Kode statis warisan donor dihapus; redeem resmi hanya kode buatan
  owner.
- Transfer paksa PvP dibatasi cooldown per target + cap rampasan;
  berdagang anti-farming alt; polisi wajib job polisi.
- Cap health/stamina, cooldown/cap latihan stat, batas reroll misi.
- Migrasi RPG fail-fast saat startup: kalau migrasi gagal, bot tidak
  start dan langsung rollback, bukan diam-diam error di user pertama.
- Render inventaris diperbaiki (12 pet, crate, label), teks yang
  mengarahkan ke perintah mati diluruskan, teks internal bocor
  dibersihkan.
- Harga guild dan sink upgrade dikalibrasi ulang atas keputusan
  owner: guild lebih seru dikejar, RPG lama tamat.

## Teknis

- Registry bot: **297 entri** (155 RPG, 150 tampil + 5 owner/system
  tersembunyi; total tampil user 287).
- Migrasi database murni aditif (kolom limit RPG + tabel RPG baru);
  data premium dan sewa grup lama utuh, biner lama kompatibel dengan
  database baru untuk rollback.
- Perintah owner RPG (`.cheat`, `.addlevel`, pengelolaan kode redeem)
  tersembunyi dan tergerbang owner.
- Suite tes penuh hijau, termasuk tes regresi keseimbangan
  pra-deploy; vet dan gofmt bersih.
- Versi bot tampil **1.2.5** dari satu konstanta versi untuk menu,
  ping, dan dashboard.

---

## Daftar lengkap perintah RPG (150 tampil)

> Nama perintah RPG dibuat lebih gampang ditebak (mis. `.profilerpg`); nama lama tetap jalan sebagai alias, tercantum sekali di kolom alias tabel di bawah.

Daftar berikut digenerate dari registry rilis; alias adalah nama lain
yang sama-sama jalan.

### Profil, Inventaris & Saldo

| Perintah | Alias | Fungsi |
|---|---|---|
| `.profilerpg` | .profilfile, .pp, .my | Profil RPG pemain |
| `.inv` | .inventory, .money, .exp | Inventaris RPG pemain |
| `.balance` | .bal | Saldo RPG: koin, XP, dan berlian |
| `.dompet` | .dp | Dompet RPG: limit, koin, dan exp |
| `.toprpg` | .lbrpg, .leaderboardrpg | Peringkat pemain RPG |
| `.cekrole` | .checkrole, .role, .levelrole | Cek role RPG dari level |
| `.cekpoin` | — | Cek Poin Tempest |
| `.cooldown` | .cd | Status cooldown aksi RPG |

### Bank, Transfer & Penukaran

| Perintah | Alias | Fungsi |
|---|---|---|
| `.bank` | .bankcek, .cekbank | Info bank RPG pemain |
| `.nabung` | .atm, .atmall, .nabungall | Nabung koin ke Brankas Guild |
| `.tarik` | .pull, .pullall, .tarikall | Tarik koin dari Brankas Guild |
| `.tf` | .transfer | Transfer koin/item RPG ke pemain lain |
| `.mentransfer` | .mentf | Transfer RPG varian klasik |
| `.koinkepoin` | .moneytopoin | Tukar Koin Tempest jadi Poin Tempest (fee 5%) |
| `.poinkekoin` | .pointomoney | Tukar Poin Tempest jadi Koin Tempest (fee 5%) |
| `.tukarpointxp` | .exchangepoint, .exchange, .expoint | Tukar point XP jadi stat |
| `.beliberlian` | .buydm, .buyalldm | Beli Berlian Tempest memakai XP |
| `.tukargems` | .exchangegems | Tukar gems jadi diamond (10 gems = 1 diamond) |
| `.hutang` | — | Cek hutang RPG |
| `.kupon` | .cupon | Lihat jumlah kupon RPG |

### Klaim Berkala & Hadiah

| Perintah | Alias | Fungsi |
|---|---|---|
| `.daily` | .claim | Hadiah daily RPG: exp dan limit |
| `.hourly` | — | Absen RPG per jam: exp dan koin |
| `.weekly` | — | Absen RPG mingguan: exp, koin, dan limit |
| `.monthly` | — | Absen RPG bulanan: exp, koin, dan limit |
| `.yearly` | — | Absen RPG tahunan: exp, koin, dan limit |
| `.bonus` | .hadiah | Bonus harian RPG: koin acak |
| `.collect` | — | Collect RPG: koin dan potion tiap 12 jam |
| `.gajian` | .gaji | Gajian harian RPG: koin tetap |
| `.freegift` | — | Tukar kode gift gratis RPG |
| `.premgift` | — | Klaim gift premium RPG berkala (khusus premium) |
| `.redeem` | .coderedem, .redemcode | Tukar kode redeem RPG |
| `.misiharian` | .dailymisi | Misi harian RPG: koin, exp, dan limit acak |
| `.airdrop` | — | Cari airdrop di grup: rare, ampas, atau zonk |

### Kerja & Penghasilan

| Perintah | Alias | Fungsi |
|---|---|---|
| `.kerja` | — | Kerja cepat RPG: ojek, pedagang, dokter, petani, montir, kuli, polisi |
| `.work` | — | Work RPG klasik: petualangan kerja dengan hadiah crate dan material |
| `.nguli` | — | Nguli RPG: klaim upah +10 limit, sekali sehari |
| `.mulung` | — | Mulung RPG: kumpulkan botol, kaleng, dan kardus |
| `.berdagang` | .dagang | Berdagang RPG berdua dengan user yang di-tag |
| `.berbisnis` | — | Berbisnis RPG berempat dengan 3 user yang di-tag |
| `.ojek` | .ngojek, .gojek, .jadiojek | Ngojek RPG: antar penumpang, dapat uang dan exp |
| `.taxi` | .taksi, .grab, .megrab | Taxi RPG: narik penumpang, dapat uang dan exp |
| `.roket` | .ngroket, .groket, .jadiroket | Roket RPG: mendarat dengan roket, dapat uang dan exp |
| `.ngaji` | .mengaji, .mengajikeliling, .ustad, .ustadz, .ustaz | Ngaji RPG: belajar mengaji, dapat uang jajan dan exp |
| `.ngepet` | .ngefet | Ngepet RPG: coba ngepet, untung atau buntung |
| `.kencan` | — | Kencan RPG: pilih karakter dan pergi berkencan |
| `.nyawer` | .sawer | Nyawer RPG: sawer money ke peserta grup acak |
| `.job` | — | Info pekerjaan tetap RPG kamu |
| `.lamarkerja` | — | Lamar pekerjaan tetap RPG sesuai level |
| `.kerjajob` | .jobkerja | Bekerja sesuai pekerjaan tetap RPG |
| `.akunyt` | — | Lihat akun YouTube RPG |
| `.buatakunyt` | .createakunyt | Buat akun YouTube RPG |
| `.hapusakunyt` | .deleteakun | Hapus akun YouTube RPG |
| `.ytlive` | .ytstreaming | Live streaming YouTube RPG: subscribers, donasi, play button |

### Gathering & Sumber Daya

| Perintah | Alias | Fungsi |
|---|---|---|
| `.mining` | — | Mining RPG: tambang mineral dan crate dengan pickaxe |
| `.chop` | .choping | Chop RPG: tebang kayu dan material di hutan |
| `.nambang` | .menambang | Nambang RPG: coal, emas, diamond, dan tiketcoin |
| `.tambang` | — | Tambang RPG: mini-game sesi 51 area pertambangan |
| `.nebang` | .menebang | Nebang RPG: tebang kayu di hutan |
| `.berburu` | .hunt | Berburu RPG: buru 12 jenis hewan ke kandang |
| `.hunter` | — | Hunter RPG: lawan monster acak, menang atau mati |
| `.mancing` | .memancing, .fishing | Mancing RPG: mode emosi dan mode bertingkat |
| `.berkebun` | .berkebon | Berkebun RPG: tanam 5 bibit, panen buah |
| `.buah` | .listbuah, .fruits | Lihat stok buah RPG |

### Petualangan, Dungeon & Misi

| Perintah | Alias | Fungsi |
|---|---|---|
| `.adventure` | .petualang | Bertualang melawan monster Labirin Tempest (perlu pedang & armor, health minimal 80) |
| `.berpetualang` | — | Berpetualang ke area acak dan panen hadiah perjalanan |
| `.dungeon` | — | Masuki dungeon bersama sampai 4 pemain dan taklukkan ruangannya |
| `.misi` | .mission | Ambil misi berperingkat F sampai SSS dan selesaikan untuk exp, kristal dan permata |
| `.kuisquest` | .questgame | Kuis quest: jawab pertanyaan untuk exp dan kristal |

### Pertarungan & PvP

| Perintah | Alias | Fungsi |
|---|---|---|
| `.fightcentaur` | — | Adu pet Centaur melawan pemain lain di grup |
| `.fightgriffin` | — | Adu pet Griffin melawan pemain lain di grup |
| `.fightkucing` | — | Adu pet Kucing melawan pemain lain di grup |
| `.fightkyubi` | — | Adu pet Kyubi melawan pemain lain di grup |
| `.fightnaga` | — | Adu pet Naga melawan pemain lain di grup |
| `.fightphoenix` | .fightphonix | Adu pet Phoenix melawan pemain lain di grup |
| `.duel` | .dya, .dno | Tantang pemain lain berduel (terima dengan .dya, tolak dengan .dno) |
| `.bertarung` | .fight | Tantang pemain lain bertarung dengan taruhan yang disepakati dua pihak |
| `.berlatih` | — | Latih satu stat tempur naik 1 dengan biaya 10 stamina |
| `.attacktitan` | — | Serang para Titan dengan perlengkapan tempurmu |
| `.koboy` | — | Kejar dan tangkap penjahat dalam 5 langkah |
| `.werewolfrpg` | .warewolf | Permainan werewolf grup RPG (maksimal 3 pemain) |
| `.kill` | — | Aksi kill berhadiah besar dengan cooldown 7 hari |
| `.membunuh` | — | Bunuh pemain lain dan curi sebagian uangnya |
| `.hitman` | .bunuh | Misi hitman khusus level 10 ke atas: bayaran besar, warn naik 1 |
| `.buyattack` | — | Beli attack 25.000 per poin (batas beli 500) |
| `.buydefense` | — | Beli defense 25.000 per poin (batas beli 500) |
| `.buyspeed` | — | Beli speed 25.000 per poin (batas beli 500) |
| `.buystrength` | .buystrenght | Beli strength 25.000 per poin (batas beli 500) |
| `.selectskill` | .slectskill | Pilih class tempur yang memberi efek nyata di pertarungan |

### Toko, Crafting & Konsumsi

| Perintah | Alias | Fungsi |
|---|---|---|
| `.shop` | .toko, .buy, .sell, .beli, .jual | Toko RPG: beli & jual item, armor, limit, kupon |
| `.tokoikan` | .shopfish | Toko ikan RPG: beli & jual ikan |
| `.pasar` | — | Pasar RPG: jual ikan & hewan buruan |
| `.gacha` | .open | Buka crate RPG (pack 10/100/1000) |
| `.opencrate` | — | Buka crate RPG klasik (pack 1/10/100/1000, boxs, gardenboxs, cupon) |
| `.craft` | .crafting, .blacksmith, .chant | Crafting RPG: buat alat dari bahan |
| `.build` | .bangun, .upgd | Bangun bangunan RPG dari kayu & batu |
| `.upgradealat` | .uptool, .upgrade | Upgrade level alat RPG |
| `.repair` | .perbaiki | Perbaiki durability alat RPG |
| `.meracik` | .racik | Meracik ramuan, potion, string & lainnya |
| `.ramuan` | — | Beri ramuan ke pet untuk naik level |
| `.cook` | .masak | Masak makanan dari bahan mentah |
| `.eat` | .makan | Makan makanan untuk stamina/health |
| `.heal` | .use, .pakai | Heal memakai potion (+50 per potion) |
| `.buygift` | — | Beli kode gift untuk ditukar di .freegift |
| `.tokosenjata` | .gunshop, .buygun, .sellgun | Toko senjata RPG (money) |
| `.resto` | — | Restauran RPG: beli makanan jadi |
| `.dokter` | — | Mini-game dokter: tangani pasien |

### Pet

| Perintah | Alias | Fungsi |
|---|---|---|
| `.petshop` | .pet, .petstore, .adopt | Pet Shop RPG: adopsi & jual pet dengan Koin Tempest |
| `.feeding` | .feed | Beri makan pet RPG: naik exp, level, dan kekuatan battle |
| `.battlepet` | — | Adu pet RPG melawan pemain lain di grup (exp pet dibaca kekuatan) |

### Guild

| Perintah | Alias | Fungsi |
|---|---|---|
| `.guild` | — | Info guild RPG kamu |
| `.guildbuat` | .createguild | Buat guild RPG baru (10.000.000 Koin Tempest) |
| `.guildgabung` | .joinguild | Minta bergabung ke guild RPG (menunggu diterima owner/staff) |
| `.guildkeluar` | .guildleave | Keluar dari guild RPG |
| `.guildbubar` | .delguild | Bubarkan guild RPG (khusus owner guild) |
| `.guildinfo` | — | Info guild RPG pemain lain |
| `.myguild` | — | Info guild RPG kamu |
| `.guildlist` | — | Daftar guild RPG publik |
| `.guildstaff` | — | Atur staff guild RPG: tambah/hapus (owner) |
| `.guildpromote` | — | Promosikan anggota guild RPG menjadi staff (owner) |
| `.guilddemote` | — | Turunkan pangkat staff guild RPG (owner) |
| `.guildkick` | — | Keluarkan anggota dari guild RPG (owner/staff) |
| `.guildinvite` | — | Undang pemain ke guild RPG (owner) |
| `.guildaccept` | — | Terima permintaan bergabung ke guild RPG (owner/staff) |
| `.guilddecline` | — | Tolak permintaan bergabung atau undangan guild RPG |
| `.guildterimaundangan` | .guildinviteacc | Terima undangan guild RPG yang masuk ke kamu |
| `.guilddetail` | .guildinfoacc | Info detail guild kamu (khusus owner, cek anggota) |
| `.guildlistanggota` | .guildlistacc | Daftar guild RPG (khusus anggota guild) |
| `.guilddonate` | — | Donasi Koin Tempest ke kas guild RPG |
| `.guildserang` | .attackguild | Serang guild RPG lain secara acak: curi eliksir & harta |
| `.guildwar` | — | Deklarasikan perang ke guild RPG lain (owner, 50.000) |
| `.guildterimaperang` | .guildwaracc | Terima deklarasi perang guild RPG (owner) |
| `.guildwarpause` | — | Batalkan atau tolak deklarasi perang guild RPG (owner) |
| `.guildupgrade` | — | Upgrade level/atribut guild RPG (harga naik bertahap) |
| `.guildpanduan` | .tutorguild | Tutorial guild RPG |

### Kriminal & Hukum

| Perintah | Alias | Fungsi |
|---|---|---|
| `.merampok` | .rob, .robery | Merampok money pemain lain (maks 25.000, target minimal 50.000) |
| `.maling` | — | Maling bank RPG: 50.000-150.000, cooldown 7 hari |
| `.copet` | — | Mencopet di grup: money & exp kecil, stamina -20 |
| `.polisi` | — | Mini-game polisi dan pencuri RPG (khusus job polisi) |
| `.penjara` | — | Penjarakan pemain 1 jam (khusus pekerjaan polisi) |
| `.cekpenjara` | .checkjail, .cj, .jailstatus, .statuspenjara | Cek status dan sisa waktu penjara RPG |
| `.listpenjara` | .penjaralist | Daftar pemain yang dipenjara (khusus polisi) |
| `.bebaskan` | — | Bebaskan pemain dari penjara (khusus polisi) |
| `.bansos` | .korupsi | Korupsi bansos: +/-100.000, peluang 50/50, cooldown 1 jam |

### Judi

| Perintah | Alias | Fungsi |
|---|---|---|
| `.judi` | .bet | Judi roll melawan bot: peluang menang 45%, menang dibayar 2x taruhan |
| `.casino` | .csn | Casino roll melawan bot: peluang menang 45%, menang dibayar 2x taruhan |
| `.casinopvp` | .csnpvp | Duel casino antar pemain: dadu lebih besar mengambil pot 2x taruhan |
| `.slot` | .jackpot | Mesin slot 3 simbol: tiga sama dibayar 3x, dua sama taruhan kembali |
| `.coinflip` | .putarkoin | Tebak lempar koin atas/bawah dengan taruhan, tepat dibayar 2x taruhan |
| `.judipvp` | — | Taruhan antar pemain (money/diamond/emas/berlian): skor spin tertinggi mengambil taruhan |

### Panduan

| Perintah | Alias | Fungsi |
|---|---|---|
| `.tutorial` | .panduan | Tutorial & panduan game RPG Tempest |
---

*Rimuru Assistant v1.2.5 — RPG Tempest. Selamat bermain, dan semoga
gelar Tangan Kanan Raja Iblis jadi milikmu.*
