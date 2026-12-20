---
title: Frontier-Model-Doh-Choo-choo
description: 比較前沿大語言模型能力與成本的評測看板，資料來自公開評測快照。
repo: workingyuanyuan/Frontier-Model-Doh-Choo-choo
appliesTo: main 分支的 commit 65df440。這個專案沒有任何已標記的發行版。
caveat: 專案沒有 LICENSE 檔案。評測分數版權屬於原發布方。儀表板顯示的是建置當下的資料版本，而非即時資料。
effectiveDate: 2026-12-20
lastVerified: 2026-12-20
sources:
  - title: README.md at commit 65df440
    url: https://github.com/workingyuanyuan/Frontier-Model-Doh-Choo-choo/blob/65df440abfc32ab0567e104f7114bcb2577d2fd3/README.md
  - title: docs/BENCHMARK_DIMENSION_MAPPING.md at commit 65df440
    url: https://github.com/workingyuanyuan/Frontier-Model-Doh-Choo-choo/blob/65df440abfc32ab0567e104f7114bcb2577d2fd3/docs/BENCHMARK_DIMENSION_MAPPING.md
---

## 事實

| 欄位 | 內容 |
| --- | --- |
| 類型 | 評測儀表板，簡稱 FM-DCC。位於 Turborepo 與 pnpm workspace 中的 Next.js 靜態前端 |
| 線上儀表板 | <https://yuanaruru.com/Frontier-Model-Doh-Choo-choo/> |
| 授權 | 沒有 LICENSE 檔案，GitHub 未偵測到授權 |
| 需求 | Node.js 24.0.0 以上、pnpm 11.0.0 以上 |
| 評分維度 | 六項：agentic、coding、reasoning、knowledge、comprehension、language。儀表板只顯示目前比較中有分數的維度，並可切換 reasoning effort |
| 發布的資料檔 | `data/product/current.json` |
| 發行版 | 無 |

## 檢視頁面

| 頁面 | 顯示內容 |
| --- | --- |
| Leaderboard | 並列每個模型的總分、各項能力分數與成本。可在 Frontier、Coverage、Decision 三種集合間切換，也能挑選模型、排序，或點開某一列檢視其證據 |
| Quality vs. Cost | 分數對正規化任務成本的關係。以美元計價的原始來源成本列在詳情檢視中 |
| Capability Profile | 同時呈現數個模型能力分數的雷達圖。若有成本資料，會多出一個 Economy（ECO）軸：模型越便宜，ECO 分數越高。總分不納入 ECO |
| Developer Mode | 因評測項目不齊而排除在主榜單外的模型、各自缺少的項目，以及僅差一個維度的 Profile 清單 |

## 本機執行

```bash
git clone https://github.com/workingyuanyuan/Frontier-Model-Doh-Choo-choo.git
cd Frontier-Model-Doh-Choo-choo
pnpm install --frozen-lockfile
pnpm --filter @llm-bench/benchmark-data build
pnpm dev
```

接著開啟 `http://localhost:3000`。

若要預覽靜態建置，先按 `Ctrl+C` 停止開發伺服器以讓出 port 3000，再從專案根目錄執行：

```bash
pnpm --filter @llm-bench/bench build
pnpm --filter @llm-bench/bench start
```

這個伺服器位於 `http://127.0.0.1:3000`，提供的是 `apps/bench/out` 裡已建置的檔案，程式或資料改動後要再建置一次才看得到。

專案另附一個審查腳本，它會自行依 lockfile 安裝套件並建置共用套件，再於 port 4000 執行開發伺服器。啟動時，同一份專案不能有正在執行的開發伺服器。在 Linux 或 WSL 上：

```bash
./start-bench-review.sh
```

傳入連接埠編號即可改用其他 port，例如 `./start-bench-review.sh 4001`。在 Windows 上，請於專案根目錄執行 `start-bench-review.cmd`。

## 目錄結構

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

## 更新資料

匯入或重新物化來源快照，接著執行：

```bash
pnpm data:release
```

這個指令會檢查來源與證據、重新產生前沿集合、重建產物、檢查可重現性、建置靜態網站並執行端對端測試，同時在 `artifacts/releases/<run-id>/` 底下寫入 `receipt.json` 與 `report.md`。

`complete` 只代表機械性檢查已過。之後要寫一份更新審查報告，並交給第二個代理抽查。抽查的數值全部一致、也沒有重大變更時，資料可直接 commit 並開 pull request，不必等使用者；有重大變更則要等使用者核准。

## 限制

- 專案會記錄每筆結果的來源網址、收集時間與原始快照以便追溯。
- 專案不會繞過登入、付費牆或存取限制。
