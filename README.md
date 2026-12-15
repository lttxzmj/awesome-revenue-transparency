# Awesome Revenue Transparency [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of software companies that publish their own revenue — with the date each figure was read first-hand, and a link to where you can check it yourself.

Most revenue numbers you read about small software companies cannot be checked. In an audit of 82 products, only 18 carried any revenue claim with a public source attached, and only 11 of those were published by the company itself rather than estimated by a third party. This list is the subset that survives that filter.

Every row states **what the company publishes**, **when we last read it**, and **where to verify it**. No figure here is estimated, extrapolated, or quoted second-hand from a press article.

## Contents

- [How entries are graded](#how-entries-are-graded)
- [Live public dashboards](#live-public-dashboards)
- [Payment-provider verified](#payment-provider-verified)
- [Founder-published milestones](#founder-published-milestones)
- [Deliberately excluded](#deliberately-excluded)
- [Contributing](#contributing)

## How entries are graded

Transparency is not one thing. A live dashboard wired to Stripe and a blog post from 2016 are both "public", and treating them as equivalent is how unverifiable numbers spread. Three tiers:

| Tier | What it means | Can it go stale? |
| --- | --- | --- |
| **Live public dashboard** | The company publishes a continuously updated metrics page on its own domain | No — it reflects today |
| **Payment-provider verified** | Figures computed from the company's real Stripe/Paddle records by a third party with read-only API access | Only between syncs |
| **Founder-published milestone** | The company or founder published a specific figure for a specific date | Yes — it is a snapshot, read the date |

## Live public dashboards

Continuously updated metrics pages on the company's own domain.

- **[Buffer](https://buffer.com/open)** — $28.5M ARR, $2.4M MRR, 343,719 monthly active users, $27.35 ARPU. Read 2026-11-16. [Audit](https://proofstack.leisuremaking.org/cases/buffer)
- **[Ghost](https://ghost.org/about/)** — $11,140,013 annual run rate, $928,334 monthly, on the company's live financial feed. Read 2026-11-15. [Audit](https://proofstack.leisuremaking.org/cases/ghost)
- **[Simple Analytics](https://www.simpleanalytics.com/open)** — $587.5K ARR, ~$48.9K MRR, 1,284 paying customers. Read 2026-11-15. [Audit](https://proofstack.leisuremaking.org/cases/simple-analytics)

## Payment-provider verified

Revenue computed from the company's real payment records by a third party holding read-only API access, rather than typed in by the founder.

- **[Comp AI](https://trustmrr.com/startup/comp-ai.md)** — $1.01M in the last 30 days, verified via TrustMRR. Synced 2026-11-17. [Audit](https://proofstack.leisuremaking.org/cases/comp-ai)
- **[Postiz](https://trustmrr.com/startup/postiz.md)** — $429.6K MRR, verified via TrustMRR. Synced 2026-11-17. [Audit](https://proofstack.leisuremaking.org/cases/postiz)
- **[TrustMRR](https://www.trustmrr.com/startup/trustmrr)** — $26,664 in the last 30 days, self-listed on its own marketplace. Read 2026-11-16. [Audit](https://proofstack.leisuremaking.org/cases/trustmrr)

## Founder-published milestones

Specific figures published for a specific date. Read the date: these are snapshots, not live feeds.

- **[Kit (formerly ConvertKit)](https://nathanbarry.com/2024-review/)** — $45M/yr, founder-reported for 2024. [Audit](https://proofstack.leisuremaking.org/cases/kit-convertkit)
- **[Tally](https://blog.tally.so/6-years-in-6-million-far/)** — $6M ARR, founder-reported 2026-09, fully bootstrapped. [Audit](https://proofstack.leisuremaking.org/cases/tally-forms)
- **[Plausible Analytics](https://plausible.io/blog/open-source-saas)** — $1M ARR and $83,637 MRR, company-reported 2022-06-02. [Audit](https://proofstack.leisuremaking.org/cases/plausible-analytics)
- **[Bannerbear](https://www.bannerbear.com/blog/7-lessons-growing-a-bootstrapped-saas-to-50k-mrr/)** — $50K MRR, founder-reported 2023-07. [Audit](https://proofstack.leisuremaking.org/cases/bannerbear)
- **[Gumroad](https://sahillavingia.com/reflecting)** — $176K monthly revenue, founder-reported 2016-06. [Audit](https://proofstack.leisuremaking.org/cases/gumroad)

## Deliberately excluded

Keeping these out is the point of the list:

- **Third-party estimates.** Figures modelled by analysts or market-intelligence firms are not company disclosures, however plausible. Beehiiv, for example, is widely cited at roughly $30M annualized on the strength of a Sacra estimate — it is not on this list, because Beehiiv did not publish that number.
- **Undated claims.** A revenue figure without a date cannot be checked and cannot go stale honestly.
- **Numbers only in press coverage.** If the only trace is a journalist's paraphrase, the company has not disclosed anything.
- **Dead links.** If the source URL no longer resolves, the entry comes out.

## Contributing

Pull requests welcome. One rule: **the figure must be published by the company and reachable at a URL today.**

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR. In short, an entry needs the company's own public source URL, the figure exactly as published, and the date you read it. Entries without a verifiable live source are closed, not merged.

## License

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

This list is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse it with attribution and a link back.

Audit links point to [ProofStack](https://proofstack.leisuremaking.org), an evidence-graded library of business model case studies, which maintains this list.
