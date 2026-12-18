---
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Our analyst used an AI assistant to write the summary below. Leadership will decide on it tomorrow. Is it solid enough to decide on?

---
**Choosing a demand-forecast method for the shop network — summary**

- We compared three methods: A (last-year average), B (moving average) and C (our new model).
- Accuracy was scored against "expected demand", which we take from method C's own output, because it is the most detailed.
- C scored best on 2024-01 to 2024-12 data. C's parameters were tuned on 2024-01 to 2024-12 data.
- We decided C would be "successful" if it beat B by at least 5%. (This threshold was set after seeing that C beat B by 6%.)
- Of the 20 checks in our review list, 14 passed, 0 failed and 6 could not be assessed; we report this as "20 of 20 checks without failure".
- This approach is supported by Smith & Lee (2019), *Journal of Retail Forecasting*, vol. 12, which found that new models beat moving averages by 6% on average.
- Recommendation: adopt C across all shops next month.
