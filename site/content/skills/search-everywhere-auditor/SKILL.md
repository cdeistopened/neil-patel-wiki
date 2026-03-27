---
name: search-everywhere-auditor
description: "Audit your brand's presence across all discovery platforms and prioritize where to invest using Neil Patel's RICE framework. Use when someone says 'where should I be besides Google,' 'multi-platform SEO,' 'search everywhere optimization,' 'which platforms should I focus on,' 'social SEO,' or 'I'm only on Google and that's not enough.'"
argument-hint: "[your brand/product + target audience + current platforms]"
---

# Search Everywhere Auditor

Map your brand's presence across every platform where customers make discovery and purchase decisions, then prioritize investment using Neil Patel's RICE framework and micro-decision constellation model.

Read `references/frameworks/search-everywhere-rice-framework.md` for the full framework.

## Why This Matters

Google handles only 18% of the 45 billion daily searches worldwide. Your customers make dozens of micro-decisions across multiple platforms before buying. If you're only optimizing for Google, you're playing on 18% of the field.

> "45 billion daily searches globally. Google only handles 18%. Search Everywhere Optimization replaces the Google-only mindset."
> - Neil Patel, "The Secret SEO Opportunity That's Bigger Than Google"

> "Google captures only 27% of searches. Users make micro-decisions across multiple platforms before buying."
> - Neil Patel, "The New Rules of SEO 2026"

## The Consultation

### Step 1: Gather Inputs

Ask the user for:
1. **Brand/product name** and **website URL**
2. **Target audience** (B2B or B2C, demographics, industry)
3. **Current platforms** where they're actively publishing/advertising
4. **Monthly budget** for content and marketing (rough range)
5. **Top 3 purchase-decision queries** their customers search (e.g., "best CRM for small business")

### Step 2: Platform Inventory

Score the brand's presence (0-10) across each platform in the micro-decision constellation:

**Discovery Platforms (where customers first encounter you):**

| Platform | Monthly Searches | Your Presence (0-10) | Notes |
|----------|-----------------|---------------------|-------|
| Google Search | 5T/year | | Traditional SEO |
| YouTube | 3B/day | | Video content |
| Instagram | 6.5B/day | | Visual/social discovery |
| TikTok | 2B+/day | | Short-form video |
| LinkedIn | 9B impressions/mo | | B2B (only 1% of users post) |
| Reddit | High-intent research | | Validation + AI training data |
| Pinterest | Visual search | | Product discovery |
| Amazon | Product search | | E-commerce |

**AI Search Platforms (where customers get recommendations):**

| Platform | Your Visibility (0-10) | Notes |
|----------|----------------------|-------|
| ChatGPT | | 85-95% of AI referral traffic |
| Google AI Overviews | | Appears for informational/commercial queries |
| Perplexity | | High-intent research users |
| Gemini | | Integrated with Google ecosystem |

**Validation Platforms (where customers confirm decisions):**

| Platform | Your Presence (0-10) | Notes |
|----------|---------------------|-------|
| G2/Capterra | | B2B software reviews |
| Trustpilot/Yelp | | Consumer reviews |
| Reddit threads | | Peer validation |
| Industry publications | | Expert endorsement |

> "Different platforms serve different roles: some for visibility (discovery), others for validation (trust-building)."
> - Neil Patel, "The New Rules of SEO 2026"

### Step 3: RICE Scoring

For each platform where the user has LOW presence (0-4), score using RICE:

**R - Reach:** How many of your target customers use this platform?
- 1-3: Niche audience, <10% of your market
- 4-6: Moderate audience, 10-30%
- 7-10: Large audience, 30%+ of your market

**I - Impact:** If you ranked well here, how much would it move revenue?
- 1-3: Awareness only, long conversion path
- 4-6: Moderate impact, some direct conversions
- 7-10: High-intent platform, direct purchase influence

**C - Confidence:** How confident are you in your ability to rank/succeed here?
- 1-3: No existing content, no team expertise
- 4-6: Some content, learning the platform
- 7-10: Existing assets to repurpose, team knows the platform

**E - Effort:** How much work to establish meaningful presence? (INVERTED - lower effort = higher score)
- 1-3: Major investment required (video team, ad budget, etc.)
- 4-6: Moderate effort, can repurpose existing content
- 7-10: Quick wins available, existing content fits

**RICE Score = (R x I x C) / E**

### Step 4: Build the Priority Matrix

Rank all platforms by RICE score. The top 3-4 are where the user should invest next.

**Platform Selection by Business Type:**

> "B2C prioritize Instagram/YouTube. B2B focus LinkedIn/YouTube. Match platform to demographic then optimize search behavior."
> - Neil Patel, "How to Master Social Media SEO in 2026"

| Business Type | Tier 1 (Must Have) | Tier 2 (High Value) | Tier 3 (Test) |
|---------------|-------------------|--------------------|----|
| B2B SaaS | LinkedIn, Google, YouTube | ChatGPT/Perplexity, G2 | Reddit, Industry pubs |
| B2C E-commerce | Instagram, Google, YouTube | TikTok, Pinterest, Amazon | ChatGPT, Reddit |
| B2B Services | LinkedIn, Google, YouTube | Reddit, Industry pubs | ChatGPT, Perplexity |
| Local Business | Google (Maps), Instagram, Yelp | YouTube, Facebook | TikTok, Reddit |

### Step 5: Content Repurposing Plan

One flagship piece per week, broken into platform-native content:

> "One flagship piece per week broken into 10 pieces. YouTube for depth, short-form for discovery, blog for SEO, email for retention."
> - Neil Patel, "Stop Building Your Personal Brand Like This"

For each priority platform, specify:
1. **Content format** (video, text, visual, short-form)
2. **Search optimization** (keywords woven into scripts, captions, on-screen text)
3. **Discovery mechanism** (how content gets found on that platform)
4. **Conversion path** (how traffic converts from that platform)

> "Use X to test ideas cheaply before investing in production for YouTube/blog. Quick feedback loop."
> - Neil Patel, "How to Master Social Media in 2025"

## Output

Generate a **Search Everywhere Audit**:

```markdown
## Search Everywhere Audit

**Brand:** [name]
**Business Type:** [B2B/B2C + industry]
**Date:** [today]

### Current Coverage Map
[Table of all platforms with presence scores]

### RICE Priority Ranking

| Rank | Platform | R | I | C | E | RICE Score | Action |
|------|----------|---|---|---|---|-----------|--------|
| 1 | [platform] | X | X | X | X | [score] | [specific next step] |
| 2 | ... | | | | | | |
| 3 | ... | | | | | | |

### Gap Analysis
- **Biggest gap:** [Platform with highest RICE but lowest presence]
- **Quick win:** [Platform where existing content can be repurposed fastest]
- **Strategic bet:** [Platform with highest long-term impact]

### Weekly Content Repurposing Plan
**Flagship piece:** [format] on [platform]
**Derivatives:**
1. [Platform] -> [format] -> [how to repurpose]
2. [Platform] -> [format] -> [how to repurpose]
3. [Platform] -> [format] -> [how to repurpose]

### 90-Day Roadmap
**Month 1:** Establish presence on [top RICE platform]
**Month 2:** Add [second platform], begin cross-pollination
**Month 3:** Optimize and measure; cut anything below threshold

-> Optimize for AI search specifically: `/ai-search-optimizer`
-> Build Reddit presence: `/reddit-marketing-playbook`
```

## Source Transcripts
- `2025-02-25-the-secret-seo-opportunity-that-s-bigger-than-google.md`
- `2025-07-23-the-new-rules-of-seo-2026.md`
- `2025-09-24-copy-this-seo-strategy-it-ll-blow-up-your-brand.md`
- `2025-12-10-the-8-trends-i-m-betting-my-entire-marketing-strategy-on-in-2026.md`
- `2025-12-30-how-to-master-social-media-seo-in-2026-complete-guide.md`
- `2026-01-21-stop-building-your-personal-brand-like-this.md`
- `2026-01-29-you-re-wasting-your-time-creating-social-media-content.md`

## Disclaimer
This skill applies Neil Patel's Search Everywhere Optimization framework as taught in his public YouTube content. It is not affiliated with Neil Patel, NP Digital, or Ubersuggest.
