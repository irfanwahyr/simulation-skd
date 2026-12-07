# Deploy ke GitHub Pages

Aplikasi ini **statis murni** (HTML/CSS/JS), tanpa server, tanpa build. Cocok untuk GitHub Pages.

## Struktur yang benar

Repo GitHub harus berisi **isi folder `simulasi/`** di root, bukan folder `simulasi` di dalam repo:

```
repo/
├── index.html
├── css/
├── js/
├── data/
├── assets/
├── .github/workflows/pages.yml
└── .nojekyll
```

Jangan upload folder `skd` (vault Obsidian) ke repo publik — itu berisi catatan pribadi.

## Cara 1 — lewat Git (disarankan)

```bash
cd "C:\iwer-still-learn\skd\simulasi"
git init
git add .
git commit -m "SKD simulator: 12 paket, 1.240 soal"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

Lalu di GitHub:

1. Buka repo → **Settings** → **Pages**.
2. Bagian **Build and deployment** → **Source** pilih **GitHub Actions**.
3. Buka tab **Actions** → workflow **Deploy SKD Simulator to GitHub Pages** → tunggu hijau.
4. Situs: `https://USERNAME.github.io/NAMA-REPO/`.

## Cara 2 — upload lewat browser

1. Buat repo baru (kosong, tanpa README).
2. Di halaman repo: **Add file** → **Upload files**.
3. Seret **isi** folder `simulasi` (bukan foldernya).
4. Commit ke `main`.
5. Settings → Pages → Source: **GitHub Actions**.
6. Tunggu workflow selesai.

## Catatan

- **Repo publik** paling mudah dan gratis untuk Pages. Repo privat butuh paket GitHub Pro untuk Pages.
- Jangan buka `index.html` lewat `file://` saat deploy; gunakan URL Pages.
- Semua path sudah **relatif**, jadi aman di `https://user.github.io/repo/`.
- Skor disimpan di **localStorage browser** masing-masing pengguna, bukan server.
- Jika repo berisi file lain dan situs ada di subfolder, ubah `path:` di `pages.yml` menjadi folder tersebut (mis. `simulasi`).
- Ukuran situs ~0,6 MB — jauh di bawah batas Pages.
- Untuk domain sendiri: Settings → Pages → Custom domain.
