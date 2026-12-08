---
name: autopku
description: AutoPku - 北京大学本科课程全自动助手。当用户请求同步 PKU 教学网课程通知/DDL/作业附件、完成课程作业（解析→解答→渲染→确认→提交）、整理课件数学笔记、撰写课程论文（LaTeX/Word）或基于 pkusli 模板生成 Typst 汇报幻灯片时激活此技能。
---

# AutoPku（Google Antigravity 入口）

本文件是 AutoPku 面向 **Google Antigravity**（App / IDE / `agy` CLI）的自动发现入口，完整领域逻辑与任务子技能统一维护在仓库根目录的 `skill.md` 与 `sub-skills/` 中。

## 启动步骤

激活本技能后，按以下顺序加载指令（相对仓库根目录）：

1. 读取主入口与总体规则：`skill.md`
2. 读取 Antigravity 运行时与沙箱适配指南：`sub-skills/runtime/antigravity.md`
3. 按用户意图加载对应的任务与工具技能：
   - 同步通知 / 查看作业与 DDL：`sub-skills/tasks/sync-notices.md`、`sub-skills/tools/pku3b-setup.md`、`sub-skills/tools/data-parser.md`
   - 完成作业：`sub-skills/tasks/do-homework.md`、`sub-skills/tools/pdf-reader.md`、`sub-skills/tools/agent-helpers.md`
   - 撰写课程笔记：`sub-skills/tasks/write-notes.md`、`sub-skills/tools/pdf-reader.md`
   - 撰写课程论文：`sub-skills/tasks/write-paper.md`、`sub-skills/tools/image-handler.md`
   - 生成汇报幻灯片：`sub-skills/tasks/make-slides.md`、`sub-skills/tools/slide-renderer.md`、`sub-skills/tools/image-handler.md`

> 如果本技能是通过 `~/.gemini/config/skills.json` 从其他工作区加载的，请先基于本 `SKILL.md` 所在路径向上三级定位 AutoPku 仓库根目录（`../../../`），再读取上述文件。

## Antigravity 执行要点

- **工具映射**：使用 `invoke_subagent` / `send_message` / `manage_subagents`（或 `run_workflow`）替代 `Agent()` / `SendMessage()`；使用 `ask_question` 替代 `AskUserQuestion()`；使用 `search_web` 替代 `SearchWeb`。
- **实时数据优先**：用户请求“同步通知”“看看有什么作业”“DDL”时，必须先实际执行只读 `pku3b` 命令获取最新教学网数据，不得仅凭旧摘要或记忆作答。
- **沙箱边界处理**：`pku3b` 联网/凭证命令、外部下载、模板 `git clone` 与首次 `typst compile` 在默认沙箱下会因无网络或访问工作区外目录而受阻；仅对需要网络或凭证的单个命令请求 `BypassSandbox: true`，不要与本地数据处理脚本串联。
- **安全登录**：检测到 `pku3b` 未登录时，请提示用户在本地终端或 Antigravity IDE 内置终端中手动运行 `pku3b init`，严禁生成 `expect` 脚本、明文密码文件或在对话中索要密码。
- **强制确认门禁**：完成作业前必须先列出待交作业并由用户选择；渲染完成后必须经用户明确确认，才能执行 `pku3b a submit`。
