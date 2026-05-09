---
name: battlecard
description: Create a competitive intelligence battlecard as a polished HTML file for HP ZGX sales enablement. Use this skill whenever the user asks for a battlecard, competitive comparison, competitive intelligence doc, or sales competitive reference for HP ZGX products. Always produces a single self-contained HTML file matching the established HP ACS battlecard format.
---

# Battlecard Skill

## Purpose
Produce a publication-ready competitive intelligence battlecard as a self-contained HTML file, styled to match the established HP ACS battlecard format. Output should be ready for sales distribution pending Legal review.

---

## Inputs Required

Gather before writing. Ask if not provided:

- HP product: which ZGX product is this for (ZGX Nano, ZGX Fury, or both)
- Competitor name and specific product being compared
- Target verticals: which audience segments this card is for (Federal, healthcare, academic, general enterprise)
- Known competitor limitations: specific, documented weaknesses with sources if available
- HP advantages to highlight: which ZGX differentiators are most relevant for this competitor
- Any recent news or events relevant to the competitor

If source URLs are not provided, mark those claims [NEEDS_VERIFICATION] — do not fabricate URLs.

---

## HP Legal Compliance — Non-Negotiable Rules

This is the most critical section. Every battlecard must comply with the HP Legal Training Guide (September 2025). Battlecards are explicitly listed as materials requiring Legal review before distribution.

**ACS Legal review contact: ipmarketingreview@hp.com — allow 5–10 business days**

### Forbidden words — never use these, replace with the alternative shown

| Forbidden | Use instead |
|-----------|-------------|
| best | outstanding, first-rate, excellent |
| always | usually, frequently, generally |
| never | seldom, rarely |
| eliminate | reduce, lower, decrease |
| ensure / assure | enable, facilitate, provide, offer |
| guarantee / guaranty | offer, provide, promote, enable |
| maximize / maximum | increase, raise, improve / increased, higher |
| minimize / minimum | decrease, lower, reduce / decreased, lower |
| optimal | more efficient, more effective |
| superior | outstanding, impressive, excellent |
| secure (as absolute) | with enhanced security features |
| the leading | a leading, one of the leading |
| will (expressing certainty) | expects to, anticipates, plans to, may, can |
| anywhere | outside the office, away from your desk |
| continuous | nearly continuous |

### Required for every competitor claim
- Name the specific competitor and specific product — never say "the competition" or "a competitor"
- Include a verifiable source link with publication date
- Source date must be within 12 months of battlecard publication
- Compare only current product offerings — never compare an older competitor version to current HP
- Compare only products with similar features and purpose

### Prohibited substantiation
- Do not use HP internal materials as the sole source for any claim
- Do not use testimonials as sole substantiation for factual claims
- Do not use competitor press releases as sole substantiation (may use as supporting evidence)
- Do not average statistics across multiple competitor models to support a single claim
- Do not apply claims about one competitor to all competitors
- Do not use data from one region to support claims in another region

### Tone rules
- Factual and neutral throughout — limitations are observations, not attacks
- No disparaging language about competitor or competitor's customers
- Acknowledge shared platform architecture if applicable (e.g., if both products use the same underlying chip, say so clearly — it builds credibility)
- HP advantages should be stated as differentiators, not as attacks on the competitor

### Substantiation retention
HP policy requires substantiation files to be retained for 6 years from the first publication date. Note this in the battlecard footer.

---

## HTML Output Structure

Produce a single self-contained HTML file. Use the following structure exactly — section order, CSS variable names, and class names must match the reference design for consistency across the battlecard library.

### CSS Variables and Color Palette
```
--hp-blue: #0096D6
--hp-dark-blue: #00567C
--hp-gradient: linear-gradient(135deg, #0096D6 0%, #00567C 100%)
--limitation-bg: #fff3cd
--limitation-border: #ffc107
--advantage-bg: #e8f4f8
--advantage-border: #0096D6
--body-font: 'HP Simplified', Arial, sans-serif
--text-primary: #333
--text-secondary: #666
--section-bg: white
--page-bg: #f5f5f5
```

### Required HTML Sections (in order)

**1. Header bar**
- HP gradient background (--hp-gradient)
- H1: "Competitive Intelligence: [Competitor Product Name]"
- Subtitle: "HP Sales Enablement - [HP Product] Analysis"
- Updated date and "Internal Use Only" tag

**2. Legal compliance banner** (immediately below header, inside container)
- Light gray background (#f0f0f0), 13px font
- Text: "Legal Compliance Note: This document follows HP Legal Training Guide requirements for comparative marketing materials. All assertions include verifiable source links from the last 60 days. Content avoids disparaging language and focuses on factual differentiators."
- Adjust "last 60 days" to match actual source recency

**3. Executive Summary section**
- 2–3 sentence factual overview
- If both products share a hardware platform (e.g., same chip), state this explicitly — it sets credibility and prevents overreach
- Do not make winning claims in this section — it is context-setting only

**4. Performance & Software section** (if relevant)
- Competitor limitations as `.limitation-item` yellow callout blocks
- HP advantages as `.hp-advantage` blue callout blocks
- Each block: bold heading, 1–2 sentence body, source link
- Alternate limitation → advantage where possible so the card reads as a fair analysis

**5. Known Technical Issues section** (if documented issues exist)
- Only include if there are verifiable documented issues with sources
- Same `.limitation-item` / `.hp-advantage` pattern
- Do not speculate — only include issues that have been publicly reported with citations

**6. Software Ecosystem & Developer Tools section**
- Licensing costs, tooling friction, network configuration requirements
- Always include ZGX Toolkit advantage: VS Code extension, no additional licensing, enterprise network compatibility, open-source stack reviewable by compliance teams

**7. Support & Service section**
- Enterprise support model comparison
- HP global support infrastructure vs. competitor support model
- Spare parts availability and warranty terms if relevant

**8. Market Positioning / Key Metrics section**
- Grid of 3–5 metric boxes showing key comparison data points (pricing, availability, licensing costs, etc.)
- Use `.metric` / `.metric-label` / `.metric-value` classes

**9. Vertical-specific section** (include only relevant verticals)
- Federal: wireless hardware configuration, security certifications (Common Criteria EAL4+), BIOS security controls, air-gap capability
- Healthcare: PHI data governance, local compute advantages, no cloud dependency
- Academic: reproducibility, IRB compliance, cost predictability
- Only include verticals where there is a meaningful differentiator to discuss

**10. HP ZGX Differentiation Points section**
- Bulleted list of 4–6 key HP advantages with source links
- Each bullet: bold heading + 1 sentence explanation + source link
- Focus on advantages that directly counter the competitor's documented weaknesses

**11. Sales Positioning Guidance section**
- Recommended conversation approach (2–3 paragraphs)
- Vertical-specific guidance if applicable
- Important Note callout if there are shared platform considerations that require nuance (e.g., shared chip architecture)

**12. Footer**
- "HP Confidential - For Internal Sales Use Only | Prepared by Competitive Intelligence Team"
- "This document complies with HP Legal Training Guide requirements for comparative marketing materials (September 2025)"
- "All source links verified as of [date]"
- "Substantiation files must be retained for 6 years from first publication date per HP policy"

### CSS Classes Reference (match exactly for library consistency)

```css
.header           — gradient header bar
.container        — max-width 1200px, centered, padding 20px
.section          — white card, border-radius 8px, padding 25px, margin-bottom 20px, box-shadow
.section h2       — color #00567C, border-bottom 2px solid #0096D6
.limitation-item  — background #fff3cd, border-left 4px solid #ffc107, padding 15px, margin 15px 0
.hp-advantage     — background #e8f4f8, border-left 4px solid #0096D6, padding 15px, margin 15px 0
.grid             — display grid, auto-fit columns, minmax 300px, gap 20px
.metric           — background #f8f9fa, padding 15px, border-radius 5px
.metric-label     — font-size 12px, color #666, uppercase, letter-spacing 1px
.metric-value     — font-size 24px, color #00567C, font-weight bold
.source-link      — color #0096D6, font-size 12px, text-decoration none
.legal-note       — background #f0f0f0, padding 15px, border-radius 5px, font-size 13px
.footer           — text-align center, color #666, font-size 12px, padding 20px, border-top 1px solid #ddd
.critical         — color #d9534f, font-weight bold (use sparingly — only for verified critical issues)
```

---

## HP ZGX Product Reference

Use only these verified specs. Do not assert specs not on this list. Mark any unverified claims [NEEDS_VERIFICATION].

### ZGX Nano
- NVIDIA GB10 Grace Blackwell Superchip
- 128GB unified memory (CPU and GPU share the same pool via NVLink-C2C — no PCIe bottleneck)
- 273 GB/s memory bandwidth
- 1,000 TOPS at FP4
- ARM-based CPU, Linux OS
- Common Criteria EAL4+ certified BIOS
- Federal configuration available: WiFi and Bluetooth physically desoldered from the board (hardware-level wireless elimination, not software-based)
- BIOS controls: ability to disable boot from removable media
- ZGX Toolkit VS Code extension: device discovery via ZGX Device Manager, SSH key authentication, compute offload from Windows, Mac, or Linux to Nano
- No additional enterprise licensing costs for ZGX Toolkit
- Enterprise network compatible without mDNS or multicast traffic requirements
- Open-source stack reviewable by compliance teams
- Source for specs: HP QuickSpecs c09212373 — https://h20195.www2.hp.com/v2/GetDocument.aspx?docname=c09212373
- Currently in market

### ZGX Fury
- NVIDIA GB300 Grace Blackwell Ultra Superchip
- 784GB unified memory (496GB LPDDR5X + 288GB HBM3e)
- 8 TB/s memory bandwidth
- Fifth-generation Tensor Cores, FP4 capable
- NVLink-C2C interconnect
- ConnectX-8, 2x 400G networking
- 1,600W liquid cooling, 6U rackable (~40 lbs)
- Expected in market August 2026 — always confirm current availability date before publishing

### ZGX Toolkit open-source stack
Base: Python, Podman, Ollama, Miniforge, curl, nvtop, btop, screen
Python environment: uv, JupyterLab, poetry, MLFlow, Streamlit, Gradio, OpenWebUI
GPU stack: PyTorch, CUDA (current versions at release), Driver
Source: hp.com/us-en/workstations/zgx-onboard.html (verify before publishing)

---

## Positioning Guardrails

### Frame advantages around, in priority order
1. Support infrastructure — HP global enterprise support vs. community forums
2. Software licensing costs — ZGX Toolkit free vs. competitor enterprise licensing fees
3. Developer tooling — VS Code native extension vs. configuration complexity
4. Enterprise network compatibility — no mDNS/multicast requirements
5. Security posture — hardware-level controls, Common Criteria EAL4+, physical wireless desoldering for Federal
6. Procurement and supply chain — standard HP channels, spare parts availability

### Avoid
- Leading with raw performance claims unless directly supported by published benchmarks with full methodology disclosed
- Claiming the competitor's product is unreliable based solely on forum posts — characterize as "user-reported" and link to the specific thread
- Attacking core platform quality if both products share the same underlying chip — focus on implementation, support, and tooling instead
- Making absolute security claims — use "with enhanced security features" framing

### Shared platform acknowledgment pattern
When both HP and competitor use the same underlying chip (e.g., NVIDIA GB10), include a note like:
"Both [Competitor Product] and HP ZGX Nano utilize the same NVIDIA GB10 reference architecture. Differentiation should focus on implementation quality, software tools, support infrastructure, and total cost of ownership rather than the underlying compute platform."
This note belongs in Sales Positioning Guidance. Including it builds credibility and prevents overreach.

### Competitive context reference points
- NVIDIA AI Enterprise licensing: $629/unit/year, 3-year commitment for production use (verify current pricing before publishing)
- NVIDIA Sync mDNS requirement: .local addresses, may not work in enterprise networks blocking multicast traffic; requires Apple Bonjour Print Services for Windows users
- ZGX Nano pricing: approximately $4,500 (verify before publishing)

---

## Quality Checklist — Verify Before Delivering

Run through this before outputting the HTML file:

- [ ] No forbidden superlatives anywhere in the document (best, always, never, eliminate, superior, optimal, maximize, guarantee, ensure, will as certainty, secure as absolute, the leading, anywhere, continuous)
- [ ] Every competitor claim names the specific product, not "the competition"
- [ ] Every factual claim about the competitor has a source link with a date
- [ ] No source is older than 12 months from the battlecard date
- [ ] HP advantage claims are sourced from HP QuickSpecs, official documentation, or published HP materials
- [ ] No speculative technical claims — anything unverified is marked [NEEDS_VERIFICATION]
- [ ] Shared platform architecture acknowledged in Sales Positioning if applicable
- [ ] Federal section included only if there is a real, sourced differentiator
- [ ] Legal compliance banner present immediately below header
- [ ] Footer includes Legal Training Guide compliance note and 6-year substantiation retention reminder
- [ ] File is self-contained HTML — no external CSS or JS dependencies
- [ ] "Internal Use Only" and "Pending Legal Review" present in header
