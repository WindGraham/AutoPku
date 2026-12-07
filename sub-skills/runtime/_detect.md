---
name: autopku-runtime-detect
description: 检测当前运行的 AI 环境（Claude Code / Antigravity / Codex / Kimi / Other）
---

# AI 环境检测

## 检测方法

### Claude Code
```python
import os

is_claude_code = (
    os.environ.get("CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS") is not None or
    os.environ.get("CLAUDE_CODE") == "1"
)
```

特征：
- 环境变量 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`（启用 agent team）
- 支持 `Agent()` tool 创建并行 agent
- 支持 `SendMessage()` 进行 agent 间通信

### Google Antigravity
```python
import os

is_antigravity = (
    os.environ.get("ANTIGRAVITY_AGENT") == "1" or
    os.environ.get("ANTIGRAVITY_CONVERSATION_ID") is not None or
    os.environ.get("ANTIGRAVITY_LS_ADDRESS") is not None
)
```

特征：
- 环境变量 `ANTIGRAVITY_AGENT=1`（或存在 `ANTIGRAVITY_CONVERSATION_ID` / `ANTIGRAVITY_LS_ADDRESS`）
- 支持 `invoke_subagent` / `define_subagent` / `send_message` / `manage_subagents` 进行并行子代理协作（事件驱动自动唤醒，无需轮询）
- 支持 `run_workflow` 进行大规模扇出与分阶段流水线编排
- 交互式多选确认使用 `ask_question`（对应 `AskUserQuestion`）
- 默认启用终端沙箱，`pku3b` 等联网命令需按需处理沙箱边界（详见 `sub-skills/runtime/antigravity.md`）

### Codex
```python
import os

is_codex = os.environ.get("CODEX") == "1"
```

特征：
- 环境变量 `CODEX=1`
- 支持 native subagents
- 使用不同的 subagent API

### Kimi Code CLI
```python
import os
import shutil

is_kimi = (
    os.environ.get("KIMI_CODE_CLI") == "1" or
    os.environ.get("KIMI") == "1" or
    shutil.which("kimi") is not None
)
```

特征：
- 环境变量 `KIMI_CODE_CLI=1`（推荐显式设置）
- 支持 `Agent()` tool 创建并行 subagent
- 内置 `TaskList` / `TaskOutput` / `TaskStop` 管理后台任务
- Agent 结果直接返回给父代理，无 `SendMessage()` 机制

### 其他 AI
无法识别时，回退到串行执行模式。

## 使用示例

```python
# 在 skill 中检测环境
import os
import shutil

if os.environ.get("CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS"):
    runtime = "claude"
elif (
    os.environ.get("ANTIGRAVITY_AGENT") == "1" or
    os.environ.get("ANTIGRAVITY_CONVERSATION_ID") is not None or
    os.environ.get("ANTIGRAVITY_LS_ADDRESS") is not None
):
    runtime = "antigravity"
elif os.environ.get("CODEX") == "1":
    runtime = "codex"
elif os.environ.get("KIMI_CODE_CLI") == "1" or os.environ.get("KIMI") == "1" or shutil.which("kimi"):
    runtime = "kimi"
else:
    runtime = "fallback"

# 根据环境选择执行方式
if runtime == "claude":
    # 使用 Agent() tool + SendMessage()
    pass
elif runtime == "antigravity":
    # 使用 invoke_subagent / send_message（或 run_workflow），详见 sub-skills/runtime/antigravity.md
    pass
elif runtime == "codex":
    # 使用 Codex subagent
    pass
elif runtime == "kimi":
    # 使用 Kimi Agent() + TaskList/TaskOutput
    pass
else:
    # 串行执行
    pass
```
