# Brood

Context-efficient subagent orchestration skill for **OpenAI Codex** (`collaboration.spawn_agent`, `followup_task`, `send_message`, `list_agents`).

面向 **OpenAI Codex** 的轻量级子代理调度 Skill，专注解决长周期多子代理协作中的上下文膨胀、无脑续派（缺乏退休工具）以及 Compact 后的调度失忆问题。

---

## Installation / 安装方式

### Option 1: Inside Codex (`$skill-installer`)

Ask Codex directly:

```text
$skill-installer install https://github.com/DevriesL/brood/tree/main/skills/brood
```

Or run the bundled installer script directly:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo DevriesL/brood \
  --path skills/brood
```

### Option 2: Agent Skills CLI (`npx skills`)

```bash
npx skills add DevriesL/brood -g -a codex
```

### Option 3: Git Clone (`$CODEX_HOME/skills`)

Codex scans `~/.codex/skills` recursively for `SKILL.md`:

```bash
git clone https://github.com/DevriesL/brood.git ~/.codex/skills/brood
```

Restart Codex after installing so it picks up `$brood`.

---

## Core Principles / 核心原则

1. **Thin Coordinator（主代理保持薄协调层）**
   Delegate heavy exploration, builds/tests, tuning, and verification runs to subagents; keep the coordinator thread lean so it compacts less often and stays clean when forking is needed.
2. **Bounded Ownership & Read/Write Separation（排他模块边界 + 读写分离）**
   Pack coupled work on the same module onto a single subagent instead of slicing labor evenly across parallel workers. Separate write-owning **Authors** from read/test-only **Verifiers** so verifiers never edit an author's files.
3. **Purpose-Driven `fork_turns`（按目的选择 `fork_turns`）**
   Use `"all"` only when directly extending active work warm in the immediate parent turns; use `"none"` for orthogonal side tasks, unfamiliar domain discovery (where the parent lacks the context anyway), or heavy multi-step workloads needing maximum clean context runway.
4. **Artifact-Path Handoffs（传产物路径，不当复读机）**
   Pass workspace file paths and concise interface facts across subagents rather than copy-pasting long reports. Use `followup_task` (not `send_message`) whenever waking an idle subagent.
5. **`<module>_v<gen>_<state>` Naming & Soft Retirement（代际+现状命名与软退休）**
   Name agents like `skirt_wear_v1_panel_fit` -> `skirt_wear_v2_air_drag` to prevent duplicate-name collisions, mark stage baselines, and soft-retire agents when shifting modules or shedding heavy trial-and-error baggage.
6. **Two-Way Compaction Recovery & Subagent Refusal（双向防 Compact 失忆与子代理自检拒单）**
   - After coordinator compaction, never guess duties from `task_name` alone: filter out older `v<gen>` agents via `list_agents`, and probe candidate latest-generation agents via `followup_task` (asking both prior scope and whether they see a compaction summary) before assigning new work.
   - Include a compaction self-check clause on non-wrap-up `followup_task` dispatches authorizing already-compacted subagents to **refuse new stage execution** and return a concise context handover for a fresh `v<gen+1>` successor.

---

## Repository Layout / 目录结构

```text
brood/
├── skills/
│   └── brood/
│       ├── SKILL.md
│       └── agents/
│           └── openai.yaml
├── LICENSE
└── README.md
```

## License

[MIT](./LICENSE)
