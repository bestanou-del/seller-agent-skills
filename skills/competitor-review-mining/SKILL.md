---
name: competitor-review-mining
description: Mine competitors' public reviews to build a better product. Use when the user asks what buyers complain about, how to beat competitors, or to analyze reviews/ratings — e.g. "read the negative reviews of these listings", "why are buyers unhappy with competitors", "شنو كيعيبوا الناس على المنافسين", "analyse les avis négatifs des concurrents". Works for Etsy, Amazon, app stores, marketplaces, and any public review pages the user provides.
---

# Competitor Review Mining

Turn competitors' public reviews into a decision-ready fix list: what buyers repeatedly complain about, what they praise, and the specific changes that make the user's product visibly better — not a copy.

## Guardrails

1. **Public reviews only.** Read reviews the site shows publicly or that the user pastes/screenshots. Never bypass logins, paywalls, or anti-bot protections to reach reviews, and respect site terms and `robots.txt` if collecting at scale.
2. **No personal data.** Do not record reviewer names, profile links, locations, or photos. Quote complaints anonymously and briefly; paraphrase rather than copying long review text.
3. **Learn, do not clone.** The output is a list of problems to fix and gaps to fill — never instructions to copy a competitor's text, images, design, or product.
4. **No fake anything.** Never suggest fake reviews, review manipulation, or disparaging competitors publicly.
5. **Evidence over vibes.** Every claim in the report must trace to reviews actually read. State how many reviews, from which listings, and over what date range. If only a sample was read, say so and give the sample size.

## Inputs to ask (before starting)

- **Competitor listings/products**: links, names, or screenshots; 3–5 direct competitors is a good start.
- **The user's product** (or planned product): what it is, price range, target buyer, languages/markets.
- **Decision to make**: improve an existing product, design a new one, set a price, or write listing copy that answers objections.
- **Scope**: how many reviews per competitor (e.g. all 1–3 star reviews, or the latest 100), and any date cutoff.

## Workflow

1. **Collect.** For each competitor, gather public reviews with star rating and date. Prioritize 1–3 star reviews for complaints and 5 star reviews for praised features. Note the total review count and average rating per competitor.
2. **Tag complaints.** Group negative points into themes (quality, size/fit, print clarity, missing instructions, delivery, price/value, durability, confusing use…). Count how many reviews mention each theme; keep one short anonymous example quote per theme.
3. **Tag praise.** Do the same for what buyers love — these are table stakes the user's product must match, not optional extras.
4. **Spot unmet needs.** Look for requests buyers make that no competitor satisfies ("wish it came in…", "would pay more if…"), and questions buyers ask repeatedly (these become FAQ entries).
5. **Rank the fix list.** Order fixes by frequency × severity × ease: a complaint in 30% of reviews that is cheap to fix beats a rare, expensive one. For each fix, state the concrete product change (e.g. "add a worked example on page 2", "print at 300 dpi and say so in the listing").
6. **Translate into listing copy.** For the top 3 fixes, draft the exact listing sentence that proves the fix to a buyer comparing options — honest claims only, based on what the user's product actually does.
7. **Price signal.** Note where buyers call competitors overpriced or good value, and what price the evidence supports for a product with the fixes applied. Present it as a range with reasoning, not a guarantee.

## Output format

A short report (Markdown table friendly) with:

1. **Scope line**: competitors, reviews read per competitor, date range, star distribution.
2. **Complaint themes table**: theme | mentions | % of negative reviews | example (anonymous, short) | fix.
3. **Praise themes table**: theme | mentions | must-match implication.
4. **Ranked fix list**: fix, why (evidence), effort (low/medium/high), expected buyer-visible difference.
5. **Listing lines**: 3 ready-to-use sentences answering the top objections.
6. **Open questions**: anything the reviews cannot answer (e.g. true return rate) — never fill gaps with guesses.

## Quality checks

- [ ] Counts are real: theme mentions sum sensibly against reviews read.
- [ ] Every theme has at least one concrete, anonymous example.
- [ ] Fixes are specific product changes, not "improve quality".
- [ ] No reviewer identities, no long copied review text, no competitor copy/images reused.
- [ ] Claims about the user's product match what it actually is; unbuilt fixes are marked as planned, not present.
- [ ] Limitations stated: sample size, platform bias (unhappy buyers review more), date range.

## Never do

- Never scrape reviews behind logins/paywalls or evade bot detection.
- Never store or publish reviewer personal data.
- Never recommend copying a competitor's product, text, or images.
- Never invent review counts, percentages, or quotes.
- Never promise sales results; reviews show problems and demand signals, not guaranteed revenue.
