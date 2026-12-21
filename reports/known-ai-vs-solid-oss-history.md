# Rolling benchmark history: Known AI repos vs older solid OSS repos

Latest update: 2026-12-21
History dir: `benchmarks/history/known-ai-vs-solid-oss/`
Pinned baseline snapshot: `benchmarks/results/known-ai-vs-solid-oss.json` (2026-04-26)
Pinned baseline analyzer version: 0.3.0

## Goal

Compare a cohort of known AI-generated JavaScript/TypeScript repos against well-regarded OSS repos, with the mature-OSS cohort pinned to the latest default-branch commit on or before 2025-01-01, using exact commit SHAs and normalized analyzer metrics. This rolling history tracks the same repos at the default-branch revision that existed at each recorded run time so the benchmark can show movement over time.

## Refresh

```bash
bun run benchmark:history
```

To backfill earlier weekly points honestly, rerun the history job with a past timestamp so each repo resolves the default-branch commit that existed at that time:

```bash
bun run benchmark:history --recorded-at 2026-04-06T12:00:00Z
```

## Latest analyzer revisions

- `0.4.0` @ `0364ec5` — 18 latest repo snapshots

## Latest cohort medians

| Cohort | Repo count | Median current blended | Median score/file | Median findings/file |
|---|---:|---:|---:|---:|
| explicit-ai | 9 | **3.71** | 1.27 | 0.33 |
| mature-oss | 9 | **1.00** | 0.20 | 0.07 |

## AI cohort latest standings

| Repo | Points | Trend (pinned) | Latest ref | Current blended | Latest pinned | Highest pinned | Δ prev (pinned) | Δ first (pinned) | Score/file | Findings/file |
|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| [redwoodjs/agent-ci](https://github.com/redwoodjs/agent-ci) | 40 | ▅▅▅▅▅▅▅▅ | `main@c8597bb` | **4.67** | **9.01** | **9.62** | 0.00 | +5.10 | 1.33 | 0.40 |
| [jiayun/DevWorkbench](https://github.com/jiayun/DevWorkbench) | 40 | ▅▅▅▅▅▅▅▅ | `main@27f0d1a` | **4.66** | **8.99** | **8.99** | 0.00 | +5.59 | 1.26 | 0.47 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 40 | ▅▄▄▂▁▂▇█ | `main@da01dfc` | **3.95** | **7.62** | **7.82** | +0.01 | +4.69 | 1.31 | 0.34 |
| [garrytan/gstack](https://github.com/garrytan/gstack) | 40 | █▆▅▄▁▂▃▃ | `main@6c7cbe3` | **3.81** | **7.34** | **11.92** | +0.01 | +0.97 | 1.35 | 0.40 |
| [emdash-cms/emdash](https://github.com/emdash-cms/emdash) | 38 | ▂▂▁▂▂▃▃█ | `main@43af837` | **3.61** | **6.95** | **6.95** | +0.19 | +4.77 | 1.28 | 0.33 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) | 40 | ▁▁▇▇▇▇██ | `main@5547a0c` | **2.03** | **3.91** | **3.91** | 0.00 | +3.11 | 0.58 | 0.21 |
| [cloudflare/vinext](https://github.com/cloudflare/vinext) | 40 | █▇▇▆▃▃▃▁ | `main@f51bb36` | **1.71** | **3.30** | **4.11** | -0.07 | +1.31 | 0.37 | 0.10 |
| [FullAgent/fulling](https://github.com/FullAgent/fulling) | 40 | ▅▅▅▅▅▅▅▅ | `main@f48efce` | **1.37** | **2.64** | **10.28** | 0.00 | +0.48 | 0.20 | 0.05 |
| [robinebers/openusage](https://github.com/robinebers/openusage) | 40 | n/a | `main@1644139` | **n/a** | **n/a** | **6.56** | n/a | n/a | n/a | n/a |

## Mature OSS cohort latest standings

| Repo | Points | Trend (pinned) | Latest ref | Current blended | Latest pinned | Highest pinned | Δ prev (pinned) | Δ first (pinned) | Score/file | Findings/file |
|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| [umami-software/umami](https://github.com/umami-software/umami) | 40 | ▁▁▆▆▆███ | `master@71b7be5` | **1.67** | **3.22** | **3.22** | 0.00 | +2.17 | 0.36 | 0.10 |
| [vitejs/vite](https://github.com/vitejs/vite) | 40 | ▁▁▄▅▅▅▆█ | `main@52ae00d` | **1.24** | **2.39** | **2.39** | +0.09 | +0.87 | 0.19 | 0.06 |
| [withastro/astro](https://github.com/withastro/astro) | 40 | █▇▅▄▃▃▁▄ | `main@a41bed2` | **1.24** | **2.39** | **2.49** | +0.03 | +0.84 | 0.20 | 0.07 |
| [mikaelbr/node-notifier](https://github.com/mikaelbr/node-notifier) | 40 | ▅▅▅▅▅▅▅▅ | `master@03e8e66` | **1.21** | **2.34** | **2.68** | 0.00 | +1.93 | 0.22 | 0.11 |
| [pmndrs/zustand](https://github.com/pmndrs/zustand) | 40 | ▁███████ | `main@e76346b` | **1.00** | **1.93** | **1.93** | 0.00 | +0.54 | 0.29 | 0.12 |
| [payloadcms/payload](https://github.com/payloadcms/payload) | 40 | ▁▃▅█▆▇██ | `main@c3bb921` | **0.90** | **1.74** | **1.74** | +0.01 | +0.42 | 0.16 | 0.05 |
| [egoist/tsup](https://github.com/egoist/tsup) | 40 | ▅▅▅▅▅▅▅▅ | `main@198479b` | **0.79** | **1.52** | **1.52** | 0.00 | +0.60 | 0.15 | 0.06 |
| [sindresorhus/execa](https://github.com/sindresorhus/execa) | 40 | ███▁▁▁▁▁ | `main@6f856d5` | **0.68** | **1.31** | **1.31** | 0.00 | +0.42 | 0.12 | 0.03 |
| [vercel/hyper](https://github.com/vercel/hyper) | 40 | ▁███████ | `canary@890a332` | **0.50** | **0.96** | **0.96** | 0.00 | +0.55 | 0.67 | 0.16 |

## Table legend

- `Current blended` = latest repo score vs the current mature-OSS medians from the same rolling run.
- `Latest pinned` = latest repo score vs the frozen pinned mature-OSS baseline snapshot.
- `Highest pinned` = highest stored repo score on that same pinned baseline.
- `Δ prev (pinned)` = latest pinned - previous week's pinned score.
- `Δ first (pinned)` = latest pinned - first stored pinned score for that repo.

## Biggest increases vs previous week

- [emdash-cms/emdash](https://github.com/emdash-cms/emdash) — +0.19 vs previous week (pinned blended)
- [vitejs/vite](https://github.com/vitejs/vite) — +0.09 vs previous week (pinned blended)
- [withastro/astro](https://github.com/withastro/astro) — +0.03 vs previous week (pinned blended)
- [openclaw/openclaw](https://github.com/openclaw/openclaw) — +0.01 vs previous week (pinned blended)
- [garrytan/gstack](https://github.com/garrytan/gstack) — +0.01 vs previous week (pinned blended)

## Biggest decreases vs previous week

- [cloudflare/vinext](https://github.com/cloudflare/vinext) — -0.07 vs previous week (pinned blended)

## Notes

- `Trend (pinned)` is a mini sparkline of the repo's stored pinned-blended values across recent weekly points.
- Each repo stores one JSONL datapoint per UTC week; reruns in the same week replace that week's datapoint instead of appending duplicates.
- Older backfills can have fewer points for newer repos because the history job skips weeks before a repo had any commit on its current default branch.
- The existing pinned benchmark report remains the reproducible source of truth for exact SHA-based benchmark claims.
