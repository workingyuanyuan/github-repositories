---
title: lite-claude-subagent-delegation
description: Claude Code skill that delegates to Claude subagents, with add-on skills for Codex CLI and Antigravity CLI.
repo: workingyuanyuan/lite-claude-subagent-delegation
appliesTo: Commit 4520ff2 on branch main, folder claude-fable-5-2-opus-5-5. Main agent Claude Fable 5.2 or Claude Opus 5.5.
caveat: The model roster is fixed to those two main agents. The main skill uses only Claude Code's Agent tool. Codex and agy models, and every advisor, come from add-on skills that load only when the user types their command in the session; the main agent cannot load them itself. The README is in Traditional Chinese only.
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

## Facts

| Field | Value |
| --- | --- |
| Kind | Claude Code personal skill, name `delegate`, and five add-on skills |
| License | MIT |
| Current version folder | `claude-fable-5-2-opus-5-5` |
| Previous version folder | `claude-opus-5-5`, kept as a record. It supports Claude Opus 5.5 as the main agent only |
| Add-on skills | `delegate-codex` and `delegate-agy` add subagents; `advisor-codex`, `advisor-agy` and `advisor-claude` add advisors |
| Requires | The main skill and `advisor-claude`: Claude Code only. `delegate-codex` and `advisor-codex`: Codex CLI, verified with 0.163, logged in. `delegate-agy` and `advisor-agy`: Antigravity CLI `agy`, verified with 1.5.30, logged in |
| Platforms | Windows with PowerShell or Git Bash, and WSL or Linux with bash. The skills give command parameters only, and the main agent writes them in the syntax of the shell it runs |
| Releases | None |

## Files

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

| File | Purpose | Installed |
| --- | --- | --- |
| `CLAUDE.md` | The one English line to add to your global instructions | Its content is copied |
| `skills/delegate/SKILL.md` | Delegation policy, rules for advisors and away mode, brief and acceptance rules, and how to call the Agent tool, in English | Yes |
| `skills/delegate-codex/SKILL.md`, `skills/delegate-agy/SKILL.md` | Roster rows for the subagents and how to call the CLI. Other rules come from `delegate` | Only the add-ons you use |
| `skills/advisor-codex/SKILL.md`, `skills/advisor-agy/SKILL.md`, `skills/advisor-claude/SKILL.md` | Roster rows for the advisors and the read-only call. The rules are in the Advisors and Away mode sections of `delegate` | Only the add-ons you use |
| `MODEL-SELECTION.md` | Reasons for the model choices, test records and score snapshot | No. Read it only when upgrading the skill |

## Install

Copy the folder `claude-fable-5-2-opus-5-5/skills/delegate` into your personal skills directory, together with the folder of each add-on skill you want to use.

| System | Personal skills directory |
| --- | --- |
| Windows | `%USERPROFILE%\.claude\skills` |
| macOS and Linux | `~/.claude/skills` |

On Linux, from a clone of the repository, for the main skill and `delegate-codex`:

```bash
mkdir -p ~/.claude/skills
cp -r claude-fable-5-2-opus-5-5/skills/delegate ~/.claude/skills/
cp -r claude-fable-5-2-opus-5-5/skills/delegate-codex ~/.claude/skills/
```

The result must be `~/.claude/skills/delegate/SKILL.md`. If you maintain the repository locally, a symlink to the `SKILL.md` in it also works. Then add this line to `~/.claude/CLAUDE.md`, or to `%USERPROFILE%\.claude\CLAUDE.md` on Windows. If the file already has an entry line for another delegation skill, replace that line. The add-on skills need no entry line.

```patch title="~/.claude/CLAUDE.md"
+Before delivering a design or merge-bound code, and whenever delegating would save your context or improve quality, read and follow the delegate skill and proactively delegate suitable tasks.
```

## Confirm it loaded

Open a new conversation, check that `delegate` appears in the list of available skills, then call it. The README gives the prompt in Chinese. It means: "Tell me the path of the SKILL.md you read and which tasks suit each model."

```text
/delegate 請說明你讀取的 SKILL.md 路徑，以及各模型適合的任務。
```

## Add-on skills

Type an add-on skill's command in the session, usually at its start, one command per message:

```text
/delegate-codex
```

```text
/advisor-agy
```

The two roles of one harness load separately: with only `/advisor-codex`, the main agent may ask Astra for opinions but not give it implementation work. Claude Code's interactive terminal prompt accepts several commands at the start of one message (`/delegate-codex /advisor-agy`), while `claude -p` and the Agent SDK load only the first. Only `claude -p` was tested, on Claude Code 2.1.332; the interactive behaviour comes from Claude Code's documentation.

Loaded models stay in the main agent's roster until the session ends, and the main agent decides when to use them. Without add-ons it uses only the main skill's roster. The add-on skills' descriptions take no context.

## Away mode

Away mode is off by default. It starts when the user says in a message that they are away from the computer or going to sleep, and ends with the user's next message. The README's example is in Chinese. It means: "I'm going to sleep. If you have questions, ask the other agents for a second opinion."

```text
我要去睡了。有問題就詢問其他代理的第二意見。
```

- The main agent does not stop for the user and keeps going until the task is done.
- Questions meant for the user go to every advisor in the roster. The main agent weighs the answers, what the user has said and the evidence, and decides as the user most likely would. It also decides disagreements between advisors, before building, and between workers' conclusions.
- With no advisor in the roster, or none reachable, the main agent decides alone.
- Only steps that cannot be undone, or that need something only the user has such as a sign-in, are left for the user.
- The final report lists each decision made for the user: the question, each advisor's position, the choice and the reason.

Away mode loads no add-on skill. To have advisors to ask, type an `/advisor-*` command before saying you are leaving.

## Delegation roster

| Main skill model | Effort | Work it gets |
| --- | --- | --- |
| Opus, through the Agent tool | `high` | Merge-bound code too large for the main agent's context. With a Fable main agent, also meticulous, verifiable work where a missed detail is costly. The main agent writes other merge-bound code itself. The brief states a scope limit |
| Haiku, through the Agent tool | `xhigh` | Mechanical edits and bulk text or data passes, only when the brief gives every input and a script checks the result |

`delegate-codex`:

| Model | Effort | Work it gets |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | Review of merge-bound code, the main agent's or a worker's, before delivery, including large or risky diffs. Backend work that will not be merged |
| `gpt-6.3-astra` | `medium` | End-to-end builds from scratch, including frontend visuals and 3D interaction. Cross-architecture or cross-engine migrations and refactors |

`delegate-agy`:

| Model | Effort | Work it gets |
| --- | --- | --- |
| `gemini-helium-medium` | In the model ID | Audio and video judgment. Performance and size optimization |

Advisors answer questions only and take no implementation work:

| Add-on skill | Model | Effort | Work it gets |
| --- | --- | --- | --- |
| `advisor-codex` | `gpt-6.3-astra` | `medium` | Advice, and root-cause hypotheses before acting |
| `advisor-agy` | `gemini-4-neon-medium` | In the model ID | Advice |
| `advisor-claude` | Fable, through the Agent tool, when the main agent is Opus | `medium` | Advice, a way out when the main agent is stuck, alternative solutions, and a ship-or-iterate verdict on code that is already good enough |
| `advisor-claude` | Opus, through the Agent tool, when the main agent is Fable | `high` | Advice, and a check of the plan or result for missed details |

## Behaviour to expect

- The skill delegates only when that saves the main agent's context or improves quality, and when checking the result costs less than doing the work.
- With advisors loaded, before a new project, feature or redesign is built, the main agent asks every advisor in the roster in parallel and read-only, reports adopted points and disagreements to the user, and builds after the user decides the disagreements, except in away mode.
- Delegations that write files run without asking. Read-only delegations may run in parallel. While a writer runs, the main agent does not change the same working directory, and parallel writers use separate git worktrees.
- Each brief and output is saved under `~/.local/state/delegation-log/<project>/`, where the project is the base name of the git root, or of the working directory outside a git repository, and a taken file name gets `-2`, `-3`. What was adopted and the acceptance result go to `outcomes.md` in the same folder.
- A batch of delegations starts with one trial run, and sending stops on a quota error. When a model is unavailable, the main agent tells the user once and continues.
- Every delegated result is treated as unverified. The main agent does the final check and integration.

## Related

- Codex version: [lite-codex-subagent-delegation](/repos/lite-codex-subagent-delegation/).
- Antigravity version: [lite-agy-subagent-delegation](/repos/lite-agy-subagent-delegation/).
