# Hercules (hercules.app): company profile

*Read 11 Dec 2026. Their prices and claims change. Re-check before quoting to a prospect.*

## Company

- **Legal entity:** Zeus AI Labs, Inc. (issuer of the privacy policy on hercules.app)
- **Based in:** San Francisco. Founded 2025.
- **Founders:** Brendan Falk and Grant Gurvis. Falk founded Fig (sold to AWS in 2023) and later led product on Amazon Q Developer. Gurvis was a founding engineer at Fig.
- **Board:** Former SAP and Dropbox CTO Quentin Clark joins with the Series A.
- **Funding:** $41M Series A announced 9 Dec 2026, led by General Catalyst, with Andreessen Horowitz taking part. a16z had put in an undisclosed $5M seed in 2025, so disclosed funding is about $46M.
- **Growth (their founder's figures):** annualized revenue grew from roughly $1M in Jan 2026 to "tens of millions" in Nov 2026. Customers spend from $50 a month to tens of thousands a month. Revenue per employee about $3M a year.
- **Their stated target:** companies that already operate, mainly manufacturing, construction, logistics and wholesale. They say they compete with Salesforce, SAP and ServiceNow, not with Lovable or Replit.

How reliable: the funding and growth numbers come from the Unite.AI report of the TechCrunch story (an AI-written article reviewed by editors) and several news aggregators. I did not read the TechCrunch article itself. Revenue figures are the founder's claims.

## Product

- Owners describe software in chat. Hercules builds it, hosts it and keeps it running.
- Built in: database, login, backend, payments, email, file storage, hosting, custom domains, mobile app publishing (App Store and Google Play), an AI gateway, roles and permissions, scheduled jobs, version history, security scans.
- Starting points on the homepage: CRM, ERP, HR portal, inventory tracker, operations dashboard.
- Support: they say a technical team helps with migrations, integrations, bug fixes and security hardening. Per their pricing, formal onboarding services are Enterprise-only.
- Safeguards they describe: automated checks on architecture, test coverage, scalability and database design. Uncaught crashes are fixed free of credits.
- Migration tooling from Lovable, Replit and other builders is mentioned in their docs (per a competitor's reading; not verified by me).

## Customers they feature (their own stories)

| Customer | Type | Size and story |
|---|---|---|
| MMA Plumbing (Netherlands) | Plumbing / home services | 100+ staff and freelancers, ~4,000 clients a year. Built a 46-module internal system (jobs, invoicing, accounting, point-of-sale, quality, forecasting) and left Exact and Visma. Says an agency quoted at least €250k. Also built a 4,000-page SEO site in 2 days |
| Petony Transportes (Brazil) | Freight | 45 employees, 70 drivers, ~400 loads a month. Built an ERP (quote, dispatch, billing, tax, HR, driver compliance checks). Says an agency quoted $230k and 8 months; live in 2 months. Replaced a ~$1,500/month TMS. Claims +20% revenue, 6 hires avoided |
| McHale Komatsu (UK/Ireland) | Equipment distributor | Moved its CRM from Salesforce (per the news report) |
| Others on the homepage | Beverage wholesale, law firm, motorcycle maker, construction, ice cream, music | Mostly "saved $X" and "N apps built" figures |

Observations: none of the stories I read is a US company. Both stories in our verticals involve firms at the bigger end of our size range, led by an owner who built it personally. Both lean on "agency quote vs. build it ourselves".

## Pricing (monthly billing, hercules.app/pricing)

| Plan | Price | AI credits | Notable features |
|---|---|---|---|
| Free | $0 | 15 a month | Unlimited apps, hercules.app subdomain, community support |
| Pro | $25 | 50 a month | Custom domain, no badge, credit top-ups, email support |
| Business | $199 | 50 a month | Teammates, role-based access, custom login rules, daily backups, privacy controls, priority email support |
| Enterprise | Custom | Volume discount | SSO/SAML, SCIM, audit logs, onboarding services, DPA, dedicated support, custom integrations |

Rules that matter:
- Free and Pro are for **non-commercial use only**. Internal business tools need Business or Enterprise.
- Credits expire 28–31 days after they are granted. Every message uses credits, including questions. Long chats cost more.
- Extra credits: add-on from $25 a month for 50 credits. Hosting uses separate "Cloud credits".
- Apps stay online if AI credits run out. A Free app that exceeds its hosting allowance can be shut off.
- Payment: cards only (plus Apple Pay and Google Pay). No ACH, checks, purchase orders or manual invoicing below Enterprise.
- Nonprofit discount: 15% on request.
- Plans differ by sign-up date ("customers are offered different plans depending on when they signed up").

## Security and compliance

- Their enterprise docs (last updated 18 Nov 2026) list **SOC 2 Type 1 and GDPR compliance**, a signed Data Processing Agreement, "Privacy Mode", SSO/SAML, role-based access, uptime SLAs, backup and recovery, hosting regions and self-hosting options (Enterprise).
- A public Trust Center exists at trust.hercules.app with listed controls (infrastructure, organizational, product, internal security, data and privacy) and subprocessors: Amazon Web Services (production backend in US regions), Cloudflare, Vercel, PlanetScale.
- One search summary said SOC 2 was "in progress" and that HIPAA support is planned for early 2027. That conflicts with the docs page above. The docs page is the primary source, but confirm in the Trust Center before telling a prospect either way.
- **Implication for us:** we cannot claim a compliance edge. They list SOC 2 Type 1. Ours is in progress.

## Lock-in and control (from a competitor's reading of their docs; verify)

- Code and database export are available on paid plans. Their founder says customers can export code and host elsewhere, but running on Hercules is cheaper.
- The backend runs on Convex. Their docs reportedly say they do not support external hosting. Treat the export as a rebuild starting point.
- Code editing is in the browser only (no own IDE). Version history is linear (no branches). They do not support apps with manual code changes.

## Weak spots worth testing with prospects

- Entry price for a real business is about $199 a month plus credits, not the $25 and "free" in the ads.
- Credits can run out while learning. Non-technical owners may burn them on questions and corrections.
- Heavy reliance on the owner building it personally. Case-study owners say "I became the developer". Many owners won't want that job.
- Audit logs and onboarding sit in Enterprise.
- No independent reviews found yet (see research-log.md).
