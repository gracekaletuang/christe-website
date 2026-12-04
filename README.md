# CHRISTÉ — Elegance in Every Step.

Website brand identity CHRISTÉ (Old Money Luxury), dibangun dari desain Google Stitch.
Website statis: HTML + Tailwind CSS (di-build) + JavaScript ringan, siap deploy ke Vercel.

## Struktur project

```
christe-website/
├── public/                  ← folder yang dipublikasikan (output Vercel)
│   ├── index.html           ← halaman website (desain Google Stitch)
│   ├── assets/css/styles.css← CSS Tailwind hasil build (dibuat oleh `npm run build`)
│   └── images/              ← 10 foto brand CHRISTÉ
├── src/tailwind.css         ← input Tailwind
├── tailwind.config.js       ← warna, font, ukuran teks brand (sama persis dengan Stitch)
├── package.json             ← script build & versi Tailwind (3.4.17, sama dengan Stitch)
├── package-lock.json
├── vercel.json              ← konfigurasi deployment Vercel
└── .gitignore
```

## Menjalankan di komputer sendiri

```powershell
npm install
npm run build
npx serve public
```

Lalu buka alamat yang ditampilkan (misalnya http://localhost:3000).
Saat mengubah class Tailwind di `public/index.html`, jalankan `npm run dev` agar CSS dibuat ulang otomatis.

---

## Panduan publikasi: GitHub → Vercel

### Langkah 1 — Siapkan akun
1. Buat akun GitHub di https://github.com/signup (gratis).
2. Buat akun Vercel di https://vercel.com/signup → pilih **Continue with GitHub**.

### Langkah 2 — Install Git (sekali saja)
1. Unduh Git for Windows dari https://git-scm.com/download/win dan install (pilihan default sudah cukup).
2. Tutup lalu buka lagi PowerShell, cek dengan:
   ```powershell
   git --version
   ```
3. Atur nama & email Git (isi dengan data Anda sendiri):
   ```powershell
   git config --global user.name "Nama Anda"
   git config --global user.email "email-anda@example.com"
   ```

### Langkah 3 — Buat repository di GitHub
1. Buka https://github.com/new
2. **Repository name:** `christe-website`
3. Pilih **Public** atau **Private** (keduanya bisa dipakai Vercel).
4. **Jangan** centang "Add a README", ".gitignore", atau "license" (sudah ada di project).
5. Klik **Create repository** dan salin URL repo, contoh: `https://github.com/USERNAME/christe-website.git`

### Langkah 4 — Unggah project ke GitHub
Buka PowerShell di folder project ini, lalu jalankan satu per satu:

```powershell
git init
git add .
git commit -m "Initial commit: CHRISTÉ website"
git branch -M main
git remote add origin https://github.com/USERNAME/christe-website.git
git push -u origin main
```

Ganti `USERNAME` dengan username GitHub Anda. Saat `git push` pertama kali, jendela login GitHub akan muncul — login di sana.
Folder `node_modules/` dan `.claude/` otomatis tidak ikut terunggah (diatur oleh `.gitignore`).

> **Alternatif tanpa Git:** di halaman repo GitHub yang masih kosong, klik **uploading an existing file**, lalu seret semua file & folder project **kecuali `node_modules`**, kemudian klik **Commit changes**.

### Langkah 5 — Hubungkan ke Vercel
1. Buka https://vercel.com/new
2. Di bagian **Import Git Repository**, pilih `christe-website` → klik **Import**.
   (Jika repo tidak muncul, klik **Adjust GitHub App Permissions** dan beri akses ke repo tersebut.)
3. Pengaturan sudah otomatis terbaca dari `vercel.json`:
   - Framework Preset: **Other**
   - Build Command: `npm run build`
   - Output Directory: `public`
   - Install Command: `npm install`
4. Klik **Deploy** dan tunggu ±1 menit.
5. Selesai — website online di alamat seperti `https://christe-website.vercel.app`.

### Langkah 6 — Update website selanjutnya
Setiap kali ada perubahan, cukup jalankan:

```powershell
git add .
git commit -m "Update website"
git push
```

Vercel otomatis membangun dan mempublikasikan versi terbaru.

### (Opsional) Domain sendiri
Di dashboard Vercel → project → **Settings → Domains** → masukkan domain (misalnya `christe.co.id`) dan ikuti instruksi DNS yang diberikan.

---

## Catatan teknis
- Tailwind sebelumnya dimuat dari `cdn.tailwindcss.com` (tidak disarankan untuk production). Sekarang CSS di-build dengan Tailwind CLI v3.4.17 — versi dan konfigurasi yang sama dengan Stitch — sehingga tampilan identik dan halaman tidak bergantung pada skrip CDN.
- Font (Cormorant Garamond, Lato, Red Hat Mono, Material Symbols) tetap dimuat dari Google Fonts.
