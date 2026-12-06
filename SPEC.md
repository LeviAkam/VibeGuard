# VibeGuard Technical Specification (`SPEC.md`)

> **Version**: `0.1.0`  
> **Tech Stack**: Python 3.11+ (`uv` / `venv`), Pydantic v2, PyYAML, Typer, official `mcp` Python SDK (stdio), pytest  
> **Design Constraint**: All boundary checks, AST contract verification, context folding, and state transitions run 100% locally with zero external LLM API calls.

---

## 1. Core Data Models (Pydantic v2 Schema)

### 1.1 `SpecConfig` (`spec.yaml`)
| Field | Type | Default | Description |
|---|---|---|---|
| `project_name` | `str` | `"unnamed-project"` | 项目名称标识 |
| `allowed_paths` | `list[str]` | `["src/**", "tests/**"]` | 允许 AI 修改的路径白名单（POSIX glob） |
| `forbidden_paths` | `list[str]` | `[".github/**", "spec.yaml"]` | 严格禁改的高危黑名单（优先级高于白名单） |
| `protected_files` | `list[str]` | `[]` | 受 AST 公共接口签名保护的 Python 文件 |
| `verify_commands` | `list[str]` | `["pytest -q"]` | 隔离验证命令列表（顺序执行、失败即停） |
| `max_retries` | `int` | `3` | 连续同源 Error Hash 最大允许重试次数 |
| `max_total_attempts` | `int` | `6` | 单任务最大总尝试次数（防多报错交替死循环） |
| `context_window_lines` | `int` | `5` | 报错行前后保留的源码上下文行数 |
| `command_timeout_seconds` | `int` | `120` | 单条验证命令执行超时时间（秒） |

### 1.2 `BoundaryCheckResult` & `BoundaryViolation`
| Field | Type | Description |
|---|---|---|
| `passed` | `bool` | 是否全部通过边界与契约校验 |
| `checked_files` | `list[str]` | 本次检测的工作区变更文件路径列表 |
| `violations` | `list[BoundaryViolation]` | 违规详情列表（含 `file_path`、`violation_type`、`message`、`symbol`、`expected_signature`、`actual_signature`） |
| `summary` | `str` | 面向终端与 Agent 的一行摘要 |

* `ViolationType` 枚举值：`FORBIDDEN_PATH`、`OUT_OF_WHITELIST`、`CONTRACT_BREAK`、`SYNTAX_ERROR`。

### 1.3 `FoldedErrorReport`
| Field | Type | Description |
|---|---|---|
| `command` | `str` | 执行的验证命令 |
| `passed` | `bool` | 返回码是否为 0 |
| `return_code` | `int` | 子进程退出码（超时为 `124`） |
| `error_hash` | `str \| None` | 12 位 SHA-256 归一化错误指纹 |
| `failures` | `list[FailedTestCase]` | 去重后的核心失败条目（`test_name`、`file_path`、`line_number`、`exception_type`、`error_summary`、`snippet`） |
| `deduplicated_errors` | `int` | 被折叠合并的重复失败条目数 |
| `compression` | `CompressionStats` | `raw_chars`、`folded_chars`、`raw_estimated_tokens`、`folded_estimated_tokens`、`compression_ratio`（%） |
| `summary` | `str` | 结构化根因摘要 |

### 1.4 `TaskState` (`.vibeguard/state.json`) & `MetricEvent` (`.vibeguard/metrics.jsonl`)
* `TaskPhase` 枚举值：`INIT`、`CHECK_BOUNDARY`、`RUN_TESTS`、`REFLECT`、`PASSED`、`ESCALATED`。
* `TaskState` 持久化字段：`task_id`、`phase`、`total_attempts`、`consecutive_same_error_count`、`last_error_hash`、`max_retries`、`max_total_attempts`、`escalation_reason`、`escalation_report_path`、`updated_at`、`attempts: list[AttemptRecord]`。
* `MetricEvent` 持久化字段：`timestamp`、`task_id`、`attempt_number`、`event_type`（`BOUNDARY_PASS` / `BOUNDARY_BLOCK` / `VERIFY_PASS` / `VERIFY_FAIL` / `ESCALATED`）、`passed`、`boundary_violations`、`ast_contract_violations`、`error_hash`、`raw_chars`、`folded_chars`、`raw_tokens`、`folded_tokens`、`compression_ratio`。

---

## 2. State Machine & Error Hash Circuit Breaker

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> CHECK_BOUNDARY : start gate
    CHECK_BOUNDARY --> RUN_TESTS : boundary passed
    CHECK_BOUNDARY --> REFLECT : boundary blocked (below limit)
    CHECK_BOUNDARY --> ESCALATED : 3x same error_hash or max_total_attempts
    RUN_TESTS --> PASSED : all verify_commands exit 0
    RUN_TESTS --> REFLECT : verify failed (below limit)
    RUN_TESTS --> ESCALATED : 3x same error_hash or max_total_attempts
    REFLECT --> CHECK_BOUNDARY : next patch attempt
    PASSED --> [*]
    ESCALATED --> INIT : vibeguard reset
```

### Error Hash 计算与熔断规则
1. **归一化去噪**：计算指纹前剔除动态十六进制内存地址（`0x...`）、临时目录路径（`/tmp/...`）与多余空白，仅基于 `(file_path, line_number, exception_type, normalized_summary)` 排序去重后取 SHA-256 前 12 位。
2. **同源计数**：若本次 `error_hash == last_error_hash`，则 `consecutive_same_error_count += 1`；否则重置为 `1` 并更新 `last_error_hash`。
3. **强制熔断**：当 `consecutive_same_error_count >= max_retries`（默认 3）或 `total_attempts >= max_total_attempts`（默认 6）时，状态跃迁至 `ESCALATED`，立即生成 `.vibeguard/escalation_report.md`（包含任务信息、错误指纹、历史尝试记录表、`git diff --stat`、最近一次折叠报错上下文与人工接管 Checklist）。
4. **熔断锁**：处于 `ESCALATED` 时，后续任何 `vibeguard check` 或 `run_verified_tests` 调用均直接拒绝执行测试并返回诊断单路径，直到人工执行 `vibeguard reset`。

---

## 3. MCP Tool Contracts (stdio)

| Tool Name | Input Schema | Output Schema | Behavior |
|---|---|---|---|
| `check_boundary` | `{"repo_path": ""}` | `BoundaryCheckResult` JSON | 读取 `spec.yaml`，校验 `git diff` 路径边界与受保护文件 AST 接口签名 |
| `run_verified_tests` | `{"repo_path": "", "task_id": null}` | `GateExecutionResult` JSON（含 `state`、`boundary`、`verification`、`allowed_to_continue`、`next_action`） | 驱动一次完整状态机流转，失败时回传折叠后根因 JSON 与剩余重试次数，超限自动熔断 |
| `get_task_status` | `{"repo_path": ""}` | `{"state": TaskState, "remaining_same_error_retries": int, "remaining_total_attempts": int, "telemetry": StatsSummary}` | 返回当前状态机快照、剩余重试额度与历史量化统计 |

---

## 4. Three-Stage Milestone Plan & Pytest Acceptance Criteria

### Milestone 1：核心规范解析 + 静态边界门控 + 上下文折叠器
* **交付模块**：`models.py`、`config.py`、`boundary_checker.py`、`context_folder.py`、`tests/test_boundary_checker.py`、`tests/test_context_folder.py`。
* **pytest 验收标准**：
  1. 修改白名单内文件放行；修改越权/黑名单文件准确拦截并标明 `OUT_OF_WHITELIST` / `FORBIDDEN_PATH` 与违规路径。
  2. 修改受保护文件内部实现但保持函数签名不变时放行；删改顶层函数或类方法参数/返回类型注解时触发 `CONTRACT_BREAK` 拦截。
  3. 输入一份 300+ 行模拟 pytest 报错日志（含大量第三方栈帧、stdout 调试日志及重复失败用例），验证 `compression_ratio >= 60.0%`，且完整保留失败用例名、报错文件路径与行号、异常类型及前后 5 行源码片段。

### Milestone 2：分级状态机熔断 + 本地指标统计 + Typer CLI
* **交付模块**：`state_machine.py`、`metrics.py`、`cli.py`、`tests/test_state_machine_and_metrics.py`。
* **pytest 验收标准**：
  1. 模拟“第 1 次失败进入 `REFLECT` -> 第 2 次修复后进入 `PASSED`”的正常自修复闭环。
  2. 模拟连续 3 次触发相同 `error_hash` 后跃迁至 `ESCALATED`，验证 `.vibeguard/escalation_report.md` 自动生成且包含 `error_hash` 与尝试历史；验证第 4 次调用被直接拒绝。
  3. 验证 `.vibeguard/metrics.jsonl` 持久化与 `vibeguard stats` 统计报表指标（首次门控通过率、熔断次数、压缩率）计算准确。

### Milestone 3：标准 MCP Server + 可运行 Demo + 双语 README
* **交付模块**：`mcp_server.py`、`mcp.json`、`examples/demo_app/`、`README.md`。
* **验收标准**：
  1. `mcp_server.py` 通过官方 `mcp` SDK（stdio 模式）暴露 `check_boundary`、`run_verified_tests`、`get_task_status` 三个 Tool，`mcp.json` 可直接复制到 Cursor / Claude Code。
  2. 运行 `examples/demo_app/run_demo.py` 完整演示越权拦截、AST 契约拦截、300+ 行日志折叠压缩率及连续 3 次同源熔断报告生成。
  3. `pytest -v` 全部用例 100% 通过。