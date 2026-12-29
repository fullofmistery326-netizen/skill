---
name: riset-analisis-video-hd2d
description: Menganalisis video acuan bergaya HD-2D atau 2.5D stickman Shorts (seperti latar belakang, bayangan, air, tebing, gunung, hutan, desa, sawah, terowongan dan jendela neon hijau, gerakan karakter, kamera mengikuti gerakan, hembusan angin, alur cerita, subtitle, dan suara) serta menyusun paket produksi cerita baru yang lebih baik termasuk panduan render 1080x1920 untuk HP. Gunakan saat pengguna meminta riset, bedah gaya, prompt, naskah, atau pipeline pembuatan video Shorts HD-2D/2.5D.
---

# riset-analisis-video-hd2d

Skill acuan **100% terkunci** pada video referensi (`SnapVid.Net_...mp4`, durasi sekitar 60 detik, resolusi 720x1280) untuk mereplikasi gaya visual, kontinuitas peta dunia, rig karakter, properti, pencahayaan, kamera, transisi, subtitle, dan alur cerita **2.5D / HD-2D Stickman Shorts**.

## Kapan Digunakan

- Pengguna meminta analisis, bedah style, atau replikasi presisi video Shorts 2.5D/HD-2D stickman.
- Pengguna ingin membuat episode baru dengan identitas dunia, properti, bingkai neon hijau, tally mark, dan ritme yang sama persis.
- Pengguna membutuhkan prompt shot-by-shot, naskah VO, subtitle kata/frasa pendek, catatan SFX, dan render MP4 `1080x1920` untuk HP.

## Kontrak Kemiripan Wajib (Locked Visual DNA — Presisi Frame)

1. **Background & Peta Dunia (World Map):**
   - Gunung kerucut berkabut di latar jauh.
   - Air terjun putih di sisi kiri pada *establishing shot* dan tebing batu ber-strata abu-kebiruan dengan *outline* gelap tipis.
   - Sungai *turquoise* dengan buih putih; hutan pakis & kelapa; sawah terasering (kering/retak saat kemarau, hijau/panen saat terairi); desa beratap merah/cokelat.
2. **Aksen Neon Hijau & Tally Mark Persis:**
   - Bingkai **hijau neon** kuas/cat di mulut terowongan dan jendela tebing sebagai penanda progres galian & ventilasi.
   - **Tally mark putih di atas jendela batu** berupa **4 garis putih** (ditambah tanda silang/tally tambahan di sebelah kiri jendela) pada adegan akhir (`00:50`).
3. **Karakter & Properti Wajib:**
   - **Petani utama:** kepala putih bermata ekspresif, *caping* bambu, baju biru, **aksen kain merah/marun** di punggung/leher (bukan oranye terang), **linggis pelepah kayu**, keranjang anyaman, dan ember/katrol kayu saat menimba.
   - **Tetua/warga:** kepala putih, **peci hitam**, **jenggot putih**, **sarung kotak merah-putih** (3 tetua berjajar saat skeptis).
   - **Gubuk malam hari (`00:28–00:30`):** 4 pekerja tidur berderet di bawah **gubuk beratap kayu/anyaman di tepi tebing** dengan api unggun hangat di sampingnya dan papan/tanda *tally* hitam-putih di sisi kiri gubuk.
4. **Kamera, Gerakan & Transisi:**
   - *Look-ahead tracking*, *zoom-in* pelan, *tilt* naik ke gunung/air terjun, *pan* ke 3 tetua, *aerial/bird's-eye* desa & sawah, serta *tracking* menyusuri saluran air.
   - **Whip-pan / motion-blur swipe** singkat (150–350 ms) antar adegan; **dashed arrow** kuning di lantai gua untuk arah belokan.
   - *Secondary motion* pada pakis/daun, debu/batu jatuh, cipratan air, dan hujan rintik saat longsor.
5. **Subtitle & Suara:**
   - Narasi Bahasa Indonesia lugas (~60 detik), *subtitle* putih tebal ber-*outline* hitam di *safe zone* bawah-tengah (1–3 kata per *beat*, mengikuti rentang waktu pada tabel).
   - Lapisan SFX: angin, denting linggis, gemuruh air, *whoosh* transisi, api unggun, gema gua, hujan rintik.

## Langkah Kerja

1. **Cek dan audit referensi:** Pastikan video acuan berdurasi sekitar 60 detik dan beresolusi 720x1280. Catat posisi air terjun, *layer* Z-depth, warna kostum merah/marun, gubuk beratap kayu/anyaman + papan *tally* hitam-putih, 4 garis *tally* putih di atas jendela, dan bingkai neon hijau.
2. **Storyboard & Prompt Per Shot:** Gunakan *master anchor* yang sama di tiap *shot* (lihat `references/template-paket-produksi.md`) agar konsistensi terjaga.
3. **Naskah VO & Subtitle:** Sinkronkan kalimat pendek dengan tabel rentang waktu dan *beat* subtitle 1–3 kata, serta *SFX*.
4. **Render 1080x1920 untuk HP:** Ekspor MP4 berdurasi sekitar 60 detik, `9:16`, `30 fps`, `H.264 (libx264)`, `yuv420p`, `AAC 48kHz/192kbps`, `+faststart`:
   ```bash
   ffmpeg -i input_video.mp4 -i voice_over.mp3 -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2,fps=30,format=yuv420p" -c:v libx264 -crf 18 -preset slow -c:a aac -b:a 192k -movflags +faststart output_1080x1920.mp4
   ```
5. **Bandingkan dan perbaiki:** Sebelum upload, bandingkan hasil render dengan video acuan frame demi frame pada timestamp yang sama (samakan skala tampilan untuk perbandingan). Identifikasi selisih visual, kontinuitas, gerak kamera, subtitle, dan audio; perbaiki lalu render ulang dan bandingkan lagi sampai sesuai.
6. **Validasi Pra-Upload:** Pastikan durasi hasil sekitar 60 detik dan resolusi 1080x1920; cek tidak ada *flip* air terjun, warna aksen petani tetap merah/marun, gubuk malam memakai atap kayu/anyaman + papan *tally* hitam-putih, 4 garis *tally* putih muncul di akhir, dan *subtitle* bebas dari UI Shorts/Reels/TikTok.

## Aset dan Referensi Wajib (Gabungan v3 + v4)

Skill ini wajib memakai aset visual dari v3, bukan hanya teks:

- `assets/contact-sheet-60s.jpg` — lembar kontak frame video acuan 60 detik.
- `assets/frame-2s.jpg`, `assets/frame-8s.jpg`, `assets/frame-14s.jpg`, `assets/frame-20s.jpg`, `assets/frame-28s.jpg`, `assets/frame-38s.jpg`, `assets/frame-45s.jpg`, `assets/frame-55s.jpg` — frame acuan per timestamp.
- `assets/tekstur-tebing.jpg` — tekstur tebing batu berstrata.
- `assets/tekstur-air.jpg` — tekstur air dan sungai turquoise.
- `assets/tekstur-desa-sawah.jpg` — tekstur desa atap merah dan sawah terasering.
- `references/map-palet-kamera.md` — peta dunia, palet warna, layer kedalaman, dan timing kamera.
- `references/tekstur.md` — aturan tekstur harus mirip referensi.
- `references/template-paket-produksi.md` — master anchor dan tabel beat produksi.

Sebelum render, buka frame acuan dan crop tekstur di atas. Sesudah render, bandingkan hasil dengan frame acuan pada timestamp yang sama, perbaiki selisih tekstur, warna, kamera, subtitle, dan audio, lalu render ulang sebelum upload.
