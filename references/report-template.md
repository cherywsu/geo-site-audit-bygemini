# GEO Site Audit Report Template

Adapt all headings and prose to match the user's input language (English or natural Hong Kong Cantonese-style Traditional Chinese). Keep pro terms intact and explain each one briefly in plain language on first use.

## Output Structure

Write the sections in this exact order. The Score Working comes first because the scorecard must copy its totals. Never write a score, grade, or Data Confidence % before the Score Working is finished.

### 0. Score Working

Fill in one row per pillar, then the totals. Use the formula in `references/scoring-rubric.md`.

| Pillar | Weight | Criterion scores | Average (0-5) | Pillar score (/100) | Points | Confidence points |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Technical | XX | [x, x, x, null] | X.XXX | XX.X | XX.XX | XX.XX |
| 2. Entity | XX | [x, x, null] | ... | ... | ... | ... |
| 3. Answers | XX | [x, x, x, x] | ... | ... | ... | ... |
| 4. Off-Site | XX | [x, x, x] | ... | ... | ... | ... |
| 5. Multimodal | XX | [x, x, x] | ... | ... | ... | ... |
| 6. Commercial | XX | [x, x, null] | ... | ... | ... | ... |

- **FINAL SCORE:** `XX.X / 100`
- **FINAL GRADE:** `[A+ to F]`
- **FINAL DATA CONFIDENCE:** `XX.X% ([High / Moderate / Preliminary])`

### 1. Executive Scorecard

Present a compact summary block. Copy the three FINAL values exactly as written above. Do not recalculate, round again, or add a second version such as "exact unrounded":

- **Target URL:** `[URL]`
- **Detected Archetype:** `[Local/SME | E-commerce/Retail | B2B/SaaS | Creator/Personal Brand]`
- **Overall GEO Score:** `[XX.X / 100]` | **Grade:** `[A+ to F]`
- **Data Confidence:** `[XX.X%] ([High / Moderate / Preliminary])`
- **Commercial Verdict:** 2 crisp sentences summarizing how AI engines currently perceive this site, the biggest business risk, and the highest-leverage opportunity.

### 2. Pillar Breakdown Table

Copy each pillar score from the Score Working.

| Pillar | Weight | Score (/100) | Evidence Status | One-Line Diagnosis |
| :--- | :---: | :---: | :---: | :--- |
| 1. Technical Crawlability & Agent Readiness | XX% | XX | Verified / Partial / Manual | ... |
| 2. Entity Identity & Cross-Web Corroboration | XX% | XX | ... | ... |
| 3. Answer Synthesis & Information Gain | XX% | XX | ... | ... |
| 4. Off-Site Reputation & Citation Footprint | XX% | XX | ... | ... |
| 5. Multimodal & Cross-Platform Ecosystem | XX% | XX | ... | ... |
| 6. Commercial Readiness & Measurement | XX% | XX | ... | ... |

### 3. Top 5 Commercial Quick Wins (Next 14 to 30 Days)

List 5 concrete actions ranked by **Business Impact vs. Effort**. For each quick win include:

- **Action Name** (Effort: Low/Med/High | Impact: High/Med)
- **What to do:** Exact step (plus a 1-2 line copy-paste brief if it needs a developer).
- **Why it matters (Plain Language):** Short analogy or commercial explanation.

### 4. Deep Pillar-by-Pillar Evaluation

For each of the 6 pillars:

- **Observed Evidence:** Bullet points citing what was actually found (tagged `Verified`, `Partially Observed`, or `Manual Check Needed`).
- **Gaps & Risks:** What is holding back citations, brand framing, or conversions (including any anti-patterns flagged from `references/geo-anti-patterns.md`).
- **Action Plan (DOs):** 2 to 4 prioritized, archetype-specific steps.

### 5. 5-Minute Manual Verification Checklist

List only the items that could not be verified externally, with exact instructions the user can run immediately:

- [ ] **JS-Disabled Visibility Check:** Open the key landing/product page with JavaScript disabled in Chrome DevTools to confirm main text, pricing, and links stay visible.
- [ ] **Crawler & Firewall Check:** Visit `yourdomain.com/robots.txt` and check Cloudflare/WAF settings to ensure real-time AI search/agent bots are not accidentally blocked.
- [ ] **HTML Schema Verification:** Run the URL through `validator.schema.org` and confirm JSON-LD is in initial HTML (not only injected by GTM) with zero duplicate entity conflicts.
- [ ] **Search Console AI Tab:** Check Google Search Console's AI search metrics and connect relevant social/video platform properties.
- [ ] **10-Run Incognito Share of Model Test:** Open temporary/incognito sessions in ChatGPT, Gemini, and Perplexity, run 5 to 10 real buyer prompts, and record brand mentions, cited sources, and inaccuracies.

### 6. Shareable Export Offer

When exporting to a file, copy the FINAL values and pillar scores from the Score Working. Do not calculate them again. In the exported file, the Executive Scorecard may go first and the Score Working may go at the end. Before finishing, check that the score, grade, and Data Confidence % are identical everywhere they appear in the chat and the file.

Close with a direct, single-line offer to export this audit into a clean downloadable file (`.md`, `.docx`, or `.pdf`) or generate ready-to-paste assets (such as an About Page rewrite, HTML-ready JSON-LD snippet, or a 30-day team checklist).
