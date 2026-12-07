# Bolt.new Trustpilot: Why the Score Is 2.0/5, Is It Legit, and What Do 218 Reviews Actually Say? (Plans, Token Costs, Refund Rules)

Bolt.new holds **2.0 out of 5 on Trustpilot from 218 reviews**, with 78% of them one-star, when the profile was read on November 21, 2026. The same product scores **4.3/5 from 95 reviews on G2** and **4.4/5 from 47 reviews on Product Hunt**. Both numbers are real, and the gap between them is the useful part: the one-star reviews cluster around tokens burned while chasing bugs the AI introduced, crashes that lost work, and support that didn't answer. The people giving four and five stars mostly got a working prototype in an afternoon and never ran into those walls.

What follows is a breakdown of the actual complaints, the token billing mechanics that explain most of the anger, a 2026 data-training clause that barely shows up in review counts, and a plan-by-plan decision rule for Free, Pro, Teams, and Enterprise.

> **Quick pick before you read on.** Individuals should start on **Pro at $25/month for 10M tokens** — the Free plan's 300K daily cap disappears mid-debug and you can't attach a domain. Use **Free ($0, 1M tokens/month, 300K/day)** only to test the interface. Teams pay **$30 per member per month ($27 on annual)**, and each seat's tokens are separate, not pooled. Enterprise is custom-quoted and the only tier with audit logs, data governance, and dedicated infrastructure.
> 👉 [See Bolt.new's current plans and token allowances](https://bolt.cello.so/1jCAVtlxjfe)

## All four plans, current pricing

| Plan | Price | Monthly tokens | What changes | Get it |
| --- | --- | --- | --- | --- |
| **Free** | $0 | 700K... |  |  |

Correction — Free is 1M tokens a month with a 300K daily cap. Table below.

| Plan | Price | Monthly tokens | What changes | Get it |
| --- | --- | --- | --- | --- |
| **Free** | $0 | 1M, capped at 300K/day | Public and private projects, hosting on a bolt.host address, unlimited databases, up to 3 collaborators, Bolt branding on your site, no custom domain, 10MB uploads, 333K web requests | [Start on Free](https://bolt.cello.so/1jCAVtlxjfe) |
| **Pro** | $25/month billed monthly, about $18/month billed annually | Starts at 10M, no daily cap, unused tokens roll over | Custom domain, Bolt branding removed, 100MB uploads, 1M web requests, newest models, connectors and MCPs, unlimited collaborators, SEO boost | [Check Pro pricing](https://bolt.cello.so/1jCAVtlxjfe) |
| **Teams** | $30 per member/month, $27 on annual | Starts at 10M per member, not shared between seats | Everything in Pro plus centralized billing, SSO, team access management, admin controls, private NPM registries, design-system knowledge, priority support | [Compare Teams seats](https://bolt.cello.so/1jCAVtlxjfe) |
| **Enterprise** | Custom quote | Custom, priced by consumption | Audit logs, advanced security reviews, data governance and retention, dedicated infrastructure, 24/7 priority support, account manager, custom contracts and invoicing | [Request Enterprise pricing](https://bolt.cello.so/1jCAVtlxjfe) |

Two things sit outside that table. Bolt ran a research preview of **Bolt Forge**, an agent on open-source models (GLM 5.3, Kimi K3, DeepSeek v4 Pro), from September 14 to October 14, 2026; Pro users lost access when it ended. A **$9/month Lite plan** that keeps Forge only has appeared through a waitlist and isn't on the published pricing comparison, so treat it as unconfirmed until you see it in your own account.

## What the 218 Trustpilot reviews actually contain

The score has been sliding in a narrow band for months rather than collapsing. A May 28 snapshot covered 92 reviews; by October 26 it was 2.1/5 from 214 reviews, two days later 2.1/5 from 215, and on November 21 it reads 2.0/5 from 218. Cite the date whenever you quote it, because the page moves.

A category count across those 218 reviews puts roughly 13 complaints on tokens drained by failed or repeated attempts (including small edits), 9 on crashes, freezes and lost work, 6 on output quality, and 4 on support that never responded. Trustpilot's own summary of recent reviews describes the core pattern as tokens "consumed excessive tokens without properly resolving recurring software bugs."

The specific cases are more instructive than the averages:

- A Free-plan user asked Bolt to improve an existing single-file restaurant menu page with a detailed prompt. Bolt produced a plan, never rewrote `index.html`, the preview stayed empty, and tokens were spent on planning. Their conclusion: "Google Jules has been far more reliable for the same kind of HTML/UI tasks."
- A Pro user reported spending about 1.5M of a 10M allowance to build an app with two prompts, then roughly 8M more on fixes that never landed, ending with "zero results" after 24 hours. Their name for the product was "a Tokens Stealing Machine."
- Another user demanded an itemised account of roughly 212K tokens across nine questions, including whether the agent reprocessed the same files and whether unnecessary reasoning loops should be billed to the customer.

None of that is the whole picture. A 70-year-old reviewer wrote "At 70 years of age, Bolt has opened up a whole new world for me!" A team that had hired Laravel developers without getting their complex functionality built used Bolt to reach User Acceptance Testing. A six-to-nine-month user with more than seven GitHub repositories gave five stars with the caveat "not because they're perfect," and recommended version control, Plan Mode for beginners, and drawing a wireframe before prompting. One reviewer who shipped a usable proof of concept in about three days for roughly $200 was blunt about both sides: some of the most complex issues got solved, other times the same bug needed many prompts, API keys were exposed and had to be moved, and they wouldn't take an app past beta without penetration testing.

Two housekeeping notes on reading that page. The profile also carries two reviews about the ride-hailing company Bolt, which have nothing to do with this product and were excluded from the counts above. And Trustpilot flags that Bolt hasn't invited reviews recently, so the sample "may not be representative," and that it doesn't verify review content.

## Why G2 says 4.3 and Trustpilot says 2.0

Different samples, different moments. G2's own quarterly history shows 89 of its 95 reviews landing in Q3 2026 with a 4.4 average, after quarters with one to three reviews each, and 70% of G2 reviewers come from small businesses evaluating tools. Trustpilot collects people who already paid, hit a wall, and went looking for somewhere to say so. Neither platform is fabricated; they're measuring different populations.

What does hold up across both is the cost complaint. G2 reviewers like the speed and the integrated hosting, then mention token limits as the weak point: "When you have little experience, you tend to make several changes, and they all require tokens." Product Hunt reviewers, at 4.4/5 from 47 reviews, most often flag unpredictable token use as well.

## Why fixing a bug costs more than building the page

Bolt's help center explains the mechanic that generates most one-star reviews. Work is metered in tokens: the agent spends them reading your prompt, reading and syncing project files, planning, and writing code. There is no published per-prompt figure, and **most usage comes from reading and syncing project files**, so the bigger the project gets, the more every single message costs. Publishing itself uses no tokens.

That inverts the intuition most people bring from other tools. The first prompt on an empty project is cheap. The twentieth prompt on a project with forty files, aimed at a bug in authentication or a payment webhook, is expensive, and it gets more expensive every time it fails and you try again. It also explains why reviewers describe a small edit eating a large chunk of their allowance.

The allowances and rules around them:

- **Free** resets daily at 300K and monthly at 1M. **Pro** starts at 10M a month with no daily cap. **Teams** gives each seat its own 10M starting allowance, and Bolt's documentation is explicit that tokens are not shared, so one heavy builder can run dry while a colleague's sits idle.
- **Rollover** applies to paid plans: unused tokens stay valid for two months from the start of the billing cycle and are spent first in, first out.
- **Reload tokens** can only be bought on the highest monthly Pro tier or an annual Pro plan. Mid-tier subscribers cannot top up and have to upgrade.
- **Hosting is a separate limit.** Free gets 10MB uploads and 333K web requests a month, Pro gets 100MB and 1M. Exceed it and your published site stops being publicly served until the next cycle, regardless of how many tokens you have left.

Practical consequence: keep projects split into smaller ones, and make trivial changes yourself. Edits made by hand in Code view don't consume tokens, which makes a typo or a colour fix the cheapest saving available.

## The clause that matters more than the score

Since **October 7, 2026**, StackBlitz's privacy policy allows Bolt prompts, outputs, and project files to be used for training models and licensed to other AI developers as a de-identified dataset, unless you opt out in account settings. Accounts in the EEA, UK, and Switzerland are excluded by default, and organisation accounts are excluded unless an administrator turns it on. A Model training toggle appeared in settings during the week of October 5–11, on by default outside those regions.

Forge carries a stricter version of the same trade: using it requires agreeing that your prompts help train open-source models, and Bolt doesn't offer Forge on Teams or Enterprise at all.

The compliance picture is narrower than the marketing suggests. SOC 2, GDPR, and ISO 27001 appear across all four tiers on the pricing comparison. Audit logs, advanced security reviews, data governance and retention controls, dedicated infrastructure, and a named account manager are Enterprise-only. SSO, which some earlier write-ups place at Enterprise, is listed as included on Teams as well.

If you're buying for a company with sensitive code, that section decides more than any review score. If you're buying for yourself, it's a settings switch you should find before your first prompt.

## Refunds, cancellation, and what happens to unused tokens

Bolt's terms state that subscription fees and AI usage are non-refundable, except where the law requires otherwise. Annual plans renew automatically, so a card you forgot about keeps charging.

To cancel, go to your account or workspace name in the sidebar, then Subscription, Billing & usage, Cancel subscription. The plan and its tokens stay active until the end of the billing period. After that the account drops to Free limits and the allocated tokens are gone; unused rollover tokens come back if you resubscribe later.

If a monthly bill you can stop at any time matters more than a discount, stay on monthly Pro until you've shipped something you'd show a customer.
👉 [Start with monthly Pro and keep the exit open](https://bolt.cello.so/1jCAVtlxjfe)

## Who Bolt.new suits, and who should walk away

It suits developers and technical founders who want an editable full-stack prototype in the browser, with hosting, a database, authentication, file storage, and Stripe payments in the same place. It suits people who keep scope contained, commit to GitHub (sync is supported), and accept that the agent needs a plan before it needs a prompt. It also suits anyone who wants to own the code: Bolt's terms leave the output yours, commercial use included.

It doesn't suit anyone who needs a predictable monthly cost on a long debugging project, since cost per message rises with the codebase. It doesn't suit anyone who needs fast human support on a $25 plan; Pro gets email support, Teams gets priority, and only Enterprise gets 24/7 coverage. It doesn't suit companies that need audit logs or data-retention controls without buying Enterprise. And it doesn't suit people expecting a drag-and-drop no-code editor, because this is a chat that writes and runs code.

Among alternatives, Lovable is aimed at teams building polished web apps without per-seat pricing, Replit bundles a full code workspace with an agent, v0 and Base44 target fast front-end and app generation, and Emergent handles web and mobile from one chat. Each has its own token or credit model and its own limits; none of them removes the underlying problem of an agent burning budget on its own mistakes.

## FAQ

**Is Bolt.new legit?**
Yes. It's built by StackBlitz, a San Francisco company led by CEO Eric Simons that raised a $105.5M Series B in January 2025, per Sacra. It publishes terms, a help center, and a pricing page, and lists Accenture, Shopify, and Google among its customers. A 2.0 Trustpilot score is a satisfaction signal, not evidence of fraud.

**Is the Trustpilot score fake?**
There's no evidence of that. Trustpilot doesn't verify reviews and notes that Bolt hasn't invited any recently, so the sample skews toward people with a complaint. Two reviews on the profile belong to the unrelated ride-hailing company Bolt. Read the substance of individual reviews rather than the average.

**Can I get a refund?**
Subscription fees and AI usage are non-refundable except where law requires. Annual plans auto-renew, so cancel before the renewal date if you don't intend to continue.

**What happens when my tokens run out?**
On Pro you wait for the monthly reset, upgrade, or buy reload tokens if you're on the top monthly tier or an annual plan. On Free you're capped at 300K a day and 1M a month with no top-up option.

**Does Bolt.new train on my code?**
By default outside the EEA, UK, and Switzerland, yes, since October 7, 2026, unless you turn it off in account settings. Organisation accounts are excluded unless an admin enables it.

**Is there a free plan or a free trial?**
There's a permanent Free plan at $0 with 1M tokens a month and a 300K daily cap. Bolt's pricing page lists that plan rather than a timed trial.

## Before you pay

Match the plan to the job. Testing whether the interface suits you: Free, and accept the daily cap. Building one real project you intend to ship: monthly Pro at $25, with GitHub connected from day one so a bad session is recoverable. Three or more people building together: Teams at $27–30 per seat, budgeted per person rather than as a shared pool. Needing SSO plus audit logs, data governance, or dedicated infrastructure: Enterprise, and get the quote before you get attached to the workflow.

Two checks worth doing first. Estimate how large your project will grow before you start, because every message gets more expensive as the file count rises and that's where most of the one-star stories begin. Then open your account settings and decide what happens to your prompts and project files, since the default outside Europe is that they can be used for training.
👉 [Check Bolt.new's current plans, token allowances, and start on Pro](https://bolt.cello.so/1jCAVtlxjfe)
