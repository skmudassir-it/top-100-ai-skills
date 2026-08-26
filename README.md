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
| **Education** | [`education/prompt.csv`](education/prompt.csv) | Curriculum Design · Lesson & Content Creation · Assessment & Grading · Tutoring & Personalization · Student Analytics · Course Ops & Admin · Corporate L&D |
| **Healthcare** | [`healthcare/prompt.csv`](healthcare/prompt.csv) | Clinical Documentation · Diagnostics Support · Patient Communication · Medical Research · Scheduling & Ops · Billing & Coding · Compliance & Privacy |
| **E-commerce & Retail** | [`ecommerce-retail/prompt.csv`](ecommerce-retail/prompt.csv) | Product Listings & Catalog · Pricing & Promotions · Inventory & Demand Forecasting · Personalization & Recommendations · Reviews & Feedback · Merchandising · Fulfillment & Logistics |
| **Operations & Supply Chain** | [`operations-supply-chain/prompt.csv`](operations-supply-chain/prompt.csv) | Demand Planning · Procurement & Sourcing · Warehouse & Inventory · Logistics & Routing · Quality Control · Vendor Management · Process Automation |
| **Engineering & Development** | [`engineering/prompt.csv`](engineering/prompt.csv) | Code Generation · Debugging & Testing · Code Review · DevOps & CI/CD · Documentation · Architecture & Design · Legacy Modernization |
| **Data & Analytics** | [`data-analytics/prompt.csv`](data-analytics/prompt.csv) | Data Cleaning & Prep · Exploratory Analysis · Visualization & Dashboards · Predictive Modeling · SQL & Query Generation · Data Engineering · Reporting & Storytelling |
| **Finance & Accounting** | [`finance-accounting/prompt.csv`](finance-accounting/prompt.csv) | Bookkeeping & Reconciliation · Financial Modeling · Forecasting & Budgeting · Invoicing & AP/AR · Audit & Risk · Tax & Reporting · Investment Analysis |
| **Product Management** | [`product/prompt.csv`](product/prompt.csv) | Discovery & User Research · Roadmapping · Requirements & Specs · Prioritization · Analytics & Experimentation · Release & Launch · Stakeholder Communication |
| **Design & Creative** | [`design-creative/prompt.csv`](design-creative/prompt.csv) | Image Generation · Video & Motion · UI/UX Design · Branding & Identity · Copy & Concepting · Audio & Voice · Asset Management |
| **Legal & Compliance** | [`legal-compliance/prompt.csv`](legal-compliance/prompt.csv) | Contract Drafting · Contract Review & Redlining · Legal Research · Regulatory Compliance · IP & Trademarks · Privacy & Data Protection · Litigation Support |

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

- **1,500 total skills** (15 scopes × 100)
- **105 category files** across scopes
- Every row validated: no duplicates, no empty fields

## Structure

```
top-100-ai-skills/
├── README.md
├── business/                 (prompt.csv + categories/)
├── sales/                    (prompt.csv + categories/)
├── marketing/                (prompt.csv + categories/)
├── customer-support/         (prompt.csv + categories/)
├── hr-talent/                (prompt.csv + categories/)
├── education/                (prompt.csv + categories/)
├── healthcare/               (prompt.csv + categories/)
├── ecommerce-retail/         (prompt.csv + categories/)
├── operations-supply-chain/  (prompt.csv + categories/)
├── engineering/              (prompt.csv + categories/)
├── data-analytics/           (prompt.csv + categories/)
├── finance-accounting/       (prompt.csv + categories/)
├── product/                  (prompt.csv + categories/)
├── design-creative/          (prompt.csv + categories/)
└── legal-compliance/         (prompt.csv + categories/)
```
