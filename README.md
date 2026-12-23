# Blender Learning Hub — Firebase Edition

Website statis untuk GitHub Pages dengan Google Authentication dan Cloud Firestore.

## 1. Daftarkan aplikasi web
Firebase Console → Project Overview → Add app → Web (`</>`).
Karena website ini memakai JavaScript module CDN, tidak perlu `npm install`.

## 2. Aktifkan Google Authentication
Authentication → Get started → Sign-in method → Google → Enable.
Pilih email dukungan proyek jika diminta.

## 3. Buat Firestore
Firestore Database → Create database.
Pilih lokasi database yang sesuai kebutuhanmu.

## 4. Pasang Firestore Rules
Firestore Database → Rules. Ganti isi rules dengan isi file `firestore.rules`, lalu Publish.
Rules membatasi akses hanya untuk `wahyouofficiall@gmail.com` dan UID pemilik data.

## 5. Authorized domains
Authentication → Settings → Authorized domains → Add domain.
Untuk GitHub Pages tambahkan `USERNAME.github.io` (tanpa https dan tanpa path).
Saat uji lokal, gunakan `localhost` jika belum terdaftar otomatis.

## 6. GitHub Pages
Upload `index.html` ke root repository GitHub. Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Fitur
- Login Google khusus `wahyouofficiall@gmail.com`
- Checklist roadmap 16 minggu dengan penyimpanan otomatis
- Catatan belajar cloud, bisa dibuat dan dihapus
- Reset seluruh progres dengan dua konfirmasi
- Data tersimpan per UID pada Firestore

## Catatan keamanan
Firebase Web API key adalah identifier aplikasi publik, bukan password. Keamanan data bergantung pada Firestore Security Rules. Jangan pernah mengunggah service account key atau private key.
