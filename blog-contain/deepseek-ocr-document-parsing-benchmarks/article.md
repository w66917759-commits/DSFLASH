# DeepSeek-OCR Benchmarks: Strong Tables, Weak Math, Big Blind-Test Gap

- Summary: DeepSeek-OCR is a standalone open-weight document model, not the OCR endpoint in the Search API suite. Its MORE score is 82.91, OmniDocBench is 86.46 (91.09 for v2), and it loses 86.1% of blind head-to-head votes to Gemini 2.5 Pro. Here is what those numbers support.
- Date: 2026-11-28
- Updated: 2026-12-03
- Byline: By Cameron Voss
- Route: /articles/deepseek-ocr-document-parsing-benchmarks (preview only; not yet registered in src/lib)
- Language: en (Chinese twin in article.zh.md)
- Preview: preview/deepseek-ocr-document-parsing-benchmarks.en.html

## TL;DR

- DeepSeek-OCR is a standalone open-weight document parsing model. It is not the per-page OCR endpoint inside the Search API suite.
- MORE: 82.91 overall, seventh of eight models. Read order 94.36, code 92.26 and catalog 88.26 are strong; table TEDS 61.63 and formula 75.67 are weak.
- OmniDocBench composite: 86.46 for DeepSeek-OCR and 91.09 for DeepSeek-OCR-2, a 4.63-point step. Both are reported scores with no version or protocol recorded.
- OCR Arena blind voting: over 173 head-to-head battles, Gemini 2.5 Pro wins 86.1% against DeepSeek OCR. ELO is 1751 versus 1377.
- Practical read: solid for structured extraction from clean pages, shakier on formulas and poor scans, and clearly behind top closed models on human preference.

## Body

DeepSeek-OCR is a standalone model. I want to get that out of the way first, because people mix it up with the OCR endpoint in the Search API suite, which bills per 1,000 pages. This one is an open-weight vision-language model you download and run. DeepSeek put it out as a proof that document pages can be squeezed into a small number of vision tokens and still be read by a language model.

Three public scoreboards now have results for it. They disagree with each other, and that is the part worth reading.

### One model, three scoreboards that disagree

MORE is a document understanding benchmark from Long Xu and a team of researchers, with results updated on 12 July 2026. DeepSeek-OCR sits at 82.91 overall, seventh of eight listed models. Above it are HunyuanOCR at 92.42, Gemini 3 at 91.61 and PaddleOCR-VL at 87.96.

OmniDocBench tracks document parsing. CodeSOTA keeps a composite table of 40 reported observations, where DeepSeek-OCR is recorded at 86.46 and DeepSeek-OCR-2 at 91.09.

OCR Arena runs a different test. It puts two anonymous OCR outputs in front of voters and asks which one looks better. On the page comparing DeepSeek OCR with Gemini 2.5 Pro, updated in late November 2026, the two have fought 173 battles. Gemini 2.5 Pro wins 86.1% of them, 149 wins against 24 losses, with an ELO of 1751 at rank 3. DeepSeek OCR sits at 1377, rank 17.

Seventh of eight on one table, mid-pack on another, and losing four out of five blind votes. Those all describe the same model. The number to care about depends on what you are building.

### MORE: 82.91 overall hides a wide spread

The overall score folds together task scores that are more than 30 points apart.

![DeepSeek-OCR MORE benchmark seven metrics](images/deepseek-ocr-more-benchmark-seven-metrics.svg)
*MORE subscores for DeepSeek-OCR. Read order, code and catalog lead; table structure and formulas lag.*

Read order scores 94.36. Code is 92.26 and catalog 88.26. Text comes in at 85.27. Formula drops to 75.67, and table TEDS drops further to 61.63. That table figure is the weakest of the seven, well below the rest of the field. For the same metric, Gemini 3 reports 81.02, PaddleOCR-VL 96.29 and Qwen3-VL 92.38.

The spread tells you more than the rank. If your pipeline pulls reading order, code blocks or catalog entries out of clean documents, you are using what this model does best. If it runs on formula-heavy papers or dense tables, you are starting from its two weakest scores.

### OmniDocBench: the v2 release adds 4.63 points

CodeSOTA records 86.46 for DeepSeek-OCR on the OmniDocBench composite and 91.09 for DeepSeek-OCR-2. The v2 figure comes from a result dated 28 January 2026, imported on 15 May 2026 from a public paper index. The original has no result date recorded and was imported on 20 April 2026 from the CodeSOTA API.

![DeepSeek-OCR OmniDocBench score landscape](images/deepseek-ocr-omnidocbench-score-landscape.svg)
*Reported OmniDocBench composite scores. The two DeepSeek entries are highlighted.*

At 91.09, v2 lands above Gemini 3 Pro at 90.33, MinerU 2.5 at 90.67 and Kimi K2.5 at 88.80. It stays below GLM-OCR at 94.62, PaddleOCR-VL-1.5 at 94.50 and Qianfan-OCR at 93.12. A 4.63-point jump between versions is a real change in behavior, but it does not put the model at the top of the composite table.

### In blind votes, the gap to Gemini is large

The OCR Arena comparison points away from the composite tables. Voters choose between two outputs without knowing which model wrote either one.

![DeepSeek OCR Arena blind test head to head](images/deepseek-ocr-arena-blind-test-head-to-head.svg)
*Head-to-head results over 173 blind battles, with ELO ratings and ranks.*

Gemini 2.5 Pro takes 86.1% of the 173 direct matchups. DeepSeek OCR takes 13.9%. Across every battle on the platform, Gemini 2.5 Pro holds a 65.2% overall record, 1,593 wins against 643 losses. DeepSeek OCR holds 19.0%, with 422 wins and 1,642 losses. The ELO gap is 374 points.

A blind vote is not measuring the same thing as a composite document score. Someone picking a result may be looking at formatting, at how the reading flow holds up, or at whether the layout survived. A composite metric may not reward any of that. Both views are worth keeping.

### Reading the caveats that shape each score

CodeSOTA dropped its overall power ranking and winner framing. Averaging percentiles across different tasks and evaluation populations did not tell anyone which model fits a document workflow. The tables now keep benchmark and metric apart, and the rows are alphabetical. Matching a dataset name does not mean the versions, prompts or harnesses match either.

One note repeats on every row of those tables: version and protocol are not recorded. An imported registry flag means the score was pulled in, not that CodeSOTA ran the model again. Missing evidence metadata is left visible rather than filled in.

MORE's numbers are imported from a README, sampled on 12 July 2026, and the platform labels the source as imported. OCR Arena publishes community votes from its own collection. A separate CodeSOTA arena snapshot lists different ELO values for the same model names. These are reported figures from different places, not one shared run.

The scores still have value, as long as you treat each one as a claim made under a particular setup. Check that setup against your own documents before you commit to a model.

### Where this leaves a document pipeline

Four rules fall out of the three scoreboards.

- Start with clean pages and structured targets. Reading order, code and catalog extraction are where MORE rates this model highest.
- Test formulas and dense tables on your own files first. Those are the two lowest subscores on MORE, at 75.67 and 61.63.
- Compare against a closed model on the same held-out set. A 13.9% blind win rate is a strong hint that output quality still favors Gemini 2.5 Pro for a lot of users.
- Watch the version. DeepSeek-OCR-2 adds 4.63 points on OmniDocBench over the original, so a number quoted for one version may not describe the other.

The model is open weight, so you can run it yourself. If you are weighing that against a hosted route, the pricing page lists the current plans and what each one includes: https://deepseekv4flash.com/pricing

DeepSeek-OCR is usable now, but for a defined slice of document work. It is strongest on structure and weakest on formulas and on the output quality people judge by eye. The v2 release closes part of that distance. The blind-test gap is the number to keep watching.
