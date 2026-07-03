# SURIOTA Product Positioning Sheets

## 1. Positioning Overview

| Product | Category | Primary buyer | Core promise |
|---|---|---|---|
| SURGE | Industrial IoT SaaS | Facility, energy, utility, maritime operators | Turn operational data into visibility, reports, and decisions |
| SRT-MGATE-1210 | Industrial IoT gateway | Automation, maintenance, instrumentation teams | Connect Modbus devices to modern IoT platforms |
| SRICARE | Healthcare marketplace concept | Families, healthcare partners, investors | Local-first patient companion and home care access |
| SUVA/Hermes | AI assistant/RAG system | Internal team, sales, support, selected customers | Make SURIOTA knowledge searchable, consistent, and role-aware |

## 2. SURGE

| Field | Position |
|---|---|
| One-liner | Industrial monitoring SaaS for energy, water, and vessel operations. |
| Buyer pain | Data is scattered across field devices, spreadsheets, manual reports, and delayed decisions. |
| Value proposition | SURGE centralizes monitoring, reporting, and operational analytics so teams can act faster. |
| Differentiator | Local industrial context, Bahasa Indonesia support, water/energy/vessel modules in one ecosystem. |
| Proof to use | SURIOTA portfolio: energy mapping, water analytics, SPARING/KLHK dashboard, industrial projects. |
| Best CTA | "Book a 15-minute SURGE demo." |
| Avoid | Guaranteed savings, unverified SLA, broad claims without client proof. |

### Best Use Cases

| Module | Use case | Buyer message |
|---|---|---|
| Energy Mapping | Factory/building energy visibility | "Know where energy cost comes from." |
| Water Analytics | IPAL/STP/WTP monitoring | "Track water parameters and reporting readiness." |
| Vessel Tracking | Fleet and maritime monitoring | "See vessel operations in one dashboard." |

## 3. SRT-MGATE-1210

| Field | Position |
|---|---|
| One-liner | Industrial Modbus-to-MQTT gateway for connecting legacy field devices to cloud dashboards. |
| Buyer pain | Sensors, meters, and PLCs speak Modbus but business needs dashboard, alerts, and reports. |
| Value proposition | SRT-MGATE bridges Modbus RTU/TCP to modern IoT protocols with field-friendly configuration. |
| Differentiator | BLE mobile setup, WiFi/Ethernet, variant options, local technical support. |
| Proof to use | Kemal/SURIOTA field experience in Modbus, RS-485, firmware, MQTT, dashboard integration. |
| Best CTA | "Send your device list for gateway fit check." |
| Avoid | Claiming compatibility before register map/device protocol is reviewed. |

### Variant Message

| Variant | Simple message |
|---|---|
| C - Converter | For basic RTU/TCP bridging |
| D - Concentrator | For multi-device aggregation |
| G - IoT Gateway | For cloud connectivity via MQTT |
| X - All-in-One | For full feature deployments |

## 4. SRICARE

| Field | Position |
|---|---|
| One-liner | Batam-first patient companion and home care marketplace concept. |
| Buyer pain | Families struggle to find trusted patient support for hospital visits, dialysis, and home care. |
| Value proposition | SRICARE connects families with caregiver support using transparent service categories and local-first operations. |
| Differentiator | Batam pilot focus, hospital companion + home care, real-time booking concept, SURIOTA execution capability. |
| Proof to use | Existing PRD, pitch deck, competitor analysis, pricing model, brand guidelines. |
| Best CTA | "Discuss pilot partnership or MVP validation." |
| Avoid | Medical outcome claims and unverified regulatory assumptions. |

## 5. SUVA / Hermes

| Field | Position |
|---|---|
| One-liner | AI assistant grounded in SURIOTA's private product and operations knowledge base. |
| Buyer pain | Product, proposal, and technical knowledge is scattered and hard to retrieve consistently. |
| Value proposition | SUVA/Hermes helps teams answer, draft, and reason from approved SURIOTA knowledge. |
| Differentiator | Role-aware knowledge access, internal and customer-facing potential, product-specific context. |
| Proof to use | SURIOTA knowledge base, existing docs, RAG/multi-agent experience in Kemal portfolio. |
| Best CTA | "Start with internal sales/support assistant pilot." |
| Avoid | Exposing sensitive files or claiming fully autonomous decision-making. |

## 6. Product Fit Routing

```mermaid
flowchart TD
  A[Lead / customer pain] --> B{Pain type}
  B -->|Energy, water, vessel monitoring| SURGE[SURGE]
  B -->|Modbus device integration| MGATE[SRT-MGATE-1210]
  B -->|Healthcare companion marketplace| SRICARE[SRICARE]
  B -->|Knowledge retrieval / support| SUVA[SUVA / Hermes]
  SURGE --> D[Demo + ROI conversation]
  MGATE --> E[Device list + register map review]
  SRICARE --> F[MVP / partner validation]
  SUVA --> G[Knowledge scope + access model]
```

