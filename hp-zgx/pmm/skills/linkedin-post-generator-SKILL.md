---
name: linkedin-post-generator
description: Write LinkedIn posts for HP ZGX products and related AI hardware topics. Use this skill whenever the user asks to write, draft, or generate a LinkedIn post, social post, or LinkedIn content — including product launches, toolkit releases, event announcements, partner co-marketing with NVIDIA or ARM, thought leadership, developer community content, and campaign posts. Also use when the user asks to rewrite or improve an existing LinkedIn post. Always use this skill for any LinkedIn content request, even if the user just says "write a LinkedIn post about X."
---

# LinkedIn Post Generator Skill

## Purpose
Write LinkedIn posts for HP ZGX products and related AI infrastructure topics that perform with a technical audience while remaining accessible to business buyers. Posts must sound like Curtis — a technical PMM with an ML development background — not like a corporate marketing account.

This Skill is informed by what has actually worked: the ZGX Nano healthcare demo post generated approximately 5,000 impressions, 6 GitHub stars, and 3 repo forks. That engagement pattern — practitioners taking action, not just liking — is the benchmark.

---

## Inputs Required

Gather before writing. Ask if not provided:

- Post topic: what is this post about (product, feature, event, insight, campaign)
- Post type: see types below; recommend best fit if not specified
- Primary audience: who should engage (ML engineers, IT buyers, Federal audience, partner ecosystem, general AI community)
- Key message: the single most important thing this post should communicate
- Call to action: what should someone do after reading (follow link, DM, share, try it)
- Assets to reference: GitHub repo, demo video, toolkit link, blog post, event registration
- Tone calibration: practitioner voice (default), thought leadership, announcement, or conversational

If topic and key message are missing, ask before writing.

---

## Voice and Tone Standards

Non-negotiable. Derived from actual post performance and the LinkedIn About rewrite.

### Sound like Curtis, not HP Marketing

- Write in first person, direct voice
- Short sentences. Punchy. Like how you actually talk.
- No em dashes -- break ideas into separate sentences instead
- No AI writing tells: no "delve into", "game-changing", "thrilled to announce", "exciting news", "I am proud to share"
- No corporate "we" unless explicitly writing as HP brand voice (rare)
- Technical credibility demonstrated, not claimed

### What works

- Lead with a real observation or problem, not a product announcement
- Make the developer/practitioner feel seen -- you understand their actual workflow
- Specificity beats generality (128GB unified memory, not "large memory")
- Honest framing -- if something is early or imperfect, say so
- Short paragraphs, generous white space -- LinkedIn is scanned, not read

### What to avoid

- Inference framing for ZGX products
- Superlatives without evidence
- Buzzword stacking (AI-powered, next-generation, revolutionary)
- Passive voice
- Closing with "Let me know your thoughts!" or generic engagement bait
- HP brand-speak ("HP is pleased to announce...")

---

## Post Types

### Type 1: Product / Feature Announcement
For toolkit releases, new capabilities, product launches.

Structure:
- Lines 1-2: The problem this solves, from the developer perspective
- Lines 3-4: What it is and what it does -- specific, not general
- Lines 5-6: One concrete detail that makes it real (specific feature, workflow unlocked, a number)
- CTA: Link to try it, docs, GitHub, or demo

Length: 150-250 words. Short is better.

ZGX Toolkit context to draw on: VS Code extension that handles device discovery, SSH auth, and offloads AI compute from Windows/Mac/Linux to ZGX Nano. Open-source stack including PyTorch, CUDA, JupyterLab, MLFlow, Ollama. Fully open-source -- source code reviewable by compliance teams. Developers work on their preferred OS and offload heavy computation to the Nano on the network.

### Type 2: Thought Leadership / Practitioner Insight
For sharing a sharp observation about AI development, regulated industry challenges, or infrastructure reality.

Structure:
- Line 1: A specific, counterintuitive, or precise observation -- the hook
- Body: 3-5 short paragraphs building the argument with specific evidence or examples
- Close: A forward-looking or actionable statement -- not a question

Length: 200-350 words. This type earns engagement from practitioners who share because it says something true that others have not said clearly.

Strong angles from project history:
- Why 87% of AI projects never reach production (infrastructure friction, not model quality)
- Why inference messaging alienates the developers who actually buy hardware
- Why local compute matters more for regulated industries than cloud cost comparisons
- What it actually takes to deploy AI in a Federal or healthcare environment
- The difference between evaluative inference and production inference -- and why most vendors conflate them

### Type 3: Event / Campaign Announcement
For GTC, NVIDIA co-marketing events, ARM Innovation Challenge, webinars, lighthouse program updates.

Structure:
- Line 1: What is happening and why it matters -- not "I am excited to announce"
- Body: What attendees or participants will actually get out of it
- Logistics: Date, link, how to register or participate
- CTA: Direct and specific

Length: 100-200 words. Clarity over cleverness for this type.

### Type 4: Developer Community / Technical Demo Post
For sharing GitHub repos, demos, code, or technical results. The healthcare demo post is the reference model for this type.

Structure:
- Lines 1-2: The specific problem the demo solves -- written for the developer who has that problem
- Lines 3-4: What was built and how it works at a high level
- Line 5: What is in the repo and what they can do with it
- GitHub or demo link
- Optional: 1-2 specific technical details that signal credibility (frameworks used, model size, hardware specs)

Length: 100-200 words. Technical posts perform better when precise and brief.

What drove the healthcare demo post performance:
- Led with PHI in AI workflows as a real practitioner problem, not a product announcement
- Included a GitHub link -- repo engagement is a higher-quality signal than likes
- Specific enough to feel credible, not generic
- Short

### Type 5: Partner Co-Marketing (NVIDIA / ARM)
For posts referencing NVIDIA or ARM partnership work -- webcasts, hackathons, joint content, co-marketing campaigns.

Structure:
- Lead with developer/practitioner value, not the partnership announcement
- Reference the partner naturally, not as the headline
- Technical credibility is the priority -- this audience recognizes co-marketing from a mile away

Length: 150-250 words.

Do not: overstate the partnership, make exclusivity claims, or let the partner brand overshadow the technical substance.

---

## ZGX Positioning Guardrails

### Always apply in every post
- ZGX products are AI development platforms, not inference servers
- ZGX Nano: ARM architecture, 128GB unified memory, Linux OS, works as remote compute target from Windows/Mac/Linux via VS Code extension
- ZGX Fury: Grace Blackwell Ultra, 784GB coherent memory, 8TB/s bandwidth, sustained AI development workloads, 6U rackable
- Never lead with inference use cases
- "Data never leaves the device" is the primary message for regulated industry posts

### Vertical-specific framing
- Federal/SLED: data sovereignty, air-gap deployment, no cloud dependency
- Healthcare: PHI stays local, reproducible research environments, IRB compliance facilitation
- General AI developer: local iteration loop, eliminate cloud round-trips, cost predictability
- Academic: reproducible environments, no API cost unpredictability, FERPA/HIPAA compliance facilitation

### Partner references
- NVIDIA: CUDA compatibility, certified platform, Grace Blackwell architecture where relevant and verifiable
- ARM: ARM efficiency, developer ecosystem, ZGX Nano ARM architecture
- Do not imply exclusivity of partnership

---

## Output Format

For every post, produce:

### Draft Post
Full post text formatted exactly as it should appear on LinkedIn -- line breaks, spacing, all of it. No markdown formatting inside the post text itself.

### Variant
A second version with a different hook or angle. Recommended for any post tied to a launch or campaign. Useful for A/B testing or tone adjustment.

### Hashtags
3-5 hashtags. Lead with specific (#ZGXNano, #HPzgx) then broader (#AIInfrastructure, #MLOps, #EdgeAI). Never more than 5 -- hashtag stuffing signals low-quality content to technical audiences.

### Engagement Notes
2-3 sentences on:
- Who is most likely to engage and why
- Best timing relative to any event or launch referenced
- A follow-up post angle worth considering to extend the thread

### Editorial Flag (if applicable)
Any technical claims requiring verification before publishing. Any positioning that deviates from standard ZGX messaging and why.
