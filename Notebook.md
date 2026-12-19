

##  Part A: Dataset and tokenizer audit

### A1 — Dataset selection

I tested three datasets:

-------------------------------------------------------------------------------
| Dataset       | Observation                                  |  Decision    |
|-----------------------------------------------------------------------------| 
| OPUS-100      | Only 69 common English sentences across      |              |
|               |  selectedlanguage pairs.                     | Not selected |
|               |                                              |              |
|-----------------------------------------------------------------------------|
| Samanantar    | Limited alignment and some translation       |              |
|               |  quality concerns.                           |  Not selected|
|               |                                              |              |
|-----------------------------------------------------------------------------|
| FLORES+       | 997 aligned sentences in English, Hindi,     |              |
|               |   Kannada and Tamil.                         |    Selected  |
|-----------------------------------------------------------------------------|



**Result:** I selected the FLORES+ dev split and matched sentences using their IDs. The final dataset contained 997 rows, with no missing text values or duplicate IDs.

The domain distribution was 348 WikiNews, 348 WikiVoyage and 301 WikiBooks sentences.

**Limitation:** This is curated written text, not everyday conversational language.

### A2 — Auditing fertility.py

**Hypothesis:** The original fertility calculation may produce misleading comparisons because of text preprocessing and measurement choices.

**Experiments and findings:**

1. **Repeated spaces:** `split(" ")` counts empty entries. For example, `"Hello  world"` produces 3 entries instead of 2. In the corpus, this particularly affected Kannada, with 299 repeated-space occurrences and 692 extra word counts.
2. **Lowercasing:** Lowercasing changed GPT-2 token counts. Across the corpus, English increased from 25,741 to 26,696 tokens.
3. **Unicode measurement:** Python `len()` counts code points, not visible grapheme clusters. For example, Kannada, Hindi and Tamil characters can contain multiple code points for one visible character.
4. **Conceptual limitation:** Tokens per word is not a direct serving-cost measure because word boundaries are not equivalent across languages and writing systems.
5. **Empty input:** Calling `analyze()` with an empty list causes a `ZeroDivisionError`.
6. **Special tokens:** Excluding automatically added special tokens is correct when measuring the tokenization of raw text, so this behaviour was suspicious-looking but appropriate.

I also compared sentence-level and corpus-level averages and checked how changing the reference language changes the reported ratios.

**Conclusion:** Fertility results depend on preprocessing, denominator choice and aggregation method. These choices must be documented before comparing languages.

### A3 — Tokenizer comparison

**Hypothesis:** A multilingual tokenizer may reduce token fragmentation for Indic languages compared with GPT-2.

**Experiment:** I compared GPT-2 and XLM-R on the same 997 parallel sentences using tokens per word, code point and grapheme.

| Language | GPT-2 tok/word | XLM-R tok/word |
|---|---:|---:|
| English | 1.2285 | 1.3837 |
| Hindi | 7.7860 | 1.4890 |
| Kannada | 22.6716 | 2.5680 |
| Tamil | 24.6169 | 2.4226 |

XLM-R used approximately 80.9% fewer tokens for Hindi, 88.7% fewer for Kannada and 90.2% fewer for Tamil. GPT-2 used fewer tokens for English.

**Conclusion:** XLM-R is a promising tokenizer candidate for Indic text, but tokenizer compatibility, model quality and serving performance must be tested before deployment.

### A4 — Recommendation

I recommended evaluating a multilingual or Indic-aware tokenizer for Indic languages. The largest limitation is that FLORES+ contains curated written text rather than casual user conversations.

A suitable production metric is average input tokens per request, measured by language on real user traffic.

---

## Part B: Capacity Reconciliation

### B1 — KV-cache calculation

**Hypothesis:** KV-cache capacity can be estimated from the model specification and compared with benchmark preemptions.

KV-cache bytes per token:

`2 × 28 layers × 8 KV heads × 128 head_dim × 2 bytes`

**Result: 114,688 bytes/token (112 KiB).**

GPU memory budget:

- Total GPU memory = 24 GB
- Utilization budget = 24 × 0.92 = 22.08 GB
- Model weights = 4.2 billion × 2 bytes = 8.4 GB
- Runtime overhead = 1.6 GB
- Available KV memory = 22.08 − 8.4 − 1.6 = 12.08 GB

One 4096-token sequence requires:

`114,688 × 4096 = 469,762,048 bytes ≈ 0.4698 GB`

`12.08 ÷ 0.4698 = 25.71`

**Corrected result: approximately 25 full sequences.**

The benchmark recorded zero preemptions at batch 24, seven at batch 32 and 23 at batch 48. This is consistent with memory pressure near the estimated capacity.

### B2 — Long-context throughput anomaly

**Hypothesis:** Throughput should increase with batch size until resource pressure limits performance.

I examined the long-context rows with prompt length 3584 and generation length 512.

| Batch | Reported tok/s | KV utilization | Preemptions |
|---:|---:|---:|---:|
| 16 | 1311.4 | 0.62 | 0 |
| 24 | 1607.4 | 0.93 | 0 |
| 32 | 1384.0 | 0.97 | 7 |
| 48 | 1298.5 | 0.97 | 23 |

**Result:** Throughput peaks at batch 24 and then falls. From batch 24 to batch 48, reported throughput drops by approximately 19.2%.

At the same time, KV-cache utilization rises from 0.93 to 0.97 and preemptions increase from zero to 23. TTFT also rises from 500.5 ms to 955.4 ms, while E2E p95 increases from 69,221.3 ms to 105,427.5 ms.

**Interpretation:** These observations support KV-cache pressure and sequence preemption as the likely reason for the throughput decline. The log alone does not prove the precise scheduler or recomputation overhead.

**Proposed change:** Limit concurrent long-context requests to batch 24 using admission control or queueing.

**Expected effect:** Based on the measured batch-24 run, retain approximately 1607.4 reported tok/s with zero preemptions. This is 13.9% higher than batch 32 and 19.2% higher than batch 48. This is a benchmark-based expectation, not a guaranteed production result.

### B3 — Correcting the report

The `reported_tok_s` column counts prompt and generated tokens together.

For batch 24:

Method 1:

`24 × 512 ÷ 61.16 = 200.92 generated tok/s`

Method 2:

`1607.4 × (512 ÷ 4096) = 200.93 generated tok/s`

Both methods give approximately 200.9 generated tokens per second.

For batch 48:

`48 × 512 ÷ 151.41 = 162.31 generated tok/s`

**Conclusion:** Longer prompts do not demonstrate better generation throughput. The report should distinguish total-token throughput from generated-token goodput. Batch 48 does not deliver 3200 generated tok/s.

### B4 — Monitoring metric

I selected `preempted_seqs` as the serving-stack metric to monitor.

Expected benchmark values:

- Batch 24: 0
- Batch 32: 7
- Batch 48: 23

Increasing preemptions alongside declining throughput would support the KV-cache pressure explanation. A scheduler trace or additional serving metrics would help confirm the precise mechanism.

---

## Part C: Conversational Style Recommendation

**Hypothesis:** Prompt engineering is the quickest approach to improve conversational style within the available time and resources.

I compared SFT on synthetic pairs, a small inference-time rewriter and prompt engineering.

**Recommendation:** Start with prompt engineering because it requires no training and adds no extra model call. Keep a small rewriter as a fallback.

Planning estimates included:

- 6,000 possible synthetic pairs across six languages.
- 1.536 million training tokens per epoch, or 4.608 million over three epochs.
- 100 Hindi and Kannada responses for native-speaker review, requiring approximately five hours.
- An assumed 2–4 A100 GPU hours for SFT setup and evaluation.

I defined success targets of at least 80% naturalness and 95% meaning preservation. The kill criterion is to test a small rewriter if prompt engineering remains below the naturalness target after two improvement rounds by the end of week one.

The day-one experiment compares current and improved prompts on 60 prompts across six languages.

**Limitation:** Native-speaker validation is available only for Hindi and Kannada.

---

## Final learning

This assignment showed me the importance of selecting reliable evaluation data, checking measurement assumptions, interpreting benchmark metrics correctly and separating measured results from estimates. It also showed why recommendations must account for practical constraints, not just model performance.