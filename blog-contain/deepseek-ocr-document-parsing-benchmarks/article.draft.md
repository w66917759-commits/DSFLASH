# DeepSeek-OCR Benchmarks (Nov 2026): Strong Tables, Weak Formulas, and a Blind-Test Gap

- Summary: DeepSeek-OCR is a standalone open-weight document model, not the OCR endpoint in the Search API suite. Its MORE score is 82.91, OmniDocBench is 86.46 (91.09 for v2), and it loses 86.1% of blind head-to-head votes to Gemini 2.5 Pro. Here is what those numbers support.
- Date: 2026-11-28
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

DeepSeek-OCR is a standalone model. That point is worth stating up front, because it is easy to confuse with the OCR endpoint in the Search API suite, which is billed per 1,000 pages. They are different products. The one discussed here is an open-weight vision-language model you can download and run, released as a proof that document pages can be compressed into a small number of vision tokens while staying readable to a language model.

Three public scoreboards now carry results for it. They do not agree, and the disagreement is the useful part.

### One model, three scoreboards that disagree

MORE is a document understanding benchmark created by Long Xu and a team of researchers. Its results were updated on 12 July 2026. DeepSeek-OCR sits at 82.91 overall, seventh of eight listed models, behind HunyuanOCR at 92.42, Gemini 3 at 91.61 and PaddleOCR-VL at 87.96.

OmniDocBench is a document parsing benchmark tracked by CodeSOTA. Its composite table holds 40 reported observations. DeepSeek-OCR is recorded at 86.46 and DeepSeek-OCR-2 at 91.09.

OCR Arena measures something else entirely. It runs blind head-to-head battles in which voters see two anonymous OCR outputs and pick the better one. On the comparison page against Gemini 2.5 Pro, updated in late November 2026, the two models have fought 173 battles. Gemini 2.5 Pro wins 86.1% of them, with 149 wins and 24 losses. Its ELO is 1751 at rank 3. DeepSeek OCR sits at 1377, rank 17.

A model that is seventh of eight on one table can still be competitive on a composite score, and still lose most blind votes. All three statements are true.

### MORE: 82.91 overall hides a wide spread

The overall number flattens a set of task scores that differ by more than 30 points.

![DeepSeek-OCR MORE benchmark seven metrics](images/deepseek-ocr-more-benchmark-seven-metrics.svg)
*MORE subscores for DeepSeek-OCR. Read order, code and catalog lead; table structure and formulas lag.*

Read order scores 94.36. Code scores 92.26 and catalog scores 88.26. Text comes in at 85.27. Then the curve drops. Formula scores 75.67 and table TEDS scores 61.63. That table number is the weakest of the seven and it sits well below the field. On the same table metric, Gemini 3 reports 81.02, PaddleOCR-VL 96.29 and Qwen3-VL 92.38.

For a developer, this profile is more informative than the rank. A pipeline that extracts reading order, code blocks or catalog entries from clean documents is working with the model's strongest abilities. A pipeline built around formula-heavy papers or dense tables is starting with its two weakest ones.

### OmniDocBench: the v2 release adds 4.63 points

CodeSOTA records DeepSeek-OCR at 86.46 on the OmniDocBench composite and DeepSeek-OCR-2 at 91.09. The second figure comes from a result dated 28 January 2026 and imported on 15 May 2026, sourced from a public paper index. The original's result date is not recorded and was imported on 20 April 2026 from the CodeSOTA API.

![DeepSeek-OCR OmniDocBench score landscape](images/deepseek-ocr-omnidocbench-score-landscape.svg)
*Reported OmniDocBench composite scores. The two DeepSeek entries are highlighted.*

At 91.09, DeepSeek-OCR-2 lands above Gemini 3 Pro at 90.33, MinerU 2.5 at 90.67 and Kimi K2.5 at 88.80. It remains below GLM-OCR at 94.62, PaddleOCR-VL-1.5 at 94.50 and Qianfan-OCR at 93.12. The 4.63-point jump between versions is a real improvement, but it does not put the model at the top of the composite table.

### In blind votes, the gap to Gemini is large

The OCR Arena comparison tells a different story from the composite tables. Voters see two outputs and choose the better one without knowing which model produced either.

![DeepSeek OCR Arena blind test head to head](images/deepseek-ocr-arena-blind-test-head-to-head.svg)
*Head-to-head results over 173 blind battles, with ELO ratings and ranks.*

Gemini 2.5 Pro wins 86.1% of the 173 direct matchups. DeepSeek OCR wins 13.9%. Across all battles on the platform, Gemini 2.5 Pro holds a 65.2% overall record, with 1,593 wins and 643 losses. DeepSeek OCR holds 19.0%, with 422 wins and 1,642 losses. The ELO gap is 374 points.

Blind preference is not the same target as a composite document score. A voter may reward clean formatting, correct reading flow or faithful reproduction of a layout, in ways a composite metric does not capture. That is precisely why the two views should be read together.

### Why the numbers do not line up

CodeSOTA removed its overall power ranking and winner framing. Averaging percentiles across different tasks and evaluation populations did not answer which model suits a particular document workflow. The tables now separate benchmark from metric, and rows are alphabetical because matching a dataset name does not establish matching versions, prompts or harnesses.

Every row in these CodeSOTA tables carries the same note: version and protocol are not recorded. An imported registry flag means a score was pulled in, not that CodeSOTA reproduced the run. Missing evidence metadata stays visible rather than being filled in.

MORE's figures come from an imported README, sampled on 12 July 2026, and the platform labels the source as imported. OCR Arena reports community votes from a separate collection, and a different CodeSOTA arena snapshot lists different ELO values for the same model names. These are reported figures from different collections, not one shared experiment.

None of that makes the numbers useless. It sets the right weight for them. Treat each score as a claim under a specific setup, and check that setup against your own documents before making a choice.

### Where this leaves a document pipeline

Four practical rules follow from the three scoreboards.

- Start with clean pages and structured targets. Reading order, code and catalog extraction are where MORE rates this model highest.
- Test formulas and dense tables on your own files first. Those are the two lowest subscores on MORE, at 75.67 and 61.63.
- Compare against a closed model on the same held-out set. The 13.9% blind win rate is a strong signal that output quality, not just accuracy, still favors Gemini 2.5 Pro for many users.
- Watch the version. DeepSeek-OCR-2 adds 4.63 points on OmniDocBench over the original, so results quoted for one version may not describe the other.

The model is open weight, so self-hosting is an option. If you are weighing that against a hosted route, the pricing page lists the current plans and what each includes: https://deepseekv4flash.com/pricing

The short answer is that DeepSeek-OCR is usable today for a defined slice of document work, strongest on structure and weakest on formulas and human-judged output quality. The v2 release narrows part of that gap. The blind-test gap remains the number to watch.
