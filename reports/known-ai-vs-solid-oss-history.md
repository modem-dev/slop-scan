# Rolling benchmark history: Known AI repos vs older solid OSS repos

Latest update: 2026-12-28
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

- `0.4.0` @ `ee7935c` — 18 latest repo snapshots

## Latest cohort medians

| Cohort | Repo count | Median current blended | Median score/file | Median findings/file |
|---|---:|---:|---:|---:|
| explicit-ai | 9 | **3.78** | 1.27 | 0.33 |
| mature-oss | 9 | **1.00** | 0.20 | 0.07 |

## AI cohort latest standings

| Repo | Points | Trend (pinned) | Latest ref | Current blended | Latest pinned | Highest pinned | Δ prev (pinned) | Δ first (pinned) | Score/file | Findings/file |
|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| [redwoodjs/agent-ci](https://github.com/redwoodjs/agent-ci) | 41 | ▅▅▅▅▅▅▅▅ | `main@c8597bb` | **4.70** | **9.01** | **9.62** | 0.00 | +5.10 | 1.33 | 0.40 |
| [jiayun/DevWorkbench](https://github.com/jiayun/DevWorkbench) | 41 | ▅▅▅▅▅▅▅▅ | `main@27f0d1a` | **4.69** | **8.99** | **8.99** | 0.00 | +5.59 | 1.26 | 0.47 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 41 | ▄▄▂▁▂▇██ | `main@0866a23` | **3.98** | **7.62** | **7.82** | +0.00 | +4.69 | 1.32 | 0.34 |
| [garrytan/gstack](https://github.com/garrytan/gstack) | 41 | ▇▆▅▁▂▄▄█ | `main@a6c82ef` | **3.94** | **7.55** | **11.92** | +0.21 | +1.18 | 1.35 | 0.41 |
| [emdash-cms/emdash](https://github.com/emdash-cms/emdash) | 39 | ▂▁▂▂▃▃██ | `main@ac0af6d` | **3.62** | **6.95** | **6.95** | 0.00 | +4.77 | 1.28 | 0.33 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) | 41 | ▁▇▇▇▇███ | `main@e1a3682` | **2.03** | **3.90** | **3.91** | -0.02 | +3.10 | 0.58 | 0.20 |
| [cloudflare/vinext](https://github.com/cloudflare/vinext) | 41 | ██▆▄▃▃▂▁ | `main@6d6e74f` | **1.71** | **3.27** | **4.11** | -0.03 | +1.28 | 0.36 | 0.10 |
| [FullAgent/fulling](https://github.com/FullAgent/fulling) | 41 | ▅▅▅▅▅▅▅▅ | `main@f48efce` | **1.38** | **2.64** | **10.28** | 0.00 | +0.48 | 0.20 | 0.05 |
| [robinebers/openusage](https://github.com/robinebers/openusage) | 41 | n/a | `main@0fe6620` | **n/a** | **n/a** | **6.56** | n/a | n/a | n/a | n/a |

## Mature OSS cohort latest standings

| Repo | Points | Trend (pinned) | Latest ref | Current blended | Latest pinned | Highest pinned | Δ prev (pinned) | Δ first (pinned) | Score/file | Findings/file |
|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| [umami-software/umami](https://github.com/umami-software/umami) | 41 | ▁▆▆▆████ | `master@71b7be5` | **1.68** | **3.22** | **3.22** | 0.00 | +2.17 | 0.36 | 0.10 |
| [withastro/astro](https://github.com/withastro/astro) | 41 | █▅▄▄▃▁▄▄ | `main@828cedf` | **1.25** | **2.39** | **2.49** | 0.00 | +0.84 | 0.20 | 0.07 |
| [vitejs/vite](https://github.com/vitejs/vite) | 41 | ▁▄▅▅▅▆█▇ | `main@744c1c3` | **1.23** | **2.35** | **2.39** | -0.04 | +0.83 | 0.18 | 0.06 |
| [mikaelbr/node-notifier](https://github.com/mikaelbr/node-notifier) | 41 | ▅▅▅▅▅▅▅▅ | `master@03e8e66` | **1.22** | **2.34** | **2.68** | 0.00 | +1.93 | 0.22 | 0.11 |
| [pmndrs/zustand](https://github.com/pmndrs/zustand) | 41 | ███████▁ | `main@6fd8b39` | **1.00** | **1.92** | **1.93** | -0.01 | +0.53 | 0.29 | 0.12 |
| [payloadcms/payload](https://github.com/payloadcms/payload) | 41 | ▁▄█▆▇███ | `main@e2ef403` | **0.91** | **1.74** | **1.74** | 0.00 | +0.42 | 0.16 | 0.05 |
| [egoist/tsup](https://github.com/egoist/tsup) | 41 | ▅▅▅▅▅▅▅▅ | `main@198479b` | **0.79** | **1.52** | **1.52** | 0.00 | +0.60 | 0.15 | 0.06 |
| [sindresorhus/execa](https://github.com/sindresorhus/execa) | 41 | ██▁▁▁▁▁▁ | `main@6f856d5` | **0.68** | **1.31** | **1.31** | 0.00 | +0.42 | 0.12 | 0.03 |
| [vercel/hyper](https://github.com/vercel/hyper) | 41 | ▅▅▅▅▅▅▅▅ | `canary@890a332` | **0.50** | **0.96** | **0.96** | 0.00 | +0.55 | 0.67 | 0.16 |

## Table legend

- `Current blended` = latest repo score vs the current mature-OSS medians from the same rolling run.
- `Latest pinned` = latest repo score vs the frozen pinned mature-OSS baseline snapshot.
- `Highest pinned` = highest stored repo score on that same pinned baseline.
- `Δ prev (pinned)` = latest pinned - previous week's pinned score.
- `Δ first (pinned)` = latest pinned - first stored pinned score for that repo.

## Biggest increases vs previous week

- [garrytan/gstack](https://github.com/garrytan/gstack) — +0.21 vs previous week (pinned blended)
- [openclaw/openclaw](https://github.com/openclaw/openclaw) — +0.00 vs previous week (pinned blended)

## Biggest decreases vs previous week

- [vitejs/vite](https://github.com/vitejs/vite) — -0.04 vs previous week (pinned blended)
- [cloudflare/vinext](https://github.com/cloudflare/vinext) — -0.03 vs previous week (pinned blended)
- [modem-dev/hunk](https://github.com/modem-dev/hunk) — -0.02 vs previous week (pinned blended)
- [pmndrs/zustand](https://github.com/pmndrs/zustand) — -0.01 vs previous week (pinned blended)
- [emdash-cms/emdash](https://github.com/emdash-cms/emdash) — 0.00 vs previous week (pinned blended)

## Notes

- `Trend (pinned)` is a mini sparkline of the repo's stored pinned-blended values across recent weekly points.
- Each repo stores one JSONL datapoint per UTC week; reruns in the same week replace that week's datapoint instead of appending duplicates.
- Older backfills can have fewer points for newer repos because the history job skips weeks before a repo had any commit on its current default branch.
- The existing pinned benchmark report remains the reproducible source of truth for exact SHA-based benchmark claims.
