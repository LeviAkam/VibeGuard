# VibeGuard

**Spec 驱动的多人 AI 编程门控、上下文折叠与自修复熔断框架（CLI + MCP Server）**  
**Spec-Driven Verification Guardrail, Context Folding & Circuit-Breaker Harness for Multi-Developer AI Coding**

![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)
![Pydantic v2](https://img.shields.io/badge/pydantic-v2-e92063)
![MCP Standard](https://img.shields.io/badge/MCP-stdio%20Server-10b981)
![License MIT](https://img.shields.io/badge/license-MIT-lightgrey)

[中文文档](#-中文说明) | [English Documentation](#-english-overview)

---

## 中文说明

### 为什么需要 VibeGuard？

在多人跨团队并行使用 AI 编程（Vibe Coding，如 Cursor / Claude Code / Codex）交付应用时，单纯依赖 Prompt 约束或提交阶段的 Git Pre-commit Hook 难以避免以下失控问题：

1. **AI 越权修改代码**：模型顺手修改他人模块、CI 配置或受限目录，引发频繁合并冲突与架构漂移。
2. **公共接口契约破坏**：AI 修复局部问题时擅自删改共享模块的函数参数或返回值类型签名，导致下游调用雪崩。
3. **冗长报错日志撑爆上下文**：直接将数百行原始 pytest / 编译堆栈回传模型，既浪费 Token，又稀释根因注意力。
4. **死循环盲目修复**：遇到深层逻辑缺陷时，AI 持续提交同源无效补丁，反复破坏工作区。

**VibeGuard** 通过本地 CLI 与标准 MCP Server 将门控能力前移至 AI Agent 思考循环内部，以声明式 `spec.yaml`、Python AST 契约校验、报错上下文折叠（Context Folding）与错误指纹（Error Hash）分级熔断机制，为多人 Vibe Coding 建立确定性工程护栏。

### 核心系统架构

```mermaid
flowchart LR
    Agent["AI Coding Agent<br/>(Cursor / Claude Code / CLI)"] -->|1. 编辑代码| Repo["Git Workspace & spec.yaml"]
    Agent -->|2. 调用 MCP Tool / CLI| Gate["VibeGuard Harness"]

    subgraph VibeGuard Core
        direction TB
        BC["Boundary & AST Checker<br/>(git diff + Python AST 契约校验)"]
        CF["Isolated Runner & Context Folder<br/>(隔离执行 + 报错日志去重折叠)"]
        SM["Hierarchical State Machine<br/>(Error Hash 指纹追踪 + 3次同源熔断)"]
        MT["Metrics Recorder<br/>(.vibeguard/metrics.jsonl)"]
        BC -->|通过| CF
        BC -->|拦截| SM
        CF -->|折叠后 JSON| SM
        SM --> MT
    end

    Gate --> BC
    SM -->|REFLECT: 精简根因 JSON + 剩余重试次数| Agent
    SM -->|PASSED: 门控放行| Done["Ready for Commit / PR"]
    SM -->|ESCALATED: 熔断锁定| Report[".vibeguard/escalation_report.md<br/>(人工接管诊断报告)"]
```

### 分级状态机与熔断流转

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> CHECK_BOUNDARY : vibeguard check / run_verified_tests
    CHECK_BOUNDARY --> RUN_TESTS : 白名单与 AST 接口契约通过
    CHECK_BOUNDARY --> REFLECT : 越权或契约拦截 (未达熔断上限)
    CHECK_BOUNDARY --> ESCALATED : 连续3次同源 Error Hash 或达总重试上限

    RUN_TESTS --> PASSED : 全部验证命令退出码为 0
    RUN_TESTS --> REFLECT : 报错折叠回传根因 (未达熔断上限)
    RUN_TESTS --> ESCALATED : 连续3次同源 Error Hash 或达总重试上限

    REFLECT --> CHECK_BOUNDARY : AI 修复补丁后重新校验
    PASSED --> [*]
    ESCALATED --> INIT : 人工查看诊断单并执行 vibeguard reset
```

### 核心特性

* **静态边界门控与 AST 契约校验 (`boundary_checker.py`)**：结合 `spec.yaml` 的 `allowed_paths` / `forbidden_paths` 与 `git diff --name-only` 拦截越权修改；通过对比 `git show HEAD:<file>` 与当前工作区的 Python AST 语法树，检测 `protected_files` 中顶层函数与类方法的参数及返回值类型签名变更。
* **隔离验证与上下文折叠 (`context_folder.py`)**：隔离执行 `verify_commands`，通过规则提取与去重将数百行堆栈压缩为结构化 JSON（保留失败用例名、报错文件路径与行号、异常类型、核心摘要、前后 5 行源码上下文及字符/Token 压缩率估算），典型场景可缩减 **60% 以上**上下文消耗。
* **错误指纹熔断与人工诊断单 (`state_machine.py`)**：状态持久化至 `.vibeguard/state.json`，基于归一化错误指纹（Error Hash）识别死循环；连续 3 次同源失败或触达总尝试上限自动进入 `ESCALATED` 锁定态，并生成 `.vibeguard/escalation_report.md`（含 `git diff --stat` 摘要、历史尝试时间线与排查建议）。
* **本地量化指标统计 (`metrics.py`)**：所有拦截、折叠压缩率与一次性通过数据落盘至 `.vibeguard/metrics.jsonl`，通过 `vibeguard stats` 直观呈现量化效果。

### 快速开始

#### 1. 安装依赖（Python 3.11+）

```bash
# 推荐使用 uv
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"

# 或使用标准 venv + pip
python3.11 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

#### 2. CLI 常用命令

```bash
# 初始化 spec.yaml 与 .vibeguard/ 目录
vibeguard init

# 执行完整门控检查（静态边界 + AST 契约 + 隔离测试 + 上下文折叠 + 状态机更新）
vibeguard check

# 以结构化 JSON 输出门控结果（便于 Agent 或脚本消费）
vibeguard check --json

# 打印门控通过率、拦截次数与 Token 压缩率统计报表
vibeguard stats

# 人工处理完 ESCALATED 诊断单后重置任务状态机
vibeguard reset
```

#### 3. 挂载至 Cursor / Claude Code（MCP Server）

将仓库根目录的 `mcp.json` 复制到 `.cursor/mcp.json` 或 Claude Code 的 MCP 配置中，替换绝对路径即可启用 stdio 模式：

```json
{
  "mcpServers": {
    "vibeguard": {
      "command": "uv",
      "args": [
        "run",
        "--directory",
        "/ABS/PATH/TO/vibeguard",
        "vibeguard-mcp"
      ],
      "env": {
        "VIBEGUARD_REPO_ROOT": "/ABS/PATH/TO/YOUR_PROJECT"
      }
    }
  }
}
```

暴露的 3 个标准 MCP Tool：
* `check_boundary`：即时校验工作区越权修改与受保护文件 AST 接口签名。
* `run_verified_tests`：触发完整状态机门控，返回折叠后的报错 JSON、压缩率与剩余重试预算。
* `get_task_status`：查询当前状态机阶段、熔断报告路径及本地遥测统计。

#### 4. 运行测试与一键演示 Demo

```bash
# 运行完整 pytest 测试套件
pytest -v

# 运行内置 Demo（展示越权拦截、AST 契约拦截、300+ 行日志折叠与 3 次同源熔断报告）
python examples/demo_app/run_demo.py
```

#### 5. `vibeguard stats` 统计报表输出示例

```text
+---------------------------------+----------------+
| VibeGuard Telemetry Metric      | Value          |
+---------------------------------+----------------+
| Tracked Tasks                   |             12 |
| Total Verification Runs         |             19 |
| First-Pass Gate Rate            |          83.3% |
| Overall Pass Rate               |          63.2% |
| Boundary Blocks (Total)         |              4 |
| AST Contract Blocks             |              2 |
| Circuit-Breaker Escalations     |              1 |
| Avg Context Compression Ratio   |          81.4% |
| Estimated Raw Tokens            |         28,450 |
| Estimated Folded Tokens         |          5,290 |
| Estimated Tokens Saved          |         23,160 |
+---------------------------------+----------------+
```

---

## English Overview

### What is VibeGuard?

**VibeGuard** is a lightweight, zero-LLM-dependency **Agent Verification Harness** (Typer CLI + official `mcp` stdio Server) built for multi-developer AI-assisted coding ("Vibe Coding"). Instead of relying on fragile prompt rules or passive Git hooks, VibeGuard puts deterministic guardrails directly inside the AI agent's edit-verify loop:

1. **Static Boundary & AST Interface Gating (`boundary_checker.py`)**: Enforces `allowed_paths` / `forbidden_paths` via `git diff` and compares `git show HEAD:<file>` against working-tree Python ASTs to block breaking function/method signature changes in `protected_files`.
2. **Isolated Execution & Context Folding (`context_folder.py`)**: Runs `verify_commands` in subprocesses and compresses verbose 300+ line tracebacks into deduplicated JSON (test name, file/line, exception type, root-cause summary, `±5` lines of source context, and token compression ratio), typically cutting feedback tokens by **60%+**.
3. **Error-Hash State Machine & Circuit Breaker (`state_machine.py`)**: Persists task state (`INIT -> CHECK_BOUNDARY -> RUN_TESTS -> REFLECT -> PASSED / ESCALATED`) in `.vibeguard/state.json`. After **3 consecutive identical Error Hashes** (or hitting total attempt cap), VibeGuard locks automated retries and generates a structured Markdown report at `.vibeguard/escalation_report.md`.
4. **Local Telemetry (`metrics.py`)**: Logs every gate outcome and compression metric to `.vibeguard/metrics.jsonl` for instant reporting via `vibeguard stats`.

See [`SPEC.md`](./SPEC.md) for Pydantic v2 data schemas, MCP Tool contracts, and 3-stage milestone acceptance criteria.
