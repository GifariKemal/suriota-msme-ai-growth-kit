# File Structure

Dokumen ini menjelaskan struktur folder setelah workspace dirapikan.

```text
MSME Hacktiv-8/
├── assets/
│   └── final-project/
├── docs/
│   ├── README.md
│   ├── MSME_AI_KNOWLEDGE_BASE.md
│   ├── FINAL_PROJECT_GUIDE.md
│   ├── PROMPT_LIBRARY.md
│   ├── QA_AND_GAP_REVIEW.md
│   ├── FILE_STRUCTURE.md
│   └── NEXT_ACTIONS.md
├── materials/
│   ├── 01-onboarding/
│   ├── 02-live-sessions/
│   ├── 03-self-learning/
│   ├── 04-assessments/
│   └── 05-final-project/
├── output/
└── workbench/
    └── pdf-extractions/
        └── pdfs/
```

## Folder Purpose

| Folder | Fungsi | Isi |
|---|---|---|
| `assets/final-project/` | Artefak publik yang siap dipublish | Poster final PNG/JPG |
| `docs/` | Dokumentasi final yang rapi dan siap dibaca | Knowledge base, guide, prompt library, QA review, struktur, action plan |
| `materials/01-onboarding/` | Sumber asli onboarding | `Sesi 1 - Materi MSME.pdf` |
| `materials/02-live-sessions/` | Sumber asli kelas utama | `Sesi 2-5 - Materi MSME.pdf` |
| `materials/03-self-learning/` | Materi belajar mandiri | `Sesi 2 - Self Learning MSME.pdf` |
| `materials/04-assessments/` | Link/slide asesmen | Absensi, pre-test, post-test, quiz 1-4 |
| `materials/05-final-project/` | Materi final project | PDF link final project dan screenshot form |
| `output/` | Artefak generated lokal | Draft imagegen, archive, exported variants |
| `workbench/pdf-extractions/` | Hasil kerja sementara ekstraksi PDF | `.txt` hasil ekstraksi dan `extraction-summary.json` |

## Public GitHub Boundary

| Path | Status GitHub | Alasan |
|---|---|---|
| `README.md` | Included | Entry point repo publik |
| `docs/` | Included | Dokumentasi hasil olahan sendiri |
| `assets/final-project/` | Included | Poster final yang sudah direview untuk publik |
| `materials/` | Ignored | Berisi PDF training asli dan file program |
| `workbench/` | Ignored | Scratch extraction dan file kerja |
| `output/` | Ignored | Draft/generated intermediate yang tidak perlu dipublish |

## Naming Convention

| Jenis file | Pola |
|---|---|
| Dokumen final | `UPPER_SNAKE_CASE.md` untuk dokumen utama |
| Materi sumber | Pertahankan nama asli dari penyelenggara |
| Workbench | Simpan hasil ekstraksi/eksperimen, tidak dianggap final |

## Operational Rule

- Jangan edit file asli di `materials/`; perlakukan sebagai source of truth.
- Perubahan narasi, rubrik, dan checklist dilakukan di `docs/`.
- Asset yang boleh masuk GitHub publik harus disalin ke `assets/`.
- File di `workbench/` boleh diregenerasi jika ekstraksi PDF perlu diperbarui.
- File di `output/` adalah arsip kerja lokal, bukan final public surface.
- Jika ada batch baru, buat subfolder baru hanya jika materi batch berbeda signifikan.
