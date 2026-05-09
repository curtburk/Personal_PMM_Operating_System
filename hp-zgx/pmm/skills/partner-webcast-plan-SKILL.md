---
name: partner-webcast-plan
description: Build a structured session plan for an HP ZGX co-marketing webcast, webinar, livestream, or panel event with NVIDIA, ARM, or other partners. Use this skill whenever the user asks to plan a joint webcast, webinar, livestream, demo session, or single-event partner activity. Produces a publication-ready session brief designed to share with partner teams quickly for reaction and collaboration. For multi-phase programs like innovation challenges or hackathons, use partner-program-plan instead.
---

# Partner Webcast Session Plan Skill

## Purpose
Produce a structured, shareable session plan for a single HP ZGX co-marketing event. Output should be detailed enough to send directly to partner teams for review — clear enough to get a useful reaction in one pass, with open questions explicitly flagged so partners know exactly what still needs input.

---

## Inputs Required

Gather before writing. Ask if not provided:

- **Event type**: webcast, webinar, livestream, panel, joint demo session
- **Partners involved**: which organizations and their roles
- **Core demo or technical content**: what will be shown — this is the centerpiece; nail this before writing anything else
- **Target audience**: who attends (ML engineers, Federal IT, healthcare developers, academic, sales teams)
- **Primary objective**: what HP wants out of this (developer credibility, brand positioning, pipeline, content creation)
- **Target duration**: default 60-75 minutes unless specified
- **Known constraints**: speaker availability, partner bandwidth, technical requirements

---

## Content Standards

- **Narrative before product**: open with the audience's pain, not HP's announcement. The problem comes before the hardware.
- **Partner-specific value**: every partner gets their own value prop section. If you cannot clearly articulate why ARM or NVIDIA would say yes, the plan is not ready to share.
- **Demo is the centerpiece**: protect the demo time. Everything else — intro, architecture explainer, Q&A — exists to frame and follow the demo.
- **Collaboration tone**: this document circulates as a working draft. Include an explicit invitation for partner input at the top. These are collaborative plans, not HP decrees.
- **Honest about unknowns**: flag open questions explicitly. Partners respect plans that acknowledge what still needs validation.

---

## Document Structure

### Header Block
```
Working Title: [Title]
Status: Draft
Last Updated: [Date]
Owner: Curtis Burkhalter, Technical Product Marketing Manager, HP

[Collaboration note for partner reviewers —
e.g., "@[Name] feel free to propose changes — this is a first draft"]
```

### Concept
- 2-3 sentences on what the event is and what makes it distinctive from a standard vendor webinar
- The core narrative — what story this tells about HP ZGX in the AI ecosystem
- Lead with what it is *not* before stating what it *is*

Strong framing patterns from prior work:
- "Unlike typical hardware webcasts focused on inference benchmarks, this session is built around a live development session."
- "A developer will work through a real AI workflow on the HP ZGX Nano while the audience watches the development loop in action."
- State the core narrative explicitly: "The HP ZGX Nano is a developer machine. The ARM + GB10 architecture removes the friction that slows down AI experimentation."

### Target Audience
- Primary audience: job title, role context, the specific constraints they face
  - ML engineers constrained by GPU memory limits during development, forced to work with proxy models or wait for cloud compute
  - AI developers in regulated industries (Federal, healthcare) who need local development environments for security or compliance
  - Technical leads evaluating workstation hardware for AI teams, seeking real-world comparisons to cloud-first or discrete GPU workflows
- What they gain from attending — practical and demonstrated, not abstract
- Why this audience would show up (pull, not just push)

### Strategic Value Per Partner
One section per partner. Each must answer:
- What does this activity do for *this partner's* strategic interests?
- What story does it let them tell that they cannot tell alone?
- What is the specific ask of them?

Partner value prop reference:

**HP**: Positions ZGX Nano as a developer platform, not an inference device. Produces genuine developer-facing content. Credibility transfer from ARM and NVIDIA association.

**ARM**: Demonstrates that the ARM processor is doing real work in the AI dev workflow — data loading, preprocessing, pipeline orchestration — not just along for the ride. This is a story ARM wants to tell in the AI space and rarely gets the right vehicle for.

**NVIDIA**: Expands the GB10/GB300 story beyond data center inference into local development. Puts the NVIDIA software stack (CUDA, TensorRT, NGC) front and center as what developers are actually building on. NVIDIA reference design credit belongs in all event framing.

**Hugging Face** (if involved): Content on their Hub, co-marketing association with NVIDIA and ARM, event traffic to their platform. Low lift relative to co-marketing value.

### Session Flow
Structure as numbered segments. For each:
- Segment title and duration
- Speaker/presenter assignment — specify role and facilitation responsibility, not just company ("ARM engineer facilitated by HP PMM")
- Content description: what happens, what gets shown
- Developer benefit — one line from the audience's perspective
- Transition note if relevant

**Default timing structure (60-75 min):**

| Segment | Duration | Speaker | Focus |
|---------|----------|---------|-------|
| The Problem | 10 min | ARM engineer, facilitated by HP PMM | Start with pain, not product. The cloud-local gap, memory wall, slow iteration cycle. Brief intro to how unified memory changes the constraints. Frame: "We're going to show you a development workflow, not a deployment benchmark." |
| Live Demo | 35-40 min | Developer (role TBD) | Real development workflow — see sub-structure below. This is the centerpiece; protect this time. |
| Architecture Payoff | 10 min | ARM (with HP PMM) | Explain *why* the demo worked, now that audience trust is earned. Unified memory, NVLink-C2C, ARM core contribution. This is where technical depth pays off. |
| From Dev to Deployment | 5 min | HP PMM | "Write once, run anywhere" — code on ZGX Nano runs on DGX, cloud GB200, no architecture translation. ZGX Nano as the starting point of a pipeline, not an isolated tool. |
| Q&A | 10 min | All speakers | Prepare honest answers about model size limits, training scenarios, cloud cost comparisons. |

**Live demo sub-structure (35-40 min):**

The demo is the credibility anchor. Structure as a real development workflow, not a product showcase. Proven flow:

1. **Loading a model that shouldn't fit** (10 min) — start with a model that would exceed discrete GPU memory; show it loading into unified memory without drama. Developer benefit: "I can work with the model I'm targeting, not a smaller proxy."
2. **Interactive experimentation** (10 min) — live prompt iteration, inspecting activations and intermediate outputs. Developer benefit: "I'm not waiting 30 seconds between experiments."
3. **Training / LoRA fine-tuning** (10 min) — show ARM cores handling data loading and preprocessing while GPU handles forward/backward passes; monitor GPU utilization staying high. Developer benefit: "My GPU isn't sitting idle waiting for data." Note: always confirm with the partner team what they want to highlight here before finalizing this segment.
4. **Debugging and profiling** (10 min) — intentionally introduce a problem; use profiling tools to identify it. Unified memory visibility makes this cleaner. Developer benefit: "I can see what's happening without guessing."

### Technical Requirements
- Hardware needed for the demo (ZGX Nano unit, model loaded in advance)
- Software stack (specify versions if known: vLLM, CUDA, profiling tools)
- Streaming / production setup
- Fallback plan if live demo fails (pre-recorded backup)

### Open Questions Per Partner
End with a dedicated section for each partner. Questions must be:
- Genuinely unresolved — not rhetorical
- Specific enough to get a useful answer in a single reply
- Framed collaboratively, not interrogatively

Example patterns from prior work:
- "An AI training/dev workflow is key to the developer narrative — is there anything specific you'd like to highlight in the fine-tuning segment?"
- "Do you have tooling or profiling visibility that shows CPU/GPU coordination during training? Developers will want to see the *why*, not just the result."
- "Who on your team could present this as a live coding session?"

---

## HP ZGX Positioning Guardrails

- ZGX Nano is a **developer machine** — never an inference box. Development workflow acceleration, not deployment benchmark.
- ARM cores are doing **real work**: data loading, preprocessing, pipeline orchestration. Show CPU/GPU coordination — "the processor isn't just along for the ride."
- **"Write once, run anywhere"**: code on ZGX Nano runs on DGX and cloud GB200 with no architecture translation. ZGX Nano is the starting point of a pipeline.
- **Regulated industry seeding**: plant healthcare and Federal relevance in audience framing without constraining the event scope. Permissive, not prescriptive.
- **NVIDIA reference design credit**: include in event framing and descriptions.

---

## Quality Checklist

- [ ] Status, last updated date, and owner at the top
- [ ] Collaboration note included for partner reviewers
- [ ] Every partner has an explicit value prop — not just HP's perspective
- [ ] Demo is the centerpiece with a structured sub-flow, not a vague "live demo" placeholder
- [ ] Speaker assignments specify role and facilitation responsibility, not just company
- [ ] Segment 3 (training/fine-tuning) has an explicit note to confirm with partner what they want to highlight
- [ ] Technical requirements include a fallback plan for demo failure
- [ ] Open questions section at the end — genuinely unresolved, specific, framed collaboratively
