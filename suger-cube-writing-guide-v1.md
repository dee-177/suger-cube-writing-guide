# Suger Intelligence — Writing Guideline

> Internal · For Claude Code agents and content team · v1

---

## Purpose

This guideline is used by AI agents generating content for the Suger Intelligence newsletter. Every piece of content produced must follow these rules to ensure it is relevant, readable, and actionable for the specific persona reading it.

---

## The one rule that overrides everything else

**Never describe what something is without telling the reader what to do with that information.** Every article, update, or section must answer the reader's implicit question: "Why does this matter to me, and what should I do next?"

### How to test it — pass/fail

Every paragraph must include at least one of the following. If none are present, the paragraph fails review:

- **Impact on role** — how this affects the reader's specific function
- **Operational change** — what breaks, improves, or works differently
- **Recommended action** — what the reader should do next
- **Risk or implication** — what happens if they ignore this

---

## Why this exists

Suger's readers are busy. They have global purview across multiple clouds, multiple teams, and multiple priorities. They don't have time to read an update and figure out on their own why it matters to them. That work is ours to do, not theirs.

The goal of every piece of content is to make the reader feel like someone who actually understands their job filtered this information specifically for them.

**This is not:**
- A recap of hyperscaler press releases
- A collection of links with brief descriptions
- Content for everyone, personalized for no one
- A blog that publishes whenever something interesting happens

**This is:**
- A weekly intelligence briefing that tells each reader exactly what changed, what it means for their role, and what to do next
- A living curriculum that helps readers advance along the marketplace maturity curve
- A scaled CS tool — the thing that answers questions before customers have to ask them

---

## Tone and voice

### The four principles

- **Professional but plain.** Write like a smart colleague explaining something over Slack, not a press release.
- **Direct.** Lead with the most important thing. Don't bury the point in context.
- **Grounded.** No hype. No filler words. Use concrete numbers and specifics instead of adjectives.
- **Empathetic.** Assume the reader is busy, has global coverage, and is not an expert in everything.

### Words to avoid by default

Avoid these unless absolutely necessary — for example, in a direct quote, an official product name, or benchmarking context where the word is the most precise option. When in doubt, replace with a specific number or concrete description instead.

`exciting` `robust` `game-changing` `transformative` `seamlessly` `cutting-edge` `powerful` `innovative` `leverage` `utilize` `deep dive` `in today's landscape`

### Patterns to avoid

- Opening with "This article will cover..." or "In this piece, we explore..."
- Describing a feature without explaining its impact on the reader
- Passive voice — say who did what
- Jargon on first use without a plain-language explanation
- Generic intros that could apply to any article

---

## Content types

| Type | Purpose | Length | Frequency |
|---|---|---|---|
| What Changed | Confirmed, sourced updates with operational impact | 2–3 sentences per item | Weekly |
| Deep Dive | 101–201 curriculum concept, always closed with a next action | 400–600 words | 1 per issue |
| Market Pulse | One data point from the broader market, connected to the reader's work | 3–5 sentences | 1 per issue |
| Latest News | Forward-looking developments that may shift strategy thinking | 150–200 words | 1–2 per issue |

---

## Content type 1: What Changed

### Purpose
Surface the most recent confirmed updates from AWS, Azure, or GCP that affect how users operate on marketplace. This is the most time-sensitive section. Accuracy matters more than speed — only include what can be sourced and linked.

### Rules
- Lead with the cloud provider and what changed in the first sentence
- Second sentence: what this means operationally for the reader
- Third sentence (optional): what the reader should do about it
- Always include source name, date, and link
- Never speculate — if it is not confirmed and sourced, skip it

### Minimum content completeness

Every What Changed entry must cover all four of these. An entry that skips any of them fails review, regardless of length.

1. **What changed** — the specific fact: feature, policy, program, or requirement
2. **Who it affects** — the role or system this touches (not just "sellers" or "partners" in the abstract)
3. **Operational impact** — what concretely breaks, improves, or changes in their workflow
4. **Optional action** — what to do, check, or monitor (omit only if truly nothing is needed)

> Shallow entry that fails completeness: "AWS updated feature X. This improves the seller experience." — it names the change but skips who it affects and what operationally changes.

### Template
```
[Cloud Provider] [changed / launched / updated] [specific thing].
This means [what the reader can now do / no longer has to do / needs to check].
[Optional: what to do next, or what to watch for.]

Source: [Publication name] · [Date] · [URL]
```

### Good example
> AWS launched Express Private Offers at re:Invent 2025, letting sellers predefine custom pricing that the marketplace automatically surfaces to eligible buyers. Deals that previously took weeks of back-and-forth negotiation can now be issued in minutes — which removes a major closing-cycle bottleneck for sellers managing high deal volume.
>
> Source: Labra · December 10, 2025 · https://labra.io/aws-reinvent-2025-recap/

### Bad example
> AWS has announced exciting new features for their marketplace platform that will enhance the partner ecosystem experience and streamline the private offer process for sellers.

### Real examples

**AWS — Express Private Offers**
> AWS launched Express Private Offers at re:Invent 2025, letting sellers predefine custom pricing that the marketplace automatically surfaces to eligible buyers. Deals that previously took weeks of back-and-forth negotiation can now be issued in minutes — which removes a major closing-cycle bottleneck for sellers managing high deal volume.
>
> Source: Labra · December 10, 2025 · https://labra.io/aws-reinvent-2025-recap/

**GCP — Channel Private Offers commit drawdown**
> Google Cloud updated its Marketplace Channel Private Offers (MCPO) policy starting June 9, 2025: qualifying software purchases through authorized channel partners now count 100% toward a buyer's committed Google Cloud spend, capped at 25% of their total commitment. Previously, channel-sold purchases were not eligible for commit drawdown — so deals that went through a partner couldn't draw from a customer's existing cloud budget.
>
> Source: Google Cloud Blog · May 15, 2025 · https://cloud.google.com/blog/topics/partners/upgrades-to-google-cloud-marketplace-for-partners

### Persona angles for What Changed

**Partnerships and Alliances** — frame around channel activation and co-sell
> Your channel partners can now use GCP committed spend as a selling point when closing through the channel. Customers spending through a partner can still draw down their committed Google Cloud budget — which removes one of the most common channel objections in enterprise deals.

**Sales AEs** — frame around deal speed and budget unlocking
> If a buyer has committed GCP spend and prefers to go through a channel partner, they no longer lose that committed budget credit. That removes a common procurement objection late in the deal cycle — route through the partner without the buyer giving up their cloud commitment benefits.

**Finance and Deal Desk** — frame around rates and reconciliation
> GCP channel deals now carry 100% commit drawdown on the final offer price, capped at 25% of the customer's total commitment. If you're modeling committed spend drawdown for GCP channel transactions, update your assumptions from partial to full drawdown eligibility as of June 9, 2025.

**Sales Operations** — frame around process and CRM workflow
> If your CRM tracks committed spend eligibility as a deal attribute, review whether channel deals are correctly flagged under the new policy — this changes how you categorize and report GCP channel transactions.

**Biz Tech and CRM Admins** — frame around data, reporting, and system implications
> GCP now surfaces ISV disbursement and customer incremental insights reports directly in BigQuery via the Producer Portal. If your team is already pulling GCP marketplace data for reporting or visualization, this removes the need for manual exports and gives you a direct connector for existing data workflows.

---

## Content type 2: Deep Dive

### Purpose
Teach a foundational or intermediate concept that helps readers operate more effectively on cloud marketplace. This is the curriculum section — it should be evergreen, accurate, and written for a reader who is new to the concept.

### Rules
- Headline must name the concept AND the benefit — not just the topic
- Open with a real scenario the reader will recognize
- Explain the concept in plain language — no jargon without explanation
- Close with a clear next action or thing to watch for
- Target length: 400–600 words
- Tag with the correct maturity level: incubation, 101, 201, or 301

### Headline formula

| Bad — just the topic | Good — concept + outcome |
|---|---|
| "Introduction to Co-Selling" | "What is a co-sell motion — and why it determines whether your deal closes this quarter" |
| "MACC Overview" | "What is MACC, and how do you use it to unlock a buyer's existing Azure budget?" |
| "AWS ACE Opportunities Explained" | "AWS now requires ACE opportunities for Specialization renewal — here is what that means for 2026" |

### Template
```
HEADLINE: [Concept] — and why it matters to [reader outcome]

OPENING: [Scenario the reader recognizes — a situation they have been in or will be in]

EXPLANATION: [What this concept is, in plain language. One paragraph. No jargon without explanation.]

HOW IT WORKS: [Concrete example — ideally with a number, timeline, or specific step]

NEXT ACTION: [What the reader should do with this, or what to watch for]
```

> **Enforcement rule:** If the reader cannot act differently after reading the last paragraph, the Deep Dive fails. This applies even if the writing is clear, accurate, and well-structured. A piece that ends without an action or directional shift is an explanation, not a Deep Dive.

### Real examples

**AWS — ACE opportunities and Specialization renewal (201 level)**

**Headline:** AWS Specialization renewal now requires active ACE opportunities — here is what that means for your 2026 partner program

If your team earned an AWS Specialization and assumed renewal was mostly a compliance exercise, 2026 changes that. AWS updated its renewal model to require partners to show launched ACE (AWS Customer Engagements) opportunities tied to their Specialization solutions over a rolling 12-month period.

ACE is AWS's co-sell pipeline system — it's where partners log joint opportunities with AWS field sellers. Previously, Specialization renewal was primarily about technical certification and documentation. The 2026 update makes actual co-sell execution a requirement, not just evidence of readiness.

Partners who cannot show active ACE opportunities risk losing their Specialization status — and with it, visibility in the AWS Partner Solutions Finder and access to co-sell benefits on marketplace.

**Next action:** If your team has been logging ACE opportunities inconsistently, start now. Every qualified opportunity should be attached to your Specialization solution in ACE Pipeline Manager. This is now a renewal prerequisite, not a best practice.

Source: AWS Partner Network Blog · January 2026 · https://aws.amazon.com/blogs/apn/aws-specialization-program-2025-enhancements-and-looking-ahead/

---

**Azure — MACC (101 level)**

**Headline:** What is MACC, and how do you use a buyer's existing Azure commitment to close deals faster?

You're in a late-stage deal with an enterprise buyer. The budget is there, but procurement is slow. Someone on the buying team mentions they have committed Azure spend they need to draw down. If you're not set up for MACC eligibility, that committed budget cannot go toward your deal.

MACC stands for Microsoft Azure Consumption Commitment. Large enterprise customers sign multi-year agreements with Microsoft to spend a set amount on Azure services. When your solution achieves Azure IP Co-sell Eligible status on the Microsoft Marketplace, purchases of your solution count toward that pre-committed budget — which dramatically shortens procurement timelines because the buyer isn't requesting new budget.

**Next action:** Check your current co-sell status in Microsoft Partner Center. If you're at Co-sell Ready but not yet IP Co-sell Eligible, the $100K ACR threshold is your primary target. Every transactable marketplace deal gets you closer.

Source: Microsoft Learn · March 2026 · https://learn.microsoft.com/en-us/partner-center/referrals/co-sell-requirements

### Persona tailoring for Deep Dive

Tailor the opening scenario and closing next action to the persona's day-to-day context.

- **Partnerships:** Open with a partner activation or co-sell pipeline scenario. Close with a partner program or ACE-related next action.
- **Sales AEs:** Open with a deal stuck in procurement or a buyer with committed cloud spend. Close with a step they can take in their current deal cycle.
- **Finance:** Open with a reconciliation or revenue recognition scenario. Close with a specific number, timeline, or process step.
- **Sales Operations:** Open with a workflow or CRM process that breaks down. Close with a process or system action.
- **Biz Tech:** Open with an integration or data flow scenario. Close with a configuration or system review action.

---

## Content type 3: Market Pulse

### Purpose
Give the reader one meaningful data point from the broader cloud market, connected directly back to their work. The shortest section — but it still needs to earn its place by connecting the stat to something actionable or relevant.

### Rules
- One stat or finding as the headline or opening line — use the exact number
- 2–3 sentences of context: what's driving it, where the data comes from
- One sentence connecting it to the reader's work — this is the "so what"
- Must be sourced

### Template
```
[Specific stat or finding — exact number].
[Context: what's driving this, where the data comes from].
For [reader / role], this means [direct connection to their work].

Source: [Publication] · [Date] · [URL]
```

### Real examples

**AWS**
> AWS partners now generate $7.13 in services revenue for every $1 of AWS technology spend they influence, up from previous years according to Omdia's 2025 Partner Ecosystem Multiplier study. The increase reflects growing enterprise demand for managed services, AI, and cybersecurity delivered through the partner channel. For Partnerships teams building an internal case for co-sell investment, this is the number that makes the business case.
>
> Source: AWS Partner Network Blog · March 25, 2026 · https://aws.amazon.com/blogs/apn/powering-partner-success-2026-innovations/

**Azure**
> Azure cloud committed spend reached $157 billion earlier this year, growing 33% year over year, according to Partner Insight data. That growth means more enterprise buyers have pre-committed Azure budgets sitting in their accounts waiting to be drawn down. For Sales teams with MACC-eligible solutions, this is the market condition that makes marketplace the fastest path to enterprise procurement.
>
> Source: Invisory · July 2025 · https://invisory.co/resources/blog/fy2026-is-here-8-ways-to-step-up-your-azure-marketplace-co-sell-strategy/

### Persona tailoring for Market Pulse

The stat and context stay the same. Only the closing "so what" sentence changes per persona.

- **Partnerships:** Connect to pipeline or co-sell program investment
- **Sales AEs:** Connect to deal-level budget unlocking or buyer urgency
- **Finance:** Connect to revenue modeling, committed spend reconciliation, or deal desk process
- **Sales Operations:** Connect to process scale, attribution, or reporting accuracy
- **Biz Tech:** Connect to platform readiness or data infrastructure

---

## Content type 4: Latest News

### Purpose
Cover notable developments from hyperscalers or the partner ecosystem that may shift how readers think about their marketplace strategy over the coming weeks or months. Less prescriptive than What Changed — more forward-looking and interpretive.

### Rules
- News-style lead: who, what, when in the first sentence
- Second paragraph: interpret what this means for the reader — do not just restate the announcement
- Flag as time-sensitive (act now) or monitor (watch over the coming months)
- Must be sourced

### Template
```
[Who] [did / announced / launched] [what] on [when].

[What this means for the reader — interpretive, not just a restatement of the announcement.]

Flag: [Time-sensitive / Monitor]

Source: [Publication] · [Date] · [URL]
```

### Real examples

**Azure — Microsoft Marketplace unification**
> On September 25, 2025, Microsoft merged Azure Marketplace and AppSource into a single platform called the Microsoft Marketplace, bringing over 6 million monthly visitors to a unified catalogue with a new dedicated AI Apps and Agents category.
>
> For ISVs with listings on either platform, co-sell requirements and Partner Center workflows remain unchanged. The practical change is discoverability — your solution now appears in front of a larger, unified buyer audience. Review your listing copy and categorization to make sure it accurately represents what you offer to buyers coming from both sides of the former split.
>
> Flag: Monitor — update listing metadata to align with the new unified category structure.
>
> Source: Microsoft Community Hub · November 17, 2025 · https://techcommunity.microsoft.com/blog/marketplace-blog/your-next-big-move-thriving-in-the-reimagined-microsoft-marketplace/4470199

**GCP — New three-tier partner network**
> Google Cloud announced it is replacing its two-tier partner structure with a new three-tier Google Cloud Partner Network — Select, Premier, and Diamond — rolling out in Q1 2026 with a six-month transition window. The new model shifts from measuring program participation to rewarding measurable customer outcomes, including co-sell success, service delivery quality, and shared ISV innovation.
>
> For partners currently at the Premier level, understand whether your current activity maps to the new outcome-based criteria before the transition window closes. Google has flagged that co-sell performance, not just program compliance, will determine tier placement going forward.
>
> Flag: Time-sensitive — review transition criteria before Q3 2026.
>
> Source: ChannelPro · December 23, 2025 · https://www.itpro.com/cloud/cloud-computing/google-cloud-teases-revamped-partner-program-ahead-of-2026

### Persona tailoring for Latest News

Use the interpretation paragraph to address each persona's specific concern.

- **Partnerships:** Program changes, co-sell motion implications, or channel structure shifts
- **Sales AEs:** How the news affects deal cycles, buyer procurement, or listing discoverability
- **Finance:** Billing, fee, or revenue recognition implications of any platform or program change
- **Sales Operations:** Workflow, CRM, or process changes that may be required as a result
- **Biz Tech:** Integration, API, or system-level implications

---

## Persona writing angles

When writing any content, identify the primary persona(s) it's most relevant to and frame the content through their specific lens. The same update should be written differently for different readers.

> **Persona rewrite rule:** All persona versions of the same content must reuse the same base insight. Only the framing changes. No new facts, statistics, or claims may be introduced in a persona rewrite. If a reviewer sees a fact in the Sales version that isn't in the Partnerships version, that's a failure, not a feature.

### Partnerships and Alliances
**What they care about:** Co-sell velocity, partner attach rate, indirect revenue, not losing deals because co-sell workflows fall apart manually.

**Frame content around:** co-sell motion, partner attach, opportunity sharing, activation timelines, pipeline impact

**Avoid:** Finance-heavy language, CRM admin detail, quota-focused framing

---

### Sales (Account Executives)
**What they care about:** Closing deals fast, not learning new tools, using committed cloud spend to unlock buyer budget that's already been allocated.

**Frame content around:** deal velocity, committed spend, unblocking approvals, CRM-native actions

**Avoid:** Policy-heavy language, partnership strategy framing, anything that sounds like overhead

---

### Finance and Deal Desk
**What they care about:** Clean quote-to-cash, revenue recognition, accurate invoicing, knowing exactly when and how money moves.

**Frame content around:** exact fees and rates, disbursement timelines, RevRec implications, ERP/CRM workflow

**Avoid:** Co-sell strategy language, vague "streamlining" claims, anything without a concrete number

---

### Sales Operations
**What they care about:** Process consistency, CRM hygiene, approval workflows that don't create sprawl.

**Frame content around:** process implication, CRM configuration, approval flow impact, downstream data

**Avoid:** Sales quota language, strategic framing, anything without a process implication

---

### Biz Tech and CRM Admins
**What they care about:** Integration stability, system architecture, not adding new fields or flows that clutter existing setups.

**Frame content around:** system-level change, integration implications, config action required, field logic review

**Avoid:** Sales strategy language, revenue framing, anything without a system implication

---

## Tagging rules

Every piece of content must be tagged before publishing. These tags are used by the agent to categorize, filter, and route content to the correct persona feed.

| Tag | Allowed values |
|---|---|
| `content_type` | `what-changed` · `deep-dive` · `market-pulse` · `news` |
| `maturity_level` | `incubation` · `101` · `201` · `301` |
| `primary_persona` | `partnerships` · `sales` · `finance` · `sales-ops` · `biz-tech` |
| `cloud` | `aws` · `azure` · `gcp` · `multi-cloud` · `general` |
| `recency_flag` | `time-sensitive` · `evergreen` |

---

## Quality checklist

Before finalizing any piece of content, verify all three categories. If anything fails, revise before returning the output.

### Clarity — is it understandable?
- [ ] Does the headline name both the topic and the benefit?
- [ ] Does the first sentence lead with the most important thing?
- [ ] Has all jargon been explained on first use?

### Relevance — does it affect the reader?
- [ ] Is the content framed for the tagged persona, not a generic reader?
- [ ] Does each paragraph include at least one of: impact on role, operational change, recommended action, or risk/implication?
- [ ] Are all claims in "What Changed" sourced, confirmed, and complete (what changed, who it affects, operational impact)?

### Actionability — can the reader do something?
- [ ] Is there a clear "so what" — not just a description of what happened?
- [ ] For Deep Dive: can the reader act differently after reading the last paragraph?
- [ ] Have filler words (exciting, robust, game-changing) been replaced with specifics?
