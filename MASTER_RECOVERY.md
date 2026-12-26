# MASTER PROJECT RECOVERY & CONTINUITY GUIDE
*(Simpan atau ingat file ini agar proyek tidak pernah hilang atau mengulang dari awal)*

## 📌 Status Proyek Saat Ini
- **Topik Utama:** Konten Video TikTok Psikologi (Durasi 40-58 detik, Bahasa Indonesia, Karakter 3D Sinematik)
- **Format:** Hook (0-5s) -> Isian (6-45s) -> Penutup/CTA (46-58s)
- **Channel:** TikTok (sudah terhubung ke Buffer)
- **Metode Upload:** Manual via Buffer atau otomatis via Zapier
- **Status:** Video #1 jadi, Naskah #2 jadi, Analisis Metrik jadi

---

## 📂 Struktur Folder Akhir

```
/root/kreator/
├── MASTER_RECOVERY.md              ← File master recovery (untuk semua sesi)
├── output/
│   ├── naskah_psikologi.md           ← Naskah lengkap video #1 (53 detik)
│   ├── naskah_psikologi_2.md         ← Naskah lengkap video #2 (52 detik)
│   ├── prompts_video_3d.txt          ← Prompt visual 3D per scene
│   ├── prompts_suara_ai.txt          ← Script narasi AI (TTS)
│   ├── storyboard_visual_3d.md       ← Storyboard visual per scene
│   ├── buffer_tiktok_automation.py   # Skrip otomatisasi via Buffer API
│   ├── tiktok_auto_upload.py         # Panduan manual upload + skrip dasar
│   ├── sop_jalur_2_browser_automation.md
│   ├── test_browser.py               # Test skrip otomatisasi
│   ├── analisis_metrik_framework.md  # Framework analisis performa konten
│   └── panduan_setup_buffer_api.md   # Panduan otomatisasi lengkap
├── production/
│   ├── ready/                        # File video siap upload
│   │   └── video_psikologi_hukum_liking.mp4
│   └── logs/                         # Log otomatisasi
│       └── pipeline.log
└── venv/                             # Virtual Environment Python (dengan playwright)
```

---

## 🔄 Cara Melanjutkan Jika Terjadi Restart / Sesi Baru
Jika sesi terputus, restart, atau Anda membuka percakapan baru, **cukup panggil dengan kata kunci rahasia:**

> **"kreator tiktok kita"**

AI akan langsung membaca file ini dan mengetahui persis apa yang sudah dikerjakan tanpa mengulang dari awal.

---

## 🚀 Rencana Aksi Berikutnya (Next Steps)

### 1. Upload Video #1 ke TikTok via Buffer
Karena Anda sudah menghubungkan TikTok ke Buffer, silakan:

1. Buka browser dan masuk ke [Buffer.com](https://buffer.com)
2. Pilih channel **TikTok** yang sudah terhubung
3. Klik **"Create Post"** → pilih file video:
   ```
   /root/kreator/production/ready/video_psikologi_hukum_liking.mp4
   ```
4. **Paste caption** berikut:
   ```
   3 Hukum Psikologi yang Harus Kamu Tahu 🧠
   1️⃣ Hukum Liking – Orang lebih suka kamu kalau kau suka pada mereka yang mirip denganmu.
   2️⃣ Hukum Persisten – Mulai dengan komplimen kecil sebelum minta yang besar.
   3️⃣ Hukum Sosial Proof – Tunjukkan bukti suksesmu, jangan sekadar bilang.
   Coba satu diantaranya hari ini! Selamat mencoba ✨
   #psikologi #hukumpsikologi #tipspsikologi #tiktokindonesia #belajarpsikologi
   ```
5. **Klik "Post Now"** → video akan langsung tayang di TikTok Anda.

### 2. Analisis Konten (Setelah Tayang)
Setelah video tayang, saya akan membantu Anda:
- Hitung *watch time* & *retention* di TikTok Analytics.
- Catat metrics: Hook rate (detik 0-3), average view duration, comments/share.
- Beri rekomendasi edit/duplicate untuk video selanjutnya.
- Lihat file: `output/analisis_metrik_framework.md`

### 3. Video #2 (Body Language)
Naskah lengkap sudah tersiapkan di `output/naskah_psikologi_2.md`. Anda bisa generate video-nya menggunakan prompt di dalam file tersebut, lalu upload ulang ke Buffer.

---

## 🛡️ Keamanan
- **Jangan** bagikan password TikTok dengan siapa pun.
- **Jangan** simpan password di file teks atau catatan digital.
- **TikTok** akan mengirimkan OTP/verifikasi jika sistem mendeteksi aktivitas otomatis.
- Buffer menggunakan **OAuth** (login resmi), tidak perlu password manual.

---

## 📌 File Penting yang Sudah Disiapkan
| File | Path | Fungsi |
|------|------|--------|
| Naskah Video #1 | `output/naskah_psikologi.md` | Script 53 detik |
| Naskah Video #2 | `output/naskah_psikologi_2.md` | Script 52 detik |
| Prompt Visual 3D | `output/prompts_video_3d.txt` | Prompt untuk generator video |
| Prompt Suara AI | `output/prompts_suara_ai.txt` | Script narasi TTS |
| Storyboard | `output/storyboard_visual_3d.md` | Desain frame per scene |
| Skrip Otomatisasi | `output/tiktok_auto_upload.py` | Panduan upload manual |
| Skrip Buffer API | `output/buffer_tiktok_automation.py` | Upload via Buffer API |
| SOP Pipeline | `output/sop_jalur_2_browser_automation.md` | Panduan otomatisasi |
| Analisis Metrik | `output/analisis_metrik_framework.md` | Framework evaluasi konten |
| Panduan Buffer API | `output/panduan_setup_buffer_api.md` | Panduan otomatisasi lengkap |
| Video Siap Upload | `production/ready/video_psikologi_hukum_liking.mp4` | File video pertama |

---

*File lengkap disimpan di /root/kreator/ dengan struktur yang rapi dan aman.*
