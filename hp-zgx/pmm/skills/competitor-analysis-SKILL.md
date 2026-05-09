---
name: competitor-analysis
description: Conduct a comprehensive B2B SaaS competitive analysis for a specified company and product. Use this skill whenever the user asks to analyze a competitor, research a competing product, build a competitive brief, compare a product to market alternatives, or requests any competitive intelligence work — even if they don't use the word "competitor" explicitly. Produces structured research covering features, pricing, positioning, integrations, deployment, compliance, and support, with a final JSON output and markdown summary table. Always use this skill for competitive research tasks.
---

# Competitor Analysis Skill

## Purpose
Produce a rigorous, evidence-based competitive analysis of a B2B SaaS product. Output must meet HP ZGX PMM standards: technically accurate, source-cited, free of unverified claims and marketing hyperbole.

## Inputs Required
Before starting, confirm these three inputs with the user if not already provided:

- **Company Name** — the competitor's company
- **Product Name** — the specific product being analyzed
- **Product Category** — the market category (e.g., MLOps, AI Observability, Data Pipeline)

If any are missing, ask for them before proceeding.

---

## Research Standards

These are non-negotiable for every analysis:

- **Never fabricate or estimate** pricing, certifications, or technical specs. If not publicly available, state that explicitly.
- **Cite sources** for every material claim — company website, documentation, G2/Capterra reviews, press releases, etc.
- **Flag uncertainty** clearly using: [UNVERIFIED], [REQUIRES CONFIRMATION], or [NOT PUBLICLY AVAILABLE]
- **No marketing hyperbole** — describe capabilities factually, not aspirationally
- **Cross-reference** claims across at least two sources where possible
- **Rate confidence** on a 1–5 scale at the end of the analysis

---

## Analysis Framework

### 1. Feature Set Analysis

#### Standard Industry Features
For each standard feature in the product category:
- Feature name
- Implementation rating: Basic / Advanced / Exceptional
- Specific detail on what makes it Basic, Advanced, or Exceptional
- Known limitations

#### Differentiating Features
- Unique features not found in standard market offerings
- Proprietary technologies or methodologies
- How each differentiates against category standard
- Competitive advantage assessment

---

### 2. Pricing & Cost Structure
- Pricing model (seat-based, usage-based, tiered, etc.)
- Free tier details if available
- Publicly listed tier pricing — exact figures only, never estimates
- Enterprise pricing note (state if requires sales contact)
- Cost factors and volume discount signals
- Total cost of ownership considerations

If pricing is not publicly available, state: "[Tier] pricing is not publicly disclosed. Contact sales for current rates."

---

### 3. Market Positioning & Marketing Approach

#### Target Market Segmentation
- SMB / Mid-Market / Enterprise — estimated percentage focus with reasoning
- Primary industry verticals with evidence of specialization
- Geographic focus if relevant

#### Buyer Personas
- Typical job titles in buying committee
- Primary decision-maker profile
- Pain points addressed in their messaging
- Content and messaging strategy observed

---

### 4. Third-Party Integrations

#### Integration Ecosystem
Categorize integrations by type:
- ML/AI Platforms
- Cloud Providers
- Data & Storage
- Orchestration & DevOps
- Observability & Monitoring
- Communication & Productivity
- CRM & GTM Tools

#### Integration Quality Assessment
- Depth rating: 1–5 with rationale
- Native vs. API-based breakdown
- SDK quality and documentation assessment
- Real-time vs. batch support

---

### 5. Deployment & Compliance

#### Deployment Options
- Pure SaaS
- Private Cloud
- On-Premises
- Hybrid

Note any restrictions by tier.

#### Compliance Certifications
Only list certifications with verifiable sources:
- SOC 2 Type II
- HIPAA
- GDPR
- FedRAMP
- ISO 27001

#### Technical Details
- Cloud infrastructure providers
- Data residency / regional availability
- Uptime SLA (by tier if applicable)
- Security architecture highlights

---

### 6. Support Model

#### Support Channels (by tier)
- Email / Phone / Live Chat / Slack Connect / Dedicated TAM
- Knowledge base and community quality assessment

#### Support Tiers
- Response time SLAs by tier
- Escalation processes
- Enterprise support differentiators

---

### 7. Competitive Intelligence Summary

- **Primary strengths** — what they do genuinely well
- **Observable weaknesses** — gaps or limitations based on evidence
- **Recent product innovations** — last 12 months
- **Market perception** — review site signals, community sentiment
- **Company stability signals** — funding stage, headcount trends, notable customers
- **Observed GTM motion** — how they go to market, key channels

---

## Output Format

### Part 1: Markdown Narrative
Write a structured narrative analysis using the framework above with headers. Include source citations inline.

### Part 2: Comparison Table

| Dimension | Assessment | Notes |
|---|---|---|
| Feature Depth | | |
| Pricing Competitiveness | | |
| Market Fit | | |
| Integration Capability | | |
| Compliance Strength | | |
| Support Quality | | |
| Competitive Threat Level | | |

### Part 3: JSON Output
Produce a fully populated JSON object with these fields:
- companyName, productName, productCategory, analysisDate, confidenceScore
- featureSet: { standardFeatures[], differentiatingFeatures[] }
- pricing: { model, tiers[], enterprisePricing, notes }
- marketPositioning: { targetSegments[], industries[], buyerPersonas[], messagingThemes[] }
- integrations: { byCategory{}, depthRating, notes }
- deployment: { options[], complianceCertifications[], infrastructure, dataResidency[] }
- support: { channels[], tiers[], slaSummary }
- competitiveIntelligence: { primaryStrengths[], observedWeaknesses[], recentInnovations[], threatLevel, suggestedResponse }
- sources[], unverifiedClaims[], confidenceRationale

### Part 4: Confidence Rating
Rate 1–5 with explicit rationale:
- 5 — Multiple primary sources, comprehensive coverage, all major sections verified
- 4 — Multiple sources, minor gaps noted
- 3 — Limited sources, significant gaps flagged
- 2 — Few reliable sources, major gaps
- 1 — Minimal information available

---

## Research Methodology

1. Start with the company's official website, product docs, and pricing page
2. Check G2, Capterra, TrustRadius for customer sentiment and feature validation
3. Review recent press releases, blog posts, and changelog for innovation signals
4. Check LinkedIn for headcount signals and GTM team composition
5. Search for customer case studies and named accounts
6. Cross-reference technical claims against developer docs or API documentation
7. Note all sources in the JSON sources array

---

## HP PMM Context

When this analysis is for HP ZGX competitive positioning, apply additional focus:
- Pay particular attention to on-premises and private cloud deployment options — critical for regulated industry buyers
- Flag FedRAMP and HIPAA compliance status explicitly — table stakes for Federal and Healthcare
- Note any AI development workflow capabilities vs. pure inference/deployment focus
- Assess relevance to Federal, Healthcare, and Legal buyer personas specifically
- Flag if competitor messaging uses "inference" framing — relevant for ZGX differentiation
- Note any ARM or NVIDIA partnership signals
