# review-kit

> Runs on a generative AI model. A person must make the final check of every result. · 생성형 AI 위에서 동작하며 결과는 사람이 최종 확인합니다.
>
> A review aid only — not a legal or audit opinion. · 점검 보조 도구일 뿐이며 법률·감사 의견이 아닙니다.

Two review skills for Claude Code. Each one returns the same kind of verdict table every time, so a review leaves a record you can compare later.

| Skill | What it checks | Who it is for |
|:--|:--|:--|
| first-visitor-review | A screen or document, as a first-time user would see it. Returns a 10-question table and up to 5 fixes. | Anyone about to call a prototype, a delivered screen or a guide "done" |
| ai-output-check | An AI-written report or analysis, against 15 questions. Returns a Pass / Fail / Cannot judge table and the top fixes. | Anyone about to rely on, send or publish an AI-written report |

## How to ask

1. Ask in plain words, for example:
   - "Review my local preview page as a first-time visitor would."
   - "Can I trust this report before I send it to a customer?" (paste the report or give a file path)
2. Or name the skill directly: review-kit:first-visitor-review or review-kit:ai-output-check.

Tested with requests written in English and in Korean.

How long it takes, in our test runs: a pasted document took well under a minute; a screen review with a browser took about 2.5 to 7 minutes. Token use depends on the model and the size of what you review.

## first-visitor-review

Reviews a screen or a document the way a first-time user would. The reviewer does not read the source code; it only opens the page, clicks and reads. It answers ten plain questions:

1. What is this? 2. Is it for me? 3. What do I press first? 4. What does it cost, and how long does it take? 5. What is saved, and who sees it? 6. Can I undo? 7. How do I reach a person? 8. Where am I? 9. Why is this button disabled? 10. What happens next?

Use it before you call something "done". Passing tests and being understandable to a new user are different checks.

Example output (shortened):

> | Question            | Verdict | Reason                                   |
> | Q4 Cost and time    | No      | "Pro features are available" — no price  |
> | Q7 Reach a person   | No      | Only "See the docs"                      |
> Fixes (most severe first): 1. Cost is hidden · say what is free and what Pro costs · first bullet

## ai-output-check

Checks an AI-generated analysis or report before anyone relies on it. The fifteen questions (all fifteen appear in every result table; the full list is also in section 2 of the skill's own instructions) catch the usual ways a convincing report goes wrong, such as one observation stated as a rule, "nothing found" without the search scope, numbers without an as-of date (the date the number was true), citations that do not exist, and guesses written as facts.

Each question gets **Pass**, **Fail** or **Cannot judge** (the document gives no evidence either way; this is never counted as a pass), with the sentence it rests on.

Example output (shortened):

> | # | Result | Reason                                                         |
> | 1 | Fail   | "42 orders last Saturday" is used to claim weekly growth      |
> | 8 | Fail   | 18,400 won and 3,100 won have no as-of date                    |
> Top fixes: 1. Replace the growth claim with week-by-week counts · item 1

- It does not decide whether a conclusion is true, only whether the document has earned trust.
- It does not replace legal, medical, tax or financial advice.

## Requirements and data

- Both skills are instructions only: nothing runs on its own and no servers are included.
- first-visitor-review on a screen needs a headless browser that Claude Code can drive. It works on local addresses and local files. Screenshots go to a temporary folder and should stay out of your repository. Reviewing a document needs no browser.
- ai-output-check opens the sources the report cites, so those links are fetched. A source it cannot open is marked "unverified".
- Neither skill sends results anywhere. The review appears in your Claude Code session like any other answer.
- One review pass by an AI model is a signal, not proof. Real users and domain experts still matter.

## Version history

- 0.1.9 — README wording only: two file names in running text are replaced with plain words.
- 0.1.8 — Listing details only: the support link line is restored exactly as in 0.1.2.
- 0.1.7 — Listing details only: the documentation link added in 0.1.5 is removed.
- 0.1.6 — Report formats are shown as quoted blocks instead of code blocks. first-visitor-review now keeps every fix inside its list of at most five. Search keywords were added in 0.1.5.
- 0.1.2 — First listed version.

## Questions and issues

Open an issue in this plugin's repository. To report a security problem privately, see the security policy at the repository root.

