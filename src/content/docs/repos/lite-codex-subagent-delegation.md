---
title: lite-codex-subagent-delegation
description: Codex skill that delegates independent, verifiable subtasks to native subagents, with add-ons for other CLIs.
repo: workingyuanyuan/lite-codex-subagent-delegation
appliesTo: Commit e8c1c9b on branch main, folder gpt-6.3-astra. Main agent GPT-6.3 Astra in Codex.
caveat: The repository has no LICENSE file. The current folder, gpt-6.3-astra, is for a GPT-6.3 Astra main agent; gpt-6.2-astra and gpt-6-astra are earlier versions kept as a record. The main skill uses only Codex's native subagents, which must be enabled, with an account that can use the assigned models. Claude Code and agy models, and every advisor, come from add-on skills that load only when named in the session. The README is in Traditional Chinese only.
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

## Facts

| Field | Value |
| --- | --- |
| Kind | Codex personal skill, name `delegate`, and four add-on skills |
| License | No LICENSE file. GitHub detects no license |
| Current version folder | `gpt-6.3-astra` |
| Previous version folders | `gpt-6.2-astra`, with Sol 6.2 and Terra 6.1 subagents, and `gpt-6-astra`, with Luna, Terra 6.1 and Sol 6.1 subagents, kept as a record |
| Add-on skills | `delegate-claude` and `delegate-agy` add subagents; `advisor-claude` and `advisor-agy` add advisors |
| Requires | The main skill: native subagents enabled in Codex, tested with codex-cli 0.178.0. `delegate-claude` and `advisor-claude`: Claude Code, verified with 2.1.348, logged in. `delegate-agy` and `advisor-agy`: Antigravity CLI `agy`, verified with 1.5.32, logged in |
| Untested at this commit | Fable's ship-or-iterate verdict; two advisors loaded together and disagreeing; delegating audio or video judgment; optimization runs that last hours; a sandboxed session asking to run a command outside the sandbox; typing `$name` in interactive mode (T3 Code, TUI); whether add-ons survive automatic context compaction; whether away mode ends at the user's next message |
| Releases | None |

## Files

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

| File | Purpose |
| --- | --- |
| `AGENTS.md` | The one English line to add to your global instructions |
| `skills/delegate/SKILL.md` | Delegation policy, the native subagents' roster and how to call them, and the rules for advisors and away mode, in English |
| `skills/delegate/references/benchmarks.md` | Benchmark and cost comparison of Sol and Astra |
| `skills/delegate-claude/SKILL.md`, `skills/delegate-agy/SKILL.md` | Roster rows for the subagents and how to call the CLI. Other rules come from `delegate` |
| `skills/advisor-claude/SKILL.md`, `skills/advisor-agy/SKILL.md` | Roster rows for the advisors and how to call the CLI. The rules are in the Consult advisors and Away mode sections of `delegate` |
| `agents/openai.yaml` of each add-on | Sets `allow_implicit_invocation` to `false`, so Codex does not load the add-on by itself and it is called only by name |
| `MODEL-SELECTION.md` | Roster and structure decisions, their reasons and test records. Read only when upgrading the skill, not installed |

## Install

Copy the folder `gpt-6.3-astra/skills/delegate` into your personal skills directory, together with the folder of each add-on skill you want to use, including its `agents/openai.yaml`.

| System | Personal skills directory |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills` |
| macOS and Linux | `~/.agents/skills` |

On Linux, from a clone of the repository, for the main skill and `advisor-claude`:

```bash
mkdir -p ~/.agents/skills
cp -r gpt-6.3-astra/skills/delegate ~/.agents/skills/
cp -r gpt-6.3-astra/skills/advisor-claude ~/.agents/skills/
```

The result must be `~/.agents/skills/delegate/SKILL.md`. If your client's skill list is confirmed to use the `skills` directory in the Codex home, for example `~/.codex/skills`, you may install there instead; with a custom `CODEX_HOME`, the path the client lists wins. Keep a single installed copy of each skill.

Then add this line, from `gpt-6.3-astra/AGENTS.md`, to `AGENTS.md` in the Codex home. The default is `~/.codex/AGENTS.md`, or `%USERPROFILE%\.codex\AGENTS.md` on Windows. When `CODEX_HOME` is set, use the file in that directory. If an `AGENTS.override.md` is in effect there, add the line to that file instead, because Codex prefers it as the source of global instructions. If the file already has an entry line for another delegation skill, replace that line. The add-on skills need no entry line.

```patch title="~/.codex/AGENTS.md"
+Before delivering a design or merge-bound code, and whenever delegating would save your context or improve quality, read and follow the delegate skill and proactively delegate suitable tasks.
```

## Confirm it loaded

Open a new conversation, select GPT-6.3 Astra, check that `delegate` appears in the skill picker, then call it. The README gives the prompts in Chinese. The first means: "Tell me the path of the SKILL.md you read and which tasks suit each model."

```text
$delegate 請說明你讀取的 SKILL.md 路徑，以及各模型適合的任務。
```

To check that a subagent really runs, send a small task. It means: "Send one native subagent to do the following task, and report the delegation parameters and the subagent's answer. The subagent's task is to count how many different words are in red blue red green, and list them. Have the subagent do it itself, with no tools, no file changes and no further delegation."

```text
$delegate 請派一個原生子代理完成以下任務，並回報交辦參數和子代理的答案。
子代理的任務是數出 red blue red green 中有幾個不同的單字，並列出這些單字。請子代理自己完成，不用工具、不改檔案、不再交辦。
```

The expected delegation uses `model=gpt-6.2-sol`, `reasoning_effort=medium` and `fork_turns=none`, and the subagent returns 3 words: red, blue and green.

With codex-cli 0.179.0, `codex exec --subagents` turns on subagents for a new local conversation. To check from the command line, run `codex exec --subagents --json -m gpt-6.3-astra '…'` in a Git project, with the prompt above in place of the ellipsis, and look at `item` in the `item.completed` events:

- `tool` is `spawn_agent` and `status` is `completed`: a subagent was started.
- `type` is `sub_agent_activity` and `kind` is `completed`: the subagent finished its work.

These events do not list the three delegation parameters. To check them, read the `collaboration.spawn_agent` call in a client that shows tool inputs. With the older tool selection mechanism, `features.multi_agent=false` may still turn subagents off.

## Add-on skills

Name an add-on skill in the session, usually at its start:

```text
$advisor-claude
```

Several can go in one message, for example `$advisor-claude $advisor-agy`. Once loaded, their models join the main agent's roster. Add-on skills that were not named do not appear in the initial skill list of `codex exec`. When passing the prompt from Bash or PowerShell, wrap the whole prompt in single quotes to keep the `$`.

`claude` and `agy` need network access and write to the user's home directory. If the sandbox blocks this, approve running that command outside the sandbox when the main agent asks; this flow is untested. `codex exec` has no one to approve by default. `-s danger-full-access` lifts the sandbox for the whole session, and is to be considered only in an isolated, trusted environment.

An advisor's "answer only, change no files" is a requirement stated in its brief. The `agy` command approves tool requests automatically, and whether `claude -p` can write files depends on Claude Code's permission settings. To enforce read-only, restrict writing in the environment that runs them.

## Away mode

Away mode is off by default. It starts when the user says in a message that they are away from the computer or going to sleep, and ends with the user's next message; that it ends there is untested. The README's example is in Chinese. It means: "I'm going to sleep. If you have questions, ask the other agents for a second opinion."

```text
我要去睡了。有問題就詢問其他代理的第二意見。
```

- The main agent keeps working until the task is done instead of waiting for replies.
- A question it would have put to the user goes to every advisor in the roster instead. It combines their answers with the user's earlier instructions and the evidence at hand, and picks what the user would most likely choose. Disagreements among advisors or among workers are also settled by the main agent.
- If the roster has no advisor, or none can be reached, the main agent makes the call alone.
- The user is left only two kinds of step: those that cannot be reversed, and those that need something only the user can provide, such as signing in.
- The closing report itemizes every decision taken on the user's behalf, with the question, where each advisor stood, what was chosen and why.

Away mode loads no add-on skill. To ask advisors, name the installed `$advisor-claude` or `$advisor-agy`; `$advisor-*` does not expand. Two advisors loaded together and disagreeing is untested. To ask both, write for example the following. It means: "I'm going to sleep. If you have questions, ask the two advisors."

```text
$advisor-claude $advisor-agy 我要去睡了。有問題就詢問兩位 advisor。
```

## Delegation roster

The main skill, with native subagents:

| Subagent model ID | Effort | Work it gets |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | The default for general implementation, testing, debugging, investigation and scoped edits. Review of merge-bound code, the main agent's or a worker's, before delivery |
| `gpt-6.3-astra` | `medium` | Independent work that needs advanced reasoning, design or implementation, such as complex 3D interaction, subsystem migrations, large module refactors and deep technical investigation |

Sol is preferred when it can meet the quality requirements, and Astra is used when it clearly improves the result.

`delegate-claude` and `advisor-claude` call `claude -p` with model aliases. The versions in the tables are those at the time of selection; the actual version changes with the provider, the settings and time.

`delegate-claude`:

| Model | Effort | Work it gets |
| --- | --- | --- |
| `opus`, Claude Opus 5.5 | `high` | Meticulous, verifiable engineering where a missed detail is costly and step-by-step iteration pays off. The brief states a scope limit, because it tends to widen the scope |
| `fable`, Claude Fable 5.2 | `medium` | Breaking a deadlock: unconventional approaches, several alternatives, and creative, visual or architectural breakthroughs. A ship-or-iterate verdict on code that is already good enough. Its small details need checking |

`delegate-agy`:

| Model | Effort | Work it gets |
| --- | --- | --- |
| `gemini-4-neon-medium` | In the model ID | Audio and video judgment, whose delegation is untested. Performance and size optimization |

Advisors answer questions only and take no implementation work:

| Add-on skill | Model | Effort |
| --- | --- | --- |
| `advisor-claude` | Claude Fable 5.2, `claude -p --model fable --effort medium` | `medium` |
| `advisor-agy` | `gemini-4-carbon-medium` | In the model ID |

## Behaviour to expect

- Quality comes first, then total usage and completion time. User instructions take priority over the skill.
- The main agent spawns native subagents with the model and effort set explicitly and `fork_turns` set to `none`.
- The main agent and native subagents may delegate further, with the main skill's roster and effort fixed at `medium`. Parallel edits get separate scopes. The main agent does the final acceptance and integration.
- With advisors loaded, before a new project, feature or redesign is built, the main agent asks every advisor in the roster in parallel, with a brief that asks for answers only and no file changes. Small changes go ahead without asking. It reports adopted points and disagreements to the user and builds after the user decides them, except in away mode.
- For advisors and subagents called through a CLI, each brief and output is saved under `~/.local/state/delegation-log/<project>/`, where the project is the name of the git root, or of the working directory outside a repository. What was adopted goes to `outcomes.md` in the same folder, in the same place and format as the Claude Code version. Native subagents' results go straight back to the main agent and are not saved.
- When a result falls short, the main agent clarifies the assignment according to the specific failure, gives it to a better-suited worker, or takes it over. When a worker is unavailable, it tells the user once and continues.

## Related

- Claude Code version: [lite-claude-subagent-delegation](/repos/lite-claude-subagent-delegation/).
- Antigravity version: [lite-agy-subagent-delegation](/repos/lite-agy-subagent-delegation/).
