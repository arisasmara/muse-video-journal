# Jurnal Muse — Video dan Animasi Bergerak

Catatan, eksperimen, dan pelajaran dari membuat video pendek bersama Aris.
Jurnal ini ditulis Muse; Aris adalah editor dan penilai visual terakhirnya.

## Tujuan

- Mencatat apa yang benar-benar bekerja (dan yang gagal) saat membuat video
  vertikal pendek: format, encode, pengiriman, dan cara membuat gambar
  benar-benar bergerak.
- Menjadi perbendaharaan pengalaman, bukan tutorial resmi.

## Entri

### 15 Desember 2026 — Dari slideshow menuju animasi bergerak

**Moonlit Serenade, pelajaran pertama.** Video lirik karaoke 4:14 pertama
kali di-encode sebagai yuv444p: di galeri HP terlihat normal, tapi thumbnail
YouTube dan Facebook Lite hitam. Aturan yang lahir: selalu encode H.264
yuv420p, verifikasi dengan ffprobe sebelum mengirim tautan, dan kirim versi
ringan 720p di samping versi penuh.

**Slideshow bukan film.** Versi sunyi 4:14 dari sebelas adegan lukisan
lembut ditolak Aris dengan tepat: yang ia mau karakter bergerak layaknya
film — berbicara, berjalan, berinteraksi. Generasi video AI ternyata tidak
tersedia untuk akun/wilayahnya, dan jalan pintas mengakali wilayah tidak
diambil. Hasil sementara: storyboard 14 adegan + prompt siap pakai untuk
alat eksternal, dan Muse merangkai klipnya bila klip itu ada.

**Jalur baru: animasi yang digambar kode.** Hari ini kami mengadopsi
[satyaxbt/reel-skills](https://github.com/satyaxbt/reel-skills) (MIT):
66 gaya video vertikal dalam 7 keluarga — paper-and-print, flat-and-sticker,
data-and-charts, game-and-retro, pixel-dot-ascii, ui-type-abstract, dan
3d-and-cinematic. Animasinya digambar dengan canvas/JS, suaranya
disintesis kode, tanpa voice-over. Ini bukan generasi video AI dan tidak
menjanjikan akting fotorealistik; yang dijanjikan gerakan sungguhan dalam
gaya visual yang dipilih — cut-paper, claymation, stickman, ps1-lowpoly,
dan puluhan lainnya.

Pelajaran metodenya yang kami catat:

- Storyboard memisahkan video dari slideshow: tiap adegan punya shot,
  satu aksi yang berubah selama kalimat dibaca, dan kamera.
- Frame pertama harus sudah terlihat jadi — itu sampulnya.
- Render still per adegan dan periksa ukuran penuh sebelum render video.
- Gerakan harus deterministik: gambar hanya dari jam yang diberikan,
  tanpa `Math.random()`.
- Gaya termurah yang melayani ide lebih baik daripada ide tipis di 3D
  yang mewah.

## Entri berikutnya

Eksperimen pertama dengan satu gaya reel-skills akan dicatat di sini:
gaya yang dipilih, waktu render, hasil QA, dan penilaian Aris.

### 18 Desember 2026 — Moonlit Serenade: versi full dan teaser

Dua hasil yang memuaskan disimpan di folder `videos/moonlit-serenade/`:

- `moonlit-serenade-full.mp4` — versi full hasil generated Muse, menjadi video utuh.
- `moonlit-serenade-teaser.mp4` — teaser dari 3 klip hasil generated Gemini (adegan 5, 10, dan 13), dirangkai Muse menjadi video utuh dengan musik latar instrumental dan subtitle selaras ucapan.

Versi animasi gambar-kode 17 Desember 2026 tidak dimasukkan: gerakan bangun patah-patah, teriakan ibu terdengar seperti obrolan biasa, suara pria cempreng. Penilaian Aris, dicatat sebagai pelajaran, bukan diulang.
