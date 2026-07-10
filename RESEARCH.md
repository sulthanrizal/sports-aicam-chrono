# Sport AI Camera — Riset & Rencana Project

> Sistem kamera AI terintegrasi aplikasi untuk olahraga raket (padel, tenis, bulu tangkis).
> Disusun: 10 Juli 2026

---

## 1. Latar Belakang

Ide berawal dari konsep seperti **Voltage Padel** (Instagram reel): klub padel memasang kamera AI di lapangan, lalu statistik, highlight, dan ranking pemain otomatis dikirim ke HP pemain setelah selesai bermain.

**Fitur inti yang diinginkan:**
1. Highlight permainan otomatis
2. Scoring dan leaderboard
3. Share video langsung ke sosial media

---

## 2. Riset Pasar

### 2.1 Kompetitor Global

| Sistem | Model Bisnis | Catatan Penting |
|---|---|---|
| [Clutch](https://www.clutchapp.io/) | Kamera ~€399 (gratis jika langganan tahunan) + subscription €149–199/bulan per klub | **Paling relevan untuk ditiru.** Setup 30 menit, pemain scan QR untuk mulai rekam, highlight otomatis, rating "Clutch Score", share 1-tap ke Instagram/WhatsApp |
| [Wingfield](https://www.wingfield.io/en) | Beberapa tier hardware (Cam+, Vision Pro, AI Pro) | Paling lengkap untuk tenis/padel/pickleball: coaching tools, ball tracking, match resmi |
| [PlaySight](https://playsight.com/our-sports/padel/) | SmartCourt multi-angle | Kelas premium: replay/VAR, live streaming — dipakai klub besar, mahal |
| [Veo](https://www.veo.com/article/ai-camera-for-sports-guide) | Kamera panorama + AI follow-cam | Kuat di sepak bola, mulai masuk racket sports |
| SwingVision, [Padel Stats AI](https://apps.apple.com/us/app/padel-stats-ai/id6569216872) | App-only (pakai iPhone + tripod) | Tanpa hardware khusus, tapi UX ribet |

**Pola yang menang di pasar: B2B2C** — hardware + subscription dijual ke **klub** (bukan pemain), aplikasi gratis untuk pemain. Klub mau bayar karena:
- Kamera AI = alasan orang booking lagi (retensi)
- Setiap highlight yang di-share pemain = iklan gratis untuk klub

### 2.2 Pasar Indonesia (Momentum)

- Lapangan padel: **15 (2021) → ~947 (2025) → ~2.500+ (2026)** — [3,8 lapangan baru per hari](https://data.goodstats.id/statistic/indonesia-kedatangan-38-lapangan-padel-baru-per-hari-WdInr)
- ~722 klub padel (naik 299% dari 2025), Indonesia teratas di ASEAN
- Konsentrasi: Jakarta (397 lapangan, terbanyak Jakarta Selatan), disusul Bali
- **Pasar mulai jenuh**: harga sewa Jabodetabek turun 20–30% → klub sedang panik cari diferensiasi ([Tempo](https://www.tempo.co/ekonomi/outlook-ekonomi-2026-bisnis-padel-setelah-lapangan-menjamur-2099147), [Kompas](https://www.kompas.id/artikel/menakar-prospek-bisnis-padel-di-tengah-tekanan-ekonomi))

### 2.3 Gap / Peluang

1. **Belum ada pemain lokal serius** di kategori smart court Indonesia
2. Harga kompetitor Eropa (€149–199/bln ≈ Rp2,7–3,6 jt/bln) terlalu mahal + tanpa dukungan lokal
3. Tidak ada integrasi dengan ekosistem booking Indonesia (AYO, dsb.)
4. Output video kompetitor tidak dioptimalkan untuk **TikTok/IG Reels vertikal** — perilaku sosmed dominan di Indonesia
5. **Bulu tangkis** = pasar raksasa & permanen di Indonesia, tidak ada kompetitor global yang fokus ke sana → moat jangka panjang

---

## 3. Konsep Produk

**"Smart court in a box" untuk klub racket sports Indonesia:**
1–2 kamera terpasang permanen per lapangan + edge box + aplikasi pemain + dashboard klub.

### 3.1 Fitur Inti

| Fitur | Cara Implementasi |
|---|---|
| **Highlight otomatis** | Deteksi rally (bola aktif vs jeda) via ball tracking + pose pemain → ranking rally berdasarkan durasi, jumlah pukulan, kecepatan, smash, selebrasi → potong 5–10 terbaik |
| **Scoring & leaderboard** | Semi-otomatis di MVP (pemain konfirmasi via app), full AI menyusul. Rating ELO sendiri → leaderboard klub & nasional |
| **Share ke sosmed** | **Auto-crop vertikal 9:16** yang mengikuti pemain + overlay skor/nama/logo klub → export langsung format Reels/TikTok, share 1-tap |

### 3.2 Fitur Pembeda

- **Leaderboard nasional antar-klub** — kalau rating kita jadi standar de facto level pemain, itu network effect yang tidak bisa disaingi vendor hardware asing
- **Replay instan di TV pinggir lapangan** — tombol "replay poin tadi" saat istirahat; murah, wow effect besar
- **Sponsor overlay** — klub jual slot logo sponsor di setiap video yang di-share → revenue baru untuk klub = alasan kuat berlangganan
- **Mode turnamen / mabar** — bracket otomatis + highlight semua peserta terkumpul; cocok budaya mabar Indonesia
- **Coach review** — pelatih memberi anotasi di video murid (revenue premium)
- **Arsitektur multi-sport** — padel dulu (pasar terpanas), pipeline didesain agar bulu tangkis & tenis tinggal ganti model deteksi lapangan/bola

### 3.3 Model Bisnis

- Langganan per lapangan ke klub: target **Rp1–1,5 jt/bulan/lapangan** (jauh di bawah Clutch)
- Hardware disubsidi lewat kontrak tahunan
- App pemain gratis (highlight dasar); premium ~Rp50 rb/bulan (full match video + statistik mendalam)

---

## 4. Flow Sistem

### 4.1 Arsitektur Keseluruhan

```
┌─────────────┐    RTSP     ┌──────────────┐   upload/stream   ┌─────────────┐
│  Kamera IP   │ ──────────► │  Edge Box     │ ────────────────► │   Cloud      │
│  (di tiang/  │             │  (mini PC di  │                   │  (backend +  │
│   atap)      │             │   lokasi klub)│                   │   AI worker) │
└─────────────┘             └──────────────┘                   └──────┬──────┘
                                                                      │
                                              ┌───────────────────────┼──────────────┐
                                              ▼                       ▼              ▼
                                        ┌──────────┐          ┌────────────┐  ┌────────────┐
                                        │ App Pemain│          │ Dashboard   │  │ TV Replay   │
                                        │ (mobile)  │          │ Klub (web)  │  │ (lapangan)  │
                                        └──────────┘          └────────────┘  └────────────┘
```

### 4.2 Flow Pemain (User Journey)

1. **Mulai sesi** — scan QR code di lapangan → app buka sesi, pilih mode (santai/match/turnamen), tag teman main (2v2)
2. **Rekaman berjalan** — kamera merekam, edge box memotong per sesi; pemain tidak perlu melakukan apa-apa
3. **Skor** — semi-otomatis: tap skor saat pindah sisi, atau konfirmasi hasil deteksi AI di akhir
4. **Selesai** — tap "End Session" (atau auto-stop setelah 10 menit tanpa aktivitas)
5. **Proses AI (2–10 menit)** — deteksi rally → ranking → potong highlight → versi vertikal + overlay
6. **Notifikasi** — "Highlight kamu siap!" → lihat highlight + full match + statistik → share 1-tap
7. **Rating ter-update** — ELO → leaderboard → gamifikasi (badge, streak) → dorong booking berikutnya

### 4.3 Flow Klub (Dashboard)

- Lihat lapangan yang sedang aktif
- Jumlah sesi & share per minggu (bukti ROI)
- Pengaturan logo/sponsor overlay
- Manajemen turnamen/mabar

### 4.4 Flow AI Pipeline

```
Video sesi ──► Deteksi lapangan (kalibrasi sekali) ──► Deteksi & tracking bola + pemain per frame
          ──► Segmentasi rally (bola aktif = rally, bola mati = jeda)
          ──► Skoring rally (durasi, pukulan, kecepatan, smash, selebrasi)
          ──► Potong N rally terbaik ──► Auto-crop vertikal + overlay ──► Encode & simpan ──► Push notif
```

> **Quick win pertama:** jeda antar-rally ≈ 50–60% durasi video. Membuang jeda saja sudah menghasilkan "match condensed" yang bernilai, sebelum AI pintar memilih rally terbaik.

---

## 5. Tech Stack

### 5.1 Ringkasan per Lapisan

| Lapisan | Rekomendasi Utama | Alternatif |
|---|---|---|
| Kamera | Kamera IP PoE 4K dengan RTSP (Reolink/Hikvision, ~Rp1,5–3 jt) | — |
| Edge box | **Python** di NVIDIA Jetson Orin Nano | Mini PC Intel N100 + proses di cloud (MVP) |
| Model AI | **YOLOv8/v11** (pemain & bola) + **TrackNetV3** (bola cepat) + TensorRT | RT-DETR, MMPose (pose) |
| Video processing | **FFmpeg** + GStreamer/DeepStream | — |
| Backend API | **Python (FastAPI)** | Go, NestJS |
| Worker/antrian | **Celery + Redis** | Temporal, SQS |
| Database | **PostgreSQL** + Redis | — |
| Penyimpanan video | **Cloudflare R2** (egress gratis) | AWS S3 + CloudFront |
| Streaming/playback | HLS via Cloudflare Stream / Mux | Self-host FFmpeg → HLS |
| App mobile | **Flutter (Dart)** | React Native |
| Dashboard klub | **Next.js (TypeScript)** | — |
| Auth & notif | Supabase Auth / Firebase Auth + FCM | — |
| Infra | Docker + 1 VPS/GCP; GPU serverless (Modal/RunPod) untuk AI worker | — |

### 5.2 Alasan Pilihan Kunci

- **Python di sisi AI & backend** — seluruh ekosistem CV (Ultralytics YOLO, TrackNet, OpenCV, PyTorch) berbasis Python; satu bahasa dari edge sampai server untuk tim kecil. Bottleneck ada di GPU & bandwidth, bukan bahasa API.
- **Flutter untuk app pemain** — satu codebase Android + iOS (pasar Indonesia mayoritas Android, demografi padel banyak iPhone). Video playback, share-sheet, QR scanner semuanya matang.
- **Cloudflare R2** — keputusan biaya terpenting: produk ini intinya orang menonton & share video; S3/GCS kena biaya egress per GB, R2 gratis.
- **GPU serverless (Modal/RunPod)** — GPU hanya dibutuhkan saat memproses sesi; bayar per detik, scale ke nol saat sepi.
- **Jetson nanti, bukan sekarang** — MVP pakai mini PC N100 (tarik RTSP, potong sesi, kompres, upload; semua AI di cloud). Pindah inference ke Jetson (~Rp4–5 jt) setelah model stabil dan skala membuat biaya cloud > hardware.

### 5.3 Referensi Teknologi AI (Open Source)

- [TrackNetV3 / YO-CSA](https://arxiv.org/pdf/2501.06472) — tracking bola/shuttlecock kecepatan tinggi
- [YOLOv5 + TensorRT di Jetson](https://www.nature.com/articles/s41598-025-06365-3) — deteksi bola tenis real-time di edge
- [tennis-tracking (GitHub)](https://github.com/ArtLabss/tennis-tracking) — referensi deteksi lapangan + bola open source
- [Badminton tracking — context multi-feature fusion](https://arxiv.org/pdf/2306.14492)

### 5.4 Real-Time vs Post-Processing

**Teknologinya sudah bisa real-time, tapi MVP sengaja didesain post-processing.**

Deteksi real-time sudah matang: YOLOv7/v8 + TensorRT di Jetson terbukti mencapai deteksi bola secara real-time (~30+ fps), begitu juga sistem tracking bulu tangkis seperti YO-CSA-T. Secara teknis bukan halangan — tapi tidak semua fitur membutuhkannya:

| Fitur | Butuh Real-Time? |
|---|---|
| Highlight otomatis | **Tidak** — pemain menonton setelah selesai main; proses 2–10 menit tidak mengurangi nilai |
| Scoring & leaderboard | **Semi** — skor live nice-to-have; update setelah match cukup di awal |
| Share ke sosmed | **Tidak** — terjadi setelah main |
| Replay instan di TV lapangan | **Ya** — satu-satunya fitur roadmap yang benar-benar butuh proses real-time di lokasi |
| Live streaming match/turnamen | **Ya** — fitur lanjutan |

**Alasan MVP post-processing dulu:**
- Real-time dari hari pertama = setiap lapangan wajib Jetson (~Rp4–5 jt) + optimasi TensorRT + debugging AI yang tersebar di lokasi klub
- Post-processing di cloud = edge box cukup mini PC Rp2 jt (rekam + upload), semua kecerdasan di server yang bisa diperbaiki setiap hari tanpa menyentuh hardware di lapangan
- Untuk pertanyaan terpenting fase pilot ("apakah pemain mau share highlight-nya?"), real-time tidak menambah apa-apa

**Jalur upgrade:** pipeline AI yang sama (YOLO + TrackNet) tinggal dipindah dari cloud worker ke Jetson via TensorRT → membuka replay instan TV, skor live, lalu live streaming dengan overlay skor. Urutannya: **validasi nilai dulu dengan post-processing murah → investasi edge real-time saat sudah ada klub yang bayar.**

> **Positioning ke klub/investor:** "Fase pertama near-real-time (highlight siap beberapa menit setelah main — sama seperti Clutch di Eropa), arsitektur sudah disiapkan untuk upgrade ke real-time penuh untuk replay instan dan live scoring."

### 5.5 Estimasi Hardware per Lapangan (MVP)

| Komponen | Estimasi |
|---|---|
| Kamera IP 4K | ~Rp2 jt |
| Mini PC N100 | ~Rp2 jt |
| PoE injector + kabel | ~Rp500 rb |
| **Total** | **~Rp4,5 jt/lapangan** |

---

## 6. Roadmap

### Fase MVP (±3–4 bulan)

| Periode | Target |
|---|---|
| Minggu 1–2 | **Pipeline offline**: skrip Python — input video match penuh → output klip highlight. Validasi dengan rekaman HP dari lapangan nyata |
| Minggu 3–6 | Backend FastAPI + upload flow + app Flutter minimal (login, QR start, lihat & share video) |
| Minggu 7–10 | Pasang di 1 klub pilot (kamera + mini PC), sesi end-to-end nyata, scoring manual + leaderboard klub |
| Minggu 11+ | Auto-crop vertikal + overlay, rating ELO, dashboard klub, iterasi dari data pilot |

### Setelah MVP

- Edge inference (Jetson Orin Nano) untuk real-time & hemat bandwidth
- Analytics lanjutan: heatmap posisi, kecepatan smash, win/loss zones
- Mode turnamen, replay TV lapangan, sponsor overlay
- Ekspansi bulu tangkis (moat jangka panjang Indonesia)

### Langkah Pertama yang Konkret

> **Jangan mulai dari hardware.** Cari 1 klub partner di Jakarta/Bali yang mau jadi pilot gratis, pasang kamera murah, validasi bahwa pemain benar-benar share highlight-nya.
>
> **Metrik keberhasilan pilot: % sesi yang menghasilkan share ke sosmed.**

---

## 7. Sumber

**Pasar & kompetitor:**
- [Clutch — AI Camera for Padel](https://www.clutchapp.io/)
- [Wingfield AI Sports Cameras](https://www.wingfield.io/en)
- [PlaySight Padel SmartCourt](https://playsight.com/our-sports/padel/)
- [Veo — AI Camera for Sports Guide](https://www.veo.com/article/ai-camera-for-sports-guide)
- [Best Padel Apps 2026](https://www.padelbrowser.com/blog/best-padel-apps-2026)

**Pasar Indonesia:**
- [Tempo — Outlook Ekonomi 2026: Bisnis Padel](https://www.tempo.co/ekonomi/outlook-ekonomi-2026-bisnis-padel-setelah-lapangan-menjamur-2099147)
- [GoodStats — 3,8 Lapangan Padel Baru per Hari](https://data.goodstats.id/statistic/indonesia-kedatangan-38-lapangan-padel-baru-per-hari-WdInr)
- [Kompas — Menakar Prospek Bisnis Padel](https://www.kompas.id/artikel/menakar-prospek-bisnis-padel-di-tengah-tekanan-ekonomi)
- [Tempo — Bisnis Lapangan Padel Indonesia Teratas di ASEAN](https://www.tempo.co/data/data/bisnis-lapangan-padel-indonesia-teratas-di-asean-2077249)

**Teknologi:**
- [YO-CSA-T: Real-time Badminton Tracking (arXiv)](https://arxiv.org/pdf/2501.06472)
- [Tennis Ball Detection YOLOv5 + TensorRT (Nature)](https://www.nature.com/articles/s41598-025-06365-3)
- [tennis-tracking — Open-source HawkEye (GitHub)](https://github.com/ArtLabss/tennis-tracking)
- [Badminton Recognition & Tracking (arXiv)](https://arxiv.org/pdf/2306.14492)
