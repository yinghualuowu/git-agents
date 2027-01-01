# git-agents

面向 AI 编程助手的 Git 协作提示词库。你可以用它规划工作分支、生成提交说明、审查 Pull Request，或整理发布和回滚步骤。

## 快速开始

1. 将 [AGENTS.md](AGENTS.md) 和 [.agents](.agents/) 放在目标项目根目录。已有同名文件时，先对照内容合并，保留项目原有规则。
2. 让助手读取 AGENTS.md，按任务选择下表中的技能。如果助手不会自动加载规则，可以直接指定对应的 SKILL.md。
3. 先检查助手给出的方案，再明确授权需要执行的操作。提交、推送、创建 PR 和合并分别授权。

可以从这条提示开始：

> 请读取 AGENTS.md，检查当前分支和暂存区，按项目规范拟一条中文提交说明。列出纳入提交的文件和验证结果，暂不提交。

## 技能索引

| 技能 | 适用任务 |
| --- | --- |
| [ai-agent-branch](.agents/skills/ai-agent-branch/SKILL.md) | 选择父分支，检查命名冲突，创建或切换工作分支 |
| [git-commit](.agents/skills/git-commit/SKILL.md) | 核对暂存内容，生成提交说明，判断是否需要标注 AI 贡献 |
| [git-merge-request](.agents/skills/git-merge-request/SKILL.md) | 起草、创建或审查 GitHub PR 或 GitLab MR |
| [git-workflow](.agents/skills/git-workflow/SKILL.md) | 协调跨分支开发、版本发布和回滚 |

## 代码修改与交付

[全局规则](AGENTS.md)要求助手先查看同模块的写法和已有功能，优先复用，其次扩展，最后才新增实现。每轮优化都要清理本次尝试留下的无效改动，并保留用户已有工作。即使不提交，也要复核差异、关键中文注释和验证结果。

## 默认约定

AI 工作分支用短横线分隔各部分。关联 Issue #123 时可用 `ai-codex-123-email-login`，没有 Issue 时可用 `ai-codex-email-login`。详见[分支规则](.agents/references/ai-agent-branch.md)。

[提交规范](.agents/references/commit-convention.md)提供两种风格。默认使用方括号风格，项目有明确要求时遵循项目规范。

| 风格 | 示例 |
| --- | --- |
| 方括号风格 | `[feat] #123 支持邮箱登录` |
| 约定式风格 | `feat(auth): #123 支持邮箱登录` |

两种风格默认都写正文，按场景说明影响范围和具体变化。单一小改动可按规范省略正文。查看[完整提交示例](.agents/references/commit-convention.md#标题与正文)。

项目已有明确约定时，以项目规则、Git Hook 和分支保护为准。更多细节见[参考文档](.agents/references/)。
