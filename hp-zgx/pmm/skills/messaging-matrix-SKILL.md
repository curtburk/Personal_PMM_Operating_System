---
name: messaging-matrix
description: Create a structured messaging matrix for HP ZGX products in HP's required format. Use this skill whenever the user asks to build a messaging matrix, messaging framework, message map, positioning matrix, or any structured document that organizes product messaging by audience, persona, or use case. Critical: HP has a specific required internal format for messaging matrices -- always use this skill to ensure the output matches HP corporate standards rather than a generic format. Use for ZGX Nano, ZGX Fury, or any HP AI hardware messaging work including partner co-marketing with NVIDIA and ARM.
---

# Messaging Matrix Skill

## Purpose
Produce a messaging matrix in HP's required internal format for ZGX products. This is not a generic messaging framework -- it follows HP corporate structure and is designed for use in sales enablement, partner co-marketing, and product launch contexts.

The matrix organizes approved messaging by audience segment, persona, pain point, and proof point so that sales reps and partners can find the right message for the right buyer quickly.

---

## Inputs Required

Gather these before building. Ask if not provided:

- Product: ZGX Nano, ZGX Fury, or specific configuration
- Primary context: what is this matrix for (e.g., GTC conference, Federal sales enablement, NVIDIA co-marketing, partner training)
- Audience segments to cover: which buyer types need to be addressed (see standard segments below)
- Messaging pillars: the 2-4 core themes the matrix should organize around
- Any approved claims or proof points to include
- Any messaging that is explicitly off-limits or has been rejected previously

If context and audience segments are missing, ask before building.

---

## Content Standards

- No unverified technical claims: every proof point must be documentable
- No marketing hyperbole: avoid superlatives without evidence
- Development workflow framing: ZGX products are AI development platforms, not inference solutions
- Technically precise: this matrix may be reviewed by NVIDIA or ARM partner teams -- claims must hold up to technical scrutiny
- Consistent with approved positioning: do not introduce new positioning claims not already validated

---

## HP Messaging Matrix Format

HP requires a specific matrix structure. Always use this format. Do not substitute a different framework.

### Matrix Structure

The matrix has these columns in this order:

| Audience Segment | Buyer Persona | Primary Pain Point | Our Message | Key Proof Points | Supporting Features | Objection to Anticipate | Suggested Response |
|---|---|---|---|---|---|---|---|

### Column Definitions

**Audience Segment**
The market segment this row addresses. Standard ZGX segments:
- Federal/SLED
- Healthcare & Life Sciences
- Legal & Professional Services
- AI/ML Development Teams (general)
- Research & Academia
- Partner Enablement (NVIDIA, ARM)

**Buyer Persona**
The specific job title or role within the segment. Be specific:
- IT Director / CISO (procurement and security focus)
- ML Engineer / Data Scientist (technical practitioner focus)
- Federal Contracting Officer (compliance and procurement focus)
- Department Head / VP of AI (strategic and budget focus)
- Sales Engineer / Partner SE (technical enablement focus)

**Primary Pain Point**
The single most acute problem this persona faces that ZGX addresses. One sentence, written from the buyer's perspective, not the seller's. Start with an action or situation, not with HP.

**Our Message**
The core message for this persona. 1-2 sentences maximum. Must:
- Directly address the pain point named
- Frame around development workflow acceleration
- Be defensible and not require qualification
- Sound like something a knowledgeable person would say, not a press release

**Key Proof Points**
2-3 specific, verifiable facts or examples that support the message:
- Quantified where possible (e.g., 784GB coherent memory, not large memory)
- Sourced where possible (e.g., NVIDIA benchmark, customer case study)
- Flag as [UNVERIFIED] if not yet confirmed
- Flag as [PLACEHOLDER] if a proof point is needed but not yet available

**Supporting Features**
2-3 specific product features or capabilities that enable the message. Technical accuracy required. Do not list features that do not directly support the message in that row.

**Objection to Anticipate**
The single most likely pushback from this persona. Be specific to the persona and segment, not generic.

**Suggested Response**
A confident, factual response to the objection. 1-2 sentences. Should not be defensive -- reframe toward value or differentiation.

---

## Standard Messaging Pillars

For ZGX products, the matrix should be organized under these approved pillars unless the user specifies otherwise:

**Pillar 1: Accelerate AI Development Workflows**
Theme: ZGX eliminates the infrastructure friction that slows AI development from experimentation to production-ready models.

**Pillar 2: Data Never Leaves the Device**
Theme: For regulated industries, local compute means no data governance risk, no compliance delays, and no cloud dependency.

**Pillar 3: The Environment Your Models Actually Need**
Theme: Dedicated, reproducible AI development environments that eliminate the inconsistency between dev and production.

**Pillar 4: Partner-Validated Platform**
Theme: Built with NVIDIA and ARM to ensure the software stack works the way AI developers expect.

Organize matrix rows by pillar when the matrix covers multiple segments. Include a pillar header row to visually separate sections.

---

## Audience-Specific Guidance

### Federal/SLED
- Lead with data sovereignty and air-gap capability
- Reference FIPS-relevant security posture
- Avoid mentioning FedRAMP -- it is a SaaS certification, not applicable to hardware
- Contracting Officer persona: focus on procurement simplicity, warranty, and support SLAs
- ML Engineer persona in Federal: focus on classified data handling and reproducible research

### Healthcare & Life Sciences
- PHI never leaves the device is the primary message
- IRB compliance facilitation is a strong secondary message
- Reproducible research environments matter to research scientists
- IT Director persona: focus on HIPAA posture and support model
- Data Scientist persona: focus on local iteration speed and model experimentation

### AI/ML Development Teams (general)
- Lead with development workflow speed and local iteration loop
- Cloud cost comparison is a valid message here -- TCO framing appropriate
- ML Engineer persona: go deep on technical specs and framework compatibility
- Engineering Manager persona: focus on team productivity and environment consistency

### Partner Co-Marketing (NVIDIA, ARM)
- NVIDIA: emphasize CUDA ecosystem compatibility, GB10/Grace Blackwell architecture, certified platform status
- ARM: emphasize ARM processor efficiency, developer ecosystem, ZGX Nano architecture
- Partner SE persona: needs technical depth and competitive differentiation
- Do not overstate exclusivity of partnership in any customer-facing row

---

## Output Format

### Primary Output: The Matrix
Produce the matrix as a properly formatted markdown table. If the matrix covers multiple pillars, use pillar header rows to organize.

For complex matrices (more than 8 rows), also produce a simplified summary version with just: Persona, Our Message, and Top Proof Point -- for use as a quick-reference card.

### Secondary Output: Usage Notes
After the matrix, include a brief section for the sales team on how to use it:
- How to find the right row for their buyer
- Which rows are highest priority for the current context (e.g., GTC focus areas)
- Any rows marked [PLACEHOLDER] that need content before the matrix is ready to distribute

### Tertiary Output: Editorial Notes (not for distribution)
- Claims requiring verification before the matrix is approved
- Messaging decisions that deviate from standard ZGX positioning and rationale
- Recommended reviewers (e.g., NVIDIA co-marketing team, HP legal)
- Version and date for tracking

---

## HP ZGX Positioning Guardrails

Always apply:
- Never use inference as the primary framing for ZGX use cases
- ZGX Nano: ARM architecture, 128GB unified memory, Linux OS, regulated industry AI development
- ZGX Fury: Grace Blackwell Ultra, 784GB coherent memory, 8TB/s memory bandwidth, 1600W liquid cooling, 6U rackable
- Do not position ZGX Nano as a production inference server
- Development workflow acceleration is the approved governing theme across all segments

Technical claims requiring care:
- Memory bandwidth figures: verify against current NVIDIA specifications before publishing
- Concurrent request capacity: always context-dependent; do not state absolute figures without qualifying the model size and context window
- Break-even / TCO claims: require specific cloud pricing comparisons; use current AWS/Azure GPU instance pricing and flag the comparison instance explicitly
- Benchmark data: always cite the source (e.g., NVIDIA developer forums, internal testing) and date
