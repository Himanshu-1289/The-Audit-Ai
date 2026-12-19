# Part C — Recommendation: Making Assistant Replies More Conversational

## 1. Assumptions

- The assistant supports Hindi, Kannada, Tamil, Telugu, Bengali and Marathi.
- We have one A100 GPU (80 GB) available for two weeks.
- One native-speaker reviewer knows Hindi and Kannada and is available for 10 hours per week.
- The launch review is in three weeks, and there is no external API budget.
- Each training example contains one prompt and one response.
- Synthetic examples can be prepared using available local models or internal resources.

## 2. Comparison and recommendation

| Approach | Advantages | Limitations |
|---|---|---|
| SFT with synthetic examples | Can teach the main model a more natural response style. | Requires data preparation, training and quality checks. |
| Small rewriter (≤1B) | Can rewrite formal replies into conversational ones. | Adds another model call, latency and maintenance. |
| Prompt engineering | Fast, inexpensive and requires no training. | May not fully fix the problem. |

**Recommendation:** Choose prompt engineering first. It is the quickest option within the three-week deadline, does not require GPU training and does not add another model call. Keep the small rewriter as a fallback. SFT is not the first choice because preparing and validating good synthetic data across six languages is difficult with the available reviewer capacity.

## 3. Back-of-envelope arithmetic

**Potential SFT data volume:** Assuming 1,000 prompt-response pairs per language:

- 6 languages × 1,000 pairs = 6,000 pairs.
- Assuming 256 tokens per pair: 6,000 × 256 = 1.536 million tokens.
- For 3 epochs: 1.536 million × 3 = **4.608 million training tokens**.
- At an assumed 1,000 tokens/second, ideal training time is approximately 1.28 hours. Allow 2–4 A100 GPU hours for setup and evaluation. These are estimates, not measured results.

**Rewriter serving cost:** Assuming 1,000 responses per day and 128 input tokens per response, the rewriter receives 128,000 input tokens per day, plus generated tokens. It adds one model call per response.

**Prompt engineering cost:** No training GPU time and no additional model call. Longer instructions may slightly increase input tokens.

## 4. Reviewer throughput

- 50 test prompts per language × 6 languages = 300 prompts.
- The reviewer can validate Hindi and Kannada: 50 × 2 = 100 responses.
- At 3 minutes per response, review takes 100 × 3 = **300 minutes or 5 hours**.
- Available reviewer time over two weeks = 10 × 2 = 20 hours.
- Estimated capacity = 20 × 60 ÷ 3 = **400 responses**.

This leaves time for reviewing revised responses. The other four languages will need additional native-speaker validation before claiming full language coverage.

## 5. Success metric and kill criterion

**Success target:** At least 80% of reviewed Hindi and Kannada responses should be rated natural and conversational, and at least 95% should preserve the original meaning.

The reviewer will score naturalness and meaning preservation separately.

**Kill criterion:** If fewer than 80% of reviewed Hindi and Kannada responses meet the naturalness target after two prompt-improvement rounds by the end of week one, abandon prompt engineering as the sole solution and test a rewriter with 1B parameters or fewer.

## 6. First experiment on day 1

Select 10 prompts in each language (60 total). Generate responses using the current prompt and an improved conversational prompt. Compare both sets. Ask the reviewer to rate the 20 Hindi and Kannada responses for naturalness and meaning preservation. Record the results and use them to decide whether another prompt improvement is worthwhile.

## 7. Three-week plan

- **Week 1:** Run the experiment, improve prompts and apply the kill criterion.
- **Week 2:** Evaluate results and test a small rewriter only if prompting fails.
- **Week 3:** Document results, limitations and prepare for launch review.

**Final decision:** Start with prompt engineering, use a small rewriter if the success target is missed, and do not claim all six languages are validated without native-speaker review.