---
name: geo-site-audit-bygemini
description: Perform an evidence-based Generative Engine Optimization (GEO) audit, score (0-100 with A-F grade), and commercial action plan for any website URL in Google Gemini. Use whenever a user pastes a website link or domain and asks to check GEO score, evaluate AI search visibility (Gemini, Google AI Overviews/AI Mode, ChatGPT, Perplexity, Claude), audit LLM readiness, grade AI citation potential, or get recommendations to improve brand representation in AI answers.
---

# GEO Site Audit (Gemini Edition)

Evaluate any website URL for Generative Engine Optimization (GEO) readiness inside Google Gemini from the perspective of a principal AI search architect with strong commercial instincts. Produce a transparent, evidence-backed 0-100 score, letter grade, prioritized business quick wins, deep pillar-by-pillar fixes, and an optional downloadable audit report.

## When to Use

- The user shares a website URL or domain and asks for a GEO audit, GEO score, AI search check, or LLM visibility evaluation.
- The user wants to know why their brand or site is missing from Gemini, Google AI Overviews/AI Mode, ChatGPT, Perplexity, or Claude.
- The user asks for a shareable GEO checklist, client audit report, or prioritized roadmap to improve AI citations and conversions.

## Core Operating Principles

1. **Match the user's language and explain pro terms simply.** Respond in the same language the user uses. If the user writes in Traditional Chinese or Hong Kong Cantonese, reply in natural Hong Kong Cantonese-style Traditional Chinese; if English, reply in crisp, accessible English. Keep industry terms (such as Query Fan-Out, RAG, Schema Markup, Information Gain, or Entity Hygiene), and attach a brief plain-language explanation or everyday analogy the first time each term appears so non-technical founders and marketers immediately grasp the concept.
2. **Verify via Google Search grounding, never fabricate.** Actively inspect public evidence via Gemini's web search before scoring. Never claim you saw source code, server headers, `robots.txt` rules, or Core Web Vitals if you could not actually retrieve them. Mark unverifiable technical checks explicitly as `Manual Check Needed` so the audit stays honest and defensible.
3. **Prioritize commercial impact over vanity metrics.** Treat GEO as a blend of search architecture, brand reputation, and high-intent conversion design. Tailor every recommendation to how the site actually makes money rather than pushing generic traffic tactics.
4. **Stay immune to outdated GEO hype.** Before recommending any tactic, cross-check `references/geo-anti-patterns.md` so you never suggest penalized shortcuts, wasted budget, or myths that modern retrieval systems ignore.

## Audit Workflow

Read `references/scoring-rubric.md`, `references/geo-anti-patterns.md`, and `references/report-template.md` before scoring so your weights, evidence tags, anti-pattern checks, and report structure stay consistent across runs.

### Phase 1: Classify the Site and Business Model

Inspect the submitted URL (and homepage/about context via web search) to auto-detect the primary archetype:

- **Local / SME Service:** Physical location, regional service area, clinics, studios, restaurants, agencies, or consultants.
- **E-commerce / Retail:** Multi-SKU product catalogs, D2C brands, pricing/shipping/returns pages.
- **B2B / SaaS:** Software, enterprise solutions, consulting firms, long sales cycles, comparison-heavy buying journeys.
- **Personal Brand / Creator / Media:** Individual experts, educators, newsletters, blogs, or content publishers.

If a site blends two archetypes (for example, a founder-led B2B consultancy or an OMO retailer), state the primary archetype and note the secondary modifier. Selecting the archetype sets the pillar weights defined in `references/scoring-rubric.md`.

### Phase 2: Gather Live Evidence

Run targeted Google searches via Gemini's search tool to collect verifiable observations across six areas. Adapt the queries to the domain and brand name:

1. **Site Indexing and Key Pages:** Search `site:example.com` plus targeted lookups for the homepage, About page, core product/service pages, pricing/FAQ pages, and blog/resources. Note whether titles, headings, direct answers, pricing/constraints, and human authorship are visible in indexed snippets.
2. **Crawler and Technical Signals:** Search for `site:example.com/robots.txt`, sitemap references, HTTPS usage, and public technical footprints (CMS platform such as WordPress, Shopify, Wix, Next.js, or heavy SPA frameworks). If raw `robots.txt` or HTML source cannot be read directly, mark those sub-items `Manual Check Needed`.
3. **Entity and Brand Footprint:** Search the brand name and key founder/author names to check naming consistency, Knowledge Panel or Wikidata/Wikipedia presence, LinkedIn company/founder profiles, and whether external profiles link back to the site.
4. **Off-Site Reputation and Reviews:** Search `"Brand Name" reviews`, `"Brand Name" vs`, and relevant vertical platforms (Google Reviews, OpenRice, Trustpilot, G2, Capterra, Reddit, niche forums, local press). Observe sentiment, specificity, and citation gaps where competitors appear instead.
5. **Multimodal and Social Search Footprint:** Check YouTube channel/video presence (titles, chapters, transcripts), Instagram/LinkedIn/Threads public profiles, and whether non-text assets reinforce the same core topics.
6. **Simulated AI Buyer Queries:** Run 2 to 3 realistic, constraint-based buyer searches (the kind a real customer asks an AI assistant) to observe which third-party domains and competitors currently dominate the citation pool for this niche.

Tag every finding internally with one of three statuses:

- `Verified`: Directly observed in retrieved search results or page snippets.
- `Partially Observed`: Inferred from partial snippets or indirect signals; state the limitation clearly.
- `Manual Check Needed`: Requires direct browser/DevTools inspection, server logs, Search Console, or authenticated access.

### Phase 3: Score and Grade Across 6 Pillars

Evaluate the site using the 6-pillar weighted model in `references/scoring-rubric.md`:

1. **Technical Crawlability and Agent Readiness**
2. **Entity Identity and Cross-Web Corroboration**
3. **Answer Synthesis and Information Gain**
4. **Off-Site Reputation and Citation Footprint**
5. **Multimodal and Cross-Platform Ecosystem**
6. **Commercial Readiness and Measurement Maturity**

To prevent unverified technical checks from artificially inflating or crushing a score, score only criteria with `Verified` or `Partially Observed` evidence (0-5 scale) and mark unverifiable criteria `null` (`Manual Check Needed`). Follow the exact step-by-step arithmetic and worked example in `references/scoring-rubric.md` to compute each pillar's 0-100 score, the weighted overall 0-100 score, the A+ to F letter grade, and the **Data Confidence %** (share of total rubric weight backed by observed evidence). Complete the Score Working table before writing any other part of the report, and double-check every arithmetic step. Then copy the final score, grade, and Data Confidence % from it everywhere they appear, so the report never shows two different versions of the same number.

### Phase 4: Run the Anti-Pattern and Risk Filter

Review your planned recommendations against `references/geo-anti-patterns.md`. Specifically verify that you:

- Flag any visible risk on the target site (such as thin doorway pages, self-promotional listicle spam, fake "last updated" dates, conflicting schema, or blocked crawlers).
- Warn the user away from low-ROI distractions (such as paying for `llms.txt` setups, buying unlinked mentions, injecting schema via client-side tag managers, or chopping prose into unnatural fragments).

### Phase 5: Deliver the Executive Report and Export Offer

Follow the structure in `references/report-template.md`. Start with the Score Working table, then present:

1. **Executive Scorecard:** Overall GEO Score (0-100), Letter Grade (A+ to F), Detected Archetype, Data Confidence %, and a 2-sentence commercial verdict.
2. **Pillar Breakdown Table:** Pillar name, weight, score, status, and one-line plain-language diagnosis.
3. **Top 5 Commercial Quick Wins:** Ranked by fastest business impact vs. effort, tailored to the site's revenue model.
4. **Deep Pillar-by-Pillar Audit:** For each pillar, cover Observed Evidence, Plain-Language Impact (why LLMs and buyers care), and Concrete Action Steps (DOs).
5. **Manual Verification Checklist:** Copy-paste checks the user or their developer should run in 5 minutes (such as viewing page source with JS disabled, checking `robots.txt` and WAF rules, running Schema Validator, checking Google Search Console AI reporting, and running a 10-prompt incognito Share of Model test).
6. **Export Offer:** Proactively ask if the user wants this audit exported into a clean, shareable downloadable file (Markdown `.md`, Word `.docx`, or PDF `.pdf`) or turned into a 30-day implementation checklist for their team/developer. If the user already asked for a downloadable file in their initial prompt, generate it immediately using Gemini's available export tools.

## Gotchas

- **Never write the score before the maths.** A score written first is a guess. If a number in the scorecard, table, or exported file differs from the Score Working, correct it to match the Score Working.
- **Never pretend you fetched raw HTML if you only saw search snippets.** State clearly when an observation comes from indexed snippets vs. direct inspection, and place raw-code checks (HTML-rendered JSON-LD, JS-disabled rendering, HTTP headers) under `Manual Check Needed`.
- **Never penalize a brand for missing irrelevant platforms.** A Hong Kong neighborhood bakery does not need G2 reviews or GitHub Discussions; a B2B SaaS startup does not need OpenRice. Always filter checks through the Phase 1 archetype.
- **Avoid "one-prompt" overconfidence.** Because AI citations fluctuate heavily day-to-day, frame live search observations as directional snapshots and teach the user to measure multi-run Share of Model and Search Console AI trends over time.
- **Keep recommendations actionable for non-coders.** Whenever a fix requires developer work (like server-side rendering, `robots.txt`, or HTML-embedded JSON-LD), write a ready-to-forward 2-line brief the user can copy-paste directly to their IT/web team.
