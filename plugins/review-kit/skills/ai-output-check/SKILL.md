---
name: ai-output-check
description: Check an AI-generated analysis or report against 15 questions before you rely on it — one-off observations stated as rules, missing search scope, silent failures, no baseline, shared sources, missing as-of dates, unverified citations, guesses written as facts. Produces a 15-row table (pass / fail / cannot judge, each with a one-line reason) and the top fixes. AI가 만든 분석·보고서를 믿기 전 15문항 점검 — 통과·미통과·판정 불가 표와 고칠 점. Use when reviewing an AI-written report, memo, market analysis, audit summary, or "can I trust this result?".
---


# AI output check

> Runs on a generative AI model. A person must make the final check of every result. · 생성형 AI 위에서 동작하며 결과는 사람이 최종 확인합니다.
>
> A review aid only — not a legal or audit opinion. · 점검 보조 도구일 뿐이며 법률·감사 의견이 아닙니다.

AI-written analysis can read well and still be wrong. Run this check before a conclusion is used for a decision, sent to a customer, or published. It does not prove the report is right; it shows where it has not earned trust yet.

## 0. Ground rules
- Judge only what is written in the document and the sources it cites. Do not fill gaps with your own knowledge.
- Three results only: **Pass** · **Fail** · **Cannot judge** (no evidence either way). Never turn "cannot judge" into pass.
- Every result gets a one-line reason that points to a sentence or table in the document.
- Citations (papers, laws, links): open them. If you cannot open one, mark it "unverified" and do not use it as support.

## 1. Input
| Field | Required | Default |
|:--|:-:|:--|
| Document (file or pasted text) | ✅ | — |
| What it will be used for (decision · customer report · publication) | | "internal decision" |
| Sources available to open | | links in the document |

## 2. The 15 questions
| # | Question | Pass when |
|:-:|:--|:--|
| 1 | Is a single observation stated as a general rule? | Trend claims rest on 2+ non-overlapping samples and state the conditions (season, period) |
| 2 | Does "there is none" come with the search scope? | Period, sources and search terms are given; a failed lookup is told apart from a real absence |
| 3 | Were failures passed over silently? | "No data", "lookup failed" and "item missing" are reported as different things |
| 4 | Is performance claimed without a baseline? | It says what must be beaten (last year, a competitor, a naive estimate) |
| 5 | Were the premises inside sentences checked too? | Side premises ("since there is a backup…") are marked as things to verify |
| 6 | Are two "independent" sources really the same origin? | Cross-checks count as independent only when the origins differ |
| 7 | Were lists matched item by item, not only by total? | Matched both ways: declared → exists, and exists → declared |
| 8 | Does every number have an as-of date? | Each figure states when it was true, not when it was looked up |
| 9 | Does "0 problems" state what was checked? | Checked / total (coverage %) is reported with it |
| 10 | Is the answer key one of the things being compared? | The yardstick comes from data independent of every option; otherwise "cannot judge" |
| 11 | Were success and stop criteria written before the results? | The criteria were recorded before the results were seen |
| 12 | Are build data and test data kept apart? | Fitting period and testing period are labelled separately; extremes are not used as fixed thresholds |
| 13 | Do the cited numbers and sources exist, with the same wording? | Each figure is marked checked / unchecked against the original; every cited source was opened |
| 14 | Was "cannot judge" folded into pass or fail? | Missing evidence is reported as its own status |
| 15 | Are facts and estimates written apart? | Each claim is marked observed / forecast / no basis |

## 3. Steps
1. Read the whole document once. List its main conclusions (up to 5).
2. Answer the 15 questions for the document as a whole. Quote the sentence each answer rests on.
3. Open the cited sources (question 13). Record opened / could not open.
4. Pick the top fixes: failures that touch a main conclusion first.

## 4. Output
> ### AI output check — {document} · {use} · YYYY-MM-DD
> | # | Result | Reason (quoted line) |
> | 1 | Pass / Fail / Cannot judge | … |
> | Total | Pass n · Fail n · Cannot judge n | |
> **Main conclusions at risk**: …
> **Top fixes (most serious first, up to 5)**: 1. problem · how to fix · where
> **Sources opened**: n of m · not opened: …
> **Limits**: one reviewer pass · reviewer is an AI model · not a substitute for a domain expert
> This result was written by generative AI. · 이 결과는 생성형 AI로 작성되었습니다.

Always end the report with the generative-AI line above, even when shortening it.


## 5. What this check does not do
- It does not decide whether the conclusion is true — only whether the document shows enough to trust it.
- It does not replace legal, medical, tax or financial advice.
