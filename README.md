# Solo Founder

> Your AI business co-founder. ROI calculations, market analysis, go-to-market strategy, and pitch prep — all personalized to your startup.

A [Claude Code](https://claude.ai/claude-code) plugin that gives solo developers and small startup teams an always-available business strategist.

## What It Does

| Skill | What It Answers |
|-------|----------------|
| **ROI Calculator** | "Is this viable? What's my CAC? When do I break even? How long is my runway?" |
| **Market Intel** | "Which segment should I attack first? How big is my market? How do I compare to competitors?" |
| **GTM Playbook** | "How do I get known? What channels should I focus on? What should I post on LinkedIn?" |
| **Pitch Prep** | "I have a meeting tomorrow — prepare me with ROI numbers, objection handling, and a script." |

## Install

```bash
# Add the marketplace (one-time)
/plugin marketplace add asaferdman23/claude-plugins

# Install the plugin
/plugin install solo-founder@claude-plugins
```

### Manual Install (Fallback)

If the marketplace system isn't available:

```bash
git clone https://github.com/asaferdman23/solo-founder ~/.claude/skills/solo-founder
```

Skills auto-discover from the `skills/` subdirectories.

## Quick Start

```bash
# 1. Set up your startup profile (~3 min interview)
/cofounder-setup

# 2. Ask anything
/cofounder
```

## No Setup Required

The plugin works without setup — skills will ask for what they need as they go. But running `/cofounder-setup` makes everything faster and more personalized.

## Industry Templates

The plugin comes with built-in benchmarks for:
- **SaaS** — churn rates, CAC ranges, pricing models, PLG strategies
- **Marketplace** — take rates, liquidity metrics, chicken-and-egg dynamics
- **E-Commerce** — AOV, ROAS, return rates, DTC strategies
- **Agency** — utilization rates, project margins, referral patterns
- **Generic** — conservative defaults that work for any industry

Your industry is auto-detected from your setup profile. Benchmarks are used as defaults and overridden by your real data.

## Examples

**"What should I charge?"**
```
/cofounder
> What should my pricing be for mid-market customers?
```
Routes to Market Intel — analyzes your segment, competitors, and willingness to pay — recommends pricing with reasoning.

**"Am I going to run out of money?"**
```
/cofounder
> I have 50K in the bank, burning 3K/month, no revenue yet
```
Routes to ROI Calculator — calculates runway, break-even scenarios, fundraising readiness.

**"I have a demo tomorrow"**
```
/cofounder
> I'm meeting the VP of Ops at Acme Corp tomorrow, 500 employees, they use spreadsheets now
```
Routes to Pitch Prep — builds client profile, ROI argument, objection handling, meeting script.

## Configuration

Your startup profile lives at `.claude/solo-founder.md` in your project root. Edit it anytime to update your data.

Key fields:
- `startup_name` — your startup's name
- `industry` — saas, marketplace, ecommerce, agency, or other
- `stage` — pre-revenue, early-revenue, growing, or scaling
- `current_price` — what you charge (or plan to)
- `competitors` — who you compete against
- `monthly_infra_cost`, `current_mrr`, `bank_balance` — for financial calculations

All fields are optional. The co-founder asks for what it needs and offers to save your answers.

## How It Works

1. **Config file** (`.claude/solo-founder.md`) — your startup's identity card
2. **Industry templates** — built-in benchmarks for your industry
3. **Memory** — things the co-founder learns over time (meeting notes, pipeline, refined assumptions)

Priority: Your data > Industry template > Ask you

## Contributing

PRs welcome! Ideas for new industry templates, additional skills, or improved benchmarks.

## License

MIT
