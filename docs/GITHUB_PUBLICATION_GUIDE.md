# GitHub Publication Guide

<svg width="100%" height="120" viewBox="0 0 980 120" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="GitHub publication guide">
  <defs>
    <linearGradient id="pub" x1="0" x2="1">
      <stop offset="0%" stop-color="#052e2b"/>
      <stop offset="62%" stop-color="#0f766e"/>
      <stop offset="100%" stop-color="#f97316"/>
    </linearGradient>
  </defs>
  <rect width="980" height="120" rx="18" fill="#081316"/>
  <path d="M0 88 C160 42 260 112 410 76 C600 30 720 92 980 46 L980 120 L0 120 Z" fill="url(#pub)" opacity=".75">
    <animate attributeName="d" dur="6s" repeatCount="indefinite"
      values="M0 88 C160 42 260 112 410 76 C600 30 720 92 980 46 L980 120 L0 120 Z;
              M0 72 C170 108 280 50 450 86 C650 122 760 58 980 78 L980 120 L0 120 Z;
              M0 88 C160 42 260 112 410 76 C600 30 720 92 980 46 L980 120 L0 120 Z"/>
  </path>
  <text x="44" y="52" fill="#f8fafc" font-family="Segoe UI, Arial, sans-serif" font-size="27" font-weight="800">GitHub Publication Ready</text>
  <text x="44" y="84" fill="#ccfbf1" font-family="Segoe UI, Arial, sans-serif" font-size="16">Public documentation package with sanitized assets, final poster, QA checklist, and license boundary.</text>
</svg>

## Repository Metadata

| Field | Value |
|---|---|
| Repository name | `suriota-msme-ai-growth-kit` |
| Visibility | Public |
| Description | Public documentation kit for Hacktiv8 MSME AI learning, SURIOTA final project poster, prompts, public-safe QA notes, and AI workflow notes. |
| Website | Optional: `https://suriota.com` |

## Suggested GitHub Topics

`msme`, `ai-for-business`, `hacktiv8`, `suriota`, `industrial-iot`, `prompt-engineering`, `gemini-ai`, `notebooklm`, `imagegen`, `financial-analysis`, `marketing-poster`, `business-plan`

## Public Boundary

| Include in GitHub | Keep Local Only |
|---|---|
| `README.md` | `materials/` original PDFs |
| `docs/*.md` summaries and guides | `workbench/` extraction scratch |
| `assets/final-project/*.png|*.jpg` final public poster | `output/` intermediate image generations |
| `LICENSE.md`, `NOTICE.md`, `CONTRIBUTING.md`, `SECURITY.md` | `local_private/` answer keys and response drafts |
| `.github/ISSUE_TEMPLATE/` | Private SURIOTA repositories and client data |

## Release Checklist

| Check | Status |
|---|---|
| Root README exists | Done |
| Final poster copied to `assets/final-project/` | Done |
| Course source PDFs excluded through `.gitignore` | Done |
| Scratch output excluded through `.gitignore` | Done |
| License and notice boundary documented | Done |
| Relative Markdown links validated | Done |
| Repo topics planned | Done |

## Publication Command

```powershell
gh repo create suriota-msme-ai-growth-kit --public --source . --remote origin --description "Public documentation kit for Hacktiv8 MSME AI learning, SURIOTA final project poster, prompts, public-safe QA notes, and AI workflow notes." --push
gh repo edit GifariKemal/suriota-msme-ai-growth-kit --add-topic msme --add-topic ai-for-business --add-topic hacktiv8 --add-topic suriota --add-topic industrial-iot --add-topic prompt-engineering --add-topic gemini-ai --add-topic notebooklm --add-topic imagegen --add-topic financial-analysis --add-topic marketing-poster --add-topic business-plan
```
