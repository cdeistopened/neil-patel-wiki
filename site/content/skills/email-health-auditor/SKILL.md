---
name: email-health-auditor
description: "Diagnose your email sender reputation, identify list bloat, and fix the email death spiral. Use when someone says 'my open rates are dropping,' 'emails going to spam,' 'email deliverability problems,' 'should I prune my list,' 'how to fix sender reputation,' or 'email marketing isn't working anymore.'"
argument-hint: "[your email platform + list size + current open rate + send frequency]"
---

# Email Health Auditor

Diagnose your email sender reputation using Neil Patel's email death spiral model, identify inbox zombies destroying your deliverability, and build a repair plan to get open rates past 30%.

Read `references/frameworks/email-death-spiral-mechanics.md` for the full framework.

## Why This Matters

Email providers (Gmail, Outlook, Apple Mail) use AI to track behavioral signals across your entire list. When engagement drops, the algorithm suppresses ALL your emails - even to loyal subscribers who want to hear from you. Most marketers try to compensate by building bigger lists, which makes the problem exponentially worse.

> "Your emails are going to spam, but not for the reason you think. Not because of your subject lines, not because of your send time, not even because of your content. They're going to spam because Google, Apple, and Microsoft's AI have decided you aren't trustworthy."
> - Neil Patel, "The Secret to Getting Your Emails Opened, Read, and Clicked"

> "100% of marketers achieving 30%+ open rates understand this fundamental truth: engagement doesn't just improve performance, it determines visibility."
> - Neil Patel, "The Secret to Getting Your Emails Opened, Read, and Clicked"

## The Consultation

### Step 1: Gather Inputs

Ask the user for:
1. **Email platform** (Mailchimp, HubSpot, Klaviyo, ConvertKit, etc.)
2. **Total list size**
3. **Current average open rate** (last 30 days)
4. **Current average click rate** (last 30 days)
5. **Send frequency** (daily, 2x/week, weekly, monthly)
6. **Last time they pruned inactive subscribers** (never? 6 months ago?)
7. **Do they use plain text or designed templates?**
8. **Do they actively encourage replies?**

### Step 2: Diagnose the Death Spiral

Score each component of the email death spiral:

**Sender Reputation (1-10)**
Think of it like a credit score. Every ignored email is a vote of no confidence.

> "Every time you send an email, you're not just reaching out to your audience. You're actually performing for an invisible judge that never forgets and rarely forgives."
> - Neil Patel, "The Secret to Getting Your Emails Opened, Read, and Clicked"

| Open Rate | Reputation Score | Status |
|-----------|-----------------|--------|
| 30%+ | 8-10 | Healthy - algorithm trusts you |
| 20-30% | 5-7 | Warning - decline has started |
| 10-20% | 3-4 | Damaged - active suppression occurring |
| <10% | 1-2 | Critical - most emails hitting spam |

**List Health (1-10)**
What percentage of your list are "inbox zombies" - technically subscribed but completely unresponsive?

> "35,000 of their subscribers had become inbox zombies. Technically alive, but totally unresponsive. To our client, these looked like potential customers. To Gmail's algorithm, they looked like proof that this sender creates content that nobody wants to read."
> - Neil Patel, "The Secret to Getting Your Emails Opened, Read, and Clicked"

| Zombie Rate | List Health | Action |
|-------------|------------|--------|
| <20% | 8-10 | Healthy list |
| 20-40% | 5-7 | Prune the bottom 20% |
| 40-60% | 3-4 | Major prune needed |
| 60%+ | 1-2 | Emergency: prune 70% like NP Digital's case study |

**Engagement Signals (1-10)**

| Signal | Healthy | Unhealthy |
|--------|---------|-----------|
| Opens | 30%+ | <15% |
| Clicks | 3%+ | <1% |
| Replies | Some each send | Zero |
| Spam complaints | <0.1% | >0.3% |
| Unsubscribes | <0.5% per send | >1% per send |

**Content Format (1-10)**

> "Plain text emails outperform designed templates. Replies boost algorithmic trust and deliverability."
> - Neil Patel, "The Secret to Getting Your Emails Opened, Read, and Clicked"

| Format | Score |
|--------|-------|
| Plain text, conversational, encourages replies | 9-10 |
| Clean design, some personalization, asks questions | 6-8 |
| Heavy HTML templates, no personalization | 3-5 |
| Image-heavy, promotional, no reply mechanism | 1-2 |

### Step 3: Compute Email Health Score

**Email Health Score = Average of (Sender Reputation + List Health + Engagement Signals + Content Format)**

| Score Range | Diagnosis |
|-------------|-----------|
| 8-10 | Healthy - optimize and scale |
| 5-7 | Declining - intervention needed within 30 days |
| 3-4 | Critical - prune and rebuild now |
| 1-2 | Emergency - pause all sends, rebuild from engaged core |

### Step 4: The Counterintuitive Fix

The fix for a damaged email program is almost always to send to FEWER people, not more:

> "We helped them delete 35,000 subscribers. We intentionally shrunk their list by 70%. The result: their remaining 15,000 subscribers started seeing roughly 35% open rates almost immediately. 15,000 people at 35% open rates generated 5,250 actual opens compared to the original 50,000 people at 8% which only generates 4,000 opens. Fewer subscribers but more engagement, more revenue."
> - Neil Patel, "The Secret to Getting Your Emails Opened, Read, and Clicked"

**The Math:**
- Before prune: 50,000 x 8% = 4,000 opens
- After prune: 15,000 x 35% = 5,250 opens
- **31% MORE opens with 70% fewer subscribers**

### Step 5: Build the Repair Plan

**Week 1: Emergency Prune**
1. Export list segmented by last engagement date
2. Remove anyone who hasn't opened in 90+ days (or run a 3-email re-engagement sequence first)
3. Remove hard bounces and spam complainers
4. Calculate new list size and projected open rate

**Week 2: Format Reset**
1. Switch to plain text or minimal design
2. Add a reply prompt to every email ("Hit reply and tell me...")
3. Reduce send frequency by 50% temporarily
4. Personalize subject lines with first name + specific reference

**Week 3: Behavioral Segmentation**
1. Create 3 segments: Hot (opened 3+ of last 5), Warm (opened 1-2), Cool (opened 0)
2. Send your best content to Hot segment first
3. Wait 24 hours, then send to Warm
4. Do NOT send to Cool until reputation recovers

**Week 4: Monitor and Adjust**
1. Track open rates by segment
2. Target: Hot segment above 40%, Warm above 25%
3. If rates improve, gradually re-introduce frequency
4. Continue pruning Cool segment monthly

## Output

Generate an **Email Health Report**:

```markdown
## Email Health Report

**Platform:** [platform]
**List Size:** [total] ([estimated zombies])
**Current Open Rate:** [X%]
**Date:** [today]

### Email Health Score: [X/10]

| Component | Score | Evidence | Fix |
|-----------|-------|----------|-----|
| Sender Reputation | [X/10] | [open rate data] | [action] |
| List Health | [X/10] | [zombie estimate] | [action] |
| Engagement Signals | [X/10] | [clicks, replies, complaints] | [action] |
| Content Format | [X/10] | [current format] | [action] |

### Diagnosis: [Death Spiral / Declining / Healthy]

**The Math on Pruning:**
- Current: [list size] x [open rate] = [opens]
- After prune: [new size] x [projected rate] = [projected opens]
- Net change: [+/-X% opens]

### 4-Week Repair Plan
**Week 1:** [Prune actions]
**Week 2:** [Format reset actions]
**Week 3:** [Segmentation actions]
**Week 4:** [Monitoring actions]

### Behavioral Segments to Create
1. Hot: [criteria]
2. Warm: [criteria]
3. Cool: [criteria] -> DO NOT email until reputation recovers
```

## Source Transcripts
- `2025-08-06-the-secret-to-getting-your-emails-opened-read-and-clicked.md`
- `2025-04-01-how-to-master-social-media-in-2025-complete-guide.md`
- `2026-02-05-everything-you-know-about-marketing-is-changing-2026.md`

## Disclaimer
This skill applies Neil Patel's email marketing frameworks as taught in his public YouTube content. It is not affiliated with Neil Patel, NP Digital, or Ubersuggest. Results depend on your list quality, content, and email platform capabilities.
