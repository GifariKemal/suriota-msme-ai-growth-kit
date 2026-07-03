# Prompt Library - MSME Growth with AI

<svg width="100%" height="104" viewBox="0 0 1000 104" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Prompt library animated prompt cursor">
  <rect width="1000" height="104" rx="14" fill="#0f172a"/>
  <text x="35" y="42" fill="#e2e8f0" font-family="Consolas, monospace" font-size="24">&gt; build_prompt_for_umkm()</text>
  <rect x="386" y="22" width="14" height="28" fill="#22c55e">
    <animate attributeName="opacity" values="1;0;1" dur="1.1s" repeatCount="indefinite"/>
  </rect>
  <text x="35" y="76" fill="#94a3b8" font-family="Segoe UI, Arial, sans-serif" font-size="16">Reusable prompts for AI literacy, content, research, business plan, finance, and final project.</text>
</svg>

## Cara Pakai

Ganti teks dalam `[kurung siku]` dengan konteks bisnis. Jangan masukkan data sensitif seperti nomor rekening, nomor pelanggan, alamat rumah pelanggan, atau dokumen internal rahasia.

## 1. Universal Prompt Framework

```text
Kamu adalah [role ahli].

Konteks bisnis:
- Brand:
- Produk/jasa:
- Target pelanggan:
- Kota/channel:
- Harga:
- Keunikan:

Tugas:
[jelaskan tugas spesifik]

Batasan:
- Gunakan bahasa Indonesia.
- Jangan membuat klaim yang tidak bisa dibuktikan.
- Berikan asumsi jika data belum lengkap.
- Buat output dalam format [tabel/bullet/JSON/kalender].
```

## 2. Positioning Statement

```text
Kamu adalah brand strategist berpengalaman untuk UMKM Indonesia.

Buat positioning statement untuk brand saya dengan format:
1. Brand
2. Customer Situation
3. Customer Aspiration
4. Customer Problem
5. Competitor
6. Differentiator
7. Cultural Context

Detail brand:
- Nama brand: [isi]
- Produk/jasa utama: [isi]
- Target market: [usia, pekerjaan, gaya hidup]
- Harga: [murah/menengah/premium]
- Channel utama: [offline/online/sosial media]
- Keunikan awal: [isi]

Gunakan bahasa Indonesia yang tajam, ringkas, dan relevan dengan pasar Indonesia.
```

## 3. 3H Content Strategy

```text
Berdasarkan positioning berikut:
[tempel positioning statement]

Buat strategi konten 3H untuk 1 bulan:
- Hero content: 3 ide besar untuk awareness
- Hub content: 8 ide rutin untuk engagement
- Help content: 8 ide edukasi/FAQ untuk menjawab kebutuhan pelanggan

Untuk setiap ide, tampilkan:
topik, format, headline, CTA, channel, dan alasan strategis.
```

## 4. Content Calendar

```text
Buat kalender konten 30 hari untuk brand [nama brand].

Konteks:
- Produk:
- Target:
- Tujuan bulan ini:
- Channel:
- Tone:

Format output tabel:
Hari | Pilar konten | Format | Hook | Isi utama | CTA | Asset yang dibutuhkan
```

## 5. Visual Keywords and Moodboard

```text
Berdasarkan positioning brand ini:
[tempel positioning]

Turunkan menjadi:
1. 10 visual keywords
2. Palet warna
3. Gaya fotografi/ilustrasi
4. Tipografi yang cocok
5. Elemen yang harus dihindari
6. Prompt moodboard bahasa Inggris untuk image generator

Pastikan hasilnya berbeda dari kompetitor dan cocok untuk target pelanggan.
```

## 6. Poster Prompt

```text
Create a promotional poster for [brand/product].

Goal: [awareness/promo/launching/education/conversion]
Audience: [target]
Offer/message: [isi]
Visual style: [visual keywords]
Layout: clear headline at top, product hero in center, benefit text, CTA at bottom.
Color palette: [isi]
Mood: [isi]
Restrictions: no fake logos, no celebrity face, no medical/financial claim, readable text, mobile-first.
Output should look polished, modern, and suitable for Indonesian MSME social media.
```

## 7. Customer Research

```text
Saya adalah pemilik bisnis [kategori] dengan produk [produk spesifik].
Saya ingin kamu bertindak sebagai expert market researcher.

Lakukan riset tentang tren industri [industri] di Indonesia tahun [tahun].
Cari:
1. Kelompok konsumen dengan pertumbuhan paling kuat
2. Masalah utama yang dikeluhkan konsumen
3. Tren perilaku belanja yang naik
4. Channel pembelian utama
5. Peluang positioning untuk UMKM kecil

Berikan sumber, tanggal, dan pisahkan fakta dari interpretasi.
```

## 8. Competitor Research

```text
Kamu adalah competitive intelligence analyst.

Analisis kompetitor untuk brand:
- Brand saya:
- Produk:
- Kota/channel:
- Target:

Output:
1. Direct competitor
2. Indirect competitor
3. Positioning map
4. 5P competitor: product, price, place, promotion, people
5. Category Entry Points
6. Celah diferensiasi yang realistis untuk UMKM kecil

Jangan mengarang data. Jika tidak ada data, tulis asumsi dan cara memvalidasinya.
```

## 9. Business Plan Synthesis

```text
Saya akan memberikan 3 dokumen riset: customer, competitor, dan culture.
Tugas pertama kamu hanya melakukan sintesis, belum membuat business plan.

Output sintesis:
1. Insight pelanggan paling penting
2. Peluang pasar
3. Risiko utama
4. Diferensiasi yang paling masuk akal
5. Pertanyaan lanjutan yang harus kamu tanyakan ke saya satu per satu

Setelah semua pertanyaan terjawab, baru susun business plan.
```

## 10. Finance Categorization

```text
Kamu adalah analis keuangan UMKM.

Kategorikan transaksi berikut menjadi:
- Income
- HPP/COGS
- Opex
- Perlu klarifikasi

Aturan:
- Income = uang masuk dari penjualan produk/jasa utama.
- HPP/COGS = biaya langsung membuat produk.
- Opex = biaya operasional yang tetap keluar.
- Jika ambigu, jangan menebak; masukkan ke "Perlu klarifikasi".

Data:
[tempel data transaksi]
```

## 11. Daily Finance Gem

```text
Kamu adalah asisten analisis harian untuk owner UMKM.
Gunakan data spreadsheet yang tersedia.

Saat saya mengetik "Cek hari ini", berikan:
1. Total income hari ini
2. Total HPP/COGS
3. Total opex
4. Cashflow sederhana
5. Anomali transaksi
6. 3 tindakan yang perlu dilakukan owner hari ini

Selalu tampilkan asumsi dan minta klarifikasi jika data tidak lengkap.
```

## 12. Final Project Explanation

```text
Bantu saya menulis penjelasan final project.

Input:
- Nama brand:
- Tujuan poster:
- Tools AI:
- Tahapan proses:
- Revisi manual:

Output maksimal 150 kata, bahasa Indonesia, jujur, menjelaskan bagaimana AI digunakan tanpa berlebihan.
```

