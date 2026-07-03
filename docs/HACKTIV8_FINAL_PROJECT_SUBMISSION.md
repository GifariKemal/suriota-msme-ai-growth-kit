# Hacktiv8 Final Project Submission - SURIOTA

<svg width="100%" height="112" viewBox="0 0 980 112" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="SURIOTA final project status">
  <defs>
    <linearGradient id="g" x1="0" x2="1">
      <stop offset="0%" stop-color="#061418"/>
      <stop offset="58%" stop-color="#093237"/>
      <stop offset="100%" stop-color="#1f1308"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="3.5" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>
  <rect width="980" height="112" rx="18" fill="url(#g)"/>
  <rect x="12" y="12" width="956" height="88" rx="14" fill="none" stroke="#2af3ef" stroke-opacity=".55"/>
  <circle cx="64" cy="56" r="14" fill="#ff912f" filter="url(#glow)">
    <animate attributeName="r" values="11;16;11" dur="1.8s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values=".72;1;.72" dur="1.8s" repeatCount="indefinite"/>
  </circle>
  <text x="96" y="49" fill="#f7ffff" font-family="Segoe UI, Arial, sans-serif" font-size="28" font-weight="700">FINAL PROJECT READY</text>
  <text x="96" y="78" fill="#a8cfd0" font-family="Segoe UI, Arial, sans-serif" font-size="18">Poster promosi AI untuk SRT-MGATE-1210 | upload image di bawah 10 MB</text>
  <text x="780" y="62" fill="#2af3ef" font-family="Segoe UI, Arial, sans-serif" font-size="22" font-weight="700">SURIOTA</text>
</svg>

## File Siap Upload

| Kebutuhan | File | Status |
|---|---|---|
| Poster final PNG | [`assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster.png`](../assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster.png) | **Siap upload**, polished, 1440 x 2560, sekitar 3.73 MB |
| Poster final JPG | [`assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster_Backup.jpg`](../assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster_Backup.jpg) | Cadangan upload, sekitar 808 KB |
| Source dan kandidat imagegen | Local-only under `output/final_project/` | Tidak dipublish agar repo tetap ringkas |

![Poster Final SURIOTA SRT-MGATE-1210](../assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster.png)

## Jawaban Form Hacktiv8

| Pertanyaan | Jawaban final |
|---|---|
| Apa nama brandmu? | **SURIOTA** |
| Apa tujuan konten promosimu? | Membangun awareness dan mendorong calon pelanggan industri untuk melakukan konsultasi/demo teknis SRT-MGATE-1210, yaitu gateway industri yang membantu menghubungkan perangkat RS-485 / Modbus RTU-TCP ke MQTT, cloud, dan dashboard monitoring. |
| Tools AI apa saja yang Anda gunakan? | **Codex**, **imagegen**, **NotebookLM**, dan web research untuk referensi visual/market kategori Industrial IoT. |
| Bagaimana Anda memanfaatkan AI dalam pembuatan poster promosi ini? | AI digunakan untuk menganalisis materi produk SURIOTA, menyusun positioning dan copy promosi, mencari referensi visual Industrial IoT, lalu membuat poster final secara langsung menggunakan imagegen dengan referensi aset brand SURIOTA. Hasilnya di-humanize agar terlihat seperti iklan B2B industrial yang realistis, lalu direview dari sisi keterbacaan teks, visual produk, CTA, ukuran file, dan keamanan klaim. Tidak ada layout/logo/text overlay Python pada kandidat upload utama; export FHD hanya resize dari hasil imagegen. |
| Berikan hasil poster promosi Anda yang dibuat dengan AI di sini | Upload file: `assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster.png` |
| Apakah Anda bersedia jika final project-mu digunakan oleh tim Hacktiv8 untuk keperluan publikasi? | **Ya, bersedia.** |

## Copy Poster

| Elemen | Teks |
|---|---|
| Brand | SURIOTA |
| Produk | SRT-MGATE-1210 |
| Headline | Hubungkan Modbus ke Dashboard IoT |
| Deskripsi | RS-485 / Modbus RTU-TCP ke MQTT & Cloud |
| Feature chips | BLE Config; WiFi + Ethernet; RS-485 Industrial; Dukungan Lokal |
| CTA | Konsultasi Integrasi 15 Menit |

## Workflow Pembuatan

```mermaid
flowchart LR
    A[Materi Hacktiv8 + aset SURIOTA] --> B[NotebookLM & product analysis]
    B --> C[Market dan visual research]
    C --> D[Load aset brand SURIOTA]
    D --> E[Prompt imagegen humanized FHD]
    E --> F[Iterasi dan pilih visual final]
    F --> G[Export FHD tanpa overlay desain]
    G --> H[QA: ukuran, logo, keterbacaan, klaim aman]
    H --> I[PNG siap upload]
```

## Prompt Imagegen yang Dipakai

```text
Use case: ads-marketing
Asset type: final full imagegen promotional poster, vertical FHD 9:16, large high-resolution poster for Hacktiv8 upload and SURIOTA social media.
Input images visible in context: use the real SURIOTA logo references and the SURIOTA Modbus Gateway infographic as brand/content references. The SURIOTA logo must appear clearly at top-left with the green-teal brand style and the text "PT Surya Inovasi Prioritas" underneath.

Primary request: Create the final polished poster for SURIOTA SRT-MGATE-1210 Industrial Modbus Gateway. Make it look like a credible B2B industrial automation campaign designed by a human product marketer, not like a synthetic AI concept image.

Design direction: realistic premium product brochure meets LinkedIn industrial ad. Use an authentic light-to-dark editorial layout: off-white left content area, real factory/panel environment on the right, muted teal brand accents, small orange CTA accent. Keep it grounded, practical, and trustworthy.

Subject/product: realistic compact black DIN-rail industrial gateway on a metal DIN rail in an electrical/control panel, with RS-485 terminal block, Ethernet/LAN port, status LEDs, neat cable ferrules, screws, DIN rail texture, sensor/flowmeter nearby, and a modest dashboard monitor in the background. Hardware should look manufacturable and not sci-fi.

Composition: vertical FHD 9:16, product dominant on the right side, brand/header and copy on the left side. Give the poster breathing room, professional margins, clean hierarchy, no crowded microtext. Use a large product beauty shot with realistic depth of field.

Text to render exactly, no other marketing text:
"SURIOTA"
"PT Surya Inovasi Prioritas"
"SRT-MGATE-1210"
"Industrial Modbus Gateway"
"Hubungkan Modbus ke Dashboard IoT"
"RS-485 | Modbus RTU/TCP | MQTT | Cloud"
"BLE Config"
"WiFi + Ethernet"
"Dukungan Lokal Indonesia"
"Konsultasi Integrasi 15 Menit"
"suriota.com"

Typography: clean modern sans-serif, engineering brochure style, readable at mobile size, crisp letters, high contrast. Use the SURIOTA brand green-teal, dark graphite text, and orange accent only for CTA/highlight.

Humanize/anti-AI constraints: no cyberpunk neon overload, no magical floating hardware, no impossible ports, no random extra text, no gibberish paragraphs, no fake brand names, no warped logo, no misspellings, no plastic toy feel, no overclaim words, no people, no watermark. Dashboard can show charts but avoid tiny unreadable labels. Make the final poster look like a real SURIOTA ad ready to submit.
```

## QA dan Guardrail Klaim

| Area cek | Hasil |
|---|---|
| Ukuran upload | PNG sekitar 3.73 MB, aman untuk batas 10 MB |
| Dimensi | 1440 x 2560, large portrait 9:16 |
| Keterbacaan | Teks utama dihasilkan langsung oleh imagegen dan sudah direview visual; tidak ada overlay Python pada file upload utama |
| Klaim teknis | Menggunakan klaim aman dari dokumen internal: RS-485, Modbus RTU/TCP, MQTT/cloud, BLE config, WiFi/Ethernet, dukungan lokal |
| Klaim yang dihindari | Tidak memakai klaim absolut seperti "satu-satunya", "pasti hemat", atau angka performa tanpa konteks |
| Publikasi | Aman dipublikasikan sebagai poster promosi final project, selama tetap diposisikan sebagai materi promosi/konsep |

## Referensi

| Sumber | Pemakaian |
|---|---|
| SURIOTA internal product analysis | Fakta produk, fitur, varian, dan positioning SRT-MGATE-1210 |
| SURIOTA internal NotebookLM infographic export | Referensi visual/product context |
| SURIOTA internal brand logo assets | Referensi identitas brand SURIOTA untuk imagegen |
| SURIOTA internal PT wordmark assets | Referensi wordmark dan nama PT untuk imagegen |
| [Ubidots - Top Industrial IoT Gateways](https://ubidots.com/blog/top-industrial-iot-gateways/) | Validasi kategori fitur industrial gateway dan dashboard monitoring |
| [HashStudioz - RS485 Modbus Gateway](https://www.hashstudioz.com/rs485-modbus-gateway.html) | Referensi kategori Modbus RTU/TCP, MQTT/HTTP, cloud gateway |
| [Dribbble - IoT Dashboard References](https://dribbble.com/search/iot-dashboard) | Inspirasi visual dashboard gelap, chart, dan gaya B2B technology |

## Next Action

1. Upload `assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster.png` ke field final project Hacktiv8.
2. Copy jawaban form dari tabel "Jawaban Form Hacktiv8".
3. Pilih **Ya, bersedia** untuk publikasi jika ingin final project bisa dipakai oleh tim Hacktiv8.
