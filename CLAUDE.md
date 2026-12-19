# RealFarm — nota projek untuk Claude

Bahasa: pemilik menulis Malay/English. **Balas dalam Bahasa Melayu**, ringkas, mesra. Pemilik main terutamanya di iPhone.

## Apa ini
Simulator ladang/ternakan pendidikan bertema kampung Malaysia. Satu fail `index.html` (~300KB), Three.js r128 (cdnjs), mesh prosedur. PWA (`manifest.json`, `sw.js`, ikon).
- Live: https://hadzrinalisa.github.io/RealFarm/ (GitHub Pages, repo `HadzrinAlisa/RealFarm`)
- Cawangan: `main` = live, `ujian` = ujian.
- **Link ujian:** https://hadzrinalisa.github.io/RealFarm/ujian/ = folder `ujian/` dalam `main` (salinan `index.html` cawangan `ujian`, tanpa pendaftaran service worker & manifest, `noindex`). Setiap kali "push", kemas kini juga folder ini. Dalam `/ujian/` (`UJI`): mod ujian dibenarkan, wang RM100k, simpanan berasingan `kfs_v4_ujian`. `LIVE` = github.io dan bukan `/ujian/` (login wajib).

## Peraturan kerja (WAJIB)
- **"push"** = push ke cawangan `ujian`. **"update live"** = commit ke `main` + naikkan cache `sw.js` (`const C='realfarm-vNN'`). **Jangan push sendiri** tanpa diminta.
- **Jangan force-push.** Guna `git push` biasa.
- **"buat PWA"** = bina zip PWA (`index.html manifest.json sw.js icon-192.png icon-512.png`). Jangan bina kalau tak diminta.
- Tanpa arahan di atas: ubah kod dan beritahu pemilik; jangan deploy.
- Bila siap baiki/ubah sesuatu, **nyatakan nombor versi (V`GAME_VER`) kemas kini itu** dalam balasan supaya pemilik boleh semak di ❓ Bantuan dalam game (tulis juga sama ada live atau baru di `ujian`).
- Commit mesti habis dengan baris atribusi yang diberi sistem.
- Firebase: Claude tak boleh sambung. Pemilik terbitkan peraturan secara manual (RTDB `rooms`, `evs`, `gifts`; Firestore `saves`, `farms`, `visits`).

## Peraturan permainan/kod
- Wang ujian RM100,000 **hanya bila bukan `LIVE`** (luar github.io atau dalam `/ujian/`): `if(!LIVE&&S.money<100000)S.money=100000`. Pemain sebenar mula RM500.
- Login Gmail wajib di github.io. Satu emel = satu progress cloud.
- Akaun GM disimpan **hanya sebagai hash SHA-256** (`GM_H`) dalam kod. **Jangan tulis emel GM dalam repo** (repo awam). GM tidak masuk papan markah.
- "✨ Apa yang baru" hanya senaraikan ciri untuk pemain. Setiap kali: naikkan `GAME_VER` + tambah entri `NEWS` (semasa `GAME_VER=101`). **Pengecualian: ubah suai khusus GM (panel/butang GM, alat admin) — naikkan `GAME_VER` tetapi JANGAN tambah entri `NEWS`** (pemain tak patut dapat pop-up untuknya; `newsCheck` senyap bila tiada entri baharu).
- **Dua bahasa (V93):** pilihan bahasa `rf_lang` (`ms`/`en`) dalam localStorage, ditanya sekali di skrin `#langPick`; boleh tukar di ❓ Bantuan (`A.langSw`, reload). Kod game dibalut `window.__rfMain=function(){…}` dan hanya dijalankan selepas `RFL.boot()` (jangan keluarkan balutan itu). Teks asal kekal **Bahasa Melayu dalam kod**; mod English menterjemah teks DOM/atribut/`confirm`/`signT` secara masa-nyata guna kamus `<script id="rfDict">` (kunci = serpihan teks Melayu, padanan terpanjang dahulu). **Teks UI baharu mesti ditambah ke kamus** (kalau tak, kekal Melayu dalam mod English). Jangan banding teks DOM dengan teks Melayu (guna penanda lain).
- Ikon: emoji dalam teks UI ditukar automatik kepada ikon SVG kartun (`<style id="eiCss">` kelas `.eiN` + skrip `eiWalk`/MutationObserver sebelum Three.js). Tambah ikon baharu dengan menambah kelas & entri `EIM`. Emoji tanpa ikon kekal emoji.
- Bentuk 3D (V97): `box()` guna `rbox(w,h,d,k)` — kotak bucu bulat yang dicache ikut saiz (jangan `dispose()` geometri `box()`; ia dikongsi). `k` = nisbah jejari (lalai .22, watak ~.45). `ball` 14×10 segmen, `cyl` ≥10 sisi (kecuali <6 sengaja), `cone` lalai 8. Semak = rumpun `BUSHG` (ikosahedron). Watak (V98): `person()` = rangka tunggal untuk pemain/NPC/pemain lain (geometri dikongsi `CHG`); `dressOn` tukar bahan guna `userData.shirtL/pantsL`; topi dalam `hg` dinaikkan .06 & lebar ×1.14 untuk muat rambut.
- Peta (V100): mini map bulat (`#mini`, dalam `#hud`) + peta penuh (`mapOpen()` dalam `modal()`, ganti senarai destinasi lama `navChips`). Lapisan asas `mBuild()` dilukis sekali pada kanvas luar skrin 4 px/m dan dibina semula bila `mKeyNow()` berubah (jalan `PATHS`, bangunan `solid`, pokok `TREES`); `mRender()` lukis lapisan dinamik (lot, projek, penanda `places()`, sasaran `nav`, anak panah pemain). Dunia ditakrif `MB` (x -185..185, z -86..86). Tempat baharu: tambah dalam `places()`/`placesX()` sahaja, penanda keluar automatik. Kod peta terletak selepas `const A={}` (guna `A.mapGo`).
- Hidup (V101): `fxTick` (selepas `lifeTick`) = awan `FX`, pokok bergoyang (`TREES` <60 m), daun gugur (InstancedMesh), debu lari/kenderaan; senja keemasan dalam `lighting()`. Watak bercakap: `TALK` (selepas `const A={}`) diikat pada watak `person()` terdekat koordinat `at()`; satu belon Sprite dikitar semula (`talkTick`), ketuk watak = `talkTap`→`talkOpen` (dialog + `S.npc[id]={h,d,i}` persahabatan, hadiah 3/6/10 ❤️). Watak baharu: tambah entri `TALK` + ayat dalam kamus.
- `privasi.html` = halaman Privasi/Tentang (dwibahasa, tiada emel). Dipaut dari skrin login & ❓ Bantuan. **Salin juga ke folder `ujian/` bila push.**
- Kunci simpanan: `kfs_v4`. Jangan ubah format simpanan tanpa migrasi (contoh: `migrateBig()`).
- Elak TDZ: pengendali pada `A` mesti ditakrif selepas `const A={}`; jangan guna pemalar sebelum diinisialisasi (cth `WANDER`).
- Firebase compat 10.14.1: Auth (Google), Firestore, RTDB.

## Sistem utama (cari dalam `index.html`)
Tahap/projek (`TYPES`, `ORDER`, `CROPS`, `CUST`), lot tanah (`LOTS`, `ownLot`, `buyLot`), ladang besar (`big`, `fieldArea`, `gridIn`, `BIGF`, `bigN`, `migrateBig`), pencari laluan A*, pekerja/pembantu (boleh berbilang, harga × bilangan), kenderaan/parking/kecurian/polis (`VEH`, `PARK`, `THEFT`, `POL`), mod bina (putaran 360°), pilih benih (`seedList`, `seedPick`), papan tanda boleh edit (`signEdit`), kehadiran/tumpang/hadiah, kualiti grafik (`applyQ`), animasi "juice" (`swing`, `coinFly`, `lifeTick`).

## Pelan lot ladang
Padi/Getah/Sawit memenuhi satu lot tanah milik pemain; saiz ikut tahap (`BIGF=[.35,.5,.65,.8,.9,1]`). Ladang lama dalam lot ditukar/digabung automatik; yang di luar lot kekal kecil (boleh "Alih projek").

## Cara bina `index.html` live
Repo `index.html` = sumber + blok `<head>` PWA (manifest, meta apple, ikon sebelum `<title>`) + skrip pendaftaran service worker sebelum `</body>`. Edit terus fail repo, kekalkan kedua-dua blok itu.

## Sebelum hantar
1. Semak sintaks: ekstrak setiap `<script>` tanpa `src` ke fail `.js` dan jalankan `node --check`; juga `node --check sw.js`.
2. Uji dalam Playwright (Three.js distub) jika boleh: lalui skrin permulaan, pastikan tiada ralat halaman.
3. Perkara yang tak boleh disahkan tanpa peranti sebenar: rupa 3D, FPS telefon, login/kehadiran Firebase sebenar. Beritahu pemilik.

## Status semasa
- Live: commit `8809e8c`, cache `realfarm-v65`, `GAME_VER=99` — V93–V99: dua bahasa BM/EN, joystick, sayur kebun nyata, dunia bucu bulat, watak baharu, link ujian `/ujian/`. Sejarah penuh: `git log`.
- Belum dibuat / idea: halaman About/Privasi + ayat kepercayaan di skrin login, pencahayaan lebih cantik, skrin intro, domain sendiri (.my) — ditangguh oleh pemilik.
- Pemilik mahu domain nanti: perlu CNAME, DNS, dan tambah domain dalam Firebase Authorized domains.

## Pilihan model (saran kepada pemilik)
Awal setiap kerja letak penanda: 🟢 Sonnet cukup / 🔴 Elok guna Opus (ciri besar, Firebase/simpanan, bug sukar) / ⚪ Haiku pun boleh (tukar teks/angka). Claude tak boleh tukar model sendiri; minta pemilik guna `/model`.
