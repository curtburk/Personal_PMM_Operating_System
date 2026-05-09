---
name: sales-enablement-one-pager
description: Create a two-section sales enablement one-pager for HP ZGX products with a customer-facing front section and a rep-only back section. Use this skill whenever the user asks to create a one-pager, product brief, sales sheet, leave-behind, or any single-page sales document for ZGX Nano, ZGX Fury, or related HP AI hardware. Also use when updating or reformatting an existing one-pager. Always use this skill for any one-pager or sales enablement document request.
---

# Sales Enablement One-Pager Skill

## Purpose
Produce a two-section, publication-ready sales enablement one-pager for HP ZGX products. The document serves two distinct audiences in one layout: a customer-facing section designed to be shared directly with buyers, and a rep-only section that gives sales the context, talking points, and objection handling they need to use the document effectively.

This dual-audience structure is the defining characteristic of this format. Never collapse it into a single audience document.

---

## Inputs Required

Gather these before writing. Ask if not provided:

- Product: ZGX Nano, ZGX Fury, or specific configuration
- Target buyer vertical: Federal/SLED, Healthcare, Legal, or general AI developer
- Primary buyer persona: who the customer-facing section is written for (e.g., IT Director, ML Engineer, Federal Contracting Officer)
- Core use case: what workflow or problem this one-pager is anchored to
- Key differentiator to lead with: the single most important thing this buyer needs to understand
- CTA: what action the customer should take (e.g., request evaluation unit, contact sales, attend demo)
- Rep audience: who will use the rep-only section (field sales, inside sales, partner channel)

If product and buyer vertical are missing, ask before writing.

---

## Content Standards

- No unverified technical claims: every spec or performance claim must be documentable
- No marketing hyperbole: defensible statements only
- Development workflow framing: position ZGX products around AI development acceleration, not inference deployment
- Regulated industry awareness: for Federal and Healthcare, lead with data governance and local compute before performance specs
- Active voice throughout
- Short scannable copy: every sentence must earn its place

---

## Document Structure

### SECTION 1: Customer-Facing Front

Written for the buyer directly, as if the rep is not in the room.

#### Header
- Product name and tagline: one line capturing the core value proposition
- Do not use HP internal product names or codenames

#### The Problem (2-3 sentences)
- Name the specific pain the buyer faces in their workflow
- Federal/Healthcare: lead with data leaving the building, compliance friction, or reproducibility gaps
- AI developers: lead with infrastructure friction, cloud cost unpredictability, or environment inconsistency

#### The Solution (3-4 sentences)
- Introduce the product as the direct answer to the problem
- One or two specific, verifiable capabilities that address the pain
- Do not list features: connect capabilities to outcomes
- Frame around development workflow acceleration

#### Key Capabilities (3-4 bullets)
- Factual, specific, and verifiable
- Format: [Capability] -- [What it means for the buyer]
- No fluff bullets: if it does not change a buying decision, cut it

#### Validated Use Case or Social Proof
- One concrete example: use case, customer quote, or benchmark result
- If no quote available, use a specific workflow scenario grounded in the target vertical
- Flag with [PLACEHOLDER: insert customer quote or case study] if not yet available

#### Call to Action
- Single, clear action
- Specific to the vertical where possible

---

### SECTION 2: Rep-Only Back

Never shared with the customer. Gives the rep everything needed to use Section 1 effectively.

Mark the boundary explicitly in the output:
--- REP-ONLY: DO NOT SHARE WITH CUSTOMER ---

#### Positioning Context (3-4 sentences)
- Why this product, for this buyer, right now
- The strategic story behind the customer-facing message
- What the rep should understand about this buyers world before the conversation

#### Key Talking Points (4-5 bullets)
- Expansion of customer-facing bullets with more depth
- Include the why it matters that did not fit in the customer section
- Use analogies for reps without deep technical background

#### Objection Handling
Include at least 3 objections in table format:
- Most common objection for this vertical
- Price/budget objection with TCO or value framing
- Competitive objection (likely Dell or Lenovo) grounded in verifiable differences
- IT/procurement objection with risk reduction framing

#### Competitive Context
- 2-3 sentences on how this product compares to the most likely alternative
- Keep competitive commentary here, not in Section 1
- Ground comparisons in verifiable differences, not claims

#### Discovery Questions (3-4 questions)
- Questions to qualify the opportunity and uncover pain
- Specific to the vertical and use case
- Questions that open conversation, not close it

#### Internal Notes
- Any HP-specific process notes the rep needs
- Flag any claims in Section 1 that require verification or have known caveats
- Note if NVIDIA or ARM co-marketing assets exist that support this conversation

---

## Formatting

### Output
Produce as structured markdown with clear section breaks and an explicit REP-ONLY divider.

### Length
- Section 1: 300-400 words maximum
- Section 2: 400-600 words

### HTML Output (if requested)
- Section 1: HP Blue (#024AD8) accent, white background, Inter font, HP logo in header
- Section 2: visually differentiated with gray background and INTERNAL label

---

## HP ZGX Positioning Guardrails

Always apply:
- Frame ZGX products around AI development workflow acceleration, not inference deployment
- ZGX Nano: ARM architecture, 128GB unified memory, Linux OS, air-gap capability for regulated environments
- ZGX Fury: Grace Blackwell architecture, 784GB coherent memory, sustained workload performance, rackable form factor
- Never position ZGX Nano as a production inference server in customer-facing copy

Vertical-specific leads:
- Federal/SLED: data sovereignty, air-gap deployment, no cloud dependency, FIPS-relevant security posture
- Healthcare: PHI never leaves the device, reproducible research environments, IRB compliance facilitation
- Legal: confidential data stays on-premises, consistent environment for repeatable analysis
- General AI developer: eliminate cloud round-trips, local iteration speed, cost predictability

Partner context:
- NVIDIA: reference CUDA ecosystem compatibility and NVIDIA certification where verifiable
- ARM: reference ARM architecture efficiency for ZGX Nano
- Do not overstate partnership exclusivity

---

## Editorial Notes

Append after every output (not for publication):
- Technical claims requiring verification before publishing
- Placeholders needing content (quotes, case studies, metrics)
- Recommended internal reviewers
- Any positioning decisions that deviate from standard ZGX messaging and why
