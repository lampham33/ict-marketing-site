# A/B Test Plan - ICT Market Guide (MKTG:4400)

- **Page Tested:** Home Page (`index.html` vs. `index-variant-b.html`)
- **Single Element Changed:** Hero `<h1>` headline
  - **Version A (Control):** "Inner Circle Trader strategy and concepts, explained step by step"
  - **Version B (Variant):** "Master ICT Liquidity, Fair Value Gaps, and IFVG Setups Without the Guesswork"
- **Hypothesis:** Replacing the descriptive headline (Version A) with an outcome-focused headline (Version B) will increase the proportion of AI visitors who choose to explore the core strategy guides ("Yes") because retail traders searching for ICT concepts want clear, actionable entry frameworks rather than abstract definitions.
- **AI Model & Settings:** [Insert exact model name/version you will use for all 100 runs, e.g., GPT-4o or Gemini 2.5 Flash, default temperature]
- **Target Persona:** Retail futures/forex trader looking for clear, structured lessons on Inner Circle Trader (ICT) concepts and liquidity models.
- **Exact Word-for-Word Prompt:**
  > "You are a retail futures trader looking for a clear, structured guide to learn Inner Circle Trader (ICT) concepts and entry models. Read the webpage below and decide whether you would click through to read the core concepts or strategy guide. Answer with 'Yes' or 'No' on the first line, followed by one sentence explaining your reasoning.
  >
  > [PASTE FULL PAGE TEXT OR LIVE URL OF ASSIGNED VERSION HERE]"
- **Random Assignment Method:** Pre-generated random permutation of 50 `A` trials and 50 `B` trials using Python `random.shuffle()` prior to data collection.
- **Primary Outcome Metric:** Binary click-through intent (`Yes` = 1, `No` = 0).
- **Sample Size & Target Completion:** 100 total trials (50 Version A, 50 Version B), completed on December 1, 2026.
- **Evaluation Criteria:** Compare the `Yes` conversion rate of Version B against Version A using a two-proportion z-test (alpha = 0.05). A statistically significant lift in Version B (`p < 0.05`) supports rolling out Version B; otherwise, retain Version A and report the flat or inconclusive result.

Addendum, December 1, 2026 1:00pm. The plan above had unfilled details. The test as run used: model claude-sonnet-4-6, temperature 1.0; 140 trials with random assignment from a seeded generator (seed 2026), giving 60 A and 80 B; the prompt in run_ab_test.py; and the outcome "would you bookmark this site and come back to it" (yes = 1, no = 0). Comparison: Fisher's exact test.
