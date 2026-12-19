# AI_USAGE.md — Use of AI Assistance

## 1. AI tool used

I used ChatGPT as an assistant during this assignment to make the work process faster, understand technical concepts and organise the results.

## 2. How I used AI

### Part A — Tokenizer Audit

- Took help to explore and check possible datasets for the required languages.
- Used assistance to understand dataset structure, language columns, sentence alignment and missing values.
- Took coding help to load, clean and compare the English, Hindi, Kannada and Tamil data.
- Used assistance to understand tokenizer behaviour, fertility calculations, Unicode code points and grapheme clusters.

### Part B — Capacity Reconciliation

- Took help understanding KV-cache memory calculations and the model specification.
- Used coding assistance to calculate memory requirements and inspect benchmark results.
- Used AI to understand the throughput anomaly, preemptions and latency changes.
- Took help checking the goodput calculations using two independent methods.
- Used assistance to write and organise the B1–B4 explanations.

### Part C — Decision Memo

- Used AI to compare SFT, inference-time rewriting and prompt engineering.
- Took help with back-of-envelope calculations for training data, GPU time and reviewer capacity.
- Used assistance to organise the recommendation, success criteria, kill criterion and day-one experiment.

## 3. Documentation and writing assistance

I also used ChatGPT to:

- Organise the assignment into sections and prepare `NOTEBOOK.md`.
- Explain experimental results in simpler language.
- Prepare tables, calculations and concise written conclusions.
- Check whether the work addressed the assignment requirements.
- Improve the clarity and readability of the final documentation.

## 4. Verification and responsibility

AI-generated suggestions and code were treated as assistance, not automatically accepted as correct.

I ran the code in Jupyter Notebook, checked outputs, compared calculations with the supplied benchmark files and reviewed the results before including them in the assignment.

One example was the initial KV-cache capacity estimate. The first calculation did not subtract model-weight memory. After checking the model specification, I corrected the calculation to include approximately 8.4 GB for model weights and 1.6 GB for runtime overhead. The corrected theoretical capacity was approximately 25 full 4096-token sequences, rather than 43.

I also checked the benchmark goodput calculations independently using both generated tokens divided by wall-clock time and the generated-token fraction of reported throughput.

## 5. Limitations

AI assistance was useful for speeding up coding, understanding technical details and preparing documentation. However, AI-generated explanations and calculations can contain mistakes. Experimental results, code outputs and final conclusions were checked against the available data and notebook results.

All final decisions and submitted conclusions are based on the experiments, calculations and evidence included in this assignment.