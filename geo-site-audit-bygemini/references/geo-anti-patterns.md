# GEO Anti-Patterns and Myth Guardrails

Apply these evidence-based guardrails during Phase 4 of every audit. Flag these issues when spotted on the target website, and never recommend outdated or risky shortcuts.

## 1. Technical Anti-Patterns

- **Injecting Schema via Client-Side Tag Managers (for example, GTM):** Many non-Google AI crawlers inspect only the initial raw HTML payload and do not execute client-side JavaScript. Recommend embedding JSON-LD directly in the server-rendered HTML `<head>` instead.
- **Duplicate or Conflicting Schema Markup:** Running an SEO plugin (such as Yoast or Rank Math) while also pasting manual JSON-LD often creates competing Organization or Person entities. Always audit existing output first and unify entities with a single consistent `@id`.
- **Schema Stuffing:** Marking up reviews, credentials, or FAQs in JSON-LD that are not visibly rendered on the page violates search guidelines and erodes trust.
- **Treating `llms.txt` as a Ranking Lever:** Major search and AI platforms have not confirmed third-party `llms.txt` as a search ranking or citation factor. Treat it only as an optional, low-effort index for developer documentation or autonomous coding agents, never as a high-priority paid project.
- **Over-Blocking Bot Traffic on Commercial Pages:** Default security/WAF rules that indiscriminately block all AI user-agents can cut off real-time search retrieval and AI shopping agents. Distinguish between model-training bots (which a business may choose to restrict) and real-time search/user-action agents (which drive discovery and purchases).
- **Locking Core Value Inside Gated PDFs Only:** Public PDFs can be read by major engines, but complex multi-column layouts frequently break parsing. Keep primary answers and comparison tables in clean HTML, and offer PDFs as optional downloads.

## 2. Content and Editorial Anti-Patterns

- **Self-Promotional "Best Of" Listicles Ranking Yourself #1:** Mass-publishing biased roundup posts that place your own brand first has become a primary target of search spam enforcement, dragging down both organic rankings and downstream AI citations. Recommend balanced, criteria-driven comparisons with verifiable constraints instead.
- **Artificial Date Freshening (Date Spam):** Changing a page's "Last Updated" date every 90 days after trivial wording tweaks triggers trust penalties when crawlers compare historical snapshots. Update timestamps only when facts, pricing, regulations, or data genuinely change.
- **Robotic "Chunk Chopping":** Forcing every paragraph into disconnected 70-to-150-word blocks destroys human readability. Modern language models parse full-document context well; prioritize clear logical flow, descriptive headings, and natural scannability.
- **Superficial Author Bio Decoration:** Adding a decorative author box or claiming expertise on-site means little if the person has zero verifiable external footprint. Real author authority comes from cross-web consistency and recognized work, not a standalone HTML box.
- **Assuming AI-Assisted Drafting Causes Automatic Penalties:** Retrieval and ranking systems do not penalize AI assistance by default; they penalize unoriginal, mass-produced commodity content lacking information gain. Encourage combining proprietary experience, data, and clear human editorial judgment with AI drafting efficiency.

## 3. Off-Site and Measurement Anti-Patterns

- **One-Way `sameAs` Claims:** Pointing `sameAs` links from a website to external profiles works best with bidirectional verification, where official external profiles (LinkedIn, YouTube, directories, press) also link back to the canonical website with matching identity details.
- **Paid Mention Schemes and Mass-Syndicated PR Wires:** Paying for artificial brand mentions risks anti-spam enforcement, and identical press releases copied across hundreds of low-trust aggregator sites are heavily discounted by AI models. Focus on genuine editorial coverage, partner collaborations, and authentic customer reviews.
- **Single-Platform Dependency:** Betting an entire visibility strategy on one community platform (such as Reddit alone) or one social channel exposes the brand to sudden licensing or algorithm shifts. Diversify across owned HTML assets, video, reviews, and authoritative third-party sites.
- **Single-Screenshot Vanity Reporting:** Because AI citation sets show high day-to-day churn, a single prompt screenshot is unreliable proof of success. Recommend tracking multi-run Share of Model across 20 to 30 buyer prompts monthly, paired with official Search Console AI metrics and self-reported customer attribution.
- **Over-Promising Universal AI Conversion Multipliers:** High-consideration B2B and service inquiries from AI often convert strongly, whereas broad retail/e-commerce studies show mixed conversion performance relative to classic organic search. Always frame GEO ROI realistically around the client's specific business model and sales cycle.
