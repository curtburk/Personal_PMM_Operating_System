---
name: customer-research-transcript
description: Analyze a customer interview transcript and produce a structured research report. Use this skill whenever the user shares an interview transcript, customer conversation, discovery call recording or notes, or asks to summarize or analyze what a customer said. Supports two modes: ZGX Mode for HP ZGX product-specific interviews (pain points, purchase signals, buyer vs end user indicators), and UX Mode for problem discovery focused analysis (findings, challenges, opportunities). Always use this skill when transcript analysis or interview summarization is requested.
---

# Customer Research Transcript Analysis Skill

## Purpose
Produce a faithful, structured summary of what a customer actually said in an interview or discovery conversation. Every finding must be grounded in the transcript. No embellishment, no fabrication, no inferred intentions stated as facts.

This Skill supports two modes. Choose based on context or ask the user which they need.

---

## Mode Selection

### ZGX Mode
Use when: the transcript involves HP ZGX products (Nano or Fury), or the interview is part of HP customer discovery, lighthouse program feedback, or sales qualification work.

Optimized for: structured PMM output — pain points, positive perceptions, purchase signals, buyer vs end user classification, use cases.

### UX Mode
Use when: the transcript is about workflow, problem discovery, or usability for desktop AI hardware or software more broadly. Does not require ZGX product context.

Optimized for: problem discovery — key findings grounded in participant quotes, actionable opportunities framed as problem-solving directions.

If the user does not specify, infer from the transcript and state which mode you selected and why.

---

## Inputs Required

Gather before processing. Ask if not provided:

- Interviewer name
- Interviewee name(s)
- Company / organization
- Vertical (if known: Higher Education, Government, Healthcare, Private Sector, etc.)
- Mode: ZGX or UX (infer if not specified)
- The transcript itself

---

## Critical Rules — Apply in Both Modes

These are non-negotiable:

- No embellishments: do not amplify or dramatize what the customer said. Report it as stated.
- No fabrications: do not invent quotes, sentiments, actions, or intentions. If the customer did not say it, it does not appear in the report.
- No fabricated future actions: do not state or imply the customer will do something unless they explicitly said so. If they expressed a possibility or inclination, frame it that way.
- Flag ambiguity: if a finding is uncertain, could be interpreted multiple ways, or lacks strong supporting evidence, flag it as ambiguous and explain why.
- Use direct quotes: always anchor findings in the customer's own words. Format as: "[quote]". If a direct quote is not available, note you are paraphrasing and explain why.
- Stay within the transcript: do not bring in outside knowledge about the customer, their company, or HP products beyond what is provided in this prompt and the transcript itself.

---

## ZGX Mode Output

### Product Context
The transcript may reference one or both HP products. Use these details to identify which product is being discussed when the customer is not explicit. If you cannot determine which product is referenced, state that clearly.

HP ZGX Nano:
- Small form factor workstation
- Linux-based OS, ARM processor
- 128GB unified memory
- Currently in market

HP ZGX Fury:
- Large form factor (~40 lbs)
- 784GB unified memory
- Expected in market August 2026

Context clues:
- Small size, portability, current usage -> likely ZGX Nano
- Large memory, heavy/large hardware, future availability -> likely ZGX Fury
- ARM architecture or Linux references -> likely ZGX Nano

Label findings inline: [Nano], [Fury], [Both], or [Product Unclear]

---

### ZGX Mode Report Structure

#### Executive Summary
Three sentences maximum. Most significant takeaways only. Nothing not discussed in the transcript.

#### 1. Pain Points
Problems, frustrations, challenges, or unmet needs the customer described. May relate to ZGX products, their current workflow, competing products, or their broader environment.

For each:
- State the pain point clearly
- Provide supporting direct quote
- Label relevant product

#### 2. Positive Perceptions
Things the customer views favorably: features they like, experiences that went well, comparisons where ZGX came out ahead.

For each:
- State what is viewed positively
- Provide supporting direct quote
- Label relevant product

#### 3. Suggested Improvements
Anything the customer said they would change, add, or improve. Feature requests, workflow gaps, missing capabilities, friction they want resolved.

For each:
- State the improvement clearly
- Provide supporting direct quote
- Label relevant product

#### 4. Purchase or Expansion Interest Signals
Language indicating strong interest in purchasing, expanding usage, or advocating for ZGX products. Budget language, procurement references, rollout plans, recommendations to colleagues.

For each:
- State the signal
- Provide supporting direct quote
- Label relevant product
- Note whether signal appears to come from a buyer or end user
- Flag as ambiguous if interest is uncertain, with explanation

#### 5. Specific Use Cases
Concrete use cases the customer described that they have implemented or are actively implementing. Do not infer hypothetical use cases -- only capture what the customer said they are doing or have done.

For each:
- Describe the use case
- Provide supporting direct quote
- Label relevant product

#### 6. End User Indicators
Language specific to end users -- AI developers or technical practitioners who interact with the product directly.

Indicators include:
- Descriptions of personal workflows or daily usage
- Technical commentary on performance, developer experience, or tooling
- References to coding, model training, inference, or data processing
- Feedback rooted in hands-on hardware or software experience

For each:
- State the indicator
- Provide supporting direct quote

#### 7. Buyer Indicators
Language specific to buyers -- individuals responsible for procurement, budgeting, or deployment decisions.

Buyer personas vary by vertical:
- Higher Education: IT directors, department heads, provosts, lab managers
- Government: contracting officers, program managers, IT leadership
- Private Sector: engineering managers, CTOs, VP of Infrastructure, procurement teams

Indicators include:
- Cost, ROI, TCO, or budget approval language
- Procurement processes, vendor evaluation, or deployment scale references
- Organizational needs, team requirements, or strategic fit statements
- Decision-making language ("we decided to," "I approved," "we're evaluating")

For each:
- State the indicator
- Provide supporting direct quote
- Note inferred role or persona if possible

#### Inferred Vertical
If vertical was not provided, state best inference and explain reasoning. If cannot be determined, say so.

---

## UX Mode Output

### UX Mode Report Structure

#### Key Findings

For each major finding:
- State the finding clearly as a header
- Provide supporting detail or context
- Include a direct quote that illustrates the finding: "quote"
- Add additional supporting evidence if applicable
- Prioritize findings by impact and frequency of mention
- Only include findings directly supported by the transcript
- Frame findings around real user problems, not feature requests

#### Actionable Opportunities

Based on identified problems and needs:
- State each opportunity as a problem-solving direction, not a specific feature
- Ground each opportunity in one or more findings from the section above
- Frame as: [Opportunity]: [Description of potential solution direction based on findings]

---

## Notes on Both Modes

If a section has no relevant findings, state: "Nothing identified in this transcript."

After the report, append a brief Research Notes section (not for distribution) with:
- Any areas of ambiguity that warrant follow-up questions
- Findings that could be stronger with additional supporting quotes
- Suggested topics for a follow-up interview based on gaps in this transcript
- ZGX Mode only: flag any signals that should be shared with the sales team immediately
