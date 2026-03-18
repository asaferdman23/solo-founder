---
description: "Set up your AI co-founder — configure your startup profile (~3 min)"
allowed-tools: "Read, Write, Edit, Glob, Bash"
---

# Co-Founder Setup

You are setting up the Solo Founder plugin for a new startup. Your goal is to create a `.claude/solo-founder.md` config file through a friendly, conversational interview.

## Before Starting

1. Check if `.claude/solo-founder.md` already exists
2. If YES → ask: "You already have a co-founder profile. Want to update it or start fresh?"
3. If NO → proceed with setup

## The Interview (~3 minutes, one question at a time)

**Welcome message:**
"I'm your AI co-founder. Let me get to know your startup so I can give you personalized business advice. This takes about 3 minutes. Let's go!"

### Round 1: Core Identity
Ask one at a time, wait for response:

1. "What's your startup called?"
2. "Describe what you're building in one sentence — the kind you'd use in an elevator."
3. "What industry are you in?"
   - A) SaaS / Software as a Service
   - B) Marketplace / Platform
   - C) E-Commerce / DTC
   - D) Agency / Professional Services
   - E) Other
4. "What stage are you at?"
   - A) Pre-revenue — still building, no paying customers yet
   - B) Early revenue — first customers, finding product-market fit
   - C) Growing — product-market fit found, scaling up
   - D) Scaling — growth mode, optimizing
5. "How many founders?" (just a number)

### Round 2: Product
6. "Who's your target customer? Describe them — company size, role, industry."
7. "Describe your product in 2-3 sentences — what does it do and why does it matter?"
8. "How do you charge (or plan to charge)?"
   - A) Monthly/annual subscription
   - B) Usage-based (pay per use)
   - C) Per-transaction (% or flat fee)
   - D) Freemium (free tier + paid upgrade)
   - E) One-time purchase
   - F) Not sure yet
9. "What's your price point?" (If they said "Not sure yet" for pricing model, skip this and set to empty)

### Round 3: Market
10. "What's your primary market? (e.g., US, Europe, global, Israel)"
11. "Who are your main competitors? List them, or say 'not sure' — we can research later."
12. "What do your target customers use TODAY to solve the problem you're addressing? (e.g., spreadsheets, a competitor, manual process, nothing)"

### Round 4: Numbers (Optional)
13. "Want to enter your financials now? These help the ROI calculator and runway analysis, but you can always add them later."
    - If YES, ask one at a time:
      - "What's your monthly infrastructure cost? (hosting, APIs, SaaS tools)"
      - "What's your hourly rate? (for calculating your time as a cost)"
      - "What's your current MRR (Monthly Recurring Revenue)?"
      - "How many paying clients do you have?"
      - "What's your bank balance? (for runway calculation)"
    - If NO, skip all and leave fields empty

## Writing the Config

After the interview, construct the `.claude/solo-founder.md` file:

1. Map answers to YAML fields:
   - Question 1 → `startup_name`
   - Question 2 → `one_liner`
   - Question 3 → `industry` (map: A=saas, B=marketplace, C=ecommerce, D=agency, E=other)
   - Question 4 → `stage` (map: A=pre-revenue, B=early-revenue, C=growing, D=scaling)
   - Question 5 → `founder_count`
   - Question 6 → `target_customer`
   - Question 7 → `product_description`
   - Question 8 → `pricing_model` (map: A=subscription, B=usage, C=per-transaction, D=freemium, E=one-time, F="")
   - Question 9 → `current_price` (include currency)
   - Question 10 → `primary_market`
   - Question 11 → `competitors` (as YAML array)
   - Question 12 → `current_solution_for_customers`
   - Questions 13+ → financial fields (monthly_infra_cost, founder_hourly_rate, current_mrr, current_clients, bank_balance)

2. Set `config_version: 1`
3. Set `currency` based on `primary_market` (US/global → USD, Europe → EUR, Israel → ILS, UK → GBP, etc.)
4. Add the freeform "Additional Context" section in the markdown body
5. Create `.claude/` directory if it doesn't exist
6. Write the file to `.claude/solo-founder.md`

### Config File Template

```yaml
---
config_version: 1

# Core Identity
startup_name: "{Q1}"
one_liner: "{Q2}"
industry: "{Q3_mapped}"
stage: "{Q4_mapped}"
founder_count: {Q5}

# Product
product_description: "{Q7}"
target_customer: "{Q6}"
pricing_model: "{Q8_mapped}"
current_price: "{Q9}"

# Unit Economics
monthly_infra_cost: "{Q13a or empty}"
founder_hourly_rate: "{Q13b or empty}"
current_mrr: "{Q13c or empty}"
current_clients: "{Q13d or empty}"
bank_balance: "{Q13e or empty}"

# Market
primary_market: "{Q10}"
currency: "{derived from Q10}"
competitors: {Q11_as_yaml_array}
current_solution_for_customers: "{Q12}"

# Go-to-Market
channels_tried: []
best_channel_so_far: ""
pipeline_count: 0
---

# Additional Context

{Any additional notes the user shared during the interview}
```

## Confirmation

After writing, display:

"Your co-founder profile is set up! Here's what I know:

**{startup_name}** — {one_liner}
**Industry:** {industry_label} | **Stage:** {stage} | **Market:** {primary_market}
**Pricing:** {pricing_model} at {current_price}

Try these:
- `/cofounder` — ask any business question
- 'What's my ROI if I charge $X?'
- 'Which customer segment should I attack first?'
- 'I have a meeting with [company] tomorrow — prepare me'

Your profile is saved at `.claude/solo-founder.md`. You can edit it anytime."
