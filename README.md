# llmrace-action

[llmrace](https://github.com/dfbustosus/llmrace) in your CI with one line:
race LLM providers head-to-head — latency, TTFB, tokens/s, p95, cost —
with statistical significance verdicts and regression gates.

```yaml
- uses: dfbustosus/llmrace-action@v1
  with:
    providers: openai groq
    args: "-n 5 --warmup 1 --winner --json"
  env:
    OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
    GROQ_API_KEY: ${{ secrets.GROQ_API_KEY }}
```

## Inputs

| input | default | description |
|---|---|---|
| `providers` | `mock` | space-separated provider ids |
| `args` | — | extra llmrace flags (`-n 5 --warmup 1 --winner --json`) |
| `version` | `latest` | pin a release (e.g. `1.3.0`) |

## Recipes

**Latency gate with significance** (fail only on real regressions):

```yaml
- uses: dfbustosus/llmrace-action@v1
  with:
    providers: openai groq
    args: >-
      -n 10 --warmup 2 --retries 2
      --baseline baseline/llmrace-report.json
      --max-regression 15 --require-significance
```

**Zero-key smoke test** (validates the workflow itself):

```yaml
- uses: dfbustosus/llmrace-action@v1
# providers defaults to mock — needs no keys
```

Reports land in `llmrace-report.md` / `.json`; upload them with
`actions/upload-artifact`.
