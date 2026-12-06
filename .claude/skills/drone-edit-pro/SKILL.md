---
name: drone-edit-pro
description: Skill induk untuk edit video drone gaya editor pro (BM/EN). Mula di sini untuk apa-apa permintaan edit footage drone; ia pandu aliran kerja 7 langkah dan panggil skill drone lain mengikut langkah. Semua alat percuma.
---

# Drone Edit Pro (skill induk)

Guna skill ini dahulu bila user minta edit, gred warna, susun atau eksport video drone. Ia tentukan langkah, kemudian rujuk skill khusus.

## Aliran kerja 7 langkah

| Langkah | Apa dibuat | Skill |
|---|---|---|
| 0 | Tiada footage? Dapatkan stok drone 4K atau jana guna AI | `drone-free-footage` |
| 1 | Prep: backup, proxy, semak profil warna (Normal / D-Log / D-Log M / HLG), pilih klip terbaik | `drone-footage-prep` |
| 2 | Baiki: horizon, stabil, jello, flicker, noise, slow-mo, speed ramp, hyperlapse | `drone-stabilize-and-fix` |
| 3 | Gred warna: log ke Rec.709, padankan klip, look ikut genre | `drone-color-grading` |
| 4 | Cerita: jenis shot, struktur, hook 3 saat, cut ikut beat | `drone-cinematic-storytelling` |
| 5 | Bunyi: buang propeller, muzik, ambien, SFX, -14 LUFS | `drone-sound-design` |
| 6 | Eksport: YouTube 4K + Reels/TikTok 9:16, semakan akhir | `drone-export-delivery` |

Langkah 2 sebelum 3: stabilkan dahulu supaya crop/zoom tidak ubah gred. Denoise sebelum gred (terutama footage malam).

## Mula setiap projek dengan soalan ini (tanya hanya yang belum jelas)
1. Genre: travel, real estate, wedding, malam, lain-lain?
2. Platform: YouTube 16:9, Reels/TikTok/Shorts 9:16, atau kedua-dua?
3. Tempoh sasaran (contoh 30 s, 60 s, 3 min)?
4. Footage: model drone, resolusi/fps, profil warna? (Kalau tak tahu, jalankan `ffprobe` dalam `drone-footage-prep`.)
5. Alat: ffmpeg sahaja (automatik), DaVinci Resolve (percuma), atau CapCut?
6. Ada suara/voiceover? Kalau ada, subtitle ikut gaya subtitle tetap dalam `CLAUDE.md`.

## Alat percuma (tiada default, pilih ikut tugas)
- **ffmpeg / ffprobe**: automasi, batch, proxy, stabil, LUT, loudness, eksport. Boleh dijalankan terus oleh Claude.
- **DaVinci Resolve (versi percuma)**: gred warna, speed ramp, edit penuh. User jalankan sendiri; Claude beri langkah dan nilai.
- **Gyroflow**: stabil guna data gyro (DJI tertentu).
- **CapCut**: edit pantas 9:16, auto beat, template.

## Output yang dihantar
- Pelan edit ringkas (jadual langkah + alat).
- Arahan ffmpeg yang boleh terus dijalankan, atau langkah Resolve/CapCut bertitik.
- Senarai semak akhir dari `drone-export-delivery`.

## Peraturan
- Jangan tulis ganti fail asal; output ke folder `export/` atau `work/`.
- Sebut lesen bila guna footage stok/AI (lihat `drone-free-footage`).
- Ingatkan user tentang peraturan terbang (contoh CAAM di Malaysia) bila mereka rancang rakaman sendiri.
