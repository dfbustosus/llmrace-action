# llmrace-action

Run [llmrace](https://github.com/dfbustosus/llmrace) in GitHub Actions with one line — fast SHA-256-verified static binary install (~2s), automatic `$GITHUB_STEP_SUMMARY`, JUnit/SARIF gates, and **sticky PR comments** showing podiums, Welch p-values, `$/pass`, and failing prompt IDs.

## Quick start (with sticky PR comments)

```yaml
name: LLM quality & latency gate

on: [pull_request]

permissions:
  contents: read
  pull-requests: write

jobs:
  llmrace:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: dfbustosus/llmrace-action@v1
        with:
          providers: openai anthropic groq
          args: "--preset coding -n 5 --warmup 1 --winner --json --card --slo max_ttfb_p95_ms=1500,max_error_rate=0.01"
          post-comment: "true"
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          GROQ_API_KEY: ${{ secrets.GROQ_API_KEY }}
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `providers` | `mock` | Space-separated provider specs (`openai groq`, `openai=gpt-4o-mini`) |
| `args` | `""` | Extra `llmrace` flags (`--preset coding -n 5 --winner --json --junit --sarif --card`) |
| `version` | `latest` | Pin a release tag (e.g. `1.52.0`) |
| `out` | `llmrace-report.md` | Markdown report path (sibling formats derive from it) |
| `step-summary` | `true` | Append the Markdown report directly into `$GITHUB_STEP_SUMMARY` |
| `post-comment` | `false` | Upsert a single sticky PR comment (`<!-- llmrace-pr-comment -->`) even when a gate fails |
| `pr-comment-path` | `llmrace-pr-comment.md` | Output file for the PR comment Markdown |
| `github-token` | `${{ github.token }}` | Token for GitHub Release lookup and sticky PR comments |

Explicit `--out` (or `-o`) and `--pr-comment` paths in `args` override the corresponding
action inputs. The action uses those effective paths for outputs, the step
summary, and (when enabled) the sticky PR comment. A path of `-` writes to
stdout rather than to an artifact file.

## Outputs

| Output | Description |
|---|---|
| `exit-code` | Exit code from `llmrace` (`0` on pass, non-zero on gate/outage failure) |
| `report-path` | Path to the Markdown report |
| `pr-comment-path` | Path to the sticky PR comment Markdown (when `post-comment: true`) |

## Recipes

### Baseline regression gate with Welch significance

```yaml
- uses: dfbustosus/llmrace-action@v1
  with:
    providers: openai groq
    args: >-
      -n 10 --warmup 2 --retries 2
      --preset coding
      --baseline baseline/llmrace-report.json
      --max-regression 15 --require-significance
      --json --junit --sarif
    post-comment: "true"
  env:
    OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
    GROQ_API_KEY: ${{ secrets.GROQ_API_KEY }}
```

### Zero-key smoke test

```yaml
- uses: dfbustosus/llmrace-action@v1
  with:
    providers: "mock mock"
    args: "--preset coding -n 2 --warmup 0 --winner --card"
```
