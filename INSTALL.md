# Installing Ask Neil Patel

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working

## Installation

```bash
claude install-plugin github:cdeistopened/neil-patel-wiki
```

Or add the plugin directory manually:

```bash
# From your project directory
claude plugin add /path/to/neil-patel-wiki/plugin
```

## First Question to Try

```
How do I show up in ChatGPT?
```

This routes to the AI Search Optimizer — Neil Patel's most forward-looking framework — and audits your brand's visibility across AI search engines using the 5-factor AI trust scoring system.

## Other Good Starting Questions

- "Where should I be besides Google?"
- "My open rates are dropping"
- "How do I rank on Perplexity?"
- "How do I market on Reddit without getting roasted?"

## Recommended Path

1. `search-everywhere-auditor` — Understand where your audience searches
2. `ai-search-optimizer` — Audit your AI search presence
3. `email-health-auditor` — Fix your email before it breaks
4. `perplexity-content-blueprint` — Create content AI engines cite
5. `reddit-marketing-playbook` — Build authentic Reddit presence

## What You Need

- A website or brand to audit (for most skills)
- Access to Google Search Console, Ubersuggest, or similar SEO tools (recommended but not required)
- Your email marketing platform dashboard (for `email-health-auditor`)

## Troubleshooting

- **Skills not showing:** Make sure the plugin path is correct and Claude Code has been restarted
- **Transcripts not found:** The plugin references chunked data in `../data/chunks/` — ensure the full wiki directory is present
- **Generic answers:** Try invoking a specific skill directly: `/ask-neil-patel:ai-search-optimizer`

## Learn More

Visit [creativeintel.agency](https://creativeintel.agency) for more Ask [Creator] plugins.
