# TakeMeter — Planning Document

## Community

**Chosen community: r/soccer**

r/soccer is one of the largest sports communities on Reddit, with millions of active users discussing matches, transfers, tactics, and player performances daily. It's an ideal fit for a classification task because the discourse is genuinely varied in quality and type. On any given match thread you'll find structured tactical breakdowns sitting alongside pure emotional outbursts and bold unprovable opinions — sometimes in adjacent comments. That range means the labels are naturally distinguishable rather than artificially imposed. The community also has implicit norms about what counts as a "good take" versus noise, which means the distinctions are grounded in how real participants evaluate each other's contributions.

---

## Label Taxonomy

### `analysis`
**Definition:** A comment that makes a structured argument using statistics, tactical observation, historical context, or verifiable evidence, reasoning toward a conclusion rather than just asserting one.

**Example 1:**
> "Rodri's injury exposed City's lack of a true 6 — their pressing triggers broke down in the final third because no one was timing the press correctly. Their PPDA went from 8.1 to 11.4 over the next 10 games."

**Example 2:**
> "The reason the Premier League produces fewer elite technical players than Spain or Germany is structural. Youth academies in England historically prioritized physical development over technical skill, and fixture congestion means less time on the training ground."

---

### `hot_take`
**Definition:** A bold, confident opinion stated without real supporting evidence. The comment asserts rather than argues — the claim may be true, but the post provides no meaningful reasoning or evidence to back it up. Often provocative or hyperbolic.

**Example 1:**
> "Mbappe will never win a Champions League. He's not a winner mentally."

**Example 2:**
> "Pep Guardiola is overrated. Give any top manager £500m worth of players and they'll win the Premier League. He has never done it on a budget."

---

### `reaction`
**Definition:** An immediate emotional response to a specific event — a goal, result, transfer announcement, red card, or VAR decision. The comment expresses a feeling in the moment rather than making an argument. Often all-caps, exclamatory, or very short.

**Example 1:**
> "VINICIUS JR YOU ABSOLUTE LEGEND I CANNOT BELIEVE THIS"

**Example 2:**
> "Disallowed goal in the 95th minute. I need a moment. I need several moments."

---

## Hard Edge Cases

### The "stat-dressed hot take"
The most anticipated difficult case is a comment that includes one statistic but is fundamentally asserting an opinion rather than arguing from evidence.

**Example:**
> "Haaland is overrated — he only scores against bottom-half teams."

This looks like analysis because it references team quality, but the claim is vague, unverified, and framed to make a predetermined point rather than reason toward one.

**Decision rule:** If the evidence is cherry-picked for effect, vague, or could be removed without changing the core assertion, label it `hot_take`. True `analysis` provides evidence that would still support the claim if you stripped away the opinion framing.

### The "long reaction"
Some reactions are written in full sentences and can look like hot takes — but they're responding to a specific moment with emotion, not stating a general opinion.

**Example:**
> "I've been watching football for 30 years and that is one of the greatest goals I have ever seen."

This is `reaction` — it's an emotional response to a specific event, not a general claim about football.

**Decision rule:** If the comment is clearly anchored to a specific live event and expresses feeling rather than opinion, it's `reaction` even if it's written in prose.

### The "passionate hot take that sounds analytical"
Some hot takes use analytical-sounding language while still being unsupported assertions.

**Example:**
> "The difference between Messi and Ronaldo is that Messi makes his teammates better and Ronaldo makes his teammates worse. Every team Ronaldo has left has improved. That's the stat."

This sounds data-driven but "that's the stat" doesn't constitute evidence. The claim is unverifiable as stated.

**Decision rule:** Does the comment cite something specific and verifiable? If not, it's `hot_take`.

---

## Data Collection Plan

**Original plan:** Scrape comments directly from r/soccer using Reddit's public JSON API. Target ~300 comments from top posts across different time windows to ensure topic variety.

**What actually happened:** Three scraping approaches were attempted and all failed:
- Reddit's `.json` API endpoint returned 403 Forbidden — Reddit has blocked programmatic access without OAuth credentials.
- Reddit's OAuth app registration flow blocked new app creation, redirecting to a policy page without allowing submission.
- The Guardian's Discussion API (a backup source) returned 405 Method Not Allowed — the endpoint has changed since documentation was written.

**Fallback: AI-generated dataset.** Because all scraping paths were blocked, the dataset was generated using Claude (claude-sonnet-4-6) by prompting it with each label definition and requesting realistic r/soccer-style comments one label at a time (25 per batch, 4 batches per label). This approach has a known tradeoff: the generated comments have consistent stylistic markers per label, which makes them easier for a zero-shot LLM to classify perfectly. This directly affected the baseline comparison — see the evaluation report for the full discussion.

Every generated batch was reviewed against the label definitions. Comments that felt off-label were discarded rather than relabeled. The generation and review process is fully disclosed in the AI usage section of the README.

**Target distribution:**
- `analysis`: ~100 examples
- `hot_take`: ~100 examples
- `reaction`: ~100 examples

**Final distribution:**
- `analysis`: 96
- `hot_take`: 96
- `reaction`: 100
- **Total: 292**

No label exceeds 35% of the dataset. The 70/15/15 train/val/test split was handled automatically by the Colab notebook.

**If a label was underrepresented:** The plan was to generate additional targeted examples for that label before proceeding. In practice the distribution stayed balanced throughout generation.

---

## Evaluation Metrics

**Primary metric: per-class F1 score**
Accuracy alone is insufficient here because even a balanced dataset rewards a model that learns one label well and ignores the others. F1 (harmonic mean of precision and recall) captures both false positives and false negatives per class.

**Why F1 over accuracy:**
- A model that predicts `hot_take` for everything would score ~33% accuracy — that's not useful. F1 for `analysis` and `reaction` would be 0, immediately revealing the failure.
- Per-class F1 tells us which specific boundaries the model has and hasn't learned.

**Additional metrics:**
- **Confusion matrix:** To identify directional errors (e.g., does the model confuse `analysis` → `hot_take` more than the reverse?).
- **Overall accuracy:** As a summary number for comparison with the baseline.
- **Baseline comparison (Groq llama-3.3-70b-versatile zero-shot):** To establish what a general-purpose LLM achieves with no fine-tuning, and measure whether fine-tuning actually helped.

---

## Definition of Success

A classifier is **genuinely useful** for this task if:
- Overall accuracy exceeds **75%** on the held-out test set
- Each class achieves **F1 ≥ 0.65** — no class is completely missed
- The fine-tuned model meaningfully outperforms the zero-shot Groq baseline (at least +10 percentage points in overall accuracy)

**"Good enough for deployment"** means: the model correctly identifies the label a human annotator would agree with at least 75% of the time, and doesn't consistently fail on any single label. A model with 90% accuracy on `reaction` and 40% on `analysis` would not meet the bar even if overall accuracy looks acceptable.

If the fine-tuned model fails to beat the baseline, that is a meaningful finding — it would suggest the labels are either too easy for a zero-shot LLM or too noisy for fine-tuning to extract a consistent signal.

---

## AI Tool Plan

### Label stress-testing
Before finalizing label definitions, I used Claude to generate 10 boundary posts — comments that could plausibly belong to two labels — and checked whether my definitions resolved them cleanly. This surfaced the "stat-dressed hot take" edge case documented above, which led to a tighter decision rule before any annotation began.

### Dataset generation
The dataset was generated by prompting Claude with each label definition and asking for realistic r/soccer-style comments one label at a time. Every generated example was reviewed against the label definitions. Comments that felt off-label (e.g., a `hot_take` prompt that produced something genuinely analytical) were discarded rather than relabeled. The generation process is disclosed here and in the README.

### Failure analysis
After fine-tuning, the list of misclassified test examples will be pasted into Claude with a prompt asking it to identify common patterns — similar post length, sarcasm, a specific confused label pair, short posts with minimal signal. Those patterns will then be verified by re-reading the examples manually before being written up in the evaluation report. The AI output is a starting point for pattern recognition, not the final analysis.

---

## Stretch Features (to be updated if attempted)

- [ ] Inter-annotator reliability
- [ ] Confidence calibration
- [ ] Error pattern analysis
- [ ] Deployed interface

*This section will be updated before starting any stretch feature.*
