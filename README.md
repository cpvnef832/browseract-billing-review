# Is BrowserAct Legit? Who Runs It, How the Credit Billing Really Works, and Whether the AppSumo Lifetime Deal Is Safe to Buy (All Plans and Prices Checked)

Short answer: BrowserAct is a real, working product, not a scam. The domain was registered on April 27, 2025, its TLS certificate is valid through June 2, 2027, it hit #1 on Product Hunt in June 2026 with 629 upvotes, and an independent benchmark scored it 81/100. But "legit" here comes with three specific risks you should know before paying: the operating entity changed from a Singapore company to a Hong Kong one, the parent company isn't publicly named, and a predecessor product from the same team shut down with an unresolved refund dispute still visible in public AppSumo Q&A.

This article walks through what checks out, what doesn't, exactly how you get charged, and whether the lifetime deal or a subscription makes more sense for your situation.

> **Quick take:** legitimate enough to try, because every paid plan carries a 7-day free trial with credits included, so you can test it against your own target sites before any money changes hands. Most solo users land on **Basic at $29/month (20,000 credits, or $23/month billed yearly at $276)**. Skip it entirely if you need a CDP endpoint for existing Puppeteer scripts or your target site's terms forbid automated scraping.
>
> 👉 [See BrowserAct's current plans and pricing](https://browseract.com/pricing?fpr=li-b77c3d)

## What checks out

The verifiable basics are all in order. A registry lookup in December 2026 confirmed the domain dates to April 27, 2025 (registrar GoDaddy), the site serves over HTTPS with a Sectigo certificate valid until June 2, 2027, and a card-verified check in October 2026 tied the operation to **Hongkong Ziniao Technology Co., Limited**, based in Hong Kong.

Traction is real too. The June 25, 2026 Product Hunt launch took the #1 spot of the day with 629 upvotes, corroborated by news syndication and independent developer walkthroughs rather than just the launch page itself. A second launch followed on August 14, 2026 for BrowserAct Cloud. The CLI is MIT-licensed and open source, and its Skills library holds 30+ pre-built scrapers you can actually read and adapt. There's also an AWS Marketplace listing and a 4.4/5 rating on its AppSumo deal.

The most useful independent signal is a legitimacy benchmark from November 29, 2026 that scored BrowserAct **81/100** across seven measured dimensions: Reliability 100, Accessibility 98, Discoverability 85, Standards 82, Privacy 75, Performance 70, and Security 60. The weakest scores are telling. The site has no HSTS header and loads scripts and sets cookies without a consent prompt. G2 shows 4.5 stars from 13 reviews as of November 21, 2026, though the vendor's own pricing page displays a 4.6 badge, a small inconsistency worth noting.

## The risks, stated plainly

**The company structure is opaque.** The current terms of service name Hongkong Ziniao Technology Co., Limited as the counterparty, but the same document shows the previous entity was CYBER BYET PTE. LTD., a Singapore company. An operating entity that changed within the product's first year isn't disqualifying, but it's a fact you'd want to know. Several independent reviewers separately noted they could not identify the parent company, and no founder name is publicly documented, though one review site lists a person associated with the product's social account. Treat that as unconfirmed.

**The team's track record includes a shutdown with a refund dispute.** A predecessor product, RemoteSpace, shut down on August 31, 2025. Public AppSumo Q&A shows a buyer stating the promised refund never arrived, and the team's responses acknowledge the shutdown while disputing that characterization, saying a refund or migration was offered. There's also a dispute over how old plan tiers map to new ones. You can weigh who you believe, but the dispute itself is public and, as far as the record shows, unresolved.

**The independent review base is thin.** Trustpilot has around 4 reviews; G2 has 13. Neither number is statistically meaningful, so don't lean heavily on either. Product Hunt remains the strongest independent signal.

**The credit model charges for failure.** Every executed step bills credits whether it returns clean data or nothing at all. The official pricing page lists Bot Workflow steps at 3 credits each; an earlier AppSumo answer quoted 5 credits per step, so verify the rate that applies to your plan. Multiple AppSumo reviewers report the AI inventing fill values when fields come back empty, which means you can pay for a bad extraction and pay again for the rerun. Cross-check outputs against the source page, especially in the first weeks. Several reviewers also flag noticeable slowness on bulk jobs, so benchmark on a few thousand pages before committing to a large workload.

## Is it safe? The security and privacy findings

The most detailed hands-on examination available comes from GoLogin's blog, tested November 15–23, 2026 on CLI version 1.6.4. Important caveat: GoLogin sells a competing cloud browser, so discount their framing. The technical specifics, though, are concrete enough to verify yourself.

What they found:

- **Cookies are stored unencrypted.** Each local browser's cookies, values included, sit in a JSON file in the CLI's data directory. Anything on your machine that can read that directory can read your session cookies.
- **The browser runs Chromium 148 with its sandbox disabled.** That build went stable on May 5, 2026, while Chrome was already 10 versions newer at test time, and the docs don't say whether the build receives ongoing security patches. It launches with `--no-sandbox` and an open local CDP port.
- **Telemetry is on by default.** The CLI uploads every visited URL, query strings included, meaning session tokens embedded in URLs can reach BrowserAct's servers, along with scripts run through its `eval` command. Text typed into pages is redacted. Setting the environment variable `BROWSERACT_ANALYTICS_DISABLED=1` stops the uploads, and doing so is a reasonable default for anything touching authenticated pages.
- **Your local agents depend on their servers.** Each browser launch fetches fingerprint configuration from BrowserAct. When the server was unreachable in testing, the browser refused to start with `Error 239901: Network error`. If their API goes down, your scheduled jobs go down with it.
- **Sessions don't travel.** Login state and fingerprints persist only on the machine that created them. Move to a new container and you start fresh.

Separately, for a product marketing itself on stealth, nobody has published fingerprint leak-test results, and the fingerprint stack (canvas, WebGL, AudioContext, JA3/JA4 and the rest) is a black box with no per-signal configuration. The residential proxy provider is unnamed too. None of this makes the product unsafe to *try*, but it makes claims you can't independently check, so test against your actual targets.

One more thing that isn't a security issue but is your responsibility: built-in CAPTCHA solving and stealth fingerprinting put the legal and terms-of-service burden squarely on you. If a target site's terms forbid automated collection, this tool isn't appropriate for that site regardless of how well it works.

## How the money actually works

Everything draws on one shared credit pool: building and running bots, workflow steps, proxy traffic, and optional browsers. Credits reset monthly and unused ones expire at the reset, no rollover. That last point matters when you're sizing a plan.

Reference rates from the official pricing page: a simple bot costs roughly 300–500 credits to build and 10–20 per run; a complex one, 800–1,500 to build and 20–30 per run. The vendor's own worked example is a headphone price tracker that cost 320 credits to build and 20 per run afterward.

Here's what that means monthly. A daily price check on one site burns about 300–600 credits per month in runs alone, so Basic's 20,000 credits cover roughly 30–60 such daily bots before you've built any of them. Traffic is the cost that sneaks up on people: rotating residential traffic runs 5,000 credits per GB, which works out to $4.00–$7.25 per GB depending on your plan. A 10-minute local session pulling 0.2 GB of residential traffic per hour costs about $0.24 on Basic. A US static IP costs 4,000 credits per month ($3.20–$5.80 by plan), and each extra local browser adds 100 credits per month. Top-up packs run $1 per 1,000 credits.

Hard limits to plan around: a single cloud task maxes out at 7 hours, cloud concurrency ranges from 2 to 200 tasks by plan (2/10/20/40 on the four published tiers), and 8 concurrent local browsers consumed 6.8 GB of RAM in testing.

👉 [Check the current credit rates and plan prices](https://browseract.com/pricing?fpr=li-b77c3d) before you size a plan, since these numbers have already moved once this year.

## Plans and pricing (current as of December 2026)

| Plan | Monthly | Yearly (per month) | Monthly credits | Key limits | Link |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | — | 200 signup credits | 2 agent builds, 2 simultaneous tasks, 5 local browsers | [Start free](https://browseract.com/pricing?fpr=li-b77c3d) |
| Basic | $29 | $23 ($276/yr) | 20,000 | 10 tasks, up to 5 static proxies, 10 local browsers | [Get Basic](https://browseract.com/pricing?fpr=li-b77c3d) |
| Essential | $70 | $56 ($672/yr) | 50,000 | 20 tasks, up to 25 static proxies, 50 local browsers | [Get Essential](https://browseract.com/pricing?fpr=li-b77c3d) |
| Advanced | $120 | $96 ($1,152/yr) | 100,000 | 40 tasks, up to 50 static proxies, 100 local browsers | [Get Advanced](https://browseract.com/pricing?fpr=li-b77c3d) |

Three things the table can't show:

**The pricing has already changed once.** Third-party snapshots from October 2026 still listed Basic at $16 for 10,000 credits. By mid-November, two separate reviews and the current pricing page showed $29 for 20,000. The current numbers above match the official page, but treat the checkout page as the final word.

**Two higher tiers may exist.** A December 2026 hands-on review reported seeing Premium ($200) and Ultra ($400) tiers in the account dashboard. They weren't on the public pricing page when checked, so if you need that scale, ask support or look for a custom plan.

**Free daily credits are unclear.** Third-party sources quote 100, 500, and 1,000 free daily credits in direct contradiction of each other. What's confirmed: 200 signup credits, 2 free agent builds, and a 7-day free trial with credits on every paid plan. Yearly billing saves about 20% across tiers.

👉 [Start the 7-day free trial on any paid plan](https://browseract.com/pricing?fpr=li-b77c3d) and burn your own credits on your real targets before deciding.

## Who it fits, and who should pick something else

BrowserAct works best for three situations: non-developers who want a reusable scraper from a plain-English description; recurring price, stock, or listing monitoring piped into n8n, Make, or Zapier; and login-walled or verification-gated sites, where its remote-assist handoff (a live link lets a human clear a challenge, then the agent resumes from the same browser state) is genuinely uncommon in this category. Self-healing bots that re-find data after layout changes round it out.

It's the wrong choice if any of these apply to you:

- **You need a CDP endpoint.** BrowserAct doesn't expose a `wss://` CDP endpoint, so you can't connect existing Puppeteer or Playwright scripts to it. Teams that need that should look elsewhere.
- **You need a predictable scraping budget.** The multi-axis credit meter (steps plus gigabytes plus browsers) makes exact monthly costs hard to pin down, and credits don't roll over.
- **You want multi-account fingerprint browsing.** This is a scraping layer with one persistent identity per session, not a Multilogin-style anti-detect browser. Different category.

For comparison, on verified information only: Apify offers a much larger ready-made scraper store and full developer control, with a free plan including $5 of monthly usage and Starter at $19/month. Browserbase provides first-class CDP endpoints for AI-agent infrastructure. Browserless is more predictable per-second pricing for pure headless rendering. Browse AI does point-and-click robots with 5-minute monitoring, free 50 credits monthly, Personal at $19/month billed yearly, and its own 60-day refund guarantee (that refund policy belongs to Browse AI, not BrowserAct). Axiom.ai runs automation as a Chrome extension on your own machine with no concurrency limit and 2 free hours for new accounts.

## The AppSumo lifetime deal: worth the risk?

The LTD runs **$69–$579 one-time** across five tiers, with license activation required within 60 days of purchase and plan-name changes mapped to new tiers. AppSumo enforces the deal terms contractually, holds the funds, and provides a 60-day money-back window through its own platform, which is your protection layer if anything goes wrong.

The math is attractive only if the product survives, and the RemoteSpace history documented above is the honest reason to hesitate. If a lifetime tier costs roughly what two years of the discounted Basic subscription would, the subscription route gets you the 7-day trial and a smaller initial exposure. The LTD makes more sense if the tier you'd buy covers several years of your expected credit usage and you've already validated the product on your targets during the trial. Also note that BrowserAct's own refund terms aren't published anywhere I could verify, so the 7-day trial and AppSumo's 60-day window are the two confirmed exit ramps.

## The decision, by situation

- **Skeptical and want proof first:** use the free tier (200 credits, 2 builds) on your actual target site, hand-check every field and pagination break on the first runs, then decide.
- **Solo user with recurring monitoring needs:** Basic at $29, or $23/month on yearly billing. The 20,000 credits cover dozens of daily price-check bots.
- **Multiple bots or lots of static IPs:** Essential at $70, or Advanced at $120 if you're pushing toward 40 concurrent tasks.
- **Need CDP, tight budgets, or high-volume tabular scraping:** the alternatives listed above fit better; Apify for ecosystem, Browserbase for CDP, Browserless for predictable rendering costs.
- **Considering the lifetime deal:** only after the trial proves it on your targets, and with the RemoteSpace refund history in mind.

Before checkout, confirm three things on the official pages: the current price (it moved once already), the credits-per-step rate your plan uses, and the refund terms. If all three look right, the 7-day trial means your first real decision costs nothing.

👉 [Pick your plan on BrowserAct's pricing page](https://browseract.com/pricing?fpr=li-b77c3d)
