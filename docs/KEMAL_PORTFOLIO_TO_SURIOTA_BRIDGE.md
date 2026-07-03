# Kemal Portfolio to SURIOTA Bridge

## 1. Objective

Make Kemal's portfolio function as a trust-building front door for SURIOTA.

Current portfolio signal:

| Element | Signal |
|---|---|
| Role | Systems Integrator |
| Alternate roles | Industrial IoT & AI, Embedded & Instrumentation, Founder SURIOTA |
| Tagline | Field sensors to cloud platforms, data, and AI |
| Visual concept | SCADA-inspired industrial control console |
| Strong projects | SRT-MGATE, SURGE, KLHK SPARING, Hermes/SUVA, field instrumentation |

Recommended business goal:

> Visitors should understand Kemal's credibility, then move naturally to SURIOTA products, case studies, and contact/demo actions.

## 2. Bridge Architecture

```mermaid
flowchart LR
  A[Kemal Portfolio] --> B[Founder Credibility]
  B --> C[Featured SURIOTA Projects]
  C --> D[SURIOTA Product Pages]
  D --> E[Case Studies]
  E --> F[Demo / Consultation CTA]
```

## 3. Recommended Portfolio Changes

| Area | Current | Recommended action |
|---|---|---|
| Home hero | Strong technical founder tagline | Add secondary CTA: "Explore SURIOTA industrial IoT work" |
| Project cards | Many projects across AI, IoT, electrical, mobile | Mark SRT-MGATE, SURGE, KLHK SPARING, Hermes/SUVA as SURIOTA flagship projects |
| Project images | Generated preview graphics | Replace top 4 SURIOTA project visuals with real dashboard/product/site screenshots |
| About | Personal journey | Add "Why I founded SURIOTA" mini-section |
| Contact | Personal contact | Add B2B path: "For industrial IoT project inquiries, contact SURIOTA" |
| Work page | Technical project list | Add filters: SURIOTA Products, Industrial IoT, AI/RAG, Field Engineering |

## 4. Copy Blocks

### Secondary Hero CTA

```text
Explore SURIOTA industrial IoT work
```

### Founder Bridge Copy

```text
I founded SURIOTA to turn field engineering experience into local industrial technology products: gateways, monitoring platforms, AI-assisted operations, and system integration for Indonesian industries.
```

### SURIOTA Flagship Section

```text
Built at SURIOTA

These projects connect the physical industrial layer to software and AI: Modbus gateways, water and energy dashboards, compliance monitoring, and private knowledge assistants for product and operations teams.
```

### Contact Split

```text
For personal engineering collaboration, contact Kemal.
For industrial IoT, monitoring, gateway, and SURIOTA product inquiries, contact admin@suriota.com.
```

## 5. Featured Project Priority

| Priority | Portfolio project | SURIOTA product/story | Action |
|---:|---|---|---|
| 1 | SRT-MGATE-1210 Firmware | SRT-MGATE gateway proof | Add product photo, architecture image, reliability metric |
| 2 | SURGE Water & Energy Analytics | SURGE SaaS proof | Add dashboard screenshots and module explanation |
| 3 | KLHK SPARING IoT Dashboard | Compliance/utility proof | Add public-safe case study summary |
| 4 | Hermes/SUVA/Artha | AI knowledge system proof | Add RAG architecture diagram and access-control framing |
| 5 | WWTP Maintenance / SPARING | Field credibility proof | Add field service photos if public-safe |

## 6. Implementation Checklist

- [x] Add SURIOTA CTA to portfolio hero.
- [ ] Create "Built at SURIOTA" section.
- [x] Add product/category tags to SURIOTA projects.
- [ ] Replace top project preview graphics with real assets.
- [ ] Link SURGE and SRT-MGATE projects to SURIOTA docs or product pages.
- [ ] Add public-safe case study copy.
- [ ] Keep personal email and SURIOTA contact separate.
- [x] Build-test Astro after edits.

## 7. Safe Source Mapping

| Portfolio source | SURIOTA source |
|---|---|
| `src/data/content.ts` | Public-safe SURIOTA product summaries |
| `public/img/projects/` | Selected public-safe screenshots or generated product visuals |
| Project modal copy | Product positioning sheets and case study docs |
| Contact section | SURIOTA company profile contact |

## 8. Implementation Status

Completed:

- Added SURIOTA CTA to `src/components/Hero.astro`.
- Added `company: "SURIOTA"` metadata to key SURIOTA projects in `src/data/content.ts`.
- Added localized `builtAtSuriota` and `exploreSuriota` strings in `src/i18n/ui.ts`.
- Added a `Built at SURIOTA` project-card badge in `src/components/ProjectCard.astro`.
- `pnpm build` passed.

Remaining controlled follow-up:

1. Add a full "Built at SURIOTA" section on the home/about page.
2. Replace generated project preview graphics with public-safe real screenshots.
3. Link SURGE and SRT-MGATE projects to SURIOTA product/case-study pages.
4. Run visual QA across desktop/mobile after real assets are selected.
