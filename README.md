# review-kit

> Runs on a generative AI model. A person must make the final check of every result. · 생성형 AI 위에서 동작하며 결과는 사람이 최종 확인합니다.
>
> A review aid only — not a legal or audit opinion. · 점검 보조 도구일 뿐이며 법률·감사 의견이 아닙니다.

A Claude Code plugin with two review skills:

- **first-visitor-review** — checks a screen or document the way a first-time user would (10 questions, up to 5 fixes).
- **ai-output-check** — checks an AI-written report against 15 questions before anyone relies on it (Pass / Fail / Cannot judge).

## Install

```
/plugin marketplace add espro-labs/review-kit
/plugin install review-kit@review-kit
```

Full guide, examples and data notes: [`plugins/review-kit/README.md`](plugins/review-kit/README.md)

## Support

- Questions and bugs: open an issue in this repository.
- Security reports: see [`SECURITY.md`](SECURITY.md).

## License

MIT — see [`LICENSE`](LICENSE).
