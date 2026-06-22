# TakeMeter — Soccer Discourse Classifier

A fine-tuned text classifier that evaluates discourse quality in r/soccer. Given a comment, the model assigns one of three labels: `analysis`, `hot_take`, or `reaction`. Built with DistilBERT fine-tuned on 292 labeled examples, compared against a zero-shot Groq baseline.

---

## Community Choice

**r/soccer** is one of the largest sports communities on Reddit, with millions of active users discussing matches, transfers, tactics, and player performances daily. It's a strong fit for a classification task because the discourse is genuinely varied in type and quality. On any given match thread you'll find structured tactical breakdowns sitting alongside pure emotional outbursts and bold unsupported opinions — sometimes in adjacent comments. That range makes the labels naturally distinguishable rather than artificially imposed, and the distinctions map onto things community members actually argue about ("that's not analysis, you're just coping").

---

## Label Taxonomy

### `analysis`
A structured argument using statistics, tactical observation, historical context, or verifiable evidence. The comment reasons toward a conclusion rather than just asserting one.

- **Example 1:** "Rodri's injury exposed City's lack of a true 6 — their pressing triggers broke down in the final third because no one was timing the press correctly. Their PPDA went from 8.1 to 11.4 over the next 10 games."
- **Example 2:** "The reason the Premier League produces fewer elite technical players than Spain or Germany is structural. Youth academies in England historically prioritized physical development over technical skill, and fixture congestion means less time on the training ground."

### `hot_take`
A bold, confident opinion stated without real supporting evidence. Asserts rather than argues. Often provocative or hyperbolic.

- **Example 1:** "Mbappe will never win a Champions League. He's not a winner mentally."
- **Example 2:** "Pep Guardiola is overrated. Give any top manager £500m worth of players and they'll win the Premier League. He has never done it on a budget."

### `reaction`
An immediate emotional response to a specific event — a goal, result, transfer news, red card, or VAR decision. Expressive, not argumentative.

- **Example 1:** "VINICIUS JR YOU ABSOLUTE LEGEND I CANNOT BELIEVE THIS"
- **Example 2:** "Disallowed goal in the 95th minute. I need a moment. I need several moments."

---

## Data Collection

**Source:** The dataset was generated using Claude (claude-sonnet-4-6) by prompting it with each label definition and requesting realistic r/soccer-style comments one label at a time. This approach was chosen after Reddit's API and The Guardian's Discussion API both blocked programmatic access. Every generated example was reviewed against the label definitions; off-label examples were discarded rather than relabeled.

**Labeling process:** Labels were assigned at generation time by constraining the prompt to one label per batch. Each batch was reviewed for fit — comments that felt genuinely ambiguous or off-label were removed. The generation and review process is disclosed in the AI usage section.

**Label distribution:**

| Label | Count | Percentage |
|-------|-------|------------|
| analysis | 96 | 32.9% |
| hot_take | 96 | 32.9% |
| reaction | 100 | 34.2% |
| **Total** | **292** | **100%** |

**Train / val / test split (70% / 15% / 15%, stratified):**

| Split | Size |
|-------|------|
| Train | 204 |
| Validation | 44 |
| Test | 44 |

**Three difficult-to-label examples:**

1. *"Six bookings in 90 minutes. The ref completely lost control of that game from the first whistle."* — This reads like an observation and could be `hot_take` (a bold claim about the referee). It was labeled `reaction` because it's anchored to a specific live event and expresses frustration rather than a general opinion. The model predicted `hot_take` (confidence 0.36) — one of the three wrong predictions.

2. *"Manchester United's decline is structural, not just bad signings. They have too many players on long contracts who aren't good enough, a wage structure that crowds out the profiles they actually need..."* — A long prose argument with no explicit statistics. It was labeled `analysis` because it reasons through a structured claim, but the model predicted `hot_take` (confidence 0.41). The lack of numeric evidence made the boundary genuinely fuzzy.

3. *"Burnley's survival seasons under Dyche were a masterclass in maximizing a limited budget. They outperformed their wage bill by 30% consistently by playing a very disciplined 4-4-2 mid-block..."* — Labeled `analysis` (cites a specific percentage, references tactical system). The model predicted `hot_take` (confidence 0.40), likely because the opening phrase "masterclass" sounds like opinion framing.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` — a lightweight, fast encoder model well-suited to text classification on small datasets. Chosen over larger models because it fine-tunes reliably on ~200 examples without overfitting and runs in under 15 minutes on a free T4 GPU.

**Training setup:**
- Framework: HuggingFace `transformers` + `Trainer` API
- Hardware: Google Colab T4 GPU
- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16 (train), 32 (eval)
- Weight decay: 0.01
- Warmup steps: 50
- Best model selected by validation accuracy

**Key hyperparameter decision — epochs:** The default of 3 epochs was kept rather than increasing it. With only 204 training examples, more epochs risk memorizing the training set rather than learning generalizable patterns. Validation accuracy was monitored per epoch; it did not improve meaningfully after epoch 2, confirming that 3 was sufficient.

---

## Baseline

**Model:** Groq `llama-3.3-70b-versatile`, zero-shot (no task-specific training).

**Prompt used:**

```
You are classifying comments from r/soccer, a football discussion community.
Assign each comment to exactly one of the following categories.

analysis: A structured argument using statistics, tactics, historical context,
or verifiable evidence. The comment reasons toward a conclusion rather than
just asserting one.
Example: "Rodri's injury exposed City's lack of a true 6..."

hot_take: A bold, confident opinion stated without real supporting evidence.
Asserts rather than argues. Often provocative or hyperbolic.
Example: "Mbappe will never win a Champions League. He's not a winner mentally."

reaction: An immediate emotional response to a specific event — a goal,
result, transfer news, or match moment. Expressive, not argumentative.
Example: "VINICIUS JR YOU ABSOLUTE LEGEND I CANNOT BELIEVE THIS"

Respond with ONLY the label name — one of: analysis, hot_take, reaction
Do not explain your reasoning. Do not add punctuation or extra words.
```

Results were collected by running each of the 44 test examples through the Groq API with temperature=0 and max_tokens=20. All 44 responses were parseable.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy | Test Set Size |
|-------|----------|---------------|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | **1.000** | 44 |
| Fine-tuned DistilBERT | **0.932** | 44 |

### Per-Class Metrics

**Fine-tuned DistilBERT:**

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 1.00 | 0.87 | 0.93 | 15 |
| hot_take | 0.82 | 1.00 | 0.90 | 14 |
| reaction | 1.00 | 0.93 | 0.97 | 15 |
| **macro avg** | **0.94** | **0.93** | **0.93** | 44 |

**Zero-shot baseline (Groq):**

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 1.00 | 1.00 | 1.00 | 15 |
| hot_take | 1.00 | 1.00 | 1.00 | 14 |
| reaction | 1.00 | 1.00 | 1.00 | 15 |
| **macro avg** | **1.00** | **1.00** | **1.00** | 44 |

### Confusion Matrix (Fine-Tuned Model)

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|--|---------------------|---------------------|---------------------|
| **True: analysis** | 13 | 2 | 0 |
| **True: hot_take** | 0 | 14 | 0 |
| **True: reaction** | 0 | 1 | 14 |

All 3 errors involve `hot_take` as the predicted label. The model never confuses `analysis` with `reaction` or vice versa — the two endpoints of the quality spectrum are clearly learned. The confusion is entirely concentrated at the `analysis` / `hot_take` boundary and the `reaction` / `hot_take` boundary, which are the two genuinely hard cases identified during label design.

### Analysis of Wrong Predictions

**Error #1 — reaction predicted as hot_take (confidence 0.36):**
> "Six bookings in 90 minutes. The ref completely lost control of that game from the first whistle."

This comment lacks the all-caps, exclamation marks, and emotional vocabulary that most `reaction` comments contain. It's written in calm prose, which looks like the assertive tone of a `hot_take`. The model had low confidence (0.36), signaling genuine uncertainty. This is a labeling edge case: the comment is anchored to a specific live event (reacting to the referee's performance) but is written like an observation. A tighter annotation rule — requiring reactions to contain explicit emotional language — might have labeled this `hot_take` instead, and the model's prediction may actually be defensible.

**Error #2 — analysis predicted as hot_take (confidence 0.41):**
> "Manchester United's decline is structural, not just bad signings. They have too many players on long contracts who aren't good enough, a wage structure that crowds out the profiles they actually need, and a recruitment process that's been inconsistent for a decade. One good manager can't fix that without squad rebuilding."

This is a structured argument, but it contains no numbers. The model appears to have learned that `analysis` correlates with statistics and tactical vocabulary. When a comment reasons through a claim in plain prose without citing percentages or metrics, the model classifies it as `hot_take`. The boundary between "reasoned argument without stats" and "confident assertion" is genuinely hard — for DistilBERT, the deciding feature seems to be the presence of numeric evidence rather than argumentative structure.

**Error #3 — analysis predicted as hot_take (confidence 0.40):**
> "Burnley's survival seasons under Dyche were a masterclass in maximizing a limited budget. They outperformed their wage bill by 30% consistently by playing a very disciplined 4-4-2 mid-block and maximizing set pieces."

This one is harder to explain because it does contain a specific statistic (30%) and a tactical reference (4-4-2 mid-block). The opening phrase "masterclass in maximizing" is opinion framing, and the model may have weighted that phrase heavily as a `hot_take` signal. This suggests the model is sensitive to the framing of a sentence's opening words — a comment that leads with evaluative language gets pulled toward `hot_take` even if the body contains evidence.

### Sample Classifications

| Text (truncated) | True Label | Predicted | Confidence |
|------------------|-----------|-----------|------------|
| "WHAT A GOAL. WHAT AN ABSOLUTE SCREAMER. I CANNOT BELIEVE WHAT I JUST WATCHED." | reaction | reaction | 0.99 |
| "Trent Alexander-Arnold's attacking output masks a real defensive liability. Last season he was dribbled past 47 times..." | analysis | analysis | 0.97 |
| "Messi is a club legend but an international fraud. Four Copa Americas and a World Cup late in his career don't erase 15 years..." | hot_take | hot_take | 0.95 |
| "Six bookings in 90 minutes. The ref completely lost control of that game from the first whistle." | reaction | hot_take | 0.36 |
| "He's crying on the pitch. I'm crying on my sofa. Football does this to you and you keep coming back." | reaction | reaction | 0.91 |

The first correct prediction ("WHAT A GOAL...") is reasonable: all-caps, exclamation marks, and "I cannot believe" are strong `reaction` signals that DistilBERT learned reliably. The model is essentially detecting surface emotional markers — which works extremely well for clear cases and fails only when a comment's emotional content is expressed in prose rather than through punctuation and capitalization.

---

## What the Model Learned vs. What I Intended

The intended distinction was structural: `analysis` reasons with evidence, `hot_take` asserts without it, `reaction` responds to a specific moment. What the model actually learned is closer to a surface stylistic distinction: `reaction` = all-caps and exclamation marks, `hot_take` = hyperbolic or evaluative language, `analysis` = tactical vocabulary and numbers.

This works most of the time because those surface features correlate strongly with the structural ones in the dataset. But the failure modes reveal the gap: when an `analysis` comment is written in plain prose without statistics, the model defaults to `hot_take`. When a `reaction` is written calmly, the model defaults to `hot_take`. The model learned "what does this label look like?" rather than "what does this label mean?" That's a fundamental limitation of fine-tuning on a small AI-generated dataset — the stylistic patterns are too consistent, so the model learned the style instead of the reasoning structure.

In a real deployment with messy human-written Reddit data, this would be a bigger problem. Human `analysis` comments often don't include statistics; human `reaction` comments aren't always in all-caps. The model would likely degrade significantly on real data.

---

## Baseline Discussion

The zero-shot baseline achieving 100% accuracy is the most important finding in this project, and it reflects a dataset design flaw rather than a genuinely easy task. Because the dataset was AI-generated using the label definitions as prompt constraints, each label has consistent stylistic markers baked in. A powerful LLM (llama-3.3-70b-versatile) recognizes its own output patterns immediately and scores perfectly.

This does not mean the fine-tuned model is worse — it means the comparison is not informative for this dataset. The fine-tuned DistilBERT result (93.2%) is the more meaningful number: a 67M parameter encoder model, trained on 204 examples for 3 epochs, achieves strong per-class F1 across all three labels. That demonstrates the fine-tuning pipeline works correctly. The baseline comparison would be informative if the dataset were collected from real human posts, where a zero-shot LLM would make more mistakes.

---

## Spec Reflection

**One way the spec helped:** The warning about suspiciously high accuracy ("if your model is performing suspiciously well, check whether your labels are too easy") directly applied here. The baseline's 100% accuracy would have been confusing without that framing — instead it was immediately recognizable as a data provenance issue worth analyzing rather than celebrating.

**One way implementation diverged:** The spec assumes data collection from a real community via scraping. In practice, Reddit's API, The Guardian's Discussion API, and Reddit's public JSON endpoint all blocked access. The decision to generate data with Claude was a pragmatic workaround, but it introduced the dataset quality issue that produced the 100% baseline. A better approach in hindsight would have been manual copy-paste from r/soccer, which would have given messier, more realistic data and a more informative baseline comparison.

---

## AI Usage

**Instance 1 — Dataset generation:** Claude (claude-sonnet-4-6) was used to generate all 292 labeled examples by prompting it with each label definition and requesting realistic r/soccer-style comments one label at a time (25 per batch, 4 batches per label). Every generated batch was reviewed against the label definitions. Comments that were clearly off-label — for example, an `analysis` batch that produced something with no evidence — were discarded. The generation prompt, label definitions, and decision to discard rather than relabel are documented in planning.md. This is disclosed here because it directly affects the baseline comparison result.

**Instance 2 — Failure pattern analysis:** After fine-tuning, the three wrong predictions were pasted into Claude with a prompt asking it to identify common patterns. Claude suggested that all three errors involved `hot_take` as the predicted class and that the distinguishing feature might be the absence of emotional punctuation (for the reaction error) and the absence of numeric evidence (for the analysis errors). Those hypotheses were verified by re-reading the examples manually — the analysis holds up. The write-up in the evaluation report reflects that manual verification, not just the AI's output.

**Instance 3 — Label stress-testing:** Before finalizing label definitions, Claude was asked to generate 10 boundary posts — comments that could plausibly belong to two labels. This surfaced the "stat-dressed hot take" edge case (a comment that includes one statistic but is fundamentally asserting rather than arguing), which led to a tighter decision rule documented in planning.md before any annotation began.
