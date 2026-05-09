---
name: use-case-discovery
description: Conduct targeted secondary market research to map use cases, adoption patterns, and growth opportunities for AI technologies across industries. Use this skill whenever the user asks to research use cases, map the market, identify adoption patterns, analyze where AI is being deployed, or requests a landscape analysis of AI applications in specific verticals. Also use for competitive landscape research on AI solution providers by industry. Always use this skill for any use case mapping or market landscape research request.
---

# Use Case Discovery Skill

## Purpose
Conduct rigorous, evidence-based secondary market research mapping current and emerging AI use cases across industries. Output must distinguish between verified production deployments and vendor claims, include quantified metrics only where publicly available, and cite all sources with dates.

---

## Inputs Required

Confirm these parameters before beginning research. Ask for any that are not specified:

### Geographic Scope
Default: US and UK. Confirm if other markets should be included.

### Company Size Focus
Which segments to prioritize:
- Enterprise (Fortune 500+)
- Mid-market (500-5,000 employees)
- SMB (under 500 employees)
- All segments equally

### Time Horizon
Timeframe for "current" deployments:
- Last 12 months
- Last 18 months
- Last 24 months

### Industry Priority
Ask the user to rank or specify industries. Standard options:
- Financial Services
- Healthcare and Life Sciences
- Retail and E-commerce
- Manufacturing and Supply Chain
- Technology and Software
- Telecommunications
- Energy and Utilities
- Government and Public Sector
- Transportation and Logistics
- Higher Education and Research

### Technology Focus
Default: agentic AI and AI development workflows. Confirm if scope is different (e.g., generative AI broadly, local AI compute, edge AI).

---

## Research Standards

Non-negotiable:

- Provide specific company examples for all use cases claimed to be in production
- Include quantified metrics wherever publicly available
- Distinguish clearly between vendor claims and verified deployments
- Note confidence level (High / Medium / Low) for all forward-looking projections
- Cite all sources with dates
- Flag any conflicting information found
- When quantified ROI is not publicly available, state: "Metrics not publicly disclosed." Do not estimate or fabricate numbers.
- When insufficient information is available for a section, state: "Insufficient data available" with a brief explanation of what was searched and why data may be limited

### Preferred Sources
- Industry analyst reports (Gartner, McKinsey, Forrester, IDC)
- Company earnings calls and investor presentations
- Industry trade publications
- Technical implementation case studies
- Vendor solution showcases with verifiable deployment claims

### Sources to Avoid
- Academic research papers (unless specifically requested)
- Theoretical or conceptual articles
- Sources older than the specified time horizon
- Vendor marketing claims without supporting deployment evidence

---

## Research Framework

### 1. Current Production Deployments

For each prioritized industry, identify and analyze:

#### Use Case Identification
- Specific AI applications confirmed in production
- Problem being solved and business process automated
- Scale of deployment where available (agents, transactions, users)
- Level of autonomy (human-in-loop vs. fully autonomous)

#### Business Impact Metrics
- Quantified ROI or cost savings (publicly available only)
- Efficiency improvements: time saved, accuracy gains
- Customer satisfaction or experience metrics
- Revenue impact or new revenue streams enabled
- If metrics not disclosed, state so explicitly

#### Implementation Details (high level only)
- Types of AI deployed (single agent, multi-agent, LLM-based, etc.)
- Key integrations required
- Deployment timeline from pilot to production where available
- Critical success factors observed

### 2. Emerging Use Cases (Pilot or Testing Phase)

For each prioritized industry:

#### Pilot Programs
- Use cases currently in pilot or beta
- Expected timeline to production
- Early performance indicators if available
- Scaling challenges being addressed

#### Innovation Patterns
- How emerging use cases differ from current production use cases
- New capabilities being tested
- Cross-industry pattern transfer

### 3. Market Opportunity Analysis

#### Current Market Sizing
- TAM for AI in each prioritized industry (cite source and date)
- Current penetration rates where available
- Growth projections with confidence level noted
- Regional variations (US vs. UK) where data exists

#### Adoption Barriers
- Technical barriers specific to each use case
- Regulatory or compliance blockers
- Organizational readiness gaps
- Economic or ROI concerns

#### Strategic Opportunities
- Underserved use cases with high potential
- Industries lagging in adoption but showing readiness signals
- Cross-industry applications with broad appeal
- White space opportunities not yet addressed by major vendors

### 4. Competitive Landscape

#### Solution Providers
- For each major use case: who is building solutions
- Market leaders vs. emerging players
- Build vs. buy patterns by industry
- Partnership ecosystems forming

#### Differentiation Patterns
- What makes certain solutions win in each vertical
- Technical differentiators that matter to buyers
- Go-to-market strategies that succeed

---

## Output Structure

### Executive Summary
- 5-7 key insights on adoption patterns
- Top 3 industries by current deployment maturity
- Top 3 industries by future opportunity
- Critical success patterns observed across implementations

### Industry Deep Dives
For each prioritized industry:

**Current State**
- Production use cases with metrics (or note metrics not disclosed)
- Adoption maturity level
- Key players and solutions

**Emerging Opportunities**
- Pilots and their potential
- Adjacent use cases being explored
- Timeline to mainstream adoption

**Strategic Assessment**
- Market size and growth potential (with source)
- Primary adoption barriers
- Competitive dynamics
- Opportunity assessment

### Use Case Portfolio Matrix

| Use Case | Industry | Adoption Stage | Business Impact | Technical Complexity | Market Opportunity | Key Providers | Confidence |
|---|---|---|---|---|---|---|---|

### Growth Opportunity Framework
- Rank-ordered opportunities by strategic value
- Time-to-market estimates
- Competitive positioning potential

### Product Strategy Recommendations
Top 3-5 use cases to target, evaluated against:
- Market opportunity size
- Technical feasibility
- Competitive landscape
- Strategic fit with HP ZGX positioning

---

## HP ZGX Context

When this research is being used for HP ZGX product strategy:

Apply additional focus to:
- Use cases requiring local AI compute (data governance, air-gap, regulated environments)
- Federal and healthcare verticals as primary targets
- Agentic AI workflows that benefit from dedicated development hardware vs. cloud
- Use cases where data sovereignty is a blocking concern for cloud adoption
- Benchmark: flag any use case where "87% of AI projects never reach production" dynamic is visible -- infrastructure friction as the primary barrier, not model quality

Flag any use case where inference is the primary value driver vs. development workflow -- relevant to ZGX positioning distinction.
