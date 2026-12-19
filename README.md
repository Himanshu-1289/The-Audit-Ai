# The Audit AI 

## Project Overview

This project audits multilingual tokenizer behaviour, reconciles GPU serving capacity with benchmark results, and recommends an approach for making assistant replies more conversational.

## 1. Dataset Used

**Dataset:** FLORES+ (`openlanguagedata/flores_plus`)

- Split: `dev`
- Languages: English, Hindi, Kannada and Tamil
- Total aligned sentences: 997
- Domains: WikiNews, WikiVoyage and WikiBooks
- Matching: Sentences were aligned using shared IDs.

The final evaluation dataset is `A/flores_plus_dev_4lang.csv`.

## 2. Repository Contents

| File | Purpose |
|---|---|
| `A/A.ipynb` | Part A: dataset analysis, tokenizer audit and comparison |
| `A/flores_plus_dev_4lang.csv` | Final four-language evaluation dataset |
| `B/B.ipynb` | Part B: KV-cache, throughput and goodput analysis |
| `C/memo.md` | Part C: recommendation memo |
| `Notebook.md` | Experiment history, findings and conclusions |
| `AI_USAGE.md` | Disclosure of AI assistance |

## 3. Main Results

### Part A — Tokenizer Audit

Compared GPT-2 and XLM-R on the same 997 aligned sentences.

| Language | GPT-2 tokens/word | XLM-R tokens/word |
|---|---:|---:|
| English | 1.2285 | 1.3837 |
| Hindi | 7.7860 | 1.4890 |
| Kannada | 22.6716 | 2.5680 |
| Tamil | 24.6169 | 2.4226 |

XLM-R used approximately 80.9% fewer tokens for Hindi, 88.7% fewer for Kannada and 90.2% fewer for Tamil.

### Part B — Capacity Reconciliation

- KV-cache requirement: **114,688 bytes/token**
- Estimated capacity: **approximately 25 full 4096-token sequences**
- Long-context throughput peaked at batch 24: **1607.4 reported tok/s**
- Batch 24 had zero preemptions.
- Batch 48 had 23 preemptions.
- Batch-24 generated-token goodput: **approximately 200.9 tok/s**

### Part C — Recommendation

Recommended starting with prompt engineering to improve conversational replies in six Indian languages. A small rewriter is the fallback if the prompt approach misses the quality target.

## 4. How to Run

### Requirements

- Python 3
- Jupyter Notebook or VS Code with the Jupyter extension
- pandas
- tiktoken
- regex
- transformers
- sentencepiece

### Install dependencies

Open a terminal in the repository folder and run:

```bash
pip install pandas tiktoken regex transformers sentencepiece
```

### Run the notebooks

Open the repository in VS Code.

1. Open `A/A.ipynb`.
2. Select the Python kernel and run cells from top to bottom.
3. Open `B/B.ipynb` and run cells from top to bottom.
4. Read `C/memo.md` for the Part C recommendation.

The Part A notebook uses the included FLORES+ CSV. The Part B notebook uses the benchmark files supplied with the assignment starter kit; make sure those files are available at the paths referenced in the notebook.

## 5. Limitations

- FLORES+ contains curated written text, not everyday conversational language.
- Only four languages were included in the tokenizer comparison.
- Tokenizer efficiency does not automatically guarantee better model quality or lower serving cost.
- GPU capacity estimates are approximate and depend on runtime memory allocation.
- Native-speaker validation for the conversational recommendation is limited to Hindi and Kannada.

## 6. Reproducibility

The notebooks contain the experiments, calculations and outputs used for the reported results. `Notebook.md` records the experiment history, and `AI_USAGE.md` documents AI assistance and verification.
