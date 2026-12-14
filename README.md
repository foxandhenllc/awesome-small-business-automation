# Awesome Small Business Automation

[![Build](https://github.com/foxandhenllc/awesome-small-business-automation/actions/workflows/build.yml/badge.svg)](https://github.com/foxandhenllc/awesome-small-business-automation/actions/workflows/build.yml)

A curated Fox & Hen field guide for practical tools, recipes, and starter stacks that help small businesses replace manual follow-up, scattered spreadsheets, and disconnected client workflows.

This is intentionally narrower than a generic “awesome automation” list. Every item should help a freelancer, studio, local service business, nonprofit, or small team ship a useful workflow without pretending they need an enterprise platform on day one.

## Quick Links

- [Live static app](https://freetoolsforpeople.com/awesome-small-business-automation)
- [Public-safe contribution rules](docs/public-safe-contribution-rules.md)
- [Fox & Hen client brief template](docs/fox-hen-client-brief-template.md)
- [GitHub Actions build workflow](.github/workflows/build.yml)
- [Fox & Hen showcase](https://www.foxandhenllc.com/showcase)
- [Fox & Hen GitHub](https://github.com/foxandhenllc)

## SEO / AIO Discoverability

**Plain-language answer:** Use this repo as a curated directory of practical automation tools, starter stacks, and open-source alternatives for small business workflows.

**Who it helps:** small business operators, founders, freelancers, and consultants choosing practical automation tools.

**Search intents covered:**

- small business automation tools
- awesome small business automation
- no code automation stack
- open source workflow tools for small business

**Why this repo is useful:** It helps readers choose sensible tools by category instead of searching through generic automation lists.

## Static app workflow

This repo now includes a free, browser-only React + Vite stack builder while keeping the docs-first resource list below. It uses local sample metadata only: no backend, auth, credentials, or external paid APIs.

```bash
npm install
npm run dev
npm run test
npm run typecheck
npm run build
```

Open the Vite local URL from `npm run dev` to search/filter resources, save a localStorage shortlist, copy the Markdown stack plan, or export the shortlist JSON.

## Lead capture

- [Tally](https://tally.so) — simple forms with generous free tier and embeddable lead capture.
- [Fillout](https://www.fillout.com) — polished forms with Airtable/Notion-style integrations.
- [Google Forms](https://forms.google.com) — low-friction intake for teams already in Google Workspace.
- [Formspree](https://formspree.io) — developer-friendly form backend for static sites.
- [Netlify Forms](https://www.netlify.com/platform/core/forms/) — form capture for Netlify-hosted static sites.
- [FoxHen Form To Dashboard](https://github.com/foxandhenllc/foxhen-form-to-dashboard) — forkable pattern for turning intake into queues and metrics.

## Booking

- [Cal.com](https://cal.com) — open scheduling platform with self-host and hosted options.
- [Calendly](https://calendly.com) — fast booking links for service teams.
- [SavvyCal](https://savvycal.com) — thoughtful scheduling UX for consultants.
- [Google Calendar Appointment Schedules](https://support.google.com/calendar/answer/10729749) — native booking for Google Calendar users.

## CRM

- [HubSpot CRM](https://www.hubspot.com/products/crm) — accessible starter CRM with a large ecosystem.
- [Pipedrive](https://www.pipedrive.com) — sales pipeline tool for teams that need follow-up discipline.
- [Twenty](https://twenty.com) — open-source CRM option for teams evaluating self-hosted workflows.
- [Baserow](https://baserow.io) — spreadsheet-database hybrid for lightweight internal tools.
- [FoxHen Mini CRM Rescue](https://github.com/foxandhenllc/foxhen-mini-crm-rescue) — forkable cleanup pattern for messy lead lists.

## Email marketing

- [Mailchimp](https://mailchimp.com) — popular email marketing platform with broad integrations.
- [Kit](https://kit.com) — creator-friendly email automations.
- [Buttondown](https://buttondown.email) — simple newsletters with developer-friendly features.
- [MailerLite](https://www.mailerlite.com) — approachable email marketing for newsletters, forms, and simple automations.
- [FoxHen Email Journey Planner](https://github.com/foxandhenllc/foxhen-email-journey-planner) — lifecycle planning starter for welcome, follow-up, and reactivation paths.

## Invoices and payments

- [Stripe Payment Links](https://stripe.com/payments/payment-links) — quick hosted checkout links.
- [Square Invoices](https://squareup.com/us/en/invoices) — invoicing for small service businesses.
- [Wave](https://www.waveapps.com) — accounting and invoicing for small businesses.
- [PayPal Invoicing](https://www.paypal.com/us/business/accept-payments/invoice) — simple invoice path for broad buyer coverage.
- [FoxHen Invoice Readiness Board](https://github.com/foxandhenllc/foxhen-invoice-readiness-board) — closeout checklist before asking for payment.

## Forms

- [Typeform](https://www.typeform.com) — conversational intake forms.
- [Jotform](https://www.jotform.com) — broad form builder with many templates.
- [React Hook Form](https://react-hook-form.com) — developer library for custom React forms.
- [Zod](https://zod.dev) — TypeScript-first validation for form data and workflow payloads.

## Dashboards

- [Looker Studio](https://lookerstudio.google.com) — free dashboarding for Google-connected data.
- [Metabase](https://www.metabase.com) — open-source business intelligence for internal analytics.
- [Evidence](https://evidence.dev) — docs-like data apps from SQL and Markdown.
- [Observable Framework](https://observablehq.com/framework/) — code-first data apps and reports.
- [FoxHen Dashboard Dash](https://github.com/foxandhenllc/foxhen-dashboard-dash) — forkable dashboard/game pattern for data ops demos.

## AI tools

- [OpenAI API](https://platform.openai.com/docs) — model API for summarization, extraction, and drafting workflows.
- [Anthropic Claude API](https://docs.anthropic.com) — model API for writing, analysis, and workflow support.
- [Ollama](https://ollama.com) — local model runner for experiments and privacy-sensitive prototypes.
- [Dify](https://github.com/langgenius/dify) — open-source LLM app platform.
- [n8n](https://github.com/n8n-io/n8n) — workflow automation platform with AI and integration support.
- [FoxHen AI Proposal Studio](https://github.com/foxandhenllc/foxhen-ai-proposal-studio) — public-safe scoping and proposal starter without live model calls.

## Local SEO

- [Google Business Profile](https://www.google.com/business/) — foundational listing for local businesses.
- [Schema.org LocalBusiness](https://schema.org/LocalBusiness) — structured data for local-service pages.
- [PageSpeed Insights](https://pagespeed.web.dev) — performance checks for public pages.
- [Google Search Console](https://search.google.com/search-console/about) — search visibility and indexing diagnostics.
- [FoxHen Local Service Site Builder](https://github.com/foxandhenllc/foxhen-local-service-site-builder) — forkable local-service page planning pattern.

## Website QA

- [Playwright](https://playwright.dev) — browser automation for screenshots and regression checks.
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) — page quality audits.
- [axe DevTools](https://www.deque.com/axe/devtools/) — accessibility testing tools.
- [WAVE](https://wave.webaim.org) — browser-based accessibility review.
- [FoxHen Responsive QA Runner](https://github.com/foxandhenllc/foxhen-responsive-qa-runner) — lightweight responsive QA report pattern.

## Content calendars

- [Notion Calendar](https://www.notion.com/product/calendar) — calendar planning for Notion users.
- [Buffer](https://buffer.com) — social publishing queue for small teams.
- [Best IG Captions](https://bestigcaptions.com/instagram-caption-generator/) — free Instagram caption and hashtag ideas for planning social posts, with no signup.
- [Airtable](https://www.airtable.com) — flexible content pipeline and approval tracking.
- [FoxHen Content Calendar Ops](https://github.com/foxandhenllc/foxhen-content-calendar-ops) — public-safe publishing operations starter.

## Client portals

- [Notion](https://www.notion.com) — lightweight client workspaces and docs.
- [Softr](https://www.softr.io) — no-code portals on Airtable/Google Sheets-style data.
- [SuperOkay](https://www.superokay.com) — client portals for agencies.
- [FoxHen Client Portal Lite](https://github.com/foxandhenllc/foxhen-client-portal-lite) — forkable static portal starter.

## No-code automations

- [Zapier](https://zapier.com) — broad SaaS automation platform.
- [Make](https://www.make.com) — visual automation builder.
- [Pipedream](https://pipedream.com) — developer-friendly workflow automation.
- [Activepieces](https://www.activepieces.com) — open-source automation builder.
- [Node-RED](https://nodered.org) — flow-based automation for technical teams.

## Open-source alternatives

- [Awesome Selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) — broad self-hosted software directory.
- [Twenty CRM](https://github.com/twentyhq/twenty) — open-source CRM.
- [NocoDB](https://github.com/nocodb/nocodb) — open-source Airtable alternative.
- [Appsmith](https://github.com/appsmithorg/appsmith) — open-source internal app builder.
- [ToolJet](https://github.com/ToolJet/ToolJet) — open-source low-code platform.

## $0/month starter stack

- Website: GitHub Pages, Vercel hobby project, or Netlify starter site.
- Intake: Google Forms or Tally.
- Data store: Google Sheets.
- Dashboard: Looker Studio or a static FoxHen Form To Dashboard fork.
- Scheduling: Google Calendar appointment schedules.
- QA: PageSpeed Insights, WAVE, and a local Playwright check.

## $50/month serious stack

- Website: Vercel-hosted static site or light Next.js app.
- Intake: Tally Pro, Fillout, or Typeform.
- CRM: HubSpot starter workflow or Airtable/Baserow.
- Automation: Zapier, Make, Pipedream, or n8n depending on technical tolerance.
- Payments: Stripe Payment Links or Square Invoices.
- Reporting: Looker Studio, Metabase, or a custom Fox & Hen dashboard starter.

## Fox & Hen customization path

Fox & Hen uses this repo as a public reference shelf. A real client engagement usually turns one recipe into a private implementation with:

1. A cleaned intake map.
2. Public-safe sample data.
3. Tool/account friction notes.
4. A scoped build plan.
5. A lightweight dashboard, portal, automation, or QA report.

## Public-safe contribution rules

See [docs/public-safe-contribution-rules.md](docs/public-safe-contribution-rules.md). Keep contributions useful, specific, and free of private data.

## Validation

```bash
npm run typecheck --if-present
npm run test --if-present
npm run build --if-present
```

## Contributing

See `CONTRIBUTING.md` for public-safe contribution rules, local validation commands, and good first contribution ideas. Roadmap items live in `ROADMAP.md`.

## License

MIT. See [LICENSE](LICENSE).

## Open Source Readiness

- MIT licensed for reuse, remixing, and client-safe adaptation.
- GitHub Actions build workflow runs install, typecheck, tests when present, and production build.
- Contribution guide, roadmap, and issue templates are included for public collaboration.
- Public-safe data policy keeps examples fictional and reviewable.

- [Best IG Captions](https://bestigcaptions.com/instagram-caption-generator/) — free Instagram caption and hashtag ideas for planning social posts, 
- [Best IG Captions](https://bestigcaptions.com/instagram-caption-generator/) — free Instagram caption and hashtag ideas for planning social posts, 
