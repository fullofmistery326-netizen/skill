# Referensi Dalam v2 — Map, Palet, Kamera, Timing

Sumber: analisis frame-per-detik video acuan 60 detik 720x1280 30fps. Frame kunci ada di assets/ (frame-2s, 8s, 14s, 20s, 28s, 38s, 45s, 55s, contact-sheet-60s.jpg). WAJIB lihat frame itu sebelum produksi; kunci komposisi dari frame, jangan mengarang posisi.

## Palet dominan terukur dari frame
- Batu/tebing abu gelap: #393736, #1B2429, #77766B, #575953
- Tanah/kayu cokelat: #9B8E75, #6D5D4E, #8B7A64, #CEC7AF
- Hutan/lumut hijau redup: #41504B, #5C7268, #88AC9D
- Air turquoise redup: #5E8C91 (versi terang sungai: turquoise cerah di permukaan kena matahari)
- Aksen: hijau neon bingkai terowongan/jendela, oranye syal petani, biru baju petani, merah atap desa & sarung kotak warga tua, putih subtitle outline hitam.
Catatan: warna acuan cenderung redup/syahdu, bukan neon jenuh penuh; neon hanya di bingkai hijau.

## Koordinat map (frame vertikal 9:16, x 0=kiri 100=kanan, y 0=atas 100=bawah)
- Air terjun: x 0-25, jatuh dari y 25 ke y 75, sungai turquoise di y 70-90 mengalir ke kanan-bawah.
- Tebing batu besar: x 45-100, y 15-85, strata miring, lumut/pakis di celah.
- Terowongan neon hijau: mulut gua di tebing x 55-80, y 35-55. Jendela neon: persegi kecil tersebar di dinding tebing, total cerita 15.
- Gunung jauh: x 0-60, y 5-30, siluet biru-hijau berkabut. Langit+awan: y 0-25.
- Hutan tropis: x 0-45 dan kaki tebing, pohon palem/kelapa, pakis foreground bawah.
- Desa: rumah atap merah x 10-70, sawah petak y 55-95, saluran air biru berkelok dari tebing ke sawah.
- Karakter utama di tepi tebing x 40-65, y 45-70, ukuran sekitar 25-35% tinggi frame saat close, 8-12% saat aerial.
- Subtitle: tengah, y 78-88, zona aman dari UI.

## Layer kedalaman (Z, belakang ke depan)
1 langit+awan bergerak lambat, 2 gunung kabut, 3 hutan jauh, 4 tebing+neon, 5 air terjun/sungai (UV scroll), 6 desa/sawah, 7 karakter rig + bayangan, 8 foreground daun/pakis tertiup angin (parallax tercepat).

## Timing kamera per adegan
- 0-6s hook: zoom-in pelan ke petani di tebing, whip-pan ke gua neon.
- 6-10s masalah: aerial desa kering, pan tanah retak, close warga tua pegang padi.
- 10-16s air rendah: tracking ember turun tali ke sungai, tilt naik tebing.
- 16-22s ide: pan dari air terjun atas ke sawah, petani menunjuk.
- 22-25s penolakan: close warga tua tangan di pinggang, geleng.
- 25-35s kerja: montage ayun linggis dua ujung, malam api unggun, siang lagi, jalur belok.
- 35-42s jendela: pan menyusuri jendela neon satu-satu, batu dibuang, udara masuk.
- 42-49s hasil: air menyembur, tracking saluran ke desa, aerial sawah hijau, warga angkat padi.
- 49-60s moral: hujan/long sor, masuk lewat jendela, pull-back siluet, daun tertiup angin.
Transisi antar adegan: whip-pan blur 3-5 frame. Kamera selalu bergerak halus mengikuti aksi, look-ahead + damping, tidak diam kaku.

## Angin & hidup
Satu arah angin konsisten per adegan: daun/rumput/pakis melengkung dari pangkal, awan drifting, debu/partikel kecil, permukaan air berkilau bergerak, api unggun berkedip. Foreground bergerak lebih cepat dari background (parallax).

## Checklist mirip 100% gaya
Air terjun tetap kiri, tebing tetap kanan, neon hijau hanya bingkai, palet redup di atas, karakter sama (caping biru syal oranye linggis kayu; peci jenggot sarung kotak merah), subtitle kata-per-kata, kamera tidak diam, render 1080x1920 H.264 yuv420p AAC faststart.
