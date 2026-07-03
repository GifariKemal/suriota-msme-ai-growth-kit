# MSME AI Knowledge Base

<svg width="100%" height="118" viewBox="0 0 1000 118" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Knowledge base animated header">
  <rect width="1000" height="118" rx="14" fill="#111827"/>
  <g fill="none" stroke-width="3">
    <path d="M70 70 H240 C310 70 320 36 390 36 H520 C610 36 610 82 705 82 H930" stroke="#38bdf8" opacity=".95">
      <animate attributeName="stroke-dasharray" values="0 900;180 720;900 0" dur="5s" repeatCount="indefinite"/>
    </path>
    <path d="M70 48 H180 C270 48 280 92 380 92 H520 C610 92 650 52 760 52 H930" stroke="#f59e0b" opacity=".82">
      <animate attributeName="stroke-dasharray" values="900 0;220 680;0 900" dur="6s" repeatCount="indefinite"/>
    </path>
  </g>
  <text x="46" y="44" fill="#f9fafb" font-family="Segoe UI, Arial, sans-serif" font-size="27" font-weight="700">📘 End-to-End MSME AI Program Map</text>
  <text x="46" y="79" fill="#d1d5db" font-family="Segoe UI, Arial, sans-serif" font-size="16">Onboarding → AI prompting → content → research → business plan → finance → final project</text>
</svg>

## 1. Executive Summary

Dokumen ini merangkum seluruh file pada workspace `MSME Hacktiv-8`: 14 PDF dan 1 PNG. Materi membentuk program "Maju Bareng AI - Boosting MSME Growth through AI", yaitu pelatihan praktis untuk membantu pelaku UMKM memakai AI dalam operasional, konten promosi, riset pasar, business plan, dan analisis keuangan.

Pola pembelajaran yang terbaca:

| Tahap | Fokus | Output peserta |
|---|---|---|
| Session 1 | Onboarding, platform, aturan absensi, quiz, sertifikat | Peserta siap masuk Google Classroom, grup, dan form tugas |
| Session 2 | AI, Generative AI, etika, prompting, Gemini, Gem, Opal, NotebookLM | Prompt dasar, custom assistant, workflow mini-app, ringkasan sumber |
| Session 3 | Strategi marketing, positioning, 3H content, visual brand, Veo/Flow | Kalender konten, moodboard, poster/katalog/video berbasis AI |
| Session 4 | Customer research, competitor research, culture research, business plan | Dokumen riset, sintesis, deck business plan |
| Session 5 | Pencatatan uang, kategorisasi transaksi, analisis harian/mingguan/bulanan | Sheet rapi, Gem analisis keuangan, insight strategis |
| Final Project | Poster promosi AI untuk brand/MSME | Image poster, nama brand, tujuan konten, tools AI, penjelasan proses |

## 2. Inventory File

| File | Lokasi | Jenis | Halaman/ukuran | Fungsi |
|---|---|---|---|---|
| `Absensi - MSME.pdf` | `materials/04-assessments/` | PDF | 1 halaman | Local source references attendance form |
| `Pre-Test - MSME.pdf` | `materials/04-assessments/` | PDF | 1 halaman | Local source references pre-test form |
| `Post-Test - MSME.pdf` | `materials/04-assessments/` | PDF | 1 halaman | Local source references post-test form |
| `Quiz 1 - MSME.pdf` | `materials/04-assessments/` | PDF | 1 halaman | Local source references Session 2 quiz |
| `Quiz 2 - MSME.pdf` | `materials/04-assessments/` | PDF | 1 halaman | Local source references Session 3 quiz |
| `Quiz 3 - MSME.pdf` | `materials/04-assessments/` | PDF | 1 halaman | Local source references Session 4 quiz |
| `Quiz 4 - MSME.pdf` | `materials/04-assessments/` | PDF | 1 halaman | Local source references Session 5 quiz |
| `Final Project - MSME.pdf` | `materials/05-final-project/` | PDF | 1 halaman | Local source references final submission form |
| `Final Project - MSME.png` | `materials/05-final-project/` | PNG | 603 x 1004 | Screenshot field Google Form final project |
| `Sesi 1 - Materi MSME.pdf` | `materials/01-onboarding/` | PDF | 17 halaman | Onboarding program |
| `Sesi 2 - Materi MSME.pdf` | `materials/02-live-sessions/` | PDF | 124 halaman | AI dan prompting |
| `Sesi 2 - Self Learning MSME.pdf` | `materials/03-self-learning/` | PDF | 1 halaman | Link belajar mandiri |
| `Sesi 3 - Materi MSME.pdf` | `materials/02-live-sessions/` | PDF | 177 halaman | Ideasi dan pembuatan konten AI |
| `Sesi 4 - Materi MSME.pdf` | `materials/02-live-sessions/` | PDF | 86 halaman | Riset pasar dan business plan |
| `Sesi 5 - Materi MSME.pdf` | `materials/02-live-sessions/` | PDF | 81 halaman | Laporan dan analisis keuangan |

### Catatan Ekstraksi

Semua PDF dapat diekstrak. Beberapa halaman materi utama berisi screenshot atau gambar tanpa text layer, sehingga detail kecil di dalam gambar tidak selalu terbaca oleh ekstraktor PDF. Slide yang penting tetap bisa dipahami dari judul, instruksi utama, dan konteks rangkaian materi.

## 3. Curriculum Workflow

```mermaid
flowchart TD
  S1["Session 1<br/>Onboarding"] --> S2["Session 2<br/>AI + Prompting"]
  S2 --> S3["Session 3<br/>Content Creation"]
  S3 --> S4["Session 4<br/>Market Research + Business Plan"]
  S4 --> S5["Session 5<br/>Financial Report"]
  S5 --> FP["Final Project<br/>AI Promo Poster"]

  S2 --> A1["AI literacy<br/>ethics<br/>prompting"]
  S3 --> A2["Positioning<br/>3H content<br/>visual assets"]
  S4 --> A3["Customer<br/>competitor<br/>culture research"]
  S5 --> A4["Cashflow<br/>HPP/COGS<br/>Opex<br/>daily-weekly-monthly insight"]
```

## 4. Session-by-Session Analysis

### 4.1 Session 1 - Onboarding

🎯 Tujuan: memastikan peserta memahami program, jadwal, platform, kewajiban, dan syarat sertifikat.

| Komponen | Detail |
|---|---|
| Program | Maju Bareng AI, jalur MSME: Boosting MSME Growth through AI |
| Penyelenggara | Hacktiv8, didukung Google.org dan Asian Development Bank |
| Platform | Google Meet, WhatsApp Group, Google Form, Google Classroom, Kodeid |
| Aktivitas wajib | Presence, pre-test, quiz, post-test, final project |
| Sertifikat | Berdasarkan penyelesaian presence, quiz, dan final project |

Workflow onboarding:

1. Buat akun Kodeid.
2. Join WhatsApp Group.
3. Buka `classroom.google.com`.
4. Gunakan akun Gmail personal.
5. Ambil kode Google Classroom dari email dengan keyword "Maju Bareng AI".
6. Join sebagai student.
7. Ikuti sesi, isi presensi, quiz, dan final project.

Gap penting:

| Gap | Dampak | Perbaikan |
|---|---|---|
| Slide menyebut `Total Sessions: 4`, tetapi journey menampilkan Session 1-5 | Peserta/fasilitator bisa bingung | Tegaskan Session 1 = onboarding, Session 2-5 = kelas materi utama |
| Checklist sertifikat berbeda terkait pre-test | Aturan kelulusan tidak konsisten | Buat tabel requirement tunggal |
| Tidak ada SOP troubleshooting Google Classroom | Risiko peserta tertahan di awal | Tambahkan FAQ akun, kode kelas, email tidak masuk, link mati |

### 4.2 Session 2 - AI and Prompting

🎯 Tujuan: membangun literasi AI praktis dan kemampuan memberi instruksi yang jelas kepada AI.

| Konsep | Definisi kerja untuk peserta UMKM |
|---|---|
| AI | Sistem komputer yang meniru penalaran, pembelajaran, pengambilan keputusan, dan pemecahan masalah |
| Generative AI | AI yang membuat konten baru seperti teks, gambar, video, musik, atau ide |
| Machine Learning | Komputer belajar dari data untuk menemukan pola tanpa diprogram langkah demi langkah |
| LLM | Model bahasa besar yang memahami dan menghasilkan bahasa manusia |
| Prompt | Instruksi, konteks, data, dan format output yang diberikan ke AI |

Prinsip prompting:

| Elemen prompt | Contoh isi |
|---|---|
| Role | "Kamu adalah brand strategist untuk UMKM makanan ringan." |
| Context | Produk, target market, harga, channel, kota, keunikan |
| Task | Buat ide konten, analisis data, ringkas dokumen, susun strategi |
| Constraint | Bahasa Indonesia, ringkas, tidak membuat klaim medis, tone ramah |
| Output format | Tabel, bullet, JSON, kalender, script, deck outline |

Workflow tools:

```mermaid
flowchart LR
  P[Prompt jelas] --> G[Gemini / ChatGPT]
  G --> GEM[Gem: assistant kustom]
  G --> OPAL[Opal: mini workflow]
  G --> NLM[NotebookLM: source-grounded analysis]
  NLM --> OUT[Ringkasan, FAQ, deck, insight]
```

Etika dan batasan AI:

| Risiko | Kontrol |
|---|---|
| Halusinasi fakta | Wajib cek sumber, tanggal, angka, dan klaim |
| Privasi data | Jangan unggah data pelanggan sensitif, rekening, identitas, kontrak rahasia |
| Bias output | Uji dengan persona berbeda dan cek bahasa diskriminatif |
| Hak cipta | Hindari meniru brand/artist/logo orang lain |
| Klaim promosi | Jangan membuat klaim kesehatan/keuangan tanpa bukti |

### 4.3 Session 2 - Self Learning

🎯 Tujuan: pendalaman mandiri tentang AI, Gemini, NotebookLM, dan etika.

| Link | Fungsi belajar |
|---|---|
| YouTube `https://youtu.be/EOmgC3-hznM?feature=shared` | Pengantar tambahan |
| SBA AI for small business | Manfaat dan risiko AI untuk usaha kecil |
| Google Gemini blog | Pengenalan Gemini dan kemampuan multimodal |

Tambahan yang disarankan: beri estimasi durasi, prioritas link, output refleksi, dan 3 pertanyaan cek pemahaman.

### 4.4 Session 3 - Ideation and Content Creation

🎯 Tujuan: mengubah strategi brand menjadi konten visual dan video berbasis AI.

| Area | Materi |
|---|---|
| Strategy vs plan | Strategi adalah pilihan terintegrasi untuk menang, bukan daftar aktivitas |
| STP | Segmentation, Targeting, Positioning |
| Positioning statement | Brand, customer situation, aspiration, problem, competitor, differentiator, cultural context |
| Messy Middle | Konsumen bergerak bolak-balik antara eksplorasi dan evaluasi sebelum membeli |
| 3H Content | Hero, Hub, Help |
| Visual system | Narasi brand, visual keywords, moodboard, prompt style JSON |
| AI execution | Poster, logo, foto produk, katalog, video Flow/Veo |

Workflow produksi konten:

```mermaid
flowchart TD
  B[Brand input] --> PS[Positioning statement]
  PS --> H[3H content strategy]
  H --> CAL[Content calendar 1 bulan]
  PS --> VK[Visual keywords]
  VK --> MB[Moodboard]
  MB --> PJ[Prompt style JSON]
  PJ --> ASSET[Logo / product photo / poster / catalog]
  ASSET --> VIDEO[Image scenes + dialog + Veo prompt]
```

Kualitas konten yang harus dijaga:

| Quality gate | Pertanyaan validasi |
|---|---|
| Relevansi target | Apakah konten bicara ke customer yang tepat? |
| Konsistensi brand | Apakah tone, warna, visual, dan pesan tidak berubah-ubah? |
| Kejelasan CTA | Apakah audiens tahu harus melakukan apa setelah melihat konten? |
| Keterbacaan | Apakah teks tetap terbaca di layar HP? |
| Etika | Apakah tidak meniru brand lain atau membuat klaim berlebihan? |

### 4.5 Session 4 - Market Research and Business Plan

🎯 Tujuan: membuat business plan berbasis riset pelanggan, kompetitor, dan budaya.

| Riset | Pertanyaan utama | Output |
|---|---|---|
| Customer research | Siapa pelanggan paling potensial, masalahnya apa, perilaku belanjanya bagaimana? | Segmentasi dan insight pelanggan |
| Competitor research | Siapa direct/indirect competitor, positioning mereka apa, celah pasarnya di mana? | Peta kompetitor dan peluang diferensiasi |
| Culture research | Tren budaya apa yang memengaruhi kategori bisnis? | Narasi yang relevan dengan konteks lokal |
| Business plan | Bagaimana bisnis menang secara realistis? | Executive summary, strategy, execution plan, finance outline |

Segmentasi:

| Jenis | Contoh |
|---|---|
| Geographic | Kota, wilayah, urban/rural, kepadatan |
| Demographic | Usia, gender, pendapatan, pendidikan, ukuran keluarga |
| Psychographic | Gaya hidup, nilai, kepribadian, minat |
| Behavioural | Frekuensi beli, loyalitas, respons promosi, momen pembelian |

Workflow business plan:

```mermaid
flowchart LR
  CR[Customer research] --> SYN[Synthesis]
  COR[Competitor research] --> SYN
  CUR[Culture research] --> SYN
  SYN --> INTERVIEW[AI interview one-by-one]
  INTERVIEW --> BP[Business plan]
  BP --> DOC[Google Docs]
  DOC --> DECK[NotebookLM deck outline]
```

### 4.6 Session 5 - Financial Report

🎯 Tujuan: menjadikan data transaksi sebagai insight strategis, bukan sekadar catatan.

| Konsep | Definisi |
|---|---|
| Income | Uang masuk dari penjualan produk/jasa |
| HPP/COGS | Biaya langsung untuk membuat produk; keluar jika ada produksi/penjualan |
| Opex | Biaya operasional yang tetap perlu dibayar, seperti sewa, gaji, listrik, internet |
| Cashflow sederhana | Income - HPP/COGS - Opex |
| Insight | Rekomendasi yang bisa dipakai owner untuk mengambil keputusan |

Workflow analisis keuangan:

```mermaid
flowchart TD
  RAW[Data transaksi] --> CAT[Kategorisasi: income / COGS / opex]
  CAT --> SHEET[Google Sheets rapi]
  SHEET --> DAILY[Gem harian: anomaly + cash check]
  SHEET --> WEEKLY[Gem mingguan: trend + tactical action]
  SHEET --> MONTHLY[Gem bulanan: profit + runway + strategy]
  DAILY --> DEC[Owner decision]
  WEEKLY --> DEC
  MONTHLY --> DEC
```

Quality gate keuangan:

| Gate | Standar |
|---|---|
| Data bersih | Tidak ada tanggal kosong, angka tidak valid, kategori ambigu |
| Rumus pembanding | Total manual/Sheets dibandingkan dengan output AI |
| Threshold | Rasio HPP, burn rate, dan runway disesuaikan dengan jenis bisnis |
| Human review | Owner tetap mengecek rekomendasi AI sebelum eksekusi |

## 5. Final Project Synthesis

Final project yang tersirat dari PDF dan PNG adalah pembuatan poster promosi berbasis AI untuk brand/MSME.

Field form final project:

| Field | Keterangan |
|---|---|
| Nama brand | Brand nyata, brand impian, atau produk favorit sesuai instruksi materi |
| Tujuan konten promosi | Awareness, promo, launching, edukasi, traffic, conversion |
| Tools AI yang digunakan | Gemini, ChatGPT, Canva AI, NotebookLM, Veo/Flow, Opal, dll |
| Penjelasan penggunaan AI | Bagaimana AI membantu ide, prompt, visual, copywriting, iterasi |
| Upload poster | File image maksimal 10 MB |
| Izin publikasi | Ya/Tidak untuk penggunaan oleh tim Hacktiv8 |

Detail lengkap ada di [Final Project Guide](./FINAL_PROJECT_GUIDE.md).

## 6. External Knowledge Used

| Sumber | Insight yang dipakai |
|---|---|
| [SBA - AI for small business](https://www.sba.gov/business-guide/manage-your-business/ai-small-business) | AI membantu efisiensi, keputusan bisnis, konten, customer service; risiko meliputi IP, keamanan data, trust, etika |
| [Google AI Principles](https://ai.google/responsibility/principles/) | AI governance perlu risk assessment, testing, mitigation, monitoring |
| [Google Gemini introduction](https://blog.google/technology/ai/google-gemini-ai/#introducing-gemini) | Gemini dirancang multimodal untuk teks, kode, audio, gambar, dan video; safety dan responsibility menjadi bagian desain |
| [NotebookLM](https://notebooklm.google/) | NotebookLM source-grounded, memberi citation, mengurangi hallucination, cocok untuk sintesis dokumen |

## 7. Glossary

| Istilah | Makna singkat |
|---|---|
| AI | Kecerdasan buatan untuk membantu analisis, keputusan, otomasi |
| Generative AI | AI pembuat konten baru |
| LLM | Large Language Model, model bahasa skala besar |
| Prompt engineering | Teknik menyusun instruksi agar output AI relevan |
| Gem | Asisten kustom di Gemini |
| Opal | Workflow/mini-app berbasis AI |
| NotebookLM | AI research assistant berbasis sumber yang diunggah |
| STP | Segmentation, Targeting, Positioning |
| 3H Content | Hero, Hub, Help content |
| CEP | Category Entry Point, pemicu mental untuk membeli kategori |
| HPP/COGS | Biaya produksi langsung |
| Opex | Biaya operasional |
| Burn rate | Kecepatan uang keluar |
| Runway | Perkiraan lama bisnis bertahan dengan kas tersedia |
