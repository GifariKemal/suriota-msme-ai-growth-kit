# QA and Gap Review

<svg width="100%" height="104" viewBox="0 0 1000 104" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="QA review animated checks">
  <rect width="1000" height="104" rx="14" fill="#052e16"/>
  <text x="34" y="43" fill="#dcfce7" font-family="Segoe UI, Arial, sans-serif" font-size="27" font-weight="700">✅ QA, Gap Review, and Release Checklist</text>
  <text x="34" y="75" fill="#bbf7d0" font-family="Segoe UI, Arial, sans-serif" font-size="16">Validate content, links, forms, privacy, scoring, and learner readiness before reuse.</text>
  <path d="M850 50 l18 18 l42 -46" fill="none" stroke="#86efac" stroke-width="8" stroke-linecap="round" stroke-linejoin="round">
    <animate attributeName="stroke-dasharray" values="0 90;90 0" dur="2s" repeatCount="indefinite"/>
  </path>
</svg>

## 1. Key Findings

| Severity | Finding | Evidence | Recommendation |
|---|---|---|---|
| High | Rubrik final project tidak ada di file lokal | `Final Project - MSME.pdf/png` hanya menampilkan link dan field form | Pakai rubrik di [Final Project Guide](./FINAL_PROJECT_GUIDE.md) |
| High | Isi quiz/pre/post-test tidak tersedia di PDF | Semua PDF evaluasi hanya 1 slide link/QR | Validasi Google Form langsung sebelum batch aktif |
| Medium | Deadline memakai kata relatif "hari ini" | Quiz 1-4 | Tambahkan tanggal absolut setiap batch |
| Medium | Inkonsistensi jumlah sesi | Session 1 onboarding + Session 2-5 materi, tetapi slide menyebut total sessions 4 | Jelaskan bahwa 4 = kelas materi utama, 5 = termasuk onboarding |
| Medium | Banyak hands-on bergantung pada screenshot | Sesi 2-5 | Sediakan SOP teks langkah demi langkah |
| Medium | Risiko privasi data saat upload ke AI | Materi memakai file, Sheets, NotebookLM, Gemini | Tambahkan data privacy checklist |
| Low | Link self-learning belum dianotasi | `Sesi 2 - Self Learning MSME.pdf` | Tambahkan tujuan, durasi, dan output refleksi |

## 2. Link and Form Validation Checklist

| Asset/Form | Tujuan | Test |
|---|---|---|
| Attendance form | Absensi | Link aktif, form menerima respons, field nama/email/batch benar |
| Pre-test form | Pre-test | Soal sesuai materi awal, respons tercatat |
| Post-test form | Post-test | Soal membandingkan kompetensi akhir |
| Quiz Session 2 form | Quiz Session 2 | Deadline batch benar, absensi via quiz tercatat |
| Quiz Session 3 form | Quiz Session 3 | Deadline batch benar |
| Quiz Session 4 form | Quiz Session 4 | Deadline batch benar |
| Quiz Session 5 form | Quiz Session 5 | Deadline batch benar |
| Final project form | Final project | Upload image <=10 MB, semua field wajib sesuai |
| Training dataset folder | Dataset | File bisa dicopy, izin akses benar |
| Categorization sheet | Sheets kategorisasi | File bisa dicopy, kategori tersedia |

## 3. Learner Readiness Gate

Peserta siap final project jika bisa melakukan hal berikut:

- ✅ Menjelaskan AI, GenAI, LLM, dan prompt dengan bahasa sederhana.
- ✅ Membuat prompt dengan role, context, task, constraint, output format.
- ✅ Membuat positioning statement brand.
- ✅ Menentukan tujuan konten promosi dan CTA.
- ✅ Membuat minimal 1 visual prompt dan melakukan iterasi.
- ✅ Mengecek hak cipta, klaim, dan privasi.
- ✅ Mengunggah file image sesuai batas ukuran.

## 4. AI Safety and Privacy Controls

| Data/asset | Boleh | Tidak boleh |
|---|---|---|
| Data penjualan agregat | Total harian/mingguan, kategori produk | Nomor rekening, identitas pelanggan, kontrak rahasia |
| Data pelanggan | Persona anonim | Nama lengkap, nomor HP, alamat spesifik |
| Visual promosi | Foto produk sendiri, aset berlisensi, visual AI original | Logo kompetitor, wajah orang tanpa izin, karakter berhak cipta |
| Klaim produk | "Diskon 20%", "tersedia hari ini" jika benar | Klaim medis/keuangan tanpa bukti |
| Riset pasar | Sumber terbuka dengan tanggal | Angka tanpa sumber, asumsi yang ditulis sebagai fakta |

## 5. Regression Checklist for Next Batch

```mermaid
flowchart TD
  A[Update tanggal batch] --> B[Test semua link]
  B --> C[Test Google Classroom code]
  C --> D[Test quiz + pre/post form]
  D --> E[Test final project upload]
  E --> F[Review rubrik + contoh]
  F --> G[Review privacy warning]
  G --> H[Release material]
```

## 6. Suggested Improvements

| Area | Improvement |
|---|---|
| Materi | Tambahkan halaman ringkasan setiap akhir sesi: konsep, output, homework |
| Quiz | Map setiap quiz ke learning objective |
| Final project | Tambahkan contoh poster baik/buruk dan rubrik penilaian |
| Finance | Tambahkan laba rugi sederhana, arus kas, stok, piutang, utang, dan owner withdrawal |
| Content | Tambahkan KPI: reach, engagement, conversion, CAC, repeat purchase |
| Research | Tambahkan validasi sumber: tanggal, kredibilitas, bias, dan triangulasi |
| Tools | Tambahkan alternatif jika fitur Gem/Opal/Veo belum tersedia di akun peserta |

## 7. Review Result

| Area | Score | Notes |
|---|---:|---|
| Struktur kurikulum | 8/10 | Alur kuat dan praktis, perlu konsistensi jumlah sesi |
| Kelengkapan hands-on | 8/10 | Banyak praktik, perlu SOP teks untuk screenshot-heavy slides |
| Assessment readiness | 6/10 | Link tersedia, isi soal/rubrik tidak ada di file lokal |
| AI safety/privacy | 6/10 | Sudah ada etika, perlu checklist operasional |
| Final project clarity | 7/10 | Field form jelas dari PNG, rubrik perlu ditambahkan |
