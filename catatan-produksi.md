# Catatan Produksi — "Cara Manusia Menggali Terowongan Bawah Laut" (TBM)

Channel: **Semua Tentang Dunia** · Produksi 14 Desember 2026 · Skill: `reel-semutdunia` (community)

## Spesifikasi render final
- Resolusi: 1080×1920 (9:16), 24 fps, durasi **58,50 s** (1.404 frame)
- Renderer: three.js r128 (flat shading, low-poly, <150 mesh) di Chromium (`/usr/bin/chromium`, SwiftShader) + puppeteer-core, screenshot per frame, encode ffmpeg libx264 CRF 26 / maxrate 1150k + AAC 128k, `+faststart`
- Ukuran file: **5,52 MB** (< 10 MB) · bitrate total ≈ 755 kbps
- Loudness terukur pada file final (ffmpeg loudnorm/EBU R128): **−13,6 LUFS**, True Peak **−1,2 dBTP** (dua-pass loudnorm linear + alimiter)
- VO: edge-tts `id-ID-ArdiNeural`, rate +15%, dipangkas silent head/tail (−38 dB)
- Musik & SFX: orisinal, disintesis sendiri (numpy: chord pluck 104 BPM + rumble bor + whoosh/impact/notif) — bukan sampel eksternal

## Beat timing (detik)
- **Hook VO mulai 0,30 s** ("Di bawah dasar laut… airnya nggak masuk. Kok bisa?")
- Judul: 1,0–7,0 · Chip "37,9 KM BAWAH LAUT": 2,0–6,4 · Chip "45 M BAWAH DASAR LAUT": 15,5–19,3
- Survéi geologi: 8,0 · TBM masuk: 14,4 · Mata bor: 19,8
- **Kartu FOLLOW: 24,75–29,15 s** (≈47% durasi, tengah video)
- Shield: 29,5 · Segment lining: 34,2 · Konveyor: 40,0 · Tekanan seimbang: 44,0
- Flash penetrasi: 48,55 · Dolly terowongan jadi: 48,7–52,9
- **End card + CTA komentar: 52,9–58,5 s** (3 bubble contoh komentar muncul bertahap 55,0–56,0)

## Angka yang dipakai + sumber
1. **37,9 km di bawah laut** — bagian bawah laut Channel Tunnel, terpanjang di dunia. Sumber: Wikipedia *Channel Tunnel* (en.wikipedia.org/wiki/Channel_Tunnel, diakses 14 Des 2026).
2. **45 m di bawah dasar laut** — kedalaman rata-rata terowongan Channel Tunnel di bawah dasar laut. Sumber sama.
3. Lapisan tanah "rapat biar air nggak bocor" — geologi chalk marl yang kedap air, alasan jalur Channel Tunnel dipilih. Sumber sama.
4. Mekanisme EPB "kamar depan penuh tanah bertekanan, tekanannya seimbang sama air" — prinsip umum Earth Pressure Balance shield pada TBM modern (penjelasan mekanisme, bukan angka spesifik proyek).

Diameter bor 7,6 m (running tunnel Channel Tunnel) dari sumber yang sama tersedia, tetapi tidak ditampilkan sebagai chip — hanya mekanisme yang dinarasikan.

## Angka yang dibuang + alasan
- **Kecepatan maju TBM (m/hari)**: sangat bervariasi antar proyek/tanah (10–30+ m/hari); tidak ada satu angka tunggal yang terverifikasi dari sumber yang diakses → dibuang.
- **Jumlah TBM Channel Tunnel (11 unit)**: muncul di riset sekunder tapi tidak terkonfirmasi pada sumber utama yang diakses → dibuang.
- **Gotthard Base Tunnel 57 km**: terverifikasi, tetapi bukan terowongan bawah laut → tidak dipakai agar fokus tetap konsisten.
- Durasi konstruksi, biaya, jumlah pekerja: tidak relevan untuk alur mekanisme → tidak dipakai.

## Audit sebelum serah
- **Visual (contact sheet + 9 probe frame)**: objek 3D terbaca (laut, cutaway tanah, cincin lining, mata bor, shield, konveyor), teks karaoke terbaca di atas latar, watermark tidak menutup objek kunci, kartu FOLLOW/end card tidak menabrak objek.
- **Gerak numerik**: mean absolute difference antar frame sampel 0,52–11,26 (bergeser per adegan) → animasi benar-benar bergerak, bukan slideshow.
- **Loudness**: diukur ulang dari file final, bukan estimasi dari mix.

## Kejujuran / keterbatasan
- **Timing karaoke**: waktu per kata diinterpolasi proporsional durasi klip VO (bukan force-align) → toleransi ±0,15 s.
- **Audit visual vs numerik**: pemeriksaan frame dilakukan pada sampel probe + contact sheet, bukan seluruh 1.404 frame; kemungkinan kecil ada frame transisi yang komposisinya kurang ideal.
- True peak −1,2 dBTP diukur setelah limiter; nilai AAC re-encode bisa bergeser ±0,1 dB.
- Adegan 2 (survéi): inti bor visual dibuat simbolis (rig + mast), bukan replika rig survei nyata.
