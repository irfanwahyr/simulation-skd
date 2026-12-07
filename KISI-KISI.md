# Kisi-kisi & Kesesuaian Bank Soal

Sumber: **KepmenPANRB No. 674 Tahun 2026**, Lampiran I poin **F.1** (Ketentuan Seleksi Kompetensi Dasar).

## 1. Pemetaan resmi

### TWK — 5 aspek

| Aspek | Cakupan |
|---|---|
| Nasionalisme | cinta tanah air, kesadaran berbangsa, keberagaman, persatuan |
| Integritas | jujur, tanggung jawab, konsisten, keteguhan moral |
| Bela negara | 5 nilai dasar, kesetiaan Pancasila, rela berkorban, kemampuan awal |
| **Empat konsensus kebangsaan** | Pancasila, UUD 1945, NKRI, Bhinneka Tunggal Ika |
| **Bahasa Indonesia** | pengetahuan kebahasaan + kemampuan berbahasa |

### TIU — 3 kelompok

| Kelompok | Sub-aspek resmi |
|---|---|
| Verbal | silogisme, **penalaran induktif**, analitis |
| Numerik | berhitung, deret angka, perbandingan kuantitatif, soal cerita |
| Figural | serial, analogi, penalaran matriks |

### TKP — 6 aspek

Pelayanan publik · jejaring kerja · sosial budaya · adaptasi TIK · profesionalisme · anti-radikalisme.

## 2. Status kesesuaian aplikasi

| Bagian | Status | Catatan |
|---|---|---|
| Struktur 110 soal (30/35/45) | ✅ sesuai | paket 1–11 |
| Penilaian TWK/TIU (5/0) | ✅ sesuai | — |
| Penilaian TKP (1–5, kosong 0) | ✅ sesuai | — |
| Durasi 100 menit | ✅ sesuai | paket 1–11 |
| Skor maks 550 | ✅ sesuai | 150 + 175 + 225 |
| Cakupan TWK | ✅ sesuai | kelima aspek tersedia lintas paket |
| Cakupan TIU | ✅ sesuai | verbal, numerik, figural |
| Cakupan TKP | ✅ sesuai | keenam aspek di setiap paket |
| **Tag aspek per soal** | ✅ | `data/aspek.js` + `aspek-p11.js` — 1.240 soal |
| **Rekap aspek di hasil** | ✅ | tampil setelah skor per subtes |
| **Soal penalaran induktif** | ✅ | Paket 11 (TIU-1301–1303) |
| **Gambar figural** | ✅ | Paket 11: 10 soal SVG (p11-01–p11-10); paket 1–10 masih simbol teks |

## 3. Penyesuaian yang sudah dilakukan

1. Panel **“Kisi-kisi resmi”** di beranda aplikasi.
2. Istilah: **empat konsensus kebangsaan**, **Bahasa Indonesia**, **adaptasi TIK**.
3. **Analogi** ditempatkan sebagai bagian dari **penalaran induktif**.
4. Field aspek per soal lewat `data/aspek.js` + `aspek-p11.js` dan rekap di layar hasil.
5. **Paket 11**: penalaran induktif, numerik berlapis, dan 10 figural bergambar SVG.
6. Dukungan `gambar` pada skema soal (render `<img>` di soal & pembahasan).

## 4. Catatan

- Kisi-kisi resmi memberi **kerangka aspek**, bukan rincian butir soal.
- Pola figural memakai taksonomi umum: rotasi, refleksi, alternasi, progresi, posisi, kombinasi ([AssessmentDay](https://www.assessmentday.co.uk/inductive_reasoning.htm)); format matriks 3×3 merujuk Raven's Progressive Matrices ([Wikipedia](https://en.wikipedia.org/wiki/Raven%27s_Progressive_Matrices)).
- Semua soal figural Paket 11 **orisinal**, dibuat untuk menggabungkan 2–3 aturan sekaligus.
- Paket 11 adalah simulasi penuh 110 soal dengan tingkat kesulitan tertinggi.
- Figural di paket 1–10 masih simbol teks; Paket 11 sudah bergambar.
- Jika ingin semua figural bergambar, perlu membuat aset untuk 100 soal figural lainnya.
