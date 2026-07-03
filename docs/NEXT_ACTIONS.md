# Next Actions

Dokumen ini menjawab: apa lagi yang bisa didokumentasikan atau langsung diaction setelah knowledge base dibuat.

## Priority Matrix

| Prioritas | Action | Output | Alasan |
|---|---|---|---|
| P0 | Validasi semua training links dan URL publik | `LINK_VALIDATION_REPORT.md` | Done |
| P0 | Validasi isi Google Form dengan akses owner/editor | Form QA sign-off | PDF lokal hanya menyimpan link, bukan isi form |
| P0 | Lengkapi rubrik final project di form asli | Rubrik scoring final | Final project saat ini belum terlihat punya kriteria penilaian eksplisit |
| P0 | Tambahkan tanggal absolut untuk quiz dan deadline | Batch checklist update | Menghindari kebingungan karena slide memakai "hari ini" |
| P0 | Buat SURIOTA prompt playbook | `SURIOTA_PROMPT_PLAYBOOK.md` | Done |
| P0 | Buat SURIOTA 30-day content calendar | `SURIOTA_30_DAY_CONTENT_CALENDAR.md` | Done |
| P0 | Buat SURIOTA campaign brief | `SURIOTA_FINAL_PROJECT_CAMPAIGN_BRIEF.md` | Done |
| P1 | Buat SOP Google Classroom dan troubleshooting | `GOOGLE_CLASSROOM_SOP.md` | Mengurangi blocker onboarding |
| P1 | Buat facilitator runbook per sesi | `FACILITATOR_RUNBOOK.md` | Membantu trainer menjalankan kelas konsisten |
| P1 | Buat learner workbook | `LEARNER_WORKBOOK.md` | Peserta punya ruang isi positioning, prompt, riset, dan finance |
| P1 | Buat assessment blueprint | `ASSESSMENT_BLUEPRINT.md` | Memastikan quiz/pre/post-test cover learning objective |
| P1 | Korelasikan MSME AI dengan Kemal dan SURIOTA | `KEMAL_SURIOTA_MSME_CORRELATION.md` | Done |
| P1 | Buat product positioning sheets | `SURIOTA_PRODUCT_POSITIONING_SHEETS.md` | Done |
| P1 | Buat portfolio bridge spec | `KEMAL_PORTFOLIO_TO_SURIOTA_BRIDGE.md` | Done |
| P1 | Buat weekly owner review template | `SURIOTA_WEEKLY_OWNER_REVIEW_TEMPLATE.md` | Done |
| P2 | Buat contoh final project baik/buruk | Example gallery | Membuat standar kualitas visual lebih jelas |
| P2 | Buat template spreadsheet finance | Google Sheets template | Menurunkan risiko salah kategorisasi transaksi |
| P2 | Buat template business plan deck | Deck outline | Mempercepat output Session 4 |

## Documentation That Can Be Added Next

| Dokumen | Isi yang disarankan |
|---|---|
| `FACILITATOR_RUNBOOK.md` | Rundown menit demi menit, cue trainer, pertanyaan diskusi, transisi hands-on, fallback jika tool bermasalah |
| `LEARNER_WORKBOOK.md` | Template isian peserta: brand profile, positioning, 3H content, prompt visual, riset, business plan, finance |
| `ASSESSMENT_BLUEPRINT.md` | Mapping learning objective ke pre-test, quiz 1-4, post-test, final project |
| `GOOGLE_CLASSROOM_SOP.md` | Cara join, akun Gmail, kode kelas, troubleshooting email tidak masuk |
| `LINK_VALIDATION_REPORT.md` | Status semua training links, owner form, akses, field wajib, deadline, response destination |
| `AI_SAFETY_POLICY.md` | Aturan privasi data, hak cipta, klaim promosi, disclosure AI-generated content |
| `FINAL_PROJECT_EXAMPLES.md` | Contoh brief, prompt, poster checklist, alasan skor tinggi/rendah |
| `TRAINING_OPERATIONS_CHECKLIST.md` | Checklist H-7 sampai H+2: materi, form, absensi, classroom, WA group, certificate |
| `SURIOTA_PROMPT_PLAYBOOK.md` | Prompt khusus untuk SURGE, SRT-MGATE, SRICARE, SUVA, sales, proposal, dan case study |
| `SURIOTA_30_DAY_CONTENT_CALENDAR.md` | Kalender konten B2B untuk LinkedIn/Instagram/website berdasarkan produk dan case study |

## Action Workflow

```mermaid
flowchart TD
  A[Validate links and forms] --> B[Freeze assessment blueprint]
  B --> C[Publish final project rubric]
  C --> D[Create facilitator runbook]
  D --> E[Create learner workbook]
  E --> F[Run pilot QA]
  F --> G[Release next batch]
```

## Immediate QA Checklist

- [ ] Buka setiap training link dengan akses owner/editor dan pastikan destination benar.
- [ ] Pastikan semua Google Form menerima response.
- [ ] Pastikan quiz mencatat email/nama/batch.
- [ ] Pastikan final project upload menerima image sampai 10 MB.
- [ ] Pastikan field izin publikasi final project tersimpan jelas.
- [ ] Pastikan due date di form memakai tanggal absolut.
- [ ] Pastikan rubrik final project sudah dibagikan ke peserta sebelum submission.
- [ ] Pastikan peserta punya contoh jawaban "bagaimana AI dimanfaatkan".

## Recommended Next Execution Order

1. Finish Kemal portfolio bridge follow-up: real project screenshots, product links, and full "Built at SURIOTA" section.
2. Run first week from `SURIOTA_30_DAY_CONTENT_CALENDAR.md`.
3. Create real visual assets for SRT-MGATE campaign from `SURIOTA_FINAL_PROJECT_CAMPAIGN_BRIEF.md`.
4. Build `ASSESSMENT_BLUEPRINT.md` for MSME quiz/pre/post mapping.
5. Build `FACILITATOR_RUNBOOK.md` and `LEARNER_WORKBOOK.md`.
6. Complete Google Form owner QA sign-off.

Completed implementation:

- Mirrored SURIOTA execution docs into the local SURIOTA sales and marketing knowledge base.
- Added README link from SURIOTA Sales & Marketing to the growth system package.
- Added SURIOTA CTA and project badges to Kemal portfolio source.
