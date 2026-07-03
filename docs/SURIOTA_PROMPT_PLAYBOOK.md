# SURIOTA Prompt Playbook

<svg width="100%" height="112" viewBox="0 0 1000 112" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="SURIOTA prompt playbook">
  <rect width="1000" height="112" rx="14" fill="#0b1220"/>
  <text x="36" y="44" fill="#f8fafc" font-family="Segoe UI, Arial, sans-serif" font-size="28" font-weight="700">SURIOTA Prompt Playbook</text>
  <text x="36" y="76" fill="#cbd5e1" font-family="Segoe UI, Arial, sans-serif" font-size="16">Reusable prompts for products, sales, content, proposals, case studies, and owner review.</text>
  <path d="M760 56 h120" stroke="#38bdf8" stroke-width="7" stroke-linecap="round">
    <animate attributeName="stroke-dasharray" values="1 140;80 60;140 1" dur="2.5s" repeatCount="indefinite"/>
  </path>
</svg>

## 1. Usage Rules

| Rule | Why |
|---|---|
| Ground answers in SURIOTA docs | Avoid invented product claims |
| Separate fact, assumption, and recommendation | Useful for sales/proposal review |
| Never paste secrets, raw leads, credentials, or client private data | Protect SURIOTA and clients |
| Add target audience before asking for copy | Industrial buyers need specific messaging |
| Ask AI to produce review checklist with every asset | Speeds QA before publishing |

## 2. Product Context Blocks

### SURGE

```text
Product: SURGE
Category: Industrial IoT SaaS platform
Modules: Energy Mapping, Water Analytics, Vessel Tracking
Audience: factories, facilities, utilities, maritime operators, environmental teams
Value: real-time monitoring, cost visibility, KLHK/SPARING support, operational decision-making
Proof points: local Indonesian support, multi-module platform, dashboards, reports, industrial project portfolio
Avoid: guaranteed savings, unverified SLA claims, unverified "only platform" claims
```

### SRT-MGATE-1210

```text
Product: SRT-MGATE-1210
Category: Industrial Modbus-to-MQTT gateway
Audience: automation integrators, factory maintenance, utilities, instrumentation teams
Value: connect Modbus RTU/TCP devices to cloud/dashboard, BLE mobile configuration, WiFi/Ethernet, local support
Proof points: industrial RS-485 use, Modbus experience, 8 variants, field-oriented setup
Avoid: overclaiming compatibility without device-specific test
```

### SRICARE

```text
Product: SRICARE
Category: Patient companion and home care marketplace concept
Audience: Batam families, healthcare operators, caregiver partners, investors
Value: hospital companion, dialysis support, home care, medical escort, local-first marketplace
Proof points: Batam-first strategy, transparent service model, SURIOTA product planning docs
Avoid: medical outcome claims, regulatory promises, unverified market sizing without source
```

### SUVA / Hermes

```text
Product: SUVA / Hermes
Category: AI assistant and RAG knowledge system
Audience: internal team, sales, support, technical users, selected customers
Value: product knowledge retrieval, FAQ, proposal support, role-based access, consistent answers
Proof points: SURIOTA knowledge base, product docs, private RAG concept
Avoid: exposing confidential internal docs to public users
```

## 3. Universal B2B Prompt

```text
You are a senior B2B industrial technology strategist for SURIOTA.

Context:
- Company: PT Surya Inovasi Prioritas (SURIOTA)
- Positioning: Next Gen. Industrial Partner
- Core domains: Industrial IoT, system integration, AI/data analytics, SaaS, automation
- Product/offer: [SURGE / SRT-MGATE-1210 / SRICARE / SUVA / company profile]
- Target audience: [specific role and industry]
- Goal: [awareness / lead generation / demo booking / proposal / investor clarity]

Task:
[write exact task]

Output format:
[table / bullets / post / email / proposal section / JSON / checklist]

Constraints:
- Use clear Indonesian or business English as requested.
- Separate facts from assumptions.
- Avoid claims that require proof unless supplied.
- Include a QA checklist before final use.
```

## 4. Sales Email Prompt

```text
Write a concise B2B outreach email for SURIOTA.

Product: [SURGE / SRT-MGATE-1210 / company profile]
Target company: [company]
Target role: [maintenance manager / facility manager / operations manager / director]
Industry: [manufacturing / utility / maritime / healthcare / building]
Pain hypothesis: [manual monitoring / energy cost visibility / Modbus integration / compliance reporting]
Proof to mention: [relevant SURIOTA portfolio or capability]
CTA: book a 15-minute technical discovery call

Rules:
- Subject line max 7 words.
- Email body under 140 words.
- Do not sound generic.
- Include a respectful opt-out line.
- Provide 3 variants: direct, consultative, technical.
```

## 5. LinkedIn Founder Post Prompt

```text
Create a LinkedIn founder post for Gifari Kemal Suryo.

Theme: [field-to-cloud engineering / Modbus gateway / industrial AI / energy monitoring / KLHK monitoring]
Audience: industrial operators, engineers, business owners, and potential partners
Tone: practical, credible, not hype
Personal angle: Kemal bridges electrical, instrumentation, IoT, cloud, and AI through SURIOTA
CTA: invite discussion or demo

Output:
1. Hook
2. Short story
3. Technical/business insight
4. SURIOTA relevance
5. CTA
6. 5 hashtags
```

## 6. Case Study Prompt

```text
Turn this project into a SURIOTA case study.

Project data:
- Client/industry:
- Problem:
- Site/context:
- SURIOTA solution:
- Hardware/software used:
- Result/proof:
- What can be publicly disclosed:

Output:
1. Title
2. Executive summary
3. Client problem
4. Solution architecture
5. Implementation workflow
6. Outcome
7. Reusable proof points
8. Public-safe version and internal version
```

## 7. Product One-Pager Prompt

```text
Create a one-page product positioning sheet.

Product: [SURGE / SRT-MGATE-1210 / SRICARE / SUVA]
Audience:
Primary pain:
Business outcome:
Technical outcome:
Proof:
Objections:

Output table:
Positioning | Buyer pain | Value proposition | Differentiator | Proof | CTA | Risks to avoid
```

## 8. Proposal Section Prompt

```text
Draft a proposal section for SURIOTA.

Client:
Industry:
Current problem:
Proposed SURIOTA offer:
Scope:
Out of scope:
Assumptions:
Deliverables:
Timeline:

Output:
- Professional proposal wording
- Scope table
- Assumption table
- Risks and mitigations
- Client decision checklist
```

## 9. Product FAQ Prompt

```text
Create FAQ answers for [product].

Audience: [sales / technical / customer management]
Questions:
[paste questions]

Rules:
- Answer in plain language.
- If technical, include one practical example.
- If commercial, avoid overpromising.
- End with what SURIOTA needs from the customer to proceed.
```

## 10. Weekly Owner Review Prompt

```text
Act as SURIOTA's weekly owner review assistant.

Input:
- Leads this week:
- Discovery calls:
- Proposals sent:
- Deals won/lost:
- Revenue:
- COGS:
- Opex:
- Delivery blockers:
- Product progress:
- Content published:

Output:
1. What changed this week
2. Pipeline health
3. Cash and margin warning
4. Product/service focus
5. Top 5 next actions
6. Risks requiring founder decision
7. One paragraph founder update
```

## 11. Campaign Asset Prompt

```text
Create a B2B campaign concept for SURIOTA.

Product:
Audience:
Pain:
Offer:
Proof:
Channel: [LinkedIn / Instagram / email / website / deck]

Output:
- Main message
- Poster headline
- Carousel slide outline
- Email subject
- CTA
- Visual keywords
- Compliance/safety checklist
```

