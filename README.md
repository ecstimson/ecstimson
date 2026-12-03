# Eric Stimson

I design websites and use Claude to build the apps and automations businesses run on. I run [Beach Bird Studios](https://www.beachbirdstudios.com), a one-person studio in North Carolina.

## How I work

I run the studio from HQ, an operating system I built on Claude Code. It holds every client's context, 78 procedures and 30 custom skills. HQ plans each job and writes the build instructions, so one person can deliver what usually takes a team.

I treat a model's output as a draft until something checks it. I write automated tests for the code. AI-written copy goes through guard checks that reject any claim the data can't back up. My CRM connector won't send an email until a person previews it.

## Selected work

### TRES: CRM and Claude connector

Triangle Real Estate Services is a brokerage in Chapel Hill. I rebuilt its brand and website, then built the CRM the team works in every day. The CRM syncs deals from Dotloop, connects to Google Calendar, sends email campaigns and creates its own follow-up tasks.

I also built an MCP connector so brokers can work the CRM from Claude in plain language. They search contacts, log calls, move deals and draft campaigns by asking. No email goes out until the broker sees a preview and confirms.

React, Vite, Supabase, PostgreSQL, Model Context Protocol, Sanity CMS · [Case study](https://www.beachbirdstudios.com/work/tres)

### Free market audit

The free audit shows a local business what its town searches for and where it ranks. It runs without a website. A business that doesn't have one yet still gets a brief.

A Trigger.dev pipeline pulls search and ranking data from the DataForSEO API. The Claude API turns that data into a written brief, and the pipeline delivers it as a PDF. Guard checks compare each AI-written sentence against the data and reject any sentence the data can't back up. A run costs about fifty cents.

Trigger.dev, DataForSEO API, Claude API, Supabase · [Try it](https://www.beachbirdstudios.com/free-audit)

### beachbird.app

beachbird.app runs the day for local service businesses. Owners track contacts and jobs, schedule crews and send review requests. It installs from the browser, so nobody needs an app store.

Every business's data shares one database, walled off by row-level security. I tested that wall with 60 automated isolation tests on a local Docker Supabase stack.

React, Vite, Supabase, row-level security, PWA, Docker · [beachbird.app](https://beachbird.app)

### Gold Hive: referral attribution

Gold Hive pays its partners for each referral they send, so the system has to count every referral. I built the attribution system first. A tracking script and a webhook receiver record each referral as it happens.

I extended the partner and admin portals to sit on top of that record. Billing and payouts connect to Odoo and keep finance in sync.

React, TanStack Start, Supabase, Trigger.dev, Cloudflare, Resend · [Case study](https://www.beachbirdstudios.com/work/gold-hive)

### Sundown Reptiles: Shopify theme and Sundown HQ

Sundown's Shopify store already worked, so I kept the platform and built a custom theme around their brand. I built each species page to rank.

Sundown HQ tracks feeding, health checks and lineage for each animal. It installs on any phone, so the team can pull it up in front of an enclosure.

Shopify Liquid, React, Vite, Supabase, PWA, Klaviyo · [Case study](https://www.beachbirdstudios.com/work/sundown)

### Icon Transportation: website and Google Ads

I built Icon's website in code, with sixteen service pages and a page for every town the fleet reaches. I set up three Google Ads search campaigns and I still run them. They bring in 1 to 2 people ready to book every day.

Astro, Google Ads, beachbird.app · [Case study](https://www.beachbirdstudios.com/work/icon-transportation-wilmington)

## Stack

- **Websites:** Astro, React, Tailwind, Sanity CMS, Vercel, Cloudflare
- **Apps:** Next.js, React with Vite, Supabase, PostgreSQL, shadcn/ui, PWA
- **AI:** Claude API, Claude Code, Model Context Protocol
- **Automation:** Trigger.dev, DataForSEO API, Resend
- **Marketing:** Shopify Liquid, Klaviyo, Google Ads

## Contact

Most of my client code lives in private repos. I can walk you through the code for any project above.

- **Email:** ecstimson@gmail.com
- **Studio:** [beachbirdstudios.com](https://www.beachbirdstudios.com)
- **Work:** [beachbirdstudios.com/work](https://www.beachbirdstudios.com/work)
- **About:** [ericstimson.com](https://www.ericstimson.com)
- **Based in:** Chapel Hill, North Carolina
