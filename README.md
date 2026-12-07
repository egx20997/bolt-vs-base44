# Bolt.new vs Base44: Which one should you pick, what does each really cost, and can you take the code with you?

If you don't want to read code and want login, a database and payments already wired up, Base44 gets you to a working app faster. If the code needs to be yours, if you want a native iOS and Android build, or if you want a real terminal with full npm, pick Bolt.new. On price, Bolt Pro is $25/month, or $18/month billed annually at $216 a year. Base44's cheapest paid plan is Starter at $16/month billed annually, or $20 month to month.

That $9 gap decides almost nothing. The two products meter work in different units, and the sticker price stops predicting your bill as soon as the project grows. This comparison covers what the first month actually costs, what happens to unused allowance, which export really frees your code, and two policy differences (data training and uptime) that most bolt.new vs base44 write-ups leave out.

> **If you want the short version:** Bolt.new Pro at $25/month is the pick for anyone building something they intend to keep, move to another host, or hand to a developer later. Start monthly, switch to annual once you know you're staying. 👉 [See Bolt.new's plans and token tiers](https://bolt.cello.so/1jCAVtlxjfe)
>
> Base44 stays the better call when "done" means a hosted web app you log into and you have no interest in the source.

All prices below were checked against the vendors' own pricing pages in October 2026, with Bolt's page re-checked in November 2026. Confirm at checkout before you pay, since plan details move.

## Bolt.new plans and prices

Bolt is StackBlitz's browser development environment. Your project runs in a WebContainer with a terminal and full npm, so it is not limited to one framework: Next.js, Vite, React, Svelte and Astro all work, and mobile apps come through the Expo integration. You can start from a prompt, a Figma frame, a Google Stitch design, a GitHub repo or a Lovable project, and Plan mode lets you work through the approach before any code is generated.

| Plan | What you get | Price and billing | Best for | Start here |
| --- | --- | --- | --- | --- |
| **Free** | 1M tokens/month with a 300K daily cap; public and private projects; Bolt Database (tables, email login and Google SSO, file storage, server functions, unlimited databases); 10GB bandwidth and 333,333 requests a month, hard limit; 10MB uploads; Standard agent; "Made in Bolt" badge on published sites | $0 | Finding out whether your prompt produces a working app before you spend anything | [Start on the Free plan](https://bolt.cello.so/1jCAVtlxjfe) |
| **Pro** | 10M tokens/month, no daily cap; Max agent; custom domains and badge removal; unused tokens roll over and stay valid two months; Supabase as an alternative database; 100MB uploads; 30GB bandwidth and 1M requests, pay-as-you-go above that | **$25/month**, or **$18/month billed annually ($216/year)** | Solo builders and small teams shipping something real | [Compare Pro pricing](https://bolt.cello.so/1jCAVtlxjfe) |
| **Teams** | Everything in Pro per seat, plus centralized billing, team-level access management, user provisioning, org-wide sharing, private NPM registries, design system knowledge and SSO; each member's tokens are their own, not pooled | **$30 per member/month**, or $27 billed annually | Teams that need one invoice and admin controls before Enterprise | [See Teams pricing](https://bolt.cello.so/1jCAVtlxjfe) |
| **Enterprise** | Custom token allowance, audit logs, advanced security reviews, dedicated infrastructure, data governance and retention, 24/7 priority support, MSA and procurement | Custom quote | Companies with a security review and a procurement process | [Ask for Enterprise pricing](https://bolt.cello.so/1jCAVtlxjfe) |

Pro is the only individual paid tier, so "which plan" for one person is really "how many tokens." Bolt's own billing examples put the ladder at **$50/month for 26M tokens** and **$100/month for 55M tokens**. Token reloads exist, but only on the top monthly Pro tier or any annual Pro plan, and reloaded tokens don't expire.

## What the bill looks like after month one

Bolt counts AI tokens, and most of that spend comes from the platform reading and syncing your project files to the model. A bigger codebase costs more per message even when the request is small. Base44 counts two separate things: message credits for AI building, and integration credits for what your app does at runtime, such as sending email or calling a model.

So the $16 versus $25 comparison at the top of most articles is comparing a message credit to a token. It tells you nothing about your second month.

Two rules matter more than any per-unit math:

- **Bolt's paid tokens roll over for two months. Base44's credits don't roll over at all.** Base44 resets your allowance every billing cycle and unused credits expire, with one narrow exception: if you upgrade month-to-month to a higher tier mid-cycle, the leftover can stretch one more period, capped at a month's worth. Bolt keeps unused Pro, Teams and Enterprise tokens alive for two months, which effectively gives a light month back to a heavy one.
- **Extra capacity is a plan change, not a purchase, on Base44.** Bolt sells reloads (on the top monthly Pro tier or any annual plan) and lets you step up the token slider. Base44's documentation describes larger plans as the way to get more credits; credit top-ups are mentioned but not spelled out as something you can buy on their own.

Other costs that sit outside both subscriptions:

- **Hosting overage.** Bolt Free stops at 333,333 requests and 10GB of bandwidth, a hard cap that takes the site offline until reset. Paid plans get 30GB and 1M requests, then metered usage against a spending cap you set. Base44 includes hosting, with a 200MB per-app database cap on Free for apps created from 18 October 2026.
- **Third-party services.** If your app calls Stripe, SendGrid or OpenAI, those bill you directly at their own rates. Base44's docs are explicit about this, and the same is true of any API you wire into a Bolt project.
- **Refunds.** Neither product refunds subscriptions. Test on Free first.

Bolt subscriptions moved to Link (Stripe) billing on 1 November 2026, with VAT or sales tax added by region and list prices unchanged. Budget for tax on top of the number you see.

## Code and lock-in: the part that should decide your choice

This is where the two products genuinely diverge, and where Base44's own pages disagree with each other.

Base44's pricing page describes two-way GitHub sync as exporting "the full source code" and says nothing is locked to the platform. Base44's developer documentation says the opposite in plain terms: exported code still relies on Base44 to run, through its SDK, for data, logins, backend functions and integrations, and Base44 does not support self-hosting. When a pricing page and a technical doc conflict, believe the doc. The frontend can be hosted elsewhere; the backend stays on Base44.

There's a second gate. ZIP export and two-way GitHub sync both start at Builder, which is $40/month billed annually or $50 monthly. Starter at $16 gets you a working app and a custom domain but no way to pull the source out.

Bolt's export is deliberately boring: the project menu's Download gives you a ZIP of an ordinary project, and a third-party test in October 2026 pulled 30 files on the Free plan, including the database migrations. Bolt's documentation says a downloaded project runs locally with `npm install && npm run dev`, and that the code you create is yours to use commercially. There is no plan requirement to download or to push to GitHub. The one caveat is database portability: claiming a Bolt database into your own Supabase account, or connecting your own Supabase instance, needs Pro or Teams.

If "can I leave later" is anywhere on your list, that difference is worth more than the monthly price gap.

## Backend, auth and what a first build actually costs

Base44's pitch is a complete backend you never assemble: database, authentication with field-level permissions, file storage, email, Stripe payments, auto-generated API endpoints, hosting and custom domains. For a non-technical founder building a client portal or an internal tool, that's a lot of setup avoided.

Bolt ships Bolt Database on every plan, Free included: tables, email sign-up and login plus Google SSO, file storage, server functions, secrets, unlimited databases, leaked-password protection on by default. Pro and Teams add the option to bring Supabase instead. Any claim that Bolt has no built-in database, no auth and no hosting is out of date; Bolt's own pricing page lists website hosting and unlimited databases on the Free tier.

A third-party comparison published in October 2026 tested the same three prompts on both products, and the plan mismatch is worth stating up front: it ran Base44 on the paid Builder tier ($50/month, purchased 29 October 2026) against Bolt's Free plan. It is a free-versus-paid test, not a like-for-like one.

The results:

- Base44 scored 9.2/10 and needed zero bug-fix messages across three apps, using roughly 8.75 of its 250 monthly message credits.
- Bolt scored 8.6/10. Its intake portal needed one login fix, and the admin role had to be set by hand in the Database tab. The three builds consumed the entire 300K daily free token allowance, finishing as the third app was done.
- A follow-up single-round test on Bolt Pro on 13 November 2026 showed the balance drop from 10M to 8.2M tokens, about 1.8M for one build round.

Read that as a statement about tiers, not about ceilings. Free Bolt is a 300K-a-day sandbox; Pro removes the daily limit and starts at 10M a month. Base44's own free tier is 25 message credits a month, capped at five a day, which is tighter than Bolt's free allowance for anyone building more than a single small app.

If you expect to iterate on a real project, budget for Pro rather than planning around the free daily cap. 👉 [Check what Pro includes and how tokens carry over](https://bolt.cello.so/1jCAVtlxjfe)

## Mobile apps

Bolt generates React Native apps through Expo. You test in Expo Go and publish to the App Store and Google Play with Expo and EAS using your own developer accounts, which means a real native binary and a normal release process.

Base44 builds web apps and PWAs. From Builder up, the editor's Mobile tab can produce IPA and AAB files, but those are a lightweight native shell wrapped around the web app. Native features such as push notifications need separate configuration, and Base44's documentation notes that these wrapped apps can't sell digital content such as subscriptions.

If your product is a subscription app on the App Store, that last sentence is a business constraint, not a technical footnote.

## Three things most comparisons skip

**Data training.** Bolt turns training on by default for content from 7 October 2026, off by default in the EU, UK and Switzerland, and you can switch it off in settings on any plan. Base44's plans other than Enterprise, Business included, can be used for training, and there is no opt-out setting below Enterprise. If you're building for clients who ask about this, it changes which tool you can put their data into.

**Uptime commitments.** Base44's self-serve plans carry no uptime SLA; only Enterprise contracts include one. Bolt publishes SOC 2 Type II and lists SOC 2, GDPR and ISO 27001 across all tiers, with dedicated infrastructure and custom SLAs at Enterprise. Neither gives you a contractual guarantee on a $25 plan, so don't assume one.

**Whose tokens are whose.** Base44 workspaces share a single credit pool across the team. Bolt Teams gives each member their own token allowance, which is better for cost attribution and worse if one person burns through theirs while a colleague sits idle.

## How to decide

Match the tool to the exit you need, not the demo you watched:

- **Web app, no interest in the code, want auth and payments pre-built** → Base44, and go straight to Builder at $40/month annual if you'll ever want the source out, since Starter can't export.
- **You want to own the repo, host anywhere, or hand off to a developer** → Bolt.new Pro at $25/month, or $18/month annual.
- **Native App Store presence** → Bolt.new with Expo. Base44 gives you a wrapped web app that can't sell subscriptions.
- **Five or more people, one invoice, admin controls** → Bolt Teams at $30 per member/month. Base44 only reaches comparable admin features at Business and Enterprise, with unpublished and custom pricing.
- **Just validating an idea this week** → both free tiers will do it; Bolt's 1M tokens a month with a 300K daily cap goes further than 25 message credits capped at five a day.

Two things to confirm before you enter a card: whether you're buying monthly or annual (annual saves real money at Bolt, $216 versus $300, but locks the year), and what happens when you run out. On Bolt that means either a higher token tier or a reload, and reloads only exist on the top monthly Pro tier or an annual Pro plan.

If you land on Bolt, start monthly for the first cycle, watch how many tokens a normal working session actually eats, and move to annual once the number is predictable. 👉 [Start with Bolt.new and pick your token tier](https://bolt.cello.so/1jCAVtlxjfe)
