# Multitask Skill

[中文](#中文) | [English](#english)

---

## 中文

`multitask` 是一套面向 [Codeg](https://github.com/spacering-net/codeg) 多子会话协作的并行调度协议（仓库示例：`https://github.com/Ganymede5757/multitask`），让主会话负责探路、拆解、契约与验收，子会话负责边界清晰的并发执行。

### 解决什么问题

多子会话并行时，常见失控有三种：

- **拆得太细，Token 浪费**：把 1 到 3 步就能改完的小活拆成多个子会话，光是构建隔离上下文和来回验收的开销就高于直接完成。
- **拆得太粗，主会话管不住**：把大模块或未拍板的方案整包丢给单个子会话，验收时只能全盘接受或全盘打回，返工成本高。
- **并行写入互相打架**：多个子会话同时修改同一文件、全局配置、构建目录或共享端口，跑完后互相覆盖。

### 核心机制

1. **主会话做大脑，子会话做双手**
   - 主会话只做轻量探路、垂直切块、锁定契约、波次调度、凭据验收和方向决策，不亲自承担大批量扫描或重型实现。
   - 子会话只读派单边界（`task` / `scope` / `out_of_scope` / `ref` / `verify` / `budget` / `note`），在隔离上下文中完成交付并按 `templates/worker-assistant-prompt.md` 返回固定 6 字段（`status`、`summary`、`changes`、`evidence`、`risk`、`next`），不越权改范围外文件，也不替主会话或用户做全局决策。

2. **粒度卡尺：防拆太小，也防拆太大**
   - **防拆太小**：预估只需 1 到 3 次工具调用、没有独立自检闭环（如只建空目录或单处改名）、或步骤间强耦合时，合并进交付单或由主会话直接完成。
   - **防拆太大**：只要无法用一句动宾短语说清产出、存在可独立通过或驳回的子项、把未决架构选择和大改实现混在一起、或单张写入单跨越超过 1 个模块边界（参考上限 1 到 3 个核心文件，或预估超 15 到 20 次工具调用且无检查点），就继续拆细或分波次。
   - **目标切分**：写入单按“1 个边界互斥的功能切片”打包（含该切片的配置、实现与自检）；只读单按“1 个独立检索维度”切分，把阅读噪音留在子会话内，只回传压缩结论与证据路径。

3. **并行硬检与隔离**
   - 同波次任务必须同时满足无前后依赖、无共享可变状态冲突（同一文件或目录、全局配置、环境变量或注册表、数据库或锁、共享端口、同工作树构建）。
   - 存在冲突时，先由主会话做前置原子变更并在 `out_of_scope` 锁定禁碰区域，或通过独立目录、Git worktree 配合 `working_dir` 隔离；无法解耦则分波次串行。
   - 出现 2 个及以上互不干扰的独立子项时，禁止打包进单个子会话；单波并发默认控制为只读 5 到 6 个（上限 10）、写入 2 到 4 个。

4. **写入最小契约**
   - 并行写入前只锁分支交界处，不写实现细节：所有权边界（`scope` 与 `out_of_scope`）、共享接口或术语约定、验收基线。
   - 2 个分支或 5 到 10 行以内直接内联在派单头；3 个及以上分支或较复杂契约先落盘，再向子会话传递绝对路径。

5. **单轨委派、流式汇报与静默等待**
   - 统一通过 `mcp__codeg_mcp__*` 工具集调度：`delegate_to_agent` 并发派单，`get_delegation_status` 批量传入未完成 `task_ids` 并设 `wait_ms: 0` 等待，`steer_delegation` 单向纠偏，`resume_delegation` 续跑中断会话，`cancel_delegation` 取消无用任务，`check_user_feedback` 在拆单前、每次状态返回后、跨波次前和方案取舍前吸收用户新指令。
   - 遇到 `blocked_on`（等待用户审批、回答提问或确认计划）立即转告用户处理；任意独立子任务验收通过且能说清完整子问题时，先向用户汇报实质产出再继续等剩余任务；需等齐多分支整合或推进下一波次时保持静默，不输出过程播报。
   - 模型报错或限流时禁止私自更换 `bot` 或 `agent_type`，必须先汇报并由用户决定。

6. **多序号与 `@bot` 精准定向**
   - `/multitask` 放在全部序号之前时，作用于全部序号；只写在某几条序号中时，仅对应条目启用并行调度，其余条目由主会话直接完成。
   - `@bot` 放在全部序号之前时，全部任务使用该助手；写在具体序号中时，仅该条使用指定助手，其余任务走默认助手（传入 `bot` 时省略 `agent_type`）。

### 仓库结构

```text
.
├── README.md
├── skills/
│   └── multitask/
│       └── SKILL.md
└── templates/
    └── worker-assistant-prompt.md
```

### 快速开始

1. **安装技能文件**
   将 `skills/multitask/SKILL.md` 复制到你的技能目录（例如 `~/.agents/skills/multitask/SKILL.md` 或 `~/.codex/skills/multitask/SKILL.md`）。

2. **创建默认执行助手并填入 UID**
   在 Codeg 中新建一个执行助手，将 `templates/worker-assistant-prompt.md` 的内容填入该助手的系统提示词；随后把 `skills/multitask/SKILL.md` 中的 `<YOUR_DEFAULT_BOT_UID>` 替换为该助手的真实 UID。

3. **在对话中调用**
   全局启用并行调度并统一使用指定助手：

   ```text
   /multitask @research-bot
   1. 调研仓库内鉴权中间件的调用链路与测试覆盖
   2. 整理配置加载模块的环境变量与默认值清单
   3. 排查构建脚本中 Windows 路径拼接失败的原因
   ```

   仅对部分序号启用并行，并针对单条指定助手：

   ```text
   1. 概括当前 README 的目录结构（主会话直接处理）
   2. /multitask @coder-bot 为接口层补充参数校验与单元测试
   3. /multitask 核对文档示例与代码参数是否一致
   ```

### 现状与路线图

- **当前实现**：流式回收基于主会话在波次循环中批量调用 `get_delegation_status(wait_ms: 0)`，并在关键节点配合 `check_user_feedback` 接收中途指令，需要在当前回合内持续等待子会话完成或阻塞。
- **上游演进**：[Codeg](https://github.com/spacering-net/codeg) 正在推进会话间消息与自动唤醒能力，相关条目包括 [PR #944](https://github.com/spacering-net/codeg/pull/944)（`feat(delegation): push terminal results to the parent agent`，支持空闲主会话新回合唤醒、忙碌排队或转向以及拉取去重）、[Issue #1300](https://github.com/spacering-net/codeg/issues/1300)（`Tracking issue for long-running session collaboration`）、[PR #1302](https://github.com/spacering-net/codeg/pull/1302)（`Deliver delegation results through durable session messaging`）与 [PR #1304](https://github.com/spacering-net/codeg/pull/1304)（`Allow explicit model and reasoning for delegations`）。
- **后续方向**：待空闲主会话自动唤醒落地后，`multitask` 将直接支持“派完任务后继续在主会话聊天，子会话完成时自动回调汇报”。

---

## English

`multitask` is a parallel orchestration protocol for multi-session collaboration in [Codeg](https://github.com/spacering-net/codeg) (repository template: `https://github.com/Ganymede5757/multitask`). The main session handles scoping, decomposition, contracts, and verification, while worker sessions execute bounded tasks concurrently.

### What problem it solves

Parallel sub-sessions usually fail in three ways:

- **Over-splitting burns tokens**: Dispatching a 1 to 3 step edit to a separate session costs more in context setup and review than running it directly.
- **Under-splitting loses control**: Handing a whole module or an open architecture choice to one worker forces an all-or-nothing review and expensive rework.
- **Concurrent writes collide**: Workers editing the same file, global config, build directory, or shared port overwrite one another.

### How it works

1. **Main session as brain, worker sessions as hands**
   - The main session handles lightweight exploration, vertical slicing, contract locking, wave scheduling, evidence-based acceptance, and user-facing decisions. It avoids bulk scanning or heavy implementation.
   - Each worker runs in an isolated context using only its dispatch fields (`task`, `scope`, `out_of_scope`, `ref`, `verify`, `budget`, `note`). Workers follow `templates/worker-assistant-prompt.md` and return six fixed fields (`status`, `summary`, `changes`, `evidence`, `risk`, `next`) without touching out-of-scope files or making global decisions.

2. **Granularity rules against tiny and oversized tasks**
   - **Too small**: Merge into the parent deliverable or run in the main session when a step needs 1 to 3 tool calls, lacks an independent check loop (such as creating an empty directory or renaming one symbol), or depends tightly on intermediate reasoning.
   - **Too large**: Split further or run across waves when the output cannot be stated in one verb-object phrase, parts can be accepted or rejected separately, undecided design choices are mixed with heavy edits, or a write task crosses more than one module boundary (around 1 to 3 core files, or over 15 to 20 tool calls without checkpoints).
   - **Target sizing**: One write task covers one mutually exclusive functional slice (config, implementation, and unit check together). One read task covers one independent search dimension, keeping raw logs out of the main context and returning compressed findings with paths.

3. **Parallelism check and isolation**
   - Tasks in the same wave must have no sequential dependencies and no shared mutable state conflicts (same file or directory, global config, env or registry, database or lock, shared port, or same worktree build).
   - Resolve conflicts through upfront atomic edits by the main session with `out_of_scope` locks, or isolate via separate directories and Git worktrees using `working_dir`. Otherwise split into sequential waves.
   - When two or more independent subtasks exist, dispatch them concurrently instead of bundling them into one worker. Default wave size is 5 to 6 for read-only tasks (max 10) and 2 to 4 for write tasks.

4. **Minimal write contract**
   - Before parallel writes, lock only branch interfaces rather than implementation details: ownership boundaries (`scope` and `out_of_scope`), shared interfaces or terminology, and verification baseline.
   - Inline contracts within 2 branches or 5 to 10 lines inside the dispatch header; write a contract file and pass its absolute path for 3 or more branches or complex specs.

5. **Single-track delegation, streaming updates, and silent waiting**
   - Orchestration runs solely on `mcp__codeg_mcp__*`: `delegate_to_agent` dispatches a wave concurrently, `get_delegation_status` waits on remaining `task_ids` with `wait_ms: 0`, `steer_delegation` redirects running workers, `resume_delegation` continues interrupted sessions, `cancel_delegation` drops unneeded work, and `check_user_feedback` pulls mid-flight user instructions before dispatch, after each status return, between waves, and before design choices.
   - Surface `blocked_on` prompts (pending user approval, questions, or plan confirmation) to the user right away. When an independent subtask passes verification and answers a complete user question, report its findings immediately and resume waiting on the rest; stay silent when waiting for branch integration or advancing waves.
   - Never silently switch `bot` or `agent_type` on model errors or rate limits. Report the error first and let the user decide.

6. **Numbered-list scope and `@bot` routing**
   - Placing `/multitask` before a numbered list applies it to every item; placing it inside specific numbered items enables delegation only for those items while the main session handles unmarked items directly.
   - Placing `@bot` before the list routes every delegated item to that assistant; placing `@bot` inside specific items routes only those items while the rest fall back to the default assistant (omit `agent_type` whenever `bot` is set).

### Repository layout

```text
.
├── README.md
├── skills/
│   └── multitask/
│       └── SKILL.md
└── templates/
    └── worker-assistant-prompt.md
```

### Quick start

1. **Copy the skill file**
   Copy `skills/multitask/SKILL.md` into your skills directory (for example, `~/.agents/skills/multitask/SKILL.md` or `~/.codex/skills/multitask/SKILL.md`).

2. **Create the default worker assistant in Codeg**
   Create a worker assistant in Codeg using `templates/worker-assistant-prompt.md` as its system prompt, then replace `<YOUR_DEFAULT_BOT_UID>` in `skills/multitask/SKILL.md` with that assistant's UID.

3. **Invoke `/multitask`**
   Enable parallel delegation across all items with a shared assistant:

   ```text
   /multitask @research-bot
   1. Trace auth middleware call paths and test coverage
   2. List environment variables and defaults in the config loader
   3. Diagnose why Windows path joining fails in the build script
   ```

   Enable delegation selectively per item and override a single item's assistant:

   ```text
   1. Summarize the current README structure (handled by main session)
   2. /multitask @coder-bot Add input validation and unit tests for the API layer
   3. /multitask Verify doc examples match actual function parameters
   ```

### Current status and roadmap

- **Current behavior**: Streaming collection calls `get_delegation_status(wait_ms: 0)` in batches inside the wave loop and polls `check_user_feedback` at checkpoints, so the main turn stays open while waiting for workers to finish or block.
- **Upstream Codeg work**: [Codeg](https://github.com/spacering-net/codeg) is adding cross-session messaging and automatic parent wake-up across [PR #944](https://github.com/spacering-net/codeg/pull/944) (`feat(delegation): push terminal results to the parent agent`, covering idle parent wake-up, busy queueing or steering, and pull deduplication), [Issue #1300](https://github.com/spacering-net/codeg/issues/1300) (`Tracking issue for long-running session collaboration`), [PR #1302](https://github.com/spacering-net/codeg/pull/1302) (`Deliver delegation results through durable session messaging`), and [PR #1304](https://github.com/spacering-net/codeg/pull/1304) (`Allow explicit model and reasoning for delegations`).
- **Next**: Once idle-parent wake-up lands upstream, `multitask` will support dispatching tasks, continuing normal chat in the main session, and receiving automatic callback reports when workers finish.
