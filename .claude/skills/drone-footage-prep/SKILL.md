---
name: drone-footage-prep
description: Sediakan footage drone sebelum edit; backup 3-2-1, susun folder, buat proxy, semak profil warna (Normal, D-Log, D-Log M, HLG) dan spesifikasi guna ffprobe, dan pilih klip terbaik dengan contact sheet. Alat percuma ffmpeg/ffprobe.
---

# Prep Footage Drone

## 1. Backup dahulu (3-2-1)
3 salinan, 2 media berbeza, 1 di luar lokasi (cloud/drive lain). Jangan format kad SD sebelum backup disahkan.

Struktur folder projek:
```
projek/
  01_raw/        # fail asal, jangan ubah
  02_proxy/
  03_work/       # fail stabil/denoise
  04_audio/
  05_export/
  sources.txt    # lesen stok/muzik
```

## 2. Semak spesifikasi & profil warna
```bash
for f in 01_raw/*.MP4; do echo "== $f"; ffprobe -v error -select_streams v:0 \
 -show_entries stream=codec_name,width,height,r_frame_rate,bit_rate,pix_fmt,color_transfer,color_primaries,color_space \
 -of default=nw=1 "$f"; done
```
Baca hasil:
- `color_transfer=arib-std-b67` → **HLG**.
- `pix_fmt=yuv420p10le` + imej nampak kelabu/pudar → kemungkinan **D-Log / D-Log M** (DJI kadang-kadang tag bt709 juga; sahkan dengan tetapan drone atau rupa footage).
- `yuv420p` 8-bit dan warna normal → **Normal** (tak perlu LUT log).
- `r_frame_rate` 50/60/100/120 → boleh jadi slow-mo (lihat `drone-stabilize-and-fix`).

## 3. Proxy (edit laju di laptop lemah)
DJI sudah rakam fail `.LRF` (resolusi rendah) di sebelah fail asal; boleh salin dan tukar sambungan ke `.mp4` sebagai proxy. Atau buat sendiri:
```bash
mkdir -p 02_proxy; for f in 01_raw/*.MP4; do ffmpeg -n -i "$f" -vf scale=-2:720 \
 -c:v libx264 -preset veryfast -crf 23 -g 12 -c:a aac -b:a 128k "02_proxy/$(basename "${f%.*}").mp4"; done
```
DaVinci Resolve: klik kanan klip → Generate Proxy Media.

## 4. Pilih klip terbaik
Contact sheet (1 bingkai setiap 5 s):
```bash
ffmpeg -i klip.MP4 -vf "fps=1/5,scale=320:-1,tile=6x5" -frames:v 1 sheet.jpg
```
Kriteria pilih: gerakan lancar tanpa sentak, horizon lurus atau boleh dibaiki, cahaya baik (golden/blue hour), ada subjek jelas, permulaan dan akhir shot bersih. Tanda klip sebagai A (wajib), B (sokongan), C (buang). Catat masa in/out terbaik.

Fail `.SRT` DJI mengandungi telemetri (ketinggian, GPS, ISO); berguna untuk overlay data atau semak tetapan.
