# Top 100 AI Skills — Multi-Domain Dataset Hub

Curated datasets of **100 AI skills per domain**, organized for anyone building AI-powered workflows, prompts, or automation. Each dataset lists a real, actionable AI skill with a clear description, category, primary use case, and the tools/platforms that enable it.

**Author:** Mudassir Shaik

## Scopes (100 skills each)

| Scope | File | Categories |
|---|---|---|
| **Business** | [`business/prompt.csv`](business/prompt.csv) | Strategy & Planning · Operations · Finance · HR & Talent · Communication · Productivity · Legal & Compliance |
| **Sales** | [`sales/prompt.csv`](sales/prompt.csv) | Prospecting & Lead Gen · Account Management · Sales Communication · Analytics & Forecasting · Enablement · AI Assistants & Automation · Pricing & Deal Strategy |
| **Marketing** | [`marketing/prompt.csv`](marketing/prompt.csv) | Strategy & Research · Content Creation · Social Media · SEO · Email Marketing · Paid Advertising · Analytics & Growth |
| **Customer Support** | [`customer-support/prompt.csv`](customer-support/prompt.csv) | Ticket Management · Chatbots & Automation · Self-Service & Knowledge · Agent Assistance · Customer Experience · Omnichannel & Tooling |
| **HR & Talent** | [`hr-talent/prompt.csv`](hr-talent/prompt.csv) | Recruitment & Sourcing · Screening & Assessment · Onboarding & Training · Performance & Engagement · People Analytics · Employee Experience & Ops · DEI & Culture |

Each scope also has a [`categories/`](business/categories/) folder with one CSV per category.

## Schema

```
Name, Description, Category, Use Case, Tools/Platforms
```

## Example rows

| Name | Category | Use Case | Tools/Platforms |
|---|---|---|---|
| Lead scoring automation | Prospecting & Lead Gen | Prioritize follow-up on high-intent leads | HubSpot, Salesforce Einstein, 6sense |
| Blog post generation | Content Creation | Publish consistently | ChatGPT, Jasper, Surfer SEO |
| Ticket triage and routing | Ticket Management | Right agent, right ticket | Zendesk, Intercom, Freshdesk |

## Usage

```bash
# Top skills in a domain
head -20 sales/prompt.csv

# Skills for one category
cat marketing/categories/seo.csv
```

## Stats

- **500 total skills** (5 scopes × 100)
- **34 category files** across scopes
- Every row validated: no duplicates, no empty fields

## Structure

```
top-100-ai-skills/
├── README.md
├── business/            (prompt.csv + categories/)
├── sales/               (prompt.csv + categories/)
├── marketing/           (prompt.csv + categories/)
├── customer-support/    (prompt.csv + categories/)
└── hr-talent/           (prompt.csv + categories/)
```
