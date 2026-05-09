---
name: technical-blog-post
description: Write a structured technical blog post for a developer or technical audience. Use this skill whenever the user asks to write a blog post, technical article, developer post, or thought leadership piece. Always use for any blog post or technical article writing request.
---

# Technical Blog Post Skill

## Purpose
Produce a publication-ready technical blog post that is accurate, developer-credible, and aligned with HP ZGX PMM standards. Output should require minimal editing beyond inserting final screenshots and company-specific CTAs.

---

## Inputs Required

Gather before writing. Ask if not provided:

- Title: working title or main function/capability being covered
- Target audience: who will read this (e.g., ML engineers, Federal IT architects, healthcare researchers, academic faculty)
- Word count: target length (default 1,500-2,000 words if not specified)
- Core feature to highlight: the specific capability at the center of the post
- Technical implementation language: primary programming language for code examples
- Primary value proposition: 1-2 sentences on what the reader gains
- Company/product CTA: what to direct readers toward at the end

If any inputs are missing, ask before writing. Do not substitute assumptions for missing inputs on audience, feature, or CTA.

---

## Content Standards

- Technical accuracy first: never assert capabilities not documented or verifiable
- No marketing hyperbole: claims must be defensible; avoid superlatives without evidence
- Active voice: write as a practitioner, not a press release
- Define terms on first use: italicize technical terms when first introduced
- Short paragraphs: 3-4 sentences maximum
- Practical over theoretical: ground every concept in implementation reality
- Privacy-aware framing: reference data governance and local compute advantages where relevant, without citing specific compliance standards unless explicitly requested
- Narrative-first: lead with a concrete scenario or real practitioner pain before introducing the technology. Show the reader their world first.

---

## Structure

### 1. Introduction (150-200 words)
- Hook grounded in a real pain point: privacy constraints, infrastructure friction, workflow bottlenecks, deployment complexity, or reproducibility failures
- Brief overview of the feature or solution
- Clear statement of what the reader will learn or be able to do after reading
- Do not start with "In today's world" or generic AI trend openers
- Strong hook options: open with a specific scenario -- a researcher who cannot send patient data to a cloud API, a developer waiting 40 minutes for a cloud GPU to provision, a compliance team that killed an AI project because data had to leave the building, a grad student who cannot reproduce last month's experiment because the model version changed upstream

### 2. Technical Background (250-300 words)
- Explain the underlying problem with enough depth to be credible to a technical reader
- Describe current approaches and their specific limitations
- Establish technical requirements or context for the implementation

For memory and compute concepts, always use a concrete analogy before introducing specifications. Proven analogies from project work:

- Memory bandwidth as a chef's hands moving across a counter: a huge counter (lots of memory) does not help if the chef can only reach slowly. For autoregressive inference, the model must read all its weights on every single token generation. At 273 GB/s on the ZGX Nano, a 100GB model takes roughly 370ms per token in memory reads alone. The ZGX Fury at 8 TB/s reduces that same read to under 15ms. The bottleneck is reach speed, not counter size.
- Unified memory as removing a wall: standard discrete GPU setups move data across PCIe between separate CPU and GPU memory pools. NVLink-C2C on Grace Blackwell eliminates that transfer entirely -- CPU and GPU share the same pool with hardware-level coherency. No copies, no bottleneck.
- Local compute as a dedicated test kitchen vs. renting time in a shared commercial kitchen: dedicated equipment, no scheduling queue, no per-use billing, and the ingredients never leave the premises.
- KV cache as the growing cost of remembering a conversation: model weights are the fixed read cost per token. KV cache is the variable cost that grows with context length and concurrent users. Long conversations or many simultaneous users saturate memory faster than model size alone suggests.

### 3. Implementation Guide (600-800 words)
- Step-by-step setup written for a practitioner
- Required dependencies and configurations listed explicitly
- Code snippets with inline comments on key logical blocks
- Implementation best practices called out distinctly
- Error handling included -- do not omit
- For ZGX Toolkit posts: reference the VS Code extension install (search "ZGX Toolkit" in VS Code extensions marketplace), ZGX Device Manager for device discovery, SSH key authentication flow, and the compute offload pattern that lets developers on Windows, Mac, or other Linux devices run AI workloads on the Nano without changing their local environment
- Insert [SCREENSHOT 1] and subsequent placeholders at logical points with a one-line description of what each should show

### 4. Practical Example (400-500 words)
- Real-world use case matching the target audience's actual workflow
- Complete, runnable code example -- not pseudo-code
- Expected outputs and results described
- Additional [SCREENSHOT X] placeholders where visual confirmation adds value
- Prioritize regulated industry scenarios. Benchmark: the ZGX Nano healthcare demo post generated approximately 5,000 LinkedIn impressions, 6 GitHub stars, and 3 repo forks. It worked because it led with a real practitioner problem (PHI in AI workflows), included a GitHub link, was specific enough to feel credible, and was short.

Proven use cases by vertical:
- Healthcare: polypharmacy drug interaction checking on PHI that cannot leave the device; clinical NLP on unstructured records; medical imaging analysis with local inference. The polypharmacy demo -- identifying interactions across 6+ concurrent medications using open-source models, no cloud backend, no API keys -- is the reference for what this content looks like when it works.
- Federal/SLED: air-gapped model development for classified environments; reproducible auditable analysis pipelines; offline fine-tuning on sensitive datasets
- Academic: IRB-compliant research where patient or student data cannot leave institutional infrastructure; reproducible environments that eliminate "works on my machine" failures across research teams; grant-funded projects where API cost unpredictability is a budget risk mid-project
- General AI developer: local fine-tuning with LoRA on sensitive data; eliminating cloud round-trip latency during development iteration; cost predictability for teams running many experiments

### 5. Advanced Considerations (200-300 words)
- Performance optimization tips specific to the implementation
- Security and data governance best practices
- Common pitfalls -- be specific, not generic
- For memory-intensive workloads: address context window management, KV cache growth at scale, and concurrency limits honestly. The ZGX Nano's 273 GB/s bandwidth makes it a development and experimentation device, not a high-concurrency production inference server. The ZGX Fury's 8 TB/s changes this calculus for sustained workloads. Do not overstate production inference viability for the Nano.
- Acknowledge trade-offs where they exist -- this is what distinguishes credible technical content from vendor marketing

### 6. Conclusion (100-150 words)
- Concise summary of key benefits
- Clear call to action directed at the specified company/product contact point
- End with a forward-looking statement, not a summary restatement

---

## Formatting Requirements

### Code Blocks
- Use triple backtick [language] for all code snippets
- Comment every logical block, not every line
- Begin each code section with a brief line on prerequisites and expected outcome
- Keep examples focused and runnable -- no padding code

### Screenshot Placeholders
- Format: [SCREENSHOT X: Brief description of what this screenshot should show]
- Typical count: 2-4 per post

### Text Formatting
- ## for main section headers
- ### for subsections
- Bullet points for lists of 3 or more items
- Bold for key concepts and emphasis
- Italic for technical terms on first use
- [link text](URL) format for documentation references

### Tone
- Professional but conversational: write as a knowledgeable practitioner
- Avoid vendor framing ("our solution enables you to...")
- Prefer concrete over abstract: "reduces model setup time from hours to minutes" not "improves developer productivity"
- For academic audiences: lead with research integrity, reproducibility, and data governance before hardware specs. Earn intellectual credibility first. Two minutes establishing the real research problem is worth more than a spec sheet to a skeptical faculty audience.

---

## HP ZGX Product Reference

Use only these verified specs. Do not assert specs not on this list.

### ZGX Nano
- NVIDIA GB10 Grace Blackwell Superchip
- 128GB unified memory (CPU and GPU share the same pool via NVLink-C2C -- no PCIe bottleneck)
- 273 GB/s memory bandwidth
- 1,000 TOPS at FP4
- ARM-based CPU, Linux OS
- Works as a remote compute target from Windows, Mac, or other Linux devices via ZGX Toolkit VS Code extension
- Model capacity estimate at FP4: approximately 217B parameters for inference (0.85 efficiency factor; actual varies with batch size, sequence length, framework overhead)
- Currently in market

### ZGX Fury
- NVIDIA GB300 Grace Blackwell Ultra Superchip
- 784GB unified memory (496GB LPDDR5X + 288GB HBM3e)
- 8 TB/s memory bandwidth
- Fifth-generation Tensor Cores, FP4 capable
- NVLink-C2C interconnect between CPU and GPU
- ConnectX-8, 2x 400G networking
- 1,600W liquid cooling, 6U rackable form factor (approximately 40 lbs)
- Model capacity estimates at FP4: approximately 1,333B parameters inference, approximately 733B QLoRA fine-tuning (0.85 efficiency factor; actual varies)
- Expected in market August 2026 -- always confirm current availability date before publishing any post that references it

### ZGX Toolkit
- VS Code extension: install via VS Code extensions marketplace, search "ZGX Toolkit"
- Handles ZGX device discovery via ZGX Device Manager, SSH key authentication, and network connection to ZGX Nano
- Allows developers on Windows, Mac, or other Linux devices to offload AI compute to ZGX Nano on the network without changing their local development environment
- Open-source stack installed on the Nano:
  - Base system: Python, Podman, Ollama, Miniforge, curl, nvtop, btop, screen
  - Python environment: uv, JupyterLab, poetry, MLFlow, Streamlit, Gradio, OpenWebUI
  - GPU stack: PyTorch, CUDA (current versions at time of release), Driver
- Fully open-source -- source code reviewable by compliance teams. This is a meaningful differentiator for regulated industry buyers; call it out explicitly in compliance-focused posts.

---

## HP ZGX PMM Positioning Guardrails

### Always apply
- Frame around AI development workflow acceleration, not inference deployment
- Local compute primary message: data never leaves the device, no cloud dependency, reproducible environments
- For regulated industry audiences: lead with data governance and air-gap capability before performance specs
- Do not use inference as the primary framing for ZGX use cases
- "87% of AI projects never reach production" is a strong hook for thought leadership pieces -- infrastructure friction, not model quality, is the primary barrier

### Product-specific credibility signals
- ZGX Nano: unified memory eliminating PCIe bottleneck, 128GB fitting models that require expensive multi-GPU cloud setups, 1,000 TOPS at FP4, ARM efficiency and thermal profile, open-source toolkit stack reviewable by compliance teams
- ZGX Fury: 8 TB/s bandwidth enabling fluid token generation on very large models, 784GB coherent memory for massive model capacity, rackable form factor for enterprise deployment, ConnectX-8 for clustering
- ZGX Toolkit: the compute offload workflow (develop on any OS, compute on Nano) is the primary story; open-source compliance-reviewable stack is the secondary signal for regulated buyers

### Audience calibration
- ML engineers and data scientists: technical depth, specific framework compatibility, memory and bandwidth specs, LoRA fine-tuning workflow, local iteration loop
- Federal/healthcare IT: data governance, air-gap deployment, on-premises control, open-source reviewability -- specs are secondary
- Academic faculty: reproducibility, IRB compliance facilitation, grant budget predictability (no API cost surprises mid-project). This audience is skeptical of vendor content. Earn credibility before making product claims.
- General AI developer: local iteration loop speed, eliminating cloud round-trips, cost predictability at scale
- Sales enablement readers: include a "Key Talking Points" callout box after the conclusion

### Competitive context (use when relevant, not as primary framing)
- NVIDIA DGX Spark: made the same positioning mistake of leading with inference without distinguishing evaluative from production use cases. ZGX differentiates by centering developer workflow.
- Cloud GPU break-even: valid for cost-conscious audiences. ZGX Nano vs. T4 at approximately /bin/sh.53/hr: at 40 hrs/week break-even is roughly 4 years; at 24/7 operation roughly 12 months. Against A100 at approximately /hr: at 40 hrs/week under 12 months. Always cite the specific cloud instance, state the usage assumption, and frame for teams running many experiments. Do not use break-even math without these qualifications.

---

## Output Format

Produce the complete blog post as a single markdown document:

1. Title (H1)
2. Byline placeholder: By [Author Name] | [Date]
3. Full post body following the structure above
4. All [SCREENSHOT X] placeholders with one-line descriptions
5. All code blocks formatted and commented
6. CTA at the end of the conclusion

After the post, include an Editorial Notes section (not for publication):
- Technical claims requiring verification before publishing
- Suggested internal reviewers (e.g., "recommend NVIDIA co-marketing review if referencing GPU benchmarks")
- Sections where additional customer evidence would strengthen the post
- If post references ZGX Fury: flag August 2026 availability date for confirmation before publishing