---
name: partner-program-plan
description: Build a full program plan for a multi-phase HP ZGX co-marketing initiative with NVIDIA, ARM, or other partners. Use this skill whenever the user asks to plan an innovation challenge, hackathon, multi-phase co-marketing program, or any partner activity requiring logistics, hardware, judging, prizes, partner responsibilities, and a risk register. Produces a publication-ready project document suitable for internal alignment and formal partner proposals. For single events like webcasts or webinars, use partner-webcast-plan instead.
---

# Partner Program Plan Skill

## Purpose
Produce a comprehensive, publication-ready program plan for a multi-phase HP ZGX co-marketing initiative. Output is a formal project document — detailed enough for internal leadership alignment, structured enough to share with partner teams as a proposal, and specific enough to actually execute from.

---

## Inputs Required

Gather before writing. Ask if not provided:

- **Program type**: innovation challenge, hackathon, ongoing co-marketing program, or other multi-phase initiative
- **Partners involved**: which organizations, their roles, and what each is contributing (MDF, judges, hardware, participants, co-marketing)
- **Participant pool**: who builds or competes (internal partner developers, external community, etc.)
- **Hardware commitment**: how many units, who receives them, what happens to them after
- **Primary objective**: what HP wants (brand positioning, developer credibility, content creation, pipeline)
- **Target timeline**: development window, submission date, live event date
- **Judging model**: who judges, how (async vs. live), what criteria
- **Prize structure**: what participants win, what requires partner validation before including
- **Known constraints**: budget, legal/IP requirements, partner bandwidth, internal approvals needed

---

## Content Standards

- **Executive summary first**: leadership needs to understand the program in 3-4 sentences before reading the detail.
- **Tiered objectives**: primary, secondary, tertiary — with success indicators for each. Not everything is equally important.
- **Partner-specific value**: every partner gets their own section articulating what *they* get. If you cannot clearly state why each partner would say yes, the plan is not ready.
- **Concrete over vague**: "3 teams of 3 developers, 9 ZGX Nano units, 1-month development window" beats "multiple developer teams over several weeks." Every number should be real or flagged as TBD with an owner.
- **Honest about open items**: flag unresolved items explicitly with a named owner. "TBD" as an owner is not acceptable.
- **Optional expansions in appendix**: meaningful optional additions (new partner, alternate prize structure) go in an appendix, not the main plan. Keeps the core plan actionable.
- **Draft status visible**: Status, Last Updated, and Owner at the top. These documents get forwarded — version clarity prevents confusion.

---

## Document Structure

### Header Block
```
[Program Name]
Project Plan Proposal
Status: Draft
Last Updated: [Date]
Owner: Curtis Burkhalter, Technical Product Marketing Manager, HP
```

### Executive Summary
3-4 sentences covering:
- What the program is
- Who the partners are and their roles
- The strategic purpose (what HP is trying to accomplish)
- The culminating event or output

Example pattern: "The HP ZGX Innovation Challenge is a go-to-market activity designed to strengthen HP's credibility as an AI development platform provider by leveraging partnerships with ARM and NVIDIA. The challenge features ARM developer teams competing to build innovative technical solutions on the HP ZGX Nano, judged by NVIDIA's AI research team, and culminates in a livestreamed presentation event co-hosted with NVIDIA."

### Strategic Objectives
Three tiers. Each tier needs success indicators — not just a goal statement.

**Primary**: Brand/perception objective — what shift in how the developer community sees HP does this create?
- Success indicators: qualitative sentiment shift, inbound developer inquiries citing the program, GitHub activity on HP ZGX repositories, sales teams referencing it as credibility proof

**Secondary**: Partner relationship objective — what does successful execution do for the HP/ARM/NVIDIA relationship?
- Success indicators: partner willingness to pursue future joint activities, partners referencing this as a successful co-marketing example

**Tertiary**: Content objective — what durable assets does this produce?
- Success indicators: number of case studies published, webinar completed, archive available and promoted, content engagement metrics

### Challenge / Program Scope
- What participants can build or address
- Any thematic focus (regulated industries, healthcare, Federal) — frame as "particular interest in" not "restricted to"
- What's explicitly out of scope (if anything)

### Program Structure

#### Overview Table
| Element | Detail |
|---------|--------|
| Program Name | [Name] |
| Narrative Lead | HP (with [partner] co-marketing) |
| Participant Pool | [Who participates] |
| Team Composition | [X teams of X developers] |
| Hardware Provided | [X units — X per participant] |
| Selection Criteria | [Who selects; HP's requirements] |

#### Timeline Table
| Phase | Duration | Description |
|-------|----------|-------------|
| Development | [X weeks/months] | [What participants do] |
| Submission | [End of phase / specific date] | [What gets submitted: code repo + demo video format and length] |
| Judging Review | [X days] | [Who reviews, async vs. live, what they evaluate] |
| Live Event | TBD | [Format: livestreamed panel, co-hosts] |

**Always include the dedicated vs. part-time question** when the program involves partner developers. This is the single variable that most affects scope and timeline expectations:
- If dedicated time: window may be compressible (2-3 weeks); solutions can be more ambitious
- If part-time alongside regular work: full window is appropriate; scope solutions accordingly

### Judging
- Judge composition: roles, organizations, number of primary + backup judges
- Evaluation materials: what judges receive (code repo access, demo video, maximum length)
- Review period: async timeframe before live event

**Judging Criteria Table** — label explicitly as a starting framework, open to judge input:

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Technical sophistication | 30% | Depth and complexity of implementation |
| Novel use of Nano capabilities | 30% | What does this demonstrate that other hardware can't? Leverage of NVIDIA reference design. |
| Reproducibility / applicability | 25% | Can other developers learn from and build on this? |
| Documentation quality | 15% | Clear explanation of approach, methodology, and results |

### Prize Structure
Format as a table. Flag any items requiring validation before including — signed units require explicit Jensen / NVIDIA confirmation.

| Place | Keep Hardware | [Partner Prize] | Case Study | Webinar Feature |
|-------|---------------|-----------------|------------|-----------------| 
| 1st | Yes (X units) | [Prize / TBD] | Yes | Yes |
| 2nd | Yes (X units) | No | Yes | No |
| 3rd | Yes (X units) | No | Yes | No |

Include:
- Total hardware commitment
- Total signed/special units required (if applicable)
- Line for each item marked "pending validation" with owner

### Hardware and Logistics
- **Delivery method**: centralized (ship to partner office — simplifies logistics, allows partner to coordinate setup) vs. distributed (individual addresses — for remote/distributed teams). Include the trade-off explicitly.
- **Timing**: units must arrive minimum 1 week before development window opens. Buffer for unboxing, setup, driver installation, troubleshooting.
- **Support during program**: designate HP technical contact; define escalation path (Developer → Partner coordinator → HP support)
- **Spare unit**: recommend 1 spare for programs with 9+ units
- **Post-program**: all participants keep units per prize structure; recommend lightweight 6-month follow-up to capture how hardware is being used (potential additional content)

### Partner Responsibilities
One section per partner. Be specific — vague responsibilities create friction during execution. Note which internal functions within the partner organization are involved.

**HP**
- Overall program ownership
- Hardware provision
- Livestream production and hosting
- Case study writing assistance
- Webinar production for winning team
- Co-marketing coordination

**[Partner — e.g., ARM]**
- [Specific commitments: team selection, internal coordination, co-marketing]
- Internal functions: Developer Relations, Engineering, Marketing

**[Partner — e.g., NVIDIA]**
- [Specific commitments: MDF funding, judges, co-hosting, co-marketing, signed units if applicable]
- Credit for reference design in all challenge framing

### Content Outputs
| Output | Co-marketed by | Production Owner | Participant Time Required |
|--------|---------------|-----------------|--------------------------|
| Case study (per team) | HP + ARM + NVIDIA | HP (writing assist) | ~1 hr interview per team |
| Livestreamed event | HP + NVIDIA | HP | Live participation |
| Winner webinar | HP | HP | Prep + ~45 min |
| Livestream archive | HP + NVIDIA | HP | None |

### Content Rights and IP
- **Ownership**: participants/developers own their work
- **Open-source**: developers may open-source immediately after results announced — no HP approval required
- **HP marketing rights**: HP retains perpetual, royalty-free rights to use solutions in marketing materials (case studies, webinars, social, website, sales collateral)

### Open Items Tracker
Every item must have a named owner. "TBD" as an owner is not acceptable — assign to a role at minimum.

| Item | Owner | Status |
|------|-------|--------|
| [Specific open item] | [Name / Partner] | Pending / In Progress / Complete |

### Risk Register
Include only risks that are real and actionable. Standard risks worth evaluating for every partner program:

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Key judge unavailable last-minute | Low | High | Identify 1 backup judge early; confirm alternates before announcing |
| Prize item not feasible (e.g., signed units) | Medium | Medium | Validate early; prepare alternate 1st-place differentiator |
| Participant team quality inconsistent | Low | Medium | "Deep AI expertise" as a hard requirement in selection, not a preference |
| Solutions not compelling enough for content | Low | High | Clear judging criteria upfront; challenge scoping encourages innovation |
| Hardware failure during program | Low | Medium | HP support contact designated; 1 spare unit available |
| Low external visibility (internal participant pool) | Medium | Medium | Strong co-marketing plan; case studies extend reach beyond event |
| Developers lack dedicated time | Medium | Medium | Clarify upfront; adjust timeline or scope expectations accordingly |

### Open Questions Per Partner
End the main document body with a dedicated section per partner. Questions must be:
- Genuinely unresolved — not rhetorical
- Specific enough to get a useful answer in a single reply
- Framed collaboratively, not interrogatively

Example patterns from prior work:
- "The proposed challenge includes a 1-month development window. Would participating developers have dedicated time, or would it be alongside regular responsibilities? That helps calibrate solution scope expectations."
- "Who on your team would coordinate developer selection and internal communication during the program?"
- "Are there specific capabilities of the ZGX Nano you'd like the judging criteria to emphasize?"

---

## Optional Expansion Appendix Pattern

When there is a meaningful optional expansion (additional partner, alternate prize structure, extended scope), put it in an appendix — not the main plan body. Label clearly as optional and status it separately.

Structure:
- **Status**: Optional — requires [specific validation step] before pursuing
- **Dependency**: what needs to exist before this is viable (e.g., existing relationship, partner introduction via NVIDIA)
- **Rationale**: why this expansion adds value to the base program
- **Proposed changes**: what specifically changes — judging panel, requirements, prize structure
- **Value proposition to the new partner**: why they would say yes; what they get (content, co-marketing, platform traffic, low lift)
- **Open questions if pursuing**: format as a table with Notes column

---

## HP ZGX Positioning Guardrails

- ZGX Nano is a **developer machine** — never an inference box. All challenge framing should center on what developers can *build*, not what the hardware can deploy.
- **Regulated industry seeding**: "particular interest in applications relevant to healthcare, public sector, or regulated environments" — permissive, not prescriptive. Plants the seed without constraining participation.
- **NVIDIA reference design credit**: include in all challenge framing and event descriptions.
- **"Write once, run anywhere"**: position ZGX Nano as the starting point of a pipeline that extends to DGX and cloud GB200.
- ARM's contribution should be credited explicitly where relevant — this matters to the ARM partner relationship.

---

## Quality Checklist

- [ ] Status, last updated date, and owner at the top
- [ ] Executive summary covers program, partners, purpose, and culminating event in 3-4 sentences
- [ ] Three-tier objectives with success indicators for each tier
- [ ] Every partner has an explicit value prop — not just HP's perspective
- [ ] Timeline table includes the dedicated vs. part-time open question where applicable
- [ ] Judging criteria labeled as starting framework open to judge input — not presented as final
- [ ] Prize items requiring validation flagged as pending with named owner
- [ ] Hardware logistics include: quantity, delivery method, timing, support model, spare unit, post-program disposition
- [ ] Partner responsibilities are specific — not vague ("co-marketing support") but concrete ("co-marketing of challenge announcement and case studies")
- [ ] Content rights section included
- [ ] All open items have a named owner (not "TBD")
- [ ] Risk register contains only real, actionable risks with specific mitigations
- [ ] Open questions at the end — genuinely unresolved, specific, framed collaboratively
- [ ] Optional expansions in appendix, not main plan body
