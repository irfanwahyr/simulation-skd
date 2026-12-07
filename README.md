# Simulasi SKD Kedinasan

Aplikasi simulasi CAT: **HTML + CSS + JavaScript murni**, tanpa build tool, tanpa internet.

## Cara membuka

Klik dua kali `index.html` (Chrome/Edge/Firefox). Tidak perlu server, tidak perlu install apa pun.

> Jika browser memblokir penyimpanan lokal (`localStorage`), ujian tetap jalan — hanya riwayat dan fitur "lanjutkan sesi" yang tidak tersimpan.

## Deploy ke GitHub Pages

Folder ini sudah disiapkan sebagai repo Pages: `index.html` di root, semua path relatif, workflow `.github/workflows/pages.yml`, dan `.nojekyll`.

Langkah lengkap ada di [DEPLOY.md](DEPLOY.md). Ringkasnya: jadikan **isi folder ini** sebagai root repo → Settings → Pages → Source **GitHub Actions** → push ke `main`.

## Struktur

```
simulasi/
├── index.html
├── css/style.css
├── js/app.js
└── data/
    ├── bank-soal.js          # paket demo (30 soal)
    ├── paket-1-twk.js        # Paket 1 — TWK 30
    ├── paket-1-tiu.js        # Paket 1 — TIU 35
    ├── paket-1-tkp-a.js      # Paket 1 — TKP 1–23
    ├── paket-1-tkp-b.js      # Paket 1 — TKP 24–45
    ├── paket-1.js
    ├── paket-2-twk.js        # Paket 2 — TWK 30 (HOTS)
    ├── paket-2-tiu.js
    ├── paket-2-tkp-a.js
    ├── paket-2-tkp-b.js
    ├── paket-2.js
    ├── paket-3-twk.js        # Paket 3 — tematik tata negara & sejarah
    ├── paket-3-tiu.js
    ├── paket-3-tkp-a.js
    ├── paket-3-tkp-b.js
    ├── paket-3.js
    ├── paket-4-twk.js        # Paket 4 — integritas & pelayanan ASN
    ├── paket-4-tiu.js
    ├── paket-4-tkp-a.js
    ├── paket-4-tkp-b.js
    ├── paket-4.js
    ├── paket-5-twk.js        # Paket 5 — sejarah & tata negara
    ├── paket-5-tiu.js
    ├── paket-5-tkp-a.js
    ├── paket-5-tkp-b.js
    ├── paket-5.js
    ├── paket-6-twk.js        # Paket 6 — bahasa, Pancasila & integritas
    ├── paket-6-tiu.js
    ├── paket-6-tkp-a.js
    ├── paket-6-tkp-b.js
    ├── paket-6.js
    ├── paket-7-twk.js        # Paket 7 — Pancasila, UUD & NKRI
    ├── paket-7-tiu.js
    ├── paket-7-tkp-a.js
    ├── paket-7-tkp-b.js
    ├── paket-7.js
    ├── paket-8-twk.js        # Paket 8 — NKRI, Bhinneka & digital
    ├── paket-8-tiu.js
    ├── paket-8-tkp-a.js
    ├── paket-8-tkp-b.js
    ├── paket-8.js
    ├── paket-9-twk.js        # Paket 9 — simulasi campuran
    ├── paket-9-tiu.js
    ├── paket-9-tkp-a.js
    ├── paket-9-tkp-b.js
    ├── paket-9.js
    ├── paket-10-twk.js       # Paket 10 — final HOTS
    ├── paket-10-tiu.js
    ├── paket-10-tkp-a.js
    ├── paket-10-tkp-b.js
    ├── paket-10.js
    ├── paket-11-twk.js       # Paket 11 — level tertinggi
    ├── paket-11-tiu.js
    ├── paket-11-tkp-a.js
    ├── paket-11-tkp-b.js
    ├── paket-11.js
    ├── aspek.js              # mapping aspek resmi per soal
    ├── aspek-p11.js          # aspek Paket 11
    └── assets/figural/       # 10 SVG figural Paket 11 (p11-01–p11-10)
```

## Paket yang tersedia

| Paket | Isi | Durasi | Skor maks | Tingkat |
|---|---|---|---|---|
| **Demo** | 10 TWK · 10 TIU · 10 TKP | 30 menit | 150 | dasar |
| **Paket 1** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | standar |
| **Paket 2** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | HOTS / lebih sulit |
| **Paket 3** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | tematik tata negara & sejarah |
| **Paket 4** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | integritas & pelayanan ASN |
| **Paket 5** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | sejarah & tata negara |
| **Paket 6** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | bahasa, Pancasila & integritas |
| **Paket 7** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | Pancasila, UUD & NKRI |
| **Paket 8** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | NKRI, Bhinneka & digital |
| **Paket 9** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | simulasi campuran standar |
| **Paket 10** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | final HOTS |
| **Paket 11** | 30 TWK · 35 TIU · 45 TKP | 100 menit | 550 | level tertinggi + figural bergambar |

Paket 3 disusun dari **tema** materi CPNS 2026 (tata negara, sejarah, Pancasila/UUD, bahasa, falsafah, kebijakan) — soalnya orisinal, bukan salinan.
Paket 4 menekankan etika ASN, gratifikasi, netralitas, pelayanan publik, dan integritas.
Paket 5 menekankan kronologi sejarah, lembaga negara, dan tata pemerintahan.
Paket 6 menekankan kebahasaan, nilai Pancasila, UUD, dan integritas.
Paket 7 menekankan Pancasila/UUD, NKRI, dan penyelesaian konflik sosial.
Paket 8 menekankan kebinekaan, wawasan nusantara, HOTS, dan etika digital.
Paket 9 adalah simulasi campuran standar.
Paket 10 adalah paket final HOTS dengan soal multi-pernyataan dan stimulus.
Paket 11 adalah paket paling sulit: penalaran induktif, numerik berlapis, dan **10 figural bergambar SVG**.

Total saat ini: **12 paket · 1.240 soal unik** (demo + Paket 1–11).

Pilih paket di beranda sebelum menekan **Mulai ujian**.

## Kisi-kisi resmi

Mengacu **KepmenPANRB No. 674 Tahun 2026**, Lampiran I poin F:

- **TWK** — nasionalisme, integritas, bela negara, empat konsensus kebangsaan, Bahasa Indonesia.
- **TIU** — verbal (silogisme, penalaran induktif, analitis); numerik (berhitung, deret, perbandingan kuantitatif, soal cerita); figural (serial, analogi, penalaran matriks).
- **TKP** — pelayanan publik, jejaring kerja, sosial budaya, adaptasi TIK, profesionalisme, anti-radikalisme.

Panel ringkasnya juga tampil di beranda aplikasi. Audit kesesuaian dan catatan lengkap ada di [KISI-KISI.md](KISI-KISI.md).

### Referensi pola figural

Soal figural disusun **orisinal** dengan taksonomi pola umum: rotasi, refleksi, alternasi, progresi, posisi, dan kombinasi ([AssessmentDay — Inductive Reasoning](https://www.assessmentday.co.uk/inductive_reasoning.htm)); format matriks 3×3 mengikuti gagasan Raven's Progressive Matrices ([Wikipedia](https://en.wikipedia.org/wiki/Raven%27s_Progressive_Matrices)). Tidak ada soal yang disalin.

## Fitur

- **Timer otomatis**, warna berubah saat < 10 menit dan < 5 menit; jawaban dikumpulkan otomatis saat waktu habis.
- **Navigasi 110 soal** dengan status dijawab / ragu-ragu / kosong.
- **Jawaban tersimpan otomatis**; refresh atau tab tertutup bisa dilanjutkan selama waktu masih ada.
- **Penskoran otomatis**: TWK/TIU (benar 5, salah 0) dan TKP (bobot 1–5).
- **Rekap per aspek resmi** di layar hasil (TWK 5 aspek, TIU verbal/numerik/figural, TKP 6 aspek).
- **Dukungan gambar figural**: field `gambar` pada soal dirender sebagai `<img>`.
- **Pembahasan** per soal, filter salah / kosong / ragu.
- **Riwayat simulasi** (20 terakhir).
- **Keyboard**: `1`–`5` atau `A`–`E` pilih jawaban, `←`/`→` pindah soal, `F` tandai ragu.
- Responsif (desktop & HP).

## Menambah paket soal

### Paket kecil

Tambahkan objek di array `paket` pada `data/bank-soal.js`:

```js
{
  id: "paket-4",
  nama: "Paket 4",
  deskripsi: "...",
  durasiMenit: 100,
  subtes: [
    { kode: "TWK", nama: "Tes Wawasan Kebangsaan", mode: "benar-salah", soal: [ ... ] },
    { kode: "TIU", nama: "Tes Intelegensia Umum", mode: "benar-salah", soal: [ ... ] },
    { kode: "TKP", nama: "Tes Karakteristik Pribadi", mode: "berbobot", soal: [ ... ] }
  ]
}
```

### Paket besar (multi-file)

Pola Paket 1–3:

1. `paket-N-twk.js` — membuat `window.SKD_PAKET_N` lalu **push** subtes TWK.
2. `paket-N-tiu.js` — push subtes TIU.
3. `paket-N-tkp-a.js` — push subtes TKP (soal awal).
4. `paket-N-tkp-b.js` — **concat** soal lanjutan ke subtes TKP yang sama.
5. `paket-N.js` — merakit dan memasukkan ke `window.SKD_BANK.paket`.

Urutan `<script>` di `index.html` harus berurutan: `bank-soal.js` → bagian paket → perakit → `js/app.js`.

### Skema soal

**TWK/TIU** (`mode: "benar-salah"`):

```js
{
  id: "TWK-001",
  stimulus: "Paragraf (opsional).",
  pertanyaan: "Pertanyaan ...",
  opsi: ["A", "B", "C", "D", "E"],
  jawaban: 1,
  pembahasan: "..."
}
```

**TKP** (`mode: "berbobot"`):

```js
{
  id: "TKP-001",
  pertanyaan: "Situasi ...",
  opsi: [
    { teks: "Pilihan A ...", skor: 3 },
    { teks: "Pilihan B ...", skor: 5 },
    { teks: "Pilihan C ...", skor: 1 },
    { teks: "Pilihan D ...", skor: 4 },
    { teks: "Pilihan E ...", skor: 2 }
  ],
  pembahasan: "Nilai 5 = ..., nilai 1 = ..."
}
```

Aturan data:

- `opsi` tepat 5 (A–E).
- Mode `benar-salah`: `jawaban` wajib 0–4.
- Mode `berbobot`: tiap soal punya skor **1–5** masing-masing sekali.
- `id` soal unik di seluruh paket.
- Baris baru di `pertanyaan` ditulis `\n` (multi-pernyataan).

## Penilaian

| Subtes | Cara hitung | Maksimum |
|---|---|---|
| TWK/TIU | benar × 5 | jumlah soal × 5 |
| TKP | jumlah bobot opsi terpilih | jumlah soal × 5 |

Paket 110 soal: 150 + 175 + 225 = **550**.

## Penyimpanan

| Kunci localStorage | Isi |
|---|---|
| `skd.simulasi.sesi.v1` | sesi ujian yang sedang berjalan |
| `skd.simulasi.riwayat.v1` | ringkasan 20 hasil terakhir |

## Kustomisasi cepat

- **Durasi**: ubah `durasiMenit` pada paket.
- **Nama/judul**: ubah teks di `index.html` bagian `.brand__title`.
- **Warna**: ubah variabel di awal `css/style.css` (`:root`).
- **Timer**: diatur di `js/app.js` (`mulaiTimer`).

## Catatan teknis

Data soal disimpan sebagai **JS**, bukan `.json` murni, karena browser memblokir `fetch()` untuk file lokal (`file://`).

## Batasan

- Figural memakai simbol teks (▲ ► ▼ ◄). Dukungan gambar bisa ditambahkan dengan field baru + tag `<img>`.
- Bobot TKP adalah **estimasi**; BKN tidak mempublikasikan skor resmi tiap opsi.
- Paket 3 disusun dari **tema** materi pihak ketiga; soalnya orisinal, bukan salinan.
- Belum ada anti-kecurangan.
