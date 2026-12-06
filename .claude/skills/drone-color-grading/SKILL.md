---
name: drone-color-grading
description: Gred warna footage drone; tukar D-Log/D-Log M/HLG ke Rec.709 guna LUT rasmi DJI, padankan warna antara klip, dan beri look ikut genre (travel, real estate, wedding, malam). Alat percuma DaVinci Resolve dan ffmpeg.
---

# Gred Warna Drone

Urutan: (1) baiki/denoise → (2) normalisasi ke Rec.709 → (3) padankan klip → (4) look kreatif → (5) semak di skrin telefon.

## 1. Log/HLG ke Rec.709
- **LUT rasmi DJI**: muat turun dari laman sokongan/muat turun DJI untuk model drone anda (contoh `D-Log M to Rec.709`). Simpan dalam `luts/`.
- ffmpeg:
```bash
ffmpeg -i in.mp4 -vf "lut3d=file=luts/DJI_DLogM_to_Rec709.cube" -c:v libx264 -crf 16 -pix_fmt yuv420p -c:a copy r709.mp4
```
- HLG ke SDR (perlu ffmpeg dengan zimg):
```bash
ffmpeg -i hlg.mp4 -vf "zscale=t=linear:npl=100,format=gbrpf32le,zscale=p=bt709,tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p" -c:v libx264 -crf 16 sdr.mp4
```
- Resolve: Color page → node 1 Color Space Transform (atau LUT DJI) → node lain untuk pembetulan. Jangan gred sebelum transform.
- Footage **Normal** tak perlu LUT log; terus ke langkah 3.

Kalau LUT terlalu keras, kurangkan: Resolve Key Output Gain ~0.7-0.8; ffmpeg guna `split` + `blend=all_opacity=0.7`.

## 2. Pembetulan asas (sebelum look)
Exposure dan white balance dahulu, kemudian kontras, kemudian saturasi. Guna scopes (Waveform, Parade, Vectorscope): putih bawah 100 IRE, hitam tidak tenggelam, langit biru tanpa band.
ffmpeg pembetulan ringan:
```bash
-vf "eq=contrast=1.05:brightness=0.01:saturation=1.1,colorbalance=rs=-0.02:bs=0.02"
```

## 3. Padankan klip
Pilih satu klip "hero", padankan klip lain kepadanya. Resolve: klik kanan klip hero → Shot Match, kemudian halusi; atau salin grade (Ctrl+C / Ctrl+V node). Fokus pada white balance dan warna langit/air supaya konsisten.

## 4. Look ikut genre
| Genre | Look | Panduan |
|---|---|---|
| Travel | Hangat, saturasi sederhana tinggi, teal-oren ringan | Langit/air ke teal, kulit/tanah ke oren; jangan saturasi lebih 1.2 |
| Real estate | Natural, bersih, terang | Putih neutral, garis menegak lurus, shadow diangkat sedikit, rumput hijau segar tapi realistik, tiada look kreatif berat |
| Wedding | Lembut, hangat, pastel | Kontras rendah, highlight lembut, hijau dinyahtepu sedikit, kulit cantik |
| Malam | Hitam bersih, lampu kaya | Denoise dahulu, jangan angkat shadow (noise naik), WB 3800-4500K, lampu oren vs langit biru |

## 5. Semakan
Tonton di telefon dan laptop. Periksa banding warna langit, kulit, dan bahawa klip bersebelahan tidak "melompat" warna.
