---
name: autopku-runtime-antigravity
description: Google Antigravity（App / IDE / agy CLI）多智能体运行时接口与沙箱适配
---

# Google Antigravity 运行时

Google Antigravity（包括 Antigravity App、Antigravity IDE 及 `agy` CLI）原生支持异步子代理（Subagent）、动态工作流（`run_workflow`）、多模态文件读取与终端沙箱隔离。

## 工具名称映射

AutoPku 各任务文档中的通用工具名在 Antigravity 中的对应关系如下：

| AutoPku 通用写法 | Antigravity 原生工具 | 说明 |
|------------------|----------------------|------|
| `Agent()` | `invoke_subagent` | 后台异步启动子代理；可先用 `define_subagent` 注册专用角色 |
| `SendMessage()` | `send_message` | 按 `conversationId` 向已有子代理发送后续指令 |
| `TaskList` / `TaskStop` | `manage_subagents` | `list` / `kill` / `kill_all` 管理直接子代理 |
| `AskUserQuestion()` | `ask_question` | 多选题交互确认（**注意参数格式差异**，见下方说明） |
| `Bash` | `run_command` | 默认运行在终端沙箱中，联网或访问工作区外凭证需注意沙箱边界 |
| `SearchWeb` | `search_web` | 联网检索（可用于论文/幻灯片配图资料查找） |
| 批量流水线（可选） | `run_workflow` | 用 Python 脚本原生编排 `parallel` / `pipeline` / `phase` |

### `ask_question` 参数映射（重要）

任务文档中的 `AskUserQuestion` 在 Antigravity 中必须改用 `ask_question`，且 `options` 为纯字符串列表（不含 `{label, value}` 对象）：

```python
ask_question({
    "questions": [
        {
            "question": "请选择要完成的作业：",
            "options": [
                "(Recommended) 第五次习题 (截止: 3天后)",
                "第六次习题 (截止: 10天后)"
            ],
            "is_multi_select": False
        }
    ]
})
```

- 简单的是/否确认（如“是否立即提交到教学网？”）可直接用纯文本向用户确认，无需强制调用 `ask_question`。
- 严禁跳过作业选择与提交前二次确认门禁。

## 创建并行 Subagent（`invoke_subagent`）

Antigravity 的子代理在后台并发运行，并通过**事件驱动自动唤醒（Reactive Wakeup）**回报父代理：同一轮发起所有 `invoke_subagent` 调用后直接结束本轮工具调用即可，**不要轮询，也不要用 `sleep` 等待**。

### 内置子代理类型

| `TypeName` | 能力范围 | AutoPku 推荐场景 |
|------------|----------|------------------|
| `"self"` | 继承父代理完整读写与命令执行能力 | 课程通知同步、PDF 解析、题目解答、文档撰写、渲染（默认） |
| `"research"` | 只读无网沙箱 | 仅需审校已有笔记/论文或汇总本地文件时 |
| `"image-generator"` | 原生图像生成 | 补充 `sub-skills/tools/image-handler.md` 生成概念示意图/背景图 |
| `"browser"` | 内置 Webview 浏览器 | 处理未接入教学网的课程平台（如 Canvas 网页端）或可视化页面检查 |

### 并发创建课程 Agent

```python
# 在同一轮并发调用多个 invoke_subagent，系统会并行调度并在完成后自动唤醒
for course in courses:
    invoke_subagent({
        "TypeName": "self",
        "Role": f"{course} Notice Syncer",
        "Model": "flash",          # 轻量高扇出任务可用 flash；复杂数理推导保持 inherit 或 pro
        "Workspace": "inherit",    # 课程数据目录通常不是 Git 仓库，使用 inherit
        "Prompt": f"""
你是课程 "{course}" 的专属 agent。

工作目录：{base_dir}/{course}/
任务：
1. 创建目录：作业/、通知/、资料/
2. 读取 /tmp/pku_assignments.json，筛选该课程作业
3. 下载附件并生成 {course}/通知摘要.md
完成条件：回复找到的作业总数、待交数与已下载文件列表。
"""
    })
```

### 自定义角色与 Coordinator 模式

对于作业 5-Phase 流水线（解析 → 解答 → 撰写 → 渲染 → 提交），可使用 `define_subagent` 定义可复用角色，或直接以 `TypeName="self"` 分阶段调度，并通过 `send_message` 对已有子代理追加修改要求：

```python
# Phase 1: 解析 PDF（返回 conversationId）
parser_id = invoke_subagent({
    "TypeName": "self",
    "Role": f"{course} PDF Parser",
    "Model": "flash",
    "Workspace": "inherit",
    "Prompt": f"使用 Python 代码（pdfplumber/PyMuPDF）解析 {pdf_path}，输出到 {parsed_json}。"
})
# 结束本轮，等待系统通知 Phase 1 完成

# Phase 2: 题目解答（高难度推理建议使用 inherit 或 pro）
solver_id = invoke_subagent({
    "TypeName": "self",
    "Role": f"{course} Homework Solver",
    "Model": "inherit",
    "Workspace": "inherit",
    "Prompt": f"根据 {parsed_json} 和 {materials_dir}/ 逐题推导解答，输出到 {answers_json}。"
})

# 如需追问或返工，直接向已有子代理发消息而非新建实例
send_message({
    "Recipient": solver_id,
    "Message": "第 3 题请补充边界条件验证并更新 answers.json。"
})
```

## 动态工作流编排（`run_workflow`，可选）

对于大规模扇出（如一次性处理 10+ 份课件 PDF 撰写笔记、或按大纲并行生成论文/幻灯片各章节），推荐使用 Antigravity 的 `run_workflow` 工具，支持 `phase()`、`parallel()`、`pipeline()` 及 JSON Schema 结构化返回：

```python
# 通过 run_workflow(Script=..., Description="并行撰写课程笔记") 执行
phase("Generate Notes")
results = await parallel(pdf_list, lambda pdf: agent(
    f"按 sub-skills/tasks/write-notes.md 规范读取 {pdf} 并输出笔记到 {notes_dir}/。",
    schema={
        "type": "object",
        "properties": {
            "output_path": {"type": "string"},
            "definitions": {"type": "integer"},
            "theorems": {"type": "integer"}
        },
        "required": ["output_path"]
    },
    role=f"Notes: {pdf}",
    type_name="self",
    model="inherit"
))
```

**重要限制**：`run_workflow` 内部**无法向用户提问或弹出权限审批**（`ask_question` 或未预授权的 `BypassSandbox` 调用会被直接拒绝）。因此：
- 所有用户确认（作业选择、提交确认、笔记/论文/幻灯片参数确认）必须在主代理中完成；
- 所有需要外网的 `pku3b` 下载或模板拉取应在主代理先完成，再把本地文件路径交给 `run_workflow` 批处理。

## 终端沙箱、网络与 `pku3b` 登录适配（重要）

Antigravity 的 `run_command` 默认运行在**终端沙箱（`BypassSandbox: false`）**下，具有两条默认边界：
1. **无外网访问**；
2. **仅允许读写当前工作区与 `/tmp`**（无法访问 `~/.local/bin`、`~/Library/Application Support/org.sshwy.pku3b/cfg.toml`、`~/.autopku/` 等工作区外路径）。

### 需要请求 `BypassSandbox: true` 的典型命令

- **所有 `pku3b` 联网/凭证命令**：`pku3b a ls`、`pku3b ann ls`、`pku3b ct -r`、`pku3b a download`、`pku3b a submit`、`pku3b s -d major show`
- **外部下载与模板同步**：`curl` 下载 `pku3b` 二进制、`git clone` / `git pull` 拉取 `pkusli` 模板、`typst compile` 首次下载 `@preview/touying` 依赖包
- **加载在线 CDN 的渲染**：`do-homework.md` 中 Chrome Headless 渲染依赖 MathJax CDN

### 沙箱使用规范

1. **先沙箱尝试，再按需放行**：用户可能已在 Antigravity 设置中配置了命令/域名白名单；命令首次应在默认沙箱运行，确实因网络或工作区外路径受阻时再以 `BypassSandbox: true` 重试。
2. **严格拆分命令，最小化非沙箱范围**：不要用 `&&` 或 `;` 把 `pku3b` 联网命令和本地 Python 解析/文件写入链在同一条 `BypassSandbox: true` 命令中；联网命令单独执行，数据解析、Markdown/LaTeX/Typst 本地构建均在沙箱内执行。
3. **保持命令形状可前缀匹配**：尽量直接调用 `pku3b a ls --all-term` 等字面命令，避免多余的 `$(...)` 或包装命令，方便用户在 Antigravity 中一键设为 “Always allow”。

### `pku3b init` 交互式登录规范

- Antigravity 的 `run_command` 不提供面向用户的密码隐藏交互终端，且**严禁让学号密码出现在对话历史或工具日志中**（同样禁止生成 `expect` 脚本或明文密码文件）。
- 当 `pku3b a ls` 返回未登录或凭证失效时，应暂停任务并引导用户在**本地终端或 Antigravity IDE 内置终端**中手动执行一次：

```bash
pku3b init
```

- 用户完成登录并回复后，再继续执行 `pku3b a ls` 验证并恢复流程。

## Antigravity 增强能力（可选）

- **多模态核验**：大体积课件和作业 PDF 仍优先通过 `sub-skills/tools/pdf-reader.md`（PyMuPDF / pdfplumber）提取文本以避免上下文膨胀；对于**扫描版 PDF、含几何/电路图的题目**，以及**最终渲染生成的作业/笔记/幻灯片 PDF 与配图**，可直接调用 Antigravity 的 `read_file` 进行视觉检查，及时发现公式溢出、中文字体缺失或排版错位。
- **进度展示**：执行多阶段作业/论文/幻灯片流程时，可用 `update_steps` / `update_focus` 实时汇报阶段进度。
- **定时同步**：用户如需每日自动检查课程公告和作业 DDL，可引导使用 Antigravity 的 `/schedule`（`schedule` 工具）定期触发 `sub-skills/tasks/sync-notices.md`。

## 约束条件

- 非 Git 仓库的课程目录中，`invoke_subagent` 必须使用 `Workspace="inherit"`（`share` / `branch` 仅适用于 Git 仓库并发改代码场景）
- 不得使用 shell `sleep` 轮询子代理状态；利用系统 Reactive Wakeup 机制
- 不得在 `run_workflow` 内发起需要人工审批的网络操作或用户确认
- 严格遵守 AutoPku 安全基线：不回显密码、不自动选作业、未经确认不提交作业
