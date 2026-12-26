# GEO Site Audit Scoring Rubric

Use this rubric to calculate an evidence-based 0-100 GEO score, letter grade, and Data Confidence percentage. Every criterion is scored from **0 to 5** when evidence is observed, or marked `null` (`Manual Check Needed`) when it cannot be verified from public signals.

## 1. Site Archetype Weight Profiles

Select the weight profile matching the site's primary business model from Phase 1. Total weight always equals 100.

| Pillar | Local / SME | E-commerce / Retail | B2B / SaaS | Creator / Personal Brand |
| :--- | :---: | :---: | :---: | :---: |
| 1. Technical Crawlability and Agent Readiness | 15 | 25 | 20 | 15 |
| 2. Entity Identity and Cross-Web Corroboration | 25 | 15 | 20 | 25 |
| 3. Answer Synthesis and Information Gain | 15 | 20 | 25 | 25 |
| 4. Off-Site Reputation and Citation Footprint | 25 | 20 | 20 | 15 |
| 5. Multimodal and Cross-Platform Ecosystem | 10 | 10 | 5 | 15 |
| 6. Commercial Readiness and Measurement Maturity | 10 | 10 | 10 | 5 |
| **Total** | **100** | **100** | **100** | **100** |

## 2. Criterion-Level Scoring Scale (0 to 5)

- **5 (Best-in-Class):** Clear, verifiable excellence; strong competitive moat for AI retrieval and citation.
- **4 (Strong):** Solid implementation with only minor gaps or optimization headroom.
- **3 (Functional Baseline):** Meets standard web hygiene, but lacks distinctive GEO signals to beat competitors.
- **2 (Weak / Fragmented):** Noticeable gaps, generic content, or inconsistent entity/reputation signals.
- **1 (Critical Gap):** Severe omission or structural blocker hurting AI discovery or trust.
- **0 (Blocked / Harmful):** Actively blocked from crawling, major misinformation/negative sentiment, or spam-penalty risk.
- **`null` (Manual Check Needed):** Cannot be verified safely from public search data. Excluded from denominator and tracked in Data Confidence %.

## 3. Pillar Criteria Definitions

### Pillar 1: Technical Crawlability and Agent Readiness (4 items)

- **1.1 Crawler Access and Index Hygiene:** Pages appear cleanly indexed across search engines; no obvious accidental blocking of legitimate search or AI discovery crawlers in `robots.txt` or firewall rules.
- **1.2 HTML-First Renderability:** Core text, pricing, and links appear to render in initial HTML rather than hidden solely behind client-side JavaScript, intrusive pop-ups, or locked PDFs.
- **1.3 Clean Site Hierarchy and Semantic URLs:** Descriptive, human-readable URL paths, flat navigation, logical topic organization, and clear internal linking.
- **1.4 Performance and Agent-Friendly Structure:** Fast mobile/desktop experience, clean HTTPS security, and accessible native HTML forms/tables that both humans and AI agents can parse reliably.

### Pillar 2: Entity Identity and Cross-Web Corroboration (3 items)

- **2.1 Naming and NAP Consistency:** Brand name, founder/author names, service categories, and (if local) address/hours match consistently across the website and major external profiles.
- **2.2 Fact-Dense About and Author Provenance:** Clear About page stating who founded the business, what it does, who it serves, and where it operates; real human authors with verifiable external professional footprints.
- **2.3 Structured Identity Markup and Bidirectional Links:** Clean HTML-embedded `Organization`/`LocalBusiness`/`Person` structured data (no duplicate plugin conflicts) with bidirectional `sameAs` links between official profiles and the website.

### Pillar 3: Answer Synthesis and Information Gain (4 items)

- **3.1 Query Fan-Out Coverage:** Site answers the multi-layered sub-questions real buyers ask (definitions, pricing/constraints, comparisons, use cases, troubleshooting) rather than targeting only 2-word head terms.
- **3.2 Non-Commodity Information Gain:** Content provides original data, real-world testing, specific numbers, named constraints, and honest trade-offs instead of generic summaries AI can easily paraphrase without citing.
- **3.3 Extractable Clarity Without Robotic Writing:** Clear headings, direct answer-first openings, scannable tables/lists, and brand-attached facts that still read naturally for humans.
- **3.4 Beyond-Summary Assets:** Includes interactive tools, calculators, templates, checklists, or proprietary visuals that motivate high-intent users to click through even after reading an AI overview.

### Pillar 4: Off-Site Reputation and Citation Footprint (3 items)

- **4.1 Third-Party Review Depth and Specificity:** Presence of detailed, authentic customer reviews on archetype-relevant platforms (for example, Google Business Profile/OpenRice for local; Trustpilot/marketplace reviews for retail; G2/Capterra/Clutch for B2B) describing real problems and outcomes.
- **4.2 Authoritative External Corroboration:** Earned mentions in respected industry media, partner case studies, niche directories, podcasts, or reference sites rather than low-quality syndicated spam.
- **4.3 Brand Sentiment and Citation Resilience:** Positive-to-neutral brand portrayal across external sources, diversified across multiple domains rather than over-reliant on a single volatile forum or social channel.

### Pillar 5: Multimodal and Cross-Platform Ecosystem (3 items)

- **5.1 Video and Audio Discoverability:** Relevant YouTube tutorials, walkthroughs, or podcasts with clear titles, manual captions/transcripts, and timestamped chapters that AI engines can ground answers on.
- **5.2 Visual Grounding Signals:** Original charts, product photos, or diagrams paired with descriptive alt text and complete, factual captions.
- **5.3 Cross-Platform Search Alignment:** Public social/professional profiles (LinkedIn, Instagram, Threads, X) reinforce consistent positioning, niche terminology, and location/category context.

### Pillar 6: Commercial Readiness and Measurement Maturity (3 items)

- **6.1 Decision-Stage Attribute Clarity:** Transparent pricing ranges, specifications, eligibility, shipping/returns, booking paths, or service scopes so AI shopping/recommendation systems and high-intent visitors can act without friction.
- **6.2 Conversion Path for AI-Informed Visitors:** Clear next steps (booking, demo, quote, checkout, lead capture) designed for visitors arriving later in the research funnel who already understand the basics.
- **6.3 AI Visibility Measurement Readiness:** Readiness to track performance via Search Console AI reporting (including cross-platform properties), multi-run prompt testing, and self-reported "How did you hear about us?" attribution.

## 4. Exact Calculation Formula (No Scripts Needed)

Finish this whole calculation before writing any score in the report. Follow these rounding rules so there is only ever one final number:

- Keep averages to 3 decimal places, and Points and Confidence points to 2 decimal places.
- Use those values for the totals. Do not add up numbers already rounded to 1 decimal place.
- Round only the final score, the pillar scores, and the final Data Confidence % to 1 decimal place (a second decimal of 5 or more rounds up).
- Choose the grade from the final rounded score.

1. **Pillar Score (0-100):** Average only the observed criteria (0-5) in that pillar, divide by 5, and multiply by 100.
   - Formula: `pillar_score = (sum(observed_scores) / count(observed_scores)) / 5 * 100`
   - If zero criteria are observed in a pillar, mark that pillar `Manual Check Needed` and exclude its weight from Step 2.
2. **Overall Observed GEO Score (0-100):**
   - For each observed pillar: `points = average / 5 * pillar_weight`
   - Formula: `overall_score = sum(points) / sum(observed_pillar_weights) * 100`
   - When every pillar is observed, the weights add up to 100, so the overall score is simply the sum of the points.
3. **Data Confidence % (0-100):**
   - For each pillar: `pillar_confidence = (count(observed_criteria) / total_criteria_in_pillar) * pillar_weight`
   - Total: `data_confidence = sum(pillar_confidence)` across all 6 pillars.
   - **75% - 100%:** High Confidence
   - **50% - 74.9%:** Moderate Confidence (highlight key manual checks)
   - **Below 50%:** Preliminary Snapshot (emphasize manual checks before major budget decisions)

### Worked Verification Example (B2B / SaaS)

Suppose a B2B / SaaS site receives these criterion scores (`null` = Manual Check Needed):

| Pillar | Weight | Criterion scores | Average (0-5) | Pillar score (/100) | Points | Confidence points |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 20 | [4, 3, 4, null] | 11/3 = 3.667 | 73.3 | 14.67 | 3/4 * 20 = 15.00 |
| 2 | 20 | [4, 3, null] | 7/2 = 3.500 | 70.0 | 14.00 | 2/3 * 20 = 13.33 |
| 3 | 25 | [3, 4, 4, 2] | 13/4 = 3.250 | 65.0 | 16.25 | 4/4 * 25 = 25.00 |
| 4 | 20 | [3, 2, 3] | 8/3 = 2.667 | 53.3 | 10.67 | 3/3 * 20 = 20.00 |
| 5 | 5 | [2, 3, 4] | 9/3 = 3.000 | 60.0 | 3.00 | 3/3 * 5 = 5.00 |
| 6 | 10 | [4, 3, null] | 7/2 = 3.500 | 70.0 | 7.00 | 2/3 * 10 = 6.67 |

- **FINAL SCORE:** `14.67 + 14.00 + 16.25 + 10.67 + 3.00 + 7.00 = 65.59` -> `65.6 / 100`
- **FINAL GRADE:** `C+`
- **FINAL DATA CONFIDENCE:** `15.00 + 13.33 + 25.00 + 20.00 + 5.00 + 6.67 = 85.00` -> `85.0% (High Confidence)`

## 5. Letter Grade Mapping

| Score Range | Grade | Interpretation |
| :---: | :---: | :--- |
| 95 - 100 | A+ | Elite Category Citation Leader across AI and search ecosystems |
| 90 - 94.9 | A | Category Citation Leader: strong multi-surface authority and AI readiness |
| 85 - 89.9 | A- | Strong Contender: well-structured entity and citation moat |
| 80 - 84.9 | B+ | Competitive Contender: solid foundation with targeted upside |
| 75 - 79.9 | B | Solid Baseline: visible in niche queries with clear room to grow |
| 70 - 74.9 | B- | Visible but Vulnerable: decent basics, losing citations to stronger peers |
| 65 - 69.9 | C+ | Under-Represented: fragmented entity or generic content limits AI trust |
| 60 - 64.9 | C | Below Par: inconsistent proof and weak answer differentiation |
| 55 - 59.9 | C- | High Invisibility Risk: major content or off-site gaps |
| 50 - 54.9 | D | Severe Invisibility Risk: multiple foundational blockers |
| 0 - 49.9 | F | Effectively Invisible or Blocked: urgent foundational repairs required |
