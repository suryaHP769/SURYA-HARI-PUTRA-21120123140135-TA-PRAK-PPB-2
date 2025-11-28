# Informasi Habit Mahasiswa Sehat (Frontend)

Aplikasi PWA berbasis React + TypeScript + Vite untuk membantu mahasiswa menjaga kebiasaan sehat. Seluruh UI menggunakan Bahasa Indonesia dan memuat enam halaman utama: Beranda, Profil, Makanan Sehat, Minuman Sehat, Olahraga Sehat, dan Motivasi.

## Fitur
- Dashboard habit lengkap (streak, checklist, rekomendasi, kalender progres bulanan).
- Profil pengguna beserta mode edit yang sinkron dengan API.
- Katalog makanan, minuman, olahraga (list + detail) menggunakan data dari API lokal.
- Katalog motivasi harian berupa deskripsi singkat dan quotes penyemangat.
- Bottom navigation bar dengan ikon untuk berpindah halaman.
- PWA siap dipasang (manifest, ikon 192/512, service worker cache sederhana).

## Teknologi
- React 19 + TypeScript + Vite 7
- React Router 7
- Context API + custom hooks untuk data profil/dashboard
- Service worker kustom + Web App Manifest

## Menjalankan Proyek
### 1. Backend/API
```powershell
cd "d:\05. FILE TUGAS SURYA\season 5 FULL CALL ACTION\4. prak PPB\Informasi Habit sehat mahasiswa\api"
npm install   # jalankan sekali
npm run dev   # http://localhost:4100/api
```

### 2. Frontend
```powershell
cd "d:\05. FILE TUGAS SURYA\season 5 FULL CALL ACTION\4. prak PPB\Informasi Habit sehat mahasiswa\frontend"
npm install   # jalankan sekali
npm run dev   # http://localhost:5173 (pastikan API aktif)
```

### 3. Build produksi
```powershell
npm run build
npm run preview
```

## Deploy Backend Publik
Gunakan file `render.yaml` di root repo untuk men-deploy API Express ke [Render](https://render.com):

1. Push repo ke GitHub lalu hubungkan ke Render → **New +** → **Blueprint**.
2. Render otomatis membaca `render.yaml` dan membuat service web dengan root `api/`.
3. Pada tab **Environment** di Render, isi variabel berikut dengan nilai milik Supabase:
  - `SUPABASE_URL`
  - `SUPABASE_SERVICE_ROLE_KEY`
  - Opsional: override nama/sort kolom tabel jika berbeda dari default.
4. Deploy; Render akan memberi domain publik, misalnya `https://habit-api.onrender.com`. Semua endpoint tersedia di `https://habit-api.onrender.com/api/...`.

Alternatif hosting lain (Railway, Fly.io, VPS) juga bisa digunakan asalkan menjalankan `npm run start` di folder `api/` dan meneruskan variabel `.env` yang sama.

## Hubungkan Frontend Produksi
1. Buat file `.env` di `frontend/` atau atur variabel project di Vercel dengan kunci `VITE_API_URL` dan nilai URL backend publik (contoh `https://habit-api.onrender.com/api`).
2. Redeploy frontend di Vercel. Build Vite otomatis membaca `VITE_API_URL` sehingga request tidak lagi ke `http://localhost:4100`.
3. Untuk pengembangan lokal gunakan `.env` berdasarkan `.env.example` (default ke `http://localhost:4100/api`).

## Pengaturan Penting
- Base URL API diset di `src/api/client.ts` (default `http://localhost:4100/api`) dan bisa diubah lewat env `VITE_API_URL` (`.env.example` disediakan).
- Manifest PWA: `public/manifest.webmanifest`.
- Service worker: `public/sw.js`, diregistrasi melalui `src/pwa/register-sw.ts`.
- Style global berada di `src/styles/global.css` dan komponen di `src/styles/components.css`.

## Struktur Singkat
```
src/
  api/          # helper fetch
  components/   # AppLayout, BottomNavigation, FeedbackStates
  context/      # AppDataProvider
  hooks/        # useFetch
  pages/        # Dashboard, Profil, katalog + ibadah
  pwa/          # register service worker
  styles/       # global + komponen
```

## Checklist Tugas Kuliah
- [x] 6 halaman utama sesuai brief + detail list (makanan, minuman, olahraga, motivasi).
- [x] Bottom navigation dan UI Bahasa Indonesia.
- [x] API Node/Express buatan sendiri (folder `../api`).
- [x] PWA (manifest + service worker) sehingga bisa Add to Home Screen.
- [x] Responsif mobile-first.

Silakan sesuaikan konten dan copywriting untuk kebutuhan presentasi atau laporan akhir.
