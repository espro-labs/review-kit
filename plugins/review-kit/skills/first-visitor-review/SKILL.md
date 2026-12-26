---
name: first-visitor-review
description: Review a screen or document the way a first-time user would, without reading the source code. Produces a 10-question table (yes / partly / no, each with a one-line reason) and up to 5 fixes ranked by severity. 처음 온 사용자 시선의 화면·문서 검수 — 10문항 표와 개선안 5. Use when checking a prototype, a screen before handover, onboarding docs, or "would a new user get this?".
---


# First-visitor review

> Runs on a generative AI model. A person must make the final check of every result. · 생성형 AI 위에서 동작하며 결과는 사람이 최종 확인합니다.

Check whether someone who has never seen this product can understand it and finish the task. This is a separate check from "tests pass".

## 0. Ground rules
- Targets: local preview addresses on this computer, local HTML files, or local document files. Do not open third-party sites unless the user names them.
- The reviewer must **not read source files**. Judge only by what is visible and clickable.
- Report honestly: one run by one model reviewer is a signal, not proof. Always fill the "limits" line.

## 1. Inputs
| Field | Required | Default |
|:--|:-:|:--|
| Target (address or file; several → A, B, …) | yes | — |
| User role | | "a person using this for the first time" |
| Point-of-view notes (who the user is, what they must not miss) | | none |

## 2. The 10 questions
If point-of-view notes exist, turn each of their rules into one question first, then fill the remaining slots from the list below, top to bottom, up to **10 total**.

| # | Question (things a first-time user loses out on if unclear) |
|:-:|:--|
| Q1 | Can I tell what this is from the first screen, in one sentence? |
| Q2 | Can I tell whether it is meant for me? |
| Q3 | Is the first action obvious? |
| Q4 | Do I know the cost, effort, or time before starting? |
| Q5 | Do I know what is saved or recorded, and who can see it? |
| Q6 | Can I undo or cancel a mistake? |
| Q7 | If I get stuck, can I see how to reach a person? |
| Q8 | Can I see where I am and what steps remain? |
| Q9 | When a button is disabled, does it say why? |
| Q10 | When I finish, do I know what happens next? |

No taste questions ("is it pretty?", "is it modern?").

## 3. Run
**Screens** — hand this brief (fill the braces) to a reviewer agent:
> You are reviewing as {user role}.
> Rule: do not open, read, or search the target's source files. Judge only from the browser.
>
> Open each target with a headless browser at desktop (1280x900) and phone (360x780) widths.
> Save full-page screenshots to a temporary folder, look at them, and actually click the buttons and fill the fields.
> Targets: {A: …, B: …}
> If a target allows only one entry per link (invite links, single sessions), use one browser, one context, and one page from start to finish; for the phone width, resize the same page instead of opening a new one.
> Before pressing a button that cannot be undone, re-read the text on the screen first.
>
> For each target, answer yes / no / partly with a one-line reason:
> {Q1 … Q10}
> Also note: anything that breaks at phone width, anything that breaks with long text or many items, and dead ends (no way back).
>
> Final answer (under 900 characters): ① target × question table ② up to 5 fixes, most severe first, each as "problem · direction · where" ③ screenshot file names.
> Close the browser when done and confirm no browser process is left running.

**Documents** — give the reviewer only the document (no drafting notes) and reword the questions for "someone reading this for the first time". Replace the phone-width check with "long tables, undefined terms".

## 4. Report format
> ### First-visitor review — {target} · {user role} · YYYY-MM-DD
> | Question | A | B |
> | Q1 … | yes | partly — reason |
> | Total | yes n · partly n · no n | |
> Fixes (most severe first): 1. problem · direction · where …
> Recheck: after fixing, re-click only the changed behaviour → "rechecked ✅"
> Limits: single run · model reviewer · no human users
> This result was written by generative AI. · 이 결과는 생성형 AI로 작성되었습니다.

Always end the report with the generative-AI line above, even when shortening it.

- Give five fixes at most, all inside the numbered list. Do not add a separate "smaller fix" or "also" line after it; leave lesser points out or mention them under Limits.
- When a fix touches a consent or refusal choice, keep both choices equally easy: make the wanted path clearer instead of making refusal harder.
- Keep screenshots out of the repository.
