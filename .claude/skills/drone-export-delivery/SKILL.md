---
name: drone-export-delivery
description: Eksport video drone untuk YouTube 4K (16:9) dan Reels/TikTok/Shorts (9:16) dengan tetapan bitrate betul, buat versi crop menegak, thumbnail, dan jalankan semakan akhir sebelum muat naik. Alat percuma ffmpeg.
---

# Eksport & Penghantaran Drone

## YouTube 4K (16:9)
```bash
ffmpeg -i master.mov -c:v libx264 -preset slow -crf 17 -profile:v high -pix_fmt yuv420p \
 -vf "scale=3840:2160:flags=lanczos" -c:a aac -b:a 320k -ar 48000 -movflags +faststart youtube_4k.mp4
```
Kekalkan fps asal (24/25/30). Sumber 2.7K/1080p? Upscale ke 4K tetap membantu YouTube beri codec kualiti lebih tinggi (VP9/AV1).
Versi H.265 lebih kecil: `-c:v libx265 -crf 20 -tag:v hvc1`.

## Reels / TikTok / Shorts (9:16)
Crop tengah dari 16:9:
```bash
ffmpeg -i master.mov -vf "crop=ih*9/16:ih,scale=1080:1920:flags=lanczos" -r 30 \
 -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p -c:a aac -b:a 256k -movflags +faststart reels.mp4
```
Tukar posisi crop (contoh ikut subjek di kiri): `crop=ih*9/16:ih:x=iw*0.2:y=0`.
Lebih baik: susun semula dalam Resolve/CapCut pada timeline 1080x1920 dan keyframe posisi supaya subjek kekal dalam bingkai.
Safe zone: jauhkan teks dari 220 px bawah dan 150 px atas (UI aplikasi). Had tempoh tiap platform berubah; semak semasa muat naik.

## Thumbnail
```bash
ffmpeg -ss 00:00:12 -i youtube_4k.mp4 -frames:v 1 -q:v 2 thumb.jpg
```
Tambah tajuk pendek (3-5 perkataan), teks besar kontras tinggi, pilih bingkai paling dramatik.

## Semakan akhir
- [ ] Horizon lurus, tiada sentakan/jello ketara
- [ ] Warna konsisten antara klip, langit tiada banding
- [ ] Hook dalam 3 s pertama, tiada bingkai hitam di awal/akhir
- [ ] Audio -14 LUFS, true peak di bawah -1 dB, tiada bunyi propeller
- [ ] Subtitle (jika ada suara) ikut gaya subtitle tetap dalam `CLAUDE.md`, dalam safe zone
- [ ] Resolusi/fps/aspek betul (`ffprobe` fail eksport)
- [ ] Lesen muzik & stok dicatat dalam `sources.txt`
- [ ] Tonton penuh sekali di telefon sebelum muat naik

Semak fail:
```bash
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,bit_rate -of default=nw=1 youtube_4k.mp4
```
