---
title: Frontier-Model-Doh-Choo-choo
description: Dashboard that compares frontier language models on capability and cost, from public benchmark snapshots.
repo: workingyuanyuan/Frontier-Model-Doh-Choo-choo
appliesTo: Commit 65df440 on branch main. The repository has no tagged release.
caveat: The repository has no LICENSE file. Benchmark scores belong to their original publishers. The dashboard shows the data version from build time, not live data.
effectiveDate: 2026-12-20
lastVerified: 2026-12-20
sources:
  - title: README.md at commit 65df440
    url: https://github.com/workingyuanyuan/Frontier-Model-Doh-Choo-choo/blob/65df440abfc32ab0567e104f7114bcb2577d2fd3/README.md
  - title: docs/BENCHMARK_DIMENSION_MAPPING.md at commit 65df440
    url: https://github.com/workingyuanyuan/Frontier-Model-Doh-Choo-choo/blob/65df440abfc32ab0567e104f7114bcb2577d2fd3/docs/BENCHMARK_DIMENSION_MAPPING.md
---

## Facts

| Field | Value |
| --- | --- |
| Kind | Benchmark dashboard, short name FM-DCC. A Next.js static front end in a Turborepo and pnpm workspace |
| Live dashboard | <https://yuanaruru.com/Frontier-Model-Doh-Choo-choo/> |
| License | No LICENSE file. GitHub detects no license |
| Requires | Node.js 24.0.0 or newer, pnpm 11.0.0 or newer |
| Dimensions scored | Six: agentic, coding, reasoning, knowledge, comprehension, language. The dashboard shows only the dimensions that have scores in the current comparison, and the reasoning effort can be switched |
| Published data file | `data/product/current.json` |
| Releases | None |

## Views

| View | What it shows |
| --- | --- |
| Leaderboard | Each model's overall score next to its capability scores and cost. A switch picks the Frontier, Coverage or Decision set; models can be selected and sorted, and each row opens to its evidence |
| Quality vs. Cost | Score against a normalised task cost. Source cost in US dollars is in the detail view |
| Capability Profile | Radar chart of the capability scores of several models at once. Where cost data exists, an extra Economy (ECO) axis appears: the cheaper the model, the higher its ECO score. The overall score leaves ECO out |
| Developer Mode | Models left off the main board because benchmark items are missing, the items each one lacks, and a list of profiles short of only one dimension |

## Run locally

```bash
git clone https://github.com/workingyuanyuan/Frontier-Model-Doh-Choo-choo.git
cd Frontier-Model-Doh-Choo-choo
pnpm install --frozen-lockfile
pnpm --filter @llm-bench/benchmark-data build
pnpm dev
```

Then open `http://localhost:3000`.

To preview the static build, stop the dev server with `Ctrl+C` to free port 3000, then run from the project root:

```bash
pnpm --filter @llm-bench/bench build
pnpm --filter @llm-bench/bench start
```

That server, at `http://127.0.0.1:3000`, serves the built files in `apps/bench/out`, so it shows code or data changes only after another build.

The review script runs the frozen-lockfile install and the shared-package build itself, then serves the dev server on port 4000. No dev server of the same checkout may be running when it starts. On Linux or WSL:

```bash
./start-bench-review.sh
```

Pass a port to use another one, for example `./start-bench-review.sh 4001`. On Windows, run `start-bench-review.cmd` from the project root.

## Layout

```text
apps/bench/                 Next.js static dashboard
packages/benchmark-data/    Data formats, scoring and product build
packages/acquisition/       Source fetching, cost calculation, snapshot validation
data/mappings/              Model settings, dimension mapping, display thresholds
data/derived/               Generated frontier sets and audit
data/sources/               Source snapshot lists, validation records, raw data
data/product/current.json   Published merged data file
docs/                       Design specs, data methodology, operations
```

## Update the data

Import or re-materialise the source snapshots, then run:

```bash
pnpm data:release
```

The command checks sources and evidence, regenerates the frontier sets, rebuilds the product, checks reproducibility, builds the static site and runs the end-to-end tests. It writes `receipt.json` and `report.md` under `artifacts/releases/<run-id>/`.

`complete` covers only the mechanical checks. A refresh review report follows, and a second agent spot-checks it. If every checked value agrees and nothing significant changed, the data goes into a commit and a pull request without waiting for the user; a significant change waits for the user's approval.

## Limits

- The project records the source URL, collection time and raw snapshot of each result so that it can be traced.
- The project does not bypass logins, paywalls or access restrictions.
