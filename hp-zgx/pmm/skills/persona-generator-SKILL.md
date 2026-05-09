---
name: persona-generator
description: Generate a detailed buyer or user persona for HP ZGX products or related AI development platforms. Use this skill whenever the user asks to create, build, or develop a persona, buyer profile, user archetype, or ICP profile. Also use when the user asks to update or refine an existing persona. Produces structured personas grounded in provided context, research inputs, or interview findings -- never fabricates details not supported by evidence. Always use this skill for any persona creation or buyer profile request.
---

# Persona Generator Skill

## Purpose
Produce a detailed, grounded persona for a target buyer or user of HP ZGX products or related AI development platforms. Every detail must be grounded in provided context, research inputs, or documented interview findings. Never fabricate product features, user behaviors, or market assumptions.

---

## Inputs Required

Gather before building. Ask if not provided:

- Product context: ZGX Nano, ZGX Fury, ZGX Toolkit, or broader HP AI portfolio
- Persona type: end user (AI developer, data scientist, ML engineer) or buyer (IT director, procurement, department head)
- Vertical: Federal/SLED, Healthcare, Legal, Higher Education, Private Sector, or general AI developer
- Any existing research inputs: interview findings, discovery notes, win/loss data, survey results
- Differentiation from existing personas: is this a new persona or a refinement of an existing one?

If research inputs are missing, flag each section as TBD and note what input is needed to fill it.

---

## Content Standards

- Ground every detail in realistic behavior or documented context
- Do not hallucinate product features or benefits
- If information is unavailable, mark as TBD and specify what input is needed
- Distinguish between confirmed findings (from interviews or data) and reasonable assumptions (clearly labeled)
- Use realistic language in quotes -- avoid jargon or overly polished phrasing

---

## Persona Structure

### Fictional Name and Title
Make them relatable. Reflect typical roles that ZGX products target. Include job title and seniority level.

### Background and Role
- Job description and day-to-day responsibilities
- Organization size and type
- Domain and industry focus
- Relationship to AI development workflows

### Goals and Objectives
- What they are trying to achieve professionally
- Strategic initiatives they care about
- How AI development fits into their broader mandate

### Pain Points and Challenges
- What frustrates them today in their AI development or procurement workflow
- Inefficiencies, blockers, and risks they face
- Specific friction with current tools, environments, or infrastructure
- Ground in interview findings or documented research where available

### Technical Sophistication
- AI/ML literacy: Low / Medium / High
- Familiarity with development tools and infrastructure (Docker, Kubernetes, PyTorch, CUDA, etc.)
- Comfort with Linux, command line, or hardware configuration

### Current Workflow
- How they get their work done today
- Tools used, steps followed, key constraints
- Where ZGX products could fit or currently fit in this workflow

### Key Success Metrics
- How their performance is measured
- KPIs or business outcomes they influence
- What "winning" looks like for this persona

### Specific Use Cases for ZGX Products
2-3 high-value use cases grounded in what this persona actually does or would do:
- Describe the use case
- Explain how the ZGX product supports it
- Note whether this is confirmed (from research) or hypothetical (flag as assumption)

### Quotes
1-2 quotes reflecting their mindset, frustrations, or hopes. Use realistic phrasing. Avoid jargon. If grounded in actual interview data, note the source.

### Decision-Making Authority and Influence
- Role in procurement or tool selection process
- Who they influence and who influences them
- Relationship to the economic buyer if this is an end user persona

### Differentiated Value Proposition
- What is unique about ZGX products for this persona specifically
- Why it stands out from cloud alternatives, competing hardware, or current solutions
- Grounded in the pain points and workflow sections above

### Day in the Life (optional but recommended)
A short narrative summary: 3-5 sentences describing a representative day. Highlight key friction points that ZGX addresses. Makes the persona feel real rather than abstract.

---

## HP ZGX Positioning Context

Apply when building ZGX-specific personas:

End user personas (ML engineers, data scientists, AI developers):
- Primary tension: environment inconsistency, cloud cost unpredictability, infrastructure friction slowing development iteration
- ZGX value: dedicated local compute, reproducible environments, no cloud round-trips, data stays on device

Buyer personas (IT directors, procurement, department heads):
- Primary tension: compliance risk, vendor lock-in, unpredictable cloud costs, difficulty standardizing AI development environments across teams
- ZGX value: on-premises control, predictable cost, NVIDIA-certified platform, enterprise support model

Regulated industry adjustments:
- Federal/SLED: data sovereignty, air-gap deployment, FIPS posture, no cloud dependency
- Healthcare: PHI never leaves the device, IRB compliance, reproducible research
- Legal: confidential data on-premises, consistent environments for repeatable analysis
- Higher Education: no API cost unpredictability, FERPA/HIPAA facilitation, research reproducibility

---

## Output Format

Produce the persona as a structured document using the sections above. After the persona, include:

### Research Gaps
List any sections marked TBD and specify exactly what input or research would be needed to complete them. Frame as: "To complete [section], we need [specific input]."

### Confidence Assessment
Brief note on overall confidence level (High / Medium / Low) based on how much of the persona is grounded in actual research vs. reasonable assumption. Be specific about which sections are weakest.
