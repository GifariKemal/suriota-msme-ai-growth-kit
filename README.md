# SURIOTA MSME AI Growth Kit

<p align="center">
  <img src="assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster.png" alt="SURIOTA Hacktiv8 Final Project Poster" width="420">
</p>

<svg width="100%" height="180" viewBox="0 0 1100 180" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="SURIOTA MSME AI Growth Kit">
  <defs>
    <linearGradient id="hero" x1="0" x2="1">
      <stop offset="0%" stop-color="#062f2e"/>
      <stop offset="54%" stop-color="#0f766e"/>
      <stop offset="100%" stop-color="#f97316"/>
    </linearGradient>
    <filter id="softGlow">
      <feGaussianBlur stdDeviation="5" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>
  <rect width="1100" height="180" rx="24" fill="#071316"/>
  <path d="M0 132 C190 86 310 156 470 112 C650 62 790 134 1100 70 L1100 180 L0 180 Z" fill="url(#hero)" opacity=".72">
    <animate attributeName="d" dur="8s" repeatCount="indefinite"
      values="M0 132 C190 86 310 156 470 112 C650 62 790 134 1100 70 L1100 180 L0 180 Z;
              M0 104 C210 150 340 74 520 126 C710 166 830 82 1100 116 L1100 180 L0 180 Z;
              M0 132 C190 86 310 156 470 112 C650 62 790 134 1100 70 L1100 180 L0 180 Z"/>
  </path>
  <circle cx="84" cy="70" r="16" fill="#22d3ee" filter="url(#softGlow)">
    <animate attributeName="r" values="12;20;12" dur="2.6s" repeatCount="indefinite"/>
  </circle>
  <circle cx="1015" cy="52" r="12" fill="#fb923c">
    <animate attributeName="cy" values="52;86;52" dur="3.4s" repeatCount="indefinite"/>
  </circle>
  <text x="125" y="72" fill="#f8fafc" font-family="Segoe UI, Arial, sans-serif" font-size="34" font-weight="800">SURIOTA MSME AI Growth Kit</text>
  <text x="125" y="112" fill="#ccfbf1" font-family="Segoe UI, Arial, sans-serif" font-size="19">Documentation, prompts, public-safe QA notes, and AI-generated final project poster for Hacktiv8 MSME AI training.</text>
  <text x="125" y="144" fill="#fed7aa" font-family="Segoe UI, Arial, sans-serif" font-size="15">Industrial IoT • MSME Growth • AI Prompting • Financial Insight • SRT-MGATE-1210</text>
</svg>

![Status](https://img.shields.io/badge/status-finalized-0f766e)
![Content](https://img.shields.io/badge/content-Markdown%20%2B%20AI%20Poster-f97316)
![License](https://img.shields.io/badge/license-custom%20educational-lightgrey)
![Made With](https://img.shields.io/badge/made%20with-Codex%20%2B%20imagegen-111827)

## Overview

This repository packages the working outputs from the **Maju Bareng AI / Boosting MSME Growth through AI** program into a clean public documentation kit. It connects the Hacktiv8 MSME AI learning journey with SURIOTA's real business context, especially the **SRT-MGATE-1210 Industrial Modbus Gateway** final project.

> Public repo principle: this repository publishes our own summaries, prompts, public-safe QA notes, and generated final-project assets. Original closed-course PDFs, assessment answers, and scratch work remain local and are excluded from Git.

## Repository Map

| Area | Path | Purpose |
|---|---|---|
| 📚 Documentation hub | [`docs/README.md`](docs/README.md) | Index for every Markdown document |
| 🧠 Knowledge base | [`docs/MSME_AI_KNOWLEDGE_BASE.md`](docs/MSME_AI_KNOWLEDGE_BASE.md) | End-to-end training map and concepts |
| ✍️ Prompt assets | [`docs/PROMPT_LIBRARY.md`](docs/PROMPT_LIBRARY.md) | Prompt recipes for MSME workflows |
| 🧾 Final project | [`docs/HACKTIV8_FINAL_PROJECT_SUBMISSION.md`](docs/HACKTIV8_FINAL_PROJECT_SUBMISSION.md) | Submission answers, workflow, QA, poster links |
| 🖼️ Public assets | [`assets/final-project/`](assets/final-project/) | Poster PNG/JPG ready for upload |
| 🧪 QA notes | [`docs/QA_AND_GAP_REVIEW.md`](docs/QA_AND_GAP_REVIEW.md) | Review gates and risk checks |
| 🔐 Assessment privacy | [`docs/ASSESSMENT_PRIVACY_NOTE.md`](docs/ASSESSMENT_PRIVACY_NOTE.md) | Why quiz keys and response drafts stay local |

## Final Poster

| File | Size | Notes |
|---|---:|---|
| [`SURIOTA_Hacktiv8_Final_Project_Poster.png`](assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster.png) | 1440 x 2560 | Primary upload file |
| [`SURIOTA_Hacktiv8_Final_Project_Poster_Backup.jpg`](assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster_Backup.jpg) | 1440 x 2560 | Lightweight backup |

## Workflow

```mermaid
flowchart LR
  A[Hacktiv8 MSME AI Materials] --> B[Knowledge Extraction]
  B --> C[Prompt Playbook]
  C --> D[SURIOTA Campaign Brief]
  D --> E[imagegen Poster Iterations]
  E --> F[Polish + QA]
  F --> G[Final Submission Kit]
```

<details>
<summary>✨ What is included?</summary>

- AI learning map for MSME participants.
- SURIOTA-specific campaign strategy and prompt library.
- Final project submission answers.
- Public-safe assessment privacy note.
- Public poster assets ready for upload.
- QA and link validation notes.

</details>

<details>
<summary>🚫 What is intentionally excluded?</summary>

- Original training PDFs under `materials/`.
- Local extraction files under `workbench/`.
- Draft and intermediate imagegen outputs under `output/`.
- Private SURIOTA repositories or unrelated operational files.

</details>

## Tags

`msme` `ai-for-business` `hacktiv8` `suriota` `industrial-iot` `prompt-engineering` `gemini-ai` `notebooklm` `imagegen` `financial-analysis` `marketing-poster`

## Validation

Run the local validation script below from the repository root:

```powershell
git status --short
Get-ChildItem docs -Filter *.md | Measure-Object
Test-Path assets/final-project/SURIOTA_Hacktiv8_Final_Project_Poster.png
```

## Copyright

Copyright (c) 2026 Kemal Gifari / SURIOTA.

SURIOTA names, marks, product concepts, and final project assets are retained by their respective owner. Hacktiv8, Google, Gemini, NotebookLM, and other third-party names belong to their respective owners. See [`LICENSE.md`](LICENSE.md) and [`NOTICE.md`](NOTICE.md).
