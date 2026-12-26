# TikTok Auto-Upload via GitHub Actions

## 📋 Overview
Otomatisasi video TikTok menggunakan **GitHub Actions**. Setiap kali file `.mp4` ditambahkan/modi ke folder `videos/`, GitHub Actions akan:
1. Mendeteksi file video terbaru
2. Mengunggah ke **Buffer** (via Buffer API)
3. Buffer secara otomatis mempublikasikan ke **TikTok**

## 📁 Struktur Repo

```
my-tiktok-automation/
├─ .github/
│   └── workflows/
│       └── upload-tiktok.yml       # <-- GitHub Actions workflow
├─ videos/
│   └── video_final_58.mp4           # <-- file video (58 detik, 9:16)
├─ .gitignore
└─ README.md
```

## ⚙️ Setup Langkah-demi-Langkah

### 1. Buat Repository GitHub
- Buat repo baru di GitHub (public atau private).
- Nama repo misalnya `tiktok-automation`.
- Tambahkan folder `videos/` dan masukkan file `video_final_58.mp4` ke dalamnya.
- Commit & push ke branch `main`.

### 2. Dapatkan Buffer Access Token
1. Pergi ke **[buffer.com/developers/apps/create](https://buffer.com/developers/apps/create)**.
2. Buat aplikasi baru (atau gunakan aplikasi yang sudah ada).
3. Catat **Access Token** → simpan sebagai **`BUFFER_ACCESS_TOKEN`** di GitHub Secrets.

### 3. Dapatkan BUFFER_PROFILE_ID
Cara cepat (dari browser):
- Buka buffer.com → Settings → API/Profiles → cari baris `service: "tiktok"` → ambil nilai `id`-nya.
- Atau jalankan `curl -H "Authorization: Bearer <TOKEN>" https://api.bufferapp.com/1/profiles`.
- Ambil `id` dari profil TikTok Anda.
- Simpan sebagai **`BUFFER_PROFILE_ID`** di GitHub Secrets.

> Catatan: ID yang Anda temukan tadi (`6b2f192a01be4a856cff2722`) adalah nilai `BUFFER_PROFILE_ID`-nya.

### 4. Set GitHub Secrets
Di repo GitHub Anda:
1. Buka **Settings → Secrets and variables → Actions**.
2. Klik **New repository secret**.
3. Tambahkan:
   - **Nama**: `BUFFER_ACCESS_TOKEN`
   - **Nilai**: (token Buffer dari langkah 2)
   - **Nama**: `BUFFER_PROFILE_ID`
   - **Nilai**: `6b2f192a01be4a856cff2722` (atau ID yang Anda temukan)
   - (Opsional) `GITHUB_REPO` = `owner/repo`

### 5. Jalankan Otomatisasi
1. Push perubahan ke branch `main` (atau branch aktif).
2. GitHub Actions akan otomatis tertrigger.
3. Cek **Actions** tab di repo untuk melihat log progres.
4. Buka TikTok → video seharusnya sudah muncul.

### 6. Verifikasi
- Buka TikTok dan pastikan video muncul dengan caption yang benar.
- Lihat di TikTok Analytics → *Watch time*, *hook rate*, dll.

## 📂 File yang Dibuat
- `.github/workflows/upload-tiktok.yml` — GitHub Actions workflow
- `README.md` — panduan ini
- `videos/video_final_58.mp4` — video hasil render (58 detik, 9:16)

## ❓ Troubleshooting
- **Video tidak muncul?** Cek *Task History* di Zapier/Dashboard Buffer → pastikan status sukses.
- **Token expired?** Perbarui `BUFFER_ACCESS_TOKEN` di GitHub Secrets.
- **Coba manual:** Jalankan skrip Python lokal jika perlu debug.

---
*Dibuat dengan ❤️ untuk konten TikTok psikologi.*