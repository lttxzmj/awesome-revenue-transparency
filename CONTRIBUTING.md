# Contributing

Thanks for helping keep this list checkable. There is exactly one hard rule:

> **The revenue figure must be published by the company itself and reachable at a URL today.**

Everything below follows from that.

## What qualifies

An entry qualifies if a page under the company's control states a revenue figure. That includes:

- a live metrics or "open startup" page on the company's own domain;
- a figure computed from the company's real payment records by a provider holding read-only API access (for example a Stripe-connected verification service);
- a blog post, annual review, or changelog in which the company or founder states a figure **for a stated period**.

## What does not qualify

- **Third-party estimates.** Analyst models and market-intelligence estimates are not disclosures, no matter how well sourced.
- **Press paraphrase.** If the only trace is a journalist reporting a number, the company has not published it.
- **Undated figures.** "Around $2M ARR" with no period attached cannot be verified or aged.
- **Private or gated sources.** Paywalled, login-walled, or DM-only figures are not public.
- **Revenue ranges invented to fill the row.** If you cannot find the number, leave the row out.

## How to add an entry

1. Pick the tier that matches the source:
   - **Live public dashboards** — continuously updated page on the company's domain.
   - **Payment-provider verified** — computed from real payment records by a third party with read-only access.
   - **Founder-published milestones** — a specific figure for a specific date.
2. Add one line in that section, alphabetically where it fits naturally:

   ```markdown
   - **[Company](https://source-url)** — figure exactly as published, with any units and period. Read YYYY-MM-DD. [Audit](optional-link)
   ```

3. Quote the figure **as published**. Do not convert currencies, annualize an MRR, or round. If the company says "$48.9k MRR", write that, not "$587k ARR" — unless the company itself also states the ARR.
4. Put the date **you personally opened the page** in `Read YYYY-MM-DD`. Not the publication date of the post, not today's date by habit.
5. In the pull request description, paste the sentence from the source that contains the figure. This makes review a ten-second job.

## Review

Maintainers open the source URL and look for the figure. If it is there, the PR merges. If the URL 404s, the figure is absent, or the number has been reshaped on the way into the list, the PR is closed with the reason stated.

Re-checks happen periodically. Entries whose sources die are removed rather than quietly left to rot.

## Corrections

Spotted a stale number or a dead link? Open an issue with the URL and what you saw. Corrections are as valuable as additions — more, honestly, since a wrong number here undermines the whole point of the list.
