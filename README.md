# AI Citation Measurement

A practical, repeatable method for measuring whether AI answer engines (ChatGPT, Perplexity, Google AI Overviews / AI Mode, Claude, Gemini) mention, cite and recommend a brand, and which sources they rely on instead.

The core idea: **treat AI visibility like a survey, not a ranking.** Build a fixed prompt set from real buyer questions, run each prompt several times per engine, and log what happens. The output is a share-of-voice baseline plus a citation-gap list: the third-party pages a brand needs to appear on.

Maintained by [velingrey](https://velingrey.com). Free to use and adapt (CC BY 4.0).

## 1. Build the prompt set (the "panel")

- 30–60 prompts, written the way buyers actually ask, not as keywords.
- Sources: Search Console queries rewritten as questions, People Also Ask, sales and support questions, Reddit threads, competitor comparison pages.
- Tag each prompt by intent stage:
  - **problem**: "how do I…"
  - **category**: "best X for Y"
  - **comparison**: "A vs B"
  - **brand**: "is [brand] good for…"
- Freeze the set. Changing prompts mid-test breaks comparability.

## 2. Choose engines and hold conditions constant

- Pick the engines your audience actually uses.
- Record conditions for every run: logged-out or clean session, location, language, model/version, date. Answers vary with these.

## 3. Run with repetition

- LLM answers are non-deterministic, so a single run proves nothing.
- Run each prompt **3–5 times per engine** and report rates ("mentioned in 4/5 runs"), not yes/no.
- Re-run the full panel on a fixed cadence (monthly; biweekly during active work).

## 4. What to log per answer

| Field | Meaning |
|---|---|
| Mentioned | Brand name appears at all |
| Cited | Brand's own URL is linked as a source |
| Recommended | Brand is suggested as an option, plus its position |
| Accuracy | Is the description correct? Any wrong facts? |
| Competitors present | Which competitors appear, and where |
| Sources used | Every cited domain/URL (the most valuable column) |

A ready-to-use log template is in [`template.csv`](template.csv).

## 5. Metrics

- **AI share of voice:** brand mentions ÷ (brand + competitor mentions), by intent stage.
- **Citation rate:** % of runs where the brand's own domain is cited.
- **Recommendation rate:** % of category and comparison prompts where the brand is recommended.
- **Accuracy issues:** count of factual errors about the brand.
- **AI referral traffic:** analytics sessions from chatgpt.com, perplexity.ai, etc. The only number that ties directly to revenue; the rest are leading indicators.

## 6. Turn it into actions (citation-gap analysis)

- Aggregate the "sources used" column to see which domains the engines trust for the category (review sites, listicles, Reddit, YouTube, docs).
- **Gap** = sources cited for competitors where the brand is missing. Each one is an outreach, PR or content target.
- On-site fixes for prompts the brand's own pages should win: answer-first sections, clear facts and numbers, comparison tables, FAQ, schema, and crawler access (GPTBot, PerplexityBot, Google-Extended).

## 7. Limits

- It is a sample, not a census. Results are directional: report ranges and trends, not false precision.
- Personalization and model updates shift answers. That is why the panel is frozen and runs are repeated.
- Correlation is not causation. Annotate changes (new page, PR placement) on a timeline before attributing movement.

## On tools

Commercial trackers are useful at scale, but check their prompt set and repetition logic before trusting the dashboard. A bad prompt set produces confident but wrong numbers.
