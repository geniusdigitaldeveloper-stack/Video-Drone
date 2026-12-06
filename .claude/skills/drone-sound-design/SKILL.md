---
name: drone-sound-design
description: Reka bunyi untuk video drone; buang bunyi propeller, pilih muzik percuma, tambah bunyi latar (angin, ombak, bandar) dan SFX whoosh, campur dan normalkan ke -14 LUFS. Alat percuma ffmpeg dan YouTube Audio Library.
---

# Reka Bunyi Drone

## 1. Bunyi propeller
Audio dari drone hampir selalu bunyi kipas sahaja. Cara terbaik: **buang terus** dan bina semula.
```bash
ffmpeg -i in.mp4 -c:v copy -an senyap.mp4
```
Kalau perlu simpan sedikit (contoh drone kecil dengan audio luar), cuba kurangkan:
```bash
ffmpeg -i in.mp4 -af "highpass=f=120,lowpass=f=8000,afftdn=nf=-25" -c:v copy kurang.mp4
```

## 2. Muzik percuma
- **YouTube Audio Library** (YouTube Studio → Audio Library): selamat untuk YouTube; semak lajur atribusi.
- Pixabay Music, Mixkit Music: lesen percuma (semak syarat).
- Catat tajuk + lesen dalam `sources.txt`.
Pilih ikut genre: travel = upbeat/indie/epic; real estate = korporat lembut/ambient; wedding = piano/strings; malam = synth/lo-fi.

## 3. Bunyi latar & SFX
Bunyi latar (ambience) jadikan shot terasa "hidup": angin tinggi, ombak, hutan, bandar. SFX: whoosh pada peralihan/speed ramp, riser sebelum drop, impact pada reveal. Sumber percuma: Pixabay Sound Effects, Mixkit SFX, Freesound (pilih CC0).
Jangan letak SFX pada setiap cut; pilih momen penting.

## 4. Campuran (mix)
Tahap kasar: muzik -18 hingga -14 dB relatif, ambience 10-15 dB di bawah muzik, SFX menonjol seketika. Kalau ada suara/voiceover, duck muzik 12-18 dB semasa suara (`sidechaincompress`).
```bash
ffmpeg -i video.mp4 -i muzik.mp3 -i angin.wav -filter_complex \
"[1:a]volume=1.0,afade=t=out:st=55:d=5[m];[2:a]volume=0.25[a];[m][a]amix=inputs=2:duration=first:normalize=0[mix]" \
-map 0:v -map "[mix]" -c:v copy -c:a aac -b:a 320k -shortest mixed.mp4
```

## 5. Normalkan -14 LUFS (YouTube/Reels/TikTok)
```bash
ffmpeg -i mixed.mp4 -af "loudnorm=I=-14:TP=-1.5:LRA=11" -c:v copy -c:a aac -b:a 320k final_audio.mp4
```
Semak: `ffmpeg -i final_audio.mp4 -af ebur128 -f null - 2>&1 | tail -12`

Kalau video ada suara user bercakap, subtitle wajib ikut gaya subtitle tetap dalam `CLAUDE.md`.
