# Muhammad Fakhri Erwin — Portfolio

Website portfolio pribadi: profil, pendidikan, pengalaman, academic projects, personal projects, certificates, dan CV.

## Preview lokal

Website HTML statis tanpa build. Jika Python 3 terpasang, jalankan dari folder ini:

```sh
python3 -m http.server 8000
```

Buka http://localhost:8000.

## Upload ke GitHub

1. Buat repository baru, misalnya erwin-portfolio.
2. Ekstrak ZIP dan upload **isi folder** ini ke root repository. index.html harus langsung berada di root, bukan dalam folder tambahan. Jangan upload ZIP sebagai pengganti isi website.
3. Sertakan folder logos, foto PNG, dan CV PDF. Untuk menampilkan .nojekyll dan .gitignore di Finder, tekan Command + Shift + titik.
4. Commit ke branch main.

## GitHub Pages

Buka Settings → Pages. Pilih Source: Deploy from a branch, branch main, dan folder /(root), lalu Save. Tunggu deployment selesai dan buka alamat yang ditampilkan GitHub.

Panduan resmi: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

.nojekyll menandai situs statis. Path aset relatif mendukung URL Pages dengan nama repository.

## Mengedit

- index.html: konten, styling, dan interaksi.
- profile-professional-cutout.png: foto profil transparan terbaru.
- Muhammad_Fakhri_Erwin_CV.pdf: CV yang terbuka di tab baru.
- logos/: logo institusi/perusahaan.
- Personal Projects berisi ANTM Company Analysis; laporan dapat dibaca di projects/antm-equity-research.html. Certificates berisi sertifikat kursus Microsoft Excel dan Mastering QuickBooks Online dari Udemy.
- certificates/: PDF asli dan gambar pratinjau sertifikat.

## Dependensi eksternal

Menggunakan Tailwind CDN, Google Fonts, dan satu gambar Unsplash. Koneksi internet diperlukan. Tidak membutuhkan npm install.

ANTM company analysis can be read directly at `projects/antm-equity-research.html`, with Previous/Next pagination, enlarged viewing, and watermarked report images. Report images are in `projects/antm/`.
