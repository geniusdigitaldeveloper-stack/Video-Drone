---
name: drone-stabilize-and-fix
description: Baiki masalah teknikal footage drone; luruskan horizon, stabilkan gegaran, kurangkan jello, flicker dan noise, buat slow-mo, speed ramp dan hyperlapse. Alat percuma ffmpeg (vidstab), Gyroflow, DaVinci Resolve.
---

# Stabil & Baiki Footage Drone

Buat langkah ini sebelum gred warna. Uji pada klip 5 s dahulu sebelum batch.

## Horizon senget
```bash
# putar 1.5 darjah ikut jam (negatif = lawan jam), zoom sedikit untuk buang tepi hitam
ffmpeg -i in.mp4 -vf "rotate=1.5*PI/180:fillcolor=black,scale=iw*1.04:-2,crop=iw/1.04:ih/1.04" -c:a copy out.mp4
```
Resolve: Inspector → Transform → Rotation Angle + Zoom.

## Stabil (ffmpeg vidstab, 2 pas)
Perlu ffmpeg dengan `libvidstab` (`ffmpeg -filters | grep vidstab`).
```bash
ffmpeg -i in.mp4 -vf vidstabdetect=shakiness=5:accuracy=15:result=t.trf -f null -
ffmpeg -i in.mp4 -vf "vidstabtransform=input=t.trf:smoothing=30:optzoom=1,unsharp=5:5:0.8:3:3:0.4" -c:a copy stab.mp4
```
`smoothing` lebih tinggi = lebih lancar tapi lebih crop. Footage drone dengan gimbal biasanya cukup 10-20.
Alternatif: **Gyroflow** (guna data gyro, hasil terbaik untuk FPV/drone yang ada log gyro). Resolve: Inspector → Stabilization.

## Jello (rolling shutter / getaran propeller)
Sukar dibaiki penuh. Cuba: Resolve Stabilization mode Perspective, atau Gyroflow dengan rolling shutter correction. Pencegahan: ND filter (shutter sekitar 1/2x fps), periksa propeller rosak.

## Flicker (lampu malam, timelapse)
```bash
ffmpeg -i in.mp4 -vf "deflicker=mode=pm:size=10" -c:a copy out.mp4
```

## Noise (malam / ISO tinggi)
```bash
ffmpeg -i in.mp4 -vf "hqdn3d=3:2:4:3" -c:v libx264 -crf 16 -c:a copy dn.mp4      # laju
ffmpeg -i in.mp4 -vf "nlmeans=s=3:p=7:r=15" -c:v libx264 -crf 16 -c:a copy dn.mp4 # kualiti lebih, perlahan
```
Resolve percuma: Temporal NR ada dalam Studio sahaja; guna ffmpeg untuk versi percuma.

## Slow-mo
Rakaman 60 fps → main pada 24 fps = 2.5x perlahan (tanpa bingkai palsu):
```bash
ffmpeg -i in60.mp4 -vf "setpts=2.5*PTS" -r 24 -an slow.mp4
```
Rakaman 30 fps sahaja? Interpolasi (boleh ada artifak):
```bash
ffmpeg -i in30.mp4 -vf "minterpolate=fps=60:mi_mode=mci,setpts=2*PTS" -r 30 -an slow.mp4
```

## Speed ramp
Terbaik dalam Resolve (Retime Curve, klik kanan klip → Retime Controls) atau CapCut (Speed → Curve). Corak biasa: laju 2-4x → perlahan 0.5x tepat pada momen reveal → laju semula, cut ikut beat muzik.

## Hyperlapse / timelapse dari video
```bash
ffmpeg -i in.mp4 -vf "setpts=PTS/8,deflicker" -an hyper.mp4
```
Gabungkan foto hyperlapse DJI: `ffmpeg -framerate 30 -pattern_type glob -i 'HYPER/*.JPG' -vf "scale=3840:-2,deflicker" -c:v libx264 -crf 16 -pix_fmt yuv420p hyper.mp4`
