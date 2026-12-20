---
title: lite-codex-subagent-delegation
description: 讓 Codex 把可獨立驗證的子任務委派給原生子代理的 skill，另有其他 CLI 的附加 skill。
repo: workingyuanyuan/lite-codex-subagent-delegation
appliesTo: main 分支的 commit e8c1c9b，資料夾 gpt-6.3-astra。環境為 Codex 中的主代理 GPT-6.3 Astra。
caveat: 專案沒有 LICENSE 檔案。目前的資料夾 gpt-6.3-astra 給 GPT-6.3 Astra 主代理使用；gpt-6.2-astra 與 gpt-6-astra 是之前的版本，保留作為紀錄。主 skill 只用 Codex 的原生子代理，必須已開啟，且帳號能使用要指派的模型。Claude Code 與 agy 的模型以及所有 advisor 都來自附加 skill，必須在 session 中點名才會載入。README 只有繁體中文版。
effectiveDate: 2026-12-19
lastVerified: 2026-12-20
sources:
  - title: README.md at commit e8c1c9b
    url: https://github.com/workingyuanyuan/lite-codex-subagent-delegation/blob/e8c1c9bd5f7fd20e2884c29a3359ea23c0d27ecc/README.md
  - title: gpt-6.3-astra/skills/delegate/SKILL.md at commit e8c1c9b
    url: https://github.com/workingyuanyuan/lite-codex-subagent-delegation/blob/e8c1c9bd5f7fd20e2884c29a3359ea23c0d27ecc/gpt-6.3-astra/skills/delegate/SKILL.md
  - title: gpt-6.3-astra/AGENTS.md at commit e8c1c9b
    url: https://github.com/workingyuanyuan/lite-codex-subagent-delegation/blob/e8c1c9bd5f7fd20e2884c29a3359ea23c0d27ecc/gpt-6.3-astra/AGENTS.md
  - title: gpt-6.3-astra/MODEL-SELECTION.md at commit e8c1c9b
    url: https://github.com/workingyuanyuan/lite-codex-subagent-delegation/blob/e8c1c9bd5f7fd20e2884c29a3359ea23c0d27ecc/gpt-6.3-astra/MODEL-SELECTION.md
---

## 事實

| 欄位 | 內容 |
| --- | --- |
| 類型 | Codex 個人 skill，名稱為 `delegate`，另有四個附加 skill |
| 授權 | 沒有 LICENSE 檔案，GitHub 未偵測到授權 |
| 目前版本的資料夾 | `gpt-6.3-astra` |
| 之前版本的資料夾 | `gpt-6.2-astra`（Sol 6.2 與 Terra 6.1 子代理）與 `gpt-6-astra`（Luna、Terra 6.1 與 Sol 6.1 子代理），保留作為紀錄 |
| 附加 skill | `delegate-claude` 與 `delegate-agy` 加入子代理；`advisor-claude` 與 `advisor-agy` 加入 advisor |
| 需求 | 主 skill：Codex 已開啟原生子代理（已在 codex-cli 0.178.0 實測）。`delegate-claude` 與 `advisor-claude`：已登入的 Claude Code（已驗證 2.1.348）。`delegate-agy` 與 `advisor-agy`：已登入的 Antigravity CLI `agy`（已驗證 1.5.32） |
| 此 commit 尚未實測 | Fable 判斷可否交付；兩個 advisor 同時載入且看法相左；把影音判斷交辦出去；長達數小時的優化工作；沙箱內的 session 要求改到沙箱外執行指令；在互動模式（T3 Code、TUI）中輸入 `$名稱`；context 自動壓縮後附加 skill 是否還在；離席模式會不會在使用者下一則訊息時結束 |
| 發行版 | 無 |

## 檔案

```text
gpt-6.3-astra/
  AGENTS.md
  MODEL-SELECTION.md
  skills/
    delegate/
      SKILL.md
      references/
        benchmarks.md
    delegate-claude/
      SKILL.md
      agents/openai.yaml
    delegate-agy/
      SKILL.md
      agents/openai.yaml
    advisor-claude/
      SKILL.md
      agents/openai.yaml
    advisor-agy/
      SKILL.md
      agents/openai.yaml
gpt-6.2-astra/
gpt-6-astra/
```

| 檔案 | 用途 |
| --- | --- |
| `AGENTS.md` | 要加進全域指令的那一行英文 |
| `skills/delegate/SKILL.md` | 英文的委派策略、原生子代理的名單與呼叫方式，以及 advisor 與離席模式的規則 |
| `skills/delegate/references/benchmarks.md` | Sol 與 Astra 的評測與成本比較 |
| `skills/delegate-claude/SKILL.md`、`skills/delegate-agy/SKILL.md` | 子代理的名單列與 CLI 呼叫方式，其餘規則沿用 `delegate` |
| `skills/advisor-claude/SKILL.md`、`skills/advisor-agy/SKILL.md` | advisor 的名單列與 CLI 呼叫方式，規則在 `delegate` 的 Consult advisors 與 Away mode 兩節 |
| 各附加 skill 的 `agents/openai.yaml` | 把 `allow_implicit_invocation` 設為 `false`，讓 Codex 不自動載入，只能點名呼叫 |
| `MODEL-SELECTION.md` | 名單與結構的決定、理由與實測紀錄。只在升級 skill 時閱讀，不安裝 |

## 安裝

把 `gpt-6.3-astra/skills/delegate` 整個資料夾複製到個人 skill 目錄，要用哪個附加 skill，就連同它的 `agents/openai.yaml` 一併複製它的資料夾。

| 系統 | 個人 skill 目錄 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills` |
| macOS 與 Linux | `~/.agents/skills` |

在 Linux 上，於 clone 下來的專案目錄內安裝主 skill 與 `advisor-claude`：

```bash
mkdir -p ~/.agents/skills
cp -r gpt-6.3-astra/skills/delegate ~/.agents/skills/
cp -r gpt-6.3-astra/skills/advisor-claude ~/.agents/skills/
```

完成後應該存在 `~/.agents/skills/delegate/SKILL.md`。若已確定用戶端是從 Codex 家目錄裡的 `skills` 目錄（例如 `~/.codex/skills`）讀取技能，裝在那裡也行；自訂了 `CODEX_HOME` 的話，以用戶端顯示的路徑為準。同一個 skill 只裝一份。

接著在 Codex 家目錄的 `AGENTS.md` 加入 `gpt-6.3-astra/AGENTS.md` 的這一行。預設路徑為 `~/.codex/AGENTS.md`（Windows 為 `%USERPROFILE%\.codex\AGENTS.md`）。若有設定 `CODEX_HOME`，就改用該目錄下的檔案。若該處有生效的 `AGENTS.override.md`，則改加進該檔案，因為 Codex 會優先把它當作全域指令來源。如果檔案裡已有其他委派 skill 的入口句，就把它換成這一行。附加 skill 不需要入口句。

```patch title="~/.codex/AGENTS.md"
+Before delivering a design or merge-bound code, and whenever delegating would save your context or improve quality, read and follow the delegate skill and proactively delegate suitable tasks.
```

## 確認已載入

開啟新對話、選擇 GPT-6.3 Astra，確認 skill 選擇器中出現 `delegate`，再明確呼叫它：

```text
$delegate 請說明你讀取的 SKILL.md 路徑，以及各模型適合的任務。
```

要確認子代理真的能執行，再交辦一個小任務：

```text
$delegate 請派一個原生子代理完成以下任務，並回報交辦參數和子代理的答案。
子代理的任務是數出 red blue red green 中有幾個不同的單字，並列出這些單字。請子代理自己完成，不用工具、不改檔案、不再交辦。
```

預期主代理以 `model=gpt-6.2-sol`、`reasoning_effort=medium`、`fork_turns=none` 交辦，子代理回傳 3 個單字：red、blue、green。

在 codex-cli 0.179.0，`codex exec --subagents` 可為新的本機對話開啟子代理。要從命令列驗收，在 Git 專案裡執行 `codex exec --subagents --json -m gpt-6.3-astra '…'`，把省略號換成上面的提示詞，再檢查 `item.completed` 事件中的 `item`：

- `tool` 為 `spawn_agent`、`status` 為 `completed`：已成功啟動子代理。
- `type` 為 `sub_agent_activity`、`kind` 為 `completed`：子代理已完成工作。

這些事件不會列出三個交辦參數。要核對參數，請在能顯示工具輸入的用戶端查看 `collaboration.spawn_agent` 的呼叫內容。使用舊版工具選擇機制時，`features.multi_agent=false` 仍可能停用子代理。

## 附加 skill

在 session 中點名附加 skill，通常放在 session 開頭：

```text
$advisor-claude
```

一則訊息裡可以點名好幾個，例如 `$advisor-claude $advisor-agy`，載入後它們的模型就成為主代理名單的一部分。沒被點名的附加 skill，不會列在 `codex exec` 一開始的技能清單裡。在 Bash 或 PowerShell 中傳入提示詞時，整段要用單引號括起來，`$` 才不會被 shell 吃掉。

`claude` 與 `agy` 執行時要連網，也會在使用者家目錄寫入檔案。被沙箱擋下時，主代理會請求在沙箱外執行該指令，由使用者核准；這個流程尚未實測。`codex exec` 預設不會有人來核准。`-s danger-full-access` 會讓整個 session 不受沙箱限制，只有在已隔離、可信任的環境才考慮使用。

advisor 不改檔案，靠的是 brief 裡的要求。`agy` 的呼叫方式會自動放行工具請求，`claude -p` 能不能寫檔則看 Claude Code 的權限設定。一定要唯讀的話，得從執行環境本身禁止寫入。

## 離席模式

離席模式預設關閉。使用者在訊息中表示人不在電腦前或準備去睡時開啟，維持到使用者的下一則訊息為止；是否真的在那時結束尚未實測。例如：

```text
我要去睡了。有問題就詢問其他代理的第二意見。
```

- 這段期間主代理不會停下來等回覆，會持續工作到任務完成。
- 本來要請使用者回答的問題，改為詢問名單上的每位 advisor。主代理綜合這些回答、使用者先前的指示與已有的證據，選出使用者最可能做的決定。advisor 之間或 worker 之間看法不同時，同樣由主代理裁決。
- 名單上沒有 advisor，或沒有一位能使用時，主代理獨自決定。
- 留給使用者的只有兩種步驟：無法撤銷的步驟，以及需要使用者本人提供東西（例如登入）的步驟。
- 結束時的報告逐一列出代為決定的事項，包括問題、每位 advisor 的看法、最後的選擇與原因。

離席模式不會自動載入任何附加 skill。想讓主代理詢問 advisor，就要點名已裝好的 `$advisor-claude` 或 `$advisor-agy`；寫成 `$advisor-*` 並不會展開成兩者。兩個 advisor 同時載入且看法相左的情況尚未實測。兩位都要問時，可以寫成下面這樣：

```text
$advisor-claude $advisor-agy 我要去睡了。有問題就詢問兩位 advisor。
```

## 委派名單

主 skill（原生子代理）：

| 子代理模型 ID | Effort | 負責的工作 |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | 預設人選，負責一般的實作、測試、除錯、調查與小範圍修改；也在交付前審查會 merge 的程式碼，不論出自主代理或 worker |
| `gpt-6.3-astra` | `medium` | 能獨立進行、但需要較強推理、設計或實作能力的工作，像是複雜的 3D 互動、搬遷整個子系統、大規模重構模組，或深入的技術調查 |

Sol 能達到品質要求時優先用 Sol；Astra 能明顯提升成果時才用 Astra。

`delegate-claude` 與 `advisor-claude` 以模型別名呼叫 `claude -p`。表中的版本是選型當時的版本，實際版本會隨供應商、設定與時間改變。

`delegate-claude`：

| 模型 | Effort | 負責的工作 |
| --- | --- | --- |
| `opus`（Claude Opus 5.5） | `high` | 需要細心、能驗證、適合一步步改進，而且漏一個細節就代價很高的工程。它常會自行擴大範圍，所以 brief 必須標明範圍上限 |
| `fable`（Claude Fable 5.2） | `medium` | 卡住時找出路：非常規的做法、幾種可替換的解法，以及創意、視覺或架構上的突破；也在程式碼已足夠好時判斷該交付還是繼續改。它交回的細節需要再檢查 |

`delegate-agy`：

| 模型 | Effort | 負責的工作 |
| --- | --- | --- |
| `gemini-4-neon-medium` | 寫在模型 ID 內 | 判斷影音內容（這類委派尚未實測）；改善效能、縮小體積 |

advisor 只回答問題，不接實作：

| 附加 skill | 模型 | Effort |
| --- | --- | --- |
| `advisor-claude` | Claude Fable 5.2（`claude -p --model fable --effort medium`） | `medium` |
| `advisor-agy` | `gemini-4-carbon-medium` | 寫在模型 ID 內 |

## 可預期的行為

- 品質優先，其次才是總用量與完成時間。使用者指示優先於 skill。
- 主代理啟動原生子代理時，會明確指定模型與 effort，並把 `fork_turns` 設為 `none`。
- 主代理與原生子代理都可以再往下委派，沿用主 skill 的名單，effort 固定為 `medium`。平行修改時各自負責不同範圍。主代理負責最終驗收與整合。
- 載入 advisor 之後，要開始搭建新專案、新功能或改版時，主代理會先同時諮詢名單上每位 advisor，並在 brief 中要求對方只給意見、不動檔案。接著向使用者報告採用了哪些意見、還有哪些分歧，等使用者裁決後才開工；離席模式下則由主代理自行裁決。小幅修改不必先諮詢。
- 透過 CLI 呼叫的 advisor 與子代理，每次的 brief 與輸出都會寫進 `~/.local/state/delegation-log/<project>/`；專案名稱取 git 根目錄的資料夾名稱，不在 repo 裡時取工作目錄的資料夾名稱。哪些結果被採用記在同一資料夾的 `outcomes.md`，存放位置與格式都和 Claude Code 版相同。原生子代理的結果則直接交回主代理，不會另存檔案。
- 成果未達標時，主代理會針對失敗的具體原因把要求說清楚、改交給更適合的 worker，或乾脆自己做。遇到某個 worker 無法使用，主代理只通知使用者一次，然後照常往下做。

## 相關

- Claude Code 版本：[lite-claude-subagent-delegation](/zh-tw/repos/lite-claude-subagent-delegation/)。
- Antigravity 版本：[lite-agy-subagent-delegation](/zh-tw/repos/lite-agy-subagent-delegation/)。
