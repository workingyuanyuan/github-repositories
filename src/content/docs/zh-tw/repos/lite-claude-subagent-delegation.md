---
title: lite-claude-subagent-delegation
description: 讓 Claude Code 把工作委派給 Claude 子代理的 skill，另有 Codex CLI 與 agy 的附加 skill。
repo: workingyuanyuan/lite-claude-subagent-delegation
appliesTo: main 分支的 commit 4520ff2，資料夾 claude-fable-5-2-opus-5-5。主代理為 Claude Fable 5.2 或 Claude Opus 5.5。
caveat: 模型名單只適用於這兩種主代理。主 skill 只用 Claude Code 的 Agent tool。Codex 與 agy 的模型以及所有 advisor 都來自附加 skill，必須由使用者在 session 中輸入指令才會載入，主代理無法自行載入。README 只有繁體中文版。
effectiveDate: 2026-12-20
lastVerified: 2026-12-20
sources:
  - title: README.md at commit 4520ff2
    url: https://github.com/workingyuanyuan/lite-claude-subagent-delegation/blob/4520ff2b8901dbccf2acbfed59a9801b876907a4/README.md
  - title: CLAUDE.md at commit 4520ff2
    url: https://github.com/workingyuanyuan/lite-claude-subagent-delegation/blob/4520ff2b8901dbccf2acbfed59a9801b876907a4/claude-fable-5-2-opus-5-5/CLAUDE.md
  - title: skills/delegate/SKILL.md at commit 4520ff2
    url: https://github.com/workingyuanyuan/lite-claude-subagent-delegation/blob/4520ff2b8901dbccf2acbfed59a9801b876907a4/claude-fable-5-2-opus-5-5/skills/delegate/SKILL.md
  - title: LICENSE at commit 4520ff2
    url: https://github.com/workingyuanyuan/lite-claude-subagent-delegation/blob/4520ff2b8901dbccf2acbfed59a9801b876907a4/LICENSE
---

## 事實

| 欄位 | 內容 |
| --- | --- |
| 類型 | Claude Code 個人 skill，名稱為 `delegate`，另有五個附加 skill |
| 授權 | MIT |
| 目前版本的資料夾 | `claude-fable-5-2-opus-5-5` |
| 前一版的資料夾 | `claude-opus-5-5`，保留作為紀錄，只支援 Claude Opus 5.5 當主代理 |
| 附加 skill | `delegate-codex` 與 `delegate-agy` 加入子代理；`advisor-codex`、`advisor-agy` 與 `advisor-claude` 加入 advisor |
| 需求 | 主 skill 與 `advisor-claude`：只需要 Claude Code。`delegate-codex` 與 `advisor-codex`：已登入的 Codex CLI（已驗證 0.163）。`delegate-agy` 與 `advisor-agy`：已登入的 Antigravity CLI `agy`（已驗證 1.5.30） |
| 平台 | Windows（PowerShell 或 Git Bash），以及 WSL 或 Linux（bash）。skill 只描述指令參數，由主代理依當下的 shell 寫出對應語法 |
| 發行版 | 無 |

## 檔案

```text
claude-fable-5-2-opus-5-5/
  CLAUDE.md
  MODEL-SELECTION.md
  skills/
    delegate/
      SKILL.md
    delegate-codex/
      SKILL.md
    delegate-agy/
      SKILL.md
    advisor-codex/
      SKILL.md
    advisor-agy/
      SKILL.md
    advisor-claude/
      SKILL.md
claude-opus-5-5/
```

| 檔案 | 用途 | 是否安裝 |
| --- | --- | --- |
| `CLAUDE.md` | 要加進全域指令的那一行英文 | 複製其內容 |
| `skills/delegate/SKILL.md` | 英文的委派策略、advisor 與離席模式的規則、brief 與驗收規則，以及 Agent tool 的呼叫方式 | 是 |
| `skills/delegate-codex/SKILL.md`、`skills/delegate-agy/SKILL.md` | 子代理的名單列與 CLI 呼叫方式，其餘規則沿用 `delegate` | 只裝要用的附加 skill |
| `skills/advisor-codex/SKILL.md`、`skills/advisor-agy/SKILL.md`、`skills/advisor-claude/SKILL.md` | advisor 的名單列與唯讀的呼叫方式，規則在 `delegate` 的 Advisors 與 Away mode 兩節 | 只裝要用的附加 skill |
| `MODEL-SELECTION.md` | 選模型的依據、實測紀錄與分數快照 | 否，只在升級 skill 時閱讀 |

## 安裝

把 `claude-fable-5-2-opus-5-5/skills/delegate` 整個資料夾複製到個人 skill 目錄，要用哪個附加 skill，就一併複製它的資料夾。

| 系統 | 個人 skill 目錄 |
| --- | --- |
| Windows | `%USERPROFILE%\.claude\skills` |
| macOS 與 Linux | `~/.claude/skills` |

在 Linux 上，於 clone 下來的專案目錄內安裝主 skill 與 `delegate-codex`：

```bash
mkdir -p ~/.claude/skills
cp -r claude-fable-5-2-opus-5-5/skills/delegate ~/.claude/skills/
cp -r claude-fable-5-2-opus-5-5/skills/delegate-codex ~/.claude/skills/
```

完成後應該存在 `~/.claude/skills/delegate/SKILL.md`。如果你在本機維護這個 repo，也可以改用 symlink 指向 repo 裡的 `SKILL.md`。接著在 `~/.claude/CLAUDE.md`（Windows 為 `%USERPROFILE%\.claude\CLAUDE.md`）加入下面這一行。如果檔案裡已有其他委派 skill 的入口句，就把它換成這一行。附加 skill 不需要入口句。

```patch title="~/.claude/CLAUDE.md"
+Before delivering a design or merge-bound code, and whenever delegating would save your context or improve quality, read and follow the delegate skill and proactively delegate suitable tasks.
```

## 確認已載入

在新對話裡先看 `delegate` 是否列在可用的 skill 中，接著用下面的指令直接呼叫：

```text
/delegate 請說明你讀取的 SKILL.md 路徑，以及各模型適合的任務。
```

## 附加 skill

在 session 中輸入附加 skill 的指令，通常放在 session 開頭，一則訊息一個：

```text
/delegate-codex
```

```text
/advisor-agy
```

同一個 harness 的兩種角色各自載入：若只輸入 `/advisor-codex`，Astra 只會回答主代理的提問，不會接到實作。Claude Code 的終端機互動模式可在一則訊息開頭連寫多個指令（`/delegate-codex /advisor-agy`），`claude -p` 與 Agent SDK 則只載入第一個指令。實測只涵蓋 `claude -p`，版本為 Claude Code 2.1.332；互動模式的行為出自 Claude Code 的文件。

載入的模型會留在主代理的名單中直到 session 結束，何時使用由主代理判斷。沒有載入附加 skill 時，主代理只用主 skill 的名單。附加 skill 的 description 不占 context。

## 離席模式

離席模式預設關閉。使用者在訊息中表示人不在電腦前或準備去睡時開啟，維持到使用者的下一則訊息為止。例如：

```text
我要去睡了。有問題就詢問其他代理的第二意見。
```

- 這段期間主代理不會停下來等回覆，會持續工作到任務完成。
- 本來要請使用者回答的問題，改為詢問名單上的每位 advisor。主代理綜合這些回答、使用者先前的指示與已有的證據，選出使用者最可能做的決定。advisor 彼此意見不同、搭建前出現分歧，或 worker 的結論互相矛盾時，同樣由主代理裁決。
- 名單上沒有 advisor，或沒有一位能使用時，主代理獨自決定。
- 留給使用者的只有兩種步驟：無法撤銷的步驟，以及需要使用者本人提供東西（例如登入）的步驟。
- 結束時的報告逐一列出代為決定的事項，包括問題、每位 advisor 的看法、最後的選擇與原因。

離席模式不會自動載入任何附加 skill。想讓主代理有 advisor 可以詢問，就要在宣布離開之前先輸入 `/advisor-*` 指令。

## 委派名單

| 主 skill 的模型 | Effort | 負責的工作 |
| --- | --- | --- |
| Opus（透過 Agent tool） | `high` | 會 merge 的程式碼中，量大到會塞滿主代理 context 的部分；主代理是 Fable 時，也接需要細心、能驗證、漏一個細節就代價很高的工作。其他會 merge 的程式碼仍由主代理親自撰寫。brief 必須標明範圍上限 |
| Haiku（透過 Agent tool） | `xhigh` | 機械性的修改，以及大批文字或資料的處理；前提是 brief 提供全部輸入，而且結果能由腳本檢查 |

`delegate-codex`：

| 模型 | Effort | 負責的工作 |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | 在交付前審查會 merge 的程式碼（不論出自主代理或 worker），包括規模大或風險高的 diff；也接不會 merge 的後端工作 |
| `gpt-6.3-astra` | `medium` | 從頭打造的端到端專案，包括前端視覺與 3D 互動；跨架構或跨引擎的遷移與重構 |

`delegate-agy`：

| 模型 | Effort | 負責的工作 |
| --- | --- | --- |
| `gemini-helium-medium` | 寫在模型 ID 內 | 判斷影音內容；改善效能、縮小體積 |

advisor 只回答問題，不接實作：

| 附加 skill | 模型 | Effort | 負責的工作 |
| --- | --- | --- | --- |
| `advisor-codex` | `gpt-6.3-astra` | `medium` | 提供意見；動手前也可提出根因假設 |
| `advisor-agy` | `gemini-4-neon-medium` | 寫在模型 ID 內 | 提供意見 |
| `advisor-claude` | Fable（透過 Agent tool，主代理為 Opus 時） | `medium` | 提供意見；卡住時找出路、提出其他解法，並在程式碼已足夠好時判斷該交付還是繼續改 |
| `advisor-claude` | Opus（透過 Agent tool，主代理為 Fable 時） | `high` | 提供意見；檢查計畫或成果是否遺漏細節 |

## 可預期的行為

- 主代理只在委派能省下自己的 context 或提高品質，而且檢查成果比親手做更省事時，才會委派。
- 載入 advisor 之後，要開始搭建新專案、新功能或改版時，主代理會先以唯讀方式同時諮詢名單上每位 advisor，向使用者報告採用了哪些意見、還有哪些分歧，等使用者裁決分歧後才開工；離席模式下則由主代理自行裁決。
- 會寫檔的委派直接執行，不先詢問。唯讀的委派可以平行執行。寫檔委派執行期間，主代理不改同一個工作目錄；平行寫檔時各自使用獨立的 git worktree。
- 每次委派的 brief 與輸出都存放在 `~/.local/state/delegation-log/<project>/`，專案名稱取 git 根目錄的資料夾名稱，不在 git 專案內時取工作目錄的資料夾名稱，檔名已存在時加上 `-2`、`-3`。採納結果與驗收結果記在同一資料夾的 `outcomes.md`。
- 批次委派先試跑一份，遇到額度錯誤就停止送出。某個模型無法使用時，主代理告知使用者一次後繼續。
- 所有委派結果一律視為未經驗證，由主代理做最後檢查與整合。

## 相關

- Codex 版本：[lite-codex-subagent-delegation](/zh-tw/repos/lite-codex-subagent-delegation/)。
- Antigravity 版本：[lite-agy-subagent-delegation](/zh-tw/repos/lite-agy-subagent-delegation/)。
